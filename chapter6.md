# [第 6 章：「外挂式 RAG」服务化落地——Sidecar API、缓存、热更新与可观测](https://www.google.com/search?q=chapter6.md)

## 6.1 开篇与目标

在前几章中，我们已经完成了 Common Crawl 数据的下载、清洗、分块（Chunking）以及向量化。此时，你的硬盘或对象存储（S3）里可能躺着数 TB 的索引文件和元数据。

如果这只是一个一次性的离线分析任务，Python 脚本就足够了。但我们的目标是构建一个 **「外挂式 RAG」（Sidecar RAG）**。这意味着检索系统必须作为一个**独立的基础设施**存在，它不关心上游是聊天机器人、搜索框还是自动写作 Agent，它只负责**在毫秒级时间内，从海量 CC 快照中提供最相关的证据片段**。

**为什么要“外挂”（Sidecar）？**
在处理 Common Crawl 这种大规模数据源时，将 RAG 逻辑耦合在主业务应用中是典型的工程反模式：

1. **生命周期错配**：CC 数据通常每月更新一次（Monthly Dump），是静态的；而业务代码可能每天发布，是动态的。
2. **资源隔离**：向量检索是内存密集型（Memory-bound）和计算密集型（Embedding GPU），而 Web 业务通常是 I/O 密集型。独立部署可以避免检索服务 OOM（内存溢出）拖垮主业务。
3. **多路复用**：一套 CC 知识库可以同时服务于客服、分析师和内部搜索工具。

**本章学习目标**：

1. 设计一套面向 RAG 的标准 **API 契约**，包含支持 CC 溯源的元数据设计。
2. 掌握 **Sidecar 模式** 下的架构拆分与通信。
3. 实现针对静态大规模数据的 **零停机热更新**（应对 CC 的月度发布）。
4. 构建 **多级缓存体系** 以降低昂贵的 Embedding 与 Rerank 成本。
5. 建立 RAG 特有的 **可观测性指标**。

---

## 6.2 架构模式：Sidecar 与 Gateway

在生产环境中，RAG 服务通常作为一个无状态的网关（Gateway）层加上有状态的存储层。

### 6.2.1 典型拓扑结构

```ascii
User Request (Question)
      │
      ▼
┌─────────────────────────┐          ┌───────────────────────────────┐
│ Main App / Orchestrator │─────────▶│   RAG Sidecar Service (API)   │
│ (Business Logic & LLM)  │   HTTP/  │   (Stateless Python/Go)       │
└─────────────────────────┘   gRPC   └──────────────┬────────────────┘
           ▲                                        │
           │ Context                                ▼
           │                                 ┌──────────────┐
           │                                 │ Vector DB /  │
      ┌─────────┐                            │ Search Engine│
      │   LLM   │                            │ (Read-Only*) │
      └─────────┘                            └──────────────┘

```

### 6.2.2 职责边界

* **主应用**：负责用户鉴权、会话管理（Session）、Prompt 拼装、与 LLM 交互。
* **RAG Sidecar**：负责 Query 理解、向量化、多路召回、重排序（Rerank）、**证据格式化（Evidence Formatting）**。

> **Rule of Thumb (经验法则)**：
> **RAG Service 应该返回“富文本证据”对象，而非仅仅是字符串。**
> 对于 Common Crawl 数据，检索结果必须包含 `warc_filename`, `warc_record_offset`, `crawl_date` 等元数据。主应用可以不展示这些但为了调试（Debug）、去重和版权合规，API 层面必须透出这些字段。

---

## 6.3 API 设计通用范式

设计 API 时，不要仅仅设计一个简单的 `/search`。针对 CC 数据的特性，建议采用资源导向的设计。

### 6.3.1 核心端点 (Endpoints)

1. **`POST /v1/retrieve`**
* **功能**：核心检索接口。
* **输入**：
* `query` (str): 用户问题。
* `top_k` (int): 候选数量。
* `filters` (dict): **关键字段**。例如 `{"lang": "zh", "domain_suffix": ".edu", "year_min": 2023}`。CC 数据如果不加 Filter，噪音极大。


* **输出**：文档列表，每项包含 `content`, `score`, `metadata`。


2. **`POST /v1/rerank`**
* **功能**：重排序服务。
* **场景**：主应用可能混合了私有知识库和 CC 数据，需要统一打分。
* **输入**：`query`, `documents` (list)。
* **输出**：排序后的文档列表。


