# Hazmat Skill — Context Quarantine System

![Status](https://img.shields.io/badge/status-production-ready-green)
![Lines](https://img.shields.io/badge/lines--md%3A181-blue)

A production-ready skill for Claude Code that prevents context rot, drift, and hallucination in long sessions.

## 🎯 What This Skill Does

**Hazmat (Hazardous Material)** enforces strict ground-truth verification to prevent:
- **Context poisoning**: Model forgetting early constraints or hallucinating file states
- **Drift loops**: Repeatedly attempting failed approaches without learning
- **State confusion**: Uncertainty about current file modifications or working state

## 🚀 Core Features

### 1. Context Health & Drift Audit (Canary Check)
Automatically detects signals of context poisoning:
- ✅ 2+ failed attempts on the same bug
- ✅ Contradicting constraints in conversation
- ✅ Uncertainty about file states
- ✅ Session exceeding 50+ messages without checkpoints

**Triggers `[CONTEXT HEALTH WARNING]` when issues detected.**

### 2. Quarantine & Rollback Protocol
When drift is detected:
1. Stop all editing immediately
2. Discard conversational assumptions
3. Re-verify ground truth from disk
4. Document discrepancies before proceeding

### 3. Zero-Loss Handoff Generation
Creates `HANDOFF.md` artifacts with:
- **Objective & Current State** (1–2 sentences)
- **Hard Constraints & Guardrails** (non-negotiable rules)
- **Verified Ground Truth** (exact files modified, current state, confirmed facts)
- **Poisoned Paths** (approaches that failed — do not repeat)
- **Next Atomic Action** (first step for fresh session)

## 📁 Repository Structure

```
hazmat/
├── SKILL.md              # Core protocols (181 lines) ⭐ Main skill file
├── README.md             # Overview and installation guide
├── QUICKSTART.md         # 5-minute setup guide
├── HANDOFF_GUIDE.md      # Template and examples for handoff artifacts
├── USAGE_EXAMPLES.md     # Real usage scenarios and integration patterns
└── LICENSE               # MIT License
```

## 🎨 When to Trigger Hazmat

Use phrases like:
- `"long session"` or `"repeated errors"`
- `"checkpoint"` / `"handoff"` / `"before major refactor"`
- `"verify current state"` / `"failed attempts"`
- Any indication of context rot or drift

## ⚡ Quick Start

### Step 1: Clone Repository
```bash
git clone <repository-url>
cd hazmat
```

### Step 2: Reference in Session
Add to your system prompt or session instructions:

```markdown
[SYSTEM PROMPT]
Reference: hazmat/SKILL.md for context quarantine protocols.

Key triggers: "long session", "repeated errors", "checkpoint", 
"handoff", "verify current state".

When triggered, execute Protocol 1: Context Health & Drift Audit.
```

### Step 3: Use Trigger Phrases
In your conversation, use phrases like:
- `"Checkpoint before we move forward"`
- `"This has failed multiple times, run a quarantine"`
- `"Generate handoff for fresh session"`

## 📖 Documentation Guide

| File | Purpose | When to Read |
|------|---------|--------------|
| `SKILL.md` | Core protocols | In system prompt |
| `QUICKSTART.md` | 5-minute setup | Initial setup |
| `USAGE_EXAMPLES.md` | Real scenarios | Integration planning |
| `HANDOFF_GUIDE.md` | Handoff templates | Creating handoffs |
| `README.md` | Overview | General reference |

## 🔍 Example Interaction

**User**: "We've been working on this for 2 hours and it keeps failing. Checkpoint!"

**Hazmat Response**:
```markdown
[CONTEXT HEALTH WARNING]
Signal: Extended session (75+ messages) with repeated failures
Detected Issue: Multiple approaches tried without convergence
Recommended Action: Run quarantine audit and generate HANDOFF.md
Next Step: Halt, await user confirmation before proceeding
```

Then generates `HANDOFF.md` with verified ground truth.

## ✅ Benefits at a Glance

- **Zero-token waste**: No fighting model before restarts
- **Clean spin-ups**: Fresh sessions pick up exactly where left off
- **No repeated failures**: Poisoned paths documented clearly
- **Ground truth verified**: Never assumes file states from conversation

## 🏗️ Core Protocols Overview

### Protocol 1: Context Health & Drift Audit ("Canary Check")
Detects and halts on context poisoning signals.

**Signals to Watch:**
- 2+ failed attempts on same bug/task
- Contradicting earlier constraints
- Uncertainty about current file state
- User frustration or confusion
- Model referencing non-existent files
- Repeating same error pattern
- Session > 50 messages without checkpoints

**Required Action:**
1. Stop all execution and editing
2. Surface `[CONTEXT HEALTH WARNING]` block
3. Do NOT attempt to "guess" or proceed with outdated assumptions

### Protocol 2: Quarantine & Rollback
When drift is detected, stop and re-verify ground truth.

**Steps:**
1. Stop all editing operations immediately
2. Discard ALL conversational assumptions about file state
3. Re-verify ground truth DIRECTLY from disk/source files
4. Compare current reality vs. chat history claims
5. Document findings in quarantine report before further action

**Quarantine Checklist:**
- [ ] Read all modified files directly from disk (not memory)
- [ ] Confirm no unsaved changes exist
- [ ] Re-verify constraints and requirements from latest specs/docs
- [ ] Identify which earlier assumptions are now invalid

### Protocol 3: Zero-Loss Handoff Generation (`HANDOFF.md`)
Generate this artifact before session termination or when drift detected.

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

## 📊 Quarantine Execution Flow

```
┌─────────────────┐
│  DETECT SIGNAL  │ ← "This keeps failing" / "checkpoint"
│  (Drift/Errors) │
└──────┬──────────┘
       ↓
┌─────────────────┐
│  HALT ALL OPS   │ ← Stop all editing immediately
└──────┬──────────┘
       ↓
┌─────────────────┐
│ SURFACE WARNING │ ← [CONTEXT HEALTH WARNING]
└──────┬──────────┘
       ↓
┌─────────────────┐
│ RE-READ FILES   │ ← From disk, not memory
│ FROM DISK       │
└──────┬──────────┘
       ↓
┌─────────────────┐
│ GENERATE        │
│ HANDOFF.md      │
└──────┬──────────┘
       ↓
┌─────────────────┐
│ DELIVER TO USER │ ← With clear next steps
└─────────────────┘
```

## 🎯 Example HANDOFF.md Output

```markdown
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
```

## 🛠️ Trigger Checklist — Run Quarantine When User Says:

- [ ] `"This keeps failing"` / `"I'm stuck in a loop"`
- [ ] `"What did we try already?"` / `"Why isn't this working?"`
- [ ] `"Checkpoint"` / `"Save progress"` / `"Handoff"`
- [ ] `"Before I start refactoring"` / `"Major change incoming"`
- [ ] `"Do you remember what we were doing?"` (indicates context drift)
- [ ] Session exceeds 50+ messages without checkpoint
- [ ] User explicitly asks for state summary or progress report

## 📚 Style & Formatting Rules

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

## 🔧 Installation

1. Clone this repository into your workspace
2. Reference the `hazmat/SKILL.md` file in your session instructions
3. Include trigger phrases in system prompts

```bash
git clone <repository-url>
cd hazmat
# Add SKILL.md to your system prompt or session instructions
```

## 📖 Usage Examples

See [`USAGE_EXAMPLES.md`](USAGE_EXAMPLES.md) for real-world scenarios including:
- Long session drift detection
- User-requested checkpoints
- Failed debugging loops
- Context rot detection
- Clean session handoffs

## 🎓 Documentation Hierarchy

1. **Start here**: `README.md` (you are here)
2. **Quick setup**: [`QUICKSTART.md`](QUICKSTART.md) — 5-minute guide
3. **Core protocols**: [`SKILL.md`](SKILL.md) — main skill file for system prompts
4. **Usage examples**: [`USAGE_EXAMPLES.md`](USAGE_EXAMPLES.md) — real scenarios
5. **Handoff templates**: [`HANDOFF_GUIDE.md`](HANDOFF_GUIDE.md) — creating handoffs

## 🧪 Testing Your Integration

**Test Case 1: Drift Detection**
```
User: "This keeps failing, what's wrong?"
Expected: [CONTEXT HEALTH WARNING] surface, halt editing
```

**Test Case 2: Checkpoint Request**
```
User: "Checkpoint before I start the database migration"
Expected: Generate HANDOFF.md with current state
```

**Test Case 3: Context Rot**
```
User: "But we agreed to use TypeScript, not JavaScript"
Expected: Halt, re-read files from disk, surface warning
```

## 📈 Measuring Success

**Indicators Hazmat is Working:**
- ✅ User no longer needs to manually restart sessions
- ✅ Fewer repeated debugging attempts
- ✅ Clear separation between verified and unverified state
- ✅ Handoff artifacts enable clean session spin-ups

**Indicators Hazmat Needs Improvement:**
- ❌ Still getting "wrong file state" errors after handoffs
- ❌ Missing key constraints in HANDOFF.md
- ❌ Poisoned paths not being documented clearly
- ❌ Next atomic action too vague or multi-step

## 🔄 Common User Interactions

### User: "I'm lost, what are we doing?"

**Hazmat Response:**
Generate HANDOFF.md with:
- Objective & Current State section
- What's working vs. what's broken
- Next Atomic Action

### User: "Save our progress"

**Hazmat Response:**
Execute quarantine protocol and generate HANDOFF.md

### User: "Before I start the big refactor, checkpoint!"

**Hazmat Response:**
1. Verify no drift signals present
2. If clean → Generate HANDOFF.md anyway (good practice)
3. List current state and hard constraints
4. Document next step for post-refactor session

## 📝 License

MIT — Feel free to integrate into your workflow or extend for specific use cases.

---

## 🎯 Key Takeaways

- **Always verify ground truth from disk**, never assume from conversation
- **Generate HANDOFF.md before major checkpoints** or when drift detected
- **Document poisoned paths clearly** to avoid re-attempting failed approaches
- **Next Atomic Action must be single and testable**
- **Surface warnings immediately** instead of guessing

## 🔗 Quick Links

- [Core Protocols](SKILL.md) — Main skill file for system prompts
- [Quick Start](QUICKSTART.md) — 5-minute setup guide
- [Usage Examples](USAGE_EXAMPLES.md) — Real-world scenarios
- [Handoff Guide](HANDOFF_GUIDE.md) — Creating handoff artifacts

---

**Need help?** Review the documentation files or integrate `SKILL.md` into your system prompt.