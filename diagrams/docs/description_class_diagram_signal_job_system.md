# How to Explain: Signal – Durable Job Infrastructure (Class Diagram 3)

**Diagram file:** `class_diagram_signal_job_system.html`

---

## Overview

Signal's `JobManager` is the backbone that makes the app reliable in the face of
spotty networks, process deaths, and OS-level restrictions.  Every network operation —
sending a message, uploading a photo, syncing contacts — is modelled as a durable `Job`
that survives app restarts.

---

## Step-by-Step Walkthrough

### Step 1 — The base contract: `Job` and `Parameters`

> *"A `Job` is a unit of durable work.  A `Parameters` object describes when and how to run it."*

- **`Job`** (abstract) has three lifecycle methods you must understand:
  - `run()` — executes the work; returns `Result.success()`, `Result.retry()`, or `Result.failure()`.
  - `serialize()` / `getFactoryKey()` — allow the job to be persisted to SQLite and re-created
    after a process restart via a registered `Factory`.
  - `onAdded()` — called once synchronously when the job is first submitted (before persistence).
- **`Parameters`** is a value object created with a builder. Key fields:
  - `queue` — jobs in the same queue run serially (e.g., one queue per recipient).
  - `maxAttempts` / `lifespan` — retry window (e.g., 24 h lifespan means give up after a day).
  - `constraintKeys` — list of `Constraint` factory keys that must be satisfied before the job
    can start (e.g., `NetworkConstraint`).
  - `inputData` — serialised byte payload passed between chained jobs.

---

### Step 2 — The entry point: `JobManager`

> *"`JobManager` is the public API the rest of the app uses."*

- `add(job)` — submits a single job.
- `startChain(job).then(job).enqueue()` — creates a dependency chain: job B does not start
  until job A succeeds.
- `cancelAllInQueue(queue)` — cancels pending jobs (e.g., cancel pending typing indicators
  when a conversation is closed).
- `addListener(id, listener)` — lets UI observe a job's progress (used for upload progress bars).
- `flush(timeout)` — blocks until all pending jobs complete; used in tests.

---

### Step 3 — The execution engine: `JobController` and `JobRunner`

> *"`JobController` is the brain; `JobRunner` is the worker."*

- **`JobController`** pulls the next eligible job from `FastJobStorage`, checks constraints,
  handles retry logic (`onRetry`), marks jobs successful or failed, and notifies `JobTracker`.
- **`JobRunner`** is a thin wrapper that actually calls `job.run()` on a background thread,
  catches exceptions, and translates them into `Result` values.
- Separation of concerns: `JobController` manages state transitions; `JobRunner` manages
  thread execution.

---

### Step 4 — Durable persistence: `FastJobStorage`

> *"Jobs survive process death because they are persisted in SQLite before they run."*

- `FastJobStorage` is an in-memory mirror of the `job_spec` table in `JobDatabase`.
- `storeJobs()` — writes the serialized job to disk atomically before any thread picks it up.
- `getNextEligibleJob()` — finds the highest-priority, runnable (constraints met, not running)
  job across all queues.
- `updateJobRunningState()` — marks a job as "being executed" to prevent double-running.
- On startup, `updateAllJobsToBePending()` resets any jobs that were interrupted mid-run.

---

### Step 5 — Progress observation: `JobTracker`

> *"`JobTracker` broadcasts job state changes to registered listeners."*

- `notifyListeners(job, jobState)` is called after every state transition.
- The UI uses this for upload spinners, "Sending…" overlays, and retry indicators.

---

### Step 6 — Constraints: `Constraint` and `NetworkConstraint`

> *"A `Constraint` gates a job behind a runtime condition."*

- `Constraint` is a simple interface: `isMet()` returns a Boolean.
- `NetworkConstraint` returns true only when a usable network connection exists.
- `SealedSenderConstraint` (not shown) additionally checks whether sealed-sender is available.
- A `ConstraintObserver` watches for condition changes (e.g., network reconnect) and wakes the
  `JobController` so waiting jobs can be retried.

---

### Step 7 — Message sending jobs: `PushSendJob`, `IndividualSendJob`, `PushGroupSendJob`

> *"There is one abstract send job and two concrete ones for 1:1 vs. group."*

- **`PushSendJob`** provides the shared helper `enqueueCompressingAndUploadAttachmentsChains()`:
  for each attachment it creates an `AttachmentCompressionJob` → `AttachmentUploadJob` chain,
  and only when all uploads succeed does it allow the send job to run.
- **`IndividualSendJob`** (or `IndividualSendJobV2`) handles a single-recipient message.  It
  checks `RemoteConfig.useIndividualSendJobV2` to pick the implementation at runtime.
- **`PushGroupSendJob`** fans out to all group members.  It receives a `filterRecipients` set
  for partial resends (e.g., re-send only to members who missed it).

---

### Step 8 — Media jobs: `AttachmentUploadJob` and `AttachmentDownloadJob`

- **`AttachmentUploadJob`** encrypts the local file, uploads to Signal's CDN, and writes back
  the `remoteLocation` / `remoteKey` / `remoteDigest` to `AttachmentTable`.  It must complete
  before any send job that depends on it.
- **`AttachmentDownloadJob`** runs when a received `MmsMessageRecord` has a remote attachment
  pointer.  It downloads, decrypts, and stores the data in `AttachmentTable`.

---

### Step 9 — Maintenance jobs: `PreKeysSyncJob`, `StorageSyncJob`, `RetrieveProfileJob`

| Job | What it does |
|---|---|
| `PreKeysSyncJob` | Checks pre-key count on server; generates and uploads a fresh batch if low |
| `StorageSyncJob` | Synchronises contacts, groups and settings with the Signal Storage Service (encrypted, server-stored backup of metadata) |
| `RetrieveProfileJob` | Fetches a contact's profile (name, avatar, about text) over the Signal service using a profile key credential |
| `MultiDeviceContactUpdateJob` | Pushes your contact list changes to your linked devices (desktop, iPad) |

---

## Summary Table

| Class | Role |
|---|---|
| `Job` | Abstract unit of durable work |
| `Parameters` | Retry, queue, constraint, and lifespan config |
| `JobManager` | Public API: submit, chain, cancel, observe |
| `JobController` | State machine: schedule, retry, succeed, fail |
| `JobRunner` | Thread execution wrapper |
| `FastJobStorage` | In-memory + SQLite persistence |
| `JobTracker` | Observer hub for UI progress updates |
| `NetworkConstraint` | Gate: only run when network is available |
| `IndividualSendJob` | 1:1 encrypted message send |
| `PushGroupSendJob` | Group message fan-out send |
| `AttachmentUploadJob` | Encrypt + upload media to CDN |
| `AttachmentDownloadJob` | Download + decrypt incoming media |
| `PreKeysSyncJob` | Maintain pre-key inventory on server |
| `StorageSyncJob` | Sync metadata with Signal Storage Service |
| `RetrieveProfileJob` | Fetch remote contact profile |
