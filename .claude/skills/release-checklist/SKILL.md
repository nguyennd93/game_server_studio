---
name: release-checklist
description: "Generates a comprehensive pre-deployment validation checklist covering build verification, infrastructure readiness, rollout plan, and launch readiness."
argument-hint: "[environment: staging|prod|all]"
user-invocable: true
allowed-tools: Read, Glob, Grep, Write
model: sonnet
---

> **Explicit invocation only**: This skill should only run when the user explicitly requests it with `/release-checklist`. Do not auto-invoke based on context matching.

## Phase 1: Parse Arguments

Read the argument for the target environment (`staging`, `prod`, or `all`). If no environment is specified, default to `all`.

---

## Phase 2: Load Project Context

- Read `CLAUDE.md` for project context, version information, and deployment targets.
- Read the current milestone from `production/milestones/` to understand what features and services should be included in this release.

---

## Phase 3: Scan Codebase

Scan for outstanding issues:

- Count `TODO` comments
- Count `FIXME` comments
- Count `HACK` comments
- Note their locations and severity

Check for test results in any test output directories or CI logs if available.

---

## Phase 4: Generate the Release Checklist

```markdown
## Release Checklist: [Version] -- [Environment]
Generated: [Date]

### Codebase Health
- TODO count: [N] ([list top 5 if many])
- FIXME count: [N] ([list all -- these are potential blockers])
- HACK count: [N] ([list all -- these need review])

### Build Verification
- [ ] `npm run build` succeeds cleanly
- [ ] `npm run typecheck` (`tsc --noEmit`) passes with zero errors
- [ ] `npm run lint` passes (zero-warning policy)
- [ ] `npm test` green (all unit + integration suites)
- [ ] Container image builds and starts successfully
- [ ] Build version number / image tag correctly set ([version])
- [ ] Build is reproducible from tagged commit

### Quality Gates
- [ ] Zero S1 (Critical) bugs
- [ ] Zero S2 (Major) bugs -- or documented exceptions with technical-director approval
- [ ] All critical path endpoints/services tested and signed off by QA
- [ ] Performance within budgets:
  - [ ] p99 request latency within budget
  - [ ] Memory usage / GC within budget
  - [ ] Throughput (requests/sec) meets target
  - [ ] No memory leaks under sustained load
- [ ] No regression from previous build
- [ ] Load / soak test passed (sustained traffic over 4+ hours)

### Release Content Complete
- [ ] All TODO/FIXME in shipping code resolved or documented
- [ ] All config values externalized (no hardcoded test/dev values)
- [ ] All feature flags set to intended production values
- [ ] API/service contracts versioned and documented
- [ ] Changelog / patch notes drafted
```

Add environment-specific sections based on the argument:

**For `staging`:**
```markdown
### Environment Requirements: Staging
- [ ] Staging deploy succeeds from the release image
- [ ] Database migrations apply cleanly on a staging DB snapshot
- [ ] Health check and readiness endpoints return healthy
- [ ] Smoke test suite passes against staging
- [ ] Config/secrets resolve correctly from the staging store
- [ ] Backward-compatible with the currently deployed schema (rolling deploy safe)
- [ ] Redis / cache connectivity verified
- [ ] Downstream service integrations reachable from staging
```

**For `prod`:**
```markdown
### Environment Requirements: Production
- [ ] Rollout strategy defined (rolling / blue-green / canary)
- [ ] Database migration plan reviewed (forward + rollback tested)
- [ ] Rollback plan documented and rehearsed (revert to previous image)
- [ ] Auto-scaling / capacity provisioned for expected load
- [ ] Health checks and readiness probes wired into the orchestrator
- [ ] Graceful shutdown / connection draining verified
- [ ] Secrets and prod config verified (no staging values leaking)
- [ ] On-call rotation and alerting confirmed active
```

**Infrastructure and launch sections (all environments):**
```markdown
### Infrastructure / Deployment (AWS)
- [ ] Container image published to the registry and immutable-tagged
- [ ] Infrastructure-as-code changes reviewed and applied
- [ ] Database migrations sequenced and reversible
- [ ] Environment variables / secrets provisioned per environment
- [ ] Load balancer / ingress health checks configured
- [ ] Backup and restore procedure verified for the release
- [ ] Third-party license attributions complete
- [ ] Data retention / privacy compliance verified

### Launch Readiness
- [ ] Monitoring dashboards live and receiving metrics
- [ ] Alerting configured for error rate, latency, and saturation thresholds
- [ ] Log aggregation verified and searchable
- [ ] Day-one patch prepared and tested (if needed)
- [ ] On-call team schedule set for first 72 hours
- [ ] Live-ops / release announcement drafted
- [ ] Support team briefed on known issues and FAQ
- [ ] Rollback plan documented (if critical issues found post-deploy)

### Go / No-Go: [READY / NOT READY]

**Rationale:**
[Summary of readiness assessment. List any blocking items that must be
resolved before deploy. If NOT READY, list the specific items that need
resolution and estimated time to address them.]

**Sign-offs Required:**
- [ ] QA Lead
- [ ] Technical Director
- [ ] Producer
- [ ] Release Manager
```

---

## Phase 5: Save Checklist

Present the checklist to the user with: total checklist items, number of known blockers (FIXME/HACK counts, known bugs).

Ask: "May I write this to `production/releases/release-checklist-[version].md`?"

If yes, write the file, creating the directory if needed.

---

## Phase 6: Next Steps

- Run `/gate-check` for a formal phase gate verdict before proceeding to release.
- Coordinate final sign-offs via `/release-checklist`.
