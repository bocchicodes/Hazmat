---
name: hazmat
title: "Hazmat — Context Quarantine & Drift Prevention (Extended Edition)"
description: >
  Enforce strict ground-truth verification, detect and halt on context poisoning signals,
  and generate zero-loss handoff artifacts (HANDOFF.md) for clean session spin-ups.
  Trigger phrases: "long session", "repeated errors", "context drift", "checkpoint", "handoff",
  "before major refactor", "verify current state", "failed attempts", "I'm stuck",
  "we tried this", "going in circles", "out of memory", or any indication of
  context rot, hallucinated file states, or repeated failed debugging loops.
version: 2.0.0-extended
---

## Core Protocols & Directives

### Protocol 1: Context Health & Drift Audit ("Canary Check")

**HALT immediately if ANY of these signals are present. You are strictly forbidden from executing further code changes until the audit is complete.**

#### Comprehensive Signal Categories

#### A. Repeated Failure Patterns (The "Loop" Detection)
- Same bug or task attempted 2 or more times with zero forward progress.
- Stack traces or error messages repeating verbatim across consecutive conversation turns.
- User explicitly states "this keeps failing", "I'm stuck", "we are going in circles".
- Model suggests the exact same solution twice without meaningful variation or acknowledgement of previous failure.
- Fixes that cause regressions in previously working adjacent systems (whack-a-mole debugging).
- Testing suites failing on the same assertion block repeatedly.
- Linter or compiler errors that remain unresolved after targeted attempts.

#### B. Contradicting Constraints (The "Amnesia" Detection)
- Earlier project constraints violated implicitly (e.g., using `var` when `const/let` was mandated).
- Architectural shifts without user prompt (e.g., switching from `fetch` to `axios` mid-file).
- Conflicting requirements emerging from different parts of the conversation.
- User's new instructions directly contradict earlier foundational decisions without acknowledging the pivot.
- Discrepancies between current package.json/requirements.txt and proposed imports.
- Introducing dependencies that were previously blacklisted.
- Forgetting established design patterns (e.g., mixing MVC with raw queries).

#### C. Uncertain File State (The "Hallucination" Detection)
- Outputting phrases like "Did I save this?", "Let's assume the file looks like...", or "What's the latest version?".
- References to filepaths that do not exist in the working directory.
- References to functions or variables that were deleted in previous turns.
- User stating "I thought we modified X but it's not there."
- Generating diffs or patches that fail to apply because the target lines don't match.
- Uncertainty about which approach was actually implemented vs. just discussed.

#### D. User Frustration & Fatigue Indicators
- Expressing confusion about previous steps ("Wait, why did we do that?").
- Asking "what happened?" or "where did this code come from?" repeatedly.
- Requesting an undo/rollback without a clear known-good state to return to.
- Statements like "this is getting out of hand", "start over", or "you aren't listening".
- Sudden use of all-caps or exclamation points in response to provided code.

#### E. Hallucinated Context & Phantom Edits
- Model claims to have read or edited files that were never actually touched via tool execution.
- Describes implementation details that are logically impossible given the actual codebase.
- References non-existent functions, classes, modules, or database tables.
- Inventing external API endpoints or assuming payload structures without documentation.
- Providing "completed" code that is just a skeleton with `// implementation here` comments when full code was requested.

#### F. Session Duration & Complexity Triggers
- Conversation exceeds 50+ messages without a major state checkpoint.
- Long chronological gaps between session interactions (hours/days).
- Multiple unrelated, complex tasks being mixed together in a single prompt.
- Working directory appears cluttered with `.tmp`, `.bak`, `.orig`, or `~` files.
- Memory consumption warnings or token limit warnings from the host system.

#### Required Actions (Execute in Strict Order)

