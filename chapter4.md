# [第 4 章：面向 RAG 的文本切分与向量化——把 CC 语料变成“可检索资产”](https://www.google.com/search?q=chapter4.md)

## 1. 开篇段落

在第 3 章中，我们犹如淘金者，从 Common Crawl (CC) 浩瀚的泥沙（WARC/WET）中筛出了金沙（纯文本）。然而，现在的这些文本只是堆积如山的散乱字符，它们对 LLM 而言是“不可食用”的，对检索系统而言是“不可索引”的。

本章的核心任务是 **Assetization（资产化）**：将非结构化的文本流转化为结构化的、语义独立的**切片（Chunks）**，并其映射到高维向量空间。对于基于 Common Crawl 的「外挂式 RAG」，本章将面临三个独特的挑战：

1. **证据的可溯源性 (Traceability)**：我们构建的是“外挂”索引，必须实现“零信任”机制。每一条检索出的知识，都必须能精准定位到 CC S3 存储桶中具体那个文件的具体字节位置。
2. **Web 文本的碎片化**：网页不同于书籍，充斥着导航、广告和孤立的句子。普通的切分会让内容失去上下文（Context）。
3. **规模与成本的博弈**：CC 数据量极大（亿级 Chunk），错误的切分策略或过大的 Embedding 维度，会导致存储成本呈指数级爆炸。

---

## 2. 文字论述

### 2.1 文本切分（Chunking）：在粒度与语义之间寻找平衡

Common Crawl 的 WET 格式虽然去除了 HTML 标签，但保留了**视觉换行符**。这是我们切分最重要的依仗。Web 数据结构松散，简单粗暴的“按字符数切分”会制造大量语义垃圾。

#### 2.1.1 策略选型：寻找“语义原子”

| 策略 | 原理 | 对 CC/WET 的适用性 | Rule of Thumb |
| --- | --- | --- | --- |
| **Fixed Size (字符硬切)** | 每 500 字切一刀，设重叠。 | **低 (仅兜底)** | 极易切断列表、代码块或跨段落逻辑。仅当文本没有任何换行符时使用。 |
| **Structure-Aware (结构感知)** | 利用 `\n\n` (双换行) 作为天然段落边界。 | **极高** | **首选**。WET 文件中的 `\n\n` 通常代表 `<p>`, `<div>` 等块级元素的边界。 |
| **Recursive (递归切分)** | 先试着按 `\n\n` 切，太长则按 `\n` 切，再太长按 `.` 切。 | **高** | 最稳健的策略。能兼顾段落完整性和 Token 限制。 |
| **Small-to-Big (父子索引)** | 索引小切片（句子级），返回大窗口（段落级）。 | **高 (进阶)** | 效果最好，但**存储成本翻倍**。适合高价值垂直领域，不适合全量 CC。 |

#### 2.1.2 核心技巧：上下文注入 (Context Injection)

Web 文本的个致命弱点是**上下文依赖**。
*例子*：你切分到一个 Chunk：“*价格为 $499，续航提升了 20%。*” —— 如果不看网页标题，检索系统根本不知道这是在说 Pixel 7 还是电动牙刷。

**工程策略：Title 附着**
在切分每一个 Chunk 时，强制将该网页的 `Page Title`（从 WET 头部获取）拼接到 Chunk 头部。

```text
[原始 CC WET 文本流]
URI: ...
Title: 2024年最佳咖啡机推荐
...
(H2) 1. Breville 870
这款机器适合初学者。它自带磨豆机... (Chunk Content)

      || (Structure-Aware Chunking + Header Injection)
      \/

[Chunk 1]
Metadata: {url: ..., title: "2024年最佳咖啡机推荐"}
Body: "2024年最佳咖啡机推荐 > Breville 870 : 这款机器适合初学者。它自带磨豆机..."
       ^__________________________________^
            (注入的全局上下文，显著提升检索相关性)

```

### 2.2 元数据设计：构建“外挂”的锚点

在“外挂式 RAG”架构中，**元数据（Metadata）比向量本身更具战略意义**。
我们遵循 **"Store Pointers, Not Content"** (存指针，不存原文) 的原则。向量库只存索引，正文内容通过指针去对象存储（S3）捞取。

**推荐 Schema 设计：**

| 字段域 | 字段名 | 类型 | 说明 (Why it matters) |
| --- | --- | --- | --- |
| **主键** | `id` | Hash | `SHA256(url + chunk_text)`。用于**天然去重**，防止重复抓取的网页污染索引。 |
| **检索** | `vector` | Float[] | 768 维向量 (推荐)。 |
|  | `lang` | String | ISO 639-1 (en, zh)。用于 Filter，混合语言检索效果很差。 |
|  | `domain` | String | 如 `wikipedia.org`。用于权威源加权。 |
| **物理溯源** | `warc_path` | String | **核心**。S3 路径，如 `crawl-data/.../file.warc.gz`。 |
|  | `warc_offset` | Long | **核心**。WARC 记录的字节起始位置。 |
|  | `warc_len` | Int | **核心**。记录长度。 |

