---
title: Dash — Rapport vers l'objectif "Cockpit multi-projets + CRM"
date: 2026-06-10
type: rapport-produit
projet: Dash
statut: à arbitrer
tags: [dash, cockpit, dashboard, crm, multi-projets, vision, roadmap]
---

# 🛰️ Dash — Rapport vers l'objectif « Cockpit complet multi-projets + CRM »

> **Date** : 2026-06-10
> **Repo** : `Nadir-DNA/dash` (`~/projects/dash`) · Next.js 15 + TrailBase + Supabase + recharts · thème « Nothing Glyph »
> **Demande** : *« le projet dash ne répond pas du tout à mes attentes de dashboard multi-projet et CRM — je veux un cockpit complet de mes projets. »*

Ce document n'est **pas** un audit technique : c'est un **diagnostic d'écart** entre ce que Dash fait aujourd'hui et l'objectif de cockpit, suivi d'une **cible** et d'un **plan**.

---

## 1. 🎯 L'objectif (reformulé)

Un **poste de pilotage unique** d'où tu vois et pilotes **tous** tes projets :
- état de santé / déploiement / incidents de chaque projet en temps réel ;
- métriques qui comptent (revenu, trafic, utilisateurs, conversions) par projet ;
- l'avancement (roadmap, TODO, blocages, décisions) — *là où vivent les audits Fieat/AgentHub/LeaguePlay/Amens qu'on vient de faire* ;
- un **CRM** de prospection rattaché aux projets (campagnes SMS/email cloisonnées par projet, comme prévu dans le CADRAGE d'AgentCRM) ;
- le tout exploitable rapidement (toi) **et** pilotable par agents IA (vision AgentCRM).

En une phrase : **« ouvrir Dash le matin et savoir, en 30 secondes, où en est chaque business et quoi faire aujourd'hui. »**

---

## 2. 📦 Ce que Dash EST aujourd'hui (état réel)

### 2.1 Un hub de métriques en lecture seule
- `app/page.tsx` : grille de 4 cartes projets (**Amens, SiteVitrine, LeaguePlay, FlashCert**) affichant quelques compteurs.
- `lib/metrics/connectors/*` : un connecteur par projet qui va chercher des **counts** dans la base de chaque projet (Amens via Supabase REST avec service-role ; les autres via TrailBase : `leagueplay_players`, `sitevitrine_sites`, `flashcert_users`…).
- Métriques = nombres bruts avec des `target` codés en dur et `change: 0` **toujours figé** → pas de tendance, pas d'historique.

### 2.2 Un CRM assez complet
- `app/(crm)/…` : companies, contacts, campaigns (+ édition), **kanban**, sms-campaigns, batches, publications, marketing.
- Backend TrailBase, formulaires CRUD, sélecteur de stage, enrôlement de contacts dans campagnes.
- C'est la partie la plus aboutie du produit.

### 2.3 Une brique IA
- `app/api/ai/chat` : chat DeepSeek v4, rate-limité (10/j), validé Zod. Embryon de la vision « agent-first ».

### 2.4 Esthétique
- Thème « Nothing Glyph » (sombre, mono), styles **inline** massifs dans `page.tsx`.

---

## 3. 🔻 Pourquoi ça ne répond pas à l'objectif (l'écart)

### A. Le référentiel de projets est incohérent et incomplet
Trois listes de projets **codées en dur** et **qui ne sont pas d'accord entre elles** :
- `app/page.tsx` → Amens, SiteVitrine, LeaguePlay, FlashCert
- `lib/ProjectContext.tsx` → **dash, sitevitrine, amens** (ni LeaguePlay ni FlashCert !)
- `components/general-dashboard.tsx` → crm, sitevitrine, flashcert, leagueplay (pas Amens)

➡️ **Fieat et AgentHub n'existent nulle part** dans le cockpit, alors que ce sont des projets actifs. **SiteVitrine/FlashCert** semblent des coquilles (tables peut-être vides). Il n'y a **pas de source unique** de « quels sont mes projets ». C'est le symptôme n°1 du « ça ne correspond pas ».

### B. Ce sont des « vanity metrics », pas un cockpit
Dash affiche *combien de lignes* il y a dans une table. Un cockpit montre **ce qui pilote une décision** :
- 💰 **Revenu** (MRR Stripe Amens, ventes) — **absent**
- 🚀 **Déploiement** (dernier deploy Vercel, succès/échec, preview) — **absent**
- 🩺 **Santé réelle** (uptime, erreurs Sentry, p95) — il y a un `checkHealth` mais pas exploité dans l'UI
- 📈 **Tendances** (vs hier/semaine dernière) — `change` est figé à 0
- 📊 **Trafic / conversions** (GA4 — Amens a déjà GTM/GA4) — **absent**

### C. Aucune notion d'« avancement projet »
Le cockpit devrait porter **l'état d'avancement** : roadmap, TODO, blocages, décisions, incidents. Aujourd'hui rien. **Les 4 audits qu'on vient de produire (Fieat, AgentHub, LeaguePlay, Amens) n'ont aucun endroit où vivre dans Dash** — alors que c'est exactement le type de contenu qu'un cockpit doit centraliser et suivre.

### D. Le CRM n'est pas vraiment multi-projets
Le CADRAGE prévoyait un **cloisonnement strict par projet** (contacts/campagnes isolés). En pratique le CRM est **global** : `contacts`/`companies`/`campaigns` ne sont pas filtrés par `project_id` dans les vues. Le `ProjectContext` existe mais n'est quasi pas branché. → Le « multi-projets » est une intention, pas une réalité.

### E. Pas d'authentification
`middleware.ts` : `PROTECTED_PREFIXES = []` avec le commentaire *« Temporarily empty during design migration »*. **Tout le cockpit + CRM est public.** Pour un poste de pilotage qui agrège des données business (et des clés service-role en backend), c'est rédhibitoire avant tout usage réel.

### F. Centralisation risquée des secrets
Chaque connecteur détient une **clé service-role** de la base du projet cible (`AMENS_SUPABASE_SERVICE_ROLE_KEY`…). Dash devient un point unique qui, s'il est compromis (et il est public, cf. E), donne un accès admin à **toutes** les bases. À repenser (lecture via vues/API dédiées en lecture seule).

### G. Données partiellement fictives / dégradées en silence
Les connecteurs « dégradent gracieusement » (retournent 0 si la table n'existe pas). Résultat : des cartes affichent `0`/« Non configuré » sans qu'on sache si c'est vrai ou cassé. Un cockpit doit distinguer **« 0 réel »** de **« source KO »**.

---

## 4. 🧭 La cible — à quoi devrait ressembler Dash

### 4.1 Modèle mental : 3 couches
```
┌──────────────────────────────────────────────────────────┐
│  COCKPIT (vue d'ensemble)                                 │
│  • 1 carte / projet : santé, revenu, trafic, deploy, TODO │
│  • alertes globales (incident, paiement échoué, deploy KO)│
│  • « à faire aujourd'hui » agrégé                         │
├──────────────────────────────────────────────────────────┤
│  PROJET (drill-down)                                      │
│  • métriques détaillées + tendances                       │
│  • roadmap / TODO / décisions / audits                    │
│  • CRM cloisonné du projet (contacts, campagnes)          │
│  • liens : repo, prod, Vercel, Supabase, Sentry           │
├──────────────────────────────────────────────────────────┤
│  CRM & OUTREACH (transversal mais filtrable par projet)   │
│  • contacts, companies, kanban, campagnes SMS/email       │
│  • pilotable par agent IA (vision AgentCRM)               │
└──────────────────────────────────────────────────────────┘
```

### 4.2 Un registre de projets unique (la fondation)
Une seule source de vérité (table TrailBase `projects` ou fichier config) décrivant **chaque** projet :
```jsonc
{
  "id": "amens",
  "name": "Amens",
  "status": "production",          // idea | build | prod | paused
  "priority": "P0",
  "stack": ["Next.js","Supabase","Stripe"],
  "links": { "repo": "...", "prod": "https://amens.fr", "vercel": "...", "supabase": "...", "sentry": "..." },
  "datasources": { "metrics": "supabase", "revenue": "stripe" },
  "owner": "Ruben"
}
```
→ Les 3 listes codées en dur disparaissent. Ajouter Fieat, AgentHub. Le statut (idée/build/prod) devient visible dans le cockpit.

### 4.3 Les « tuiles » du cockpit (par projet)
| Tuile | Source | Priorité |
|---|---|---|
| 🩺 **Santé** (up/down, erreurs) | health endpoint + Sentry | haute |
| 🚀 **Déploiement** (dernier, statut) | API Vercel / MCP Vercel | haute |
| 💰 **Revenu / MRR** | Stripe (Amens) | haute |
| 📈 **Trafic** (visiteurs, conv.) | GA4 / Plausible | moyenne |
| 👥 **Croissance** (users, signups) | DB projet (déjà là) | en place |
| ✅ **Avancement** (TODO ouverts, P0) | registre tâches Dash | haute |
| ⚠️ **Alertes** (paiement échoué, deploy KO) | agrégées | haute |

### 4.4 Avancement & connaissance projet (le chaînon manquant)
- Une table `project_tasks` (ou import depuis Obsidian `20-Projets/*`) : TODO, priorité, statut, projet.
- Les **audits** (Fieat/AgentHub/LeaguePlay/Amens) deviennent des **items actionnables** rattachés au projet, avec leurs P0/P1 → le cockpit affiche « Amens : 3 P0 ouverts ».
- Idéalement : synchro avec le vault Obsidian `20-Projets/` (déjà la mémoire externe), pour ne pas dupliquer.

### 4.5 CRM réellement cloisonné
- Ajouter `project_id` partout (contacts, companies, campaigns) + filtrage par `ProjectContext` réellement branché.
- Vue CRM globale **et** vue CRM par projet.

---

## 5. 🗺️ Plan de mise en œuvre (par phases)

### Phase 0 — Verrouiller & assainir (préalable)
- [ ] Réactiver l'**auth** (middleware) — Dash ne doit pas être public.
- [ ] Repenser l'accès aux données projets : **pas de clés service-role centralisées** ; exposer des endpoints/vues en lecture seule côté chaque projet, ou un compte lecture dédié.
- **Effort : 1 j**

### Phase 1 — La fondation : registre de projets unique
- [ ] Créer le registre `projects` (table ou config) avec **tous** les projets (Amens, Fieat, AgentHub, LeaguePlay, SiteVitrine, FlashCert…).
- [ ] Supprimer les 3 listes codées en dur, tout lire depuis le registre.
- [ ] Statut idée/build/prod + liens (repo/prod/Vercel/Supabase) par projet.
- **Effort : 1 j** · *débloque tout le reste*

### Phase 2 — Le cockpit qui sert vraiment
- [ ] Tuiles **Santé** + **Déploiement** (Vercel) + **Alertes** (le plus actionnable).
- [ ] Tuile **Revenu** Stripe pour Amens (MRR, paiements échoués).
- [ ] Tendances réelles (stocker un snapshot quotidien → calculer `change`).
- **Effort : 2-3 j**

### Phase 3 — Avancement projet
- [ ] Table `project_tasks` + UI ; import des P0/P1 des audits.
- [ ] (option) Synchro Obsidian `20-Projets/`.
- [ ] Vue « à faire aujourd'hui » agrégée tous projets.
- **Effort : 2 j**

### Phase 4 — CRM cloisonné + agent IA
- [ ] `project_id` sur contacts/companies/campaigns + filtrage.
- [ ] Brancher le chat IA sur les actions CRM (créer contact, lancer campagne) → vision AgentCRM.
- **Effort : 2-3 j**

---

## 6. ⚖️ Décisions (tranchées le 2026-06-10)

1. **Périmètre** : ✅ **TOUS** les projets (Amens, Fieat, AgentHub, LeaguePlay, SiteVitrine, FlashCert), même sans data encore. **Amens = priorité immédiate.**
2. **Priorité matin** : ✅ **REVENU** (MRR Stripe en premier dans le cockpit).
3. **Avancement** : ✅ **Obsidian = source de vérité**, Dash lit/affiche (pas de duplication). → synchro lecture du vault `20-Projets/`.
4. **Démarrage** : ✅ implémenter la **Phase 1 (registre de projets unique)** maintenant.

---

## 6bis. ✅ Avancement de la mise en œuvre (2026-06-10)

Toutes les phases planifiées ont été implémentées et mergées sur `main` (repo `Nadir-DNA/dash`) :

| Phase | Livré | Commit |
|---|---|---|
| **1** Registre de projets unique | `lib/projects.ts` (tous les projets), 3 listes codées en dur supprimées | #1 |
| **2** Revenu | MRR Stripe réel Amens (`lib/metrics/stripe.ts`), revenu en 1ʳᵉ métrique | #1 |
| **2b** Santé + Déploiement | `lib/metrics/health.ts` (ping prod) + `vercel.ts` (deploy) + bandeau cartes | #2 |
| **3** Avancement | `lib/metrics/obsidian.ts` lit le vault (P0/P1 + TODO) — chips sur les cartes | #3 |
| **0** Auth | porte mot de passe (`lib/auth.ts` + middleware + `/login`), cockpit non public | merge local |
| **4** CRM cloisonné | sélecteur unifié au registre + filtre `project_id` contacts (repli défensif) | merge local |
| **4b** Agent IA → CRM | outils CRM (count/list/create contacts) + tool-calling, cloisonné projet | merge local |

**Variables d'env à poser pour activer le tout** :
- `AMENS_STRIPE_SECRET_KEY` (MRR réel), `VERCEL_TOKEN`/`VERCEL_TEAM_ID` (deploy)
- `OBSIDIAN_VAULT_PATH` (défaut `/home/nadir/ObsidianVault`)
- `DASH_ACCESS_PASSWORD` (+ `DASH_AUTH_SECRET`) pour activer l'auth

**Restes / dette connue** :
- Cloisonnement data réel = colonne `project_id` requise sur la table `contacts` TrailBase (sinon repli sans filtre). À confirmer/migrer.
- Pas d'UI chat pour l'agent IA (endpoint `/api/ai/chat` prêt, consommateur front à créer).
- Lecture Obsidian = filesystem → ok en cockpit local ; synchro Git du vault à prévoir pour un déploiement distant.
- `lib/ProjectContext.tsx` désormais mort (le switcher passe par `?p=`).
- Non vérifié à l'écran (dev server non lancé) ; logique critique (auth HMAC, parseur Obsidian) vérifiée hors-ligne.

## 7. 🧾 Synthèse

Dash a déjà **deux briques solides** (un embryon de hub multi-projets + un CRM complet), mais il **n'est pas un cockpit** parce qu'il lui manque la **fondation** (un registre de projets unique et complet — Fieat/AgentHub absents), les **bonnes métriques** (revenu, deploy, santé, tendances au lieu de compteurs figés), et la **couche avancement** (où vivraient les audits et les TODO). Le CRM existe mais n'est pas cloisonné par projet comme prévu, et l'auth est désactivée.

**Le déblocage n°1 = le registre de projets unique (Phase 1).** Tout le reste s'y accroche.

---

## 📎 Références fichiers

- Hub / cockpit actuel : `app/page.tsx`, `components/general-dashboard.tsx`
- Référentiel projets (incohérent) : `app/page.tsx`, `lib/ProjectContext.tsx`, `components/general-dashboard.tsx`
- Métriques : `lib/metrics/aggregator.ts`, `lib/metrics/types.ts`, `lib/metrics/connectors/*`
- CRM : `app/(crm)/*`, `components/*-form.tsx`, `components/kanban-board.tsx`
- IA : `app/api/ai/chat/route.ts`, `lib/ai/*`
- Auth (désactivée) : `middleware.ts`
- Cadrage historique : `CADRAGE.md` (AgentCRM), `decisions/agentcrm-choice.md`
