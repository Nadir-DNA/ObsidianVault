---
title: Fieat — Audit Complet & Plan de Correctifs
date: 2026-06-10
type: audit
projet: Fieat
statut: à traiter
tags: [fieat, audit, securite, rgpd, ci-cd, i18n, frontend, backend]
---

# 🔍 Fieat — Audit Complet & Plan de Correctifs

> **Date** : 2026-06-10
> **Repo** : GitHub `Nadir-DNA/fitgenie-sportive` (dossier local `~/projects/fieat`)
> **Stack** : React 18 + Vite + TypeScript · shadcn/ui · Firebase (Auth + Firestore) · serveur Hono local · edge function Supabase · Capacitor Android · PWA

## 🎯 Verdict global

Base produit solide (error boundaries par route, i18n FR/EN structurée, mode offline, PWA, 199 tests), mais **non déployable en production en l'état** :
- 4 problèmes de sécurité **critiques**
- Architecture backend en **triple exemplaire** qui se contredit
- CI Android **cassée** (ne peut pas fonctionner)
- 12 tests en échec / 199 · 142 erreurs ESLint

---

## 🔴 P0 — CRITIQUE (à corriger avant tout déploiement)

### 1. Endpoints IA ouverts à tout Internet, sans authentification

**Fichiers** : `supabase/functions/ai-coach/index.ts:266`, `server/index.ts:437` (`/api/ai-coach`), `server/index.ts:416` (`/api/morphotype/scan`)

**Problème** :
- Aucune vérification de JWT/utilisateur
- CORS `Access-Control-Allow-Origin: *`
- Le frontend (`src/lib/api.ts:190`) n'envoie **aucun token** (pas de header Authorization)
- Aucun rate limiting
- Aucune limite de taille sur `prompt` ou `imageBase64` (on peut envoyer 100 Mo de base64)

➡️ N'importe qui possédant l'URL peut vider le crédit DeepSeek/OpenAI sur **votre** clé.

**Correctif détaillé** :
1. Côté frontend (`src/lib/api.ts`) — joindre le token Firebase à chaque appel :
   ```ts
   import { auth } from "@/integrations/firebase/client";

   async function authHeaders(): Promise<HeadersInit> {
     const token = await auth.currentUser?.getIdToken();
     if (!token) throw new Error("Non authentifié");
     return { "Content-Type": "application/json", "Authorization": `Bearer ${token}` };
   }
   // puis : headers: await authHeaders() dans generateCrossDomainPlan / generateAIPlan
   ```
2. Côté serveur Hono (`server/index.ts`) — middleware de vérification avec `firebase-admin` :
   ```ts
   import { initializeApp, cert } from "firebase-admin/app";
   import { getAuth } from "firebase-admin/auth";
   // init admin via service account (variable d'env, JAMAIS commité)

   app.use("/api/ai-coach", async (c, next) => {
     const authz = c.req.header("Authorization") || "";
     const token = authz.replace("Bearer ", "");
     try {
       const decoded = await getAuth().verifyIdToken(token);
       c.set("uid", decoded.uid);
     } catch {
       return c.json({ error: "Non autorisé" }, 401);
     }
     await next();
   });
   ```
3. Restreindre CORS au domaine de prod uniquement (pas `*`) :
   ```ts
   cors({ origin: process.env.CORS_ORIGIN || "http://localhost:5173" })
   // remplacer le wildcard de l'edge function par le domaine réel
   ```
4. Rate limit par utilisateur (ex. 10 générations/jour) — compteur Firestore `usage/{uid}/{date}` ou middleware mémoire pour le serveur Hono.
5. Limiter la taille du body : rejeter `prompt.length > 4000` et `imageBase64.length > ~5 Mo`.

---

### 2. Règles de sécurité Firestore absentes du repo

