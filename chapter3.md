# 第 3 章：采集与解析——从 CC 批量拉取到可用文本语料

## 3.1 开篇段落：搭建 PB 级“数据炼油厂”

在上一章我们解构了 Common Crawl（CC）的数据地图，现在到了“动真格”的时候。如果说 CC 的原始 WARC 数据是深埋地下的“原油”，浑浊且含有剧毒（HTML 噪音、乱码、广告、恶意脚本），那么本章的任务就是搭建一座高效的工业级“炼油厂”。

对于外挂式 RAG 而言，采集与清洗的质量直接决定了检索的上限。**垃圾进，幻觉出（Garbage In, Hallucination Out）**。一个包含导航栏、弹窗文本或编码错误的 Chunk，不仅浪费贵的 Embedding 计算资源，更会因为语义断裂导致检索失效。同时，作为“外挂”系统，我们必须保留每一条数据的“出生证明”，以便用户在检索到结果时能回溯到原始网页快照。

本章将带你走完从 S3 桶到干净 JSONL 的全过程，重点解决“大规模下载的成本控制”、“高并发解析的稳定性”以及“面向 RAG 的语义清洗”三大难题。

**本章学习目标**：

1. **基础设施决策**：如何在 AWS 生态内利用“同区域传输免费”特性实现低成本吞吐。
2. **采集策略**：掌握“CDX 精准狙击”与“WET/WARC 全量清洗”的工程取舍。
3. **深度解析**：理解 WARC 的 Gzip 拼接结构，实现永不 OOM（内存溢出）的流式处理。
4. **语义提取**：如何从混乱的 HTML 中提取出带有层级（H1/H2）的 Markdown 文本，而非纯文本。
5. **清洗流水线**：构建包含编码修复、软 404 识别、语言过滤与去重的完整 Pipeline。

---

## 3.2 下载策略与基础设施：省钱是第一生产力

Common Crawl 每次抓取产生数百 TB 数据。如果下载策略不当，你可能会收到巨额的云厂商账单（主要是流量费和请求次数费）。

### 3.2.1 基础设施位置 (Location, Location, Location)

Common Crawl 的数据托管在 **AWS US-East-1 (N. Virginia)** 区域的 S3 公共数据集桶中。

* **错误做法**：在本地笔记本、其他云厂商（GCP/Azure）或 AWS 的其他区域（如 `ap-northeast-1`）下载。
* *后果*：极慢的下载速度 + 昂贵的**跨云/跨区流量费**（通常约 $0.09/GB）。以处理 100TB 为例，流量费高达 **$9,000+**。


* **正确做法**：**在 AWS US-East-1 区域租用 EC2 实例（推荐 Spot 实例）进行计算。**
* *优势*：S3 到同区域 EC2 的数据传输是**免费**的（需使用 S3 Endpoint 或内网 IP），且带宽极大（单机易达 10Gbps+）。你只需支付少量的 EC2 计算费。



### 3.2.2 策略 A：CDX 精准狙击 (The Sniper Approach)

**适用场景**：垂直领域 RAG（如“仅构建 `arxiv.org`、`nature.com` 或特定政府网站的知识库”）。
**核心逻辑**：不下载 1GB 的完整文件，只下载其中你需要的 50KB。

**工作流程**：

1. **查询索引**：向 CDX Server 询问目标域名且 `status=200` 的记录。
2. **获取坐标**：获得 `filename` (S3 path), `offset` (起始字节), `length` (压缩块长度)。
3. **定点下载**：构造 HTTP 请求，Header 加上 `Range: bytes={offset}-{offset+length-1}`。
4. **微创解析**：解压这几 KB 数据，直接提取内容。

> **Rule of Thumb (经验法则)**：
> 阈值大约是 **1%**。如果你需要的数据量少于 CC 总库的 1%，请坚决使用 Sniper 策略。

### 3.2.3 策略 B：饱和式吞吐 (The Trawler Approach)

