---
title: Amens — Audit Complet & Plan de Correctifs
date: 2026-06-10
type: audit
projet: Amens
statut: à traiter
tags: [amens, audit, securite, stripe, supabase, rls, idor, nextjs, production]
---

# 🔍 Amens — Audit Complet & Plan de Correctifs

> **Date** : 2026-06-10
> **Source de vérité** : GitHub `Nadir-DNA/amens-bien-etre-rendezvous` (audit fait sur `origin/main` = `f3ab6b1`, synchro avec le local) · **Live : amens.fr (production, paiements Stripe live)**
> **Stack** : Next.js 16 + React 19 + TS · Supabase (`ntsbywucjgusewcgblhz`) · Stripe live · Resend · shadcn/Tailwind · Sentry · crons Vercel (SEO IA, bookings)

## 🎯 Verdict global

C'est le projet le plus abouti et le seul **en production avec de l'argent réel**. Beaucoup de bonnes pratiques (webhook Stripe signé, crons protégés par `CRON_SECRET`, `submitReview` correctement autorisé, env non commitées, Sentry). **Mais** la sécurité applicative est **incohérente** : à côté de zones bien protégées, il y a un **endpoint admin ouvert à tous** et des **server actions sans contrôle de propriété** (IDOR) qui exposent des données clients et la logique de facturation. Ce sont des correctifs urgents car l'app encaisse déjà des paiements.

---

## 🔴 P0 — CRITIQUE

### 1. Endpoint admin sans aucune authentification → abonnement premium gratuit pour tous

`src/app/api/admin/activate-subscription/route.ts` : la route `POST /api/admin/activate-subscription` n'a **aucun contrôle d'accès**. Elle utilise le **service role** Supabase (`createAdminClient`) et accepte un simple `{ professional_id }` en JSON.

➡️ N'importe qui peut activer un abonnement premium (1 an) gratuitement pour n'importe quel professionnel :
```bash
curl -X POST https://amens.fr/api/admin/activate-subscription \
  -H 'Content-Type: application/json' -d '{"professional_id":"<id>"}'
```
C'est un **contournement direct du business model** (les abonnements premium à 29€/mois) + une écriture arbitraire en base avec les droits admin.

**Correctif** : protéger comme les crons, ou mieux par un vrai rôle admin :
```ts
// Option simple : secret partagé
const authHeader = req.headers.get('authorization')
if (authHeader !== `Bearer ${process.env.ADMIN_SECRET}`) {
  return NextResponse.json({ error: 'Unauthorized' }, { status: 401 })
}
// Option robuste : vérifier que l'utilisateur connecté a un rôle admin (table profiles.role)
```

### 2. Server actions de facturation sans contrôle de propriété (IDOR → fuite de PII)

`src/actions/invoice.ts` — `getInvoice(id)`, `getProfessionalInvoices(professionalId)`, `downloadInvoicePdf(id)`, `generateBookingInvoice(bookingId)`, `sendInvoiceEmail(id)`, `voidInvoice(id)` prennent un **ID arbitraire** et **ne vérifient jamais** que l'appelant possède la facture / est bien ce professionnel. Elles renvoient des données sensibles : nom, email, téléphone, **adresse** du client, SIRET du pro, URL de facture Stripe.

➡️ Comme ce sont des `'use server'` actions invocables côté client, un utilisateur peut énumérer des IDs et **récupérer les factures et les PII d'autres personnes**, voire **annuler** (`voidInvoice`) ou **ré-émettre** des factures qui ne sont pas les siennes.

Ces actions s'appuient uniquement sur la RLS Supabase (client `createClient`). Or la RLS est justement douteuse ici (cf. point 3).

**Correctif** : ajouter une vérification de propriété explicite dans chaque action :
```ts
const { data: { user } } = await supabase.auth.getUser()
if (!user) throw new Error('Non authentifié')
// vérifier que l'invoice.professional_id appartient à un professionnel dont user_id == user.id
// (ou que client_id == user.id pour l'accès client)
```
(Suivre le bon exemple de `src/actions/reviews.ts` qui, lui, vérifie la session ET le lien métier.)

### 3. RLS Supabase probablement non effective — à auditer d'urgence

