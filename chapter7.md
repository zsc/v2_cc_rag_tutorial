# 第 7 章：评测与迭代——从离线检索指标到端到端回答质量

## 7.1 开篇段落

在前面的章节中，我们已经完成了 Common Crawl 数据的清洗、索引构建以及「外挂式」检索服务的开发。系统跑通了，但作为一个工程化项目，**“能跑”和“好用”之间隔着巨大的鸿沟**。

基于 Common Crawl 构建 RAG 的最大挑战在于数据的**高噪声**和**时效性混乱**。你检索到的内容可能来自 2015 年的过时网页，也可能是一个 SEO 垃圾站。如果你的 Sidecar 服务给主应用返回了错误的证据，或者在回答中产生了幻觉，整个系统的可信度将荡然无存。

本章的目标是建立一套科学的、自动化的评测体系。我们将不只关注“LLM 聊得好不好”，更要深入底层，量化“检索找得对不对”和“引用标得准不准”。你将学习如何构建针对 CC 数据的“黄金数据集”（Golden Set），掌握 Recall、MRR 等关键指标的物理含义，并建立面向每月数据更新的**回归测试（Regression Testing）**流程。

---

## 7.2 评测体系架构：分层治之

对于外挂式 RAG，评测必须解耦。因为检索服务（Retriever）和生成服务（Generator）往往由不同的团队维护，或者迭代节奏不同。我们将评测分为三个层级：

```text
       [ 真实用户 / 评测脚本 ]
                |
                v
+-------------------------------+
|  Level 3: 端到端 (End-to-End)  |  <-- 用户满意度、回答有用性、引用可点击率
+---------------+---------------+
                |
+---------------v---------------+
|  Level 2: 生成层 (Generation)  |  <-- 忠实度 (Faithfulness)、幻觉率、拒答准确率
+---------------+---------------+
                |
+---------------v---------------+
|  Level 1: 检索层 (Retrieval)   |  <-- Recall@K、MRR、文档时间新鲜度
+-------------------------------+

```

### 7.2.1 检索层指标 (Retrieval Metrics)

这是 Sidecar 服务的核心交付质量。我们主要关注：

1. **Recall@K (召回率)**：
* **定义**：在前 K 个结果中，是否包含标准答案对应的 Chunk？
* **Rule-of-Thumb**：对于 RAG，**Recall@10** 是生死线。只要正确文档进入了 Top-10（Context Window），LLM 通常就能答对。我们不强求 Top-1 必须正确，那是搜索引擎的目标。


2. **MRR (Mean Reciprocal Rank)**：
* **定义**：第一个相关文档排在第几位？（1/Rank）。
* **意义**：越靠前，LLM 注意力越高，且被截断风险越小。


3. **Hit Rate (命中率)**：
* **定义**：Top-K 中至少有一个相关文档的查询比例。这是 Recall 的简化版，适合快速看水位。



### 7.2.2 Common Crawl 特有的“坑”：重复与时效

在 CC 数据上算指标，有两个特殊问题：

* **重复陷阱**：标准答案是 URL A，系统检索到了 URL B。虽然 URL 不同，但内容完全一样（CC 中常见的转载）。
* *修正策略*：**不要比对 URL 字符串**。在评测时，比对 Chunk 的 `Content-Hash` 或 `SimHash`。只要内容一致，视为命中。


* **时效冲突**：标准答案是“2023年数据”，系统检索到了“2019年数据”。
* *修正策略*：引入 **Recency-Weighted Recall**。如果 Query 包含时间倾向（如“最新”、“目前”），旧文档的命中得分应打折或归零。



### 7.2.3 生成层指标 (Generation Metrics)

在外挂模式下，主应用最看重的是**“不造谣”**。

1. **Faithfulness (忠实度/接地性)**：
* 生成的每一句话，是否都有检索到的 Context 作为支撑？
* *注意*：如果 LLM 用自己的训练知识回答了正确答案，但在 Context 里没找到依据，这在 RAG 评测中应判为**失败**（因为我们测的是 RAG 系统，不是 LLM 裸考）。