**适用场景**：构建通用大模型基座、全网舆情分析、多语言通用知识库。
**核心逻辑**：下载整个 WARC 包，在内存中流式遍历，只留存符条件的，丢弃其余的。

**工作流程**：

1. **任务分发**：读取 `warc.paths.gz`，将 80,000+ 个文件路径分发给 Worker 集群。
2. **流式处理**：Worker 边下载 S3 流，边解压，边解析，边丢弃。**数据不落盘**，只输出清洗结果。
3. **批量写入**：清洗后的有效数据在内存积攒到一定大小（如 100MB），一次性写入目标存储（如 S3 上的 Parquet）。

> **Rule of Thumb (经验法则)**：
> 在饱和式吞吐模式下，**S3 GET 请求次数**是隐形成本。Sniper 模式虽然流量小，但请求次数极多（每 1000 次请求约 $0.0004）。如果需要全网数据，Sniper 模式的请求费会比 Trawler 模式的计算费还贵。

---

## 3.3 解析 WARC：流式读取与并行策略

WARC 文件格式本质上是多个 Gzip 成员（Member）的拼接。处理它的核心在于**流式（Streaming）与容错**。

### 3.3.1 WARC 物理结构与流式迭代

不要试图将整个文件读入内存。一个 WARC 文件解压后可能膨胀到 5GB-10GB。

```ascii
[ WARC.gz 文件物理视图 ]
+---------------------+
| GZIP Header         | <--- 文件指针 Start
| [WARC Record 1]     | -> 包含 Header 和 Payload (HTML)
| GZIP Footer         | <--- 文件指针 End / Next Start
+---------------------+
| GZIP Header         |
| [WARC Record 2]     | -> 相互独立，可拼接
| GZIP Footer         |
+---------------------+
...

```

**解析最佳实践**：

1. **迭代器模式**：使用支持 Multi-stream Gzip 的库（如 Python 的 `warcio` 或 `fastwarc`）。
2. **逐条处理**：读取 Header -> 判断类型（只看 `response`） -> 读取 Payload -> **立即释放内存**。
3. **异常捕获**：WARC 文件中常见“截断”或“损坏”的 Gzip 块。解析器必须能 Catch 错误并跳到下一个合法的 Gzip Header 继续处理，而不是让整个进程崩溃。

### 3.3.2 并行架构设计

单核 Python 处理 CC 数据大约是 2-5 MB/s，处理完 PB 级数据需要数年。必并行。

* **进程级并行**：Python 存在 GIL 锁，多线程处理 CPU 密集型的解压任务无效。必须使用**多进程 (Multiprocessing)**。每个核心运行一个 Worker，独立处理一个 WARC 文件。
* **内存管理**：Python 的内存回收机制处理大量字符串时容易产生碎片。建议设置 Worker 在处理完 N 个文件后**自动重启**（Self-restart），从操作系统层面强制回收内存。

---

## 3.4 正文抽取：清洗的艺术 (Boilerplate Removal)

这是决定 RAG“智商”的关键步骤。你需要从 HTML 汤中捞出干货，去除导航、广告和版权声明。

### 3.4.1 提取工具选型

| 方案 | 原理 | 优点 | 缺点 | RAG 推荐度 |
| --- | --- | --- | --- | --- |
| **BeautifulSoup** | 纯 DOM 遍历 | 简单，完全控制 | 需手写大量规则去除噪音，开发成本极高 | ⭐⭐ |
| **Readability** | 视觉/密度算法 | 擅长提取新闻主体 | **丢失结构**（表格、列表），扁平化为纯文本 | ⭐⭐⭐ |
| **Trafilatura** | DOM + 启发式 | **保留 Markdown 结构**，去除噪音能力强 | 速度稍慢 | ⭐⭐⭐⭐⭐ |
| **Inscriptis** | 模拟渲染 | 准确模拟显示效果 | 不区分正文/噪音，保留了菜单文字 | ⭐⭐ |

