# 第 2 章：CC 数据完整细节——格式、目录、路径规则与获取方式（核心）

## 2.1 开篇段落

在构建“外挂式 RAG”之前，我们必须先看懂“米仓”里的“米”究竟是如何堆放的。Common Crawl (CC) 绝非一个简单的 FTP 服务器，而是一个结构严谨、按时间分层、采用特定压缩策略的 **PB 级对象存储架构**。

对于 RAG 工程师而言，最大的挑战不在于“如何下载”，而在于**“如何不下载”**。许多初学者试图下载全量 WARC 文件（单月数据可能超过 100TB），结果导致存储成本爆炸且处理缓慢；或者因为不了解 Gzip 的多流（Multi-stream）特性，无法实现高效的随机读取（Random Access），使得外挂”架构名存实亡。

本章将带你进行一次“深度潜水”。我们将解剖 CC 的目录结构，对比 WARC/WET/WAT 的二进制差异，详细解读 CDX 索引与 Parquet 列存索引的工作原理，并掌握 **Range Request** 这一核心技术。学完本章，你将具备一种“透视”能力：仅凭一个 URL 或时间段，就能在脑海中构建出它在 AWS S3 上的精确坐标，并制定出最低成本的数据摄取策略。

---

## 2.2 数据分发位置与访问协议

CC 的数据托管在 AWS S3 的公开数据集桶（Public Dataset）中。理解访问协议直接决定了你的**吞吐量**和**账单金额**。

### 1. 核心数据源：AWS S3 Public Dataset

这是生产环境的唯一选择。

* **Bucket URI**: `s3://commoncrawl/`
* **Region**: `us-east-1` (N. Virginia, 美国弗吉尼亚北部)
* **认证**: 支持匿名访问（`no-sign-request`），但在大规模工程中通常配置 AWS 凭证以利用更高的 API Quota。

### 2. 费用陷阱与数据引力”原则 (Rule of Thumb)

> **⚠️ 警告：跨区域流量费 (Data Egress Fees)**

* **✅ 免费场景**：你的计算节点（EC2, Lambda, EMR）位于 AWS `us-east-1` 区域内。此时数据传输费用为 0，只收取极低的 S3 API 请求费。
* **❌ 收费场景**：你从 Google Cloud、阿里云、或者**本地电脑**直接下载 `s3://` 数据。AWS 会向你收取昂贵的出网流量费（约 $0.09/GB）。下载 10TB 数据可能产生约 900 美元的账单。

> **Rule of Thumb (经验法则)**
> * **开发/调试**：可以使用 HTTPS 镜像 (`https://data.commoncrawl.org/`) 下载少量 (<5GB) 文件到本地。
> * **生产/清洗**：**必须**把计算搬到数据旁边（即在 `us-east-1` 开机器）。永远不要试图把 PB 级数据搬回你自己的机房。
> 
> 

---

## 2.3 目录结构与路径解剖

CC 数据是按 **Crawl (抓取任务)** → **Segment (任务分段)** → **Shard (文件分片)** 三级组织的。每次抓取被赋予一个唯的 **Crawl ID**。

### 目录层级 ASCII 详解

```text
s3://commoncrawl/
├── crawl-data/                       <-- [一级] 核心数据仓库
│   └── CC-MAIN-2024-10/              <-- [二级] Crawl ID (格式: CC-MAIN-YYYY-WW)
│       ├── segments/                 <-- [三级] 任务分段目录
│       │   ├── 1707947470452.18/     <-- [Segment ID] 时间戳形式，包含约 100+ 个目录
│       │   │   ├── warc/             <-- [四级] 原始数据 (Web ARChive)
│       │   │   │   └── CC-MAIN-....warc.gz    <-- [Shard] 实际数据文件
│       │   │   ├── wet/              <-- [四级] 纯文本 (Extracted Text)
│       │   │   ├── wat/              <-- [四级] 元数据 (Metadata)
│       │   │   └── robotstxt/        <-- [四级] 抓取时的 robots.txt
│       ├── warc.paths.gz             <-- [清单] 包含本次 Crawl 所有 WARC 文件的相对路径
│       ├── wet.paths.gz              <-- [清单] WET 文件路径列表
│       └── wat.paths.gz              <-- [清单] WAT 文件路径列表
└── cc-index/                         <-- [索引] 全局索引数据
    ├── collections/CC-MAIN-2024-10/  <-- CDX 文本索引 (行式)
    └── table/cc-main/warc/           <-- Parquet 列式索引 (推荐 RAG 使用)

```

### 关键组件解析

1. **Crawl ID (`CC-MAIN-YYYY-WW`)**: 标识一次全网抓取。`WW` 是该年的第几周（注意：不是月份）。
2. **Segment**: 爬虫调度单元。一个 Segment 内的网页通常是同一时间段抓取的，但**域名是打散的**。同一个网站（如 `example.com`）的页面可能散落在不同的 Segment 中。
3. **Paths 文件 (`warc.paths.gz`)**: 这是大规模批处理的**地图**。如果你要遍历整个快照，第一步就是下载这个列表。它是一个纯文本文件，每一行是一个 `.warc.gz` 的相对路径。