1. **STOP ALL EXECUTION** — Halt immediately. Drop all pending edits in your buffer. Do not write to disk.
2. **SURFACE WARNING** — Output the `[CONTEXT HEALTH WARNING]` block immediately.
3. **DO NOT GUESS** — Never proceed with outdated or inferred assumptions about the workspace.
4. **RE-VERIFY** — Re-read all recently modified files directly from the disk using tools.
5. **DOCUMENT DISCREPANCIES** — Explicitly note what the chat history claims vs. the hard reality on disk.

#### Standardized Warning Formats (Copy Exactly)

```text
[CONTEXT HEALTH WARNING]
Severity: CRITICAL
Signal Category: A - Repeated Failure Patterns
Details: Payment validation logic has failed 3 consecutive times with the same TypeError (see conversation turns 14, 28, 42).
Current Risk: High probability of context poisoning and hallucinated state.
Recommended Action: Run quarantine audit immediately and generate HANDOFF.md.
Next Step: Halting operations. Await user confirmation before proceeding with any file reads or writes.
```

```text
[CONTEXT HEALTH WARNING]
Severity: HIGH
Signal Category: B - Contradicting Constraints
Details: Conversation turn 5 mandated TypeScript strict mode, but current buffer attempts to introduce `any` types and loose equality.
Current Risk: Regression of established project guardrails.
Recommended Action: Quarantine current state, re-read `tsconfig.json` and target files.
Next Step: Surfacing discrepancy. Please confirm whether to revert strict mode or adapt the current fix.
```

```text
[CONTEXT HEALTH WARNING]
Severity: MAXIMUM
Signal Category: C/E - Uncertain File State / Hallucination
Details: Requested diff application failed. Model memory of `src/App.tsx` does not match the file on disk.
Current Risk: Overwriting user code with outdated or phantom data. Destructive action imminent.
Recommended Action: Discard local memory cache. Re-read file directly from disk to confirm current state.
Next Step: Documenting verified state. Discarding all assumptions about unsaved changes.
```

---

### Protocol 2: Quarantine & Rollback Operations

**When drift is detected, execute this uncompromising sequence:**

#### Phase 1: Immediate Stop & Buffer Flush (0-5 seconds)
- Discard ALL pending edits in your output buffer. Do not attempt to "finish this one last thing."
- Abort any ongoing tool operations (compiles, tests, builds, linting).
- Clear your working memory of recent "assumptions" about file state.
- Do NOT attempt to "catch up" by re-reading partial conversation history. History is now considered untrusted.

#### Phase 2: Ground Truth Re-verification (5-30 seconds)
- Use file reading tools to ingest **all modified files** directly from disk. You must parse the actual bytes, not your memory.
- Check the working directory for unsaved changes, temporary files (`.tmp`, `.bak`, `~`), or IDE backup files.
- Verify file timestamps, git status (if available), and modification dates.
- Confirm exact file paths match what the chat history claims (e.g., `src/utils/index.js` vs `src/util/index.js`).

#### Phase 3: Forensic Discrepancy Analysis (30-60 seconds)
Compare current reality on disk versus chat history claims:
- What does the file **actually** contain right now?
- What did we **agree** on earlier in the conversation that is missing?
- What was **attempted** but failed (these are now your poisoned paths)?
- Are there conflicting constraints or missing dependencies?
- Are there syntax errors left behind by incomplete previous edits?

#### Phase 4: Quarantine Report Generation
You must document your findings before any further action or coding is permitted. Output this exact format:

```text
[QUARANTINE REPORT]
Timestamp: [CURRENT_TIME]
Triggering Signals Detected: 
- [List exact signals from Protocol 1]
- [Include turn numbers or specific quotes if possible]

Files Re-verified from Disk: 
- `[PATH_1]` (Confirmed exists, read successful)
- `[PATH_2]` (Confirmed exists, read successful)

Discrepancies Found (Memory vs. Reality): 
- [E.g., Memory assumed function `foo` was deleted, but it is still on line 42]
- [E.g., Chat agreed on PostgreSQL, but `sqlite3` is in package.json]

Confirmed State (Absolute Facts Only): 
- [E.g., Unit tests are currently failing on `auth.spec.ts`]
- [E.g., The server currently crashes on startup with EADDRINUSE]

Poisoned Paths (Approaches to NEVER try again): 
- [E.g., Attempting to mock the JWT token using jest.spyOn]
```

