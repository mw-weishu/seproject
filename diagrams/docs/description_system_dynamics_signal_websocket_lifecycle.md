# How to Explain: Signal – WebSocket & FCM Notification Lifecycle (System Dynamics 4)

**Diagram file:** `system_dynamics_signal_websocket_lifecycle.html`

---

## Overview

This state-machine diagram shows how Signal manages its network connection across the full
Android app lifecycle.  The core tension is between battery/data efficiency (the OS wants to
kill background connections) and message delivery latency (users expect messages instantly).
Signal resolves this with a hybrid: a long-lived WebSocket while foregrounded, and FCM as a
low-power wake signal when backgrounded.

---

## Step-by-Step Walkthrough

### Step 1 — Initial state: DISCONNECTED

> *"The app starts in `DISCONNECTED` whenever the network is unavailable or the socket has not been opened yet."*

- `WebSocketConnectionState.DISCONNECTED` is the default state at app start.
- The `IncomingMessageObserver` waits for two conditions before transitioning:
  1. `NetworkConstraint.isMet()` — a usable network connection is available.
  2. Either the app is in the **foreground** OR an **FCM message** has woken the app.

---

### Step 2 — DISCONNECTED → CONNECTING

> *"A network-available event or an FCM push triggers a connection attempt."*

Two triggers cause this transition:
- **Foreground:** `AppForegroundObserver` fires when the app becomes visible.
- **FCM wakeup:** Google's Firebase Cloud Messaging delivers a high-priority "wakeup ping" from
  the Signal server.  This is *not* the message content — it is only a signal to open the
  WebSocket and drain the queue.

`IncomingMessageObserver` starts its background thread and initiates the WSS handshake.

---

### Step 3 — CONNECTING → CONNECTED

> *"The WebSocket handshake succeeds and the device is now reachable in real time."*

- `SignalWebSocket.connect()` completes the TLS + WebSocket upgrade.
- `WebSocketConnectionState.CONNECTED` is emitted.
- A `ForegroundService` is started (notification ID `313399`) with a persistent notification
  ("Signal is running in the background") so Android does not kill the process.

---

### Step 4 — CONNECTED → DRAINING

> *"A keepAliveToken is acquired and `WebSocketDrainer` starts processing queued envelopes."*

- The authenticated WebSocket holds a `keepAliveToken` that prevents the `IncomingMessageObserver`
  background thread from sleeping.
- **`WebSocketDrainer`** pulls all pending envelopes off the socket in a batch.
- Each envelope is decrypted and processed atomically (see System Dynamics 2), then
  acknowledged to the server.

---

### Step 5 — DRAINING → CONNECTED (cycle)

> *"After the queue is empty, the socket stays open waiting for new messages."*

- Once all queued envelopes are acknowledged, the drainer returns to a long-poll wait.
- The socket stays open while `CONNECTED` — any new message pushed by the server immediately
  triggers another drain cycle.
- This cycle repeats continuously while the app is in the foreground.

---

### Step 6 — CONNECTED → DISCONNECTING (background timeout)

> *"When the user backgrounds the app, a timer starts."*

- `IncomingMessageObserver` tracks how long the app has been in the background.
- **Normal mode:** the socket stays alive for up to **2 minutes** after backgrounding.  This
  covers short task-switches and ensures messages arrive without FCM latency.
- **Censored mode** (`signalServiceNetworkAccess.isCensored() == true`): the timeout shrinks
  to **10 seconds** to reduce the risk of detection by network monitoring.
- After the timeout, `WebSocket.close()` is called → `DISCONNECTED`.

---

### Step 7 — CONNECTED → RECONNECTING (error path)

> *"Network glitches and read timeouts trigger automatic reconnection."*

- A read timeout fires when no data arrives within the configured window:
  - Normal: **1 minute**
  - Censored: **30 seconds**
- `RECONNECTING` state triggers `BackoffUtil.exponentialBackoff()` — the delay grows with each
  consecutive failure to avoid hammering a flaky network.
- After the backoff delay, the state machine returns to `CONNECTING`.

---

### Step 8 — Censorship detection: CENSORED_PROXY

> *"In countries where Signal is blocked, the app routes through a domain-fronted proxy."*

- `SignalServiceNetworkAccess.isCensored()` checks the device's SIM country code and network
  against a hardcoded list of restricted regions.
- If censored, connections are routed via Signal's domain-fronting proxies (the hostname
  appears to be a major CDN but the traffic goes to Signal).
- All timeouts are also shortened in this mode to fail-fast if a proxy is blocked.

---

### State Summary

| State | Meaning |
|---|---|
| `DISCONNECTED` | No open socket; waiting for foreground or FCM |
| `CONNECTING` | TLS + WebSocket handshake in progress |
| `CONNECTED` | Socket open; long-polling for new envelopes |
| `DRAINING` | Actively processing a batch of queued envelopes |
| `DISCONNECTING` | Background timeout elapsed; graceful close |
| `RECONNECTING` | Error detected; exponential backoff before retry |
| `CENSORED_PROXY` | Routing via proxy; shortened timeouts |

---

## Key Design Principles Illustrated

| Principle | Where it appears |
|---|---|
| **Hybrid push model** | WebSocket while foreground; FCM wake when background |
| **Battery awareness** | 2-min background window prevents perpetual foreground service |
| **Censorship resistance** | Domain-fronted proxy path with reduced timeouts |
| **Atomic drain** | `BufferedProtocolStore` wraps key reads in a transaction |
| **Graceful reconnect** | Exponential backoff prevents thundering-herd on network recovery |
| **ForegroundService** | Android OS is told not to kill the process while the socket is open |