`src/actions/booking.ts:66-67` (commentaire dans le code) :
> *« use admin client to bypass RLS (anon key + new sb_publishable format doesn't match pg anon role) »*

Cela indique que **la RLS ne fonctionne pas** avec le format de clé utilisé, et que le contournement par `createAdminClient` (service role) est employé pour écrire. `createAdminClient` est utilisé dans **24 endroits** (`account`, `onboarding`, `profile`, `booking`, webhook, crons). Si la RLS n'est pas réellement appliquée sur le client anon, alors **toutes** les lectures/écritures qui « comptent sur la RLS » (dont les actions invoice du point 2) sont en réalité non protégées au niveau base.

**Correctif (à faire via le MCP Supabase / dashboard)** :
1. Vérifier l'état RLS de chaque table (`bookings`, `invoices`, `professionals`, `profiles`, `subscriptions`, `reviews`, `promo_codes`, `seo_*`) avec `get_advisors` (security).
2. Corriger la config de clé pour que le rôle `anon` mappe correctement, afin que la RLS s'applique vraiment.
3. Réserver `createAdminClient` aux opérations légitimement privilégiées (webhook, crons), et faire reposer le reste sur la RLS **réellement active** + checks applicatifs.

### 4. `createBooking` : écriture admin, réservation anonyme, zéro validation/anti-abus

`src/actions/booking.ts` insère via `createAdminClient` (bypass RLS), avec `client_id: user?.id ?? null` (réservation **anonyme** autorisée), **sans** :
- validation de format email/téléphone,
- borne sur `durationMinutes` (valeur arbitraire acceptée),
- rate limiting / anti-bot.

➡️ Un script peut **spammer de fausses réservations** (qui déclenchent des emails Resend vers les pros), saturer les agendas, et fausser les stats.

**Correctif** : valider les entrées avec Zod (email, téléphone FR, durée dans une liste autorisée), exiger l'authentification (ou au minimum un challenge anti-bot), ajouter un rate limit par IP/session.

### 5. `/api/pro-contact` : spam d'emails sans garde-fou

`src/app/api/pro-contact/route.ts` envoie un email à `dnadir23@gmail.com` à chaque POST, **sans** validation de format, rate limiting, honeypot ni captcha.

**Correctif** : valider l'email (Zod), ajouter un honeypot + rate limit, et idéalement un captcha léger. Risque de boîte mail noyée et de réputation d'envoi Resend dégradée.

---

## 🟠 P1 — MAJEUR

### 6. JSON-LD via `dangerouslySetInnerHTML` avec contenu BD → injection `</script>`

Plusieurs schémas SEO sérialisent des données (dont du contenu issu de la base : FAQ, nom/desc de professionnels) directement :
`src/components/seo/FaqSchema.tsx:57`, `src/app/professionnels/page.tsx:55`, `src/components/json-ld.tsx:9`, `OrganizationSchema.tsx`, `WebSiteSchema.tsx`.

`JSON.stringify(...)` **n'échappe pas** `</script>`. Si une valeur (avis, nom, FAQ) contient `</script>`, on casse la balise et on injecte du HTML → **XSS stockée**.

**Correctif** : échapper avant injection :
```ts
const safe = JSON.stringify(data).replace(/</g, '\\u003c')
// puis dangerouslySetInnerHTML={{ __html: safe }}
```

### 7. Logs de debug sensibles dans le webhook Stripe

`src/app/api/webhooks/stripe/route.ts:36-126` : plusieurs `console.log` verbeux loggent `sessionId`, `customer`, `subscription`, `professional_id`. En production ces logs partent dans Vercel (et potentiellement Sentry) → données financières/PII dispersées.

**Correctif** : retirer ces `console.log` de debug (ou les passer en niveau debug conditionnel hors prod). Idem pour les 34 `console.*` du repo.

### 8. Pas de middleware de rafraîchissement de session Supabase

Aucun `middleware.ts`. Avec `@supabase/ssr`, le pattern recommandé est un middleware qui rafraîchit la session à chaque requête ; sans lui, les tokens peuvent expirer et déconnecter l'utilisateur de façon inopinée (et la lecture de session côté Server Components devient peu fiable).

**Correctif** : ajouter le middleware `updateSession` standard de `@supabase/ssr`.

### 9. Qualité ESLint

`npx eslint src` → **127 problèmes (53 erreurs)**, surtout `@typescript-eslint/no-explicit-any` (types de réponse Supabase/Stripe non typés). Typer les retours de requêtes ; `--fix` règle 2 erreurs triviales. Brancher le lint en CI.

---

## 🟡 P2 — WORKFLOW / OBSERVABILITÉ

### 10. CI / tests

Vérifier qu'un workflow CI (lint + build) tourne sur les PR. **Aucun test** sur des fonctions sensibles (logique de réservation, anti-conflit de créneau `booking.ts:37`, facturation). Ajouter des tests sur ces chemins critiques.

### 11. Endpoint `/api/health` exposé publiquement

`src/app/api/health/route.ts` renvoie l'état Supabase/Stripe et des messages d'erreur (`error.message`) en clair, sans auth → divulgation d'infos internes (noms de tables, erreurs). Restreindre la verbosité en prod ou protéger l'endpoint.

### 12. Clés de placeholder en dur au build

`src/lib/stripe.ts` (`'sk_placeholder_build'`) et `pro-contact` (`'placeholder'` Resend). Acceptable pour le build, mais s'assurer que l'absence de vraie clé **échoue bruyamment** au runtime de prod plutôt que d'envoyer vers un placeholder (le webhook le fait déjà bien, l'imiter ailleurs).