---

## 2.4 数据格式“三剑客”：WARC vs WET vs WAT

这是构建 RAG 数据管道前必须做的第一个选择题。CC 对同一个网页会生成三种不同格式的文件，它们互为镜像。

### (1) WARC (Web ARChive) - “原始母带”

符合 ISO 28500 标准。它是 RAG 数据清洗的源头，包含了爬虫与服务器交互的完整 HTTP 请求与响应。

* **结构**: Header + HTTP Response Header + **HTML Source Code**。
* **RAG 价值**: **高（生产级首选）**。
* **理由**: 只有 WARC 保留了 HTML 结构。RAG 清洗往往需要识别标题（`<h1>`）、正文（`<p>`）、表格（`<table>`）甚至利用 `div class="content"` 来去除广告。这些信息在纯文本中都会丢失。

### (2) WET (Web Extracted Text) - “去骨纯肉”

CC 官方预先提取的纯文本文件。

* **结构**: Header + **Plain Text**。
* **RAG 价值**: **中（快速原型首选）**。
* **理由**: 适合快速冷启动。体积小（约 WARC 的 1/5），无需处理 HTML 解析。但**噪音较多**（包含导航栏、脚），且**结构丢失**（无法区分标题和正文），难以做高质量的语义分块（Chunking）。

### (3) WAT (Web Archive Transformation) - “元数据骨架”

计算后的 JSON 格式，提取了页面的元数据、HTTP 头和链接结构，但不包含正文。

* **RAG 价值**: **辅助级（过滤器）**。
* **理由**: **“下载前过滤”**。你可以先下载体积极小的 WAT，筛选出“中文、属于科技类域名、非 404”的 URL 列表，然后再去下载对应的 WARC 片段。

---

## 2.5 核心技术：索引与“外挂式”读取

如果说 WARC 是书库，索引就是目录卡片。要在 PB 级数据中找到特定网页，必须依赖索引。

### 1. Parquet 列式索引 (The Modern Way)

位于 `s3://commoncrawl/cc-index/table/`。这是一个可以用 SQL (AWS Athena / Spark SQL) 查询的索引表。

* **场景**: "找出所有 `.cn` 结尾、且内容包含 '人工智能' 关键词的网页坐标"。
* **核心字段**:
* `url`: 网页地
* `warc_filename`: 文件路径
* `warc_record_offset`: **绝对关键**。该网页在压缩文件中的起始字节位置。
* `warc_record_length`: 该记录的压缩长度。



### 2. Multi-stream Gzip 与 Range Request

CC 的 `.gz` 文件采用了 **Multistream Gzip** 格式。这意味着文件是由成千上万个独立的 Gzip 块拼接而成的，每个 WARC Record 都是一个独立的压缩单元。

**“外挂式 RAG”的核心工作流**:

1. **Index**: 通过 Parquet 索引查到目标网页的 `{filename, offset, length}`。
2. **Request**: 向 S3 发送 `Range: bytes=Offset-(Offset+Length-1)` 的 HTTP 请求。
3. **Decode**: S3 仅返回这几 KB 的数据。由于它是独立的 Gzip member，可以直接解压，无需下载整个 1GB 文件。
4. **Result**: 实现了**Zero-Storage**（零本地存储）的原始数据回溯。

---

## 2.6 重要的“边界条件”

在工程落地时，以下细节决定成败：

1. **Truncation (截断)**：
* 为了防止恶意陷阱（如限大的网页），CC 会截断超大网页（通常限制在 1MB 左右）。
* **标志**: WARC Header 中会有 `WARC-Truncated` 字段。RAG 解析器需具备容错能力，因为 HTML 标签可能未闭合。


2. **Double Compression (双重压缩陷阱)**：
* WARC 文件本身是 Gzip 的。解压后，里面的 HTTP Payload 可能**依然是压缩的**（如果源站返回了 `Content-Encoding: gzip`）。
* **对策**: 解析 WARC 后，必须检查内部的 HTTP Header，必要时进行二次解压。


3. **Encoding Hell (编码地狱)**：
* HTTP Header 说它是 UTF-8，HTML Meta 说它是 GB2312，实际内容可能是 Shift-JIS。
* **对策**: 永远不要轻信 Header。对于 WARC 提取的二进制流，始终使用专门的库（如 `cchardet`）进行内容探测。



---

## 2.7 本章小结

1. **物理存储**: `Crawl` > `Segment` > `Shard (File)`。
2. **成本铁律**: 计算资源必须部署在 AWS `us-east-1`，否则流量费无法承受。
3. **精准打击**: 利用 **Parquet 索引** + **HTTP Range Request** 实现“只取一瓢”的数据摄取，这是 Sidecar RAG 的物理基础。
4. **格式选型**: MVP 用 WET，生产环境咬牙用 WARC 以换取更高的数据质量。

---

## 2.8 练习题

### 基础题 (熟悉材料)

**练习 2.1：Range Header 计算**

> 假设索引显示某网页位于文件 A，`offset=1000`，`length=500`。请写出 HTTP GET 请求中 Range Header 的具体值。
> *(提示：HTTP Range 是闭区间)*

