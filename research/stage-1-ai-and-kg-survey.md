# 阶段一：AI 技术演进与多模态非遗基因图谱调研

> 所有链接均经过检索核验，可直接作为论文第四章（技术底座与转译方法）参考文献或技术选型依据。

## 1. 多模态文化遗产知识图谱与 GraphRAG（替代单纯二维表/浅层 RAG）

1. **Multimodal Cultural Heritage Knowledge Graph Extension with Language and Vision Models** (arXiv:2605.17669, 2026-05)
   - 链接：https://arxiv.org/abs/2605.17669 （HTML 全文：https://arxiv.org/html/2605.17669v1 ）
   - 核心启发：提出结合 LLM 与 VLM 从非结构化图文资源中自动抽取实体与关系以扩展文化遗产多模态知识图谱，并设计了面向双模型输出的校验管线（可对应论文 `4.4.4 转译内容的文化本真性校验机制`）。
2. **MMGraphRAG: Bridging Vision and Language with Interpretable Multimodal Knowledge Graphs** (arXiv:2507.20804, 2025-07)
   - 链接：https://arxiv.org/abs/2507.20804
   - 核心启发：将视觉与语言通过可解释的多模态知识图谱桥接，解决传统图文检索割裂的问题。
3. **Multimodal Knowledge Graph-Based Retrieval Augmented Generation** (arXiv:2512.20626, 2026-04)
   - 链接：https://arxiv.org/html/2512.20626v2
   - 核心启发：对比了 GraphRAG 与 LightRAG 在长程知识检索与可扩展性上的优势，适合作为后续升级 `cultural-gene-graph` 检索层的参考。
4. **MuseKG: An Interactive Knowledge Graph Over Museum Collections** (2026-05)
   - 链接：https://arxiv.org/html/2511.16014v2
   - 核心启发：面向博物馆碎片化馆藏数据的交互式知识图谱构建思路。
5. **Knowledge Graph Applications in Cultural Heritage: A ROSES Systematic Review** (MDPI Information, 2026-03)
   - 链接：https://www.mdpi.com/2078-2489/17/3/269
   - 核心启发：系统综述知识图谱在文化遗产语义异构与数据碎片化中的最新应用（可用于第四章文献综述）。
6. **博古问今：文物领域多模态大模型（Bogu-Wenjin）**（西北大学学报自然科学版，2025-12）
   - 链接：https://www.sciopen.com/article/10.16152/j.cnki.xdxbzr.2025-06-006
   - 核心启发：国内文物领域多模态数据集与知识图谱结合的典型研究。

## 2. 知识图谱约束的可控生成（连接“基因图谱”与“扇面 DIY 设计”）

1. **A Knowledge-Graph–Driven Multimodal Large Model for Semantic Understanding and Controllable Generation of Intangible Cultural Heritage** (IJCA, 2026-02)
   - 链接：https://www.ijcaonline.org/archives/volume187/number77/a-knowledge-graphdriven-multimodal-large-model-for-semantic-understanding-and-controllable-generation-of-intangible-cultural-heritage/
   - 核心启发：**直接契合本毕设核心链路**——将非遗纹样、技艺、象征语义与地域语境组织为结构化知识图谱，由 LLM 检索文化约束条件后注入扩散生图模型，实现“文化语义准确且可控”的非遗图像生成，避免纯 AIGC 失真。
2. **四维三阶非遗文创多维转译模型与意象创构机制**（《包装工程》设计栏目推荐论文）
   - 链接：http://www.designartj.com/CN/top_download
   - 核心启发：从语构、语用、语义多维度解析文化基因，构建“感-悟-判-创”闭环式非遗设计策略。

## 3. 工作流升级：MCP 协议与 Dify 多智能体编排（替代 2026 年初硬编码工作流）

1. **Dify v1.6.0+: Built-in Two-Way MCP Support**（Dify 官方文档/博客）
   - 链接：https://dify.ai/blog/v1-6-0-built-in-two-way-mcp-support
   - 核心启发：Dify 已原生支持双向 MCP（Model Context Protocol），既可作为 Client 调用外部工具（如飞书多维表格/图数据库/生图服务），也可将自身工作流发布为标准 MCP Server 供外部硬件/前端/Agent 调用。
2. **Dify MCP: Server vs Client Explained (2026 Guide)**（Activepieces, 2026-12）
   - 链接：https://www.activepieces.com/blog/dify-mcp-server-vs-client-explained-2026-guide
   - 核心启发：详细解析了 Dify 在 2026 年底作为 MCP Server 与 Client 的工程落地边界与最佳实践。
3. **MCP vs A2A: Protocols for Multi-Agent Collaboration 2026**
   - 链接：https://onereach.ai/blog/guide-choosing-mcp-vs-a2a-protocols/
   - 核心启发：说明如何用 MCP 标准化模型对工具/数据源的访问，用分层协议保证 AI 底座可热插拔升级，确保 2027 年答辩时系统架构依然不过时。
4. **Model Context Protocol Reference Servers**（GitHub 官方参考实现）
   - 链接：https://github.com/modelcontextprotocol/servers
