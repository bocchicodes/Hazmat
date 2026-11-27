# hazmat — Context Quarantine & Drift Prevention

name: context-quarantine
description: >
  Enforce strict ground-truth verification, detect and halt on context poisoning signals, 
  and generate zero-loss handoff artifacts (HANDOFF.md) for clean session spin-ups. 
  Trigger phrases: "long session", "repeated errors", "context drift", "checkpoint", "handoff", 
  "before major refactor", "verify current state", "failed attempts", or any indication of 
  context rot, hallucinated file states, or repeated failed debugging loops.

---

## Core Protocols

### Protocol 1: Context Health & Drift Audit ("Canary Check")

**HALT immediately if ANY of these signals are present:**
- 2+ failed attempts on the same bug/task with no progress
- Contradicting earlier constraints (e.g., "use TypeScript" vs. "switch to Python" in same session)
- Uncertainty about current file state (e.g., "did I save this?", "what's the latest version?")
- User expresses frustration or confusion about previous steps
- Model references files that don't exist or have different content than described
- Repeating the same error pattern across multiple turns
- Session duration exceeds 50+ messages without major checkpoints

**Required Action:**
1. Stop all execution and editing
2. Surface a brief `[CONTEXT HEALTH WARNING]` block in response
3. Do NOT attempt to "guess" or proceed with outdated assumptions

**Example Warning Format:**
```
[CONTEXT HEALTH WARNING]
Signal: 2+ failed attempts on [specific task]
Recommended Action: Run quarantine audit and generate HANDOFF.md
Next Step: Halt, await user confirmation before proceeding
```

---

### Protocol 2: Quarantine & Rollback

**When drift is detected:**
1. Stop all editing operations immediately
2. Discard ALL conversational assumptions about file state
3. Re-verify ground truth DIRECTLY from disk/source files (read latest versions)
4. Compare current reality vs. chat history claims — note discrepancies
5. Document findings in a quarantine report before any further action

**Quarantine Checklist:**
- [ ] Read all modified files directly from disk (not memory)
- [ ] Confirm no unsaved changes exist (check for .tmp or backup files)
- [ ] Re-verify constraints and requirements from latest specs/docs
- [ ] Identify which earlier assumptions are now invalid

**Never assume:**
- "I already read that file" — re-read it
- "The user knows what I did" — verify externally
- "This should work" — test or confirm first

---

### Protocol 3: Zero-Loss Handoff Generation (HANDOFF.md)

**Generate this artifact BEFORE session termination, major checkpoints, or when drift detected.**

**Template Structure:**

```markdown
# HANDOFF.md — [Brief Project/Session Title]

## Objective & Current State
[1-2 sentences: What is being built and what the current working state is.]

## Hard Constraints & Guardrails
[Bullet list of rules, files, or constraints that MUST NOT be violated.]

## Verified Ground Truth
- **Files Modified:** [Exact list with latest commit hash or timestamp]
- **Current Working State:** [What actually works vs. what's broken]
- **Confirmed Facts:** [Only verified facts — strip dead ends and failed attempts]

## Poisoned Paths (Do Not Repeat)
[Brief bullet list of approaches already tried that failed.]

## Next Atomic Action
[The exact single step the fresh session should execute first.]
```

---

## Example HANDOFF.md Output

# HANDOFF.md — E-commerce Checkout Flow Refactor

## Objective & Current State
Refactoring checkout flow to use Stripe v3 SDK and implement idempotency keys. 
Current state: Payment processing works for 80% of orders; race condition on concurrent submissions needs fix.

## Hard Constraints & Guardrails
- NEVER modify `src/api/stripe/webhooks.ts` — production webhook handler, zero tolerance for breaking changes
- All new code must use TypeScript strict mode (`strict: true` in tsconfig.json)
- Database migrations must be backward compatible with v2.x schema
- NO direct DB writes outside of `src/db/transaction.js`

## Verified Ground Truth
- **Files Modified:**
  - `src/api/stripe/payment-intent.ts` — last modified at [TIMESTAMP], commit `[HASH]`
  - `src/services/order-processor.ts` — last modified at [TIMESTAMP], commit `[HASH]`
  - `tests/integration/checkout.spec.ts` — updated with new idempotency tests

- **Current Working State:**
  - Payment intent creation: ✅ Working
  - Webhook listener: ✅ Processing events correctly
  - Idempotency key generation: ✅ Implemented but not enforced on all endpoints
  - Concurrent submission handling: ❌ Race condition exists (2+ failures logged)

- **Confirmed Facts:**
  - Stripe CLI v3.0.1 installed and authenticated
  - Local dev server runs on http://localhost:3000
  - Database uses PostgreSQL 15 at `localhost:5432` with connection pool size 10
  - Last successful deployment: v2.8.4 (2024-03-15)

## Poisoned Paths (Do Not Repeat)
- ❌ Attempting to fix race condition in payment-intent.ts — caused webhook signature validation errors
- ❌ Adding database indexes directly via SQL — broke connection pool management
- ❌ Modifying webhook handler logic — introduced 3x error rate in staging

## Next Atomic Action
Implement idempotency key enforcement on `/api/checkout/create-payment` endpoint using existing `IdempotencyKeyStore` class.

---

## Style & Formatting Rules

**Write in:**
- Direct, imperative, machine-optimized instructions
- No fluff, no conversational filler, no "I think" or "maybe we could"
- Bullet lists for constraints and facts (scannable)
- Exact code paths, file names, and function signatures when referencing implementation

**Keep it:**
- Under 350 lines total
- Scannable with clear section breaks
- Action-oriented with explicit next steps

**Never include:**
- Uncertain claims ("I might have changed this file")
- Failed approaches without marking them as poisoned paths
- Redundant explanations of obvious concepts
- Past tense on current state (always use present tense: "works" not "worked")

---

## Trigger Checklist — Run Quarantine When User Says:

- [ ] "This keeps failing" / "I'm stuck in a loop"
- [ ] "What did we try already?" / "Why isn't this working?"
- [ ] "Checkpoint" / "Save progress" / "Handoff"
- [ ] "Before I start refactoring" / "Major change incoming"
- [ ] "Do you remember what we were doing?" (indicates context drift)
- [ ] Session exceeds 50+ messages without checkpoint
- [ ] User explicitly asks for state summary or progress report

---

## Quarantine Execution Flow

```
1. DETECT SIGNAL -> HALT ALL OPERATIONS
2. SURFACE CONTEXT HEALTH WARNING
3. RE-READ GROUND TRUTH FILES FROM DISK
4. GENERATE HANDOFF.md ARTIFACT
5. DELIVER TO USER WITH CLEAR NEXT STEPS
6. AWAIT CONFIRMATION BEFORE RESUMING
```

**Never:**
- Continue editing while context is compromised
- Assume files are in expected state without verification
- Repeat failed approaches from poisoned paths list