<details>
<summary>点击查看答案</summary>
**答案：`Range: bytes=1000-1499**`

* **解析**: End = Start + Length - 1 = 1000 + 500 - 1 = 1499。

</details>

**练习 2.2：格式辨析**

> 你的 RAG 系统需要专门针对“编程教程”类网站优化，你需要保留网页中的 `<pre><code>` 块结构以提取代码。WET 格式能满足需求吗？为什么？

<details>
<summary>点击查看答案</summary>
**答案：不能。**

* **解析**: WET 去除了所有 HTML 标签，代码块会变成普通文本，缩进通常会混乱，且无法区分哪部分是代码，哪部分是正文。必须使用 WARC。

</details>

**练习 2.3：路径推演**

> 已知 Crawl ID 为 `CC-MAIN-2023-40`。请问该次抓取的 `warc.paths.gz` 文件位于 S3 的什么路径下？

<details>
<summary>点击查看答案</summary>
**答案**: `s3://commoncrawl/crawl-data/CC-MAIN-2023-40/warc.paths.gz`
</details>

### 挑战题 (工程思考)

**练习 2.4：成本估算 (Fermi Problem)**

> 你在上海的办公室里写了一个脚本，多线程下载 CC 的 WET 数据到本地硬盘。脚本跑了一晚上，下载了 5TB 数据。假设 AWS 跨洋传输费率为 $0.09/GB。你今晚大概花了多少钱？相比之下，在 AWS `us-east-1` 开一台 EC2 (假设 $0.1/小时) 跑一晚上的成本大概是多少？

<details>
<summary>点击查看答案</summary>
**答案：**

1. **本地下载**: 5 * 1024 GB * $0.09 ≈ **$460.8 USD**。这是一个昂贵的错误。
2. **AWS EC2**: 流量免费。计算费 ≈ 10小时 * $0.1 = **$1 USD**。

* **结论**: 永远把计算移动到数据旁边。

</details>

**练习 2.5：架构设计 ("外挂式" 溯源)**

> 为了实现“外挂式 RAG”，我们只存储向量索引，不存原始文本。当用户询问来源时，我们需要提供原始网页快照。但原链接（Live Web）可能已经 404 或内容变更。
> 利用 CC 的特性，如何设计一个不占用自己存储空间的溯源 API？

<details>
<summary>点击查看答案</summary>
**答案思路：**

1. **索引阶段**: 在构建向量库时，在 Metadata 中存储 CC 的坐标信息：`{cc_filename, cc_offset, cc_length}`。
2. **API 实现**: 当请求 `/evidence?doc_id=xxx` 时：
* 后端读取坐标信息。
* 向 S3 发起 HTTP GET (Range: bytes=...)。
* 将获取到的压缩流解压，提取 HTML。
* 返回给前端。


3. **优势**: 实现了 **Zero-Storage** 的原始数据归档，完全依赖 CC 作为外挂存储。

</details>

**练习 2.6：去重策略设计**

> 你的 RAG 系已经索引了 `CC-MAIN-2023-40`。现在 `CC-MAIN-2023-50` 发布了。很多网页在两个版本中都存在且未变动。如何利用 CC 提供的元数据，设计一个流程，确保你只下载和处理**新增或变动**的网页？

<details>
<summary>点击查看答案</summary>
**答案思路**:

1. **利用 Digest**: CC 索引中包含 `digest` (内容 SHA-1) 字段。
2. **比对逻辑**:
* 加载新版 Index。
* 查询你的 RAG 数据库中是否已存在该 URL。
* 如果 URL 存在，对比新旧 `digest`。
* 如果 `digest` 相同 -> **跳过** (内容未变)。
* 如果 `digest` 不同 -> **下载并更新**。
* 如果 URL 不存在 -> **下载并新增**。



</details>

---

## 2.9 常见陷阱与错误 (Gotchas)

| 陷阱类型 | 现象描述 | 调试/解决技巧 |
| --- | --- | --- |
| **Offset 偏移量错误** | 使用 Range Request 下载后解压失败，报错 "Not in Gzip format"。 | CDX 中的 `offset` 指向的是 Gzip Member 的**起始字节**。确保你的 Range 是从这个字节开始。Python 的 `gzip` 模块对多流支持不好，建议使用专门的 `warcio` 库。 |
| **Soft 404 的误导** | CDX 显示 200，但索引内容是“Page Not Found”。 | 很多网站在商品下架时仍返回 200 OK。**对策**：建立“软 404 关键词词表”（如 "无此商品"），在文本提取阶段二次校验。 |
| **忽略 Content-Encoding** | 从 WARC payload 提取出的全是乱码。 | WARC 记录的是原始字节流。如果服务器返回了 `Content-Encoding: gzip`，你需要先对 Payload 进行解压。不要以为解压了 WARC 文件就万事大吉了。 |
| **URL 归一化 (SURT)** | 在 CDX 查不到 `www.google.com`。 | CC 索引使用 SURT 格式：`com,google,www)/`。查询前必须进行 URL 转换。 |
