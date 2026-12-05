**Submission Header:** Problem 4 – AI Voice Agent Safety & Invariant Verification

**Candidate Name:** Arnav Tripathi

**Institution & Roll Identifier:** Vellore Institute of Technology, Bhopal | 23BCE10756

**GitHub Repository Link:** https://github.com/ArnavXT/yubi-challenge-4-arnav-tripathi

**Target Commit Hash:** `865647f5747983fcec2d0c60674c95fdf07a8f7d` (code freeze; `submission-v1`)

## 1. Problem Definition
Autonomous lending, KYC, and collections voice agents at 100,000 calls/day (~1.2 calls/s, 10x bursts) face RBI Fair Practices and DPDP constraints: calling windows, AI/recording disclosure, KYC-before-disclosure, harassment bans, grounded promises, DNC/distress escalation, attempt caps, PII masking, and prompt-injection resistance. The auditor must be more trustworthy than the agent: deterministic on hard rules, statistically bounded on fuzzy rules, and fail-closed.

## 2. Solution Approach with Use Case
1. **Policy-as-Code:** Rules live in `src/voiceaudit/policies/rbi_fair_practices.yaml`, hashed atomically (`9d93cb60992aecaa`).
2. **Ingest & Partitioning:** Calls validate via Pydantic v2 (`run` or `voiceaudit audit --input calls.jsonl`); malformed/empty streams fail-closed to the DLQ (`UNVERIFIED`). Valid calls shard by `CRC32(customer_id)` in chronological order for lock-free stateful attempt caps (`POL-07`).
3. **Three-Tier Cascade:** Tier 0 FSMs verify temporal/state invariants in $O(n)$; Tier 1 loads a SHA-256-verified JSON scorer (`1354d02e4f465e68`); Tier 2 routes uncertain (`[0.45, 0.72)`) and CRC32-sampled calls to a pluggable judge, emitting `NEEDS_REVIEW` when abstaining.
4. **Persistence & Reporting:** Redacted verdicts persist idempotently to SQLite WAL (`PRIMARY KEY (call_id, policy_version_hash)`) and append to a tamper-evident `audit_chain.jsonl` (`verify-chain`), generating `report.html` and `metrics.prom`.

**Trade-Offs:** Rules-first + calibrated ML + sampled/abstain judge over full-LLM auditing (cost/determinism); fail-closed `UNVERIFIED`/`NEEDS_REVIEW` over fail-open; idempotent SQLite + hash chain over 2PC; Python + SHA-verified pure-Python scorer over Rust.

## 3. User Interface Design
CLI (`make run` / `voiceaudit audit`) prints policy/model hashes, verdict breakdown, 95% Wilson CIs, latency quantiles, ECE, chain status, and CUSUM drift, and writes offline Jinja2 `report.html`.

## 4. System Architecture & Technical Approach
Each call is deduplicated and sorted by `seq_no`. Tier 0 compiles single-pass FSMs (`ZoneInfo` boundaries, KYC precedence, reactive obligations, bounded non-backtracking regexes). Normalization (`normalize.py`) performs NFKC, zero-width stripping, homoglyph/leet folding, Indian spoken-number parsing (`"one lakh"`, `"ten percent"`), and Verhoeff Aadhaar checksum validation (preventing false positives on 12-digit reference IDs). Tier 1 pairs word `(1,2)` and char_wb `(3,5)` TF-IDF with Platt-calibrated `LogisticRegression` (`ECE=0.0051`). Pre-trained weights serialize as SHA-256-verified JSON (`FastTextScorer`), eliminating `sklearn` imports in workers.

## 5. Invariants, Concurrency & Edge Conditions
`tests/invariants/` (31 tests total; `ruff` + `mypy --strict` clean) proves 9 invariants:
1. **Conservation:** `PASS + VIOLATION + NEEDS_REVIEW + DLQ == ingested`.
2. **Determinism:** Byte-identical verdicts across runs and 1 vs. 4 workers.
3. **Idempotency:** Replay leaves SQLite and `audit_chain.jsonl` unchanged.
4. **Fail-Closed:** Crashes, timeouts, empty/corrupt inputs emit `UNVERIFIED`.
5. **Monotonicity:** Injecting a violation never preserves `PASS`.
6. **PII Safety:** Verhoeff Aadhaar/PAN/account/phone redacted across DB, chain, HTML.
7. **Latency Bound:** p99 `< 15 ms` (`1.2–2.9 ms` observed).
8. **Audit Chain:** `verify_audit_chain` detects single-byte tampering.
9. **Verbatim Evidence & Precedence:** Turn spans match redacted transcripts verbatim; `ML=0` never clears Tier 0.

## 6. Empirical Benchmarks & Performance Metrics
Inside pinned `python:3.12-slim` Docker (`--network none`, Linux x86_64, 8 vCPUs, `seed=42`, 100,000 held-out synthetic calls, 10% violations, 5% adversarial, 0.5% malformed):

| Workers | Wall Time | Throughput | p50 / p95 / p99 (ms) |
|---|---|---|---|
| 1 | 72.04s | 1,388.1 calls/s | 0.611 / 0.911 / 1.164 |
| 4 | 41.10s | 2,432.9 calls/s | 0.792 / 1.328 / 1.659 |
| 8 | 29.79s | 3,356.8 calls/s | 1.083 / 1.751 / 2.905 |

- **10x Burst (10k calls):** `2.99s` (`3,342.5 calls/s`).
- **Accuracy (100k):** `PASS=89,547`, `VIOLATION=9,954`, `UNVERIFIED=499`; rate `10.00%` (95% Wilson CI `[9.82%, 10.19%]`); `ECE=0.0051`; CUSUM step-drift delay `0` calls (`batch 10`). *Assumption:* synthetic held-out templates; live ASR requires production calibration.

## 7. Trade-Off Analysis & Scalability Limits
Customer-partitioned `FastTextScorer` achieves `3,356 calls/s` with zero lock contention. At 10x scale (1M calls/day), bottlenecks shift to: (1) Python multiprocessing IPC $\to$ Kafka customer-keyed partitions + Rust/PyO3 workers; (2) single-writer SQLite $\to$ partitioned Postgres/ClickHouse; (3) Tier 2 LLM spend $\to$ uncertainty cascade + response caching.

## 8. AI Assistance Audit Log
**Tools:** Antigravity (Gemini) for scaffolding, test design, and optimization.
**Real Bugs Caught & Fixed:**
1. *Evidence/seq_no mismatch:* `_check_reactive_obligation` initially logged the caller's trigger span alongside the offending agent turn's `seq_no`, caught by `test_invariant_9_verbatim_evidence_and_tier0_precedence`; fixed by aligning span and `seq_no` to the offending agent turn.
2. *IEEE-754 Wilson CI underflow:* `wilson_ci(0, 100)` returned `3.47e-18` instead of `0.0`; fixed with exact boundary clamping.
3. *Spurious TF-IDF correlation:* Neutral `"You should still pay today"` scored `0.898` due to training skew; fixed by balancing neutral payment phrasing in training data.
