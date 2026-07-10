# Description: Signal Android Client – Logical Architecture

**Diagram file:** `logical_architecture_signal_diagram.html`

---

## Overview

The logical architecture diagram organises Signal's Android client into five horizontal layers,
each with a single responsibility.  Reading top-to-bottom, the layers represent the flow of a
user action: a tap in the UI propagates down through business logic, gets secured by the
cryptographic layer, leaves the device via external services, and finally comes to rest in
persistent storage.  The diagram also shows the cross-cutting data flows between neighbouring
services within the Business Logic Layer.

---

## Layer-by-Layer Walkthrough

### Layer 1 — Presentation Layer

> *"Everything the user sees and touches."*

The Presentation Layer contains four UI components:

| Component | Responsibility |
|---|---|
| **Call UI** | Displays in-call controls, video feeds, and call-quality indicators |
| **Chat UI** | The message compose / history view for individual and group conversations |
| **Conversation List UI** | The home screen list of all threads, sorted by recency |
| **Settings UI** | Account, privacy, notification, and storage preferences |

Each component delegates all business decisions downward — it never owns state beyond what is
needed to render the current screen.

---

### Layer 2 — Business Logic Layer

> *"The orchestration layer: coordinates services, enforces rules, schedules durable work."*

Seven services live here, each mapped to a domain:

| Service | What it does |
|---|---|
| **Call Service** | Manages WebRTC session lifecycle (offer/answer/ICE), relays through TURN/STUN when needed |
| **Group Service** | Handles group membership changes, avatar updates, and Sender Key distribution |
| **Messaging Service** | Drives the outgoing and incoming message pipeline; coordinates with Signal Server and FCM |
| **Backup Service** | Encrypts and writes message history / media to Encrypted Media Storage |
| **Profile Service** | Fetches, caches, and updates user profiles; stores the results in the database |
| **Authentication Service** | Manages registration, PIN / SVR2 token refresh, and session credentials; writes to Application Preferences |
| **Notification Service** | Listens for push tokens, routes incoming FCM payloads to the correct conversation, updates the database |

The horizontal edges drawn along the bottom of this layer represent **inter-service
dependencies**: for example, Messaging Service feeds received messages to the Notification
Service, and Call Service relies on the WebRTC ICE results that arrive via the TURN/STUN path.

---

### Layer 3 — Security Layer

> *"All cryptographic operations are isolated here, away from business and UI concerns."*

Two components form the Security Layer:

- **Signal Protocol** — implements the full Double Ratchet + X3DH + Sender Key stack.
  Every message encrypted or decrypted by the app passes through this component.  It holds
  no UI dependencies and communicates upward only via well-defined result objects.
- **Identity Verification** — sits below Signal Protocol and is responsible for Safety
  Number calculation, verified-status persistence, and linked-device identity checks.  The
  downward arrow from Signal Protocol to Identity Verification shows that crypto operations
  trigger identity lookups before completing.

---

### Layer 4 — External Services Layer

> *"Third-party and Signal-operated network endpoints the app communicates with at runtime."*

| Node | Role |
|---|---|
| **TURN/STUN Server** | NAT traversal for WebRTC calls; used only when a direct peer connection cannot be established |
| **Signal Server** | Receives and fans out encrypted messages, stores pre-keys, and manages account state |
| **Firebase Cloud Messaging (FCM)** | Google's push delivery channel; wakes the app when a new message arrives while it is in the background |

These are **external** to the device — they are network destinations, not in-process
components.  The app treats them as black boxes reachable over HTTPS / WSS / UDP.

---

### Layer 5 — Data Layer

> *"All persistent state owned by the client."*

| Node | What is stored |
|---|---|
| **Encrypted Media Storage** | Attachments (images, audio, video, documents) written as AES-256-CBC encrypted blobs on the file system |
| **SQLCipher Database** | The main application database: messages, threads, contacts, protocol keys, jobs — all encrypted at rest with a device-derived key |
| **Application Preferences** | Lightweight key-value store (SharedPreferences) for account credentials, feature flags, and non-sensitive settings |

---

## Key Data-Flow Paths

1. **Sending a message**: Chat UI → Messaging Service → Signal Protocol (encrypt) → Signal Server  
2. **Receiving a push**: FCM → Notification Service → Messaging Service → Signal Protocol (decrypt) → SQLCipher Database → Conversation List UI  
3. **Making a call**: Call UI → Call Service → TURN/STUN Server (ICE) + Signal Server (signalling)  
4. **Backing up**: Backup Service → Encrypted Media Storage + SQLCipher Database  
5. **Registering / re-registering**: Authentication Service → Signal Server → Application Preferences
