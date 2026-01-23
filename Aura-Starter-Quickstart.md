# ⚡ Aura Starter Quickstart

This guide will help you get your first **Agentic Interface Respondent (AIR)** up and running in less than 5 minutes. Aura is designed to be zero-config, allowing you to focus on building intelligent interfaces while we handle the AI infrastructure.

## 1. Prerequisites

Before you begin, ensure you have the following installed:
- **Node.js**: Version 18.0 or higher.
- **NPM**: Standard with Node.js.

## 2. Generate Your Project

Open your terminal and use our interactive CLI to scaffold your workspace:

```bash
npx @minnai/create-aura-app@latest my-aura-app
```

### Configuration Options
When prompted, we recommend the following for your first project:
- **Template**: `Starter` (Includes a basic AIR example).
- **Language**: `TypeScript` (For best type safety and AI alignment).
- **Install Dependencies**: `Yes`.

## 3. Launch the Environment

Aura uses **The Space**—a shared, reactive canvas for your AI agents. 

```bash
cd my-aura-app
npm run dev
```

Your browser should automatically open to `http://localhost:5173`. 

## 4. The "Magic Moment"

By default, your new project is connected to the **Aura Free Proxy**. This allows you to start chatting with Gemini 2.5 and performing Google/YouTube searches immediately without needing your own API keys.

---

### What's Next?
- Learn more about [[Aura Starter Rate Limits]] during your trial period.
- Deep dive into the [[AIR Anatomy]] to build your own agents.
- Ready for production? Follow the [[Aura Starter Upgrade Guide]] to add your own keys.
