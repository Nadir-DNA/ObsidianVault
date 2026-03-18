# PLAN DE DÉVELOPPEMENT @teamgame - DASHBOARD AGENT VISUALIZATION

## 🎯 Objectif Global
Créer un dashboard MVP en 4-6 heures pour visualiser les agents travaillant sur les projets en temps réel.

## 👥 Équipe et Rôles

### @Manager (Coordinateur Principal)
- **Responsabilités**: 
  - Coordination @Vision + @Builder + @Architect
  - Validation des spécifications
  - Suivi du planning (4-6h)
  - Handoffs entre agents
- **Première action**: Coordination immédiate avec @Vision

### @Vision (Designer UI/UX)
- **Responsabilités**:
  - Création layout dashboard simple
  - Design avatars statiques (7 agents)
  - Interface planning visualisation
  - Validation avec Nadir
- **Livrable**: Specs UI validées + maquettes

### @Builder (Frontend Developer)
- **Responsabilités**:
  - HTML/JS vanilla (pas de frameworks lourds)
  - Intégration API backend (@Architect)
  - Timeline planning centralisée
  - Clic sur agent = logs modal
- **Livrable**: Dashboard frontend fonctionnel

### @Architect (Backend Developer)
- **Responsabilités**:
  - API endpoint `/api/agents/state`
  - Intégration données PROJETS.md
  - Polling toutes les 30s
  - Format JSON response standardisé
- **Livrable**: API backend opérationnelle

## 📋 Planning Détaillé (4-6 heures)

### Phase 1: Spécifications & Design [1.5h] (9:00-10:30)
#### Tâche 1: Coordination Initiale (30min)
- @Manager → @Vision: Kickoff meeting
- Définir exigences non-négociables:
  - Visualisation planning (QUI fait QUOI à QUEL MOMENT) 
  - Avatars statiques par agent
  - One-click logs par agent

#### Tâche 2: Design UI/UX (1h)
- @Vision: Créer layout simple
  - 7 blocs agents avec avatars
  - Timeline horizontale (9h-18h)
  - Zone centrale planning
  - Boutons d'action (logs, refresh)

#### Tâche 3: Validation Specifications (30min)
- @Manager + @Vision: Revue specs
- Validation Nadir (si disponible)

### Phase 2: Backend Development [2h] (10:30-12:30)
#### Tâche 1: API Endpoint (1h)
- @Architect: 
  - Créer `/api/agents/state`
  - Intégrer données PROJETS.md
  - Format JSON standardisé

#### Tâche 2: Polling Implementation (1h)
- @Architect:
  - Implémenter polling 30s
  - Gestion erreurs
  - Documentation endpoints

### Phase 3: Frontend Development [2h] (12:30-14:30)
#### Tâche 1: Structure HTML (45min)
- @Builder:
  - Grid layout 7 blocs
  - Timeline planning
  - Avatars statiques
  - Zones clicables

#### Tâche 2: Intégration JavaScript (1h15)
- @Builder:
  - Fetch API backend
  - Mise à jour dynamique
  - Modal logs par agent
  - Gestion états (active/waiting/blocked)

### Phase 4: Testing & Déploiement [1h] (14:30-15:30)
#### Tâche 1: Tests Fonctionnels (30min)
- @Manager: Test utilisateur
- @Builder: Corrections bugs
- Validation features critiques

#### Tâche 2: Déploiement (30min)
- @Builder: 
  - Local server setup
  - Accès via localhost
  - Documentation utilisation

## 🎨 Spécifications Techniques

### Backend API
```
Endpoint: GET /api/agents/state
Response:
{
  "timestamp": "2026-02-10T10:30:00Z",
  "agents": [
    {
      "id": "claw",
      "name": "Claw",
      "status": "Active",
      "avatar": "/avatars/claw.png",
      "current_project": "Outbound Prospection",
      "current_task": "Monitoring automatisation",
      "time_until_next": "30m",
      "planning": [
        {"time": "09:00-09:30", "task": "Monitor prospection", "status": "completed"},
        {"time": "09:30-10:00", "task": "Collect metrics", "status": "pending"}
      ]
    }
  ]
}
```

### Frontend Structure
- **Techno**: HTML5, CSS3, Vanilla JavaScript
- **Pas de frameworks**: React/Vue trop lourd pour MVP
- **Responsive**: Adapté différents écrans
- **Performance**: < 100ms update UI

## 📦 Livrables Finaux
1. ✅ Dashboard HTML/JS fonctionnel (localhost:8000)
2. ✅ API backend `/api/agents/state` 
3. ✅ 7 avatars statiques agents
4. ✅ Visualisation planning temps réel
5. ✅ One-click logs par agent
6. ✅ Documentation utilisation

## ⚠️ Risques & Mitigation
### Risque 1: Complexité UI
- **Mitigation**: UI minimaliste, focus sur info essentielle

### Risque 2: Delai API Backend
- **Mitigation**: Mock data pendant dev frontend

### Risque 3: Synchronisation Agents
- **Mitigation**: @Manager coordinateur officiel

## 📈 Success Criteria
- ✅ Development < 6h
- ✅ Planning visualization working
- ✅ Real-time updates ≤ 30s
- ✅ One-click access to logs
- ✅ No framework dependencies

---
*Plan créé par @Manager - Projet @teamgame*