# Amens - Agent Instructions System

## ✅ Configuration Complète

### 📁 Fichiers d'instructions:

| Agent | Path |
|-------|------|
| 🎯 Hunter | `~/.openclaw/workspace/agent-instructions/hunter.md` |
| 📱 Madmen | `~/.openclaw/workspace/agent-instructions/madmen.md` |
| 💻 Builder | `~/.openclaw/workspace/agent-instructions/builder.md` |
| 🔧 Neo | `~/.openclaw/workspace/agent-instructions/neo.md` |
| 🛡️ CTO | `~/.openclaw/workspace/agent-instructions/cto.md` |
| 📊 CMO | `~/.openclaw/workspace/agent-instructions/cmo.md` |
| 📝 Writer | `~/.openclaw/workspace/agent-instructions/writer.md` |
| 👑 CEO | `~/.openclaw/workspace/agent-instructions/ceo.md` |

---

## 🔧 Metadata Paperclip

**Chaque agent a maintenant dans son metadata:**

```json
{
  "instructions": "Read ~/.openclaw/workspace/agent-instructions/{agent}.md before executing any task.",
  "critical_rules": {
    "no_prod_without_approval": true,
    "promo_code": "BIENVENUE3 = 3 months free for new pros"
  }
}
```

---

## 📋 Workflow d'Exécution

### Avant (problème):
```
Wake → See issue → "No action required" → Sleep
```

### Après (solution):
```
Wake → Read instructions → See issue → EXECUTE → Comment → Done
```

---

## 🎯 Exemple: Hunter Task

**Issue:** "[Hunter] Week 1: Find 5 Paris spas"

**Instructions lues:**
1. web_search "spas Paris bien-être"
2. Qualifie chaque résultat
3. Crée leads dans AgentCRM
4. Commente avec résultats
5. Status: done

---

## ⚠️ Note Importante

**Paperclip doit inclure les metadata dans le heartbeat pour que les agents voient les instructions.**

Si ce n'est pas le cas, les instructions sont disponibles mais pas automatiquement injectées.

---

_Configured: 2026-03-29 22:45_