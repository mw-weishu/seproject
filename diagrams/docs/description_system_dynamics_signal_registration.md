# How to Explain: Signal – Registration & Key Provisioning Flow (System Dynamics 3)

**Diagram file:** `system_dynamics_signal_registration.html`

---

## Overview

This flowchart covers everything that happens when a new user installs Signal: from entering a
phone number to having a fully provisioned, end-to-end encrypted account ready to send and
receive messages.  It also shows the backup-restore path for users re-registering on a new device.

---

## Step-by-Step Walkthrough

### Step 1 — Phone Number Entry (User Input)

> *"Signal is phone-number anchored — the E.164 formatted number is the starting identity."*

- `RegistrationActivity` collects the phone number.
- `E164Util.format()` normalises it (adds country code, strips spaces) and validates it before
  anything is sent to the server.
- This step is **purely local** — no network call yet.

---

### Step 2 — Request a Verification Code

> *"Signal asks its server to send a code proving you control this number."*

- `RegistrationApi.requestSmsVerificationCode()` is called with the normalised E.164 number.
- The server supports three delivery methods — the user picks one:

| Method | Description |
|---|---|
| **SMS OTP** | 6-digit code delivered by text message (most common) |
| **Phone Call OTP** | A robot reads the code aloud |
| **Signal Transfer** | Transfer account data from an old Signal device over a local QR-based protocol (no code needed) |

---

### Step 3 — Submit Verification Code

> *"The code proves ownership of the phone number to the Signal server."*

- `RegistrationApi.verifyAccount(sessionId, code)` submits the OTP.
- On success the server returns account credentials (UUID / ACI).
- **Decision — does an account already exist?**
  - **Existing backup:** if the user previously backed up to Signal Backup v2, the app offers
    to restore messages and media from the backup before continuing.
  - **New account:** skip straight to PIN / SVR setup.

---

### Step 4 — Secure Value Recovery (SVR2 / SVR3)

> *"The PIN protects your account registration lock and encrypted storage master key."*

- `SvrRepository.setPin(pin, masterKey)` starts the PIN setup.
- **`MasterKey` derivation:** HKDF is applied to the PIN and a random salt to derive a
  256-bit key.  This key is used to encrypt storage service data.
- `Svr2MirrorJob` and `Svr3MirrorJob` upload the encrypted `masterKey` to Signal's SVR2 and
  SVR3 enclaves (remote attestation-protected SGX/TrustZone environments).  Mirroring to both
  ensures availability during SVR infrastructure migrations.

---

### Step 5 — Identity Key Generation

> *"This is the most security-critical step: the identity key pair is generated entirely on-device."*

- `IdentityKeyUtil.generateIdentityKeyPair()` generates **two** Curve25519 EC key pairs:
  one for **ACI** (Account Identity) and one for **PNI** (Phone Number Identity).
- The private keys **never leave the device** — only the public identity keys are uploaded.
- These keys are stored in `IdentityTable` and form the root of all future session establishment.

---

### Step 6 — Pre-Key Generation and Upload

> *"Pre-keys allow asynchronous session initiation — someone can message you before you're online."*

Three types of pre-keys are generated and uploaded together:

| Call | What is created | Count |
|---|---|---|
| `generateAndStoreOneTimeECPreKeys()` | Curve25519 one-time pre-keys | 100 |
| `generateAndStoreSignedPreKey()` | Signed Curve25519 pre-key (rotated ~48 h) | 1 |
| `generateAndStoreLastResortKyberPreKey()` | Kyber-1024 post-quantum last-resort key | 1 |

All are uploaded in a single `KeysApi.setPreKeys()` call (`PUT /v2/keys`).  After this step,
any other Signal user can initiate an end-to-end encrypted session with you even if you are
offline.

---

### Step 7 — Post-Registration Job Chain

> *"A burst of background jobs finishes provisioning the account."*

These jobs run sequentially via `JobManager` dependency chains:

| Job | Purpose |
|---|---|
| `RefreshAttributesJob` | `PUT /v1/accounts/attributes` — registers device capabilities (Kyber, Stories, etc.) |
| `ProfileUploadJob` | Generates a `ProfileKey` (AES-256), encrypts name/avatar, uploads to server |
| `DirectoryRefreshJob` | Batches all address-book numbers in a CDS (Contact Discovery Service) query to find which are Signal users |
| `StorageSyncJob` | Syncs the initial contact/group/settings manifest with the Signal Storage Service |
| `MultiDeviceContactUpdateJob` | Sends a contact list sync message to any linked devices (desktop, iPad) |

---

### Step 8 — App Ready State

> *"Once all jobs complete, the user lands in `MainActivity` and is fully provisioned."*

- `MainActivity` shows the conversation list.
- `IncomingMessageObserver` opens the authenticated WebSocket — the device is now reachable
  for incoming messages in real time.
- From this point, `PreKeysSyncJob` runs periodically to top up the pre-key inventory on the
  server whenever the count falls below a threshold.

---

## Key Design Principles Illustrated

| Principle | Where it appears |
|---|---|
| **Zero-knowledge server** | Private keys never uploaded; server only sees public keys |
| **Post-quantum readiness** | Kyber-1024 pre-keys uploaded at registration |
| **Dual identity (ACI + PNI)** | Two key pairs generated to decouple phone number from account |
| **Durable provisioning** | All post-registration steps are `Job` objects — safe to restart |
| **Remote attestation for PIN** | SVR2/SVR3 enclaves protect the master key |
| **Backup-first restore** | Backup v2 restore runs before key generation so history is preserved |
