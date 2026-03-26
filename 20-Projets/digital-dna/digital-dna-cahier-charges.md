# 📋 CAHIER DES CHARGES - Digital DNA

## 🏢 INFORMATIONS GÉNÉRALES

| Champ | Valeur |
|-------|--------|
| **Nom du projet** | Digital DNA |
| **Type** | Service de création de sites vitrines automatisés par IA |
| **Tagline** | "Votre site pro livré en 10 minutes" |
| **Prix à partir de** | 10€/mois ou 199€ one-shot |
| **Date de création** | 2026-03-26 |

---

## 🎯 POSITIONNEMENT

### Problème résolu
Les professionnels ont besoin d'un site web mais:
- WordPress/Wix sont trop complexes
- Les agences sont trop chères (1000-5000€)
- Le temps de création est trop long (semaines)

### Solution
Génération automatique par IA en 10 minutes, à partir de 10€/mois.

### Cible
- Kinésithérapeutes
- Sophrologues
- Coachs sportifs
- Naturopathes
- Avocats
- Notaires
- Artisans
- Petits commerçants

---

## 💰 OFFRES COMMERCIALES

### Offre Starter - 10€/mois
| Inclus |
|--------|
| Site vitrine responsive (max 5 pages) |
| Nom de domaine OFFERT (.fr / .com / .net) |
| Hébergement SSL inclus |
| Design IA personnalisé |
| Formulaire contact basique |
| Google Business sync |
| Support email |

### Offre Pro - 19€/mois
| Starter + |
|-----------|
| Formulaire de contact avancé |
| Intégration calendrier |
| SEO basic (méta, sitemap) |
| Google Analytics |
| Modification illimitée |

### Offre Premium - 29€/mois
| Pro + |
|--------|
| Blog intégré (illimités) |
| SEO avancé |
| Formation coaching 30min/mois |
| Priority support |
| Mises à jour sécurité |

### One-shot - 199€
| Premium sans abonnement |
|--------------------------|
| Identique au Premium |
| Sans maintenance (49€/mois optionnel) |

---

## ⚙️ FONCTIONNALITÉS TECHNIQUES

### 1. FORMULAIRE DE COMMANDE

| Champ | Type | Obligatoire | Description |
|-------|------|-------------|-------------|
| Nom entreprise | text | ✅ | Nom affiché sur le site |
| Métier | select | ✅ | Choisit le template |
| Ville | text | ✅ | Pour SEO local |
| Couleurs préférées | color picker | ❌ | Palette du site |
| Logo | file upload | ❌ | PNG/JPG, max 2MB |
| Photos | file upload | ❌ | Max 5 photos |
| Description | textarea | ✅ | 50-500 caractères |
| Email | email | ✅ | Pour compte client |
| Téléphone | tel | ❌ | Affiché sur le site |
| Facebook | url | ❌ | Lien réseau social |
| Instagram | url | ❌ | Lien réseau social |
| Google Business | url | ❌ | Import données auto |

### 2. IMPORT GOOGLE BUSINESS

| Fonctionnalité | Description |
|----------------|-------------|
| OAuth2 connexion | Client autorise accès |
| Import nom | depuis Google |
| Import adresse | depuis Google |
| Import téléphone | depuis Google |
| Import photos | depuis Google (max 3) |
| Import horaires | depuis Google |
| Import avis | affichage des 5 derniers |

### 3. GÉNÉRATION IA

#### Inputs du prompt
```
Template basé sur: {metier}
Ville: {ville}
Couleurs: {couleurs}
Nom: {nom}
Description: {description}
Photos: {photos}
```

#### Structure du site généré
```
/index.html          → Page principale
/style.css          → Styles (Tailwind)
/script.js          → Interactions
/images/            → Photos uploadées
/favicon.ico       → Favicon auto
/robots.txt         → SEO
/sitemap.xml        → Google
```

#### Spécifications techniques
- Framework: HTML5 + TailwindCSS
- Responsive: Mobile First (320px → 1920px)
- Performance: Lighthouse > 90
- Accessibilité: WCAG A11y

### 4. PERSONNALISATION

| Paramètre | Modifiable | Prix |
|-----------|------------|------|
| Couleurs | ✅ Illimité | Inclus |
| Photos | ✅ 5 max | Inclus |
| Texte | ✅ Illimité | Inclus |
| Pages | ✅ 5 → 10 | +9€/mois |
| Blog | ✅ Illimité | Inclus (Premium) |
| Formulaire | ✅ Configuration | Inclus |
| Calendrier | ✅ Intégration | +9€/mois |

### 5. HÉBERGEMENT & DOMAINE

| Service | Provider | Coût |
|---------|----------|------|
| Hébergement | Cloudflare Pages | 0€/mois |
| CDN | Cloudflare | 0€/mois |
| SSL | Cloudflare | 0€/mois |
| Domaine | Namecheap | ~12€/an |

#### Processus commande domaine
```
1. Client choisit domaine dans formulaire
2. Script vérifie disponibilité API Namecheap
3. Si dispo → ajout au panier (~12€)
4. Paiement via Stripe
5. Création DNS automatique
6. Configuration Cloudflare
```

### 6. DÉPLOIEMENT AUTOMATIQUE

| Étape | Outil | Temps |
|-------|-------|-------|
| Génération HTML | AI (prompt) | 30 sec |
| Upload assets | GitHub API | 10 sec |
| Déploiement | Vercel/Cloudflare | 30 sec |
| SSL | Auto (Cloudflare) | 1 min |
| **Total** | | **~2 min** |

