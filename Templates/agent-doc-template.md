# Obsidian Documentation Workflow

## 📁 Vault Structure

```
~/projects/ObsidianVault/
├── 00-Inbox/          # Quick notes (temp)
├── 10-Daily/          # Daily logs
├── 20-Projets/        # Projects
│   └── Amens/         # Amens project
│       ├── Agents/
│       ├── Concurrents/
│       ├── Documentation/
│       └── Paperclip/
├── 40-Ressources/     # Reference docs
└── Templates/         # Templates
```

---

## 🔧 Auto-Documentation Rules

### When to document:

| Action | Obsidian File |
|--------|---------------|
| **Paperclip issue** | `Amens/Paperclip/issues.md` |
| **Agent activity** | `Amens/Agents/{agent-name}.md` |
| **SEO/Audit** | `Amens/Documentation/{topic}.md` |
| **Daily work** | `10-Daily/{date}.md` |
| **Decisions** | `Amens/decisions-log.md` |

---

## 📝 Template Format

```markdown
# {Title}

## Context
{Why this matters}

## Action Taken
{What was done}

## Result
{Outcome}

## Next Steps
{What's next}

---
_Date: {timestamp}_
_Agent: {agent-name}_
``