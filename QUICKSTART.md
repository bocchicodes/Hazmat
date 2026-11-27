# Quick Start Guide for Hazmat Skill

## 5-Minute Setup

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
- "Checkpoint before we move forward"
- "This has failed multiple times, run a quarantine"
- "Generate handoff for fresh session"

---

## Quick Reference Commands

### Generate Handoff When Needed
```
User: "Checkpoint!" or "Handoff please"
→ Hazmat executes Protocol 3 and generates HANDOFF.md
```

### Detect Drift Automatically
```
User: "This keeps failing" or "Why isn't this working?"
→ Hazmat surfaces [CONTEXT HEALTH WARNING]
```

---

## File Structure

```
hazmat/
├── SKILL.md              # Core protocols (use this in system prompts)
├── README.md             # Overview and installation guide
├── HANDOFF_GUIDE.md      # Template and examples for handoff artifacts
├── USAGE_EXAMPLES.md     # Real usage scenarios and integration patterns
└── QUICKSTART.md         # This file
```

---

## Key Concepts (30-Second Read)

### What is Context Quarantine?
A system that prevents AI models from:
- Forgetting early constraints
- Hallucinating file states
- Repeating failed approaches
- Getting stuck in drift loops

### How It Works
1. **Detects signals**: "This keeps failing", "checkpoint", etc.
2. **Halts immediately**: Stops all editing when drift detected
3. **Verifies ground truth**: Re-reads files from disk, not memory
4. **Generates handoff**: Creates HANDOFF.md with verified state

### Three Core Protocols

**Protocol 1: Context Health & Drift Audit (Canary Check)**
- Detects poisoning signals
- Surfaces warnings instead of guessing
- Example: `[CONTEXT HEALTH WARNING]` when 2+ failures on same bug

**Protocol 2: Quarantine & Rollback**
- Stop editing immediately
- Discard assumptions, re-verify from disk
- Document discrepancies before proceeding

**Protocol 3: Zero-Loss Handoff Generation**
- Create HANDOFF.md with verified ground truth
- Include: Objective, Constraints, Ground Truth, Poisoned Paths, Next Action
- Enable clean session spin-ups

---

## When to Trigger Hazmat

| User Says | Action |
|-----------|--------|
| "This keeps failing" | Execute Protocol 1 |
| "Checkpoint" | Generate HANDOFF.md |
| "Handoff" | Execute Protocol 3 |
| "Before major refactor" | Generate HANDOFF.md + verify state |
| Session > 50 messages | Monitor for drift signals |

---

## Example Interaction

**User**: "We've been working on this for 2 hours and it keeps failing. Checkpoint!"

**Hazmat Response**:
```
[CONTEXT HEALTH WARNING]
Signal: Extended session (75+ messages) with repeated failures
Detected Issue: Multiple approaches tried without convergence
Recommended Action: Run quarantine audit and generate HANDOFF.md
Next Step: Halt, await user confirmation before proceeding
```

Then generates HANDOFF.md with verified ground truth.

---

## Benefits at a Glance

✅ **Zero-token waste**: No fighting model before restarts  
✅ **Clean spin-ups**: Fresh sessions pick up exactly where left off  
✅ **No repeated failures**: Poisoned paths documented clearly  
✅ **Ground truth verified**: Never assumes file states from conversation  

---

## Integration Patterns

### Pattern 1: System Prompt Reference
```markdown
[SYSTEM PROMPT]
Reference hazmat/SKILL.md for context quarantine protocols.
Execute Protocol 1 when drift signals detected.
```

### Pattern 2: Conversation Reminders
Add to session start: "Remember to use hazmat checkpoint protocol before major changes."

### Pattern 3: Automated Monitoring
Set up system to detect:
- Session length > 50 messages
- Repeated error patterns
- Constraint contradictions

---

## Troubleshooting Quick Reference

**Issue**: Model still hallucinating file states after handoff  
**Fix**: Include exact file paths with timestamps in HANDOFF.md

**Issue**: User confused about next steps  
**Fix**: Ensure "Next Atomic Action" is single, testable step

**Issue**: Missing key constraints in handoff  
**Fix**: Review HARD CONSTRAINTS section, mark non-negotiable items clearly

---

## Advanced Usage

### Customizing Trigger Sensitivity
```markdown
[SYSTEM PROMPT]
Execute Protocol 1 when ANY of these detected:
- 2+ failed attempts on same bug (default: 2)
- Session > 50 messages without checkpoint (default: 50)
- Constraint contradiction (any occurrence)
```

### Creating Custom Handoff Templates
Reference `HANDOFF_GUIDE.md` for project-specific templates.

### Integrating with CI/CD
Add handoff generation to pre-deployment checklist.

---

## Support & Resources

- **Core Protocols**: `SKILL.md`
- **Handoff Template**: `HANDOFF_GUIDE.md`  
- **Usage Examples**: `USAGE_EXAMPLES.md`
- **Main README**: `README.md`

---

## License

MIT — Feel free to integrate and extend.