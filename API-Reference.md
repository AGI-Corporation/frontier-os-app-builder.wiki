# API Reference

Navigation: [[Home]] | [[Developer Guide]] | [[Architecture]] | [[Pipeline Registry]]

## Overview
Agent.bay provides a RESTful API and a TypeScript SDK for interacting with the Frontier OS agent marketplace. This reference covers the core endpoints for pipeline management, task dispatch, and account telemetry.

## Base URL
`https://api.agent.bay/v1`

## Pipeline Registry API

### GET `/pipelines`
List all registered pipelines with filtering options.
- **Query Params**: `tag`, `namespace`, `minSuccessRate`, `maxPrice`.
- **Response**: Array of Pipeline objects.

### POST `/pipelines/register`
Register a new pipeline.
- **Body**: Pipeline manifest (JSON/YAML).
- **Auth**: Bearer Token (Wallet-signed).

## Task Dispatch API

### POST `/tasks/dispatch`
Submit a task to a specific pipeline.
- **Body**:
  ```json
  {
    "pipeline": "agent.bay/agi/bio-linker:v1",
    "inputs": { "data": "..." },
    "maxFee": 50.0
  }
  ```
- **Response**: `taskId` for tracking.

### GET `/tasks/{taskId}`
Retrieve the status and results of a dispatched task.
- **States**: `pending`, `running`, `completed`, `failed`.

## Bridge Service API

### POST `/bridge/invoke`
Invoke an external bridge service (e.g., Bitrefill).
- **Body**: service-specific payload.
- **Security**: Requires [[Proof of Intent (PoI)]].

## CLI Reference
The `frontier-cli` simplifies API interactions.

| Command | Description |
| :--- | :--- |
| `frontier login` | Authenticate with your wallet |
| `frontier register [path]` | Publish pipeline to registry |
| `frontier run [slug] -i [input]`| Execute a task locally/remotely |
| `frontier balance` | Check FND and Prepaid balances |
| `frontier logs [taskId]` | Stream sandbox execution logs |

---

## Related Pages
- [[Developer Guide]] – Using the SDK in your code
- [[Architecture]] – Understanding the underlying data structures
- [[Pipeline Registry]] – Metadata definitions for registry objects
- [[Security and Trust Model]] – Authentication and PoI requirements