# Usage Examples for Hazmat Skill

## Example 1: Long Session Drift Detection

**User Context:**
- Session duration: 75+ messages
- Multiple failed attempts on payment processing bug
- User says: "This keeps failing, what's wrong?"

**Expected Hazmat Response:**

```
[CONTEXT HEALTH WARNING]
Signal: 2+ failed attempts on payment processing race condition
Detected Drift: Earlier conversation specified using optimistic locking, but recent attempts tried pessimistic locking
Recommended Action: Run quarantine audit and generate HANDOFF.md
Next Step: Halt, await user confirmation before proceeding
```

**Why This Works:**
- Immediately surfaces the issue instead of guessing
- Identifies specific contradiction (optimistic vs pessimistic locking)
- Provides clear next steps for user

---

## Example 2: User Requests Checkpoint

**User Context:**
- Mid-refactor session
- User says: "Checkpoint before I start the database migration"

**Hazmat Action:**
1. Surface warning if drift detected
2. Re-read modified files from disk
3. Generate HANDOFF.md with current state
4. Deliver to user with clear next steps

---

## Example 3: Failed Debugging Loop

**User Context:**
- Session: 60+ messages
- Same error repeated 5 times across different approaches
- User says: "Why isn't this working?"

**Hazmat Response:**

```
[CONTEXT HEALTH WARNING]
Signal: Repeated failed attempts on same error pattern (5+ iterations)
Error Pattern: TypeError: Cannot read property 'id' of undefined at line 42
Detected Drift: Multiple approaches tried without verifying data source structure
Recommended Action: Run quarantine audit and generate HANDOFF.md
Next Step: Halt, await user confirmation before proceeding
```

**What Gets Documented in HANDOFF.md:**
- Exact error message and location
- All approaches already attempted (marked as poisoned paths)
- Current state of related files from disk verification

---

## Example 4: Context Rot Detection

**User Context:**
- Model references file that was deleted or modified
- User says: "But we agreed to use TypeScript, not JavaScript"

**Hazmat Response:**
1. Immediately halt editing
2. Re-read ground truth files
3. Surface warning about constraint violation
4. Generate HANDOFF.md with verified current state

---

## Example 5: Clean Session Handoff

**User Context:**
- User wants to close session and reopen fresh tomorrow
- Says: "Generate a handoff so I can pick this up later"

**Hazmat Action:**
1. Verify no pending edits or unsaved changes
2. Generate comprehensive HANDOFF.md
3. Include all modified files with timestamps
4. List next atomic action for fresh session

---

## Protocol Decision Tree

```
User Signal Detected?
├─ YES → Is it a drift signal?
│   ├─ YES → Surface [CONTEXT HEALTH WARNING]
│   └─ NO → Continue normally
└─ NO → Monitor for signals

Drift Signal Types:
1. Repeated failures (2+ attempts, same bug)
2. Constraint contradictions (TypeScript vs JavaScript)
3. State uncertainty ("did I save?", "what's current?")
4. Frustration/confusion expressed
5. File state hallucinations
6. Session > 50 messages without checkpoint

Required Actions on Drift:
1. HALT all editing
2. Surface warning
3. Re-read files from disk
4. Generate HANDOFF.md
5. Deliver to user
6. Await confirmation
```

---

## Integration into System Prompts

**Basic Integration:**

```markdown
[SYSTEM PROMPT]
You are working with the hazmat context quarantine system. Reference: hazmat/SKILL.md

Trigger phrases that require immediate action:
- "long session", "repeated errors"
- "checkpoint", "handoff", "before major refactor"
- "verify current state", "failed attempts"
- Any indication of context rot or drift

When triggered, execute Protocol 1: Context Health & Drift Audit.
Surface [CONTEXT HEALTH WARNING] before any further action.
```

**Advanced Integration:**

```markdown
[SYSTEM PROMPT]
You are working with the hazmat context quarantine system. Reference: hazmat/SKILL.md

Core Protocols to Follow:

1. Context Health & Drift Audit (Canary Check)
   - Halt immediately if ANY drift signals present
   - Surface [CONTEXT HEALTH WARNING] block
   - Never guess or proceed with outdated assumptions

2. Quarantine & Rollback
   - Stop editing when drift detected
   - Discard conversational assumptions
   - Re-verify ground truth from disk
   - Document discrepancies before proceeding

3. Zero-Loss Handoff Generation
   - Generate HANDOFF.md before session termination or major checkpoints
   - Include: Objective, Constraints, Ground Truth, Poisoned Paths, Next Action

Trigger Checklist — Run Quarantine When User Says:
- "This keeps failing" / "I'm stuck in a loop"
- "What did we try already?" / "Why isn't this working?"
- "Checkpoint" / "Save progress" / "Handoff"
- "Before I start refactoring" / "Major change incoming"
- Session exceeds 50+ messages without checkpoint

Quarantine Execution Flow:
1. DETECT SIGNAL → HALT ALL OPERATIONS
2. SURFACE CONTEXT HEALTH WARNING
3. RE-READ GROUND TRUTH FILES FROM DISK
4. GENERATE HANDOFF.md ARTIFACT
5. DELIVER TO USER WITH CLEAR NEXT STEPS
6. AWAIT CONFIRMATION BEFORE RESUMING
```

---

## Measuring Success

**Indicators Hazmat is Working:**
- User no longer needs to manually restart sessions
- Fewer repeated debugging attempts
- Clear separation between verified and unverified state
- Handoff artifacts enable clean session spin-ups

**Indicators Hazmat Needs Improvement:**
- Still getting "wrong file state" errors after handoffs
- Missing key constraints in HANDOFF.md
- Poisoned paths not being documented clearly
- Next atomic action too vague or multi-step

---

## Common User Interactions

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

---

## Troubleshooting

**Problem**: Handoff generated but user still confused about file states

**Solution**: 
- Re-read ALL modified files from disk
- Include exact line numbers in "Verified Ground Truth"
- Add specific timestamps and commit hashes

**Problem**: User keeps hitting same error after handoff

**Solution**:
- Review "Poisoned Paths" section for gaps
- Ensure "Next Atomic Action" is truly atomic (single step)
- Verify all constraints are marked as non-negotiable

**Problem**: HANDOFF.md too long or vague

**Solution**:
- Remove redundant explanations
- Use exact file paths and function signatures
- Keep each constraint specific and actionable