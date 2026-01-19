# Saga Deployment Guide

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
To release to production, code is merged from `main` into the dedicated `prod` branch. This merge event triggers the [Deploy Saga](https://github.com/bahadiri/Aura/blob/prod/.github/workflows/deploy.yml) workflow in GitHub Actions.

### 3. Verification
After the pipeline completes, a verification step tracks the deployment via the `/api/health` endpoint to ensure the version and timestamp have updated accordingly.

---

## CLI Automation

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
    
    CI->>CI: Checkout Saga & Aura
    
    CI->>BE: Deploy Backend
    Note over BE: New Version Live
    
    CI->>FE: Build & Deploy Frontend
    Note over FE: Wired to BE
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

## Compatibility Checks

The frontend `ApiService` performs a compatibility handshake on startup:
- **Backend API Version**: Returned in `/api/health`.
- **Minimum Frontend Version**: Enforced by backend.
