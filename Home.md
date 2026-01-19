
# 🌌 Aura System Overview

Aura is a UX framework designed for the **Gen AI age**, built on the **UI Retrieval Philosophy**. 

For real enriched experiences, just chatting is not enough. We need to talk, see visuals, and interact with rich interfaces. While "generative UI" attempts to build these on the fly, it often lacks polish and reliability.

Aura takes a different approach: **Retrieval**. It intelligently retrieves, spawns, and composes pre-built, high-quality **AIRs** (Agentic Interface Respondents) into a shared, reactive environment called **The Space**. It is not trying to replace the traditional desktop, but rather to create a dedicated, immersive space for AI-human collaboration.

## Core Philosophy

Aura is built on three pillars:

1.  **The Space (Environment)**: A shared, limitless canvas where all applications coexist. Unlike a desktop, The Space is aware of the relationships between windows.
2.  **AIRs (Agentic Interface Respondents)**: More than just "apps" or "components," AIRs are self-contained agents. They have their own UI, logic, and even "prompt libraries" that allow them to interact with LLMs autonomously.
3.  **Flux (Communication)**: The communication bus that binds the system together. It's a high-speed, holographic signaling protocol that allows AIRs to broadcast their state, intent, or data to any other AIR in The Space.

## Key Features

-   **Spatial Awareness**: Windows (AIRs) know where they are relative to others. They can avoid overlapping, snap to grids, or "Orbit" related content.
-   **Agentic Core**: Every AIR is designed to be AI-native. They expose standard interfaces (`instructions`, `static_code`) that allow the **Controller** (Central Intelligence) to control them programmatically.
-   **Extensibility**: The system is built on a dynamic [[Atmosphere]] (Registry). New AIRs can be added at runtime, similar to installing a plugin or an NPM package.

## Use Cases

-   **Creative Workflows**: The **Chat Interface** can spawn an [[Image AIR|Atmosphere]] to visualize ideas or a [[YouTube Player AIR|Atmosphere]] to find references.
-   **Project Management**: A [[Tasks AIR|Atmosphere]] can manage project to-dos.
-   **Complex Dashboards**: Build mission-control style interfaces where every panel is aware of the others context.

## 🛠 AuraOps (Tooling)

**AuraOps** is the central nervous system for the workspace. It manages:
- **Deployment**: Automatic deployments to Cloud Run and Firebase.
- **Testing**: Local and production validation.
- **Task Management**: CLI-driven task tracking.

## 🎬 Saga (Reference Implementation)

Saga is the flagship product built on top of Aura. It demonstrates the full power of the agentic window manager.

**👉 [[Visit the Saga Homepage|Saga]]** for full documentation, including:

- **Integration**: How Saga hooks into the Aura kernel.
- **Deployment**: Dual-pipeline strategy.
- **Architecture**: Storage and logic deep dives.


