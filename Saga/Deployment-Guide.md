

## Overview

Saga uses a **GitOps-driven** deployment strategy powered by **GitHub Actions**. Deployments are targeted at the **`prod`** branch, decoupled from day-to-day development on `main`.

- **Infrastructure**: Python Backend (Cloud Run), React Frontend (Firebase Hosting).
- **Strategy**: "Backend First" rollout with version validation.
- **Automation**: Managed via `ops` CLI, executed by GitHub Actions.

---

## Deployment Workflow

### 1. Development (`main`)
Feature development happens on the `main` branch. Changes are pushed to `main` continuously. This branch serves as the "Staging" environment equivalent for local testing.

### 2. Production Release (`prod`)
To release to production, code is merged from `main` into the dedicated `prod` branch. This merge event triggers the [Deploy Saga](https://github.com/bahadiri/Saga/blob/main/.github/workflows/deploy.yml) workflow in GitHub Actions.

### 3. Verification
After the pipeline completes, a verification step tracks the deployment via the `/api/health` endpoint to ensure the version and timestamp have updated accordingly.

**Key Features:**
*   **Decoupled & Parallel**: Backend and Frontend builds run independently.
*   **Smart Filtering**: Steps are skipped if the corresponding code (`backend/` or `frontend/`) hasn't changed.
*   **Static Configuration**: Frontend builds use a stable Backend URL variable.

---

## Aura Integration Strategy

We use a **Dual Resolution Strategy** to handle the `@minnai/aura` dependency, optimizing for both developer experience and production stability.

### 1. Local Development (Speed & HMR)
*   **Goal**: Instant feedback when editing Aura source code.
*   **Mechanism**: **Vite Aliasing** (Configured in `vite.config.ts`).
*   **Behavior**:
    *   When running `npm run dev`, Vite detects the development environment.
    *   `@minnai/aura` is aliased directly to the local source: `../../Aura/src`.
    *   `react` and `react-dom` are aliased to Saga's `node_modules` to prevent "Duplicate React" hook errors.
*   **Result**: You can edit `Aura` files and see changes immediately in `Saga` without running `npm link` or `npm build`.

### 2. Production Release (Stability)
*   **Goal**: Reproducible, immutable builds.
*   **Mechanism**: **Standard NPM Dependency**.
*   **Behavior**:
    *   The `prod` build uses the `package.json` dependency: `"@minnai/aura": "^0.1.4"`.
    *   Vite aliases are **disabled**.
    *   The compiler uses the installed package from `node_modules`.
*   **Result**: The deployed application uses the exact version published to NPM, ensuring no accidental local changes leak into production.

---

We use the `ops` CLI to manage this workflow safely.

### Deploy
To deploy the current state of `main` to `prod`:

```bash
# Checks git status, merges main -> prod, and pushes to origin
python ops/cli.py saga deploy
```

> **Note**: This command **exits** after pushing. It does not wait for the build to finish (which takes ~3-5 minutes).

### Validate
To verify the deployment was successful:

```bash
# Fetches remote version and timestamp
python ops/cli.py saga validate
```

*Example Output:*
```text
[Validate] Testing proper.saga.ai...
  ✅ Health endpoint OK
  ✅ Root endpoint OK
  ✅ Version: 1.2.0 (Timestamp: 2026-01-19T14:30:00Z)
[SUCCESS] Validation Passed!
```

---

## Deployment Sequences

### Standard Deployment (Non-Breaking)

1.  **Backend First**: CI deploys Backend.
2.  **Frontend Second**: CI builds Frontend (capturing new Backend URL if changed) and deploys to Firebase.

```mermaid
sequenceDiagram
    participant Dev as Developer
    participant Git as GitHub (Prod)
    participant CI as GitHub Actions
    participant BE as Cloud Run
    participant FE as Firebase Hosting
    
    Dev->>Git: Merge main -> prod
    Git->>CI: Trigger "Deploy Saga"
    
    par Backend Pipeline
        CI->>CI: Check 'backend/**' changes
        alt Changed
            CI->>BE: Build & Deploy Backend
            Note over BE: New Version Live
        else Unchanged
            CI->>CI: Skip Steps
        end
    and Frontend Pipeline
        CI->>CI: Check 'frontend/**' changes
        alt Changed
            CI->>FE: Build (using SAGA_API_URL) & Deploy
            Note over FE: Wired to BE
        else Unchanged
            CI->>CI: Skip Steps
        end
    end
```

### Breaking API Changes

Refer to the strict protocol for breaking changes:
1.  **Dual-Support Backend** (v2.0 supports v1 & v2).
2.  **Frontend Update** (v2.0 uses v2).
3.  **Cleanup Backend** (v2.1 removes v1).

---

## Emergency Rollback

### Frontend Rollback
```bash
firebase hosting:rollback --site saga-9dd98
```

### Backend Rollback
```bash
gcloud run services update-traffic saga-backend \
  --to-revisions=<previous-revision>=100 \
  --region=us-central1
```

## 📊 Monitoring & Dashboards

Direct links to operational dashboards for monitoring and debugging:

| Service | Dashboard Link | Purpose |
| :--- | :--- | :--- |
| **GitHub Actions** | [Workflow Runs](https://github.com/bahadiri/Saga/actions) | Check build/deploy status and logs |
| **Cloud Run** | [Service Metrics](https://console.cloud.google.com/run/detail/us-central1/saga-backend/metrics?project=saga-9dd98) | CPU, Memory, Request Count, Latency |
| **Cloud Logs** | [Backend Logs](https://console.cloud.google.com/logs/query;query=resource.type%3D%22cloud_run_revision%22%20resource.labels.service_name%3D%22saga-backend%22?project=saga-9dd98) | View app logs, errors, and print statements |
| **Firebase** | [Hosting Dashboard](https://console.firebase.google.com/project/saga-9dd98/hosting/sites) | Frontend deployment history and domains |

## 🔐 IAM & Workload Identity Setup

GitHub Actions authenticates to GCP using **Workload Identity Federation** (WIF), avoiding static service account keys.

### GCP Console Links

| Resource | Link |
| :--- | :--- |
| **Workload Identity Pools** | [View Pools](https://console.cloud.google.com/iam-admin/workload-identity-pools?project=saga-9dd98) |
| **GitHub Pool** | [View github-pool](https://console.cloud.google.com/iam-admin/workload-identity-pools/pool/github-pool?project=saga-9dd98) |
| **Service Accounts** | [View Service Accounts](https://console.cloud.google.com/iam-admin/serviceaccounts?project=saga-9dd98) |

### Required GitHub Secrets

| Secret Name | Value |
| :--- | :--- |
| `GCP_SERVICE_ACCOUNT` | `github-actions@saga-9dd98.iam.gserviceaccount.com` |
| `GCP_WORKLOAD_IDENTITY_PROVIDER` | `projects/723636478082/locations/global/workloadIdentityPools/github-pool/providers/github-provider` |
| `GH_PAT` | Personal Access Token with `repo` scope (for Aura checkout) |

### Required Repository Variables
These are **Variables**, not Secrets.

| Variable Name | Value | Purpose |
| :--- | :--- | :--- |
| `SAGA_API_URL` | `https://saga-backend-....run.app` | Stable Backend URL for Frontend builds |

### WIF Provider Setup (CLI)

If recreating the provider, use this command (with attribute condition required by org policy):

```bash
gcloud iam workload-identity-pools providers create-oidc github-provider \
  --workload-identity-pool=github-pool \
  --location=global \
  --issuer-uri="https://token.actions.githubusercontent.com" \
  --attribute-mapping="google.subject=assertion.sub,attribute.repository=assertion.repository" \
  --attribute-condition="attribute.repository=='bahadiri/Saga'"
```

## Compatibility Checks

The frontend `ApiService` performs a compatibility handshake on startup:
- **Backend API Version**: Returned in `/api/health`.
- **Minimum Frontend Version**: Enforced by backend.
