# How to Explain: Signal – Core Messaging Model (Class Diagram 1)

**Diagram file:** `class_diagram_signal_messaging_core.html`

---

## Overview

This diagram shows the central domain objects that every conversation in Signal is built on.
It spans identity (who you are talking to), threads (the conversation list), messages, and
the attachments that can be part of a message.

---

## Step-by-Step Walkthrough

### Step 1 — Start with Identity: `ServiceId`, `ACI`, and `PNI`

> *"Every Signal user has two cryptographic identities."*

- **`ServiceId`** is the interface at the top of the hierarchy. It represents a stable,
  UUID-based address on the Signal network.
- **`ACI`** (Account Identity) is the primary, permanent identifier tied to your account.
- **`PNI`** (Phone Number Identity) is a second identity that allows Signal to keep
  your phone number private in certain communication flows.

Both `ACI` and `PNI` extend `ServiceId`. This dual-identity design lets Signal hide your phone
number even when initiating a sealed-sender message.

---

### Step 2 — The local handle: `RecipientId`

> *"Inside the app, nobody talks to an ACI directly — they talk to a `RecipientId`."*

- `RecipientId` is a local, database-scoped `Long` primary key.
- The static factory methods (`from(Long)`, `from(GroupId)`, `from(ServiceId)`) show the
  different lookup paths: by raw id, by group membership, or by network identity.
- `UNKNOWN` is a sentinel value used when a recipient hasn't been resolved yet.

**Key point:** `RecipientId` is the glue between every other table in the database.

---

### Step 3 — The rich snapshot: `Recipient`

> *"A `Recipient` is a read-only snapshot of everything the app knows about one contact."*

- `Recipient` holds `aciValue`, `pniValue`, `e164Value`, and `groupIdValue`, meaning one object
  can represent an individual, a group, or a distribution list.
- Fields like `profileKey`, `profileName`, `avatarColor`, `expiresInSeconds`, and `about`
  drive the entire UI presentation layer.
- It is **immutable** — you always get a fresh snapshot via `resolve()` or by observing a
  `LiveRecipient`.

---

### Step 4 — Reactive updates: `LiveRecipient`

> *"Because contacts change (name edits, profile updates), the UI observes a `LiveRecipient`."*

- `LiveRecipient` wraps a `RecipientId` and exposes `observe(owner, observer)` / `observeForever()`.
- When the underlying data in `RecipientTable` changes, a new `Recipient` snapshot is pushed
  to all observers.
- The arrow `LiveRecipient ..> Recipient : observes` shows this reactive dependency.

---

### Step 5 — Groups: `GroupId` and `GroupRecord`

> *"Groups are recipients too — they just carry extra metadata."*

- `GroupId` is an abstract value type (V1, V2, MMS variants exist). It can be obtained from a
  `Recipient` if `isGroup == true`.
- `GroupRecord` stores the actual group data: title, member list (`List<RecipientId>`), avatar,
  admin access-control rules, and the encrypted `DecryptedGroup` protobuf for V2 groups.
- `admins` is computed lazily from the V2 group state.

---

### Step 6 — Conversation list: `ThreadRecord`

> *"Each row in the conversation list maps to a `ThreadRecord`."*

- `threadId` is the primary key referenced by every `MessageRecord`.
- Fields like `snippet`, `unreadCount`, `archived`, `pinnedOrder`, and `lastSeen` power the
  conversation-list UI.
- `read: ReadStatus` drives the bold/unread styling.

---

### Step 7 — Messages: `MessageRecord` and `MmsMessageRecord`

> *"There are two message types: simple text/status and rich media."*

- `MessageRecord` is the base class covering text, call events, group-change notices, and
  any system message.  Key fields: `body`, `dateSent`, `dateReceived`, `type` (a bitmask),
  `deliveryReceiptCount`, `readReceiptCount`.
- `MmsMessageRecord` extends it for rich content: `slideDeck` (media), `quote`, `reactions`,
  `mentions`, `linkPreviews`, and `viewOnce` (disappearing media).

---

### Step 8 — Media: `Attachment` and `DatabaseAttachment`

> *"Attachments are uploaded to Signal's CDN and downloaded lazily."*

- `Attachment` is the abstract base: content-type, size, dimensions, `remoteLocation` / `remoteKey`
  (CDN pointer), `blurHash` (placeholder), and `transferState` (pending / done / failed).
- `DatabaseAttachment` is the concrete subclass stored in `AttachmentTable`. It adds
  `attachmentId`, `messageId`, `dataFile` (local encrypted path), `dataHash`, and archive fields
  for Signal Backup v2.

---

### Step 9 — Supporting structures: `ReactionRecord` and `Quote`

- **`ReactionRecord`** links a `RecipientId` (author), an emoji string, and timing fields back
  to a `messageId`. Multiple reactions can sit on one message.
- **`Quote`** captures the replied-to message reference: author, text preview, and any
  media attachments of the original.

---

## Summary Table

| Class | Role |
|---|---|
| `ServiceId` / `ACI` / `PNI` | Network identity hierarchy |
| `RecipientId` | Local DB handle for every contact/group |
| `Recipient` | Immutable snapshot used in UI |
| `LiveRecipient` | Reactive wrapper for real-time UI updates |
| `GroupId` / `GroupRecord` | Group identity + admin/member metadata |
| `ThreadRecord` | Conversation-list row |
| `MessageRecord` | Base message (text, events) |
| `MmsMessageRecord` | Rich media message |
| `Attachment` / `DatabaseAttachment` | Media files (remote CDN + local encrypted cache) |
| `ReactionRecord` | Per-message emoji reactions |
| `Quote` | Reply preview |
