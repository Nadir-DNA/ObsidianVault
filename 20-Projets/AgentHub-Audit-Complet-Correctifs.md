---
title: AgentHub — Audit Complet & Plan de Correctifs
date: 2026-06-10
type: audit
projet: AgentHub
statut: à traiter
tags: [agenthub, audit, securite, tauri, fastapi, ci-cd, i18n, frontend, backend]
---

# 🔍 AgentHub — Audit Complet & Plan de Correctifs

> **Date** : 2026-06-10
> **Dossier** : `~/projects/agenthub` (⚠️ **pas de dépôt Git**)
> **Stack** : Tauri 2 (desktop) · React 19 + Vite + TypeScript · Tailwind 4 · React Router 7 · serveur passerelle Python FastAPI (`localhost:8080`) → pilote le CLI **Hermes** via `subprocess`
> **Produit** : hub d'assistants IA "métier" (Manager, Commercial, Marketing, Judiciaire, Tech&Data) pour artisans/indépendants, packagé en app desktop.

## 🎯 Verdict global

Bonne maquette fonctionnelle (mode démo/mock propre, avatars, wizard d'onboarding, 13 tests verts), mais **encore au stade prototype** :
- **Aucun versionnement Git** (risque #1 — tout peut être perdu)
- Clé API stockée **en clair** dans le localStorage
- Faille de **path traversal** sur la passerelle FastAPI
- Page Settings **entièrement factice** (mock non câblé)
- CSP Tauri désactivée
- 11 erreurs ESLint

---

## 🔴 P0 — CRITIQUE

### 1. Aucun contrôle de version (Git absent)

`~/projects/agenthub` n'est **pas** un dépôt Git (contrairement à Fieat). Aucun historique, aucune sauvegarde, aucun rollback possible.

**Correctif immédiat** :
```bash
cd ~/projects/agenthub
git init
# vérifier le .gitignore : node_modules/, dist/, src-tauri/target/, server/venv/, *.tar.gz
git add -A && git commit -m "Initial commit"
gh repo create Nadir-DNA/agenthub --private --source=. --push
```

### 2. Clé API stockée en clair dans localStorage

- `src/pages/Wizard.tsx:36` : `localStorage.setItem('agenthub-config', JSON.stringify({ metier, agents, apiKey, installed: true }))` — la clé OpenCode Go (`sk-...`) est écrite **en clair**.
- `src/pages/Settings.tsx:91` : champ `defaultValue="sk-xxxx...xxxx"` en dur, `readOnly` (factice).
- **De plus, la clé saisie n'est jamais transmise** à la passerelle ni à Hermes → fonctionnalité morte **et** fuite potentielle.

**Correctif** : pour une app desktop, ne **jamais** stocker un secret dans localStorage (accessible à tout JS injecté). Utiliser le trousseau OS via Tauri :
```bash
# plugin officiel
npm i @tauri-apps/plugin-stronghold   # ou tauri-plugin-keyring
```
```ts
// stocker / lire la clé via l'API sécurisée Tauri, jamais via localStorage
// et la passer à la passerelle au moment de l'appel (header), pas au stockage front
```
Et retirer le `apiKey` de l'objet `agenthub-config`.

### 3. Path traversal sur la passerelle FastAPI

`server/gateway.py:82` : `profile_path = PROFILES_DIR / profile` où `profile` vient directement de l'URL (`/chat/{profile}`, `/profiles`, `/history/{profile}`). Une valeur comme `../../autre` sort du dossier prévu, puis est passée à `hermes --profile {profile}` (`gateway.py:91`).

**Correctif** : valider contre une liste blanche (les 5 profils connus) :
```python
ALLOWED_PROFILES = {"manager", "commercial", "marketing", "judiciaire", "techdata"}

@app.post("/chat/{profile}")
async def chat(profile: str, msg: ChatMessage):
    if profile not in ALLOWED_PROFILES:
        raise HTTPException(status_code=400, detail="Profil invalide")
    ...
```
(idem sur `/history/{profile}`).

### 4. Argument injection vers le CLI Hermes

`server/gateway.py:91` : le message utilisateur est passé comme **argument positionnel** au CLI :
```python
subprocess.run(["hermes", "--profile", profile, "--no-interactive", "--output", "json", msg.message], ...)
```
Pas d'injection shell (bien, liste d'args), mais un message commençant par `-` peut être interprété comme un **flag** Hermes, et un message géant n'est pas borné.

**Correctif** :
1. Séparer les options des données avec `--` :
   ```python
   ["hermes", "--profile", profile, "--no-interactive", "--output", "json", "--", msg.message]
   ```
   ou mieux : passer le message via **stdin** (`input=msg.message`, sans le mettre en argv).
2. Borner la taille : rejeter `len(msg.message) > 4000`.

### 5. CSP Tauri désactivée

`src-tauri/tauri.conf.json:23` : `"security": { "csp": null }`. Aucune politique de sécurité de contenu → si du contenu distant ou une réponse IA contenant du HTML est rendu, surface XSS.

**Correctif** : définir une CSP restrictive autorisant uniquement le local + la passerelle :
```json
"security": {
  "csp": "default-src 'self'; connect-src 'self' http://localhost:8080; img-src 'self' data: asset:; style-src 'self' 'unsafe-inline'"
}
```

---

## 🟠 P1 — MAJEUR

### 6. Page Settings entièrement factice (trompeuse)

`src/pages/Settings.tsx` : **rien n'est câblé** —
- sélecteur de modèle IA (l.61) : aucun `onChange`, aucune persistance
- clé API (l.88) : `readOnly`, valeur factice, bouton "Modifier" sans handler
- usage `342 / 5000` (l.10) : **codé en dur**
- champs Compte (Prénom/Métier/Email l.201-215) : non liés à un state
- boutons "Déconnecter" / "Sauvegarder" (l.220-225) : **aucun `onClick`**

**Correctif** : soit câbler ces champs (state + persistance sécurisée + vrai compteur d'usage côté passerelle), soit les masquer derrière un flag "à venir" pour ne pas induire l'utilisateur en erreur.

### 7. Versionnage incohérent (4 valeurs différentes)

- `package.json` → `0.0.0`
- `src-tauri/tauri.conf.json` → `0.1.0`
- `server/gateway.py` → `1.1.0`
- `Settings.tsx:71` UI → `1.0.0` (en dur)

**Correctif** : source unique de vérité (ex. `package.json`), injectée au build front (`import.meta.env`) et lue par la passerelle. Aligner `tauri.conf.json`.

### 8. Persistance des conversations absente

`server/gateway.py:138` (`/history/{profile}`) renvoie `{"messages": []}` — stub `TODO`. Les conversations ne sont jamais sauvegardées ; au rechargement, tout repart du message d'accueil (`Agent.tsx:55`).

**Correctif** : persister l'historique (SQLite locale côté passerelle, ou store Tauri) et l'exposer via `/history`.

### 9. Routing incompatible build Tauri

`src/App.tsx:10` : `BrowserRouter`. En build Tauri (protocole `tauri://`/`file://`), `BrowserRouter` casse les liens profonds et le rechargement.

**Correctif** : utiliser `HashRouter` (ou `createMemoryRouter`) pour une app desktop empaquetée.

### 10. Navigation par rechargement complet

- `src/pages/Hub.tsx:61` : `handleAddAgent` fait `window.location.href = '/wizard'`
- `Hub.tsx:127` : `to={... : '#'}` pour les agents inactifs

→ rechargement complet de la WebView (flash blanc, perte d'état) au lieu de `useNavigate()`.

**Correctif** :
```ts
const navigate = useNavigate()
const handleAddAgent = () => navigate('/wizard')
```

### 11. Qualité — 11 erreurs ESLint

- `src/services/hermes.ts:52,106` : `any` sur `data.profiles.map((p: any) ...)` → typer les réponses de la passerelle (interfaces partagées).
- `src/pages/Hub.tsx:47` (warning) : `setState()` directement dans un `useEffect` → dérouler la logique ou `useMemo`.
- `src/services/mock-hermes.ts:47,90` : params inutilisés (`_content`, `_agentId`).

**Correctif** : `npm run lint -- --fix` pour le trivial, typer les réponses HTTP pour les `any`.

---

## 🟡 P2 — WORKFLOW / OUTILLAGE

### 12. Aucune CI

Pas de `.github/workflows`. Une fois Git en place, ajouter :
```yaml
name: CI
on: [push, pull_request]
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: '20', cache: 'npm' }
      - run: npm ci
      - run: npm run lint
      - run: npm test
      - run: npm run build
```
(Le build Tauri natif peut rester en job séparé/manuel.)

### 13. Robustesse de la passerelle

- `server/gateway.py:21` : `allow_credentials=True` inutile (pas d'auth par cookie) — retirer.
- Pas de limite de taux ; bien que locale, ajouter un garde-fou simple par profil.
- `start_server.py` installe les deps au premier lancement via venv — OK, mais documenter la dépendance au CLI `hermes` dans le PATH (sinon mode démo permanent).

### 14. Versions de dépendances "futures"

`package.json` épingle des versions très en avance (React 19.2.6, Vite 8, TS 6, ESLint 10, lucide 1.17). À vérifier qu'elles existent réellement et sont stables avant un build de prod, sinon figer sur des versions LTS connues.

---

## 🌍 BILINGUISME FR / EN (à confirmer comme objectif)

> Pour Fieat tu voulais FR **et** EN. Si c'est aussi le cas pour AgentHub, voici le plan. **Aucune i18n n'existe ici** — tout est en français codé en dur.

1. Installer une lib légère : `npm i react-i18next i18next`.
2. Externaliser **toutes** les chaînes en dur (elles sont nombreuses) :
   - `src/services/renames.ts` : `AGENT_META` (desc, title, prompts, labels) — le plus gros volume.
   - `Wizard.tsx` : étapes, `METIERS`, `AGENTS`, boutons.
   - `Settings.tsx` : tous les libellés et options de `<select>`.
   - `Agent.tsx` : message d'accueil (`Bonjour ! Je suis ...`), bannière démo, `TOOLS_AVAILABLE`, `CRONS_DEFAULT`, messages d'erreur.
   - `Hub.tsx` : titres, stats.
3. **Passerelle** : renvoyer des **codes d'erreur** (`PROFILE_NOT_FOUND`, `HERMES_TIMEOUT`…) plutôt que des messages FR figés (`gateway.py` : « Profile non trouvé », « Hermes timeout… ») → traduction côté front.
4. **Sortie de l'IA** : passer la langue choisie dans le `ChatMessage` et l'injecter dans le prompt Hermes (« Réponds en français/anglais »).
5. Sélecteur de langue dans Settings + persistance (store sécurisé, pas localStorage pour le reste).

---

## 🟢 P3 — UX / UI / DESIGN

- **Styles inline partout** (`style={{ ... }}` sur quasiment chaque élément) → maintenabilité et perf médiocres. Migrer vers des classes Tailwind / variables CSS centralisées (le thème orange `--orange-*` est déjà en CSS vars, capitaliser dessus).
- Pas d'`ErrorBoundary` ni d'états de chargement hors chat (le Hub affiche des stats à 0 / mock sans skeleton).
- Stats du Hub **factices** (`Tâches planifiées = activeCount * 2`, `Requêtes IA = 0` en dur) — à brancher sur de vraies données ou retirer.
- **Points forts à conserver** : détection auto serveur/mock très propre (`services/index.ts`), bannière "Mode démo" honnête (`Agent.tsx:148`), wizard d'onboarding clair, avatars d'agents soignés, tests unitaires présents (mock + renames).

---

## 📋 Plan d'action priorisé

| Priorité | Action | Effort |
|---|---|---|
| **P0** | `git init` + dépôt distant privé + `.gitignore` propre | 15 min |
| **P0** | Sortir la clé API du localStorage → trousseau OS (Tauri) ; retirer le faux champ Settings | 0,5 j |
| **P0** | Liste blanche des profils (path traversal) + `--`/stdin pour le message Hermes + borne de taille | 2 h |
| **P0** | Définir une CSP Tauri restrictive | 30 min |
| **P1** | Câbler ou masquer la page Settings (modèle, clé, usage, compte, boutons) | 1 j |
| **P1** | Aligner le versionnage (source unique) ; persister l'historique des conversations | 0,5 j |
| **P1** | `HashRouter` ; remplacer `window.location.href` par `navigate()` | 1 h |
| **P1** | Corriger les 11 erreurs ESLint (typer les réponses passerelle) | 2 h |
| **P2** | CI lint/test ; retirer `allow_credentials` ; documenter dépendance CLI Hermes | 0,5 j |
| **P2** (opt) | i18n FR/EN si objectif confirmé | 1 j |
| **P3** | Migrer les styles inline → Tailwind/CSS vars ; ErrorBoundary ; vraies stats Hub | 1-2 j |

---

## 📎 Références fichiers

- Passerelle : `server/gateway.py`, `server/start_server.py`, `server/requirements.txt`
- Services front : `src/services/hermes.ts`, `src/services/index.ts`, `src/services/renames.ts`, `src/services/mock-hermes.ts`
- Pages : `src/App.tsx`, `src/pages/Hub.tsx`, `src/pages/Agent.tsx`, `src/pages/Settings.tsx`, `src/pages/Wizard.tsx`
- Tauri : `src-tauri/tauri.conf.json`, `src-tauri/src/lib.rs`, `src-tauri/capabilities/default.json`
