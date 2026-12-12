# Architecture & contracts

## Modular boundaries

The gateway exposes a stable application-facing API while keeping provider-specific behavior inside adapters.

| Domain | Core concepts |
| --- | --- |
| Conversations | Conversation identity, participants and lifecycle |
| Threads | Conversation segments, context and state |
| Messages | Role, content, tool references and processing status |
| Providers | Model identity, capabilities and effective configuration |
| Tools | Registered operation, input schema, authorization and result |
| Requests | Correlation identity, delivery mode and execution outcome |

Conversation, thread and message persistence may be separated logically without requiring separate deployments.

## Request lifecycle

```mermaid
sequenceDiagram
    participant A as Application
    participant G as Gateway
    participant P as Provider adapter
    participant T as Tool dispatcher
    participant S as Business service
    A->>G: Request with conversation context
    G->>G: Authorize and resolve provider
    G->>P: Normalized model request
    P-->>G: Response or tool proposal
    opt Authorized tool proposal
        G->>T: Validate schema and policy
        T->>S: Invoke operation
        S-->>T: Structured result
        T-->>G: Tool result
        G->>P: Continue with tool result
        P-->>G: Final response
    end
    G-->>A: Response with correlation metadata
```

A tool call is a proposal, not authorization. The dispatcher validates access, arguments and operation constraints independently of the model. Tool outputs are treated as data, not trusted instructions.

## Provider abstraction

Normalize messages, tool definitions, finish reasons and usage metadata where supported. Preserve provider capabilities explicitly rather than pretending all models support identical features. Unsupported structured output, streaming or tool features should produce actionable diagnostics.

Resolve provider and model configuration within the authorized application or tenant scope. Keep credentials outside persisted conversation records and public response contracts.

## Delivery modes

| Mode | Behavior |
| --- | --- |
| Synchronous HTTP | Return the completed response within an explicit timeout budget. |
| Server-Sent Events (SSE) | Deliver incremental events and a terminal outcome; handle disconnects explicitly. |
| Asynchronous | Accept a request, assign an operation identity and deliver the outcome through an authorized callback or status endpoint. |

For asynchronous workloads, a broker can decouple processing from delivery. Durable delivery, deduplication and idempotency require explicit design and verification; a message broker alone does not guarantee them.

## Boundaries

The gateway owns model integration and conversational processing. A workflow engine owns higher-level orchestration when needed. Business services own their domain mutations and authorization decisions. This prevents the gateway from becoming a general-purpose workflow engine or an ungoverned tool executor.
