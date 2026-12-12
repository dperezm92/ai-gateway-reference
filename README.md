# AI Gateway Reference

**A modular architecture for multi-provider AI integration and conversational systems.**

![Architecture](https://img.shields.io/badge/Architecture-Reference%20Design-334155?style=flat-square)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![NestJS](https://img.shields.io/badge/NestJS-E0234E?style=flat-square&logo=nestjs&logoColor=white)
![MCP](https://img.shields.io/badge/Protocol-MCP-475569?style=flat-square)
![RabbitMQ](https://img.shields.io/badge/RabbitMQ-FF6600?style=flat-square&logo=rabbitmq&logoColor=white)

## Overview

A reference design for integrating cloud and local language models behind a consistent application API. The gateway isolates provider-specific protocols, coordinates conversational context and connects AI applications to external tools and business services.

The architecture distills practical integration patterns into a reusable design. It is a documentation-only case study, not a deployable gateway.

## Architecture

```mermaid
flowchart TD
    A["Applications & workflow runtimes"] --> B["Gateway API"]
    B --> C["Conversation coordinator"]
    C --> D["Threads & messages"]
    C --> E["Context assembly"]
    C --> F["Provider routing"]
    E --> F
    F --> G["Provider adapters"]
    G --> H["Cloud LLM APIs"]
    G --> I["Local LLM endpoints"]
    G --> J["Normalized model response"]
    J --> C
    C --> K["Governed tool dispatcher"]
    K --> L["MCP servers & business APIs"]
    K --> C
    C --> M["Response delivery"]
    M --> N["HTTP / SSE / Webhooks"]
    D --> O["Persistence"]
    C --> P["Tracing & diagnostics"]
```

| Component | Responsibility |
| --- | --- |
| Gateway API | Stable request and response contracts, authentication and request validation. |
| Conversation coordinator | Coordinate messages, threads, context and model interaction. |
| Provider adapters | Translate provider-specific requests, responses and streaming events. |
| Provider routing | Resolve permitted providers and models according to configuration and capabilities. |
| Tool dispatcher | Validate and authorize tool requests; return structured results. |
| Response delivery | Synchronous responses, streaming and optional asynchronous delivery. |
| Persistence & diagnostics | Conversation state, correlation, usage and failure information. |

## Engineering focus

- **Multi-provider integration:** stable application contracts over heterogeneous model APIs.
- **Conversation lifecycle:** separate conversation, thread and message responsibilities.
- **Context management:** assemble relevant history, instructions and tool results within model limits.
- **Governed tool execution:** separate model-proposed calls from authorized business operations.
- **Resilience:** explicit timeout, retry, circuit breaker and fallback policies.
- **Asynchronous integration:** decouple long-running operations from immediate HTTP responses when needed.

## Technology positioning

| Technology | Architectural role |
| --- | --- |
| TypeScript / Node.js / NestJS | Modular gateway services and API boundaries. |
| OpenAI APIs / Anthropic SDK | Cloud language-model integrations. |
| LM Studio / Ollama | Local model inference and experimentation. |
| Model Context Protocol (MCP) | Standardized tool and resource integration where applicable. |
| MongoDB / Redis | Persistent conversation records and optional caching. |
| RabbitMQ / MassTransit | Optional messaging infrastructure and .NET service integration; MassTransit belongs to .NET consumers, not the Node.js gateway. |
| HTTP / SSE / Webhooks | Synchronous, streaming and asynchronous delivery. |

These technologies illustrate implementation choices, not mandatory dependencies or a claim that every combination is deployed.

## Example use case

A business application requests an AI-assisted service response. The gateway resolves the configured provider, assembles conversational context and sends a normalized request to its adapter. If the model requests a permitted tool, the dispatcher validates the arguments and invokes the external service. The result returns to the model, and the gateway delivers the final response with correlation metadata.

## Documentation

| Document | Contents |
| --- | --- |
| [Architecture & contracts](docs/architecture.md) | Modular responsibilities, model integration and conversation lifecycle. |
| [Patterns & design decisions](docs/design-decisions.md) | Routing, resilience, security, asynchronous delivery and trade-offs. |

## Related portfolio studies

[Browse the engineering knowledge base and related architecture studies](https://github.com/dperezm92/agentic-engineering-knowledge-base).

---

*Software Engineering · Applied AI · Integration Architecture · Distributed Systems*