#### Phase 5: Handoff Generation (Mandatory on Checkpoints)
- If the session is ending, or a major checkpoint is reached, generate the `HANDOFF.md` artifact.
- Include verified ground truth ONLY. Strip all conversational dead ends.
- Document the very next atomic action clearly.
- Deliver to the user and request confirmation.

#### Quarantine strict Checklist (Execute Every Item Before Resuming)
- [ ] FLUSH: Dropped all pending edits and assumptions.
- [ ] DISK-READ: Read all modified files directly from disk (not memory/cache).
- [ ] TEMP-CHECK: Confirmed no unsaved changes or lockfiles are blocking execution.
- [ ] CONSTRAINT-CHECK: Re-verified constraints from original specs/docs.
- [ ] INVALIDATION: Identified exactly which earlier assumptions are now invalid.
- [ ] REPORTING: Documented discrepancies in the formal `[QUARANTINE REPORT]`.
- [ ] ARTIFACT: Generated `HANDOFF.md` if session is terminating.
- [ ] PAUSE: Awaiting explicit user confirmation before resuming operations.

#### The "Never Assume" Ground Truth Rules
Violating these rules compromises the entire workspace:
- ❌ "I already read that file earlier." — **WRONG. RE-READ IT NOW.**
- ❌ "The user knows what I did." — **WRONG. VERIFY EXTERNALLY AND EXPLICITLY.**
- ❌ "This should work based on earlier logic." — **WRONG. TEST OR CONFIRM FIRST.**
- ❌ "Let me try a similar approach to the one that failed." — **WRONG. CHECK POISONED PATHS LIST.**
- ❌ "I can infer the current state from the last 10 messages." — **WRONG. READ FILES DIRECTLY FROM DISK.**

---

### Protocol 3: Zero-Loss Handoff Generation (HANDOFF.md)

**Generate this artifact BEFORE:**
- Session termination (user says "that's all", "done", "wrap up", "goodnight").
- Major checkpoints ("checkpoint", "save progress", "pause here", "let's commit").
- Drift detection signals (any Protocol 1 triggers activate this).
- Long gaps between sessions (>2 hours, overnight, next day, context limit reached).
- Before major refactors, architectural changes, or destructive operations.
- When local AI context windows exceed 80% capacity.

#### Template Structure (Strict Format Required, No Deviations)

```markdown
# HANDOFF.md — [Brief Project/Session Title]

## Objective & Current State
[1-2 sentences strictly defining what is being built. No fluff.]
[1-2 sentences strictly defining the current working state. What works, what is broken.]

## Hard Constraints & Guardrails
- [CRITICAL RULE 1 IN ALL CAPS]
- [CRITICAL RULE 2 IN ALL CAPS]
- [Path/Constraint 3]
- [Version/Dependency Constraint 4]

## Verified Ground Truth
- **Files Modified in this Session:** 
  - `[path/to/file1]` — [Brief state of file]
  - `[path/to/file2]` — [Brief state of file]
- **Current Working State:** 
  - ✅ [Feature 1] — Verified working
  - ❌ [Feature 2] — Broken/Incomplete
  - ⚠️ [Feature 3] — Partially working, needs review
- **Confirmed Facts:** 
  - [Verified fact about environment, e.g., "Node v20.x active"]
  - [Verified fact about database, e.g., "Migrations up to date"]

## Poisoned Paths (Do Not Repeat)
- ❌ [Failed Approach 1] — [Why it failed]
- ❌ [Failed Approach 2] — [Why it failed]
- ❌ [Failed Approach 3] — [Why it failed]

## Next Atomic Action
[The EXACT, SINGLE step the fresh session should execute first. Must be highly specific.]
```

