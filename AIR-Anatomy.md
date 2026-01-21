# 🧠 AIR Anatomy

An **Agentic Interface Respondent (AIR)** is the fundamental unit of the Aura architecture. Unlike traditional web components that wait for user input, an AIR is an "agentic" micro-app designed for **Intelligent Orchestration**.

Aura operates on a **[[UI Retrieval Philosophy]]**. Instead of generating interfaces on the fly, it retrieves and mounts pre-built, high-quality AIRs from the [[Atmosphere]] (Registry) based on user intent.

## The Four Pillars

Every AIR is defined by four specialized layers:

### 1. `schema.ts` (The Data)
Defines the state and "shape" of the AIR using Zod. This acts as the contract that the AI understands.

```typescript
export const NoteSchema = z.object({
  title: z.string(),
  content: z.string(),
});
```

### 2. `ui.tsx` (The View)
A standard React component. It is reactive, listening to the shared state managed by [[Flux]] (the system bus).

### 3. `agent.ts` (The Intelligence)
Provides the specific instructions and "personality" for the AIR. This is what the Controller uses to guide user interactions.

### 4. `manifest.ts` (The Identity)
The registration point. It binds the ID, UI, and Agent logic together so the [[Atmosphere]] can discover it.

## Communication via Flux

AIRs don't live in isolation. They communicate through **Flux Signals**. For example:
- A user selects a city in a `Map-AIR`.
- `Map-AIR` broadcasts a signal.
- The `Weather-AIR` (if present) reacts and updates its forecast instantly.

---

### Start Building
Refer to the [[Developer-Guide]] for a step-by-step tutorial on creating your first manifest.
