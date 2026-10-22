# XFProject：小菲智能助手

基于 Spring AI 的外卖业务与通用任务智能体系统，集成 Router 路由、ReAct 工具调用、Plan & Execute、RAG 文档问答、搜索增强和 SSE 流式输出。

项目主体位于 [`XFProject/`](XFProject/)，主要能力包括：

- 外卖菜品、套餐和订单查询
- Router + ReAct 智能体与工具调用
- 复杂任务拆解与执行
- PDF/Markdown 文档检索增强问答
- 网页搜索、PDF 生成与文件操作
- MySQL、Redis 和本地会话记忆

## 技术栈

Java 17、Spring Boot 3.5、Spring AI、MyBatis-Plus、MySQL、Redis、Redisson、Knife4j/OpenAPI、Kryo 与 iText。

## 使用说明

运行前需要准备模型与嵌入服务 API Key、MySQL 和 Redis，并在本地安全配置敏感参数。完整架构、配置项和功能说明请参阅 [项目详细文档](XFProject/README.md)。
