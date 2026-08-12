# reorgsafe

**Streaming data engineer & architect.** I build data systems that stay correct under failure —
exactly-once, reorg-safe, and continuously reconciled against an independent source of truth.

I care about one thing more than throughput: **not silently losing or corrupting data.** Most
pipelines look fine until the day they quietly don't. My work is about making the failure modes
visible, provable, and recoverable.

---

## What I do

I design and build **real-time data platforms** — streaming ingestion, stateful processing,
warehouse modeling, and the data-quality layer that proves the numbers are right. Lately I apply
the same exchange-grade reliability engineering to **on-chain / web3 data**: DEX and perp
indexers that survive chain reorgs, dedupe exactly-once, and reconcile against the chain itself.

My strength is **architecture**: choosing the right shape for a system under real constraints —
latency, scale, cost, correctness — and making the reliability guarantees explicit in code, tests,
and dashboards rather than hoping for them.

## How I work

- **Correctness over cleverness.** Every reliability guarantee (idempotency, finality handling,
  reconciliation, completeness) is visible in code, tests, and a health dashboard — not folklore.
- **Independent verification.** I never reconcile a pipeline against itself; there is always a
  second, independent derivation of every headline number.
- **AI-assisted, architecture-led.** I don't hand-write boilerplate — I design systems and drive
  implementation through AI agents, then review and verify against real engines and real data.
  (This is how the projects below were built.)

## Experience

I came into data engineering from **analytics**, and grew into **streaming architecture at scale**.
Over that path I've owned the full lifecycle: ingestion, real-time processing, warehouse modeling,
data quality, DataOps and MLOps — on **high-load, distributed systems processing hundreds of
millions of events per hour**.

Positioning: **Staff-level streaming data engineer & architect.** I lead on architecture and
reliability, not on hand-written code.

## Architectures I've built

### Production Kappa streaming platform (at scale)
A **six-layer Kappa architecture** on ClickHouse + Kafka + Flink, processing **hundreds of millions
of events per hour**:

1. **Raw ingestion** — Kafka-engine tables landing the live event stream.
2. **Staging** — typed, cleaned, deduplicated normalization.
3. **Entities** — canonical business entities.
4. **Processing** — real-time streaming aggregates, with batch aggregates derived by **replay from
   the same stream** (true Kappa, not Lambda), plus buffering.
5. **Serving** — query-facing marts.
6. **Reference** — versioned static dictionaries / dimensions.

Selected work on it:
- **Migrated a single-node warehouse to a sharded, replicated cluster** with **zero-downtime
  cutover** via a strangler-fig bridge (proxy + materialized views over the old contour; consumers
  moved across gradually).
- **Exactly-once on replay** under at-least-once Kafka delivery — version-stamped
  `ReplacingMergeTree` so re-reading a topic never duplicates. (Where most senior-titled engineers
  quietly get it wrong.)
- **Storage tuned by data shape, not habit** — per-column codecs (DoubleDelta / Delta / T64 /
  LowCardinality) and TTL tiering (hot layers in hours, entities in months).
- **Engine chosen by write semantics** — additive Summing rollups (averages recompose at any
  grain), Coalescing for a wide, sparsely-written state table.
- **Reverse-engineered an undocumented event taxonomy** (dozens of action codes across five source
  systems) into a **canonical lifecycle model** that everything downstream depends on — latencies,
  ML features, serving marts.
- **Owns reliability end-to-end** — diagnosed and fixed silent-failure incidents (consumer
  death-spirals under disk pressure, part-count explosions) and repeatedly told a real trend from a
  false alarm.

### reorgsafe — reorg-safe Solana + Ethereum DEX indexer *(public)*
A real-time DEX indexer (Orca Whirlpools on Solana, Uniswap v3 on Ethereum) that optimizes for
**correctness over speed**: reorg-safe, exactly-once, with continuous reconciliation against an
independent RPC. Redpanda → Flink (stateful: dedup, finality upgrade, reorg rollback, windowed
reconciliation, exactly-once via keyed checkpointed state) → ClickHouse → dbt → Grafana. Two chains
on one chain-agnostic spine; each chain reconciled only against its own independent source.
→ `github.com/reorgsafe/reorgsafe`

### perpwatch — independent-verification perp data platform *(public, in progress)*
A perpetual-futures data platform (Hyperliquid) that **independently recomputes** the numbers the
protocol publishes — mark price, funding rate, open interest — from more primitive inputs, and
alerts on any divergence. The reconciliation *is* the product.
→ `github.com/reorgsafe/perpwatch`

## Stack

**Core:** ClickHouse · Kafka / Redpanda · Apache Flink · Airflow · dbt · Python
**Patterns:** Kappa / streaming · exactly-once · CDC · data quality & contracts · DataOps · MLOps ·
reorg/finality handling · reconciliation
**Web3 data:** Solana (Yellowstone gRPC, Anchor/IDL) · Ethereum / EVM (ABI, Uniswap v3) ·
on-chain indexing · DEX & perps

## Contact

- **Email:** reorgsafe@proton.me
- **X:** ⟨coming soon⟩
- Available for **independent contract / freelance** work — remote, **UTC+7** (covers APAC and
  EMEA mornings). Reach out by email.