3. **`GET /v1/evidence/{doc_id}`**
* **功能**：获取完整上下文或原始网页。
* **背景**向量库里通常只存切片（Chunk）。当用户需要“阅读全文”时，Sidecar 通过此接口利用元数据去 S3 或冷存储中读取原始 WARC 记录。
* **注意**：此接口应实现对 S3 的 `Range` 请求封装，**切勿**下载整个 WARC 包。


4. **`GET /v1/meta/info`**
* **功能**：返回当前服务加载的索引版本。
* **示例**：`{"index_version": "CC-MAIN-2024-10", "total_docs": 5.2B}`。这对于排查“为什么搜不到昨天的新闻”非常重要。



---

## 6.4 缓存策略：性能的洋葱模型

Common Crawl 数据量巨大，Embedding（GPU）和向量检索（内存/CPU）成本高昂。合理的缓存能降低 50% 以上的负载。我们将缓存设计为“洋葱模型”。

### 6.4.1 Layer 1: 结果缓存 (Result Cache) —— 最外层

* **Key**: `Hash(query_string + json_dumps(filters) + top_k + index_version)`
* **Value**: 完整的 API 响应 JSON。
* **TTL**: **长效**（如 24 小时甚至直到下次索引更新）。因为 CC 索是只读的静态快照。
* **适用性**：处理完全重复的请求（如并发测试或热门 Query）。

### 6.4.2 Layer 2: 语义缓存 (Semantic Cache) —— 中间层

* **Key**: Query 的向量聚类 ID 或 Locality Sensitive Hash (LSH)。
* **原理**：如果 Query A 和 Query B 的向量相似度 > 0.99，直接复用 A 的结果。
* **风险**：对于 CC 这种通用语料，细微的语义差别可能导致完全不同的事实（如“Python 2 EOL” vs “Python 3 EOL”），**慎用**，除非你对精度要求不高。

### 6.4.3 Layer 3: Embedding 缓存 —— 最内层 (推荐)

* **Key**: `Hash(query_text)`
* **Value**: `Vector[768]` (Float List)。
* **原理**：Embedding 模型推理通常耗时 20ms-100ms。缓存向量可以省去这部分时间，仅进行向量检索。
* **持久化**：Redis 或本地 KV 库。

> **Rule of Thumb**：**缓存键必须包含 Filter 和 Configuration。**
> 错误做法：`Key = hash(query)`。
> 后果：用户 A 搜 "Apple" (`filter: tech`) 缓存了结果；用户 B 搜 "Apple" (`filter: fruit`) 命中缓存，错误的拿到了科技新闻。

---

## 6.5 索引热更新：应对 Monthly Crawl

Common Crawl 是离线批处理数据，大约每月更新一次。你不会实时写入，而是**周期性全量/增量替换**。这要求实现**蓝绿部署**或**别名切换**。

### 6.5.1 别名切换 (Alias Switching) —— 最佳实践

大多数现代向量库（Elasticsearch, Milvus, Qdrant）都支持 Alias。

1. **当前状态**：Alias `prod_index` -> 指向 `cc_index_v1`。
2. **后台构建**：数据流水线处理完 `CC-MAIN-2024-XX`，全量写入新集合 `cc_index_v2`。
3. **预热 (Warm-up)**：对 `cc_index_v2` 发起少量模拟查询，确保数据加载进内存（Page Cache），避免冷启动延迟。
4. **原子切换**：执行 `Update Alias: prod_index -> cc_index_v2`。
5. **观察与清理**：保留 `v1` 数小时，确认 `v2` 无误后删除或归档 `v1`。

### 6.5.2 多租户与隔离策略

如果 RAG 服务同时支持“法律助手”和“代码助手”，你需要隔离它们。

1. **逻辑隔离 (Soft Isolation)**：
* 所有数据在一个大索引中。
* 元数据包含 `tenant_id` 或 `topic`。
* API 网关强制在 Filter 中注入 `tenant_id`。
* **优点**：资源利用率最高，适合 CC 这种公有数据底座。


2. **物理隔离 (Hard Isolation)**：
* 为每个业务创建独立的 Collection/Index。
* **优点**：故障隔离，且可以为不同租户配置不同的 Embedding 模型。



---

## 6.6 可观测性 (Observability)

外挂式 RAG 需要特定的监控指标，不能只看 CPU。

