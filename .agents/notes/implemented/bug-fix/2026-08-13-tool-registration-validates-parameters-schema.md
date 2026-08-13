# Agent Note: tool registration validates the parameters root contract

Status: implemented

English | [中文](2026-08-13-tool-registration-validates-parameters-schema.zh.md)

## Problem

A third-party DSH plugin registering a tool through the raw `ctx.tools.register()` API could pass a `parameters` value that is not a JSON Schema object — for example a bare per-property map (`{ images: {...}, prompt: {...} }`) instead of an object-rooted schema (`{ type: "object", properties: {...} }`). `ToolSchema.parameters` is forwarded verbatim to the model provider, and every model function-calling API requires an object root. The provider then rejects EVERY request with `400 INVALID_REQUEST`:

```
Invalid schema for function 'vision_query': schema must be a JSON Schema of 'type: "object"', got 'type: null'.
```

The failure surfaces mid-turn, repeats on every subsequent turn, and names neither the offending tool nor the mistake, so one malformed plugin bricks the whole session with an opaque upstream error. The registry already validated `output.schema` at registration (`assertSupportedJsonSchema`) but accepted any `parameters` value unchecked.

## Decision

`ToolRuntime.register()` now enforces the model API's root contract on `parameters` immediately after the existing `output.schema` validation: `parameters` must be a plain record whose root declares `type: "object"`. Anything else — a bare property map, `{}`, a non-object root type, or a non-record value — fails at registration with a `JsonSchemaError` explaining the root requirement, instead of poisoning every later model request.

Only the root contract is enforced. The rest of the schema is unvalidated pass-through: MCP servers legitimately emit JSON Schema vocabulary outside the enforced subset — the MCP SDK's zod conversion emits a root `$schema` keyword, and servers commonly use `minLength`, `format`, `pattern`, and other standard keywords — and the provider is the authority on its own dialect. A subset walk over `parameters` would reject exactly those legitimate servers.

The `ToolSchema.parameters` JSDoc and the `dsh-tools` README now state the object-root contract. Test fixtures that registered `parameters: {}` (which the model API rejects just the same) now register `{ type: 'object' }`. First-party tools are unaffected: `defineTool` always compiles parameters to `{ type: 'object', properties, required }`.

## Alternatives considered

**Full enforced-subset validation (`assertObjectJsonSchema`) at registration.** This initially looked like the consistent choice — the sandbox DSL (`harness.defineTool`) applies the full subset to plugin schemas. It breaks real MCP traffic: the repo's own MCP fixture servers failed registration because the SDK's zod-to-JSON-Schema conversion emits a root `$schema` keyword, and any server using `minLength`/`format`/similar would fail the same way. A validation that rejects currently working MCP servers is a regression, so the subset gate stays on the sandbox DSL (which normalizes schemas before registering them) and on structured-output consumers, not on raw pass-through `parameters`.

**Validate at schema projection or request time instead of registration.** Failing at registration is the earliest point that can attribute the failure to the tool's registrant, and matches the existing `output.schema` posture; a request-time failure still strikes after the session is composed.

## Consequences

Third-party plugins whose tool schemas are not object-rooted now fail at registration with a `JsonSchemaError` naming the root requirement, where previously they silently bricked every request the session made. `dsh-mcp-client` contains the failure: a rejected generation rolls back that server's tools and logs the error. MCP servers and other pass-through registrants keep their full JSON Schema vocabulary unchanged — only the root `type` is checked.

## Testing

`packages/core/tools/tests/tools.spec.ts` covers the new rejection surface: a bare property map (the reported shape), `parameters: {}`, a non-object root type, a non-record value, and the accepting `{ type: 'object' }` root — plus a pass-through schema carrying `$schema` and `minLength` that must still register. `packages/session/session-checkpoint-policy` fixtures register object-rooted parameters.
