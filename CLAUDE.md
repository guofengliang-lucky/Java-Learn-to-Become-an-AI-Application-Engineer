# CLAUDE.md — Java → AI 应用工程师

## 🌐 语言规则

- **所有输出必须使用中文**，包括：
  - 思考过程（内部推理）
  - 最终回答
  - 代码注释
  - 文件内容
- **禁止使用英文**进行思考和回答，除非是：
  - 必须保留的专有名词（如 API 名称、框架名、类名、方法名）
  - 代码中的关键字
  - 用户明确要求使用英文的内容

## 📊 图表规范

- 所有图表一律使用 **Mermaid** 语法绘制，包括流程图、时序图、架构图、类图等
- 禁止使用纯文本拼凑的图表（如 `┌──┐`、`├──` 等字符画）
- Mermaid 代码块示例：
  ````markdown
  ```mermaid
  graph TD
      A --> B
  ```
  ````
- 优先使用带颜色和样式的节点，提高可读性

## 📌 项目概述

**背景**：8 年 Java 后端经验，Spring Boot 生态熟练，具备扎实的工程能力。
**目标**：以 Java 为根基，向 AI 应用工程方向扩展，成为能独立构建 AI 应用的工程师。

**核心理念**：不是"从零学 AI"，而是"用 Java 工程能力落地 AI"。

## 🧱 项目结构

```
.
├── ai-foundation/        # AI 基础：大模型概念、Prompt Engineering、Token 原理
│   ├── prompt-engineering/
│   ├── tokenizer-playground/
│   └── llm-basics/
├── langchain4j/          # LangChain4j 框架实战
│   ├── chat-model/        # 对话模型调用
│   ├── rag/               # RAG（检索增强生成）
│   ├── agent/             # AI Agent / Function Calling
│   └── memory/            # 对话记忆管理
├── spring-ai/            # Spring AI 框架实战
│   ├── ai-chat/           # AI 对话接口
│   ├── vector-store/      # 向量数据库集成
│   └── etl-pipeline/      # 数据导入管道
├── projects/             # AI 实战项目
│   ├── ai-customer-service/   # AI 智能客服
│   ├── knowledge-base-qa/     # 知识库问答系统（RAG）
│   ├── code-assistant/        # AI 代码助手
│   └── ai-agent-demo/         # 多 Agent 协作
├── python-side/          # Python 脚本（必要时用）
│   ├── data-processing/
│   └── model-eval/
├── docs/                 # 学习笔记、调研文档
├── shared/               # 公共工具、配置
├── CLAUDE.md
└── README.md
```

## 🚀 学习路径（按优先级排序）

### Phase 1：补 AI 认知（2-4 周）
- [ ] **大模型基础**：Transformer 原理、Tokenization、Prompt Engineering
- [ ] **API 调用**：OpenAI API / Ollama 本地模型 / 国内大模型 API
- [x] **Java 侧直调**：HttpClient 调用 LLM API（你先用熟悉的 Java 上手）
- [ ] **Token 计价**：理解 Fine-grained vs Classic token 的区别 ✅

### Phase 2：框架层面（4-6 周）
- [ ] **LangChain4j**：对话、RAG、Agent、Memory
- [ ] **Spring AI**：Spring 生态原生的 AI 集成方案
- [ ] **向量数据库**：Chroma / Pinecone / Milvus / PGVector

### Phase 3：实战项目（持续）
- [ ] **RAG 知识库问答系统**
- [ ] **AI Agent / Function Calling**
- [ ] **多模态应用（图片/文档理解）**

## 📐 技术栈约定

- **主语言**：Java 21 + Spring Boot 3.x（你的老本行）
- **AI 框架**：优先 LangChain4j + Spring AI（Java 生态）
- **AI 运行时**：Ollama（本地开发）+ OpenAI API（生产）
- **向量数据库**：PGVector（最省事）+ Chroma（轻量）
- **Python**：仅当需要数据处理、模型微调、评估时使用
- **构建工具**：Maven（你熟悉的）
- **包命名**：`com.ai.learn.<module>`

## 🤖 与 AI 协作的约定

1. **API Key 管理**：`AI_API_KEY` 环境变量或 `.env`（已加入 `.gitignore`），**永不提交**
2. **本地模型优先**：开发阶段优先用 Ollama（qwen2.5:7b / llama3.2 等），不烧 API 额度
3. **迭代思路**：先跑通 → 再优化 → 再工程化
4. **每段代码附带**：足够的中文注释，方便后续回顾

## 📝 Git 提交规范

```
feat: 实现基于 LangChain4j 的 RAG 检索管道
docs: 补充 Spring AI 与 PGVector 集成笔记
refactor: 抽离 LLM 调用层为公共模块
chore: 添加 Ollama 本地开发配置
```

## 📚 推荐资源（针对 Java + AI）

- [LangChain4j 官方文档](https://docs.langchain4j.dev/) — **必读**
- [Spring AI 官方文档](https://docs.spring.io/spring-ai/reference/) — **必读**
- [OpenAI API 文档](https://platform.openai.com/docs/) — 了解 API 规范
- [Ollama](https://ollama.ai/) — 本地运行大模型
- [吴恩达《ChatGPT Prompt Engineering for Developers》](https://www.deeplearning.ai/short-courses/chatgpt-prompt-engineering-for-developers/) — 快速入门 Prompt
- [DLAI《Building Systems with ChatGPT》](https://www.deeplearning.ai/short-courses/building-systems-with-chatgpt/) — 构建 LLM 应用系统

## 💡 我的建议（来自你的 CLAUDE）

> 8 年 Java 经验的你，最大的优势是 **工程能力**：设计模式、系统架构、性能优化、监控告警。
> 切换 AI 赛道不是丢掉这些，而是在上面加一层 AI 能力。
>
> 推荐第一步：**用 Spring Boot + LangChain4j 搭一个最简单的 AI 聊天接口**，跑通一次完整链路。
> 这比看任何理论文章都有效。

---

> 由 **guofengliang-lucky** 维护 — 8年Java老兵转战AI应用工程 🔥
