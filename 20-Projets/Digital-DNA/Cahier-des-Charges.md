# 📋 CAHIER DES CHARGES - Digital DNA
*Version 2.0 — Mis à jour le 2026-03-26*

---

## 🏢 INFORMATIONS GÉNÉRALES

| Champ | Valeur |
|-------|--------|
| **Nom du projet** | Digital DNA |
| **Tagline** | "Votre site pro, livré en 10 minutes" |
| **Sous-tagline** | Sans agence. Sans WordPress. Sans attendre. |
| **Type** | SaaS de création de sites vitrines automatisés par IA |
| **Marché** | France (puis Europe francophone) |
| **Prix d'entrée** | 10€/mois ou 199€ one-shot |
| **Date de création** | 2026-03-26 |
| **Statut** | Cahier des charges v2.0 |

---

## 🎯 POSITIONNEMENT & STRATÉGIE

### Problème résolu

Les indépendants et TPE ont besoin d'une présence web crédible mais :
- **WordPress / Wix / Squarespace** : trop complexes, trop longs à configurer (3-10h minimum)
- **Agences web** : trop chères (1 500€ à 8 000€) et délais de 3 à 8 semaines
- **Constructeurs no-code** : nécessitent une courbe d'apprentissage et restent chronophages
- **Résultat** : 60% des indépendants français n'ont pas de site web professionnel (ou ont un site abandonné)

### Solution Digital DNA

Un site vitrine **généré par IA en moins de 10 minutes**, à partir d'un formulaire simple. Livré, hébergé, avec domaine inclus, pour le prix d'un café par jour.

### Proposition de valeur unique (USP)

> *"Le seul outil qui transforme votre fiche Google Business en site professionnel en 10 minutes, pour 10€/mois."*

### Positionnement concurrentiel

| Critère | Wix/Squarespace | Agence | **Digital DNA** |
|---------|----------------|--------|-----------------|
| Temps de création | 10-40h | 3-8 semaines | **< 10 min** |
| Prix | 15-50€/mois (sans domaine) | 1500-8000€ | **10-29€/mois** |
| Compétences requises | Moyennes | Aucune | **Aucune** |
| Import Google Business | ❌ | ❌ | **✅** |
| Personnalisable | ✅ | ✅ | **✅** |
| SEO local inclus | Partiel | Optionnel | **✅** |

### Cibles prioritaires (ICP)

**Tier 1 — Praticiens bien-être & santé** *(marché captif via Amens.fr)*
- Kinésithérapeutes
- Sophrologues / hypnothérapeutes
- Coachs sportifs
- Naturopathes / nutritionnistes
- Ostéopathes
- Psychologues libéraux

**Tier 2 — Professions libérales réglementées**
- Avocats / notaires / huissiers
- Experts-comptables
- Architectes / diagnostiqueurs

**Tier 3 — Artisans & petits commerçants**
- Plombiers, électriciens, menuisiers
- Coiffeurs, esthéticiennes
- Restaurants / traiteurs

**Persona principal** : Indépendant, 30-55 ans, peu à l'aise avec le digital, peu de temps, budget limité, déjà sur Google Business mais sans site ou avec un site vieillissant.

---

## 💰 OFFRES COMMERCIALES

### Tableau récapitulatif

| | Starter | Pro | Premium | One-shot |
|--|---------|-----|---------|----------|
| **Prix** | **10€/mois** | **19€/mois** | **29€/mois** | **199€** |
| Site responsive 5 pages | ✅ | ✅ | ✅ | ✅ |
| Nom de domaine offert | ✅ | ✅ | ✅ | ✅ |
| Hébergement SSL | ✅ | ✅ | ✅ | ✅ |
| Design IA personnalisé | ✅ | ✅ | ✅ | ✅ |
| Import Google Business | ✅ | ✅ | ✅ | ✅ |
| Formulaire contact | Basique | Avancé | Avancé | Avancé |
| Google Analytics 4 | ❌ | ✅ | ✅ | ✅ |
| Intégration calendrier | ❌ | ✅ | ✅ | ✅ |
| SEO basique (méta, sitemap) | ❌ | ✅ | ✅ | ✅ |
| SEO avancé (schema, blog) | ❌ | ❌ | ✅ | ✅ |
| Blog illimité | ❌ | ❌ | ✅ | ✅ |
| Coaching onboarding 30min | ❌ | ❌ | ✅ | ✅ |
| Support | Email | Email | Prioritaire | Prioritaire |
| Maintenance | ✅ | ✅ | ✅ | 49€/mois optionnel |

