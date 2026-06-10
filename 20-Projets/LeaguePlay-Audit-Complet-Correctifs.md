---
title: LeaguePlay — Audit Complet & Plan de Correctifs
date: 2026-06-10
type: audit
projet: LeaguePlay
statut: à traiter
tags: [leagueplay, audit, securite, anti-cheat, trailbase, capacitor, nextjs, i18n, frontend]
---

# 🔍 LeaguePlay — Audit Complet & Plan de Correctifs

> **Date** : 2026-06-10
> **Dossier** : `~/projects/leagueplay` (Git OK — repo `Nadir-DNA/leagueplay`)
> **Stack** : Next.js 16 (`output: export` statique) · React 19 · Zustand · Tailwind 4 · Framer Motion · Capacitor 8 (Android/iOS) + Capgo OTA · backend **TrailBase** (`localhost:4000`)
> **Produit** : app de ligue de foot amateur — classement ELO entre joueurs, organisation de matchs, validation des résultats, partage WhatsApp.

## 🎯 Verdict global

Le produit est **bien plus avancé** que Fieat/AgentHub : Git en place, vrai backend (TrailBase), auth fonctionnelle, logique ELO propre, UI soignée. **Mais** il y a un défaut d'architecture **fatal pour une app de classement compétitif** : tout le calcul ELO et l'écriture des scores se font **côté client**, sans autorité serveur. C'est le point n°1 à régler — sinon le classement n'a aucune valeur (triche triviale).

---

## 🔴 P0 — CRITIQUE

### 1. Le classement est entièrement manipulable côté client (anti-triche absent)

C'est **le** problème central. Le calcul ELO et la persistance sont faits dans le navigateur, puis écrits directement dans la base via l'API record de TrailBase :

- `src/lib/store.ts:414` (`validateScore`) : `client.records("players").update(player.id, { elo: player.elo, wins: ..., ... })` — le client décide du nouvel ELO et **l'écrit pour n'importe quel `player.id`**.
- `src/lib/store.ts:653` (`confirmMatch`) : idem, écrit l'ELO du joueur courant.
- `src/lib/store.ts:316` et `:511` : le K-factor, le score attendu, le delta — **tout** est calculé en JS local.
- `src/app/score/page.tsx:153` : les scores sont de simples `<input type="number">` non bornés (on peut saisir `999`, ou négatif).

➡️ Conséquences : n'importe quel utilisateur, via la console ou en rejouant la requête, peut se mettre à 9999 ELO, dégrader un rival, inventer des matchs. **Le concept même de ligue classée s'effondre.**

**Correctif (refonte nécessaire)** :
1. **Déplacer le calcul ELO côté serveur.** TrailBase permet des règles d'accès SQL et des hooks/endpoints. L'ELO ne doit JAMAIS être writable par le client. Le client envoie *un résultat de match* (scores, buts, votes MVP) ; le serveur recalcule l'ELO de tous les joueurs et écrit les `players`.
2. **Verrouiller les règles d'accès TrailBase** (cf. point 2) : `players.elo/wins/rank/...` en **lecture seule** pour les clients, écriture réservée au backend.
3. **Validation multi-parties** : un match ne devient "completed" (et n'impacte l'ELO) qu'après confirmation par X joueurs des deux équipes — la logique `pendingMatches`/`confirmMatch` existe déjà côté UI, mais doit être **arbitrée par le serveur**, pas par le client qui s'auto-confirme.
4. **Borner et valider les entrées** (scores ≥ 0, cohérence buts/score, un seul MVP, joueurs distincts) côté serveur.

### 2. Règles d'accès TrailBase absentes du repo