**为什么 RAG 偏爱 Markdown？**
纯文本（Plain Text）丢失了**语义层级**。Markdown 的 `#` (H1), `##` (H2) 明确划分了章节。在后续的 Chunking 环节，我们可以利用这些标记，确保切片不会切断语义，甚至将“标题”附加到每个切片中，增强检索的上下文相关性。

### 3.4.2 必要的元数据提取

对于外挂式 RAG，不仅要正文，还要提取以下元数据以支持过滤和引用：

1. **Title**: 优先取 `<meta property="og:title">`，其次 `<title>`。
2. **Date**: **极其重要！**
* *陷阱*：WARC Header 里的 Date 是抓取时间，不是发布时间。
* *策略*：优先从 URL 正则提取日期 -> 其次 JSON-LD Schema -> 其次 `<meta name="publish_date">`。


3. **Language**: 见 3.5 节。

---

## 3.5 编码修复与语言过滤

### 3.5.1 编码炼狱 (Encoding Hell)

CC 数据中约有 5-10% 的页面编码声明是错误的。

* **现象**：HTTP Header 说 `ISO-8859-1`，实际是 `UTF-8`。
* **修复策略**：
1. **探测**：使用 `cchardet` (C++版 chardet) 探测二进制流。
2. **修复**：使用 `ftfy` (Fix Text For You) 库。它能自动修复被错误解码的 mojibake（如将 `â€”` 修复为 `—`）。
3. **兜底**：如果无法确定编码，**直接丢弃**。乱码进入索引是灾难。



### 3.5.2 语言识别 (LID)

* **工具**：推荐 Facebook 的 `FastText` (`lid.176.bin`)。比 `langdetect` 快几十倍且更准。
* **策略**：
* 设置置信度阈值（如 > 0.6）。
* **短文本陷阱**：对于 < 50 字符的文本，LID 经常出错。建议先按长度过滤，再做 LID。



---

## 3.6 质量过滤与去重 (Dedup)

### 3.6.1 过滤链 (Filter Chain)

设计一个“漏斗”，逐级剔除垃圾：

1. **MIME/态**：只处理 `text/html` 和 `status=200`。
2. **长度过滤**：正文长度 < 200 字符 -> 丢弃（通常是 404 页或空壳）。
3. **软 404 (Soft 404)**：
* 特征：Title 包含 "Page Not Found", "404", "商品已下架"。
* 特征：正文包含 "Enable JavaScript" 或 "Please verify you are human"。


4. **代码/JSON 污染**：如果 `{` `}` `function` `var` 符号密度过高，说明提取器失败，丢弃。

### 3.6.2 去重策略

CC 数据中重复率极高（同一文章被不同 URL 引用，或同一 URL 被多次抓取）。

* **Level 1: URL 级去重**
* 规范化 URL（去除 `utm_*`, `ref`, `#fragment`）。
* 在 KV 库中记录 URL Hash。


* **Level 2: 精确内容去重 (Exact Dedup)**
* 计算正文的 SHA-256。
* 如果 Hash 已存在，丢弃。


* **Level 3: 模糊去重 (MinHash) [进阶]**
* 用于识别“仅页脚广告不同”的转载文章。
* **Rule of Thumb**：对于外挂式 RAG，**Level 2 通常足够**。Level 3 计算成本较高，可作离线优化步骤。



---

## 3.7 输出数据模型：Schema 设计

清洗完的数据需要落盘。为了支持“外挂式 RAG”的特性（可溯源），Schema 必须包含指向原始 WARC 的指针。

**推荐 Schema (JSONL/Parquet)**：

```json
{
  "id": "sha256_of_url",
  "url": "https://example.com/article/123",
  "domain": "example.com",
  "publish_date": "2023-10-25", // 提取的发布时间
  "crawl_date": "2023-11-01",   // 抓取时间
  "lang": "zh",
  "title": "文章标题",
  "content": "# 标题\n\n正文内容(Markdown)...",
  "meta": {
    "source": "common_crawl",
    // 【核心】外挂式 RAG 的溯源指针
    "warc_ref": {
      "dump": "CC-MAIN-2023-50",
      "file": "crawl-data/.../warc.gz",
      "offset": 12345678,
      "length": 4567
    }
  },
  "stats": {
    "char_count": 5000,
    "quality_score": 0.92
  }
}

```