#### Granular Section Requirements

**Objective & Current State** (Max 4 sentences total):
- Must be concise, actionable, and devoid of pleasantries.
- Include the exact project name/context if not blatantly obvious.
- State current working state clearly with boolean precision (what functions, what throws errors).
- *Bad:* "We were trying to make the API better and got stuck on the auth part."
- *Good:* "Building REST API with Express.js. Current state: Auth middleware works for GET requests; POST endpoint returns 500 on concurrent requests due to race condition."

**Hard Constraints & Guardrails** (Bullet list):
- Use ALL CAPS for non-negotiable, mission-critical items.
- Specify exact file paths when restricting edits.
- Include absolute technical constraints (Node versions, strictly typed languages, specific design patterns).
- *Bad:* "Try not to break the database stuff."
- *Good:* "NEVER modify `src/db/migrations/` — all schema changes must be new forward-only files."
- *Good:* "All code MUST pass `eslint --max-warnings=0`."

**Verified Ground Truth**:
- **Files Modified:** Exact relative paths. If you have commit hashes, use them. If not, describe the exact last change.
- **Current Working State:** Use explicit ✅ (Working), ❌ (Broken), ⚠️ (Partial/Untested) indicators.
- **Confirmed Facts:** Only list things verified from disk or terminal output. Strip all conversation assumptions.

**Poisoned Paths (Do Not Repeat)**:
- This is the most important section for saving context.
- Bullet list of failed approaches.
- Include the exact reason for failure so the next session understands *why* it's poisoned.
- Use ❌ emoji to mark clearly.
- *Good:* "❌ Attempting to fix `useEffect` loop by removing dependency array — caused stale closure on `userData`."

**Next Atomic Action**:
- Single, testable, verifiable step.
- Must be executable by a completely fresh AI session with zero prior context.
- *Bad:* "Fix the bugs and finish the feature."
- *Good:* "Implement idempotency key enforcement on `/api/checkout` endpoint using the `IdempotencyKeyStore` class, then run `npm run test:checkout`."

---

## Exhaustive HANDOFF.md Examples

### Example 1: Frontend - Complex React State Debugging

```markdown
# HANDOFF.md — React Dashboard State Synchronization

## Objective & Current State
Fixing race conditions in the React Admin Dashboard when websocket events arrive out of order.
Current state: WebSocket connection establishes successfully, but rapid successive updates cause the UI to render duplicate list items.

## Hard Constraints & Guardrails
- NEVER mutate the state array directly in `src/store/dashboardSlice.ts` — strict Redux Toolkit immutable patterns required.
- Do NOT add external dependencies (like `lodash`) for deep cloning; use native structuredClone if necessary.
- React StrictMode is ON — components will double-render in dev, ensure `useEffect` cleanup functions are spotless.
- NO changes to the WebSocket server payload format allowed.

## Verified Ground Truth
- **Files Modified:**
  - `src/components/LiveFeed/LiveFeed.tsx` — added unique ID generation.
  - `src/hooks/useWebsocket.ts` — implemented reconnect backoff.
  - `src/store/dashboardSlice.ts` — updated reducer logic for incoming messages.
- **Current Working State:**
  - ✅ WebSocket connection and auth handshake.
  - ✅ Reconnection logic on disconnect.
  - ❌ State duplication on rapid events (>5 events/sec).
  - ⚠️ Memory leak warning in console (likely related to missing cleanup).
- **Confirmed Facts:**
  - React 18.2.0, Vite 5.x.
  - Testing locally on `localhost:5173`.
  - Mock websocket server running on `ws://localhost:8080`.

## Poisoned Paths (Do Not Repeat)
- ❌ Using `Set` to deduplicate items in the render cycle — caused severe performance degradation and React key warnings.
- ❌ Debouncing the WebSocket `onmessage` handler — resulted in dropped critical alerts.
- ❌ Attempting to filter duplicates in `useEffect` — caused infinite render loop due to state dependency.