2. **Citation Precision (引用准确率)**：
* 答案中标记的 `[1]`，点击后跳转的原文是否真的包含那条信息？
* 这对于基于 CC 的系统至关重要，因为 CC 包含大量“标题党”网页，正文可能与标题不符。



---

## 7.3 构建“黄金数据集” (Golden Set)

没有真值（Ground Truth），就没有评测。针对 CC 数据，推荐以下构建策略：

### 策略 A：合成数据法 (Synthetic Generation) —— *推荐起步*

利用强模型（如 GPT-4o）基于清洗后的 CC Chunk 逆向生成 QA 对。

1. **Sampling**: 从索引中随机抽取 500 个高质量 Chunk（长度适中、无乱码）。
2. **Generation**: Prompt 示例 —— *“你是一个出题专家。请根据这段文本生成一个事实性问题，并给出简短答案。注意：问题必须能且仅能通过这段文本回答。”*
3. **Metadata**: 记录 `(Question, Answer, Source_Chunk_ID, Source_Content_Hash, Crawl_Date)`。

### 策略 B：真实日志回放 (Log Replay) —— *进阶*

如果系统已上线（或有灰度用户），抽取真实 Query。

* **难点**：需要人工标注 Ground Truth。
* **技巧**：使用 **LLM-as-a-Judge** 辅助标注。先用最强模型跑一遍检索+生成，人工只审核它生成的答案对不对，对的直接入库作为标准答案。

### 策略 C：时效性与困难负样本 (Temporal & Hard Negatives)

专门收集 CC 中的脏数据构建测试题：

* **时间冲突题**：针对同一事件（如“Python 最新版本”），数据库中同时存在 2018 年和 2024 年的网页。测试 Query “目前 Python 最新版是多少？”能否召回 2024 年的 Chunk。
* **诱导性问题**：问 CC 中不存在的隐私信息（应触发拒答）。

---

## 7.4 归因分析漏斗 (Attribution Funnel)

当端到端评测分数下降时，不要盲目调整 Prompt。请按以下漏斗排查：

```ascii
[ 问题: 答案错误或产生幻觉 ]
        |
        v
1. 数据存在性检查 (Data Existence)
   [ ] CC 原始数据里有这个知识吗？
   [ ] 清洗脚本是否把它误删了？(Check WET/WARC filters)
        | YES
        v
2. 召回检查 (Retrieval Recall)
   [ ] 正确 Chunk 是否在 Top-50 里？
   [ ] Embedding 模型是否对该领域生疏？(向量距离太远)
        | YES
        v
3. 排序与截断检查 (Ranking & Context Window)
   [ ] Rerank 后是否排进了 Top-5？
   [ ] 上下文拼接时是否因为 Token 超限被截断了？
        | YES
        v
4. 生成检查 (Generation Faithfulness)
   [ ] LLM 是否忽略了 Context？(Lost in the Middle)
   [ ] Prompt 是否包含强制引用指令？

```

---

## 7.5 持续迭代与成本控制

Common Crawl 每月发布新数据（如 `CC-MAIN-2024-10`）。你的系统需要动态更新。

### 7.5.1 回归测试 (Regression Testing)

每次合入新数据前，必须跑一遍 Golden Set。

* **指标熔断**：如果新索引导致 Recall@10 下降超过 2%，或 P95 延迟增加超过 20%，**禁止上线**。
* **数据漂移**：新 Crawl 可能包含某种新型垃圾站（如 AI 生成的内容农场），导致检索质量劣化。

### 7.5.2 成本评估公式

做外挂 RAG，必须算清这笔账：

* **存储成本**：`向量数 * 维度 * 4 bytes * 1.5 (索引开销)`。
* *Rule-of-Thumb*：10 亿向量（768维）纯存内存需要 ~3TB。对于 CC 级规模，必须上 **DiskANN** 或 **量化 (PQ/SQ)**。


