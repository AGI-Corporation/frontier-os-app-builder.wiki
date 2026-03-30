# Evolution Bridge Service

> **Navigation:** [[Home]] | [[Architecture]] | [[Core Concepts]] | [[Pipeline Registry]] | [[Task Dispatch and Routing Logs]]

---

## Overview

The `EvolutionBridgeService` is the typed interface contract at the heart of agent.bay's [[Architecture]]. It decouples the Marketplace UI from all backend, on-chain, and pipeline integrations, making it possible to swap implementations without touching the UI layer.

**File:** `app-x402-agent-market/src/lib/evolution-bridge.ts`  
**Pattern:** Interface + factory function  
**Current default:** In-memory mock implementation

---

## Interface Definition

```typescript
interface EvolutionBridgeService {
  // Pipeline management
  listPipelines(): Promise<EvolutionPipeline[]>
  getPipeline(id: string): Promise<EvolutionPipeline | null>
  registerPipeline(params: RegisterPipelineParams): Promise<EvolutionPipeline>
  syncPipeline(id: string): Promise<EvolutionPipeline>

  // Task management
  dispatchTask(params: DispatchTaskParams): Promise<EvolutionTask>
  listTasks(pipelineId?: string): Promise<EvolutionTask[]>
  getTask(id: string): Promise<EvolutionTask | null>

  // Observability
  getRoutingLogs(taskId?: string): Promise<TaskRoutingLog[]>
}
```

---

## Method Reference

### `listPipelines()`

Returns all registered self-evolving pipelines available in the marketplace.

```typescript
listPipelines(): Promise<EvolutionPipeline[]>
```

- **Returns:** Array of `EvolutionPipeline` objects sorted by registration order.
- **Mock behavior:** Returns the in-memory pipeline store, including all built-in and user-registered pipelines.
- **Use case:** Populating the marketplace listing view.

---

### `getPipeline(id)`

Fetches a single pipeline by its unique ID.

```typescript
getPipeline(id: string): Promise<EvolutionPipeline | null>
```

- **Returns:** `EvolutionPipeline` if found, `null` if not.
- **Use case:** Pipeline detail pages, task dispatch pre-flight.

---

### `registerPipeline(params)`

Registers a new self-evolving pipeline in the marketplace.

```typescript
interface RegisterPipelineParams {
  name: string
  description: string
  roles: EvolutionAgentRole[]
  endpoint: string
  paymentAddress: string
  pricePerTask: number
}

registerPipeline(params: RegisterPipelineParams): Promise<EvolutionPipeline>
```

- **Returns:** The created `EvolutionPipeline` with auto-generated `id`, `ownerAddress`, `taskCount: 0`, and `isActive: true`.
- **Mock behavior:** Pushes to in-memory store, logs to console.
- **Production behavior:** Persists to DB, validates `paymentAddress`, optionally verifies `endpoint` health.
- **See also:** [[Pipeline Registry]]

---

### `syncPipeline(id)`

Syncs a pipeline's state, updating the `syncedAt` timestamp. Acts as a heartbeat between agent.bay and the underlying evolution engine.

```typescript
syncPipeline(id: string): Promise<EvolutionPipeline>
```

- **Returns:** Updated `EvolutionPipeline` with fresh `syncedAt`.
- **Mock behavior:** Updates timestamp in-memory and returns the pipeline.
- **Production behavior:** Pulls live state from the pipeline backend, reflects health, balance, and evolution policy updates.

---

### `dispatchTask(params)`

Dispatches a funded task to a pipeline role. This is the primary action in agent.bay.

```typescript
interface DispatchTaskParams {
  pipelineId: string
  role: EvolutionAgentRole
  title: string
  description: string
  amountFnd: number
  transactionHash: string
}

dispatchTask(params: DispatchTaskParams): Promise<EvolutionTask>
```

- **Returns:** Created `EvolutionTask` with `status: 'running'`.
- **Mock behavior:**
  1. Creates outbound `TaskRoutingLog`.
  2. Creates task with `status: 'running'`.
  3. After async delay: creates inbound log, sets `status: 'completed'`.
  4. Increments pipeline `taskCount`.
- **Production behavior:** Verifies x402 `transactionHash`, deducts from Bitrefill balance, POSTs to `endpoint`, records routing logs.
- **See also:** [[Task Dispatch and Routing Logs]]

---

### `listTasks(pipelineId?)`

Lists tasks, optionally filtered by pipeline.

```typescript
listTasks(pipelineId?: string): Promise<EvolutionTask[]>
```

- **Returns:** All tasks if `pipelineId` is undefined; tasks for the specified pipeline otherwise.
- **Use case:** Task history panels, evolution analytics dashboards.

---

### `getTask(id)`

Fetches a single task including its embedded routing logs.

```typescript
getTask(id: string): Promise<EvolutionTask | null>
```

- **Returns:** `EvolutionTask` with `logs` populated, or `null` if not found.
- **Use case:** Task detail view, payment audit trail.

---

### `getRoutingLogs(taskId?)`

Fetches routing logs across all tasks, or for a specific task.

```typescript
getRoutingLogs(taskId?: string): Promise<TaskRoutingLog[]>
```

- **Returns:** All routing logs if `taskId` is undefined; logs for the specified task otherwise.
- **Use case:** Observability dashboards, evolution engine input, payment audit views.

---

## Factory Function

```typescript
function createEvolutionBridgeService(): EvolutionBridgeService
```

The factory function is the single entry point for obtaining a bridge service instance. Import and call it in the UI layer:

```typescript
import { createEvolutionBridgeService } from './lib/evolution-bridge'

const bridge = createEvolutionBridgeService()

// Use any bridge method
const pipelines = await bridge.listPipelines()
```

---

## Swapping Implementations

To replace the mock with a production backend, create a new class or object that satisfies `EvolutionBridgeService` and update the factory:

```typescript
// production-bridge.ts
export function createEvolutionBridgeService(): EvolutionBridgeService {
  return {
    async listPipelines() {
      return fetch('/api/pipelines').then(r => r.json())
    },
    async dispatchTask(params) {
      // verify x402, deduct Bitrefill balance, POST to endpoint
    },
    // ... implement all methods
  }
}
```

No changes are needed in the UI layer.

---

## Related Pages

- [[Architecture]] — Where the bridge fits in the system
- [[Core Concepts]] — All types used by the bridge
- [[Pipeline Registry]] — `registerPipeline` and `syncPipeline` in depth
- [[Task Dispatch and Routing Logs]] — `dispatchTask` and `getRoutingLogs` in depth
- [[Developer Guide]] — How to instantiate and use the bridge in development