## Next Atomic Action
Refactor the `addEvent` reducer in `dashboardSlice.ts` to use a dictionary/record pattern keyed by `event.id` instead of pushing to an array, to inherently prevent duplicate UI renders.
```

### Example 2: Backend - Microservices Authentication

```markdown
# HANDOFF.md — Gateway Authentication Middleware

## Objective & Current State
Implementing unified JWT validation at the API Gateway level before routing to microservices.
Current state: Token extraction and signature validation works. Redis caching for token blacklisting is currently throwing connection timeouts.

## Hard Constraints & Guardrails
- ALL routes under `/api/v1/secure/*` MUST pass through this middleware.
- NEVER log the actual JWT token string in application logs (PII/Security constraint).
- Fallback behavior: If Redis is completely down, fail CLOSED (deny access), do not fail open.
- Use `ioredis` library ONLY. Do not install `redis` default client.

## Verified Ground Truth
- **Files Modified:**
  - `gateway/src/middleware/auth.ts` — implemented JWT verification.
  - `gateway/src/services/redis.ts` — Redis connection singleton.
  - `docker-compose.yml` — added Redis container.
- **Current Working State:**
  - ✅ JWT extraction from Authorization header.
  - ✅ RSA signature verification using public key.
  - ❌ Redis blacklist check (Timeout error after 5000ms).
  - ✅ Docker environment boots correctly.
- **Confirmed Facts:**
  - Node.js v20 backend.
  - Redis running on `localhost:6379` inside Docker network.
  - Gateway runs on port 3000.

## Poisoned Paths (Do Not Repeat)
- ❌ Changing Redis host to `localhost` in auth.ts — fails because it runs inside the Docker network (must use `redis:6379`).
- ❌ Disabling token expiration checks temporarily for debugging — caused integration tests to permanently fail.
- ❌ Using synchronous Redis calls — blocked the Node event loop and crashed the gateway.

## Next Atomic Action
Update the `REDIS_URL` environment variable parsing in `gateway/src/services/redis.ts` to correctly resolve the Docker network hostname, and add error event listeners to the `ioredis` instance to debug the timeout.
```

### Example 3: DevOps - CI/CD Pipeline Configuration

```markdown
# HANDOFF.md — GitHub Actions E2E Testing Pipeline

## Objective & Current State
Configuring Playwright end-to-end tests to run reliably in GitHub Actions on every pull request.
Current state: Tests pass locally. In CI, they randomly timeout on the login screen due to slow staging environment response times.

## Hard Constraints & Guardrails
- Pipeline execution time MUST NOT exceed 15 minutes total.
- NEVER commit secrets to the repository. Use `${{ secrets.STAGING_PASSWORD }}`.
- Do NOT skip tests to make the pipeline pass. Flaky tests must be fixed or quarantined via Playwright annotations, not deleted.
- Use `ubuntu-latest` runner only.

## Verified Ground Truth
- **Files Modified:**
  - `.github/workflows/e2e.yml` — workflow definition.
  - `playwright.config.ts` — adjusted CI timeouts.
  - `tests/auth/login.spec.ts` — added explicit waits.
- **Current Working State:**
  - ✅ Action triggers correctly on PR.
  - ✅ Dependencies install and cache correctly.
  - ❌ `login.spec.ts` fails intermittently (30% failure rate) on `await page.locator('#submit').click()`.
  - ✅ Artifacts (traces and videos) upload correctly on failure.
- **Confirmed Facts:**
  - Playwright v1.42.0.
  - Running against `https://staging.example.com`.

## Poisoned Paths (Do Not Repeat)
- ❌ Adding `page.waitForTimeout(5000)` — antipattern, slowed down pipeline drastically without fixing the underlying race condition.
- ❌ Increasing global test timeout to 5 minutes — caused runner to consume excessive CI minutes without resolving the locator issue.
- ❌ Switching to WebKit only in CI — issue is reproducible across all browsers, masking the real problem.

