# AI Agent 技术体系

## 一、技术图谱

```
AI Agent 技术体系
│
├── 01. 大模型应用基础
│   ├── LLM API 调用
│   ├── Prompt Engineering
│   ├── System / User / Assistant Message
│   ├── Token 与上下文窗口
│   ├── Structured Output（结构化输出）
│   ├── Streaming（流式输出）
│   ├── Multimodal（多模态）
│   ├── Model Routing（模型路由）
│   └── 模型参数与成本控制
│
├── 02. Agent 核心技术
│   ├── Function Calling
│   ├── Tool Use（工具使用）
│   ├── ReAct
│   ├── Planning（任务规划）
│   ├── Task Decomposition（任务分解）
│   ├── Reflection（反思机制）
│   ├── Self-Correction（自我纠错）
│   ├── Agent Loop（智能体循环）
│   └── Agent Decision Making（决策机制）
│
├── 03. 上下文工程
│   ├── Context Engineering
│   ├── Context Selection（上下文筛选）
│   ├── Context Compaction（上下文压缩）
│   ├── Context Isolation（上下文隔离）
│   ├── Context Offloading（上下文卸载）
│   ├── Token Budget（Token 预算）
│   ├── Context Caching（上下文缓存）
│   └── 动态上下文组装
│
├── 04. 知识库与 RAG
│   ├── 文档解析与数据清洗
│   ├── Chunking（文档分块）
│   ├── Embedding（向量化）
│   ├── 向量数据库
│   ├── BM25（关键词检索）
│   ├── Hybrid Search（混合检索）
│   ├── Rerank（重排序）
│   ├── Query Rewrite（查询改写）
│   ├── Advanced RAG
│   ├── Agentic RAG
│   ├── GraphRAG
│   └── 知识库更新与评估
│
├── 05. Agent 记忆系统
│   ├── Short-term Memory（短期记忆）
│   ├── Long-term Memory（长期记忆）
│   ├── Episodic Memory（情景记忆）
│   ├── Semantic Memory（语义记忆）
│   ├── Procedural Memory（程序性记忆）
│   ├── Working Memory（工作记忆）
│   ├── 记忆提取与检索
│   └── 记忆更新、压缩与遗忘
│
├── 06. Agent Harness 与运行时
│   ├── Agent Runtime
│   ├── Agent Loop
│   ├── State Management（状态管理）
│   ├── Tool Registry（工具注册）
│   ├── Session Management（会话管理）
│   ├── Checkpoint（检查点）
│   ├── 持久化与断点恢复
│   ├── 异常处理与重试
│   ├── 并发与异步任务
│   ├── 任务生命周期管理
│   └── Sandbox（沙箱执行环境）
│
├── 07. Agent 工程化
│   ├── MCP
│   ├── Agent Skills
│   ├── Workflow（工作流编排）
│   ├── Human-in-the-loop
│   ├── Durable Execution（持久化执行）
│   ├── 任务调度与事件驱动
│   ├── Agent 配置与版本管理
│   ├── 主流开发框架
│   │   ├── LangChain
│   │   ├── LangGraph
│   │   ├── OpenAI Agents SDK
│   │   ├── Google ADK
│   │   ├── Spring AI
│   │   └── LangChain4j
│   └── 低代码 Agent 平台
│       ├── Dify
│       ├── Coze
│       └── n8n
│
├── 08. 多智能体系统
│   ├── Multi-Agent
│   ├── Agent Communication（智能体通信）
│   ├── A2A 协议
│   ├── Agent Delegation（任务委派）
│   ├── Shared State（共享状态）
│   ├── Supervisor（监督者模式）
│   ├── Router（路由模式）
│   ├── Orchestrator-Worker（主从模式）
│   ├── 并行协作
│   ├── 任务分配与调度
│   └── 冲突处理与结果聚合
│
├── 09. 自主智能体
│   ├── Coding Agent
│   ├── Computer Use
│   ├── Browser Agent
│   ├── Deep Research Agent
│   ├── Data Analysis Agent
│   ├── 自主任务执行
│   ├── 长周期任务执行
│   ├── 环境感知与交互
│   └── 经验积累与策略优化
│
├── 10. Agent 安全体系
│   ├── Prompt Injection 防御
│   ├── Guardrails（安全护栏）
│   ├── Sandbox Isolation（沙箱隔离）
│   ├── Tool Permission（工具权限）
│   ├── 数据安全与隐私保护
│   ├── 用户身份与访问控制
│   ├── 人工授权与审批
│   ├── 操作审计
│   └── Agent Red Teaming（对抗测试）
│
├── 11. 可观测性与评估
│   ├── Logging（日志）
│   ├── Metrics（指标）
│   ├── Tracing（链路追踪）
│   ├── LLM Evaluation
│   ├── RAG Evaluation
│   ├── Agent Evaluation
│   ├── LLM-as-a-Judge
│   ├── Trajectory Evaluation（轨迹评估）
│   ├── Benchmark（基准测试）
│   ├── Token 与成本监控
│   └── 自动化测试与回归评估
│
├── 12. Agent 应用开发与部署
│   ├── Python / Java / TypeScript
│   ├── FastAPI / Spring Boot
│   ├── SSE / WebSocket
│   ├── 异步任务与消息队列
│   ├── 数据库与缓存
│   ├── Agent UI（交互界面）
│   ├── 多租户管理
│   ├── Docker / Kubernetes
│   ├── CI/CD
│   └── 高可用与性能优化
│
├── 13. 大模型底层原理
│   ├── Tokenizer
│   ├── Transformer
│   ├── Attention
│   ├── Position Encoding / RoPE
│   ├── MHA / MQA / GQA
│   ├── MoE
│   ├── MLA
│   ├── KV Cache
│   ├── FlashAttention
│   ├── 模型量化
│   ├── Speculative Decoding（推测解码）
│   └── 模型推理与部署
│       ├── Ollama
│       ├── llama.cpp
│       ├── vLLM
│       └── SGLang
│
└── 14. 模型训练与算法研究
    ├── 数学与机器学习基础
    ├── 深度学习
    ├── PyTorch
    ├── Pre-training（预训练）
    ├── SFT（监督微调）
    ├── LoRA / QLoRA
    ├── RLHF / RLAIF
    ├── Reward Model（奖励模型）
    ├── DPO
    ├── PPO
    ├── GRPO
    ├── Agentic RL
    ├── Knowledge Distillation（知识蒸馏）
    ├── 分布式训练
    └── 模型训练与评估优化
```



