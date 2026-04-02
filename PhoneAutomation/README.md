# Phone Automation - Pixel 4a

**Device:** Google Pixel 4a
**Purpose:** Instagram, DM, SMS automation

---

## 🔧 Setup (1x)

### 1. Activer USB Debugging

Sur le Pixel 4a:
```
Settings → About phone → Tap "Build number" 7x
Settings → System → Developer options → USB debugging ON
```

### 2. Brancher au PC

```bash
# Vérifier connexion
adb devices

# Résultat attendu:
# List of devices attached
# <device_id>    device
```

### 3. Autoriser ADB

Sur le phone, accepter "Allow USB debugging"

---

## 📁 Structure

```
~/projects/phone-automation/
├── instagram/       # Auto-post Instagram
├── dm/              # Auto-reply DM
├── sms/             # Cold SMS
├── scripts/         # Scripts utilitaires
└── config.json      # Configuration
```

---

## 🚀 Scripts Disponibles

| Script | Fonction |
|--------|----------|
| `setup-adb.sh` | Configuration ADB |
| `instagram-post.sh` | Poster sur Instagram |
| `instagram-dm.sh` | Répondre aux DM |
| `sms-send.sh` | Envoyer SMS |
| `sms-bulk.sh` | SMS en masse |
| `orchestrator.sh` | Orchestrateur principal |

---

## ⚠️ Prérequis

- [ ] Pixel 4a reçu
- [ ] Câble USB
- [ ] SIM avec forfait SMS
- [ ] Instagram installé sur le phone
- [ ] ADB installé sur PC

---

_Created: 2026-03-30_