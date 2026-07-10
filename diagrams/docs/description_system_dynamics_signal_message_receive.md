# How to Explain: Signal – Incoming Message Processing Pipeline (System Dynamics 2)

**Diagram file:** `system_dynamics_signal_message_receive.html`

---

## Overview

This flowchart shows what happens from the moment an encrypted `Envelope` arrives over the
WebSocket to the moment the user sees a notification and the message appears in the
conversation.  It highlights the multi-path decryption logic and the strict atomicity
guarantees Signal maintains.

---

## Step-by-Step Walkthrough

### Step 1 — Envelope arrives (WebSocket Layer)

> *"The Signal server pushes encrypted envelopes to the authenticated WebSocket."*

- The Signal server holds a persistent WSS (WebSocket Secure) connection with the device.
- Incoming envelopes are collected by **`WebSocketDrainer`**, which batches them to maximise
  throughput and then processes them in order.
- **`BufferedProtocolStore`** wraps the normal `SignalProtocolStore` so that all key reads
  during a batch are done inside a single SQLite transaction — this prevents partial state
  if the process is killed mid-batch.

---

### Step 2 — Choose the decryption path (MessageDecryptor)

> *"`MessageDecryptor` is an `object` (singleton) — all side-effects are DB-transactional."*

The Envelope's `type` field selects one of four decryption paths:

| Envelope type | Code path | When used |
|---|---|---|
| `PREKEY_BUNDLE` | `SignalServiceCipher.decrypt()` — X3DH initiation | First message from a new sender |
| `CIPHERTEXT` | `SignalServiceCipher.decrypt()` — Double Ratchet advance | Every subsequent message |
| `SENDERKEY_MESSAGE` | `GroupSessionBuilder.process()` | Messages in groups (Sender Key) |
| `PLAINTEXT_CONTENT` | Direct proto parse | Linked-device sync messages |

All four paths run inside the same database transaction so that the session state is updated
atomically with the acknowledgement.

---

### Step 3 — Handle decryption outcomes

> *"Signal must cope gracefully with replay attacks, out-of-order delivery, and protocol errors."*

Three outcomes are possible:

1. **DUPLICATE / REPLAY** — the message counter was already seen.  Signal silently discards it
   (no duplicate rows inserted, no error surfaced to the user).
2. **DECRYPTION_ERROR** — the session state is inconsistent (can happen after a backup restore
   or a lost pre-key).  Signal enqueues:
   - `SendRetryReceiptJob` — asks the sender to re-send with a fresh PREKEY_BUNDLE.
   - `AutomaticSessionResetJob` — archives the broken session so the next message can start
     fresh.
3. **Success** — a decrypted `Content` protobuf is returned.

---

### Step 4 — Fan-out to content processors (MessageContentProcessor)

> *"The decrypted `Content` proto is dispatched to a typed processor."*

`MessageContentProcessor` inspects the proto and delegates:

| Content field set | Processor | Action |
|---|---|---|
| `dataMessage` | `DataMessageProcessor` | Inserts message, may schedule attachment download |
| `syncMessage` | `SyncMessageProcessor` | Updates multi-device state (sent messages, contacts, blocks) |
| `receiptMessage` | `ReceiptMessageProcessor` | Increments delivery/read/viewed counters |
| `storyMessage` | `StoryMessageProcessor` | Inserts story frame, manages story expiry |
| `callMessage` | `CallMessageProcessor` | Updates `CallTable`, triggers in-call UI |
| group context | `GroupsV2StateProcessor` | Applies group state change, updates `GroupTable` |

---

### Step 5 — Write to SignalDatabase (Storage Layer)

> *"All persistence goes through encrypted SQLCipher tables."*

For a normal incoming data message:

- `MessageTable.insertMessageInbox()` — creates the message row with `type = SECURE_MESSAGE_BIT`.
- `ThreadTable.update()` — bumps `date`, `snippet`, `unreadCount`.
- If the message has attachments, `AttachmentTable.insertAttachments()` creates placeholder rows
  with `transferState = PENDING`.  An `AttachmentDownloadJob` is then enqueued to fetch the
  actual bytes from Signal's CDN.

---

### Step 6 — Observable notifications (DatabaseObserver)

> *"Changes in the database propagate reactively to both UI and the notification system."*

- `DatabaseObserver.notifyMessageObservers(threadId)` fires on the main thread after the
  transaction commits.
- **UI path:** `ConversationListViewModel` and `ConversationViewModel` observe `RxObservable`
  streams backed by `DatabaseObserver` → the conversation list and open conversation update
  instantly.
- **Notification path:** `DefaultMessageNotifier.updateNotification()` checks visibility
  rules (is the conversation open? is DND active? is the app in foreground?) and then posts a
  heads-up notification via `NotificationManagerCompat`.

---

### Step 7 — Deliver push notification (optional)

> *"If the app is in the background, FCM delivered the wake signal; now the local notification fires."*

- `NotificationManagerCompat.notify()` posts a `MessagingStyle` notification (shows sender
  name and message preview if privacy settings allow).
- On Android 13+ this requires the `POST_NOTIFICATIONS` permission.
- The notification is tied to a `ConversationId` (threadId + optional groupStoryId) so tapping
  it deep-links directly into the right conversation.

---

## Key Design Principles Illustrated

| Principle | Where it appears |
|---|---|
| **Atomic session + ack** | `BufferedProtocolStore` wraps all key reads in a DB transaction |
| **Multi-path decryption** | PREKEY / CIPHERTEXT / SENDERKEY / PLAINTEXT fan-out |
| **Graceful error handling** | DUPLICATE silently discarded; DECRYPT_ERROR triggers retry |
| **Typed content dispatch** | One processor per content type — easy to extend |
| **Reactive UI** | `DatabaseObserver` → `RxObservable` → ViewModel without polling |
| **Privacy-aware notifications** | Visibility checks before surfacing any content |
