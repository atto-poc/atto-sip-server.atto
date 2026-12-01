# atto-sip-server.atto

SIP registration, dialogs, timers and supervised session state for loopback endpoints.

## Proof of concept

Run a local call lifecycle with a retransmitted message and verify state transitions.

## Status

This repository currently documents the proposed scope.

<!-- atto-poc-roadmap-v1 -->
## Implementation roadmap

Proposed work, not verified functionality. Preserve existing evidence and holds.

**First executable demo:** Register synthetic endpoints and complete a local call-state exchange.

### Architecture
- registration store
- dialog state machine
- signaling adapter
- timer service

Use typed operations, explicit state ownership, bounded queues and replaceable I/O adapters.

### Milestones
1. Define state, operations, errors, package entry point and deterministic reference fixture.
2. Implement the components above and compare the demo against the reference.
3. Add applicable concurrency, cancellation, backpressure, resource bounds and negative tests.
4. Add applicable persistence and networking; exercise interruption, duplication and recovery.
5. Check domain invariants through property tests and bounded model checking or SMT where appropriate; record assumptions and counterexamples.
6. Qualify real guest execution and benchmark throughput, p50/p95/p99 latency, peak memory and allocations on pinned workloads.

### Acceptance
- Dialog transitions valid; timeouts release resources.
- Distinguish planned, implemented, executed, host-only, unsupported and NOT_EXECUTED; zero-step CI is not evidence.
- Test applicable Java, Rust, LLVM, Forge, Cranelift, .NET, WASM and JS independently. AOT/zero guest GC are targets where supported; pin source/compiler SHAs and runner receipts.
- Keep reproducible fixtures and report compiler/runtime/library gaps upstream.

Layout: `src/` domain/adapters, `tests/` fixtures, `formal/` models, `bench/` workloads, `docs/` evidence. See [spec](https://github.com/atto-lang/atto-spec) and [POC conformance](https://github.com/atto-poc/atto-poc-conformance).
<!-- /atto-poc-roadmap-v1 -->

<!-- atto-poc-implementation-v2 -->
## Detailed implementation design (proposed)

**Components:** Registration store, dialog actor, transaction timer, maintained SIP codec. Explicit ownership, typed interfaces and bounded queues.

### Algorithm and implementation order
Start with synthetic local registration and call signaling; use explicit dialog state and transaction IDs; virtual timers for expiry/retransmission, no real telephony integration initially.

### Executable acceptance workload
Two simulated endpoints register, initiate and end session, duplicate and reorder events; reject invalid transitions.

### Formal obligations
Dialog state legality, timer expiry and idempotent retransmission. Document bounds, assumptions and counterexamples.

### Benchmark
Dialog setup latency, timer accuracy and memory/session. Pin source/compiler SHAs, workload and executed runner; measure allocations and peak memory.

### Delivery gates
1. Deterministic Atto fixture and negative tests.
2. Actual guest integration and bounded-resource/failure tests.
3. Formal checks and applicable backend parity; report unsupported and NOT_EXECUTED explicitly. AOT and zero-guest-GC require measured evidence.
<!-- /atto-poc-implementation-v2 -->
