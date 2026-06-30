# 小菲智能助手

基于 Spring AI 的外卖业务与通用任务智能体系统，整合 Router 路由、ReAct 工具调用、Plan&Execute 任务规划、RAG 文档问答、搜索增强、Kryo 会话记忆和 SSE 流式输出能力。项目面向外卖业务查询和通用智能助手两类场景，覆盖菜品查询、订单管理、知识问答、新闻搜索、PDF 生成、旅游规划等功能。

## 技术栈

- 基础框架：Spring Boot 3.5、Spring AI、Spring WebFlux、MyBatis-Plus
- 模型接入：DeepSeek Chat、OpenAI Compatible API、DashScope Embedding
- Agent：Router、ReAct、Plan&Execute、Skill Registry
- RAG：PDF/Markdown 文档解析、文本切分、向量检索、检索增强问答
- 工具调用：订单查询、菜品查询、网页搜索、网页抓取、PDF 生成、文件操作
- 存储与记忆：MySQL、Redis、Redisson、Kryo 文件化会话记忆
- 输出与文档：SSE 流式推送、Knife4j/OpenAPI、iText PDF
- 工程化：JUnit、GitHub Actions、Docker 镜像构建示例

## 核心架构

```text
用户请求
  └── ChatController
      ├── RouterAgent              # 识别业务查询、RAG、搜索、复杂任务
      ├── ReAct / ToolCallAgent    # 工具选择、调用、观察、继续推理
      ├── PlanExecute              # 任务拆解、子任务执行、结果蒸馏
      ├── RAGAgent                 # 文档检索增强问答
      ├── SkillRegistry            # 外卖业务 Skill 插拔
      └── SSESend                  # 流式输出
```

## 功能模块

### 1. Router 智能路由

`RouterAgent` 根据用户问题自动判断处理链路：

- 外卖业务问题：注入菜品、套餐、订单等 Skill。
- 文档问答：进入 RAG 检索增强链路。
- 新闻搜索/资料整理：进入搜索增强链路。
- 旅游规划/复杂任务：进入 Plan&Execute 链路。

路由层的目标是减少无效工具调用和上下文膨胀，让不同业务能力按需披露。

### 2. ReAct 工具调用

`ToolCallAgent` 封装工具调用循环，支持根据模型推理结果选择工具、执行工具、观察结果并继续推理。当前工具包括：

- `DishTool`：菜品查询。
- `OrderTool`：订单查询与订单明细读取。
- `WebSearchTool`：百度搜索 API + 摘要压缩。
- `PDFGenerationTool`：生成 PDF 文档。
- `FileOperationTool`：文件读写与下载。

### 3. Plan&Execute 复杂任务规划

`PlanExecute` 负责将长链路任务拆成多个子任务，逐步执行并汇总结果，适合旅游规划、资料整理、方案生成等场景。通过阶段校验和结果蒸馏，降低复杂任务步骤遗漏和跑偏风险。

### 4. RAG 文档问答

项目支持 PDF 上传、文本解析、向量化、检索和问答生成。`vectorStorePdf` 中保留了外卖业务 FAQ 和菜品口味信息示例文档，用于展示私有知识问答能力。

### 5. Kryo 会话记忆

`FileBasedChatMemory` 使用 Kryo 将多轮对话记忆序列化到本地文件，支持会话恢复、上下文延续和记忆裁剪，为长对话场景提供基础能力。

### 6. SSE 流式推送

`SSESend` 对模型输出和任务状态做流式推送，降低用户等待感，也便于前端实时展示工具调用进度、阶段结果和最终回答。

## 稳定性治理

| 场景 | 排查方式 | 优化动作 |
| --- | --- | --- |
| SSE 长连接堆积 | 连接数、接口耗时日志、线程栈 | 设置超时释放、异常关闭和连接上限 |
| RAG 分片过大导致 GC 波动 | GC 日志、JMap、Arthas | 控制分片大小、限制 TopK、压缩上下文 |
| 会话记忆对象膨胀 | dump 分析、序列化文件大小监控 | 记忆裁剪、摘要化、过期清理 |
| 工具循环调用 | Agent 执行日志、工具调用计数 | 设置最大调用次数、失败降级和 Router 兜底 |

## 项目成果口径

- 搜索增强链路通过结果去重、摘要和上下文压缩，使单轮输入 token 消耗降低约 50%。
- 搜索任务平均耗时由约 42s 降至 10s 内。
- Plan&Execute 将复杂任务平均处理时长由约 6 分钟降至 3 分钟。
- 形成 Router + ReAct + Plan&Execute + RAG + Skill 的智能体工程闭环。

## 目录说明

```text
src/main/java/com/kanodays88/skytakeoutai
├── agent          # BaseAgent、ReAct、ToolCall、PlanExecute、RAG、Router
├── controller     # Chat、文件上传、用户接口
├── documentLoad   # 文档加载与向量化
├── memory         # Kryo 会话记忆
├── skill          # Skill 注册、加载、参数与步骤编排
├── tools          # 业务工具、搜索工具、PDF 工具、文件工具
├── service        # 外卖业务服务
└── timedTask      # 文件清理等定时任务
```

## 本地配置

`application.yaml` 通过 `secrets.yaml` 引入敏感配置，运行前需要准备：

```yaml
DEEPSEEK_API_KEY: your-deepseek-key
API_KEY: your-dashscope-key
BaiDuApiKey: your-baidu-api-key
```

同时需要准备 MySQL、Redis，并根据本地环境调整连接地址。

## 测试与交付

- 单元测试：工具调用、RAG 检索、SSE 推送、Router 路由。
- 接口验证：ChatController、FileUploadController、业务查询接口。
- CI 示例：`.github/workflows/ai-assistant-ci.yml`，包含 Maven 构建、测试执行和 Docker 镜像构建占位。

## 面试关注点

1. 为什么需要 Router，而不是所有工具一次性暴露给模型。
2. ReAct 如何控制工具调用循环和异常兜底。
3. Plan&Execute 如何降低复杂任务跑偏概率。
4. RAG 如何做切分、检索、上下文压缩和证据增强。
5. SSE 长连接、GC 波动、记忆膨胀、工具循环调用如何排查和治理。