> **架构亮点：零拷贝回溯**
> 只要拥有 `warc_path` + `offset` + `length`RAG 后端就可以利用 **HTTP Range Request** 实时从 AWS S3 读取原始网页（毫秒级），而无需在本地存储 PB 级的 HTML 文件。

### 2.3 Embedding 工程：高吞吐流水线

处理 CC 级别的数据，Embedding 是最耗时（烧 GPU）、最烧钱的环节。

#### 2.3.1 模型选型矩阵

* **多语言 (必选)**：CC 是多语种混合的。必须选用 Multilingual 模型（如 `BGE-M3`, `E5-Large-Multilingual`）。单语模型（如 BERT）处理中文是乱码。
* **维度陷阱**：推荐 **768 维**。这是效果与成本的最佳平衡点。1024+ 维会导致向量库内存开销显著增加。

#### 2.3.2 批处理优化：长度分桶 (Length Bucketing)

**GPU 痛点**：一个 Batch 中如果有一条 512 tokens 的长文和 100 条 10 tokens 的短文，短文会被 Padding 到 512，导致 **95% 的显存和算力在计算 0**。

**优化方案**：
建立一个缓冲池，积累 10,000 条文本后，按长度排序。将长度相近的文本打包成同一 Batch 发送给 GPU。**这通常能提升 30-50% 的吞吐量。**

```mermaid
graph LR
    A[磁盘: Parquet] -->|多进程读取| B(CPU: Tokenizer)
    B -->|Text + Meta| C{内存缓冲池 Buffer}
    C -->|按长度排序 Bucketing| D[GPU Batch]
    D -->|Model.encode| E[向量结果]
    E -->|Bulk Insert| F[向量数据库]

```

### 2.4 向量索引与压缩：亿级数据的生存指南

当向量数量达到 **1 亿（100M）** 级别时，传统的纯内存索引（HNSW）会撑爆服务器内存。

**算一笔账**：
1 亿向量 x 768 维 x 4 Bytes (float32) ≈ **300 GB**。
加上 HNSW 图索引结构，你需要 **500 GB+** 的内存。这对于大多数项目是不可接受的。

**推荐方案：**

| 方案 | 描述 | 成本 | 精度 | 适用场景 |
| --- | --- | --- | --- | --- |
| **IVF-PQ (乘积量化)** | 将 float32 压缩为 int8 或更小。内存占用减少 10-30 倍。 | **低** | 中 (需 Rerank) | **CC 全量数据的首选**。 |
| **DiskANN (磁盘索引)** | 索引存 NVMe SSD 上，内存只存导航点。 | **中** | 高 | 追求高性能且数据量巨大 (10亿+) 时。 |
| **HNSW (纯内存)** | 全内存加载。 | **极高** | 极高 | 仅限小规模 (<1000万) 或土豪。 |

---

## 3. 本章小结

1. **切分决定上限**：优先使用 **Structure-Aware (结构感知)** 切分，并务必实施 **上下文注入 (Header Injection)**，防止碎片化文本不可检索。
2. **外挂的本质是“指针”**：利用 `warc_path` + `offset` 建立指向 Common Crawl S3 的链接，实现**存算分离**。
3. **工程决定下限**：Embedding 阶段必须使用 **Length Bucketing** 策略来压榨 GPU 性能。
4. **成本意识**：面对亿级数据，**PQ 量化** 或 **DiskANN** 是必须考虑的存储压缩手段。

---

## 4. 练习题

### 基础题

**Q1: 在 Python 中计算 Chunk 长度时，为什么严禁使用 `len(text)`？**
*提示：Token 与字符的关系，以及模型的截断行为。*

<details>
<summary>点击展开答案</summary>
Embedding 模型（如 BERT）的输入限制是 **Tokens**（词元），而非字符。
中文 1 字符 ≈ 0.7~1 Token，英文 1 单词 ≈ 1.3 Tokens。
如果用 `len(text) &lt; 512` 截断，可能导致实际 Token 数超过模型上限（如 512），模型会**静默截断（Silent Truncation）**，导致 Chunk 后半段信息（虽然存在数据库里）从未被向量化，永远无法被搜到。
必须使用 `len(tokenizer.encode(text))`。
</details>

**Q2: 为什么 WET 文件中的 offset 不能直接用于 HTTP Range Request？（核心坑点！）**
*提示：WET 文件本身也是压缩的，且它只是转换后的文本。*

<details>
<summary>点击展开答案</summary>
这是一个经典的 Common Crawl 陷阱。
WET 文件中的 Offset 是指该记录在 **WET 压缩包** 中的位置。
而我们需要回溯的是 **原始 HTML**（即 WARC 文件）。
**正确做法**：WET 记录头中通常包含 `WARC-Refers-To` 指向原始 WARC 的 UUID，你需要通过 CDX 索引（Index）查找该 URL 对应的 **WARC Filename** 和 **WARC Offset**。直接用 WET 的 offset 去请求 WARC 文件会得到乱码。
</details>

