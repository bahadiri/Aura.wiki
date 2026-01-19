# Aura Storage Abstraction Architecture

## 1. Overview
This document outlines the architectural strategy for abstracting the storage layer in the Aura frontend. The goal is to decouple the application from direct dependencies on specific storage providers (like Firebase) to enable seamless switching between providers (e.g., Supabase, AWS, Local Storage) and to facilitate easier testing.

## 2. Core Abstractions

We distinguish between two types of storage:
1.  **Document Storage**: structued data (JSON-like) for Projects, Metadata, User Profiles.
2.  **Object Storage**: Binary blobs like images, videos, audio.

### 2.1 Document Storage (`IDocumentStorage`)

We will use the **Repository Pattern**. The application core (Controller) will interact with data through typed repositories/services, not direct database queries.

#### Interface Definition
```typescript
// src/storage/types.ts

export interface IProject {
  id: string;
  name: string;
  // ... other fields
}

export interface IDocumentStorage {
  // Generic CRUD
  get<T>(collection: string, id: string): Promise<T | null>;
  list<T>(collection: string, query?: StorageQuery): Promise<T[]>;
  create<T>(collection: string, data: T): Promise<string>; // returns ID
  update<T>(collection: string, id: string, data: Partial<T>): Promise<void>;
  delete(collection: string, id: string): Promise<void>;

  // Specialized repositories can extend this or composed with this
  projects: {
    getAll(): Promise<IProject[]>;
    getById(id: string): Promise<IProject | null>;
    save(project: IProject): Promise<void>;
  }
}

export interface StorageQuery {
  where?: [string, '==' | '!=' | '>' | '<', any][];
  limit?: number;
  orderBy?: string;
}
```

### 2.2 Object Storage

We will adhere to the **`@tweedegolf/storage-abstraction`** library pattern or similar wrapper to handle object storage.

#### Usage
The frontend effectively delegates object storage operations (upload/download) to signed URLs or proxy endpoints provided by the backend, or uses a client-side library if direct upload is safe/authenticated.

For Aura Frontend specifically, if direct client-side upload is needed:
```typescript
import { Storage } from '@tweedegolf/storage-abstraction';

export interface IObjectStorage {
  upload(path: string, file: File): Promise<string>; // Returns public URL
  getURL(path: string): Promise<string>;
}
```
*Note: Depending on the provider, the frontend might simply send the file to the Saga Backend (which handles the actual abstraction using Python libraries or re-routing), OR use a designated bucket directly.*

## 3. Implementation Plan regarding Saga

Currently, `useController.ts` and other components likely import `firestore` directly from `firebase/firestore`.

**Refactoring Steps:**
1.  Create `src/storage/` directory.
2.  Define interfaces in `src/storage/types.ts`.
3.  Create `src/storage/firebase/` adapter.
4.  Instantiate the storage adapter in a Context or Singleton.
5.  Replace direct `db = getFirestore()` calls with `storage.projects.get(...)`.

## 4. Configuration

The storage provider will be selected via Environment Variables.

```env
VITE_STORAGE_PROVIDER=firebase # or 'supabase', 'local', 'mock'
VITE_USE_FIREBASE_EMULATOR=true
```

## 5. Security

Authentication tokens must be passed to the storage adapter.
- **Firebase**: Authenticates via `firebase/auth` automatically for Firestore SDK.
- **Supabase/Other**: Will need to pass the JWT from the Auth provider to the database client.
