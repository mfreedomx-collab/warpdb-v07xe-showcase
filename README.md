# JF5.0 Ecosystem — WarpDB V07XE_NETWORK

**Zero-Framework, Sub-Millisecond Encrypted RAG & Multi-User LAN Knowledge Vault**  
*Engineered to run at production speed on legacy hardware (Intel Core i7-7700 / GTX 1050 Ti 4GB).*

> **Repository Notice:** This is a public architecture showcase and engineering devlog. The core source code is maintained in a private repository.

---

## Demo

[![WarpDB V07XE Live Demo](https://img.youtube.com/vi/Bh-Tm4_FaQ0/maxresdefault.jpg)](https://youtu.be/Bh-Tm4_FaQ0)

*Click the thumbnail above to watch the 2-minute live walkthrough on YouTube (running on Intel Core i7-7700 / GTX 1050 Ti 4GB).*

---

## Why WarpDB V07XE?

Modern RAG stacks often require heavy orchestration frameworks, external vector databases, and high-VRAM GPUs just to query a few thousand internal documents. **WarpDB V07XE** strips away the bloat:

* **Zero Heavy Frameworks:** Pure Python standard library + Vanilla JavaScript (11 KB 3D Canvas engine, no React, no Three.js, no LangChain).
* **Sub-Millisecond Recall (`< 1 ms`):** Replaces dense vector embeddings with an in-memory **16,384-cell Kenyon sparse index** (BLAKE2b 3-gram + word tokens) using hybrid Cosine/Coverage scoring.
* **Strict White-Paper Hard Gate:** If no relevant evidence exists in the vault, the engine terminates immediately—preventing LLM hallucination by design.
* **Encrypted Binary Ocean (`WP08`):** Documents and JPEG media are never stored in plaintext. Data is encrypted with **AES-256-GCM + Content-Hash-Bound AAD**, packed into rolling binary volumes (`ocean_*.bin`), and retrieved via $O(1)$ LBA seek.
* **Multi-User LAN Ready:** Built-in 3-Tier RBAC (`ADMIN` / `EDITOR` / `STAFF`), `scrypt` password wall, auto-lockout, instant session revocation, immutable Markdown audit logs, and a GPU Semaphore queue for concurrent office users.

---

## Verified Benchmarks

Measured on a 2017 workstation (**Intel Core i7-7700 / GTX 1050 Ti 4GB / Python 3.12**):

| Metric | Result | Notes |
| :--- | :--- | :--- |
| **In-Memory Recall (TH / EN)** | **0.51 ms – 0.94 ms** | Full 16K Kenyon Cells + LRU Cache |
| **Pure Math Evaluation (Lane 1)** | **< 1.0 ms** | Safe-AST sandbox (`2^6000`), zero LLM calls |
| **System Telemetry (Lane 2)** | **< 200 ms** | Direct Win32 / `/proc` read-only sensors |
| **Cross-Lingual Recall (EN → TH PDF)** | **PASS (100% Hard Gate)** | 2-stage keyword bridge triggered only when hits < 2 |
| **3D Starfield UI Footprint** | **11.4 KB** | Native HTML5 Canvas with LOD & active constellations |

---

## System Architecture

### 1. Tri-Lane Deterministic Router
Every incoming query is routed deterministically before touching the local LLM:

1. **Lane 1 — `MATH_AST` (`< 1 ms`):** Detects pure mathematical expressions and evaluates them inside a hardened Python AST sandbox (with a 50,000-bit nested-power DoS wall).
2. **Lane 2 — `SYS_MONITOR` (Admin-Only):** Read-only hardware telemetry (`/sys`, `/cpu`, `/ram`, `/disk`) protected by an **Anti-Collision Guard** so document queries mentioning "RAM" or "CPU" are never hijacked.
3. **Lane 3 — `ORG_VAULT` (Strict RAG):** Executes in-memory Kenyon recall → optional TH↔EN bridge → `LLM_SEMAPHORE` GPU queue → NDJSON token streaming with mandatory `[SOURCE #]` + LBA citations.

### 2. Storage & Cryptography (`WP08` Engine)
* **Rolling Binary Ocean:** Encrypted packets are appended to `ocean_0001.bin ... ocean_N.bin` with an SQLite WAL index storing only metadata and byte offsets (LBA).
* **Strict AAD Binding:** Each AES-256-GCM packet binds `WP08 || content_hash` as Additional Authenticated Data. Modifying 1 bit or swapping offsets in SQLite triggers immediate decryption failure.
* **Live Compaction (`compact_ocean`):** Reclaims dead space from deleted documents without breaking AAD integrity (since AAD is bound to content hash, not physical offset).
* **Auto-RAM Profiler:** Detects available system memory via OS APIs and dynamically switches LRU cache budgets (`TURBO` / `BALANCED` / `ECO`).

### 3. Enterprise LAN & Audit Trail
* **RBAC & Auth (`warp_auth.db`):** Isolated from the document vault so wiping the knowledge base never affects user accounts.
* **Black-Box Audit Logs:** Append-only Markdown logs (`ingest_audit.md`, `qa_audit.md`, `auth_audit.md`) recording SHA-256 hashes, timestamps, actor roles, and client IPs.

---

## Engineering Devlog

Read the full technical breakdown of design trade-offs, security hardening, and performance lessons in **[DEVLOG.md](./DEVLOG.md)**.

---

## Contact

Interested in the architecture, private licensing, or collaboration?  
Reach out via https://th.linkedin.com/in/montreejf50