**Q3: 成本估算：10 亿向量 (768维)，如果使用 PQ64 (压缩到64字节) 存储，仅向量数据需要多少内存？**

<details>
<summary>点击展开答案</summary>
1,000,000,000 * 64 bytes = 64 GB。
相比原始 float32 的 3TB，这是单台高配服务器（128G/256G RAM）完全可以承受的。
</details>

### 挑战题

**Q4 (场景设计): "幽灵数据"处理。CC 数据是静态快照，但 Web 是动态的。用户搜到了结果，点击查看原文时发现 S3 上的 WARC 记录解压失败，或者该段数据已损坏。请设计一个 Fallback 机制。**

<details>
<summary>点击展开答案</summary>
**双层证据链设计**：

1. **Layer 1 (S3 WARC)**: 优先尝试 Range Request 获取原始 HTML。这是“黄金证据”。
2. **Layer 2 (Snippet / WET Cache)**: 如果 Layer 1 失败（网络超时/文件损坏/解压错），回退到展示 **Text Snippet**。
* *实现*：在向量库 Metadata 中存储 200 字符的摘要；或者构建一个低成本的 KV 存储（如 RocksDB/S3-Parquet），存储 `Hash(ID) -&gt; Full_WET_Text`。这比存 HTML 便宜得多，且能保证至少有文本可看。
</details>



**Q5 (清洗算法): 如何利用 Embedding 向量本身来清洗 "SEO Spam"（关键词堆砌的垃圾页）？**
*提示：垃圾内容的向量分布特征。*

<details>
<summary>点击展开答案</summary>
**基于密度的语义去噪**：

1. SEO Spam（如博彩、假货广告）的内容往往是高度重复的关键词堆砌。
2. 在向量空间中，这些 Chunk 会聚集成**极高密度**的簇（Cluster）。
3. **操作**：对数据采样做 K-Means。计算 Cluster 的平均内部距离。如果你发现某个 Cluster 包含 10万个点且距离极近，人工抽检中心点。确认是 Spam 后，将该 Cluster 及其附近的向量全部剔除。
</details>

**Q6 (工程实战): 你的 Embedding 模型支持 512 Tokens，但你发现大量高质量的 CC 文本（如深度文章）长度在 1000-2000 Tokens。如果不使用“父子索引”，最经济的切分策略是什么？**
*提示：滑动窗口与主键设计。*

<details>
<summary>点击展开答案</summary>
**带重叠的滑动窗口 (Sliding Window with Overlap)**。

1. 将长文切分为 [0-512], [400-912], [800-1312]...
2. **关键点**：这几个 Chunk 共享同一个 `doc_id` 或 `url`。
3. **结果去重**：在检索召回 Top-K 时，如果返回了同一篇文章的多个片段，利用 `doc_id` 进行**折叠（Collapsing）**，只展示得分最高的那一个片段，或者在 UI 上将它们合并展示，避免单一来源霸屏。
</details>

---

## 5. 常见陷阱与错误 (Gotchas)

### 5.1 **致命陷阱：WET Offset vs. WARC Offset**

这是本章最重要的 Gotcha。

* **现象**：你解析 WET 文件，拿到了 `WARC-Refers-To` 指向的 ID，也拿到了当前 WET 记录的 offset。你试图用个 offset 去下载原始 HTML，结果全是乱码。
* **真相**：WET 文件本身是 WARC 的衍生品，它有自己的 offset。**WET Offset ≠ WARC Offset**。
* **Fix**：如果你需要回溯 HTML，必须在处理流水线中查询 **CDX 索引** 或解析 **WAT** 文件，找到该 URL 对应的 `WARC-Filename` 和 `WARC-Offset`，并将这些值存入元数据。**不要相信 WET 文件里的位置信息能指向 HTML。**

### 5.2 `\x00` (Null Byte) 炸弹

* **现象**：清洗代码跑得好好的，写入 PostgreSQL 或 Parquet 时报错，或者字符串被截断。
* **原因**：Web 抓取内容中常包含二进制零字节 `\x00`。C 语言底层（包括 Postgres, Arrow）将其视为字符串结束符。
* **Fix**：入库前必须全局替换：`text.replace('\x00', '')`。

### 5.3 忽略了 L2 归一化 (Normalization)

* **现象**：使用 Dot Product (点积) 检索，发现长文本总是排在前面，或者分数异常大。
* **原因**：只有当向量模长为 1 时Dot Product 才等价于 Cosine Similarity。
* **Fix**：Embedding 输出后，务必执行 `v = v / np.linalg.norm(v)`。这是保证检索相关性最重要的一步。