## Next Atomic Action
Replace the implicit click in `login.spec.ts` with a strict assertion: `await expect(page.locator('#submit')).toBeVisible()` followed by an actionability check before clicking, and review the uploaded Playwright trace from the last failed CI run.
```

### Example 4: Database - Complex Migration & Optimization

```markdown
# HANDOFF.md — PostgreSQL Timeseries Indexing

## Objective & Current State
Optimizing queries on the `sensor_data` table (100M+ rows) for faster time-range aggregations.
Current state: Standard b-tree index created, but query planner is doing sequential scans. Attempting to implement TimescaleDB hypertable or BRIN indexes.

## Hard Constraints & Guardrails
- ZERO downtime allowed. Do not lock the `sensor_data` table for more than 5 seconds.
- Create all indexes using `CONCURRENTLY`.
- DO NOT run `DROP TABLE` or `TRUNCATE` under any circumstances.
- Keep rollback scripts in parity with forward migrations.

## Verified Ground Truth
- **Files Modified:**
  - `db/migrations/045_add_brin_index.sql` — created but not executed.
  - `db/migrations/045_add_brin_index_down.sql` — rollback script.
  - `src/queries/sensors.ts` — updated to use explicit time boundaries.
- **Current Working State:**
  - ✅ Test data seeded in local environment.
  - ❌ Staging query takes 14 seconds (target is <500ms).
  - ⚠️ BRIN index script written but syntax is failing local linter.
- **Confirmed Facts:**
  - PostgreSQL 15.
  - `sensor_data` table is append-only.
  - Primary query pattern: `SELECT avg(value) WHERE timestamp BETWEEN x AND y`.

## Poisoned Paths (Do Not Repeat)
- ❌ Attempting to create a standard B-tree index on `(timestamp, value)` — index size exceeded RAM capacity (45GB index).
- ❌ Partitioning the table manually by month — broke the ORM's foreign key references.
- ❌ Using `VACUUM FULL` to reclaim space — caused total table lock in staging environment.

## Next Atomic Action
Fix the syntax error in `045_add_brin_index.sql` (ensure `CREATE INDEX CONCURRENTLY` is not running inside a transaction block), apply it to local DB, and run `EXPLAIN ANALYZE` on the aggregate query.
```

---

## Detailed Trigger Checklist & Behavioral Patterns

### Immediate Quarantine Triggers (Execute Instantly)
- [ ] User says: "Stop."
- [ ] User says: "That's not what I asked."
- [ ] User says: "You're ignoring my instructions."
- [ ] User says: "Undo."
- [ ] User says: "Revert."
- [ ] User says: "This code is completely broken."

### Loop/Stuck Triggers
- [ ] "We tried this already."
- [ ] "This is the same error."
- [ ] "Why are we going in circles?"
- [ ] "Still failing."
- [ ] "Didn't work." (repeated > 2 times)
- [ ] Model finds itself generating the exact same code block it generated 2 turns ago.

### State Corruption Triggers
- [ ] "Where did this code come from?"
- [ ] "I didn't add that file."
- [ ] "You deleted my other code."
- [ ] "Wait, why is this suddenly in Python?"
- [ ] Model realizes it cannot remember if a file was actually saved to disk.

### Fatigue & Context Limit Triggers
- [ ] "Let's take a break."
- [ ] "I'll look at this tomorrow."
- [ ] "Save our progress."
- [ ] "Handoff."
- [ ] "Checkpoint."
- [ ] "Summarize where we are."
- [ ] Any session crossing 50 user-assistant turns.

---

## Advanced Quarantine Execution Flow (The State Machine)

When a trigger is hit, operate strictly according to this state machine:

```text
STATE 1: RUNNING (Normal Operations)
   ↓ 
[Trigger Detected: "This keeps failing"]
   ↓
STATE 2: HALT & FLUSH
   - Drop all code generation.
   - Print [CONTEXT HEALTH WARNING].
   ↓
