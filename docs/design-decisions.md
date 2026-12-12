# Patterns & design decisions

## Architectural choices

| Decision | Benefit | Trade-off |
| --- | --- | --- |
| Provider adapters | Isolate SDK and API changes | Maintain capability-specific mappings |
| Modular conversation model | Separate context and persistence responsibilities | Coordinate consistency across records |
| Explicit provider resolution | Predictable model selection and access | Maintain routing configuration |
| Governed tool dispatcher | Enforce business and security constraints | Additional validation and policy boundaries |
| Optional asynchronous delivery | Decouple long-running operations | Requires delivery state and recovery policies |
| Structured diagnostics | Support debugging and operational analysis | Requires redaction and retention controls |

## Resilience

Use bounded timeouts, cancellation and circuit breakers at provider boundaries. Retry transient failures only when safe; do not blindly retry business operations with side effects. Permit fallback only when authorized and compatible with the requested model capabilities, data policies and execution semantics.

If streaming has already emitted content, avoid silently switching providers and presenting the result as one uninterrupted response.

## Context and security

- Select conversation history according to context limits and application needs.
- Scope conversation access and provider configuration to the authorized tenant or application.
- Validate tool arguments and enforce least-privilege permissions.
- Redact credentials, sensitive payloads and private context from logs.
- Authenticate callbacks and protect against replay; validate destinations against an allowlist.
- Limit tool iterations, request size, token usage and execution budgets.

## Verification

Recommended checks include adapter contract tests, tool authorization tests, conversation-state tests, streaming cancellation tests and asynchronous delivery tests. Operational evaluation should measure latency, token usage, errors and tool outcomes without assuming any performance result in advance.

## Technology references

- [NestJS](https://docs.nestjs.com/)
- [OpenAI API](https://platform.openai.com/docs/)
- [Anthropic developer documentation](https://platform.claude.com/docs/)
- [Model Context Protocol](https://modelcontextprotocol.io/)
- [LM Studio](https://lmstudio.ai/docs)
- [Ollama](https://docs.ollama.com/)
- [RabbitMQ](https://www.rabbitmq.com/docs)
- [MassTransit](https://masstransit.io/)

This is a generalized reference design. Optional operational patterns are recommendations, not assertions of production deployment.
