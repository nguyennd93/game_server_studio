---
name: launch-checklist
description: "Complete launch readiness validation covering every department: code, services, infrastructure, deployment, security, observability, live-ops, and go/no-go sign-offs."
argument-hint: "[launch-date or 'dry-run']"
user-invocable: true
allowed-tools: Read, Glob, Grep, Write
model: sonnet
---

> **Explicit invocation only**: This skill should only run when the user explicitly requests it with `/launch-checklist`. Do not auto-invoke based on context matching.

## Phase 1: Parse Arguments

Read the argument for the launch date or `dry-run` mode. Dry-run mode generates the checklist without creating sign-off entries or writing files.

---

## Phase 2: Gather Project Context

- Read `CLAUDE.md` for tech stack, deployment targets, and team structure
- Read the latest milestone in `production/milestones/`
- Read any existing release checklist in `production/releases/`
- Read the content calendar in `design/live-ops/content-calendar.md` if it exists

---

## Phase 3: Scan Codebase Health

- Count `TODO`, `FIXME`, `HACK` comments and their locations
- Check for any `console.log` or debug output left in production code
- Check for placeholder / stub code (search for `placeholder`, `temp_`, `WIP_`)
- Check for hardcoded test/dev values (localhost, test credentials, debug flags)

---

## Phase 4: Generate the Launch Checklist