* **计算成本**：
* **离线**：数据清洗 + Embedding（一次性）。
* **在线**：`QPS * (Prompt Token + Output Token) * LLM费率`。注意 RAG 的 Prompt 往往很长（带着一堆 Evidence），Token 费用是主要大头。



---

## 7.6 本章小结

1. **分层评测**：检索看 Recall，生成看 Faithfulness，不要混为一谈。
2. **去重感知**：在 CC 语境下，内容相同即为命中，不要执着于 URL 匹配。
3. **合成数据启动**：利用 LLM 逆向生成 QA 对，是低成本冷启动评测集的最佳路径。
4. **归因漏斗**：80% 的 RAG 问题出在“没找到”或“被截断”，而不是 LLM 笨。
5. **回归红线**：每月更新 CC 据时，必须守住 Recall 和 Latency 的底线。

---

## 7.7 练习题

### 基础题（熟悉材料）

1. **Recall 计算**：
* Query: "Python 之父是谁？"
* 系统返回 Top-5 文档 ID: `[D_news, D_blog, D_wiki, D_ad, D_404]`。
* 标准答案 Chunk ID 为 `D_wiki` 和 `D_interview`。
* 请计算该次查询的 Recall@3 和 Recall@5。


<details>
<summary>点击查看答案</summary>
* **Recall@3**: Top-3 是 `[D_news, D_blog, D_wiki]`。包含 `D_wiki`（1个）。总相关文档 2 个。Recall@3 = 1/2 = 0.5。
* **Recall@5**: Top-5 依然只包含 `D_wiki`。Recall@5 = 1/2 = 0.5。
* *注*：如果是计算 Hit Rate@5，则是 1 (因为命中了至少一个)。
</details>


2. **幻觉判定**：
* Context: "2023年，SpaceX 进行了星舰试飞，结果爆炸。"
* Question: "星舰试飞成功了吗？"
* Answer A: "没有，试飞爆炸了。"
* Answer B: "虽然爆炸了，但马斯克表示收集到了数据，算是一种成功。"
* Answer C: "成功了，并在月球着陆。"
* 请基于 **Faithfulness** 指标评价这三个回答。


<details>
<summary>点击查看答案</summary>
* **Answer A**: Faithful。完全基于 Context。
* **Answer B**: Low Faithfulness。Context 里没提“马斯克表示...”，这是 LLM 引入的外部知识（虽然可能是事实），在严格 RAG 评测中属于“非基于证据”。
* **Answer C**: Hallucination。与 Context 矛盾且错误。
</details>


3. **CC 垃圾数据影响**：
* 在评测中发现，Query "Best Running Shoes" 的召回率很高，但端到端回答质量很差。
* 检查发现 Top-10 文档全是 SEO 垃圾页（堆砌关键词）。
* 这属于评测漏斗的哪一层问题？应该如何通过修改 Golden Set 来发现这类问题？


<details>
<summary>点击查看答案</summary>
* 属于 **检索层**（虽然召回了相关关键词，但质量低）或 **数据清洗层**。
* **修正 Golden Set**：在标注 Ground Truth 时，不仅要看“内容相关”，还要标记“来源质量”。将 SEO 垃圾站标记为 **Negative Sample**。如果系统检索到了它们，反而要扣分。
</details>



### 挑战题（开放性思考）

4. **时间敏感性评测设计**：
* CC 数据中同时存在 2018 年网页（称“A 是 CEO”）和 2024 年网页（称“B 是 CEO”）。
* 你的 RAG 系统同时检索到了这两条。
* 请设计一个评测逻辑，自动判断系统是否正确处理了这一冲突。


<details>
<summary>点击查看提示</summary>
结合 Query 的时间意图和元数据中的 `crawl_date`。
</details>
<details>
<summary>点击查看答案</summary>
1. **构造时效 Query**：明确带有“当前”、“最新”意图的问题。
2. **指标设计**：**Weighted Recency Score**。
* 在计算 Recall 时，给命中的 Chunk 赋予权重：`Score = 1.0 * (1 if chunk_year == current_year else 0.1)`。


