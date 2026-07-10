# How to Explain: Signal – Cryptographic Protocol Layer (Class Diagram 2)

**Diagram file:** `class_diagram_signal_crypto_protocol.html`

---

## Overview

This diagram covers Signal's entire cryptographic stack: from the top-level data-store interface
that the app sees, down to the per-key-type SQLite tables, through the cipher objects that
actually encrypt and decrypt messages.  It maps directly onto the Signal Protocol
(Double Ratchet + X3DH + Sender Key for groups + post-quantum Kyber).

---

## Step-by-Step Walkthrough

### Step 1 — The store hierarchy: `SignalServiceDataStore` and `SignalProtocolStore`

> *"The app has two independent protocol stores — one for ACI, one for PNI."*

- **`SignalServiceDataStore`** (interface) exposes `.aci()` and `.pni()`, each returning a
  `SignalProtocolStore`.  This separation allows Signal to keep your phone-number identity
  (PNI) cryptographically isolated from your account identity (ACI).
- **`SignalProtocolStore`** (interface) is the standard Signal Protocol contract.  It bundles
  session management, identity trust, and all pre-key types into a single interface.

---

### Step 2 — Identity keys: `IdentityKeyPair` and `IdentityKey`

> *"Every device has a long-lived Curve25519 identity key pair."*

- **`IdentityKeyPair`** holds `publicKey: IdentityKey` and `privateKey: ECPrivateKey`.  It is
  generated once during registration and never leaves the device in plaintext.
- **`IdentityKey`** wraps the Curve25519 `ECPublicKey`.  Its `fingerprint` (Safety Number) is
  what users compare when verifying contacts.  `verifyAlternateIdentity()` supports the
  linked-device case.
- **`IdentityTable`** stores remote identities: it maps `SignalProtocolAddress → IdentityKey`
  and a `VerifiedStatus` (DEFAULT / VERIFIED / UNVERIFIED).

---

### Step 3 — Session state: `SessionTable`

> *"A 'session' is the running state of a Double Ratchet conversation."*

- `SessionTable` persists `SessionRecord` blobs, keyed by `(recipientId, deviceId)`.
- A session record contains the ratchet chain keys, message keys, and ephemeral DH state.
- Important operations: `storeSession`, `loadSession`, `deleteSession`, `getAllFor(recipientId)`
  (needed when sending to a multi-device contact).

---

### Step 4 — One-time pre-keys: `OneTimePreKeyTable`

> *"Pre-keys enable asynchronous session initiation — the X3DH key agreement."*

- Signal pre-generates 100 **one-time EC pre-keys** (Curve25519) and uploads them to the server.
- When Alice wants to message Bob for the first time, the server hands her one of Bob's pre-keys.
- `getCount()` is polled by `PreKeysSyncJob`: when the count drops below a threshold the job
  uploads a fresh batch.

---

### Step 5 — Signed pre-key: `SignedPreKeyTable`

> *"The signed pre-key is a medium-lived Curve25519 key, signed by the identity key."*

- Unlike one-time pre-keys, a signed pre-key can be reused (rotated every ~48 hours by
  `RotateCertificateJob`).  The signature lets Alice verify she is talking to the real Bob even
  before she receives a one-time pre-key.
- `loadSignedPreKeys()` returns all stored signed pre-keys so stale ones can be pruned.

---

### Step 6 — Post-quantum keys: `KyberPreKeyTable`

> *"Signal now adds Kyber-1024 post-quantum keys for forward-secrecy against 'harvest now, decrypt later' attacks."*

- **Last-resort Kyber keys** are stored in `KyberPreKeyTable` alongside optional one-time
  Kyber pre-keys.
- `isLastResort()` distinguishes them: a last-resort key can be reused when one-time keys are
  exhausted; a one-time key is deleted after first use.
- `PreKeyUtil.generateAndStoreLastResortKyberPreKey()` creates and persists these during
  registration and key rotation.

---

### Step 7 — Group messaging keys: `SenderKeyTable` and `SenderKeySharedTable`

> *"Groups use Sender Key instead of per-member Double Ratchet for efficiency."*

- **`SenderKeyTable`** stores one `SenderKeyRecord` per `(address, distributionId)` pair.  The
  distribution ID is a UUID that identifies one group's sender-key session.
- **`SenderKeySharedTable`** tracks which members have already received a
  `SenderKeyDistributionMessage` so the key is only distributed once per new member.
- `getSharedWith(distributionId)` → `clearSentFor(distributionId, addresses)` form the
  distribute-once protocol.

---

### Step 8 — Encryption and decryption: `SignalServiceCipher` and `MessageDecryptor`

> *"These two classes bridge Signal Protocol crypto to Signal's wire format."*

- **`SignalServiceCipher`** takes a `Content` protobuf and encrypts it into a sealed-sender
  `OutgoingPushMessage` (the server never learns the sender).  For decryption it takes a raw
  `Envelope` off the wire and returns a `SignalServiceCipherResult`.
- **`MessageDecryptor`** is an `object` (singleton) that orchestrates the full decryption flow:
  it selects the right cipher path (individual PREKEY / CIPHERTEXT / group SENDERKEY), runs
  everything inside a database transaction for atomicity, and returns a `Result` that may carry
  follow-up jobs (e.g. `SendRetryReceiptJob` on error).

---

### Step 9 — Database encryption: `DatabaseSecret`

> *"The entire SQLite database is encrypted with SQLCipher."*

- `DatabaseSecret` holds the random 32-byte key used to open the SQLCipher database.
- It is itself stored encrypted in `KeyStore` (hardware-backed on Android 6+), retrieved via
  `DatabaseSecretProvider` which requires biometric/PIN authentication on first unlock.

---

### Step 10 — Key generation utility: `PreKeyUtil`

> *"Key generation is centralised so registration and rotation use the same code path."*

- `generateAndStoreOneTimeECPreKeys()` — produces a batch of Curve25519 keys and saves them.
- `generateAndStoreSignedPreKey()` — produces one signed key, signs it with the identity key.
- `generateAndStoreLastResortKyberPreKey()` — produces the Kyber-1024 safety net.

All three are called by `PreKeysSyncJob` which runs periodically (and at registration).

---

## Summary Table

| Class | Role |
|---|---|
| `SignalServiceDataStore` | Dual-store facade (ACI + PNI) |
| `SignalProtocolStore` | Standard Signal Protocol contract |
| `IdentityKeyPair` / `IdentityKey` | Long-lived Curve25519 device identity |
| `SessionTable` | Double Ratchet running session state |
| `OneTimePreKeyTable` | X3DH one-time EC pre-keys (100 at a time) |
| `SignedPreKeyTable` | Medium-lived signed EC pre-key |
| `KyberPreKeyTable` | Post-quantum Kyber-1024 pre-keys |
| `SenderKeyTable` | Group Sender Key records |
| `SenderKeySharedTable` | Tracks which members received Sender Key |
| `IdentityTable` | Remote identity store + verification status |
| `SignalServiceCipher` | Wire-format encryption / decryption |
| `MessageDecryptor` | Orchestrates full decryption pipeline |
| `DatabaseSecret` | SQLCipher database key |
| `PreKeyUtil` | Key-generation helper (registration + rotation) |