---

## 3.8 本章小结

1. **就近计算**：在 AWS us-east-1 跑计算，利用内网免费传输。
2. **流式优先**：永远使用流迭代器处理 WARC，防止内存溢出。
3. **结构化清洗**：使用 `trafilatura` 等工具保留 Markdown 标题层级，为 Chunking 铺路。
4. **编码容错**：使用 `ftfy` 修复乱码，用 FastText 识别语言。
5. **保留血缘**：在输出数据中记录 WARC 文件路径和 Offset，确保证据可溯源。

---

## 3.9 练习题

每道题请先独立思考，再查看折叠的答案与提示。

### 基础题

**Q1: 成本估算**
假设你需要下载 100TB 的 Common Crawl 数据。
方案 A：在 AWS us-east-1 的 EC2 上下载。
方案 B：在 Google Cloud (GCP) 的虚拟机上下载。
已知 AWS 跨云流量费约为 $0.09/GB。方案 B 会比方案 A 多花多少冤枉钱？

<details>
<summary>点击查看提示与答案</summary>

* **提示**：简单的乘法，注意单位换算。
* **答案**：
100 TB * 1024 GB/TB * $0.09/GB = **$9,216**。
这还只是流量费，没算下载速度慢导致的时间成本。**永远在数据所在地进行计算。**

</details>

**Q2: HTTP Range 请求构造**
CDX 返回 `offset: 1000`, `length: 500`。请写出对应的 HTTP Range Header。

<details>
<summary>点击查看提示与答案</summary>

* **提示**：HTTP Range 是闭区间 [start, end]。
* **答案**：
`Range: bytes=1000-1499`
计算公式：`end = offset + length - 1`。

</details>

**Q3: 为什么 `Content-Length` Header 不可信？**
在解析 WARC 记录时，为什么不能完全依赖 HTTP Header 中的 `Content-Length` 来读取 Payload？

<details>
<summary>点击查看提示与答案</summary>

* **提示**：思考实际网络抓取中可能发生的异常和压缩传输。
* **答案**：
1. **截断**：网络波动可能导致抓取中断，实际接收到的数据少于声明长度。
2. **压缩**：Header 可能声明的是解压后的长度，而传输是 Gzip 压缩的（Transfer-Encoding）。
3. **规范**：WARC 格式自身有 Record 边界定义，解析应以 WARC 结构为准。



</details>

**Q4: WARC, WET, WAT 应该选哪个？**
如果你资源极其有限（单机笔记本），只想做一个简单的英语维基百科问答机器人，最快的方法是下载哪种格式？

<details>
<summary>点击查看提示与答案</summary>

* **提示**：权衡清洗成本与数据质量。
* **答案**：
**WET**。
虽然本章推荐从 WARC 自行清洗以获得最高质量，但如果资源极其有限（MVP 阶段），WET 文件已经剥离了 HTML，是纯文本格式，体积仅为 WARC 的 1/5 左右。

</details>

### 挑战题

**Q5: "时间穿越"陷阱**
你正在清洗数据构建财经新闻 RAG。你发现 WARC Header 里有一个 `WARC-Date: 2023-01-01`。能否直接用这个日期作为文章的发布时间？为什么？

<details>
<summary>点击查看提示与答案</summary>

* **提示**：抓取时间 vs 发布时间。
* **答案**：
**绝对不能。**
`WARC-Date` 是爬虫**抓取该页面**的时间。爬虫可能在 2023 年抓取了一篇 2010 年发布的旧文章。如果用抓取时间当作发布间，RAG 会告诉用户“2010 年的旧闻是 2023 年发生的”，造成严重的事实错误。必须优先提取页面内的 `publish_date` 元数据。

