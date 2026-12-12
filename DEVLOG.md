# Engineering Devlog — WarpDB V07XE_NETWORK

*Behind-the-scenes architecture decisions, bottlenecks, and security hardening under the JF5.0 Ecosystem.*

---

## Entry 01: Dropping Vector Databases for 16K Kenyon Cells
**Problem:** Running an embedding model alongside a local LLM on a 4GB VRAM GPU (GTX 1050 Ti) caused severe VRAM contention and sluggish ingestion. Furthermore, dense embeddings frequently returned "semantically close" false positives on Thai legal/contract PDFs, breaking strict factual grounding.

**Solution:** Replaced vector embeddings with a bio-inspired **16,384-cell sparse Kenyon encoder** combining character 3-grams (crucial for unsegmented Thai text) and word tokens hashed via `BLAKE2b`.
* **Result:** Recall dropped to **0.51 ms – 0.94 ms** in pure Python RAM with zero GPU overhead.
* **Hybrid Scoring:** Combining Cosine similarity with Query Coverage (`max(cosine, coverage * 0.65)`) solved short-query recall without flooding the context window.

---

## Entry 02: Solving the "System Tool vs. RAG" Collision
**Problem:** Adding fast read-only system commands (checking CPU/RAM/Disk without waking the LLM) created a routing collision. A user asking *"What is the RAM specification in the 2026 procurement policy?"* accidentally triggered the live RAM monitor instead of querying the document vault.

**Solution:** Implemented an **Anti-Collision Guard** in `warp_tools.py`. Slash commands (`/ram`, `/sys`) bypass directly to telemetry, while natural-language queries are screened against document-intent patterns (e.g., *policy, contract, document, year 2026*) before system-intent routing.

---

## Entry 03: Preventing GPU Crashes on Multi-User LAN
**Problem:** When deploying WarpDB on an office LAN via `ThreadingHTTPServer`, multiple staff members submitting RAG queries simultaneously caused Ollama to choke or OOM on a 4GB card.

**Solution:** Introduced a bounded **`LLM_SEMAPHORE`** paired with **NDJSON streaming**.
* Lane 1 (Math) and Lane 2 (System) bypass the semaphore completely for instant response.
* Lane 3 (LLM) checks `acquire(blocking=False)`. If busy, the server immediately streams a `{"type": "queue", "position": N}` packet to the client UI before blocking, keeping the UX responsive while protecting the GPU.

---

## Entry 04: Hardening `WP08` Against Packet-Swap Attacks
**Problem:** In V01 (`WP07`), AES-256-GCM prevented ciphertext tampering inside `ocean_*.bin`, but an attacker with disk access could theoretically swap byte offsets between two valid rows in `warp_index.db`—causing a 2026 policy query to silently decrypt an outdated 2020 draft.

**Solution (V02 Upgrade):** Upgraded the binary packet format to **`WP08` Strict AAD**:
* Bound `b"WP08" + bytes.fromhex(content_hash)` into the AES-256-GCM Additional Authenticated Data.
* **Why `content_hash` instead of `offset`?** Because `compact_ocean()` actively relocates live packets to reclaim disk space. Binding to `content_hash` makes packet-swapping cryptographically impossible while keeping live compaction 100% intact.

---

## Entry 05: Hardening the Safe-AST Math Sandbox
**Problem:** Checking only `abs(exponent) > 10000` in Lane 1 left a loophole for nested exponentiation DoS attacks like `(10^1000)^1000`, which could freeze a server thread.

**Solution:** Added a pre-execution bit-length wall (`left.bit_length() * right > 50,000 bits`) inside the AST evaluator. Legitimate stress tests like `2^6000` still resolve in `< 1 ms`, while nested-power DoS payloads are rejected instantaneously.
