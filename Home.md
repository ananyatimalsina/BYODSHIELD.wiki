# Overview

This tool ties together the UniFi Network Application (for Wi-Fi/RADIUS) and WebUntis (for attendance) into an event-driven system that ensures all present students stay connected to the network at all times. At its core, it:

- Authenticates each device via WPA2-Enterprise (802.1X) against UniFi’s RADIUS server.
- Listens for real-time disconnect events (e.g., `wu.disconnected`) via UniFi’s WebSocket hooks.
- Receives “mark present” calls from WebUntis (via OneRoster or UI-integration links).
- Schedules validation jobs 10 minutes post-attendance to verify network presence.
- Enforces strikes or bans by disabling RADIUS accounts via UniFi’s REST API.

Below is an outline of how and why this works, key design decisions made, and ideas for future enhancements.

---

## Concepts

### 802.1X & WPA2-Enterprise

Using WPA2-Enterprise (802.1X) ensures each student’s device must authenticate with unique credentials, isolating users and enabling per-student logging and deauthentication commands. This is the industry standard for secure guest/BYOD networks, separating student traffic from a common PSK and allowing centralized policy enforcement.

### RADIUS Authentication via UniFi

UniFi’s built-in RADIUS server (or an external one) handles EAP-PEAP or EAP-TLS handshakes. The UniFi REST API exposes endpoints to add, list, and remove RADIUS users programmatically, so the tool can create each student’s credential upon enrollment and disable it upon repeat violations.

### Attendance Integration with WebUntis

WebUntis provides a OneRoster-compliant JSON-RPC/REST API for roster and attendance data. When a teacher marks a student present, the tool—either via an embedded UI-integration link or by polling—receives that event and queues a validation check 10 minutes later to confirm the student actually connected to Wi-Fi during the exam window.

### Event-Driven Architecture

Rather than polling continuously, the system uses UniFi’s Event Hooks (or community WebSocket listeners) to receive immediate notifications of client disconnects (`wu.disconnected`) over `wss://<controller>:8443/wss/s/<site>/events`. This reduces latency and load compared to polling the controller API for client lists.

---

## Architecture

### Components

1. **UniFi Controller**
   - Hosts SSID(s) with WPA2-Enterprise/RADIUS.
   - Emits WebSocket events for client connects/disconnects.
   - Exposes REST API for RADIUS user management and client stats.

2. **WebUntis Server**
   - Manages class schedules and attendance.
   - Provides JSON-RPC/OneRoster endpoints (e.g., `/jsonrpc.do`) for attendance data.

3. **Monitoring Service (Flask App)**

### Flowchart

```mermaid
flowchart TD
  subgraph WebUntis
    A[Teacher marks student as present]
    A --> B[Trigger UI-Integration link]
  end

  subgraph Flask App
    B --> C[Receive /webuntis/present?user=<id>]
    C --> D[Schedule validation job in 10 minutes]
    E[WebSocket Listener] --> F[Receive wu.disconnected event]
    F --> G[Log strike for user]
    D --> H[Validation job executes]
    H --> I[Query UniFi REST API for client status]
    I --> J{Is client connected?}
    J -- No --> K[Log strike for user]
    J -- Yes --> L[No action needed]
    G --> M[Check if strike threshold exceeded]
    K --> M
    M -- Yes --> N[Disable RADIUS account via UniFi REST API]
  end

  subgraph UniFi Controller
    O[Client connects/disconnects]
    O --> P[Emit wu.disconnected event via WebSocket]
    O --> Q[Expose client status via REST API]
    O --> R[Manage RADIUS accounts via REST API]
  end

  P --> E
  Q --> I
  R --> N
```

### Workflow

- The WebSocket client listens for disconnects and immediately notifies the Flask endpoint, which logs strikes.
- Scheduled jobs via APScheduler validate connectivity 10 minutes post-attendance.
- REST calls to UniFi disable RADIUS accounts when strikes exceed the threshold.

---

## Design Considerations

### Reliability & Grace Periods

- A grace window (e.g., 60 seconds) mitigates false positives from transient Wi-Fi hiccups, especially in dense RF environments.
- Exponential back-off before blocking accounts helps distinguish intentional disconnects from poor signal.

### Security & Secret Management

- Use EAP-TLS with device certificates for stronger security; requires an MDM or manual cert deployment.
- Store controller/admin credentials in a secure vault; ensure HTTPS with valid TLS certificates to prevent MITM.

### Scalability

- UniFi scales to thousands of clients; the Flask service’s load is minimal (event callbacks + scheduled checks).
- For larger deployments, shard by site or deploy multiple listener instances.

### False-Positive Mitigation

- Track strike decay: reduce strikes over time if no new events occur.
- Provide a manual override UI for proctors to review and clear strikes.

---

## Further Improvements

1. **MDM Integration**
   - Prevent usage of Camera etc.

2. **Central Media Share**
   - Alternative to Airdrop for cross-platform file sharing.

3. **WIPS/WIDS Sensors**
   - Add dedicated wireless intrusion detection to spot rogue hotspots or deauth attacks beyond SSID-matching alerts.

4. **Proctor Dashboard**
   - Real-time UI showing connection states, strikes, and alerts per student.

5. **WebUntis Polling to Webhooks Bridge**
   - Build a small proxy that converts JSON-RPC attendance changes into webhooks for true push semantics.

---