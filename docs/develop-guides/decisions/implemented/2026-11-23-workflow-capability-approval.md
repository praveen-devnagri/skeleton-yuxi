# Workflow capability approval

状态：implemented
类型：feature
Owner：backend/yuxi/modules/agents/runtime/agent_backends/chatbot/prompt.py

## 问题

工作流设计助手只接受当前已启用的节点目录。请求需要尚未登记的 Pipedream action 时，它直接失败，用户无法审阅并批准安装可执行节点。

## 决策

### 实现方案

Yuxi 工作流设计 Agent 输出结构化的 `missingActions` 提案，包含应用、动作和原因；此内容不代表动作已存在或已安装。Web 工作流入口用现有 Pipedream 目录核对每个候选，并在画布侧栏展示确切动作。只有用户点击批准，且 Registry 代理验证其账号管理员权限后，平台登记 connector 与 node。随后 Web 把原请求和更新的节点目录再次发给 Yuxi 规划。模型同时给出部分步骤和缺失动作时，缺失动作优先进入审批，不发布不完整草稿。

Registry 继续拥有节点状态及权限边界。Yuxi 不持有 Registry 写凭据；没有 Pipedream 对应动作时不会凭空生成执行器。

## 替代方案

- 给 Yuxi 直接写 Registry 的服务凭据：跨租户身份与用户授权难以保持在 Registry 当前边界内。
- 让模型生成任意新节点代码：没有可部署 runtime handler，不能成为真实可执行动作。

## 后果

审批可以把现有 Pipedream 动作加入共享节点目录，但不连接用户账号、不填入 action 输入，也不执行工作流。AI 草稿仍限定五个串行步骤和手动触发器。Pipedream 目录中没有精确匹配的动作时会明确报告不可用；完整的 PRD 上传、Jira 多板分配、定时追踪和审批流程还需要独立的节点及规划能力。

## 验证

Yuxi 定向单元测试通过；一次本地真实 Gemini 请求输出了 `jira/create_issue` 的 `missingActions`。本地 Pipedream 目录返回 `jira-create-issue`，名称为 `Create Issue`。Web 模型结果解析测试覆盖混合步骤与缺失动作、无效提案和完整计划；TypeScript、ESLint 和 webpack 生产构建通过。未执行真实账号管理员点击安装及之后的完整工作流 E2E；不将目录匹配或 HTTP 成功视作节点执行成功。Yuxi 全量单元测试在无关的 background-job 测试中因 `FakeDefinition.module` 缺失失败。