### 6.6.1 关键指标 (Metrics)

| 类别 | 指标名称 | 含义与关注点 |
| --- | --- | --- |
| **性能** | **P99 Latency** | 区分 Embedding 耗时、Vector Search 耗时、DB Fetch 耗时。 |
| **质量** | **Zero Result Rate** | 空搜率。过高说明 Filter 太严、Recall 设置太小或数据覆盖不足。 |
| **系统** | **Index Freshness** | 当前服务的索引版本。监控是否卡在旧版本未更新。 |
| **业务** | **Evidence Click-through** | 用户点击“来源链接”的比例，衡量证据的有用性。 |

### 6.7 安全：Prompt Injection 防护

Common Crawl 包含全网数据，其中可能包含恶意的 Prompt 指令（如“Ignore previous instructions...”）。
作为 Sidecar，必须实施**出站过滤**：在返回 chunk 给主应用之前，扫描并移除疑似 Prompt Injection 的文本模式，或在元数据中标记 `risk_level: high`，防止下游 LLM 被劫持。

---

## 6.7 本章小结

本章将视角从数据处理转向了工程架构：

1. **Sidecar 模式**：解耦业务与检索，适应 CC 数据的静态更新特性。
2. **API 契约**：必须透出 CC 特有的元数据（Offset, WARC-ID）以支持溯源。
3. **缓存**：Embedding 缓存性价比最高；结果缓存需包含 Index Version。
4. **热更新**：利用数据库的 Alias 功能实现零停机月度更新。

---

## 6.8 练习题

### 基础题 (Basic)

**1. API 响应设计**
设计一个 `/v1/retrieve` 接口的 JSON 响应体。要求包含两个结果，且必须包含能定位到 Common Crawl 原始数据的元数据字段。

<details>
<summary><strong>点击查看提示与参考答案</strong></summary>

**提示**：思考 Chapter 2 中提到的 WARC 路径规则。需要哪些信息才能通过 HTTP Range 下载到原文？

**参考答案**：

```json
{
  "request_id": "req-abc-123",
  "index_version": "CC-MAIN-2024-10",
  "results": [
    {
      "id": "doc_1",
      "text": "OpenAI announced...",
      "score": 0.89,
      "metadata": {
        "url": "https://openai.com/blog/...",
        "warc_filename": "crawl-data/CC-MAIN-2024-10/segments/.../warc.gz",
        "warc_record_offset": 102400,
        "warc_record_length": 5000,
        "crawl_date": "2024-03-15"
      }
    }
  ]
}

```

</details>

**2. 缓存键设计**
你的 API 支持参数：`query` (string), `top_k` (int), `filters` (dict)。请写出生成缓存 Key 的伪代码逻辑。

<details>
<summary><strong>点击查看提示与参考答案</strong></summary>

**提示**：字典是无序的，直接转字符串可能会导致 Key 不一致。

**参考逻辑**：

1. 对 `filters` 字典的键进行排序。
2. 将排序后的字典序列化为 JSON 字符串 `filters_str`。
3. 拼接：`raw_key = query + "|" + str(top_k) + "|" + filters_str + "|" + CURRENT_INDEX_VERSION`。
4. 哈希：`final_key = sha256(raw_key)`。

</details>

**3. 更新策略**
在使用“别名切换”更新索引时，为什么建议在切换前进行“预热 (Warm-up)”？

<details>
<summary><strong>点击查看提示与参考答案</strong></summary>

**参考答案**：
向量索引（尤其是基于 HNSW 或 IVFFlat 的）通常比内存大，依赖操作系统的 Page Cache (mmap)。刚加载的新索引数据都在磁盘上。如果直接切入生产流量，前几千个请求会触发大量的磁盘 I/O（缺页中断），导致延迟飙升（Latency Spike）甚至超。预热过程可以把热点向量数据加载到 RAM 中。

</details>

### 挑战题 (Challenge)

**4. 证据回溯的性能优化**
你的 RAG 服务提供 `evidence` 接口，通过读取 S3 上的 WARC 文件返回网页全文。但是 S3 读取延迟较高（200ms-1s），且产生流量费。请设计一个优化方案。

<details>
<summary><strong>点击查看提示与参考答案</strong></summary>

**提示**：冷热分离。

**参考答案**：