### Upsells & add-ons

| Add-on | Prix |
|--------|------|
| Pages supplémentaires (jusqu'à 10) | +9€/mois |
| Calendrier / prise de RDV intégrée | +9€/mois |
| Boutique en ligne (max 20 produits) | +19€/mois |
| Maintenance sans abonnement | 49€/mois |
| Refonte complète du design | 99€ one-shot |
| Rédaction SEO d'une page (IA) | 29€ one-shot |

### Modèle économique

- **MRR** = abonnements récurrents
- **ARR cible Y1** : 15 000€ (≈ 50 clients actifs à 25€ moyen)
- **LTV moyenne estimée** : 18 mois × 19€ = **342€**
- **CAC cible** : < 30€ (via cross-sell Amens + SEO organique)
- **Marge brute estimée** : > 85% (infra quasi gratuite via Cloudflare)

---

## ⚙️ FONCTIONNALITÉS TECHNIQUES

### 1. FORMULAIRE DE COMMANDE (Étape 1/3)

**Étape 1 — Infos essentielles**

| Champ | Type | Obligatoire | Description |
|-------|------|-------------|-------------|
| Nom de l'entreprise / praticien | text | ✅ | Affiché sur le site |
| Métier / spécialité | select (liste) | ✅ | Choisit le template IA |
| Ville | text + autocomplete | ✅ | Pour SEO local |
| Description | textarea | ✅ | 50-500 caractères — résumé de l'activité |
| Email | email | ✅ | Compte client + facturation |

**Étape 2 — Personnalisation visuelle**

| Champ | Type | Obligatoire | Description |
|-------|------|-------------|-------------|
| Couleurs préférées | color picker | ❌ | 1 ou 2 couleurs principales |
| Logo | file upload | ❌ | PNG/JPG/SVG, max 2MB |
| Photos | file upload | ❌ | 1 à 5 photos (JPG/PNG, max 5MB chacune) |
| Téléphone | tel | ❌ | Affiché sur le site |
| Lien Instagram | url | ❌ | Icône réseau social |
| Lien Facebook | url | ❌ | Icône réseau social |
| Lien LinkedIn | url | ❌ | Icône réseau social |

**Étape 3 — Import Google Business (optionnel mais recommandé)**

| Fonctionnalité | Description |
|----------------|-------------|
| OAuth2 connexion | Le client autorise l'accès en 1 clic |
| Import nom | Auto-rempli depuis Google |
| Import adresse | Auto-rempli depuis Google |
| Import téléphone | Auto-rempli depuis Google |
| Import photos | Import des 3 meilleures photos |
| Import horaires | Section horaires générée automatiquement |
| Import avis Google | Affichage des 5 derniers avis (widget) |

---

### 2. GÉNÉRATION IA

#### Pipeline de génération

```
Formulaire → Validation → Prompt IA → HTML/CSS/JS → Upload GitHub → Déploiement Cloudflare → Email livraison
```

#### Structure du prompt IA

```
Tu es un expert en design web et SEO local.
Génère un site vitrine complet pour :
- Métier : {metier}
- Ville : {ville}
- Nom : {nom}
- Description : {description}
- Couleurs : {couleurs}
- Téléphone : {telephone}
- Avis Google : {avis}
- Horaires : {horaires}

Le site doit :
- Être en HTML5 + TailwindCSS (CDN)
- Être 100% mobile-first
- Intégrer le schema.org LocalBusiness
- Avoir un score Lighthouse > 90
- Inclure un appel à l'action fort (réservation / contact)
- Optimiser pour la recherche "{metier} {ville}"
```

#### Structure du site généré

```
/index.html            → Page principale (Hero, Services, Avis, Contact, Footer)
/mentions-legales.html → Mentions légales (RGPD)
/politique-confidentialite.html
/style.css             → Styles personnalisés (si hors Tailwind)
/images/               → Photos uploadées + logo
/favicon.ico           → Favicon auto-généré
/robots.txt            → Autorisation crawlers
/sitemap.xml           → Plan du site pour Google
```

#### Pages générées (offre Pro+)

| Page | Contenu |
|------|---------|
| Accueil | Hero, présentation, services, avis, contact |
| Services | Détail de chaque prestation |
| À propos | Histoire, valeurs, photo du praticien |
| Avis | Widget Google Reviews + témoignages |
| Contact | Formulaire + carte Google Maps |

#### Spécifications techniques

- Framework : HTML5 + TailwindCSS (CDN) — pas de build step
- Responsive : Mobile First (320px → 2560px)
- Performance : Lighthouse > 90 (Performance, SEO, A11y, Best Practices)
- SEO : schema.org LocalBusiness, Open Graph, Twitter Card, sitemap.xml
- Accessibilité : WCAG AA (alt text, ARIA, contraste ≥ 4.5:1)
- Core Web Vitals : LCP < 2.5s, FID < 100ms, CLS < 0.1

---

### 3. SEO LOCAL

| Élément | Implémentation |
|---------|----------------|
| Balises title / meta description | Générées par IA avec mots-clés locaux |
| H1 optimisé | "{Métier} à {Ville} — {Nom}" |
| Schema.org LocalBusiness | JSON-LD complet (adresse, horaires, téléphone, avis) |
| Sitemap.xml | Généré automatiquement |
| Robots.txt | Allow all crawlers |
| Open Graph | Image + titre + description pour partage social |
| Google Search Console | Instruction d'ajout fournie à la livraison |
| Google Business sync | Lien vers la fiche GB dans le footer |

---

### 4. HÉBERGEMENT & DOMAINE

| Service | Provider | Coût unitaire |
|---------|----------|---------------|
| Hébergement | Cloudflare Pages | 0€/mois |
| CDN mondial | Cloudflare | 0€/mois |
| SSL/TLS | Cloudflare (auto) | 0€/mois |
| Protection DDoS | Cloudflare (inclus) | 0€/mois |
| Nom de domaine | Namecheap API | ~12€/an |
| Backup versionné | GitHub (repo par client) | 0€/mois |

#### Processus d'achat domaine

```
1. Client saisit le domaine souhaité (ou suggestion auto : prenom-metier-ville.fr)
2. Vérification disponibilité via Namecheap API (temps réel)
3. Si indisponible → suggestions alternatives proposées
4. Ajout au panier Stripe (~12€ première année incluse dans l'abonnement)
5. Paiement validé → API Namecheap : achat + configuration DNS
6. Cloudflare : ajout du domaine, SSL auto-activé
7. Déploiement du site sur le domaine
```

#### Temps de déploiement total

| Étape | Outil | Temps estimé |
|-------|-------|-------------|
| Génération HTML/CSS/JS | API IA | 30-60s |
| Upload assets | GitHub API | 10s |
| Build & déploiement | Cloudflare Pages | 30-60s |
| DNS propagation | Cloudflare | 1-5 min |
| SSL activation | Cloudflare | auto |
| **Total** | | **< 10 min** |

---

### 5. ESPACE CLIENT

#### Dashboard client

| Section | Fonctionnalités |
|---------|----------------|
| Mon site | URL, statut (en ligne / maintenance), aperçu |
| Statistiques | Vues/mois, clics téléphone, clics formulaire, provenance trafic |
| Modifier | Éditer textes, photos, couleurs, horaires |
| Avis Google | Nombre d'avis, note moyenne, derniers avis |
| Mon abonnement | Plan actuel, date renouvellement, factures, changer de plan |
| Support | Ouvrir un ticket, chat en ligne |
| Domaine | Statut DNS, date d'expiration, renouvellement |

#### Dashboard admin (back-office)

| Métrique | Description |
|----------|-------------|
| Total clients | Nombre total d'inscrits |
| MRR | Revenu mensuel récurrent |
| Churn du mois | % et nombre de départs |
| Nouveaux clients | Ce mois vs mois précédent |
| Sites en génération | File d'attente |
| Sites en ligne | Actifs |
| Tickets support ouverts | À traiter |
| Alertes | Domaines expirant dans 30j, paiements échoués |

---

### 6. PAIEMENT (Stripe)

| Fonctionnalité | Détail |
|----------------|--------|
| Checkout | Stripe Checkout (cartes, SEPA) |
| Abonnements | Stripe Subscriptions (mensuel / annuel) |
| One-shot | Paiement unique |
| Facturation | Factures PDF automatiques (conformes RGPD) |
| Rappels | Email J-7 avant renouvellement |
| Relance impayés | Stripe Dunning (3 tentatives auto) |
| Annulation | Self-service depuis le dashboard |
| Remboursement | 14 jours (droit de rétractation légal) |

#### Coûts Stripe

- Carte en ligne : 1.4% + 0.25€ (cartes européennes)
- SEPA : 0.35% (plafonné à 6€)
- Abonnement : +0.5% par transaction

#### Coupon beta

- Code `BETADNA30` : -30% à vie pour les 30 premiers clients
- Activé via Stripe Coupon API avec max_redemptions = 30

---

## 🔌 INTÉGRATIONS

### Google Business Profile
- OAuth2 → import données automatique
- Sync des avis (webhook ou polling quotidien)
- Bouton "Voir sur Google Maps" dans le footer

### Google Analytics 4
- Script injecté automatiquement à la génération
- Events trackés : `page_view`, `click_tel`, `form_submit`, `scroll_50`

### Calendriers (offre Pro+)

| Provider | Type |
|----------|------|
| Calendly | Widget embed |
| Cal.com | Widget embed (open source) |
| Google Calendar | API native |
| Doctolib | Lien externe (pour praticiens de santé) |

### Emailing (Resend)
- J0 : Email de bienvenue + lien vers le site livré
- J1 : Tutoriel "Comment partager votre site"
- J7 : "Avez-vous ajouté votre site à Google Business ?"
- J30 : "Vos stats du premier mois"
- Rappel renouvellement J-7

### Notifications
- Email (Resend) pour toutes les actions critiques
- SMS optionnel (OVH Telecom) pour livraison et renouvellement

---

## 🔒 SÉCURITÉ & CONFORMITÉ RGPD

### Sécurité technique

| Mesure | Implémentation |
|--------|----------------|
| SSL/TLS | Cloudflare (auto, grade A) |
| DDoS protection | Cloudflare (inclus) |
| Backup | Git versioning (GitHub) |
| Auth | Supabase Auth (bcrypt + 2FA optionnel) |
| Données en transit | HTTPS partout |
| Données au repos | Supabase (chiffrement AES-256) |
| Rate limiting | Cloudflare Workers |

### Conformité RGPD

| Obligation | Implémentation |
|------------|----------------|
| Mentions légales | Page générée automatiquement |
| Politique de confidentialité | Template personnalisé auto-rempli |
| Consentement cookies | Bannière RGPD intégrée (offre Pro+) |
| Droit à l'oubli | Suppression compte en 1 clic |
| Portabilité des données | Export JSON disponible dans le dashboard |
| DPO | Déclaration au registre Amens |
| Hébergement EU | Cloudflare EU (conformité RGPD) |

### CGU / CGV
- Rédigées par un juriste (ou template légal validé)
- Acceptation obligatoire à la création du compte
- Version datée et archivée à chaque modification

---

## 📈 PIPELINE CLIENT (UX)

```
┌──────────────────────────────────────────────────────────────────────┐
│                        FUNNEL D'ACQUISITION                          │
└──────────────────────────────────────────────────────────────────────┘

  SEO organique          Cross-sell Amens.fr       Bouche à oreille
  (blog + landing)       (praticiens bêta)         (site "Propulsé par DigitalDNA")
        │                        │                         │
        └────────────────────────┴─────────────────────────┘
                                 │
                          Page d'accueil
                         digitaldna.fr
                                 │
                    ┌────────────▼────────────┐
                    │   FORMULAIRE (5 min)     │
                    │  Étape 1 : Infos base    │
                    │  Étape 2 : Visuels       │
                    │  Étape 3 : Google Biz    │
                    └────────────┬────────────┘
                                 │
                    ┌────────────▼────────────┐
                    │  CHOIX OFFRE + PAIEMENT  │
                    │  (Stripe Checkout)       │
                    └────────────┬────────────┘
                                 │
                    ┌────────────▼────────────┐
                    │   GÉNÉRATION IA (~2min)  │
                    └────────────┬────────────┘
                                 │
                    ┌────────────▼────────────┐
                    │   EMAIL LIVRAISON        │
                    │   + Accès dashboard      │
                    └────────────┬────────────┘
                                 │
                    ┌────────────▼────────────┐
                    │   SÉQUENCE EMAIL J0→J30  │
                    │   (activation & rétention│
                    └─────────────────────────┘
```

---

## 📊 OBJECTIFS & KPIs

### Métriques de succès

| KPI | M1 | M3 | M6 | M12 |
|-----|----|----|-----|-----|
| Clients actifs | 10 | 40 | 100 | 250 |
| MRR | 150€ | 700€ | 2 000€ | 5 500€ |
| Churn mensuel | < 10% | < 7% | < 5% | < 4% |
| NPS | — | > 30 | > 40 | > 50 |
| Délai de génération | < 10min | < 5min | < 3min | < 2min |
| Lighthouse score moyen | > 85 | > 90 | > 92 | > 95 |
| Taux de conversion formulaire | > 20% | > 30% | > 35% | > 40% |

### Hypothèses financières

- Prix moyen par client : 19€/mois (mix Starter/Pro/Premium)
- LTV moyenne : 18 mois × 19€ = 342€
- CAC via cross-sell Amens : ~10€
- CAC via SEO organique : ~20€
- Marge infra par site : ~1€/mois (domaine amorti sur 12 mois)
- **Break-even** : ~50 clients actifs

---

## 🗺️ ROADMAP

### Phase 0 — MVP (M0-M1)
- [ ] Landing page digitaldna.fr
- [ ] Formulaire de commande (étapes 1 & 2)
- [ ] Génération IA via API Claude / GPT-4
- [ ] Déploiement automatique Cloudflare Pages
- [ ] Paiement Stripe (Starter uniquement)
- [ ] Email de livraison (Resend)
- [ ] Dashboard client basique (URL + statut)
- [ ] 10 premiers clients bêta (cross-sell Amens)

### Phase 1 — Product-Market Fit (M2-M3)
- [ ] Import Google Business (OAuth2)
- [ ] Offres Pro & Premium
- [ ] Espace client complet (édition, stats)
- [ ] SEO local avancé (schema.org, blog)
- [ ] Séquence email onboarding complète
- [ ] Dashboard admin

### Phase 2 — Growth (M4-M6)
- [ ] Intégrations calendrier (Calendly, Cal.com)
- [ ] Templates par métier (20+)
- [ ] Programme de parrainage (1 mois offert)
- [ ] "Propulsé par Digital DNA" sur les sites (lien backlink)
- [ ] API publique pour revendeurs / agences

### Phase 3 — Scale (M7-M12)
- [ ] Boutique e-commerce légère (+19€/mois)
- [ ] Multilingue (EN, ES, DE)
- [ ] Réseau de revendeurs / partenaires
- [ ] Tableau de bord Analytics avancé
- [ ] IA de mise à jour automatique du site (nouveaux avis, nouveaux services)

---

## 🛠 TECH STACK

| Catégorie | Technologie | Justification |
|-----------|-------------|---------------|
| Frontend (app) | Next.js 14 + App Router | SSR, SEO, performance |
| Styling (app) | TailwindCSS | Rapidité développement |
| Sites générés | HTML5 + TailwindCSS CDN | Zéro dépendance, déployable partout |
| IA génération | Claude API (Anthropic) ou GPT-4o | Qualité HTML, instruction-following |
| Hébergement sites | Cloudflare Pages | Gratuit, CDN mondial, SSL auto |
| Hébergement app | Vercel | Intégration Next.js native |
| Base de données | Supabase (PostgreSQL) | Auth, RLS, temps réel |
| Auth | Supabase Auth | Simple, sécurisé |
| Paiement | Stripe | Référence SaaS |
| Email | Resend | Délivrabilité, templates React |
| Domaines | Namecheap API | Bon rapport qualité/prix, API complète |
| DNS/CDN | Cloudflare | Gratuit, fiable |
| Stockage médias | Supabase Storage ou Cloudflare R2 | S3-compatible, peu cher |
| Monitoring | Sentry + Vercel Analytics | Erreurs + performances |
| SMS (optionnel) | OVH Telecom | Pas cher, France |

---

## 🚀 STRATÉGIE D'ACQUISITION

### Canal 1 — Cross-sell Amens.fr *(priorité absolue)*
- Base captive de praticiens bien-être sans site web
- Offre bundle : Amens.fr + Digital DNA = -20%
- Email dédié à chaque nouveau praticien Amens

### Canal 2 — SEO organique *(investissement long terme)*
- Blog : "{Métier} site web pas cher à {Ville}"
- Landing pages : 50 métiers × 20 grandes villes = 1000 pages
- Backlinks naturels via "Propulsé par Digital DNA" sur chaque site client

### Canal 3 — Social media & bouche à oreille
- Afficher "Site créé par Digital DNA" discret sur les sites clients
- Partage automatique sur Instagram/LinkedIn à la livraison (avec accord)
- Témoignages vidéo clients (30s)

### Canal 4 — Partenariats
- Comptables / experts-comptables (recommandation à leurs clients artisans)
- Chambres de métiers et de l'artisanat
- URSSAF / CPAM (communications aux nouveaux indépendants)

---

## 📝 MENTIONS LÉGALES & CONFORMITÉ

| Document | Statut |
|----------|--------|
| CGU | À rédiger avant lancement |
| CGV | À rédiger avant lancement |
| Politique de confidentialité | À rédiger avant lancement |
| Mentions légales digitaldna.fr | À rédiger avant lancement |
| Registre de traitement RGPD | À créer |
| Contrat hébergement/maintenance | À rédiger |

---

## ✅ CHECKLIST LANCEMENT

### Avant lancement public
- [ ] Landing page digitaldna.fr live
- [ ] Formulaire fonctionnel (étapes 1 & 2)
- [ ] Paiement Stripe opérationnel
- [ ] Génération IA testée sur 5 métiers différents
- [ ] Déploiement Cloudflare Pages automatique
- [ ] Email de livraison fonctionnel
- [ ] Dashboard client accessible
- [ ] CGU / CGV / Mentions légales en ligne
- [ ] Bannière cookies RGPD
- [ ] Test bout-en-bout complet (achat → livraison → accès dashboard)
- [ ] Coupon bêta `BETADNA30` activé (30 places)

### Quotidien
- [ ] Vérifier nouveaux clients + sites en file d'attente
- [ ] Vérifier paiements et relances
- [ ] Répondre aux tickets support (< 24h)

### Hebdomadaire
- [ ] Revue KPIs (MRR, churn, NPS)
- [ ] Amélioration des templates IA (A/B sur qualité sites)
- [ ] Prospection cross-sell Amens

---

*Document créé le 2026-03-26 — Digital DNA v2.0*
*Prochaine révision : 2026-04-26*
