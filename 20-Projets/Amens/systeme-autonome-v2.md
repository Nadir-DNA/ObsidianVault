# Amens - Système Autonome

## ✅ Setup Complet

### 📁 Architecture

```
~/amens/scripts/
├── daily-spawn.sh          # Cron job - trigger all agents
├── daily-orchestrator.sh   # Alternative orchestrator
└── setup-autonomous.sh     # Setup script
```

---

## 🔄 Comment ça fonctionne

### Quotidien (6:00 AM)

```
Cron → daily-spawn.sh → paperclipai heartbeat run (x8)
                                    ↓
                    ┌───────────────┴───────────────┐
                    ↓               ↓               ↓
                Hunter          Builder          Neo...
                    ↓               ↓               ↓
            Exécute tâche   Exécute tâche   Exécute tâche
                    ↓               ↓               ↓
            Comment issue   Comment issue   Comment issue
                    ↓               ↓               ↓
            Status: done    Status: done    Status: done
```

---

## 📅 Cron Jobs

| Time | Task |
|------|------|
| 06:00 | Amens agents daily spawn |
| Every 2h | E2E tests |
| 10:30 | SMS campaigns |
| 11:00 | Daily report |

---

## 🧪 Test Manuel

```bash
# Test daily spawn
~/amens/scripts/daily-spawn.sh

# Check logs
cat ~/.amens/logs/daily-$(date +%Y%m%d).log

# Trigger specific agent
paperclipai heartbeat run --agent-id d435148a-d7a7-4be6-8425-fdbcfe542189
```

---

## 📊 Monitoring

| Resource | URL |
|----------|-----|
| Paperclip UI | http://127.0.0.1:3100 |
| Logs | ~/.amens/logs/ |
| Cron log | ~/.amens/logs/cron.log |

---

## 🔧 Configuration

### Agents IDs

| Agent | ID |
|-------|-----|
| CEO | fba562e2-918b-4027-9b85-4a40edae496d |
| Hunter | d435148a-d7a7-4be6-8425-fdbcfe542189 |
| Builder | e286d94c-4163-45ba-96a8-241bbc041560 |
| Neo | ab87a72e-c42b-414e-ab87-00e5732e7817 |
| Madmen | 6c67de87-c009-4ef2-9030-453459f9fa8a |
| Writer | 75185c0f-b99d-4ac9-b059-623755347039 |
| CMO | 70e41fee-a682-4216-b877-22d61b972a4e |
| CTO | e713698e-2440-45d6-99fe-e36b84ff2e46 |

---

## ⚠️ Prérequis

1. **Paperclip doit tourner**
   ```bash
   paperclipai run
   ```

2. **OpenClaw Gateway actif**
   - Vérifier: http://127.0.0.1:18789

3. **Issues assignées**
   - Les agents ne travaillent que sur les issues qui leur sont assignées

---

## 🚀 Démarrage

```bash
# 1. Démarrer Paperclip (si pas déjà)
paperclipai run

# 2. Vérifier les issues assignées
curl http://127.0.0.1:3100/api/companies/fe1aef22-3f6f-4b71-914a-2d2c28aedd02/issues

# 3. Tester manuellement
~/amens/scripts/daily-spawn.sh

# 4. Vérifier les logs
tail -f ~/.amens/logs/cron.log
```

---

## 📋 Limitations Actuelles

| Problème | Solution |
|----------|----------|
| Agents timeout (5min) | Augmenter timeout ou simplifier tâches |
| Pas de notification auto | Configurer Telegram bot |
| Agents spawn mode "run" | Pas de sessions persistantes |

---

_Setup: 2026-03-29 23:12_
_Status: Opérationnel_