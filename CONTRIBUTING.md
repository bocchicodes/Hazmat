# Contributing to Hazmat Skill

Thank you for your interest in contributing to the Hazmat Context Quarantine System!

## How to Contribute

### Reporting Bugs

If you encounter issues with context drift detection or handoff generation, please create an issue with:
- Session message count when issue occurred
- Specific trigger phrases used
- Expected vs. actual behavior
- Any `[CONTEXT HEALTH WARNING]` outputs received

### Suggesting Features

Feature suggestions should align with core protocols:
1. **Context Health & Drift Audit** enhancements
2. **Quarantine & Rollback** improvements
3. **Zero-Loss Handoff Generation** extensions

### Adding Examples

When adding usage examples to `USAGE_EXAMPLES.md`:
- Include realistic session contexts
- Show both user and model responses
- Demonstrate successful hazard avoidance

## Code Style

### SKILL.md Format Guidelines

- Maximum 350 lines total
- Use direct, imperative language
- No conversational filler
- Clear section breaks with `---`
- Example templates at bottom of sections

### HANDOFF.md Template Requirements

Every handoff must include:
1. **Objective & Current State** (1–2 sentences)
2. **Hard Constraints & Guardrails** (bullet list, non-negotiable)
3. **Verified Ground Truth** (files modified, working state, confirmed facts)
4. **Poisoned Paths** (failed approaches with reasons)
5. **Next Atomic Action** (single, testable step)

## Pull Request Process

1. Create feature branch: `git checkout -b feature/amazing-feature`
2. Commit changes: `git commit -m 'Add amazing feature'`
3. Push to branch: `git push origin feature/amazing-feature`
4. Submit pull request

### PR Checklist

- [ ] All changes align with core protocols in SKILL.md
- [ ] Documentation updated (README, QUICKSTART, USAGE_EXAMPLES)
- [ ] No conversational filler or uncertainty claims
- [ ] File paths exact and current
- [ ] Example templates include concrete details
- [ ] Under 350 lines for SKILL.md files

## Code of Conduct

- Be respectful and constructive
- Focus on preventing context rot, not blaming models
- Prioritize clear, actionable instructions over explanations
- Mark failed approaches clearly as poisoned paths

## Questions?

See the documentation:
- [`SKILL.md`](../SKILL.md) — Core protocols
- [`QUICKSTART.md`](../QUICKSTART.md) — 5-minute setup
- [`USAGE_EXAMPLES.md`](../USAGE_EXAMPLES.md) — Real scenarios
- [`HANDOFF_GUIDE.md`](../HANDOFF_GUIDE.md) — Creating handoffs

---

**Remember**: The goal is to prevent context rot, not add complexity. Every addition should either:
1. Improve drift detection accuracy
2. Clarify ground truth verification
3. Enable cleaner session spin-ups