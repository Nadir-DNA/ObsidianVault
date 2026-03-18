# AgentViz - Guide de Déploiement

Application Electron de visualisation 3D des agents avec Babylon.js.

## 🚀 Installation & Lancement Rapide

### Prérequis
- Node.js 18+
- npm

### Installation initiale
```bash
cd /home/nadir/.openclaw/workspace/workspace-agentviz
npm install
npm run dist
```

### Lancement
```bash
# Via le script bootstrap OpenClaw
/home/nadir/.openclaw/workspace/scripts/start-agentviz.sh start

# Ou directement
./workspace-agentviz/release/linux-unpacked/agentviz --no-sandbox
```

## 📦 Livrables M4

| Fichier | Description | Taille |
|---------|-------------|--------|
| `workspace-agentviz/release/linux-unpacked/` | App Electron complète Linux | ~240MB |
| `workspace-agentviz/dist/` | Build Vite (frontend) | ~1MB |
| `scripts/start-agentviz.sh` | Script bootstrap OpenClaw | 4KB |
| `config/heartbeat-agentviz.json` | Config auto-update | 2KB |
| `README-DEPLOY.md` | Ce fichier | - |

## 🖥️ Scripts de Lancement

### Script Bootstrap (start-agentviz.sh)
```bash
# Commandes disponibles
./scripts/start-agentviz.sh start     # Démarrer
./scripts/start-agentviz.sh stop      # Arrêter
./scripts/start-agentviz.sh restart   # Redémarrer
./scripts/start-agentviz.sh status    # Statut
./scripts/start-agentviz.sh build     # Rebuild
./scripts/start-agentviz.sh dev       # Mode dev
```

### Intégration OpenClaw
Le script est conçu pour s'intégrer au bootstrap OpenClaw:
- Vérifie si l'app est buildée
- Gère le PID pour éviter les doublons
- Redirige les logs vers `workspace-agentviz/logs/`
- Supporte --no-sandbox pour Linux

## 🔧 Configuration Heartbeat

Fichier: `config/heartbeat-agentviz.json`

Fonctionnalités:
- ✅ Health check toutes les 5 minutes
- ✅ Auto-restart si crash
- ✅ Surveillance version (package.json)
- ✅ Vérification build présent
- ✅ Notifications Telegram
- 🔄 Auto-update (configurable, désactivé par défaut)

### Activer l'auto-update
```json
{
  "auto_update": {
    "enabled": true,
    "check_interval": "0 2 * * *"
  }
}
```

## 📁 Structure du Projet

```
workspace/
├── workspace-agentviz/          # Source AgentViz
│   ├── electron/
│   │   ├── main.js              # Process principal
│   │   └── preload.js           # Bridge IPC
│   ├── src/                     # React sources
│   ├── dist/                    # Build Vite ⭐
│   ├── release/                 # Build Electron ⭐
│   │   └── linux-unpacked/      # App Linux complète ⭐
│   │       └── agentviz         # Exécutable principal ⭐
│   ├── package.json             # Config electron-builder
│   └── README_DEPLOY.md         # Doc interne
├── scripts/
│   └── start-agentviz.sh        # Script bootstrap ⭐
├── config/
│   └── heartbeat-agentviz.json  # Config heartbeat ⭐
└── README-DEPLOY.md             # Ce fichier ⭐

⭐ = Livrables M4
```

## 🐧 Package Linux (Prioritaire)

### Build manuel
```bash
cd workspace-agentviz
npm run dist:linux
```

### Exécution
```bash
./release/linux-unpacked/agentviz --no-sandbox
```

### Distribution
Pour créer un AppImage portable:
```bash
npm run dist
# Sortie: release/AgentViz-1.0.0.AppImage
```

## 🪟 Package Windows (Si possible)

### Cross-compile depuis Linux
```bash
npm run dist -- --win
```

### Ou build natif Windows
```bash
# Sur Windows avec Node.js installé
npm install
npm run dist
# Sortie: release/AgentViz 1.0.0.exe
```

## ⚠️ Notes Importantes

### Sandbox Linux
L'option `--no-sandbox` est requise pour:
- WSL / conteneurs
- Environnements sans privilèges SUID
- Certaines distributions Linux

### Ports utilisés
- Vite dev: `5173` (développement seulement)
- Electron: pas de port réseau

### Consommation ressources
- RAM: ~150-300MB
- Disk: ~240MB (Electron runtime inclus)
- GPU: Utilise accélération matérielle si disponible

## 🐛 Dépannage

### Erreur SUID sandbox
```bash
# Utiliser le script start-agentviz.sh (ajoute --no-sandbox auto)
./scripts/start-agentviz.sh start

# Ou manuellement
./release/linux-unpacked/agentviz --no-sandbox
```

### Build manquant
```bash
# Rebuild complet
cd workspace-agentviz
npm run dist
```

### Logs
```bash
# Logs runtime
tail -f workspace-agentviz/logs/agentviz.log

# Logs build
npm run dist 2>&1 | tee build.log
```

## 🔒 Sécurité

- IPC sécurisé via preload.js
- Context isolation activée
- Node integration désactivée
--no-sandbox désactivé par défaut en production (si permissions OK)

---
**Status**: M4 ✅ COMPLET  
**Date**: 2026-02-11  
**Version**: 1.0.0
