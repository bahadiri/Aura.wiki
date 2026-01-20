# AIR Configuration

This page documents how AIRs (Atmospheric Intelligence Resources) are configured within Aura projects.

## Two-Layer Configuration Model

Aura uses a two-layer configuration approach:

| Layer | Location | Purpose |
|-------|----------|---------|
| **Core Settings** | `AuraProvider` | App-wide infrastructure (API keys, backend URL) |
| **AIR Settings** | `config.json` in each AIR folder | Per-AIR behavior customization |

## Layer 1: Core Settings

Core settings are provided once at the application root:

```tsx
import { AuraProvider } from '@aura/core';

function App() {
  return (
    <AuraProvider config={{
      geminiApiKey: process.env.GEMINI_API_KEY,
      backendUrl: "https://my-backend.com/api"
    }}>
      <MyApp />
    </AuraProvider>
  );
}
```

All AIRs automatically inherit these settings via `useAura()`.

## Layer 2: AIR-Specific Settings

Each AIR contains its own `config.json` file:

```
ambience/
├── plot-air/
│   ├── index.tsx
│   └── config.json    ← AIR-specific settings
├── character-air/
│   ├── index.tsx
│   └── config.json
```

### Example config.json

```json
{
  "enabled": true,
  "settings": {
    "maxResults": 10,
    "language": "en",
    "showSpoilers": false
  }
}
```

### How It Works

1. **AIR authors** define the config schema and sensible defaults.
2. **Developers** download the AIR to their Ambience (it includes `config.json`).
3. **Customization** is optional — edit `config.json` to override defaults.
4. **Zero-config default** — if an AIR only needs the Gemini key, no config edits are needed.

## Configuration Flow

```
┌─────────────────────────────────────────────────────────────┐
│  AuraProvider (Core Settings)                               │
│    └── geminiApiKey, backendUrl                             │
└─────────────────────────────────────────────────────────────┘
                           │
                           ▼
┌─────────────────────────────────────────────────────────────┐
│  Ambience (Downloaded AIRs)                                 │
│    ├── plot-air/                                            │
│    │     ├── index.tsx     ← calls useAura() for core keys  │
│    │     └── config.json   ← AIR-specific overrides         │
│    └── character-air/                                       │
│          ├── index.tsx                                      │
│          └── config.json                                    │
└─────────────────────────────────────────────────────────────┘
```

## Best Practices

- **AIR authors**: Always provide sensible defaults in `config.json`.
- **Developers**: Only edit `config.json` if you need to customize behavior.
- **Never hardcode API keys** in AIRs — always use `useAura()` to access core settings.

## See Also

- [Atmosphere](Atmosphere.md) — The central repository of published AIRs
- [SDK Overview](SDK-Overview.md) — Core Aura SDK documentation
