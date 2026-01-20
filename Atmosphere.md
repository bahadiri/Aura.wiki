# 🌍 The Atmosphere

**The Atmosphere** is now a **reviewed registry** included in the main repository. It serves as the definitive source for "AIRs" (Aura Integrated Resources), allowing any developer to contribute and extend the system capabilities.

Our primary goal for the AURA project is to have **1000 AIRs** available in the Atmosphere.

## 🚀 Stage Two: The Super App

Once we reach our 1000 AIR goal, we will transition to **Stage Two**: The creation of a **Super App**. This application will:
- **Centralize Credentials**: Handle all secure credentials needed for various integrated AIRs.
- **Dynamic Ambience**: Support a massive local **Ambience** capable of downloading and caching AIRs on-the-go from the **Atmosphere** as needed.
- **Seamless Registry Integration**: Real-time integration with the AIR Registry for immediate resource discovery and usage.

## 🏠 Ambience vs. 🌍 Atmosphere

**Ambience** is your local environment's copy or local storage of AIRs. When you download an AIR from the global **Atmosphere**, it is stored in your project's **Ambience**. This allows for offline usage, local customizations, and project-specific resource management.

For details on how to configure AIRs in your Ambience, see [AIR Configuration](AIR-Configuration.md).

### 🔄 AIR Life Cycle

The journey of an AIR from creation to project integration:

1.  **Creation**: 👤 **AIR Creator** develops a custom AIR.
2.  **Local Testing**: 💻 **Project Dev** tests it in a local **Ambience**.
3.  **Submission**: AIR is sent for central review.
4.  **Review**: ✅ Security and functionality checks by the CORE team.
5.  **Atmosphere**: Approved AIRs are included in the global **Atmosphere**.
6.  **Distribution**: 💻 **Project Dev** downloads AIRs into their **Ambience**.
7.  **Interaction**: 👥 **Users** interact with the AIRs within the project.

```mermaid
graph TD
    %% One Flow: The Life of an AIR
    START["📦 AIR Source"] --> TEST["🔍 Locally Tested"]
    TEST --> REV["✅ Reviewed & Approved"]
    REV --> ATMO["☁️ Included in Atmosphere"]
    ATMO --> DOWN["📥 Downloaded"]
    DOWN --> AMBI["🏠 Stored in Project Ambience"]
    AMBI --> USE["👥 Interacted by Users"]

    subgraph "CLOUD"
        REV
        ATMO
    end

    subgraph "LOCAL"
        START
        TEST
        DOWN
        AMBI
        USE
    end

    %% Personas interacting with the flow
    P1["<span style='font-size:60px'>👤</span><br/><b>AIR Creator</b>"] -.-> START
    P2["<span style='font-size:60px'>👤</span><br/><b>Project Dev</b>"] -.-> DOWN
    P3["<span style='font-size:60px'>👥</span><br/><b>Users</b>"] -.-> USE

    style ATMO fill:#00d4ff,stroke:#000,stroke-width:2px,color:#000
    style AMBI fill:#7bed9f,stroke:#000,stroke-width:2px,color:#000
    style P1 fill:none,stroke:none
    style P2 fill:none,stroke:none
    style P3 fill:none,stroke:none
```

## Role & Responsibility

The Atmosphere acts as the **Gatekeeper** and **Library** for the Controller. It ensures that only valid, safe, and compatible agents are allowed to interact with the system.

### 1. Gatekeeper (Validation)
When a new AIR is introduced (e.g., loaded from a plugin), the Atmosphere validates it against the **AIR Standard (v0.1)**. It checks for:
-   **Identity**: Unique ID and metadata.
-   **Safety**: Sandboxing requirements.
-   **Interface**: Compliance with the `AIRManifest`.

### 2. Library (Discovery)
The Controller consults the Atmosphere to know what is possible.
-   *"Do we have an agent that can handle Weather?"* -> Atmosphere checks its index.
-   *"Spawn the Chat Agent"* -> Atmosphere provides the component definition.

## Available AIRs

The following AIRs are currently available in the Atmosphere:

### 🎭 Characters AIR
Analyze and visualize characters from movies or stories.
[Source](https://github.com/bahadiri/Aura/tree/main/src/atmosphere/characters)

### 🖼️ Image AIR
Search for images using Google or TMDB APIs to visualize concepts.
[Source](https://github.com/bahadiri/Aura/tree/main/src/atmosphere/image)

### 📝 Note Taker AIR
Take notes during brainstorming sessions, available as a side panel or popped-out window.
[Source](https://github.com/bahadiri/Aura/tree/main/src/atmosphere/note-taker)

### 📜 Plot AIR
Generate and display plot outlines or story beats.
[Source](https://github.com/bahadiri/Aura/tree/main/src/atmosphere/plot)

### ✅ Tasks AIR
Manage project tasks and todo lists directly within Aura.
[Source](https://github.com/bahadiri/Aura/tree/main/src/atmosphere/tasks)

### 📺 YouTube Player AIR
Search for and play YouTube videos directly in the workspace.
[Source](https://github.com/bahadiri/Aura/tree/main/src/atmosphere/youtube-player)
