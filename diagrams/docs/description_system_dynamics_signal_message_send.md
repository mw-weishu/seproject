# How to Explain: Signal – Outgoing Message Send Pipeline (System Dynamics 1)

**Diagram file:** `system_dynamics_signal_message_send.html`

---

## Overview

This flowchart traces the complete lifecycle of an outgoing message: from the moment the user
taps **Send** in the UI, through durable persistence, encryption, network delivery, and finally
the feedback loop of delivery and read receipts.

---

## Step-by-Step Walkthrough

### Step 1 — User taps Send (UI Layer)

> *"The journey starts in `ConversationFragment` / `ComposeText`."*

- The user types a message and taps **Send**.
- The `ConversationViewModel.sendMessage()` method is called on the main thread.
- At this point nothing has been written to disk yet — the app is just handing off to the
  repository layer.

---

### Step 2 — Persist first, send second (Repository / Database Layer)

> *"Signal always writes the message to the local database before attempting any network operation."*

- `MessageTable.insertMessageOutbox()` writes an `OutgoingMessage` record with
  `status = PENDING` (the type bitmask reflects "outgoing + sending").
- This guarantees that even if the process is killed immediately, the message is not lost —
  it will be retried when the app restarts.
- **Decision point — attachments?**
  - **Yes:** `AttachmentTable.insertAttachments()` inserts each attachment record (also with
    `transferState = PENDING`).  The actual file bytes are already on disk at this point; only
    the metadata row is inserted here.
  - **No:** skip straight to the Job queue.

---

### Step 3 — Enqueue to JobManager (durable work queue)

> *"Network work is never done directly on the calling thread — it goes into the `JobManager`."*

- If there are attachments, two chained jobs are created per attachment:
  1. **`AttachmentCompressionJob`** — re-encodes images/video to target quality/resolution.
  2. **`AttachmentUploadJob`** — encrypts the compressed file and uploads it to Signal's CDN,
     writing back the `remoteLocation` and `remoteKey`.
- These jobs must all complete before the send job is allowed to run (enforced via job dependency
  chains in `JobManager`).

---

### Step 4 — Choose the right send job

> *"1:1 and group messages take different code paths."*

- **`IndividualSendJob`** — handles a single recipient.  Uses the Double Ratchet (CIPHERTEXT or
  PREKEY message).  The newer `IndividualSendJobV2` is selected when `RemoteConfig.useIndividualSendJobV2`
  is true.
- **`PushGroupSendJob`** — fans out to all group members.  Uses Sender Key, so only one
  ciphertext is produced per device in the group rather than N separate encryptions.

---

### Step 5 — Encrypt (Signal Protocol)

> *"Encryption is done inside the send job, just before the network call."*

- `SignalServiceMessageSender.sendDataMessage()` is called with the plaintext `Content` protobuf.
- **`SignalServiceCipher.encrypt()`** selects the right encryption:
  - Double Ratchet CIPHERTEXT for an existing session.
  - Double Ratchet PREKEY_BUNDLE to establish a new session (X3DH key agreement).
  - Sender Key for groups (after distributing a `SenderKeyDistributionMessage` if needed).
- **`SealedSenderUtil.wrapInSealedSender()`** wraps the ciphertext so the Signal server cannot
  see who sent the message (the sender's identity is encrypted inside the payload).

---

### Step 6 — Network delivery

> *"The encrypted blob is sent to the Signal server over HTTPS."*

- `PUT /v1/messages/{destinationUUID}` is called for each destination device.
- The Signal server **cannot read the content** — it only routes the opaque ciphertext blob.
- The server fans the message out to all of the recipient's registered devices.

---

### Step 7 — Delivery Receipt feedback loop

> *"The recipient's device automatically sends a delivery receipt when it receives the message."*

- When the recipient's Signal app receives the encrypted envelope and acknowledges it, the server
  (or the recipient's device directly, in sealed-sender mode) sends back a
  `DeliveryReceipt` envelope.
- `ReceiptMessageProcessor.processDeliveryReceipt()` handles it.
- `MessageTable.incrementDeliveryReceiptCount()` increments the counter on the original message
  row.
- `ThreadTable.update()` refreshes the snippet/status row so the conversation list shows the
  correct tick marks.

---

### Step 8 — Read Receipt feedback loop (optional)

> *"If the recipient has read receipts enabled, a second round trip occurs."*

- When the recipient opens the message, their app sends a `ReadReceipt` envelope.
- `MessageTable.incrementReadReceiptCount()` increments the read-receipt counter.
- `ThreadTable.update()` fires again, turning the double-tick from grey to blue in the UI.

---

## Key Design Principles Illustrated

| Principle | Where it appears |
|---|---|
| **Persist before send** | `MessageTable.insertMessageOutbox()` before any job is queued |
| **Durability via job queue** | Every network op goes through `JobManager` (survives process death) |
| **Dependency chains** | Compression → Upload → Send ordering enforced by `JobManager` |
| **E2E encryption** | `SignalServiceCipher` runs inside the job, never on the UI thread |
| **Sealed sender** | Server cannot identify the sender of any message |
| **Reactive receipts** | Delivery/read receipts feed back into `MessageTable` + `ThreadTable` |
