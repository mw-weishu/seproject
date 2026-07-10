# Signal Android Client – Software Engineering Project

Documentation and architecture diagrams for the Signal Android client, produced as part of a software engineering course project.

---

## Table of Contents

<details>
<summary><strong>Architecture Diagrams</strong></summary>

| Diagram | Description |
|---|---|
| [Logical Architecture](diagrams/docs/description_logical_architecture_signal.md) | Five-layer logical decomposition of the app (Presentation → Data) |
| [Physical Architecture](diagrams/docs/description_physical_architecture_signal.md) | Deployment topology: device, Signal backend, FCM, and TURN/STUN |

</details>

<details>
<summary><strong>Class Diagrams</strong></summary>

| Diagram | Description |
|---|---|
| [Cryptographic Protocol Layer](diagrams/docs/description_class_diagram_signal_crypto_protocol.md) | Signal Protocol key stores, cipher objects, Double Ratchet + X3DH + Kyber |
| [Job System](diagrams/docs/description_class_diagram_signal_job_system.md) | Durable `JobManager` infrastructure for reliable network operations |
| [Messaging Core](diagrams/docs/description_class_diagram_signal_messaging_core.md) | Message model, thread management, and recipient/recipient-database classes |

</details>

<details>
<summary><strong>System Dynamics (Flowcharts)</strong></summary>

| Diagram | Description |
|---|---|
| [Message Send Pipeline](diagrams/docs/description_system_dynamics_signal_message_send.md) | Full outgoing-message lifecycle: tap Send → delivery receipt |
| [Message Receive Pipeline](diagrams/docs/description_system_dynamics_signal_message_receive.md) | Incoming-message flow: FCM wake-up → decryption → notification |
| [Registration & Key Provisioning](diagrams/docs/description_system_dynamics_signal_registration.md) | New-user registration: phone number → fully provisioned E2E account |
| [WebSocket Lifecycle](diagrams/docs/description_system_dynamics_signal_websocket_lifecycle.md) | WSS connection management: open, keep-alive, drain, and teardown |

</details>

---

## Diagram Files

Interactive HTML diagrams live in [`diagrams/html/`](diagrams/html/):

| File | View |
|---|---|
| `logical_architecture_signal_diagram.html` | [Open](diagrams/html/logical_architecture_signal_diagram.html) |
| `physical_architecture_signal_diagram.html` | [Open](diagrams/html/physical_architecture_signal_diagram.html) |
| `class_diagram_signal_crypto_protocol.html` | [Open](diagrams/html/class_diagram_signal_crypto_protocol.html) |
| `class_diagram_signal_job_system.html` | [Open](diagrams/html/class_diagram_signal_job_system.html) |
| `class_diagram_signal_messaging_core.html` | [Open](diagrams/html/class_diagram_signal_messaging_core.html) |
| `system_dynamics_signal_message_send.html` | [Open](diagrams/html/system_dynamics_signal_message_send.html) |
| `system_dynamics_signal_message_receive.html` | [Open](diagrams/html/system_dynamics_signal_message_receive.html) |
| `system_dynamics_signal_registration.html` | [Open](diagrams/html/system_dynamics_signal_registration.html) |
| `system_dynamics_signal_websocket_lifecycle.html` | [Open](diagrams/html/system_dynamics_signal_websocket_lifecycle.html) |

---

## Repository Structure

```
seproject/
├── README.md
└── diagrams/
    ├── docs/                                    # Markdown descriptions of each diagram
    │   ├── description_logical_architecture_signal.md
    │   ├── description_physical_architecture_signal.md
    │   ├── description_class_diagram_signal_crypto_protocol.md
    │   ├── description_class_diagram_signal_job_system.md
    │   ├── description_class_diagram_signal_messaging_core.md
    │   ├── description_system_dynamics_signal_message_send.md
    │   ├── description_system_dynamics_signal_message_receive.md
    │   ├── description_system_dynamics_signal_registration.md
    │   └── description_system_dynamics_signal_websocket_lifecycle.md
    └── html/                                    # Interactive SVG diagrams (open in browser)
        ├── logical_architecture_signal_diagram.html
        ├── physical_architecture_signal_diagram.html
        ├── class_diagram_signal_crypto_protocol.html
        ├── class_diagram_signal_job_system.html
        ├── class_diagram_signal_messaging_core.html
        ├── system_dynamics_signal_message_send.html
        ├── system_dynamics_signal_message_receive.html
        ├── system_dynamics_signal_registration.html
        └── system_dynamics_signal_websocket_lifecycle.html
```
