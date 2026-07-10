# Description: Signal Android Client – Physical Architecture

**Diagram file:** `physical_architecture_signal_diagram.html`

---

## Overview

The physical architecture diagram shows the deployment topology of the Signal Android client:
which hardware and hosted infrastructure is involved in a typical session, and exactly which
network ports and protocols cross each boundary.  Four physical or hosted contexts are
represented — the Android device itself, the Signal backend, Google's Firebase Cloud
Messaging infrastructure, and the TURN/STUN relay service — all interconnected through the
public Internet.

---

## Node-by-Node Walkthrough

### 1 — Android Device (User Smartphone)

> *"Everything inside the 3D box runs on the user's own hardware — no Signal server can access it."*

The Android Device boundary contains all client-side software and local storage.

#### Signal Android App

The single deployable artefact on the device.  It exposes four **communication ports** to the
outside world, each mapped to a specific protocol and service:

| Port | Protocol | Destination |
|---|---|---|
| **WSS :443** | WebSocket over TLS | Signal Server (persistent message channel) |
| **WebRTC/ICE** | DTLS-SRTP over UDP/TCP | TURN/STUN Server → peer device |
| **FCM Push** | HTTPS (Google Play Services) | Firebase Cloud Messaging |
| **HTTPS :443** | REST over TLS | Signal Server (API calls) |

#### Encrypted Media Storage

A folder-shaped node representing attachment files stored on the device's file system.  All
blobs are encrypted with AES-256-CBC before being written; the decryption key is derived from
the device's `DatabaseSecret` and never leaves the device in plaintext.  The app writes here
directly — no network hop is required.

#### SQLCipher Database

The main SQLite database, encrypted at rest by SQLCipher using a device-derived key.  It
holds messages, threads, cryptographic keys (sessions, pre-keys, sender keys), job state, and
contact metadata.  Like Encrypted Media Storage, reads and writes are purely local.

---

### 2 — Signal Backend Infrastructure

> *"The Signal Foundation's server cluster — the only trusted intermediary in the system."*

#### Signal Server

A single logical node representing Signal's server fleet.  Its role is to:
- Accept and fan out sealed-sender encrypted message envelopes.
- Serve pre-key bundles during session establishment (X3DH).
- Manage account state, group state, and device registration.
- Deliver messages to offline clients via FCM.

Two ports are exposed at the bottom of the boundary box (facing the Internet):

| Port | Protocol | Purpose |
|---|---|---|
| **WSS :443** | WebSocket over TLS | Long-lived connection for real-time message delivery |
| **HTTPS :443** | REST over TLS | Stateless API calls (pre-key fetch, registration, etc.) |

The matching ports on the Android Device's WSS :443 and HTTPS :443 connect directly to these
server-side ports through the Internet cloud.

---

### 3 — Firebase Cloud Messaging (FCM)

> *"Google's push delivery infrastructure — used only for a wake-up signal, never for message content."*

FCM is represented as a plain box containing two **Push Notification** ports.  The app
registers a device token with FCM; when the Signal Server needs to wake the app for a pending
message, it sends a data-only push through FCM.  The push payload contains no message
content — it is merely a nudge that causes the app to open its WSS connection and pull the
real envelope from the Signal Server.

---

### 4 — TURN/STUN Server

> *"A relay required only when a direct peer-to-peer call cannot be established."*

The TURN/STUN Server exposes a single **UDP / WebRTC** port.  During a voice or video call,
the ICE (Interactive Connectivity Establishment) process first tries a direct connection
between the two devices.  If NAT or firewall policies block it, the app falls back to relaying
media through the TURN server.  Signal operates its own TURN infrastructure so the relay is
still E2E-encrypted — the relay sees only ciphertext.

---

### 5 — Internet Cloud

> *"The public Internet — the untrusted transport layer between all four deployment contexts."*

The cloud symbol in the diagram represents all routing infrastructure between the four
contexts.  All traffic crossing this boundary is encrypted:
- WSS connections use TLS 1.3.
- WebRTC media is encrypted with DTLS-SRTP.
- FCM payloads are HTTPS.
- No plaintext data is ever sent across the Internet boundary.

---

## End-to-End Deployment Flow

```
User taps Send
      │
      ▼
Signal Android App
  ├─ writes OutgoingMessage ──────────────► SQLCipher Database (local)
  ├─ encrypts with Signal Protocol
  └─ sends via WSS :443 ──► Internet ──► Signal Server (WSS :443)
                                              │
                         ┌────────────────────┘
                         │  if recipient offline
                         ▼
                  FCM Push ──► Internet ──► FCM ──► Android Device (wake-up)
                                                         │
                                                         ▼
                                             App reconnects via WSS :443
                                             and fetches the envelope
```

For calls, the `WebRTC/ICE` port negotiates through the **TURN/STUN Server** when needed,
and the encrypted media stream flows peer-to-peer (or via TURN relay) independently of the
Signal Server message path.
