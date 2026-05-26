# AutoSys 详细设计说明书

## 1. 系统概述

AutoSys 是一个面向**系统软件工程**的多智能体协作框架，以小米 MiMo-V2.5-Pro 为推理核心，通过分层 Agent 架构和持久记忆机制，实现从需求到代码、测试、PR 的无人化研发闭环。

## 2. 分层 Agent 设计

### 2.1 Orchestrator（主控 Agent）
- 接收用户自然语言指令
- 拆解为有向无环图（DAG）子任务
- 动态分配子任务给下游 Agent
- 监控执行状态，处理异常回滚

### 2.2 Architecture Agent（架构 Agent）
- 负责代码库结构分析
- 输出设计变更的影响范围
- 生成重构方案

### 2.3 Coding Agent（编码 Agent）
- 调用 MiMo 生成代码片段
- 支持文件级、函数级、模块级生成
- 自动处理 import、依赖注入

### 2.4 Testing Agent（测试 Agent）
- 根据变更生成单元测试 / 集成测试
- 调用 pytest / JUnit 执行
- 分析覆盖率并补充用例

### 2.5 PR Agent（合入 Agent）
- 生成 commit message 和 PR 描述
- 调用 GitHub API 创建 PR
- 自动响应 review 意见

## 3. 记忆系统

采用双层记忆：

| 层级 | 存储方式 | 生命周期 |
|------|----------|----------|
| 短期记忆 | Redis + 会话状态 | 单次任务执行周期 |
| 长期记忆 | Qdrant 向量数据库 + SQLite | 跨会话，持久化 |

记忆内容包括：
- 成功的代码变更模式
- 失败的规划和原因
- 用户偏好的编码风格

## 4. 工具调用规范

遵循 [OpenCode 工具调用协议](https://github.com/OpenCodeInterop/spec)，支持：

- `read_file` / `write_file`
- `run_command`（沙箱内）
- `search_code`
- `git_commit` / `git_push`

## 5. MiMo 专用优化

- 利用 MiMo 100 万上下文，将整个代码仓（< 30 万 tokens）一次性注入 System Prompt
- 对超长对话启用 `checkpoint` 机制，每 50 轮工具调用保存一次状态
- 使用 MiMo 的 `stream` 模式减少首 token 延迟

## 6. 安全与沙箱

所有命令执行均在 Docker 容器中进行，限制网络访问，禁止 `rm -rf /` 等危险操作。
