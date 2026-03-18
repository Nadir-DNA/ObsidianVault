# AgentViz M4 — Heartbeat & Autonomy

## Déploiement

### Livrables créés

| Fichier | Description |
|---------|-------------|
| `config/agentviz-heartbeat.json` | Configuration heartbeat (5 min interval) |
| `scripts/agentviz-watcher.js` | fs.watch sur logs/memory → live-messages.json |
| `scripts/agentviz-restart.sh` | Handler restart auto + log rotation |
| `scripts/agentviz-heartbeat-cron.json` | Job cron pour intégration |

### Installation

```bash
# 1. Rendre scripts exécutables
chmod +x scripts/agentviz-watcher.js scripts/agentviz-restart.sh

# 2. Démarrer le watcher
./scripts/agentviz-restart.sh start

# 3. Vérifier statut
./scripts/agentviz-restart.sh status

# 4. Ajouter au cron OpenClaw (intégration existante)
# Copier le payload de agentviz-heartbeat-cron.json dans ~/.openclaw/cron/jobs.json
```

### Démarrage manuel

```bash
# Démarrer le watcher
node scripts/agentviz-watcher.js

# ou via le handler
./scripts/agentviz-restart.sh start
```

### Surveillance

Le watcher surveille en temps réel :
- `~/.openclaw/logs/agents/` — logs des agents (spawn.log, etc.)
- `~/.openclaw/memory/` — fichiers mémoire
- `~/.openclaw/logs/` — logs généraux

Et met à jour automatiquement :
- `~/.openclaw/workspace-agentviz/live-messages.json`

### Restart auto

Si le watcher crash, le heartbeat le détecte et redémarre via `agentviz-restart.sh restart`.

### Log rotation

Rotation automatique quand `agentviz.log` dépasse 10MB :
- agentviz.log → agentviz.log.1
- agentviz.log.1 → agentviz.log.2
- etc. (max 5 fichiers, compressé)

### WebSocket

Le watcher existant (watcher.js) continue de fonctionner sur le port 8080.
Le nouveau watcher (agentviz-watcher.js) s'assure que live-messages.json est toujours à jour.

## Architecture

```
AgentViz Dashboard
       ↑
   WebSocket (port 8080)
       ↑
  watcher.js (original)
       ↑
live-messages.json ← agentviz-watcher.js (nouveau)
       ↑
   fs.watch
       ↑
~/.openclaw/logs/agents/  ~/.openclaw/memory/
```

## Commandes

```bash
# Statut
./scripts/agentviz-restart.sh status

# Démarrer
./scripts/agentviz-restart.sh start

# Arrêter
./scripts/agentviz-restart.sh stop

# Redémarrer
./scripts/agentviz-restart.sh restart

# Rotation logs manuelle
./scripts/agentviz-restart.sh rotate

# Check santé
./scripts/agentviz-restart.sh check
```

## Intégration Cron

Le job heartbeat runs toutes les 5 minutes via le cron OpenClaw existant.
Configuration: `config/agentviz-heartbeat.json`

---
**M4 terminé** ✅ Heartbeat + Autonomy configurés