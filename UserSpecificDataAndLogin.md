# Implementation Plan: User Login, Orchestrated Execution Wrapper, and Ephemeral DB Session Sync

## Architecture Overview
This plan implements **Strategy C (Ephemeral Local DB Synced to Cloud Storage)** managed by **Option 1 (Orchestrated Execution / Wrapper Layer)** for REACTCLOUD and REACTInterface.

```
┌─────────────────────────────────────────────────────────────────────────┐
│                      REACTInterface (Angular Frontend)                  │
│   • Firebase Authentication (Google Sign-In / Email Pass)               │
│   • AuthInterceptor attaches Bearer Token to HTTP Requests              │
└────────────────────────────────────┬────────────────────────────────────┘
                                     │ 1. HTTP POST + Authorization: Bearer <ID_TOKEN>
                                     ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                   Backend Orchestrator / Wrapper Layer                  │
│   • Firebase Admin SDK validates ID Token & extracts UID                │
│   • Provision Job Working Directory: /tmp/users/{uid}/{job_id}/         │
└───────────────────┬─────────────────────────────────┬───────────────────┘
                    │                                 │
  2. Hydrate DBs    │                                 │ 4. Sync Updated DBs &
     & Inputs       ▼                                 ▼    Job Artifacts
┌─────────────────────────┐                     ┌─────────────────────────┐
│ Google Cloud Storage    │                     │ Google Cloud Storage    │
│ gs://.../users/{uid}/db/│                     │ gs://.../users/{uid}/   │
└─────────────────────────┘                     └─────────────────────────┘
                    │                                 ▲
                    ▼                                 │
┌─────────────────────────────────────────────────────┴───────────────────┐
│              Ephemeral Local Compute Directory (/tmp)                  │
│   • Copies BensonTables.dbf, Molecules.dbf, Reactions.dbf, etc.         │
│   • Executes C program (`chemdb` / `Reaction.exe`) locally              │
│   • Ultra-fast microsecond read/write operations                        │
└─────────────────────────────────────────────────────────────────────────┘
                                     │
                                     │ 5. Store Metadata & Job Status
                                     ▼
                        ┌─────────────────────────┐
                        │   Cloud Firestore DB    │
                        │   users/{uid}/jobs/...  │
                        └─────────────────────────┘
```

---

## Component Breakdown & Detailed Specification

### Component 1: Frontend Authentication & Authorization (`REACTInterface`)
1. **Firebase Authentication Integration**:
   * Integrate Firebase Web SDK v10+ in Angular (`auth.service.ts`).
   * Support Google Identity Provider Sign-In & Email/Password Sign-In.
   * Store and auto-refresh the Firebase Auth ID Token.
2. **HTTP Auth Interceptor**:
   * Create `AuthInterceptor` in Angular to automatically attach `Authorization: Bearer <Firebase_ID_Token>` to all outgoing REST requests targeting `REACTCLOUD`.
3. **Session & Protected Route Guards**:
   * Add `authGuard` to prevent unauthenticated users from launching computation tasks or viewing user-specific mechanism catalogs.

---

### Component 2: Backend Orchestrator & Token Validation Middleware
1. **Firebase Admin Token Verification**:
   * Inspect the `Authorization: Bearer <token>` header on every incoming API request (`/api/run`, `/api/run-input`, `/api/run-commands`).
   * Validate the cryptographic signature and token expiry via Firebase Admin SDK or Google Token Verification API.
   * Extract `user_id` (`uid`), `email`, and request metadata.
2. **User Sandbox Isolation**:
   * Assign a unique, isolated directory for each request: `/tmp/users/{uid}/{job_id}/`.

---

### Component 3: Database & Input Hydration (Cloud Storage -> Local `/tmp`)
Before running any C binary command:
1. **Database Check & Fetch**:
   * Query Cloud Storage bucket: `gs://reactcloud-storage/users/{uid}/databases/`.
   * If the user already has `.dbf` database files (`BensonTables.dbf`, `ChemkinThermo.dbf`, `Molecules.dbf`, `ReactionPatterns.dbf`, `Reactions.dbf`, `RxnMechanism.dbf`, `SubStructures.dbf`), download them into `/tmp/users/{uid}/{job_id}/`.
   * If the user is new (first run), seed `/tmp/users/{uid}/{job_id}/` with the system default reference `.dbf` files from `REACTCLOUD/dbase/standard/`.
2. **Input Template Hydration**:
   * Copy/substitute template input files (`.inp`) into `/tmp/users/{uid}/{job_id}/`.