### 7. ESPACE CLIENT

| Fonctionnalité | Description |
|----------------|-------------|
| Dashboard | Voir sites, status |
| Modifier site | Éditer textes/photos |
| Renouveler | Payer abonnement |
| Support | Ouvrir ticket |
| Statistiques | Vues, conversions |

### 8. PAIEMENT

#### Stripe Integration
- ✅ Stripe Checkout (cartes)
- ✅ Paiement récurrent (abonnement)
- ✅ Paiement one-shot
- ✅ Facturation auto
- ✅ Rappels paiement
- ✅ Gestion annulation

#### Prix Stripe
- Paiement en ligne: 1.4% + 25c
- Abonnement: 0.5% par transaction

---

## 🔌 INTÉGRATIONS

### Google Business
- OAuth2
- Import données
- Sync avis

### Google Analytics 4
- Script auto-injecté
- Events: page_view, contact_click

### Calendriers
| Provider | Support |
|----------|----------|
| Calendly | ✅ API |
| Cal.com | ✅ API |
| Google Calendar | ✅ API |

### Emailing
- Résend (transactionnel)
- Bienvenue
- Confirmation paiement
- Rappel renouvellement

### SMS (optionnel)
- Twilio / OVH
- Confirmation commande

---

## 🔒 SÉCURITÉ

| Mesure | Implémentation |
|--------|----------------|
| SSL/TLS | Cloudflare (auto) |
| DDoS protection | Cloudflare (inclus) |
| Backup | Git (auto) |
| Mises à jour | Automatiques |
| Mot de passe | BCrypt |
| 2FA | Optionnel |

---

## 📊 TABLEAUX DE BORD

### Dashboard Admin
| Métrique | Description |
|----------|-------------|
| Total clients | Nombre total |
| MRR | Revenue mensuel |
| Churn | Taux désabonnement |
| Sites actifs | En ligne |
| Sites en attente | À générer |

### Dashboard Client
| Métrique | Description |
|----------|-------------|
| Statut site | En ligne/En maintenance |
| Vues | Nombre visiteurs |
| Formulaires | Messages reçus |
| Domaine | Status DNS |
| Prochain paiement | Date |

---

## 📱 RESPONSIVE

| Breakpoint | Width |
|------------|-------|
| Mobile | 320px - 767px |
| Tablette | 768px - 1023px |
| Desktop | 1024px - 1919px |
| Large | 1920px+ |

---

## ♿ ACCESSIBILITÉ

| Niveau | Cible |
|--------|-------|
| Images | Alt text auto |
| Contraste | AA minimum |
| Navigation | Keyboard |
| Screen reader | ARIA labels |

---

## 📈 PIPELINE CLIENT

```
┌─────────────┐    ┌─────────────┐    ┌─────────────┐    ┌─────────────┐
│  FORMULAIRE │───▶│   PAIEMENT  │───▶│  GÉNÉRATION │───▶│  LIVRAISON  │
│   (5 min)   │    │   (Stripe)  │    │  (AI ~2min)  │    │  (Email)    │
└─────────────┘    └─────────────┘    └─────────────┘    └─────────────┘
      │                                        │
      ▼                                        ▼
┌─────────────┐                         ┌─────────────┐
│  ENVOI     │                         │  ESPACE    │
│  LIEN      │                         │  CLIENT    │
│  PAIEMENT  │                         │  (access)  │
└─────────────┘                         └─────────────┘
```

---

## 🎯 OBJECTIFS & KPI

### M1 (30 jours)
- 5 clients
- 50€ MRR
- 1 site généré

### M3 (90 jours)
- 20 clients
- 200€ MRR
- Process automatisé

### M6 (180 jours)
- 50 clients
- 500€ MRR
- 2升upsell/mois

### M12 (365 jours)
- 100 clients
- 1000€ MRR
- ROI positif

---

## 🛠 TECH STACK

| Category | Technology |
|----------|------------|
| Frontend | Next.js 14 |
| Styling | TailwindCSS |
| AI | Claude API / GPT-4 |
| Hosting | Cloudflare Pages |
| Domains | Namecheap API |
| Paiement | Stripe |
| Email | Resend |
| Database | Supabase |
| Auth | Supabase Auth |
| SMS | OVH Telecom |

---

## 📝 DÉFINITIONS

| Terme | Définition |
|-------|------------|
| **MRR** | Monthly Recurring Revenue - Revenu mensuel récurrent |
| **Churn** | Taux de clients qui partent |
| **Upsell** | Vente supplémentaire à un client existant |
| **LTV** | Lifetime Value - Revenu total généré par un client |
| **CAC** | Customer Acquisition Cost - Coût d'acquisition d'un client |
| **One-shot** | Paiement unique (pas d'abonnement) |

---

## ✅ CHECKLIST LIVRAISON

### Avant lancement
- [ ] Template site optimisé
- [ ] Formulaire commande fonctionnel
- [ ] Paiement Stripe configuré
- [ ] Email bienvenus testé
- [ ] DNS domaine vérifié
- [ ] SSL activé
- [ ] CGU validées
- [ ] Mentions légales

### Quotidien
- [ ] Nouveau(x) site(s) généré(s)
- [ ] Paiements vérifiés
- [ ] Support client répond

### Hebdomadaire
- [ ] KPIdashboard
- [ ] Améliorations site
- [ ] ProspectLinkedIn

---

*Document créé le 2026-03-26*
*Digital DNA - Cahier des charges v1.0*