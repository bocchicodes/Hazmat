# Handoff Guide for Hazmat Skill

This document explains how to create HANDOFF.md artifacts using the hazmat skill protocols.

## When to Generate a Handoff

Generate a HANDOFF.md file when:
- Session exceeds 50+ messages without checkpoint
- User requests "checkpoint" or "handoff"
- Multiple failed attempts on same task
- Major refactor or breaking change incoming
- Context drift detected (contradicting constraints)

## Quick Reference Template

```markdown
# HANDOFF.md — [Project/Session Title]

## Objective & Current State
[1-2 sentences describing what is being built and current working state]

## Hard Constraints & Guardrails
- [Constraint 1 that MUST NOT be violated]
- [Constraint 2 - critical file or rule]
- [Additional guardrails as needed]

## Verified Ground Truth
- **Files Modified:** 
  - `path/to/file.ts` — last modified at [TIMESTAMP], commit `[HASH]`
  - [Continue list with exact paths]

- **Current Working State:**
  - Feature A: ✅ Working (brief description)
  - Feature B: ❌ Broken (what's failing + error message)

- **Confirmed Facts:**
  - Environment: [Docker/Local/Cloud]
  - Database: [Type, version, connection string format]
  - Dependencies: [Key versions or critical packages]
  - Last deployment: [Version and date]

## Poisoned Paths (Do Not Repeat)
- ❌ Approach A — failed because [specific reason]
- ❌ Approach B — caused [specific side effect or error]

## Next Atomic Action
[Exact single step the fresh session should execute first, e.g., "Run `npm test` to verify current state before proceeding"]
```

## Example: Real Production Handoff

# HANDOFF.md — API Gateway Rate Limiting Implementation

## Objective & Current State
Implementing rate limiting middleware for all API endpoints using Redis-backed sliding window algorithm. 
Current state: Middleware installed but not active; base configuration in place at 80% of endpoints.

## Hard Constraints & Guardrails
- NEVER modify `src/middleware/auth.ts` — authentication logic is production-critical
- Rate limit headers MUST follow RFC 6585 (X-RateLimit-Limit, X-RateLimit-Remaining)
- Redis connection must use SSL with certificate at `/etc/ssl/certs/ca-certificates.crt`
- NO direct database queries in middleware layer — must use `src/db/redis.js` exclusively

## Verified Ground Truth
- **Files Modified:**
  - `src/middleware/rate-limiter.ts` — last modified at 2024-11-27T10:30:00Z, commit `a3f9b2c1`
  - `src/config/rate-limit-config.json` — last modified at 2024-11-27T10:25:00Z, commit `d8e7f6g5`
  - `tests/integration/rate-limit.spec.ts` — updated with new throttle tests

- **Current Working State:**
  - Redis connection: ✅ Established (latency < 10ms)
  - Sliding window algorithm: ✅ Implemented correctly in unit tests
  - Middleware registration: ✅ Active on routes `/api/v2/*` only
  - Header injection: ✅ Working for successful requests

- **Confirmed Facts:**
  - Redis version: 7.2.3 running on `redis.internal:6379`
  - API gateway version: v1.4.2 (last deployed 2024-11-25)
  - Load balancer: AWS ALB with health check path `/health`
  - Rate limit window: 60 seconds, default limit 100 requests/minute

## Poisoned Paths (Do Not Repeat)
- ❌ Implementing fixed-window counters — allowed burst attacks (1.5x normal traffic slipped through)
- ❌ Storing rate limit data in local memory — caused inconsistency across server instances
- ❌ Modifying auth middleware — broke SSO login flow for 30 minutes during testing

## Next Atomic Action
Register rate limiting middleware on remaining `/api/v2/user/*` endpoints using existing `RateLimiter` class and config from `src/config/rate-limit-config.json`.

---

## Checklist Before Publishing Handoff

- [ ] All file paths are exact and current (verified from disk, not memory)
- [ ] No failed approaches or dead ends in "Verified Ground Truth" section
- [ ] Each constraint is specific and actionable
- [ ] Next Atomic Action is a single, testable step
- [ ] Timestamps and commit hashes are included where applicable

## Best Practices

1. **Be specific**: Use exact file paths, function names, and error messages
2. **Strip uncertainty**: Remove "I think" or "might have" — only state verified facts
3. **Mark failures clearly**: Use ❌ emoji and brief reason for each poisoned path
4. **One atomic action**: Next step must be executable in a single command/function call
5. **Include context**: Environment details, dependencies, and deployment info

## Common Mistakes to Avoid

❌ "Continue working on the API" — too vague
✅ "Run `npm run build` to verify TypeScript compilation before proceeding"

❌ "Fix the database connection" — what's wrong?
✅ "Update `src/db/pool.ts` line 42 to use SSL mode with provided CA certificate"

❌ List all files in project — only list modified/relevant files
✅ List exact paths of files changed in current session