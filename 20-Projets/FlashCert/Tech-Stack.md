# FlashCert — Recommandation Tech Stack

**Date:** Avril 2026

---

## Recommandation: GARDER React + Supabase

### Pourquoi

| Critère | React + Supabase | Next.js + PostgreSQL |
|---------|------------------|---------------------|
| Temps de dev | ✅ Déjà commencé, 40% du MVP existe | ❌ Repartir de zéro = 2-3 mois perdus |
| Complexité | ✅ Simple, pas de SSR à gérer | ❌ SSR, API routes, middleware |
| Auth | ✅ Supabase Auth intégré (rôles) | ❌ À implémenter (NextAuth ou custom) |
| Base de données | ✅ PostgreSQL géré + RLS | ⚠️ Équivalent mais plus de config |
| Temps réel | ✅ Supabase Realtime intégré | ❌ WebSocket custom ou Pusher |
| Stockage fichiers | ✅ Supabase Storage intégré | ❌ S3 ou équivalent |
| Coût | ✅ Free tier généreux | ⚠️ Vercel Pro + DB hosting |
| Déploiement | ✅ Vercel en 1 clic | ✅ Vercel aussi |
| Scale | ✅ Supabase scale bien jusqu'à ~100K users | ✅ Plus de contrôle |

### Verdict

**React + Vite + Supabase + Vercel**

FlashCert est une app **derrière authentification** (pas besoin de SEO sur les pages app). Un SPA est parfaitement adapté. Supabase gère tout le backend.

### Stack détaillé

```
Frontend:  React 19 + Vite + TypeScript + Tailwind + shadcn/ui
Backend:   Supabase (PostgreSQL + Auth + Storage + Realtime + Edge Functions)
Deploy:    Vercel (CDN + CI/CD)
Paiement:  Stripe
Email:     Resend
Monitoring: Sentry
```

### Pourquoi PAS Next.js

- Toute l'app est derrière login = SEO inutile
- Plus complexe à maintenir (server/client components)
- Build plus lent
- Pas besoin de SSR pour un dashboard B2B
- L'argument "scalabilité" ne se justifie pas avant 100K+ users

### Si SEO landing page plus tard

- Landing page statique séparée (Astro ou simple HTML)
- Ou un subset de pages en SSR via un micro-site
- Le SPA reste le coeur de l'app