```markdown
# Launch Checklist: [Game Title]
Target Launch: [Date or DRY RUN]
Generated: [Date]

---

## 1. Code Readiness

### Build Health
- [ ] `npm run build` succeeds cleanly
- [ ] `npm run typecheck` (`tsc --noEmit`) passes with zero errors
- [ ] `npm run lint` passes with zero warnings
- [ ] All unit tests passing (`npm test`)
- [ ] All integration tests passing
- [ ] Performance benchmarks within targets (p99 latency, throughput)
- [ ] No memory leaks (verified via extended soak test)
- [ ] Container image builds within size limits
- [ ] Build version / image tag correctly set and tagged in source control

### Code Quality
- [ ] TODO count: [N] (zero required for launch, or documented exceptions)
- [ ] FIXME count: [N] (zero required)
- [ ] HACK count: [N] (each must have documented justification)
- [ ] No debug output in production code
- [ ] No hardcoded dev/test values
- [ ] All feature flags set to production values
- [ ] Error handling covers all critical paths
- [ ] Structured logging and error reporting integrated and verified

### Security
- [ ] No exposed API keys or credentials in source
- [ ] Data at rest encrypted (DB, backups)
- [ ] Network communication secured (TLS)
- [ ] Authentication and authorization enforced on all endpoints
- [ ] Input validation / schema validation on all API endpoints
- [ ] Rate limiting active on public-facing endpoints
- [ ] Privacy / data-protection compliance verified

---

## 2. Service Readiness

### Data and Persistence
- [ ] Database schema finalized and migrations reviewed
- [ ] Migrations apply cleanly forward and roll back cleanly
- [ ] Seed / reference data loaded and verified
- [ ] Redis / cache keys and TTLs configured correctly
- [ ] No missing or broken data references
- [ ] Backup and restore procedure verified

### Configuration
- [ ] All config externalized (no hardcoded environment values)
- [ ] Secrets provisioned per environment from the secret store
- [ ] Feature flags and rollout config set to launch values
- [ ] API / service contracts versioned and documented
- [ ] Environment parity verified (staging matches prod topology)

### Service Content
- [ ] All API endpoints implemented and contract-tested
- [ ] Balance / economy config data loaded and validated
- [ ] Background jobs / schedulers configured and verified
- [ ] Idempotency and retry behavior verified on write paths
- [ ] Graceful shutdown / connection draining implemented

---

## 3. Quality Assurance

### Testing
- [ ] Full regression test suite passed
- [ ] Zero S1 (Critical) bugs open
- [ ] Zero S2 (Major) bugs open (or documented exceptions)
- [ ] Soak test passed (8+ hours sustained traffic)
- [ ] Load / stress test passed at expected peak concurrency
- [ ] All critical service paths tested end-to-end
- [ ] Edge cases tested (DB failover, cache miss, downstream timeout)

### Deployment Validation
- [ ] Staging deploy from the release image verified
- [ ] Rolling / blue-green / canary rollout rehearsed
- [ ] Health check and readiness probes verified
- [ ] Rollback to previous image verified
- [ ] Backward-compatible with currently deployed schema (safe rolling deploy)

### Performance
- [ ] p99 request latency within budget
- [ ] Throughput (requests/sec) meets target under load
- [ ] Memory usage / GC within budget under sustained load
- [ ] Connections-per-process within target
- [ ] No latency spikes during critical operations

---

## 4. Interfaces and Compliance

### API / Service Surface
- [ ] API reference / OpenAPI or gRPC schema published and accurate
- [ ] Versioning and deprecation policy documented
- [ ] Client integration contract verified
- [ ] Error response formats consistent and documented
- [ ] Rate limits and quotas documented for consumers

### Legal
- [ ] Terms of service / EULA finalized and approved by legal
- [ ] Privacy policy published and linked
- [ ] Third-party license attributions complete
- [ ] Data processing agreements verified
- [ ] GDPR/CCPA compliance verified (data collection, consent, deletion)

---

## 5. Infrastructure

### Servers and Deployment (AWS)
- [ ] Production infrastructure provisioned and load-tested
- [ ] Auto-scaling configured and tested
- [ ] Database backups configured and restore-tested
- [ ] CDN / edge caching configured (if applicable)
- [ ] DDoS protection and WAF active
- [ ] Monitoring and alerting configured

### Analytics and Monitoring
- [ ] Analytics / telemetry pipeline verified and receiving data
- [ ] Error reporting active and dashboard accessible
- [ ] Server monitoring dashboards live
- [ ] Key metrics tracked: error rate, p99 latency, saturation, active sessions
- [ ] Alerts configured for critical thresholds

---

## 6. Live-Ops and Communication

### Operational Readiness
- [ ] Runbooks published for common incidents
- [ ] Support / ticketing workflow active
- [ ] FAQ and known issues page prepared
- [ ] Status page configured (if applicable)

### Release Communication
- [ ] Release announcement drafted (via game-designer / devops-engineer)
- [ ] Stakeholder notification scheduled
- [ ] Launch update / dev note drafted
- [ ] Patch notes for launch version published

---

## 7. Operations

### Team Readiness
- [ ] On-call schedule set for first 72 hours post-launch
- [ ] Incident response playbook reviewed by team
- [ ] Rollback plan documented and tested
- [ ] Hotfix pipeline tested (can ship emergency fix within 4 hours)
- [ ] Communication plan for launch issues (who posts, where, how fast)

### Day-One Plan
- [ ] Day-one patch prepared (if needed)
- [ ] Go-live / cutover procedure documented
- [ ] Launch monitoring dashboard bookmarked by all leads
- [ ] War room/channel established for launch day

---

## Go / No-Go Decision

**Overall Status**: [READY / NOT READY / CONDITIONAL]

### Blocking Items
[List any items that must be resolved before launch]

### Conditional Items
[List items that have documented workarounds or accepted risk]

### Sign-Offs Required
- [ ] Game Designer — Feature and experience quality
- [ ] Technical Director — Technical health and stability
- [ ] QA Lead — Quality and test coverage
- [ ] Producer — Schedule and overall readiness
- [ ] Release Manager — Build and deployment readiness
```

---

## Phase 5: Save Checklist

Present the completed checklist and summary to the user (total items, blocking items count, conditional items count, departments with incomplete sections).

If not in dry-run mode, ask: "May I write this to `production/releases/launch-checklist-[date].md`?"

If yes, write the file, creating directories as needed.

---

## Phase 6: Next Steps

- Run `/gate-check` to get a formal PASS/CONCERNS/FAIL verdict before launch.
- Coordinate sign-offs via `/team-release`.