---

## 🌍 BILINGUISME FR / EN

> Contrairement à Fieat, Amens cible le **marché français** (amens.fr, SEO local FR villes/métiers, contenu IA en FR). Le bilinguisme n'est **probablement pas pertinent** ici et pourrait diluer le SEO local. À ne traiter **que** si une expansion hors-France est prévue (auquel cas : sous-domaines/locales `next-intl` + hreflang, pas une simple traduction). **Recommandation : ne pas faire pour l'instant.**

---

## 🟢 P3 — Points forts à conserver

- Webhook Stripe **avec vérification de signature** (`route.ts:23`) + échec explicite si secret manquant. 👍
- Crons **protégés par `CRON_SECRET`** (Bearer) — bon modèle à réutiliser pour l'endpoint admin. 👍
- `submitReview` (`reviews.ts`) : **modèle d'autorisation exemplaire** (session + booking complété + anti-doublon). À répliquer dans invoice.ts.
- `createBooking` gère la **race condition** de créneau (`booking.ts:37`). 👍
- Secrets **non commités** (`.env*` gitignored, rien dans `git ls-files`). 👍
- Sentry, validation Zod (`lib/validation.ts`), `rehype-sanitize` sur le markdown du blog.

---

## 📋 Plan d'action priorisé

| Priorité | Action | Effort |
|---|---|---|
| **P0** | Protéger `/api/admin/activate-subscription` (secret ou rôle admin) | 30 min |
| **P0** | Ajouter les checks de propriété dans **toutes** les actions `invoice.ts` (IDOR/PII) | 0,5 j |
| **P0** | **Auditer + réparer la RLS Supabase** (clé anon, `get_advisors`, policies par table) | 1 j |
| **P0** | `createBooking` : Zod + auth/anti-bot + rate limit ; `/api/pro-contact` : validation + honeypot + rate limit | 0,5 j |
| **P1** | Échapper `</script>` dans tous les JSON-LD (`dangerouslySetInnerHTML`) | 1 h |
| **P1** | Retirer les `console.log` sensibles du webhook + nettoyer les 34 `console.*` | 1 h |
| **P1** | Ajouter le middleware de session `@supabase/ssr` | 2 h |
| **P1** | Corriger les 53 erreurs ESLint (typer Supabase/Stripe) | 0,5 j |
| **P2** | CI lint/build + tests sur réservation/facturation ; restreindre `/api/health` | 0,5 j |

---

## 📎 Références fichiers

- API : `src/app/api/admin/activate-subscription/route.ts`, `src/app/api/webhooks/stripe/route.ts`, `src/app/api/cron/*`, `src/app/api/pro-contact/route.ts`, `src/app/api/upload-diploma/route.ts`, `src/app/api/health/route.ts`
- Actions : `src/actions/invoice.ts`, `src/actions/booking.ts`, `src/actions/reviews.ts` (bon exemple), `src/actions/promo.ts`
- Supabase : `src/lib/supabase/server.ts` (anon vs service role), `src/lib/stripe.ts`, `src/lib/validation.ts`
- SEO/JSON-LD : `src/components/seo/*`, `src/components/json-ld.tsx`, `src/app/professionnels/page.tsx`
