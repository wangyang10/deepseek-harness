# Agent Note: 工具注册时校验 parameters 根契约

Status: implemented

[English](2026-08-13-tool-registration-validates-parameters-schema.md) | 中文

## 问题

第三方 DSH 插件通过原始 `ctx.tools.register()` API 注册工具时，传入的 `parameters` 可以不是 JSON Schema 对象——例如裸的属性表（`{ images: {...}, prompt: {...} }`）而不是 object 根 schema（`{ type: "object", properties: {...} }`）。`ToolSchema.parameters` 会原样转发给模型提供商，而所有模型函数调用 API 都要求 object 根。提供商随即以 `400 INVALID_REQUEST` 拒绝**每一个**请求：

```
Invalid schema for function 'vision_query': schema must be a JSON Schema of 'type: "object"', got 'type: null'.
```

该失败在回合中途出现、在随后的每一轮重复出现，既没有点名出错的工具，也没有说明错误所在——一个格式错误的插件就能用一个晦涩的上游错误卡死整个会话。注册器此前已在注册时校验 `output.schema`（`assertSupportedJsonSchema`），但对 `parameters` 却来者不拒。

## 决策

`ToolRuntime.register()` 现在紧接现有的 `output.schema` 校验，对 `parameters` 强制模型 API 的根契约：`parameters` 必须是普通对象记录，且根声明 `type: "object"`。任何其他形态——裸属性表、`{}`、非 object 根类型、或非记录值——都会在注册时以 `JsonSchemaError` 失败并说明根要求，而不是污染之后每一次模型请求。

只强制根契约。schema 其余部分是不校验的直通：MCP 服务器完全可能使用强制子集之外的 JSON Schema 词汇——MCP SDK 的 zod 转换会输出根 `$schema` 关键字，服务器也常用 `minLength`、`format`、`pattern` 等标准关键字——而提供商才是其自身方言的权威。对 `parameters` 做子集遍历恰恰会拒绝这些合法服务器。

`ToolSchema.parameters` 的 JSDoc 与 `dsh-tools` README 现在写明 object 根契约。注册 `parameters: {}`（模型 API 同样会拒绝）的测试夹具改为注册 `{ type: 'object' }`。第一方工具不受影响：`defineTool` 始终把参数编译成 `{ type: 'object', properties, required }`。

## 考虑过的替代方案

**注册时做完整强制子集校验（`assertObjectJsonSchema`）。** 这初看是一致的做法——沙箱 DSL（`harness.defineTool`）对插件 schema 应用完整子集。但它会破坏真实的 MCP 流量：仓库自己的 MCP fixture 服务器就因为 SDK 的 zod 转 JSON Schema 输出根 `$schema` 关键字而注册失败，任何使用 `minLength`/`format` 之类关键字的服务器也会同样失败。会拒绝当前可用的 MCP 服务器的校验属于回归，因此子集门禁保留在沙箱 DSL（它在注册前先规范化 schema）和结构化输出消费方，而不是裸直通的 `parameters`。

**在 schema 投影或请求时校验，而非注册时。** 注册时失败是能把失败归因到工具注册方的最早点，也与现有 `output.schema` 的姿态一致；请求时才失败仍然是在会话组装完成之后才发作。

## 后果

工具 schema 不是 object 根的第三方插件现在会在注册时以 `JsonSchemaError` 失败并说明根要求——而此前它们会静默卡死会话发出的每一个请求。`dsh-mcp-client` 会包住该失败：被拒绝的一代注册会回滚该服务器的全部工具并记录日志。MCP 服务器与其他直通注册方保留其完整的 JSON Schema 词汇不变——只有根 `type` 被检查。

## 测试

`packages/core/tools/tests/tools.spec.ts` 覆盖新的拒绝面：裸属性表（即被报告的形态）、`parameters: {}`、非 object 根类型、非记录值，以及被接受的 `{ type: 'object' }` 根——外加一个携带 `$schema` 与 `minLength` 的直通 schema，必须仍能注册。`packages/session/session-checkpoint-policy` 的夹具改为注册 object 根参数。
