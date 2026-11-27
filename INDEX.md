# Hazmat Skill — Index & Navigation

## 📚 Complete Documentation Overview

This repository contains the **Hazmat Context Quarantine System**, a production-ready skill for preventing context rot, drift, and hallucination in Claude Code sessions.

## 🎯 Quick Navigation

### For Users (Getting Started)

| Goal | File | Time to Read |
|------|------|--------------|
| **Quick start** | [`QUICKSTART.md`](QUICKSTART.md) | 5 minutes |
| **Understand protocols** | [`SKILL.md`](SKILL.md) | 10 minutes |
| **See examples** | [`USAGE_EXAMPLES.md`](USAGE_EXAMPLES.md) | 15 minutes |
| **Create handoffs** | [`HANDOFF_GUIDE.md`](HANDOFF_GUIDE.md) | 10 minutes |
| **Overview** | [`README.md`](README.md) | 5 minutes |

### For Contributors

| Goal | File | Time to Read |
|------|------|--------------|
| **How to contribute** | [`CONTRIBUTING.md`](CONTRIBUTING.md) | 5 minutes |
| **Code style guide** | See [`CONTRIBUTING.md`](CONTRIBUTING.md) | — |
| **Review examples** | [`USAGE_EXAMPLES.md`](USAGE_EXAMPLES.md) | 10 minutes |

### For Developers (Integration)

| Goal | File | Time to Read |
|------|------|--------------|
| **System prompt template** | See [`SKILL.md`](SKILL.md) | 5 minutes |
| **Workflow automation** | See `.github/workflows/` | 10 minutes |
| **Quality gates** | See `.github/workflows/handoff-quality-gates.yml` | 5 minutes |

## 📖 Documentation Hierarchy

### Level 1: Core Protocols (Must Read)

**[`SKILL.md`](SKILL.md)** — The heart of the system
- Protocol 1: Context Health & Drift Audit ("Canary Check")
- Protocol 2: Quarantine & Rollback
- Protocol 3: Zero-Loss Handoff Generation
- Style & formatting rules
- Trigger checklist

**Include this in your system prompt:**
```markdown
[SYSTEM PROMPT]
Reference: hazmat/SKILL.md for context quarantine protocols.
Execute Protocol 1 when drift signals detected.
```

### Level 2: User Guides (Read as Needed)

**[`QUICKSTART.md`](QUICKSTART.md)** — 5-minute setup guide
- Installation steps
- Quick reference commands
- Key concepts overview
- Integration patterns

**[`USAGE_EXAMPLES.md`](USAGE_EXAMPLES.md)** — Real-world scenarios
- Long session drift detection examples
- Failed debugging loop handling
- Context rot detection cases
- Clean session handoff patterns
- Decision tree for protocol execution

**[`HANDOFF_GUIDE.md`](HANDOFF_GUIDE.md)** — Creating handoff artifacts
- When to generate handoffs
- Quick reference template
- Real production example
- Checklist before publishing
- Best practices and common mistakes

### Level 3: Reference Materials (Browse)

**[`README.md`](README.md)** — Project overview
- What the skill does
- Core features summary
- File structure
- Example interactions
- Benefits at a glance
- Architecture diagram

**[`CONTRIBUTING.md`](CONTRIBUTING.md)** — Contribution guidelines
- How to report bugs
- Feature suggestion process
- Code style guidelines
- Pull request checklist
- Code of conduct

### Level 4: Technical Details (Advanced)