## 二、结构与分层

```
AI Agent Architecture
│
├── 01. 应用交互层（Application Layer）
│   ├── Web UI
│   ├── REST API
│   ├── CLI
│   ├── Chat Assistant
│   ├── Coding Agent
│   ├── Browser Agent
│   ├── Computer Use Agent
│   └── Enterprise Agent
│
├── 02. 编排与决策层（Orchestration Layer）
│   ├── Planning（任务规划）
│   ├── ReAct（推理与行动）
│   ├── Reflection（反思机制）
│   ├── Task Decomposition（任务分解）
│   ├── Workflow（工作流编排）
│   ├── Multi-Agent（多智能体协作）
│   ├── A2A（智能体通信协议）
│   └── Human-in-the-loop（人工介入）
│
├── 03. 智能体运行层（Agent Harness Layer）
│   ├── Agent Runtime（运行时）
│   ├── Agent Loop（执行循环）
│   ├── State Management（状态管理）
│   ├── Session Management（会话管理）
│   ├── Context Engineering（上下文工程）
│   ├── Checkpoint（检查点）
│   ├── Durable Execution（持久化执行）
│   ├── Task Scheduling（任务调度）
│   ├── Error Recovery（异常恢复）
│   └── Sandbox（沙箱环境）
│
├── 04. 工具与能力层（Tool & Capability Layer）
│   ├── Function Calling
│   ├── Tool Registry（工具注册）
│   ├── MCP Client / Server
│   ├── Agent Skills
│   ├── Code Execution（代码执行）
│   ├── Browser Automation（浏览器自动化）
│   ├── File System（文件操作）
│   ├── Database Access（数据库访问）
│   └── External API（外部接口）
│
├── 05. 知识与记忆层（Knowledge & Memory Layer）
│   ├── Knowledge Base（知识库）
│   │   ├── Document Parsing
│   │   ├── Chunking
│   │   ├── Embedding
│   │   ├── Vector Database
│   │   ├── Hybrid Search
│   │   ├── Rerank
│   │   ├── RAG
│   │   └── GraphRAG
│   │
│   └── Memory System（记忆系统）
│       ├── Short-term Memory
│       ├── Long-term Memory
│       ├── Episodic Memory
│       ├── Semantic Memory
│       ├── Procedural Memory
│       └── Memory Retrieval
│
├── 06. 大模型服务层（Model Service Layer）
│   ├── LLM API
│   ├── Model Gateway（模型网关）
│   ├── Model Routing（模型路由）
│   ├── Model Fallback（模型降级）
│   ├── Structured Output（结构化输出）
│   ├── Streaming（流式输出）
│   ├── Multimodal（多模态）
│   ├── Prompt Management（提示词管理）
│   └── Token Management（Token 管理）
│
├── 07. 模型基础设施层（Infrastructure Layer）
│   ├── 模型架构
│   │   ├── Transformer
│   │   ├── Attention
│   │   ├── MoE
│   │   └── MLA
│   │
│   ├── 推理优化
│   │   ├── KV Cache
│   │   ├── FlashAttention
│   │   ├── Quantization
│   │   └── Speculative Decoding
│   │
│   ├── 推理引擎
│   │   ├── vLLM
│   │   ├── SGLang
│   │   ├── llama.cpp
│   │   └── Ollama（本地模型运行工具）
│   │
│   └── 计算资源
│       ├── CPU / GPU / NPU
│       ├── CUDA
│       └── Distributed Inference
│
└── 08. 工程支撑体系（Engineering Support）
    ├── Security（安全体系）
    │   ├── Prompt Injection Defense
    │   ├── Guardrails
    │   ├── Permission Control
    │   ├── Sandbox Isolation
    │   └── Audit Log
    │
    ├── Observability（可观测性）
    │   ├── Logging
    │   ├── Metrics
    │   ├── Tracing
    │   └── Cost Monitoring
    │
    ├── Evaluation（评估体系）
    │   ├── LLM Evaluation
    │   ├── RAG Evaluation
    │   ├── Agent Evaluation
    │   ├── Trajectory Evaluation
    │   └── LLM-as-a-Judge
    │
    ├── Data Storage（数据存储）
    │   ├── MySQL / PostgreSQL
    │   ├── Redis
    │   ├── Object Storage
    │   └── Message Queue
    │
    └── DevOps（部署运维）
        ├── Docker
        ├── Kubernetes
        ├── CI/CD
        ├── Load Balancing
        └── High Availability
```