---

### Component 4: C Execution Engine Execution
1. **Execution in Ephemeral Directory**:
   * Invoke `chemdb` / C executable setting current working directory (`cwd`) to `/tmp/users/{uid}/{job_id}/`.
   * The C binary executes with standard GDBM calls in [datum.c](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/dbase/datum.c), operating on the local `/tmp/users/{uid}/{job_id}/*.dbf` files at maximum speed.

---

### Component 5: Persistence & Teardown (Local `/tmp` -> Cloud Storage & Firestore)
Upon completion of the C binary run:
1. **Database Sync Back**:
   * Upload modified `.dbf` database files back to `gs://reactcloud-storage/users/{uid}/databases/`.
2. **Job Result Storage**:
   * Upload generated output files (`.out`, `.sdf`, `.lsr`, combined mechanisms) to `gs://reactcloud-storage/users/{uid}/jobs/{job_id}/results/`.
3. **Firestore Job History & Catalog Index**:
   * Create/update Firestore document under `users/{uid}/jobs/{job_id}`:
     ```json
     {
       "jobId": "job-982341",
       "userId": "usr_abc123",
       "taskType": "CombineSubmechanisms",
       "status": "COMPLETED",
       "exitCode": 0,
       "createdAt": "2026-08-16T09:45:00Z",
       "artifacts": [
         "gs://reactcloud-storage/users/usr_abc123/jobs/job-982341/results/butane.out",
         "gs://reactcloud-storage/users/usr_abc123/jobs/job-982341/results/butane.sdf"
       ]
     }
     ```
4. **Workspace Teardown**:
   * Delete `/tmp/users/{uid}/{job_id}/` to ensure disk space cleanliness and multi-tenant security.

---

## File Changes Summary

### `REACTInterface` (Angular Frontend)
#### [MODIFY] [auth.service.ts](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/src/app/services/auth.service.ts)
* Replace dummy login logic with real Firebase Auth SDK calls (`signInWithPopup`, `signInWithEmailAndPassword`, `signOut`, `getIdToken`).

#### [NEW] [auth.interceptor.ts](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/src/app/interceptors/auth.interceptor.ts)
* Create HTTP interceptor to inject `Authorization: Bearer <id_token>` into API requests.

#### [MODIFY] [react-cloud-api.service.ts](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/src/app/services/react-cloud-api.service.ts)
* Update API endpoints to handle user-scoped job responses and status tracking.

---

### Backend Orchestrator / REACTCLOUD Server
#### [NEW] [orchestrator_server.js](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/programs/scripts/orchestrator_server.js) (or Node/Python service)
* Middleware for verifying Firebase Auth tokens.
* Orchestrates GCS bucket downloads/uploads using `@google-cloud/storage`.
* Spawns child process for C binary `chemdb` inside `/tmp/users/{uid}/{job_id}/`.
* Logs job status to Firestore using `@google-cloud/firestore`.

#### [MODIFY] [Dockerfile](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/Dockerfile)
* Ensure Firebase/Google Cloud Admin SDK dependencies and Node/Python runtime are included in container image.

---

## User Review Required

> [!IMPORTANT]
> **Firebase Project Credentials**: You will need a Firebase Project (or GCP project with Cloud Storage & Firestore enabled) to obtain the Client Config for `REACTInterface` and Service Account JSON for the Backend Orchestrator.

> [!TIP]
> **Performance Optimization**: For repeated jobs by the same user within a short time window, the orchestrator can cache local `.dbf` files in a warm cache `/tmp/users/{uid}/cache/` to avoid redownloading database files on every single API request.

---

## Verification Plan

### Automated Tests
1. **Frontend Auth Unit Test**: Verify `AuthInterceptor` attaches `Authorization` header when token is present, and rejects unauthenticated requests.
2. **Backend Token & Storage Integration Test**:
   * Mock/Test request with valid JWT.
   * Verify `/tmp/users/test_user/test_job/` is correctly created and seeded with `.dbf` files.
   * Verify C program executes cleanly and updated `.dbf` files are synced back to Cloud Storage.

### Manual Verification
1. Log into `REACTInterface` as a user.
2. Run a mechanism creation task (e.g. `CombineSubmechanisms`).
3. Verify in Google Cloud Console:
   * Cloud Storage bucket contains `users/{uid}/databases/Molecules.dbf` (updated).
   * Firestore contains a new execution log under `users/{uid}/jobs/{job_id}`.
