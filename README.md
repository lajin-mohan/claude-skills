# Claude Skills

Personal Claude Code slash commands. Drop any `.md` file into `~/.claude/commands/` and it becomes available as `/command-name` in Claude Code (CLI + VS Code extension).

## Install all

```bash
cp *.md ~/.claude/commands/
```

## Skills

### Architecture & Thinking
| Command | Description |
|---------|-------------|
| `/architect` | System architecture design with alternatives and trade-offs |
| `/think` | Multi-role analysis — architect, dev, reviewer, UX, BA all weigh in |

### Development
| Command | Description |
|---------|-------------|
| `/dev` | Build a feature with clarify → implement → self-review → deliver |
| `/tdd` | Strict test-driven development — no code before a failing test |
| `/plan` | Write a detailed TDD implementation plan saved to docs/ |
| `/frontend` | Build distinctive, production-grade UI |
| `/mcp` | Build a Model Context Protocol server |

### Code Quality
| Command | Description |
|---------|-------------|
| `/review` | Strict code review with security checklist, severity ratings, PR decision |
| `/systematic-debug` | Root cause analysis — no fixes without investigation first |
| `/changelog` | Generate customer-friendly release notes from git history |

### Analysis & Requirements
| Command | Description |
|---------|-------------|
| `/ba` | Translate client requirements into functional + non-functional specs |
| `/ux` | UX analysis — user journey mapping, friction audit, improvements |

### Documents & Presentations
| Command | Description |
|---------|-------------|
| `/doc` | Write or co-author documents with 3-stage process + reader testing |
| `/present` | Presentation outline with metaphors, humour, and presenter notes |
| `/docx` | Create/edit Word documents (.docx) |
| `/pdf` | Generate/extract/merge PDF files |
| `/pptx` | Create PowerPoint presentations (.pptx) |
| `/xlsx` | Create/edit Excel spreadsheets (.xlsx) |

### Communication
| Command | Description |
|---------|-------------|
| `/meeting` | Analyze meeting transcripts for actions, decisions, and patterns |

## Usage

```
/architect e-commerce checkout flow at 10k orders/day
/dev REST endpoint for OTP verification with rate limiting
/review                          ← with code selected in editor
/think should we use Redis or DB for queuing
/present why we're moving to WhatsApp for OTP delivery
/pptx create a deck from the /present outline above
```

## Sources

Skills sourced and adapted from:
- [anthropics/skills](https://github.com/anthropics/skills) — docx, pdf, pptx, xlsx, mcp, frontend
- [obra/superpowers](https://github.com/obra/superpowers) — systematic-debug, plan, tdd
- [ComposioHQ/awesome-claude-skills](https://github.com/ComposioHQ/awesome-claude-skills) — changelog, meeting
- Custom — architect, dev, review, ux, ba, think, present, doc