**Problème** : aucun `firestore.rules` ni `firebase.json`. Tout le modèle de données est accessible directement depuis le client :
- `src/lib/coach.ts:129` : un client écrit directement dans `users/{clientId}` → n'importe quel utilisateur authentifié peut s'attribuer des "clients" et lire leurs morphotypes (`getUserMorphotypes`)
- `src/integrations/firebase/feedback.ts:43` : `getRecentFeedback()` lit toute la collection `feedback` (emails d'autres utilisateurs)
- `workouts`, `nutrition_plans`, `progress_logs` filtrent par `user_id` **côté client uniquement**

**Correctif** : créer `firestore.rules` versionné à la racine et le déployer (`firebase deploy --only firestore:rules`) :
```js
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    function isOwner(uid) { return request.auth != null && request.auth.uid == uid; }

    match /users/{uid} {
      allow read, write: if isOwner(uid);
      // l'attribution coach_id ne doit PAS être faite par le client → Cloud Function
    }
    match /workouts/{id} {
      allow read: if isOwner(resource.data.user_id);
      allow create: if isOwner(request.resource.data.user_id);
      allow update, delete: if isOwner(resource.data.user_id);
    }
    match /nutrition_plans/{id} {
      allow read: if isOwner(resource.data.user_id);
      allow create: if isOwner(request.resource.data.user_id);
      allow update, delete: if isOwner(resource.data.user_id);
    }
    match /progress_logs/{id} {
      allow read: if isOwner(resource.data.user_id);
      allow create: if isOwner(request.resource.data.user_id);
    }
    match /feedback/{id} {
      allow create: if request.auth != null;
      allow read: if false;  // lecture admin via Cloud Function uniquement
    }
    // coaches/ : lecture/écriture restreinte au coach propriétaire + rôle vérifié
    match /coaches/{coachId}/{document=**} {
      allow read, write: if isOwner(coachId);
    }
  }
}
```
➡️ Déplacer la logique coach (attribution client, lecture cross-utilisateur) dans une **Cloud Function** avec contrôle de rôle.

---

### 3. RGPD — données de santé exposées à des tiers

App traitant poids, blessures, allergies et **photos du corps** (scan morphotype). Problèmes :

- **`src/lib/sentry.ts:12-13`** : Session Replay avec `maskAllText: false, blockAllMedia: false` → Sentry enregistre en clair tout ce que l'utilisateur tape et voit (données de santé).
  **Correctif** :
  ```ts
  Sentry.replayIntegration({ maskAllText: true, blockAllMedia: true })
  ```
- **`index.html:33`** : `<script src="https://cdn.gpteng.co/gptengineer.js">` tourne en production avec accès complet au DOM (supply-chain + fuite). **À supprimer** :
  ```html
  <!-- supprimer cette ligne -->
  ```
- Les photos de corps partent en base64 vers un endpoint non authentifié (voir point 1). Ajouter consentement explicite + politique de rétention (ne pas stocker l'image brute, ne garder que les ratios).

---

### 4. Authentification faible + dépendance vulnérable

- **`src/pages/Auth.tsx:22`** : mot de passe min **6 caractères**, aucune complexité.
  **Correctif** :
  ```ts
  password: z.string()
    .min(8, t("auth.passwordMin"))
    .regex(/[A-Z]/, t("auth.passwordUpper"))
    .regex(/[0-9]/, t("auth.passwordDigit")),
  ```
  + activer la protection "email enumeration" dans la console Firebase.
- **`npm audit`** : `react-router-dom` vulnérable open redirect (GHSA-2j2x-hqr9-3h42). **Correctif** : `npm audit fix`.

---

## 🟠 P1 — MAJEUR (architecture & déploiement)

### 5. Trois backends pour une seule feature IA

- `supabase/functions/ai-coach/index.ts` (DeepSeek) **et** `server/index.ts` (OpenCode/OpenAI) : ~500 lignes de prompts **dupliquées et déjà divergentes** (le serveur Hono a les règles morphotype, l'edge function non).
- `supabase/migrations/003_ai_sessions.sql` crée des tables Postgres alors que **toutes les données vivent dans Firestore**.

**Correctif** : choisir **un seul** backend. Auth + data étant sur Firebase → garder le serveur Hono (déployé sur Cloud Run/Vercel) **ou** migrer en Firebase Functions, puis **supprimer le dossier `supabase/`** orphelin. Extraire les prompts dans un module partagé unique.

### 6. Génération IA cassée en production

`src/lib/api.ts:189` : `VITE_AI_COACH_URL` retombe sur `''` → URL relative `/api/ai-coach`. Fonctionne en dev via le proxy Vite (`vite.config.ts:12`), mais **échoue** sur hébergement statique et dans l'APK Capacitor.
**Correctif** : définir `VITE_AI_COACH_URL` (URL de prod absolue) dans `.env.production` et l'inclure dans le build Android.

### 7. Logger no-op total

`src/lib/logger.ts` : **toutes les fonctions ont un corps vide**, y compris `logger.error()`. Les erreurs ne partent ni en console ni vers Sentry.
**Correctif** :
```ts
import { Sentry } from "@/lib/sentry";
const isDev = import.meta.env.DEV;
const logger = {
  debug: (...a: unknown[]) => { if (isDev) console.debug(...a); },
  info:  (...a: unknown[]) => { if (isDev) console.info(...a); },
  warn:  (...a: unknown[]) => { if (isDev) console.warn(...a); },
  error: (...a: unknown[]) => {
    if (isDev) console.error(...a);
    else Sentry.captureException(a[0]);
  },
};
export { logger };
```

### 8. Réponses LLM non validées

`server/index.ts:385` + edge function : `JSON.parse()` puis renvoi tel quel au client. Zod est déjà disponible.
**Correctif** : valider le schéma `WorkoutPlan`/`NutritionPlan` côté serveur, renvoyer **422** si l'IA répond mal (au lieu de `{ raw, error }` que le front affiche mal).

---

## 🟡 P1/P2 — WORKFLOW / CI-CD

### 9. Le workflow Android ne peut pas fonctionner

`.github/workflows/build-android.yml` lance `npx cap sync android` + `./gradlew bundleRelease`, mais **`android/` est dans `.gitignore`** (aucun fichier `android/` n'est tracké) → le job échoue toujours.
**Correctif** : committer le dossier `android/` (pratique standard Capacitor) **ou** ajouter `npx cap add android` + réapplication de la config signing avant le build.

### 10. Hygiène du repo

- **3 lockfiles** : `bun.lockb` + `package-lock.json` + `pnpm-lock.yaml` (+ `.pnpmrc`). Garder **npm** (utilisé par le CI), supprimer les autres.
- **Aucun job CI lint/test** : seul le build Android existe. Ajouter `ci.yml` :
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
- **12 tests en échec** (mocks Firebase dans `AuthContext.test.tsx` et al.) — à réparer.
- **142 erreurs ESLint** (surtout `no-explicit-any` dans les backends).
- Renommer le repo `fitgenie-sportive` → `fieat` (cosmétique).
- Committer / nettoyer le working tree (nombreux fichiers modifiés non commités).

---

## 🟡 P2 — FRONTEND (qualité)

### 11. Pas de routes protégées

`src/App.tsx:59` : `NewUserGuard` laisse passer les non-connectés (`if (!user) return children`). Chaque page gère seule le cas non-auth (fragile).
**Correctif** : créer un `<ProtectedRoute>` qui redirige vers `/auth`, et un `<CoachRoute>` qui vérifie le rôle pour `/coach`.

### 12. Divers

- **Duplication** : `src/components/WorkoutCalendar.tsx` **et** `src/components/WorkoutCalendar/` coexistent → supprimer l'orphelin.
- `src/lib/api.ts:312` : IDs offline `'temp-' + Date.now()` → collision possible. Utiliser `crypto.randomUUID()`.
- **React Query installé mais inutilisé** : fetching via `useEffect` manuels. Migrer vers `useQuery` (cache/retry/dédoublonnage).
- `QueryClient` sans options → refetch agressif. Ajouter `defaultOptions: { queries: { staleTime: 60_000 } }`.

---

## 🌍 BILINGUISME FR / EN — Plan détaillé (objectif : app FR **et** EN)

### État actuel
- i18n maison via `src/contexts/LanguageContext.tsx` + `src/translations/*` (découpé par domaine : auth, dashboard, nutrition, workout, onboarding, chatbot…).
- `LanguageSwitcher.tsx` existe déjà.
- **Mais** : nombreuses chaînes en dur en français dans le code et les backends.

### Correctifs à appliquer

1. **`index.html:2`** : `lang="en"` alors que l'app démarre en FR → mettre la langue dynamiquement.
   ```html
   <html lang="fr">  <!-- valeur par défaut, à synchroniser au runtime -->
   ```
   + dans `LanguageContext`, faire `document.documentElement.lang = currentLang` à chaque changement.

2. **Auditer toutes les chaînes en dur** et les router via `t(...)`. Zones connues à traiter :
   - `src/contexts/AuthContext.tsx` : tous les `toast.success/error` sont en français codé en dur (« Compte créé avec succès », « Déconnexion réussie », « Identifiants invalides »…). → déplacer dans `translations/auth.ts` (clés FR + EN).
   - `src/lib/api.ts` : `"Non authentifié"`, `"Profil non trouvé"`, `"Échec de la génération du plan"` → clés i18n.
   - `src/lib/coach.ts` : `"Non authentifié"` → clé i18n.
   - `src/pages/Auth.tsx:22` : messages de validation Zod en dur → `t("auth.passwordMin")` etc.

3. **Messages d'erreur backend bilingues** : actuellement le serveur renvoie des erreurs **uniquement en français** (`server/index.ts` : « Le prompt est requis », « La génération a pris trop de temps », « Le service AI a atteint sa limite de crédits »). Deux options :
   - **Recommandé** : renvoyer un **code d'erreur** (`{ error_code: "PROMPT_REQUIRED" }`) et laisser le front traduire via `t(...)`. Découple le backend de la langue.
   - Alternative : passer la langue (`Accept-Language` ou champ `lang` dans le body) et renvoyer le message traduit.

4. **Prompts IA** : les system prompts sont en anglais (bien), mais le contenu généré (titres de plans, notes) suit la langue du prompt utilisateur. Pour garantir la sortie dans la langue de l'utilisateur, injecter une instruction :
   ```ts
   `Respond in ${userLang === 'fr' ? 'French' : 'English'}.`
   ```
   à ajouter au `contextPrompt` selon `userProfile.preferred_language`.

5. **Persistance de la langue** : `preferred_language` existe déjà dans `UserProfile` (`src/lib/api.ts:68`). Vérifier qu'au login, `LanguageContext` lit cette valeur et l'applique ; au changement via `LanguageSwitcher`, persister dans Firestore.

6. **Métadonnées bilingues** :
   - `index.html` : `<title>` et `<meta description>` en dur en FR. Mettre un défaut neutre + mise à jour runtime selon la langue.
   - PWA manifest (`vite.config.ts:37`) : `name`/`description` en FR uniquement. Acceptable (un seul manifest), mais documenter le choix.

7. **Tests i18n** : ajouter un test qui vérifie qu'aucune clé n'est manquante entre FR et EN (parité des objets de traduction).

8. **Police** (`index.html:8`) : `"SF Pro Display"` **n'existe pas sur Google Fonts** → la requête échoue silencieusement. Remplacer par **Inter** (self-hosté pour le RGPD — Google Fonts a déjà valu des amendes en UE).

---

## 🟢 P3 — UX / UI / DESIGN

- `<title>Fieat</title>` sans Open Graph / description par page → partages sociaux et SEO faibles. Ajouter balises OG.
- `AdComponent` : pub bloquante 5 s avec compte à rebours — agressif pour une app sans traction. Mesurer le churn.
- **Mock morphotype** : `server/services/morphotype.ts` est en mode `mock` par défaut → les résultats affichés sont **synthétiques**. Le signaler clairement dans l'UI tant que MediaPipe/DEIMv2 n'est pas branché (sinon trompeur).
- Palette mono-teal `#00BEB9` → définir une palette sémantique complète (succès/danger/warning + gris chaud) dans `tailwind.config.ts`.
- **À conserver** : empty states illustrés, error boundaries par route, dark mode sans flash (`index.html:19`), timeline d'onboarding, i18n structurée.

---

## 📋 Plan d'action priorisé

| Priorité | Action | Effort |
|---|---|---|
| **P0** | Authentifier les endpoints IA (Firebase ID token + CORS restreint + rate limit + limite taille) | 0,5 j |
| **P0** | Écrire et déployer `firestore.rules` (+ versionner) | 0,5 j |
| **P0** | Supprimer `gptengineer.js` ; Sentry Replay en masqué (`maskAllText: true`) | 15 min |
| **P0** | `npm audit fix` (react-router) ; mot de passe 8+ | 30 min |
| **P1** | Trancher l'architecture : un seul backend IA, supprimer `supabase/` orphelin | 1 j |
| **P1** | Réparer CI Android (committer `android/`) + workflow lint/test | 0,5 j |
| **P1** | Corriger les 12 tests en échec ; configurer `VITE_AI_COACH_URL` prod ; logger fonctionnel | 0,5 j |
| **P1** | **Bilinguisme** : `lang` dynamique, sortir les chaînes en dur, erreurs backend par code, sortie IA dans la langue user | 1 j |
| **P2** | `ProtectedRoute`/`CoachRoute` ; validation Zod réponses LLM ; un seul lockfile ; supprimer WorkoutCalendar orphelin | 1 j |
| **P3** | Police Inter self-hostée, meta OG, React Query, palette élargie, UI honnête sur mock morphotype | 1-2 j |

---

## 📎 Références fichiers

- Endpoints IA : `supabase/functions/ai-coach/index.ts`, `server/index.ts`
- Auth : `src/contexts/AuthContext.tsx`, `src/pages/Auth.tsx`, `src/integrations/firebase/auth.ts`
- Data layer : `src/lib/api.ts`, `src/integrations/firebase/db.ts`, `src/lib/coach.ts`
- i18n : `src/contexts/LanguageContext.tsx`, `src/translations/*`, `src/components/LanguageSwitcher.tsx`
- Config : `vite.config.ts`, `capacitor.config.ts`, `index.html`, `.github/workflows/build-android.yml`
- Sentry/logger : `src/lib/sentry.ts`, `src/lib/logger.ts`
