# PROJETS.md - Mise à jour

### Projet: @teamgame - OpenClaw Agent Dashboard (MVP Lean)

**📊 Météo du Projet**
- Status: ⏳ Init (En attente GO de Nadir demain)
- Start Date: 2026-02-11 (demain)
- Target Date: 2026-02-12 (2 jours, 4-6h de dev)
- Priority: 🟡 High (non-business critical, mais UX important pour Nadir)
- Trigger: Nadir donne GO sur message "@teamgame"

**👥 Équipe Assignée**
- @Manager + @Vision: Specs collaboratives & Consignes pour équipe - État: ✅ Assigné demain
- @Builder: Frontend HTML/JS + Intégration API - État: ⏳ Waiting consignes
  - Skills: git, docker, github, docker-compose, github-action-gen
- @Architect: Backend API + Agents state integration - État: ⏳ Waiting consignes
  - Skills: playwright-browser-automation
- @Scaler: Analytics & Reporting - État: ✅ Skills installés
  - Skills: analytics, analytics-tracking
- @Claw: Gestion de fichiers & coordination - État: ✅ Git installé
  - Skills: git
- @Innovator: Veille & idées - État: ✅ Prêt
  - Skills: (aucune spécifique requise)

**📎 Non-Négociables (Requirements Critiques)**
✅ **Planning de visualisation**: QUI fait QUOI à QUEL MOMENT
- Timeline des agents active (9h00-18h00)
- Qui travaille sur quel projet en temps réel
- Duration estimée par tâche
- Prochaine action de chaque agent

**📋 Planning Séquentiel (Target: 4-6h total)**

#### Préparation Spec Collaborative [Demain, après GO "@teamgame"]
- [Heure TBD] - @Manager + @Vision: Spécifications collaboratives
  - Réfléchir ensemble sur layout et avatars statiques
  - Définir structure API endpoint (@Architect inputs)
  - Préparer consignes détaillées pour @Builder (frontend) et @Architect (backend)

#### Phase 1: Spécifications & Design [1.5h]
- [Heure TBD] - @Vision: Créer layout simple + avatars statiques (7 agents)
- [Heure TBD] - @Manager: Valider design avec Nadir
- [Heure TBD] - @Manager → @Builder + @Architect: Transmission consignes détaillées

#### Phase 2: Backend - Agents State Integration [2h]
- [Heure TBD] - @Architect: Créer API endpoint pour états agents
  - Source: PROJETS.md pour plannings actifs
  - Output: JSON avec {agent, status, current_project, next_action, time_estimate}
- [Heure TBD] - @Architect: Implement polling/endpoint (toutes les 30s)

#### Phase 3: Frontend - Dashboard HTML [2h]
- [Heure TBD] - @Builder: Créer page HTML/JS simple
  - 7 blocs agents avec avatars statiques
  - Timeout de "dernière activité" sur chaque bloc
  - Affichage planning central (Timeline visualisation) ← **NON-NÉGOCIABLE**
- [Heure TBD] - @Builder: Intégrer API backend
  - Polling toutes les 30s
  - Mise à jour live des infos agents
  - Clic sur agent = logs dans nouvelle fenêtre (ou modal)

#### Phase 4: Testing & Deployment [0.5h]
- [Heure TBD] - @Manager: Test sur navigateur
- [Heure TBD] - @Builder: Fix bugs mineurs
- [Heure TBD] - @Manager: Livraison à Nadir (projet @teamgame complet)

**🚧 Points de Blocage**
🚧 **STATUS: ATTENT GO DE NADIR DEMAIN**

1. ⏳ Trigger: Nadir tape message "@teamgame" pour démarrer le projet
   - Impact: Bloque tout le planning jusqu'à GO
   - Responsible: Nadir
   - Est. Resolution: 2026-02-11 (demain, heure TBD)

**📈 Avancement**
- Completed: 0%
- On Schedule: Pending specs validation
- ETA pour completion: 2 jours (2026-02-12)

**🎯 OKRs**
- KPI 1: Planning visualization working (QUI fait QUOI à QUEL MOMENT)
- KPI 2: Real-time agent states update (≤ 30s delay)
- KPI 3: One-click access to logs/reporting par agent
- KPI 4: Development time < 6h total

**💬 Handoffs**
- @Manager (specs) → @Vision (UI) → @Manager (validation)
- @Manager (validated specs) → @Architect (backend API)
- @Architect (API endpoint) → @Builder (frontend)
- @Builder (dashboard) → @Manager (testing)

**📝 Notes / Decisions**
- Decision: MVP lean PAS version jeu vidéo complète (éviter 80h dev)
- Non-négociable: Planning visualization must be core feature (QUI fait QUOI à QUEL MOMENT)
- Tech stack: HTML/JS vanilla + simple API endpoint (pas heavy frameworks)
- Avatars: Statis images (pas animations 3D complex)
- **Workflow collaboratif:** @Manager + @Vision préparent les consignes ensemble → puis transmission à @Builder + @Architect au GO
- **Trigger:** Nadir tape "@teamgame" pour démarrer le projet demain

---

## Tech Stack Suggéré pour MVP

### Backend
- **Endpoint API**: Simple REST endpoint `/api/agents/state`
- **Source data**: PROJETS.md + session status tracking
- **Format**: JSON response

```json
{
  "agents": [
    {
      "id": "claw",
      "name": "Claw",
      "avatar": "avatar-claw.png",
      "status": "Active",
      "current_project": "Outbound - Workflow Prospection E2E",
      "current_task": "Monitor prospection automatique",
      "last_activity": "2026-02-10T08:30:00Z",
      "next_action": "Collecte metrics (09:00-09:30)",
      "time_until_next": "30m",
      "planning": [
        {"time": "08:00-08:30", "task": "Monitor prospection", "project": "Outbound"},
        {"time": "09:00-09:30", "task": "Collecte metrics", "project": "Outbound"}
      ]
    }
  ]
}
```

### Frontend
- **Frameworks**: Aucun (HTML/JS vanilla)
- **Layout**: Grid simple avec 7 blocs agents
- **Visual planning**: Timeline horizontale (9h00-18h00)
- **Polling**: `setInterval` 30s pour fetch API
- **Avatars**: Images statiques (7 PNG/JPG, une par agent)

### Deployment
- **Hosting**: Local serveur (ou Cloudflare Pages si besoin)
- **URL**: `http://localhost:8000/dashboard` (ou similaire)

---

**MAINTENU PAR: @Manager**
**STATUT: Specs en attente validation Nadir**
**SKILLS INSTALLÉES:**
- @Builder: git, docker, github, docker-compose, github-action-gen
- @Architect: playwright-browser-automation
- @Scaler: analytics, analytics-tracking
- @Claw: git