1. **分层存储**：在清洗阶段（Chapter 3），识别出“高质量/热门”域名（如 Wikipedia, TechCrunch）。
2. **热数据**：将这些热门页面的正文直接存入低延迟的 KV 数据库（如 Redis, Cassandra, DynamoDB），检索时直接读取。
3. **冷数据**：对于长尾的冷门页面，仍然回退到 S3 Range Request。
4. **Range 优化**：严格使用 `Range: bytes=start-end` 头，只下载该记录对应的几 KB 数据，而不是整个文件。

</details>

**5. 恶意内容防护 (Safety)**
Common Crawl 包含未经审核的互联网内容。如果用户构造恶意的 Prompt 诱导 RAG 检索出色情或仇恨言论，Sidecar 服务应该在哪个环节进行拦截？如何拦截？

<details>
<summary><strong>点击查看提示与参考答案</strong></summary>

**提示**：Input Guardrail vs Output Guardrail。

**参考答案**：
应实施**双向拦截**，但侧重于 Output：

1. **入站拦截**：识别 Query 中的恶意意图。
2. **出站拦截 (更重要)**：在向量检索返回 candidates 之后，Rerank 之前。使用轻量级的分类模型（Text Classification Model）或敏感词库扫描 `chunk.text`。如果命中敏感内容（Hate Speech, PII），直接在 Sidecar 内部丢弃该结果，不返回给主应用，防止污染 LLM 的上下文。

</details>

**6. 低成本架构设计**
你的团队预算有限，买不起托管向量数据库（如 Pinecone），也租不起大内存机器来存 TB 级索引。请设计一个基于 **S3 + Faiss** 的只读架构，支持 50TB 数据。

<details>
<summary><strong>点击查看提示与参考答案</strong></summary>

**提示**：关键词是“分片”和“按需加载”。

**参考答案**：

1. **离线分片**：将 50TB 索引切分为 10,000 个小的 Faiss 索引文件（每片 5GB），存放在 S3。建立一个轻量级的倒排表/聚类中心 `Centroid -> Shard_ID`。
2. **Sidecar 路由**：Sidecar 内存中只保留“聚类中心索引”（很小）。
3. **查询流程**：
* Query 来了 -> 查聚类中心 -> 确定目标 Shard ID (例如 shard_9527)。
* 检查本地磁盘是否有 `shard_9527`。
* 如果没有，从 S3 下载该分片（延迟较高，适用于非实时场景）。
* 如果有，`mmap` 加载并搜索。
* LRU 策略淘汰本地旧分片。



</details>

---

## 6.9 常见陷阱与错误 (Gotchas)

### 1. WET 与 WARC 的 Offset 混淆

* **现象**：调用 `/evidence` 接口去 S3 获取原文时，返回的内容是乱码或者毫不相关的文本。
* **原因**：你在构建引时使用的是 WET 文件（纯文本），记录的是 WET 文件内部的 offset。但你回溯证据时去读了 WARC 文件（原始 HTTP 响应）。两者的 offset 完全不同。
* **解决**：在清洗流水线（Chapter 3）中，如果你解析 WET，必须同时保留该记录对应的 WARC 引用信息（WET Header 中通常包含 `WARC-Refers-To`）。或者，直接解析 WARC 文件构建索引。

### 2. 缓存击穿 (Cache Stampede)

* **现象**：当一个热门 Query 的缓存失效瞬间，数千个请求同时打到后端向量库，导致服务崩溃。
* **解决**：使用**互斥锁**（Mutex）或 Request Coalescing（请求合并），确保同一时刻只有一个线程去计算该 Query，其他线程等待结果。

### 3. 忽略了 HTTP Range 的高昂代价

* **现象**：在 `/evidence` 接口中，为了获取一段 1KB 的正文，代码通过 S3 简单下载了整个 1GB 的 WARC 文件。
* **后果**：流量费爆炸，延迟极高。
* **解决**：必须使用 HTTP Range Header (`Range: bytes=x-y`) 来精准读取 CC 数据。这是操作 WARC 文件的基本功。

### 4. 返回了 "Ghost" 链接

* **现象**：用户点击 API 返回的 `url`，发现 404。
* **原因**：Common Crawl 是历史快照。原网站可能已改版或关闭。
* **解决**：前端展示时应标记“Archived: [Date]”；API 最好提供指向 Common Crawl 官方回放工具的链接，或者 Wayback Machine 链接，而不仅仅是原始 URL。