Aucun dossier `traildepot/` ni config TrailBase versionnée. On ne peut pas vérifier les **access rules** (l'équivalent des règles Firestore). Or toute la sécurité du point 1 en dépend.

**Correctif** : versionner la config TrailBase (schéma des tables + access rules) dans le repo. Règles cibles :
- `players` : `read` = tous (classement public) ; `update` = **backend only** sur les colonnes de score (elo, rank, wins, losses, matches_played, goals, mvps) ; le joueur peut au plus éditer son `pseudo`/`avatar`.
- `matches` / `match_players` : `create` par un participant authentifié ; les champs `elo_delta`, `confirmed` non falsifiables (calculés serveur).
- Empêcher un joueur de confirmer à la place d'un autre (`player_id == auth.user.id`).

### 3. `allowMixedContent: true` sur Android

`capacitor.config.ts` : `android.allowMixedContent: true` autorise le chargement de ressources HTTP non sécurisées dans la WebView → risque MITM/injection.

**Correctif** : passer à `false` et servir tout en HTTPS (le `NEXT_PUBLIC_TRAILBASE_URL` de prod doit être en `https://`, pas `http://localhost`).

### 4. Pas de garde d'authentification sur les routes

Les pages (`/home`, `/score`, `/classement`, `/profil`, `/validations`) sont des composants client qui s'appuient sur le store mais ne vérifient pas la session. En statique (`output: export`), tout est servable ; l'accès aux données dépend uniquement de TrailBase. Si un utilisateur non connecté arrive, le store retombe sur les **mocks** (`src/lib/store.ts:187`) → données fictives affichées comme réelles.

**Correctif** : un guard (redirection vers `/auth` si `!user && !loading`) au niveau layout, et ne jamais présenter les mocks comme des données réelles en prod (cf. point 9).

---

## 🟠 P1 — MAJEUR

### 5. Données mock mélangées aux données réelles

`src/lib/store.ts:185-198` initialise le store avec des **mocks** (`mockPlayers`, `leaderboard`, `currentUser`…). Si `loadFromTrailBase` échoue (`:260`), on garde silencieusement les mocks (`isRealData` reste `false`) mais l'UI ne le signale pas.

**Correctif** : en prod, ne pas initialiser avec des mocks (ou les garder derrière un flag `DEV`). Afficher un état d'erreur/chargement explicite si TrailBase est injoignable, au lieu de fausses données.

### 6. Bug logique dans `confirmMatch`

`src/lib/store.ts:607` :
```ts
.filter((p) => state.pendingMatches.some((pm) => pm.matchId === matchId) || true)
```
Le `|| true` rend le `.filter` **toujours vrai** → code mort qui trahit une intention non aboutie. À nettoyer/corriger (et ESLint signale `p` inutilisé l.607).

### 7. `eloDelta` figé au moment de l'enregistrement

Dans `recordMatchResult` (`:511`), le delta ELO est calculé à la création du match puis stocké (`elo_delta`) et **réappliqué tel quel** à la confirmation (`confirmMatch:591` : `oldElo + pending.eloDelta`). Si l'ELO du joueur a changé entre-temps (autre match confirmé avant), le delta est obsolète → incohérences de classement. (Encore une raison de calculer à la confirmation, côté serveur.)

### 8. Qualité ESLint + config de lint trop large

- `src/lib/store.ts:142,143,168,685` : `any` sur les types de réponse TrailBase → définir des interfaces de records.
- `auth.tsx:177,237` : directives `eslint-disable` désormais inutiles → retirer.
- ⚠️ `npm run lint` remonte **28 000+ problèmes** : ESLint scanne visiblement `dist/` (build statique exporté). Ajouter `dist/` aux ignores ESLint pour que le lint soit exploitable.

### 9. Versions de dépendances incohérentes/avancées

`next 16.2.4`, `react 19.2.4`, `lucide-react ^1.14.0`, `@capacitor/* ^8.x`, `trailbase ^0.12.1`. Vérifier que ces versions existent et sont stables avant un build de prod (notamment Capacitor 8 + Next 16 en export statique). Documenter la version min de TrailBase requise.

---

## 🟡 P2 — WORKFLOW / OUTILLAGE

### 10. Aucune CI ni test

Pas de `.github/workflows`, **aucun test** (la logique ELO de `src/lib/elo.ts` est pure et critique → cible idéale pour des tests unitaires).
**Correctif** :
- Tests unitaires sur `elo.ts` (rangs, deltas, plancher à 100, nuls) et sur les helpers de stats.
- Workflow CI : `npm ci && npm run lint && npm run build` (+ tests).

### 11. OTA Capgo : valider la chaîne de mise à jour

`auth.tsx:56` + `capacitor.config.ts` : `CapacitorUpdater autoUpdate: true`. S'assurer que les bundles OTA sont **signés** et que la clé/canal est configurée (sinon risque de push de bundle non vérifié). Le listener `updateAvailable` est vide (`auth.tsx:58-64`) — soit l'implémenter, soit s'appuyer pleinement sur l'auto-update et retirer le code mort.

### 12. Build statique + backend distant

`next.config.ts` : `output: "export"` (pur statique, pas de SSR/route API). Donc **aucune logique serveur côté Next** : tout l'arbitrage anti-triche (point 1) devra vivre dans **TrailBase** (hooks/endpoints) ou un petit service dédié. À acter dans l'architecture.

---

## 🌍 BILINGUISME FR / EN (à confirmer)

> Comme pour Fieat tu voudras peut-être FR **et** EN. **Aucune i18n ici**, tout est en français en dur.

- Chaînes en dur partout : pages (`score`, `validations`, `auth`, `onboarding`, `home`, `profil`, `classement`), messages d'erreur de `auth.tsx` (« Erreur de connexion », « Trop de tentatives… »), message WhatsApp généré (`store.ts:468`), rangs ELO (Bronze/Silver… sont des termes propres, OK).
- **Plan** : `next-intl` (adapté App Router) ou `react-i18next`. Externaliser les libellés ; garder le **message WhatsApp** traduisible selon la langue du créateur.
- Messages d'erreur backend/TrailBase : mapper sur des codes traduits côté front.

---

## 🟢 P3 — UX / UI / DESIGN (points forts à conserver + ajustements)

- **Très bon niveau visuel** : thème sombre cohérent (`#0E0E0E` / accent `#FF1744`), Framer Motion, composants UI maison propres, fontes display/mono. À garder.
- `score/page.tsx:153` : `<input type="number">` sans bornes ni validation visuelle → ajouter min=0, garde-fous, et empêcher un joueur d'être dans les 2 équipes.
- `score/page.tsx:61` : lieu (`UrbanSoccer Paris 15`) et format (`5v5`) **codés en dur** dans l'enregistrement → les rendre éditables.
- Pas d'`ErrorBoundary` ni de skeletons de chargement (le store bascule mock↔réel sans transition visible).
- `console.*` : 9 occurrences en prod → router vers un logger ou retirer pour le build natif.

---

## 📋 Plan d'action priorisé

| Priorité | Action | Effort |
|---|---|---|
| **P0** | **Déplacer le calcul ELO + l'écriture des scores côté serveur** (TrailBase hooks/endpoints) — le client ne soumet qu'un résultat | 2-3 j |
| **P0** | Versionner + verrouiller les **access rules TrailBase** (`players` score = backend only) | 1 j |
| **P0** | `allowMixedContent: false` + TrailBase prod en HTTPS | 1 h |
| **P0** | Guard d'auth (redirection `/auth`) ; ne pas afficher les mocks comme réels | 0,5 j |
| **P1** | Corriger `confirmMatch` (`|| true`) + recalcul du delta à la confirmation | 0,5 j |
| **P1** | Retirer les mocks de l'init du store en prod ; état d'erreur si TrailBase KO | 0,5 j |
| **P1** | Typer les réponses TrailBase (supprimer les `any`) ; ignorer `dist/` dans ESLint | 0,5 j |
| **P2** | Tests unitaires `elo.ts` + CI lint/build/test | 0,5 j |
| **P2** | Sécuriser/finaliser la chaîne OTA Capgo (signature, listener) | 0,5 j |
| **P2** (opt) | i18n FR/EN si objectif confirmé | 1 j |
| **P3** | Validation des inputs score, lieu/format éditables, ErrorBoundary, retrait des `console` | 0,5 j |

---

## 📎 Références fichiers

- Cœur logique : `src/lib/store.ts` (ELO + persistance), `src/lib/elo.ts` (calcul pur)
- Auth/backend : `src/lib/auth.tsx`, `src/lib/trailbase.ts`, `src/lib/capgo.ts`
- Pages : `src/app/score/page.tsx`, `src/app/validations/page.tsx` + `confirm`, `src/app/auth/page.tsx`, `src/app/onboarding/page.tsx`, `src/app/{home,classement,profil}/page.tsx`
- Config : `capacitor.config.ts`, `next.config.ts`, `eslint.config.mjs`, `.env` (`NEXT_PUBLIC_TRAILBASE_URL`)
- Données : `src/data/mock.ts`, `src/types/index.ts`
