# Release Checklist: [Version] -- [Service / Environment]

**Release Date**: [Target Date]
**Release Manager**: [Name]
**Status**: [ ] GO / [ ] NO-GO

---

## Build Verification

- [ ] Clean build succeeds on all target environments (staging, production)
- [ ] `tsc --noEmit` passes with zero errors (strict mode); no lint warnings
- [ ] Build version number set correctly: `[version]`
- [ ] Build/image is reproducible from tagged commit: `[commit hash]`
- [ ] Dependency lockfile committed; no unpinned or vulnerable dependencies (audit clean)
- [ ] All config, schema migrations, and seed data included and loading correctly
- [ ] No debug/development features or verbose logging enabled in release build

---

## Quality Gates

### Critical Bugs
- [ ] Zero S1 (Critical) bugs open
- [ ] Zero S2 (Major) bugs -- or documented exceptions below:

| Bug ID | Description | Exception Rationale | Approved By |
| ---- | ---- | ---- | ---- |
| | | | |

### Test Coverage
- [ ] All critical path features tested and signed off
- [ ] Full regression suite passed: [pass rate]%
- [ ] Soak test passed (4+ hours continuous play)
- [ ] Edge case testing complete

### Performance
- [ ] Tick rate held under load: [actual] / [target] ms per tick
- [ ] Request latency within budget: p99 [actual] / [target] ms
- [ ] Throughput target met: [actual] / [target] concurrent sessions (or req/s)
- [ ] Memory usage within budget: [actual] / [budget] MB per instance
- [ ] No memory/handle leaks over extended run (soak test)

---

## Data & Config Complete

- [ ] All balance/config data finalized (no placeholder values)
- [ ] Schema migrations reviewed, reversible, and tested against a prod-like dataset
- [ ] Backward/forward compatibility verified for wire protocol and persisted data
- [ ] API/message contracts documented and versioned
- [ ] Third-party attributions and license notices complete

---

## Deployment & Infrastructure

- [ ] Deploy target and topology documented (regions, shards, instance sizing)
- [ ] Zero-downtime / rolling deploy strategy verified in staging
- [ ] Health checks, readiness/liveness probes, and autoscaling configured
- [ ] Secrets and environment configuration managed (no secrets in the build)
- [ ] Graceful shutdown and connection draining verified
- [ ] Reconnection, session resume, and network-loss handling tested
- [ ] Database backups and restore procedure verified
- [ ] Rate limiting and abuse protection enabled

---

## Rollout & Observability

- [ ] Metrics, structured logs, and tracing verified end-to-end
- [ ] Alerting thresholds set for latency, error rate, and saturation
- [ ] Feature flags / staged rollout plan configured
- [ ] Legal: Privacy Policy and Terms of Service current
- [ ] Data retention and privacy compliance reviewed

---

## Launch Readiness

- [ ] Analytics/telemetry verified and receiving data
- [ ] Crash reporting configured: [service name]
- [ ] Day-one patch prepared (if needed)
- [ ] On-call team schedule set for first 72 hours
- [ ] Community announcements drafted
- [ ] Press/influencer keys prepared
- [ ] Support team briefed on known issues
- [ ] Rollback plan documented and tested

---

## Sign-offs

| Role | Name | Status | Date |
| ---- | ---- | ---- | ---- |
| QA Lead | | [ ] Approved | |
| Technical Director | | [ ] Approved | |
| Producer | | [ ] Approved | |
| DevOps Engineer | | [ ] Approved | |

---

## Final Decision

**GO / NO-GO**: ____________

**Rationale**: [Summary of readiness. If NO-GO, list specific blocking items and estimated time to resolve.]

**Notes**: [Any additional context, known risks accepted, or conditions on the release.]