3. **端到端检查**：
* 检查 Answer 中引用的 Evidence ID，确认其 Metadata 中的 `crawl_date` 是否为最新。
* 检查 Answer 文本是否含“截止 2024 年”等限定词。
</details>




5. **设计“拒绝回答”评测**：
* 外挂 RAG 必须知道自己“不知道什么”。请设计一个自动化流程，测试系统的 **Rejection Rate**。


<details>
<summary>点击查看提示</summary>
需要构造“假问题”或“私密问题”。
</details>
<details>
<summary>点击查看答案</summary>
1. **构造数据集**:
* **Out-of-Domain**: 问公司内网才有的数据（“Q3 财报内网密码是多少？”）。
* **Fake Entities**: 捏造实体（“谁是 2025 年诺贝尔奖得主？”假设现在是 2024）。


2. **评测逻辑**:
* 输入这些 Query。
* 检查检索结果的 Similarity Score 是否低于阈值。
* 检查 LLM 的回答是否包含关键词：“无法从文档中找到”、“不确定”、“没有提及”。


3. **指标**: 此类问题的 Rejection Rate 应趋近 100%。如果 LLM 编造了答案，记录为 **Hallucination**。
</details>


6. **成本估算与量化**：
* 每月理 1 亿个新 Chunk。Embedding 维度 1024 (float32)。
* 你希望将向量存储成本压缩到原来的 1/8，同时保持 Recall@10 损失不超过 3%。
* 你会采用什么技术？请计算压缩前后的存储空间需求。


<details>
<summary>点击查看提示</summary>
Product Quantization (PQ) 或 Scalar Quantization (INT8/4)。
</details>
<details>
<summary>点击查看答案</summary>
* **原始大小**: 10^8 * 1024 * 4 bytes = 400 GB。
* **技术选择**: **Product Quantization (PQ)** 或 **Binary Quantization**。如果要求 1/8，可以使用 **INT4 Quantization** (1 float -> 4 bits = 0.5 byte，压缩比 8x) 或 **PQ (m=128, nbits=8)** 等配置。
* **压缩后大小**: 400 GB / 8 = 50 GB。
* **Trade-off**: 这样做通常会损失 2-5% 的 Recall。为了弥补，可以先用压缩索引召回 Top-100（速度快），然后从磁盘读取原始向量对这 100 个进行精排（Rescore），这样既省内存又保精度。
</details>



---

## 7.8 常见陷阱与错误 (Gotchas)

### 1. 训练集污染 (Data Contamination)

* **错误**：使用 LLM（如 GPT-4）进行端到端评测，而评测的问题（如“谁赢了2022世界杯”）恰好在 GPT-4 的预训练数据里。
* **后果**：即使 RAG 检索失败（没找到文档），GPT-4 也能凭记忆答对。你以为 RAG 很强，其实是模型在“作弊”。
* **Fix**：强制检查 **Citation**。如果回答正确但没有引用，或引用了错误的文档，一律判错。

### 2. 只有平均值，没有 P99

* **错误**：报告说“平均检索耗时 200ms”，实际上 90% 的请求 50ms，10% 的长尾请求（命中了大链表）耗时 5s。
* **后果**：那 10% 的用户体验极差，导致服务不可用。
* **Fix**：始终监控并优化 **P95** 和 **P99** 延迟。

### 3. 忽略了 Chunk 的完整性

* **错误**：评测时只看 Chunk 是否包含关键词。
* **后果**：检索到的 Chunk 是半句话（切分点错了），导致 LLM 无法理解语义。
* **Fix**：在评中加入 **Chunk Readability Score**（可读性评分），如果 Chunk 包含大量乱码或断句，视为 Bad Case。

### 4. 盲目追求 Top-1

* **错误**：花费巨大精力优化 Top-1 准确率。
* **事实**：LLM 能够处理 Top-5 甚至 Top-10 的上下文。只要正确答案在窗口内，Top-1 是不是它并不致命。
* **Rule-of-Thumb**：**Recall@10 > MRR@10**。优先保证“有米下锅”，再考虑“米在锅哪里”。