</details>

**Q6: 并发架构设计**
你需要用 Python 处理 1000 个 WARC 文件。使用 `multiprocessing` 库时，每个 Worker 进程处理完一个文件后内存占用都会增加 50MB，最终导致 OOM。如何设计架构来避免这个问题？

<details>
<summary>点击查看提示与答案</summary>

* **提示**：进程的生命周期管理。
* **答案**：
这是 Python 常见的内存碎片/泄漏问题。
**解决方案**：使用 `maxtasksperchild` 参数（在 `Pool` 中设置）。
例如设置 `maxtasksperchild=1`。这意味着每个 Worker 进程在处理完 1 个任务后，会被主进程**强制杀死并重启一个新的进程**。这样可以彻底释放该进程占用的所有内存。

</details>

**Q7: Robots 协议的回溯性合规**
你下载了 CC 数据，其中包含某网站 A 的内容。一个月后网站 A 更新了 `robots.txt` 禁止 AI 抓取。作为合规的 RAG 服务商，你应该怎么做？

<details>
<summary>点击查看提示与答案</summary>

* **提示**：检索时（Query-time）控制。
* **答案**：
1. **定期同步**：维护一个“AI 拒绝列表”域名库。
2. **检索时过滤**：在 RAG 的检索阶段，从召回结果中过滤掉属于这些域名的内容。
3. **物理删除**：后台启动低优先级的清洗任务，从向量库和原始存储中物理删除相关数据（Right to be forgotten）。



</details>

**Q8: 增量处理与 ID 设计**
你的 RAG 系统已经上线。现在 CC 发布了新一个月的 Dump。如何设计 ID 生成策略，使得如果某篇文章内容没变，ID 就不变（避免重复入库），但如果文章更新了，能检测出来？

<details>
<summary>点击查看提示与答案</summary>

* **提示**：确定性 Hash。
* **答案**：
ID 不应是随机 UUID，而应该是 `Hash(URL)`。
**流程**：
1. 新 Dump 进场，计算 `Current_ID = Hash(URL)`。
2. 查询向量库/元数据库是否存在该 ID。
3. **如果存在**：比较 `Hash(New_Content)` 与 `Hash(Old_Content)`。
* 若内容 Hash 一致 -> 跳过。
* 若内容 Hash 不一致 -> 更新记录（Upsert）。


4. **如果不存在**：新增记录。



</details>

---

## 3.10 常见陷阱与错误 (Gotchas)

1. **Gzip 炸弹与截断**
* *现象*：程序卡死不动，或者报错 `EOFError`。
* *原因*：某些文件可能损坏，或者是恶意的“压缩炸弹”（极高压缩比的全 0 文件）。
* *对策*：读取流时必须设置 `max_bytes` 限制。遇到任何解压错误，Catch 住并记录日志，**千万不要让整个进程崩溃**，跳过该 Record 即可。


2. **多语言混合文件**
* *现象*：你过滤了 `lang=zh`，结果发现大量英文内容。
* *原因*：CC 的 WARC 文件是按抓取顺序打包的，**同一个 WARC 文件里包含各种语言的网页**。
* *对策*：必须在 Record 级别（条网页）做语言检测，而不是在文件级别。


3. **DNS 解析超时**（如果使用了错误的库）
* *现象*：使用某些请求库时，虽然是从 S3 下载，但库试图去解析 WARC 里记录的原始 URL 的域名。
* *原因*：某些“智能”的爬虫解析库会尝试联网验证。
* *对策*：确保你的解析代码是完全**离线**的。你只需要处理已经下载下来的字节流，禁止任何对外的新网络请求。


4. **内存中的 "String" 开销**
* *现象*：文本只有 1GB，Python 进程却占了 5GB 内存。
* *原因*：Python 的 Unicode String 对象开销很大。
* *对策*：在处理超大文本时，尽可能使用 `bytes` 处理，直到最后一步再 decode。处理完立即 `del` 变量并手动 `gc.collect()`。
