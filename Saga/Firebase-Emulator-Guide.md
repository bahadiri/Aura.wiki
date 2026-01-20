# Firebase & Emulator Setup

This guide covers the Firebase configuration for Saga, including local development with the Firebase Emulator Suite.

---

## Folder Structure

Saga's Firebase configuration is organized within the `ops/` directory:

```
ops/
├── deployment/
│   └── firebase/           # 📋 Configuration (Code)
│       ├── firebase.json       # Main Firebase config
│       ├── firestore.rules     # Firestore security rules
│       ├── firestore.indexes.json
│       ├── storage.rules       # Storage security rules
│       └── .firebaserc         # Project aliases
│
├── data/
│   └── emulator/           # 💾 Local State (Data)
│       └── .datastore/         # Emulator snapshots (gitignored)
│
└── services/
    └── firebase.py         # CLI service definition
```

### Why Two Folders?

| Folder | Purpose | Git Tracked? |
|--------|---------|--------------|
| `ops/deployment/firebase/` | **Configuration**: Firebase settings, security rules, indexes | ✅ Yes |
| `ops/data/emulator/` | **Local State**: Database snapshots for persistence between sessions | ❌ No (gitignored) |

This separation keeps your **code** (config) cleanly separate from **state** (data), preventing accidental commits of test data.

---

## CLI Commands

The `ops` CLI provides a unified interface for managing the Firebase Emulator.

### Start Emulator

```bash
py ops/cli.py firebase start
# or explicitly:
py ops/cli.py firebase emulator start
```

This command:
1. Launches the Firebase Emulator Suite (Firestore, Auth, Storage, Hosting, UI)
2. Imports existing data from `ops/data/emulator/`
3. Exports data on exit for persistence

**Emulator Ports:**
| Service | Port | URL |
|---------|------|-----|
| Firestore | 8080 | http://localhost:8080 |
| Auth | 9099 | http://localhost:9099 |
| Storage | 9199 | http://localhost:9199 |
| Emulator UI | 4000 | http://localhost:4000 |

### Stop Emulator

```bash
py ops/cli.py firebase stop
# or explicitly:
py ops/cli.py firebase emulator stop
```

This gracefully terminates the emulator process and saves data to `ops/data/emulator/`.

### Test Emulator Health

```bash
py ops/cli.py firebase test
# or explicitly:
py ops/cli.py firebase emulator test
```

Checks if the emulator is running by verifying port `8080` is listening.

---

## Configuration Details

### `firebase.json`

Located at `ops/deployment/firebase/firebase.json`:

```json
{
    "firestore": {
        "rules": "firestore.rules",
        "indexes": "firestore.indexes.json"
    },
    "storage": {
        "rules": "storage.rules"
    },
    "hosting": {
        "public": "../../../Saga/frontend/dist",
        "rewrites": [{ "source": "**", "destination": "/index.html" }]
    },
    "emulators": {
        "auth": { "port": 9099 },
        "firestore": { "port": 8080 },
        "storage": { "port": 9199 },
        "ui": { "enabled": true, "port": 4000 }
    }
}
```

### Data Persistence

The emulator automatically:
- **Imports** data from `ops/data/emulator/` on startup
- **Exports** data to `ops/data/emulator/` on shutdown

This means your test users, documents, and files persist between sessions.

> ⚠️ **Note**: The `ops/data/emulator/` folder should be in `.gitignore` to prevent committing local test data.

---

## Saga Local Development Stack

For full local development, start the complete stack:

```bash
py ops/cli.py saga launch
```

This command starts (in order):
1. **Firebase Emulator** (Firestore, Auth, Storage)
2. **Saga Backend** (Python/FastAPI)
3. **Saga Frontend** (Vite/React)

Each service is health-checked before proceeding to the next.

---

## Environment Variables

The following variables are used by the emulator (defined in `ops/.env`):

| Variable | Description | Default |
|----------|-------------|---------|
| `FIREBASE_PROJECT_ID` | GCP/Firebase project ID | `saga-9dd98` |
| `FIREBASE_FIRESTORE_PORT` | Firestore emulator port | `8080` |

---

## Troubleshooting

### Emulator Won't Start
1. Check if another process is using port 8080: `netstat -ano | findstr "8080"`
2. Kill the blocking process: `taskkill /F /PID <pid>`
3. Retry: `py ops/cli.py firebase start`

### Data Not Persisting
1. Ensure the emulator exits gracefully (don't force-kill)
2. Check that `ops/data/emulator/.datastore/` exists
3. Verify the `--export-on-exit` flag is in the CLI command

### "Could not find config" Error
Ensure you're running the CLI from the workspace root (`c:\Users\bahad\workspace\2026`), not from inside `ops/`.

---

## Related Documentation

- [Deployment Guide](Deployment-Guide) - Production deployment via GitHub Actions
- [Developer Guide](../Developer-Guide) - Local development setup
- [Saga Home](../Saga) - Saga project overview
