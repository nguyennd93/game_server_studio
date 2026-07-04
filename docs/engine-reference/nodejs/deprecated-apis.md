# Deprecated / Avoid — Lookup

> Last verified: `[SET on setup]` · Runtime: Node.js 24 LTS

"Don't use X → Use Y" for this server. Populate with project-specific entries as
you adopt libraries; run `/setup-engine` to seed from the chosen stack.

| Avoid | Use instead | Why |
|-------|-------------|-----|
| `fs.readFileSync` / `crypto.*Sync` in hot paths | async variants | Blocks the event loop (stalls all players) |
| `console.log` per message/tick | structured logger (pino) + rate limit | GC pressure, unstructured, floods logs |
| `Promise.all` over unbounded fan-out | bounded queue / `p-limit` semaphore | Exhausts DB/HTTP connection pools |
| `new Buffer()` | `Buffer.alloc` / `Buffer.from` | Long-deprecated, unsafe |
| Naive read-modify-write on currency | DB transaction / atomic Redis op | Double-spend under concurrency |
| `any` / untyped external input | zod/valibot validated types | Type confusion, injection |
| Custom auth crypto | vetted library (coordinate security-engineer) | Rolling your own crypto is a vuln factory |

> Add library-specific deprecations here as you pin versions (ORM, realtime
> framework, validation lib). Link each to the library changelog.
