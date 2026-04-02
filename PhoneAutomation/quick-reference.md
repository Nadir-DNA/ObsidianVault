# Phone Automation - Quick Reference

**Device:** Pixel 4a
**Status:** Prêt quand le téléphone arrive

---

## 🚀 Quick Start (J+4)

```bash
# 1. Brancher le Pixel 4a
# 2. Accepter USB debugging sur le phone
# 3. Lancer:
cd ~/projects/phone-automation
./orchestrator.sh
```

---

## 📋 Scripts Disponibles

| Script | Commande | Usage |
|--------|----------|-------|
| **Orchestrator** | `./orchestrator.sh` | Menu interactif |
| **Setup ADB** | `./scripts/setup-adb.sh` | 1x setup |
| **Instagram Post** | `./instagram/instagram-post.sh <image> <caption>` | Poster |
| **Instagram DM** | `./dm/instagram-dm.sh <message>` | Répondre DM |
| **Single SMS** | `./sms/sms-send.sh <phone> <message>` | 1 SMS |
| **Bulk SMS** | `./sms/sms-bulk.sh <leads.csv>` | Masse |
| **Sync Leads** | `./scripts/sync-agentcrm-leads.sh` | AgentCRM → SMS |

---

## 📨 Cold SMS Workflow

```bash
# 1. Sync leads from AgentCRM
./scripts/sync-agentcrm-leads.sh

# 2. Review leads
cat /tmp/sms_leads_*.csv

# 3. Send bulk SMS (30s delay)
./sms/sms-bulk.sh /tmp/sms_leads_20260403.csv 30

# 4. Check logs
cat ~/projects/phone-automation/sms/sms.log
```

---

## 📸 Instagram Workflow

```bash
# Post single image
./instagram/instagram-post.sh /tmp/promo.jpg "Découvrez Amens! #bienetre"

# Reply to DMs
./dm/instagram-dm.sh "Merci! Je vous réponds vite."
```

---

## ⚠️ Règles SMS

| Règle | Valeur |
|-------|--------|
| **Heure max** | 19:30 |
| **Delay entre SMS** | 30s minimum |
| **Opt-out** | Inclure "STOP" |
| **Jamais le weekend** | Respect prospects |

---

## 🔧 Dépannage

| Problème | Solution |
|----------|----------|
| `adb: device unauthorized` | Accepter sur le phone |
| `adb: device offline` | `adb kill-server && adb start-server` |
| SMS pas envoyé | Vérifier forfait/numéro |
| Instagram crash | Mettre à jour l'app |

---

## 📊 Coûts

| Méthode | Coût/SMS |
|---------|----------|
| **API SMS** | €0.05-0.10 |
| **Pixel 4a** | €0 (forfait inclus) |
| **Économie** | ~€50/1000 SMS |

---

_Created: 2026-03-30_
_Ready for: J+4_