# Daily Sync Setup - Amens

## 🤖 Système Autonome Quotidien

### Schedule

| Time | Task | Script |
|------|------|--------|
| **06:00** | E2E Tests | `daily-spawn.sh` |
| **06:05** | Issue Analyzer | `issue-analyzer.js` |
| **07:00** | Telegram Report | `daily-summary.js` |
| **Monday** | Weekly KPI Review | Manual |

---

## 📁 Scripts

### 1. daily-spawn.sh
**Location:** `~/projects/amens/scripts/daily-spawn.sh`

**Purpose:** Runs E2E tests and captures results

**What it does:**
- Executes `npm run test:qa`
- Saves results to `~/.amens/logs/e2e-results-YYYY-MM-DD.log`
- Logs execution to `~/.amens/logs/daily-sync-YYYY-MM-DD.log`

---

### 2. issue-analyzer.js
**Location:** `~/projects/amens/scripts/issue-analyzer.js`

**Purpose:** Analyzes test failures and creates GitHub issues

**Usage:**
```bash
node ~/projects/amens/scripts/issue-analyzer.js
```

**What it does:**
- Parses E2E test results log
- Extracts failure details
- Creates GitHub issues with `bug`, `e2e`, `auto-generated` labels
- Format: `[AUTO] E2E Test Failed: {test name}`

---

### 3. daily-summary.js
**Location:** `~/projects/amens/scripts/daily-summary.js`

**Purpose:** Generates daily report for Telegram

**Usage:**
```bash
node ~/projects/amens/scripts/daily-summary.js
```

**Report Format:**
```
🦞 Amens Daily Report - DD/MM/YYYY

📊 Tests Run: X
✅ Passed: Y
❌ Failed: Z

🐛 BUGS TO FIX:
#1 - Test "name" failed
   Error: details
   Priority: HIGH
   Reply "GO fix #1" to fix

📈 Stats:
- X/Y tests passing (Z%)
```

---

## ⏰ Cron Configuration

```bash
# Daily sync at 06:00
0 6 * * * /home/nadir/projects/amens/scripts/daily-spawn.sh >> /home/nadir/.amens/logs/cron.log 2>&1
```

**Verify:**
```bash
crontab -l | grep daily-spawn
```

---

## 📂 Log Files

| Log | Location |
|-----|----------|
| E2E Results | `~/.amens/logs/e2e-results-YYYY-MM-DD.log` |
| Daily Sync | `~/.amens/logs/daily-sync-YYYY-MM-DD.log` |
| Daily Report | `~/.amens/logs/daily-report-YYYY-MM-DD.md` |
| Cron | `~/.amens/logs/cron.log` |

---

## 🔧 Manual Testing

### Test daily-spawn.sh
```bash
cd ~/projects/amens
./scripts/daily-spawn.sh
```

### Test issue-analyzer.js
```bash
node ~/projects/amens/scripts/issue-analyzer.js
```

### Test daily-summary.js
```bash
node ~/projects/amens/scripts/daily-summary.js
cat ~/.amens/logs/daily-report-$(date +%Y-%m-%d).md
```

---

## 📋 Checklist

- [x] daily-spawn.sh created
- [x] issue-analyzer.js created
- [x] daily-summary.js created
- [x] Cron job configured (06:00)
- [ ] Telegram bot integration (TODO)
- [ ] "GO fix #X" trigger (TODO)

---

## 🚀 Future Enhancements

### Telegram Integration
- Setup Telegram bot via BotFather
- Add `TELEGRAM_BOT_TOKEN` and `TELEGRAM_CHAT_ID` to `.env`
- Update `daily-summary.js` to send via Telegram API

### Auto-Fix Trigger
- Implement listener for "GO fix #X" replies
- Spawn Builder/Neo agents automatically
- Create PR with fix

### Weekly KPI Review (Monday)
- Aggregate weekly metrics
- Compare vs targets
- Generate insights
- Send to leadership channel

---

_Créé: 2026-03-30 | CEO Agent_
