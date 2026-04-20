# voyagerscan: System Reference & Build Specification (v2.0)

This document defines the architecture for **voyagerscan**, a distributed Minecraft intelligence platform. Version 2.0 introduces **voyager-core**, a centralized control plane for secret management, node orchestration, and workload distribution.

---

## 1. System Architecture: The "Brain & Muscle" Model

The system is split into the **Central Orchestrator (The Brain)** and **Distributed Workers (The Muscle)**.

### A. voyager-core (Central Orchestrator)
The core is a Go-based service acting as the Single Source of Truth (SSoT).
* **Vault Functionality:** Manages encrypted API keys (ClickHouse, Proxy providers) and Minecraft account tokens. Dispenses them via mTLS-encrypted gRPC calls.
* **Consul Functionality:** Maintains a real-time registry of active nodes. Tracks health via a 10s heartbeat stream.
* **Workload Dispenser:** Pulls raw IPs from the Ingest API/Redis and segments them into "Leases" for workers based on their geographic location and hardware stats.

### B. The Muscle (Edge & Workers)
* **Edge Nodes:** Masscan instances that identify open ports and feed the Ingest API.
* **Protocol Workers (Rust):** Perform low-level SLP and UDP Query metadata extraction.
* **Behavioral Workers (Mineflayer):** Perform deep-scan joins to map plugins and players.

---

## 2. The Data Lifecycle (Raw IP to DB)

1.  **Ingestion:** `masscan` hits arrive at the Ingest API and are deduplicated against **PostgreSQL**.
2.  **Registration:** A Worker node boots, authenticates with `voyager-core`, and receives a **Lease** (a batch of targets) and a **Secret Token**.
3.  **Discovery (Stage A):** The Worker probes the targets. Technical metadata is sent directly to **ClickHouse**.
4.  **Escalation:** If a server is "Offline Mode," the Worker requests a "Deep Scan" permission from `voyager-core`.
5.  **Deep Scan (Stage B):** A Mineflayer bot is spawned using credentials dispensed by the Core. It captures the `/` tab-complete list and player roster.
6.  **Telemetry:** The Worker reports completion to `voyager-core`, which closes the Lease and updates the Node Registry.

---

## 3. Communication Architecture (IPC)

| Link | Protocol | Purpose |
| :--- | :--- | :--- |
| **Node -> voyager-core** | **gRPC (mTLS)** | Heartbeats, Secret Requests, Job Leases |
| **Edge -> Ingest API** | **HTTPS/JSON** | Raw IP reporting |
| **voyager-core -> Redis** | **RESP** | Job queue management |
| **Workers -> ClickHouse** | **HTTPS (JSONEachRow)** | Bulk data persistence (Buffered) |

---

## 4. Database Schema (Locked)

### PostgreSQL (Orchestration & Dedup)
* `node_inventory`: Tracking worker health, public IPs, and status.
* `scan_registry`: Tracking IP/Port pairs and "Last Scanned" timestamps.
* `secrets_vault`: Encrypted storage for API keys and account credentials.

### ClickHouse (Analytical Core)
* `nodes`: Technical metadata (MOTD, version, ping). Engine: `ReplacingMergeTree`.
* `plugins`: Detected plugin strings and confidence scores. Engine: `MergeTree`.
* `players`: UUID, last_name, is_premium, first_seen. Engine: `ReplacingMergeTree`.
* `sessions`: Historical links between players and servers. Engine: `MergeTree`.

---

## 5. Build Reference: Component Requirements

### **The Core (Go)**
* Must implement a gRPC server with interceptors for mTLS authentication.
* Must provide an endpoint for "Health Telemetry" to visualize cluster load.

### **The Protocol Worker (Rust)**
* Must handle asynchronous TCP/UDP streams using `tokio`.
* Must implement the "Double-Tap" (SLP + Query) within a single 10s timeout window.

### **The Bot Cluster (Node.js)**
* Must run in a containerized environment (Docker/Podman) to allow for easy IP rotation via network namespaces.
* Must utilize the `Declare Commands` packet to map plugins without needing Op permissions.

---

## 6. Scope Boundaries (The "No-Go" List)
1. **No Persistence in Workers:** Workers are stateless. If they crash, the Orchestrator re-assigns the Lease.
2. **No Human Interaction:** Bots must not respond to chat or move beyond the spawn point.
3. **No Database Row-Inserts:** All data must be buffered and inserted in batches of 1,000+ to prevent ClickHouse performance collapse.

---
*Maintained by Nadir Labs*