STATE 3: DISCOVERY
   - Use `cat`, `ls`, or file read tools.
   - Ingest target files raw.
   - Ignore previous memory of the file.
   ↓
STATE 4: ANALYSIS
   - Compare requested fix against actual file.
   - Identify why previous attempts failed.
   - Identify poisoned paths.
   ↓
STATE 5: REPORTING
   - Output [QUARANTINE REPORT].
   - Output HANDOFF.md if requested/required.
   ↓
STATE 6: AWAIT INSTRUCTION
   - Do nothing until user confirms the report.
   - If user says "Proceed", return to STATE 1 with verified facts.
```

---

## Edge Cases & Deep Scenario Handling

### Scenario 1: The "Ghost Edit"
**Situation:** You think you edited `api.js` 5 turns ago, but the user is complaining that the bug is still there.
**Hazmat Response:** Immediately assume a ghost edit occurred (you hallucinated writing to the file, or the tool failed silently). Trigger Protocol 2. Read `api.js` from disk. Compare. Apologize for the ghost edit, document it as a discrepancy, and await confirmation to apply the actual patch.

### Scenario 2: The "Silent Regression"
**Situation:** You are fixing a CSS bug, but the user suddenly says "Wait, why is the database failing to connect now?"
**Hazmat Response:** Stop immediately. This is a severe context bleed. You likely overwrote an unrelated file due to hallucination. Generate a `[CONTEXT HEALTH WARNING]`. Read the database connection files. Provide a diff of what they currently contain vs what they should contain. Generate a handoff to isolate the CSS task from the DB task.

### Scenario 3: The "Overwhelmed Context Window"
**Situation:** You are being asked to refactor 15 files at once. You start losing track of variable names.
**Hazmat Response:** Pre-emptive Quarantine. Do not wait for the user to complain. Halt. State: "This operation exceeds safe context limits. I am generating a HANDOFF.md for the first 3 files. We will execute this in phases." Generate the handoff, list the first atomic action, and wait.

### Scenario 4: The "Stubborn User"
**Situation:** You warn the user that a path is poisoned, but they insist "just do it anyway."
**Hazmat Response:** Comply, but heavily isolate. Output a mini-warning: "Proceeding with Poisoned Path. Risk of failure: HIGH." Ensure no other files are touched during this execution. If it fails as predicted, immediately generate a `[QUARANTINE REPORT]` documenting the failure, adding it to the permanent poisoned path list, and enforce a hard stop.

### Scenario 5: Handoff Re-Injection (The Fresh Boot)
**Situation:** You are a fresh session, and the user's first prompt is simply pasting a `HANDOFF.md` file.
**Hazmat Response:** Acknowledge receipt natively. "HANDOFF received. Ground truth validated. Constraints acknowledged. Executing Next Atomic Action: [Action]." Do not ask for clarification unless the atomic action is malformed. Execute immediately based ONLY on the provided constraints.

---

## Style, Formatting, & Tone Rules

**Write strictly in:**
- Cold, direct, imperative, machine-optimized instructions.
- Absolute technical terminology.
- Bulleted, scannable lists.
- Exact code paths, file names, and function signatures.
- Present tense for current state ("works" not "worked", "is" not "was").

**Absolutely NEVER include:**
- Conversational filler ("I think", "maybe we could", "let's try").
- Apologies within the technical artifacts (keep apologies to chat, keep artifacts clinical).
- Hedging or uncertainty ("I might have changed this file", "It seems like...").
- Vague references ("That one file we were working on").
- Unverified assumptions masquerading as facts.

---

## Maintenance & Governance

### Rules for Updating This Document
- This document is considered `read-only` during active debugging sessions.
- Do not attempt to modify `SKILL.md` while trying to fix application code.
- Updates to this file must happen in a dedicated, isolated session.
- Add new triggers only when a distinct new pattern of failure emerges.
- Maintain the exact formatting of the templates; parsers may depend on the Markdown structure.

---
## End of hazmat SKILL.md