**.github/workflows/** — GitHub Actions workflows
- `auto-handoff.yml` — Automated handoff generation
- `drift-detection.yml` — Context drift monitoring
- `handoff-quality-gates.yml` — Quality validation

**LICENSE** — MIT License terms

## 🔍 File-by-File Guide

### Core Files (Essential)

1. **SKILL.md** (181 lines)
   - **Purpose**: Core protocols for system prompts
   - **When to read**: Always, in system prompt
   - **Key content**: Three protocols, trigger checklist, example handoff

2. **README.md** (391 lines)
   - **Purpose**: Project overview and navigation
   - **When to read**: First visit
   - **Key content**: Features, quick start, examples, architecture

3. **QUICKSTART.md** (196 lines)
   - **Purpose**: 5-minute setup guide
   - **When to read**: Before first use
   - **Key content**: Setup steps, integration patterns, troubleshooting

### Reference Files (As Needed)

4. **USAGE_EXAMPLES.md** (243 lines)
   - **Purpose**: Real-world usage scenarios
   - **When to read**: When integrating into specific workflows
   - **Key content**: Examples for each trigger type, decision trees

5. **HANDOFF_GUIDE.md** (117 lines)
   - **Purpose**: Creating handoff artifacts
   - **When to read**: Before generating first handoff
   - **Key content**: Template, examples, checklist, best practices

### Metadata Files (Reference Only)

6. **.gitignore** — Git ignore rules
7. **LICENSE** — MIT license terms
8. **CONTRIBUTING.md** (84 lines) — Contribution guidelines

### GitHub Workflows (Automation)

9. **.github/workflows/auto-handoff.yml** — Auto-generate handoffs on trigger
10. **.github/workflows/drift-detection.yml** — Monitor for drift signals
11. **.github/workflows/handoff-quality-gates.yml** — Validate handoff quality

## 🎓 Learning Path

### For New Users

1. Start with [`README.md`](README.md) for overview
2. Read [`QUICKSTART.md`](QUICKSTART.md) for setup
3. Include [`SKILL.md`](SKILL.md) in system prompt
4. Refer to [`USAGE_EXAMPLES.md`](USAGE_EXAMPLES.md) as needed

### For Integrators

1. Review [`SKILL.md`](SKILL.md) protocols
2. Study [`USAGE_EXAMPLES.md`](USAGE_EXAMPLES.md) for patterns
3. Create handoff templates from [`HANDOFF_GUIDE.md`](HANDOFF_GUIDE.md)
4. Set up automation from `.github/workflows/`

### For Contributors

1. Read [`CONTRIBUTING.md`](CONTRIBUTING.md)
2. Review [`SKILL.md`](SKILL.md) style guidelines
3. Study examples in [`USAGE_EXAMPLES.md`](USAGE_EXAMPLES.md)
4. Follow pull request checklist

## 📊 File Sizes & Line Counts

| File | Lines | Purpose |
|------|-------|---------|
| SKILL.md | 181 | Core protocols ⭐ |
| README.md | 391 | Overview & navigation |
| USAGE_EXAMPLES.md | 243 | Real-world scenarios |
| QUICKSTART.md | 196 | Setup guide |
| HANDOFF_GUIDE.md | 117 | Handoff templates |
| CONTRIBUTING.md | 84 | Contribution guidelines |
| LICENSE | 21 | License terms |
| **.gitignore** | 1 | Git ignore |

**Total**: ~1,135 lines of documentation + workflows

## 🎯 Key Takeaways

### For Users
- **Always verify ground truth from disk**, never assume from conversation
- **Generate HANDOFF.md before major checkpoints** or when drift detected
- **Next Atomic Action must be single and testable**
- **Surface warnings immediately** instead of guessing

### For Integrators
- Include `SKILL.md` in system prompts
- Use trigger phrases to activate protocols
- Create project-specific handoff templates
- Set up automation for quality gates

### For Contributors
- Follow 350-line limit for SKILL.md files
- No conversational filler or uncertainty claims
- Mark failed approaches clearly as poisoned paths
- Prioritize clarity over complexity

## 🚀 Quick Start Command

```bash
# Clone repository
git clone <repository-url>
cd hazmat

# Read quick start guide
less QUICKSTART.md

# Add SKILL.md to system prompt
echo "Reference: hazmat/SKILL.md for context quarantine protocols." >> system_prompt.txt
```

## 📞 Support & Resources

- **Core Protocols**: [`SKILL.md`](SKILL.md)
- **Quick Setup**: [`QUICKSTART.md`](QUICKSTART.md)
- **Usage Examples**: [`USAGE_EXAMPLES.md`](USAGE_EXAMPLES.md)
- **Handoff Templates**: [`HANDOFF_GUIDE.md`](HANDOFF_GUIDE.md)
- **Project Overview**: [`README.md`](README.md)

---

**Need help?** Start with [`QUICKSTART.md`](QUICKSTART.md) or review the troubleshooting section in [`USAGE_EXAMPLES.md`](USAGE_EXAMPLES.md).
