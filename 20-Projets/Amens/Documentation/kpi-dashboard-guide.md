# KPI Dashboard Guide - Amens

## 📊 Vue d'ensemble

Guide complet pour le tracking et la visualisation des KPIs Amens.

---

## 1. MÉTRIQUES DÉFINITIONS

### 1.1 Attraction

| KPI | Définition | Formule | Source |
|-----|------------|---------|--------|
| **Visiteurs uniques** | Nombre de visiteurs distincts | Count(distinct users) | Google Analytics |
| **Taux de rebond** | % de visites sans interaction | (Bounces / Visits) × 100 | Google Analytics |
| **Pages vues** | Nombre total de pages consultées | Sum(pageviews) | Google Analytics |
| **Durée moyenne** | Temps passé sur le site | Total time / Sessions | Google Analytics |
| **Leads générés** | Contacts qualifiés capturés | Count(form submissions) | AgentCRM |
| **Taux conversion visiteur→lead** | % de visiteurs qui deviennent leads | (Leads / Visitors) × 100 | AgentCRM / GA |

### 1.2 Conversion

| KPI | Définition | Formule | Source |
|-----|------------|---------|--------|
| **Inscriptions pro** | Nouveaux professionnels inscrits | Count(new pro accounts) | Supabase |
| **Réservations** | Nombre de bookings confirmés | Count(bookings) | Supabase |
| **Taux conversion lead→booking** | % de leads qui réservent | (Bookings / Leads) × 100 | Supabase / AgentCRM |
| **Taux conversion global** | % de visiteurs qui réservent | (Bookings / Visitors) × 100 | Supabase / GA |
| **Panier moyen** | Revenue moyen par réservation | Revenue / Bookings | Stripe |
| **Taux d'abandon panier** | % de réservations non finalisées | (Abandons / Starts) × 100 | Analytics |

### 1.3 Revenue

| KPI | Définition | Formule | Source |
|-----|------------|---------|--------|
| **CA hebdomadaire** | Revenue total de la semaine | Sum(payments) | Stripe |
| **CA mensuel** | Revenue total du mois | Sum(payments) | Stripe |
| **MRR** | Revenue récurrent mensuel | Sum(subscriptions) | Stripe |
| **ARR** | Revenue récurrent annuel | MRR × 12 | Stripe |
| **Nombre de paiements** | Transactions réussies | Count(successful charges) | Stripe |
| **Taux d'échec paiement** | % de paiements échoués | (Failed / Total) × 100 | Stripe |

### 1.4 Social Media

| KPI | Définition | Formule | Source |
|-----|------------|---------|--------|
| **Followers totaux** | Audience cumulée | Sum(followers) | Instagram/TikTok |
| **Nouveaux followers** | Croissance hebdomadaire | Followers(week) - Followers(prev) | Instagram API |
| **Taux d'engagement** | % d'interaction par post | (Likes+Comments+Shares) / Followers × 100 | Instagram API |
| **Portée** | Nombre de comptes atteints | Reach | Instagram Insights |
| **Impressions** | Nombre d'affichages | Impressions | Instagram Insights |
| **CTR** | Taux de clics sur liens | (Clicks / Impressions) × 100 | Instagram Insights |

### 1.5 Satisfaction

| KPI | Définition | Formule | Source |
|-----|------------|---------|--------|
| **NPS** | Net Promoter Score | %Promoters - %Detractors | Survey |
| **CSAT** | Customer Satisfaction | Avg(rating 1-5) × 20 | Survey |
| **Taux de rétention** | % de clients revenants | (Returning / Total) × 100 | Supabase |
| **Churn rate** | % de clients perdus | (Lost / Total) × 100 | Supabase |

---

## 2. DASHBOARD SETUP GUIDE

### 2.1 Architecture Technique

```
┌─────────────────────────────────────────────────────────┐
│                    DATA SOURCES                         │
├─────────────┬─────────────┬─────────────┬───────────────┤
│  Supabase   │   Stripe    │  GA4/Plaus. │  Instagram    │
│  (bookings) │ (payments)  │  (traffic)  │  (social)     │
└──────┬──────┴──────┬──────┴──────┬──────┴───────┬───────┘
       │             │             │              │
       └─────────────┴─────────────┴──────────────┘
                          │
                          ▼
                 ┌─────────────────┐
                 │   Data Pipeline │
                 │   (optional)    │
                 └────────┬────────┘
                          │
                          ▼
                 ┌─────────────────┐
                 │   Dashboard     │
                 │   (Notion/DS)   │
                 └─────────────────┘
```

### 2.2 Option A: Dashboard Notion (Recommandé pour MVP)

#### Étape 1: Créer la base de données

1. Ouvrir Notion → Nouvelle page → "Database - Table"
2. Créer les propriétés suivantes:

```
- Date (Date)
- Visiteurs (Number)
- Leads (Number)
- Bookings (Number)
- Revenue (Number, €)
- Followers (Number)
- Notes (Text)
```

#### Étape 2: Créer les vues

**Vue "Weekly Summary":**
- Group by: Week (Date)
- Calculate: Sum pour chaque KPI

**Vue "Monthly Trends":**
- Group by: Month (Date)
- Chart: Line graph pour chaque KPI

#### Étape 3: Template de saisie hebdomadaire

Créer un template avec:
- Checklist de collecte des données
- Formules auto-calculées (taux de conversion, etc.)
- Section "Insights & Actions"

### 2.3 Option B: Google Data Studio / Looker Studio

#### Étape 1: Connecter les sources

1. **Google Analytics:**
   - Data Studio → Create → Data Source
   - Connector: Google Analytics
   - Select property: Amens

2. **Stripe:**
   - Use Stripe connector or CSV export
   - Map fields: amount, created, status

3. **Supabase:**
   - Export CSV weekly or use SQL connector
   - Query: SELECT COUNT(*) FROM bookings WHERE created_at > ...

#### Étape 2: Créer les pages

**Page 1: Executive Summary**
- Scorecards: CA, Bookings, Visitors, Conversion Rate
- Time comparison: WoW, MoM

**Page 2: Acquisition**
- Traffic sources pie chart
- Visitor trend line chart
- Lead funnel

**Page 3: Conversion**
- Booking funnel visualization
- Conversion rate by channel
- Abandonment analysis

**Page 4: Revenue**
- Revenue trend (line)
- Payment methods (pie)
- MRR growth

**Page 5: Social**
- Follower growth
- Engagement rate
- Top posts

### 2.4 Option C: Dashboard Custom (React + Recharts)

#### Stack technique:
- Frontend: React + TypeScript
- Charts: Recharts ou Chart.js
- Data: API calls to Supabase/Stripe
- Auth: Supabase Auth

#### Structure:
```
src/
├── components/
│   ├── Dashboard/
│   │   ├── KPICard.tsx
│   │   ├── TrendChart.tsx
│   │   └── FunnelChart.tsx
│   └── Layout/
│       └── DashboardLayout.tsx
├── hooks/
│   ├── useKPIData.ts
│   └── useDateRange.ts
├── services/
│   ├── supabase.ts
│   ├── stripe.ts
│   └── analytics.ts
└── pages/
    └── dashboard.tsx
```

### 2.5 Automatisation de la Collecte

#### Script Node.js (à exécuter quotidiennement):

```javascript
// scripts/collect-kpis.js
const { createClient } = require('@supabase/supabase-js');
const Stripe = require('stripe');

async function collectDailyKPIs() {
  const supabase = createClient(SUPABASE_URL, SUPABASE_KEY);
  const stripe = Stripe(STRIPE_SECRET_KEY);
  
  const yesterday = new Date();
  yesterday.setDate(yesterday.getDate() - 1);
  
  // Bookings
  const { count: bookings } = await supabase
    .from('bookings')
    .select('*', { count: 'exact', head: true })
    .gte('created_at', yesterday.toISOString());
  
  // Revenue
  const payments = await stripe.charges.list({
    created: { gte: Math.floor(yesterday.getTime() / 1000) }
  });
  const revenue = payments.data.reduce((sum, p) => sum + p.amount, 0);
  
  // Log to database or send to dashboard
  await supabase.from('daily_kpis').insert({
    date: yesterday.toISOString().split('T')[0],
    bookings,
    revenue: revenue / 100, // cents to euros
  });
}

collectDailyKPIs();
```

#### Cron job:
```bash
0 6 * * * cd ~/amens && node scripts/collect-kpis.js
```

---

## 3. WEEKLY REPORT TEMPLATE

### 3.1 Template Email/Notion

```markdown
# 📊 Rapport Hebdomadaire Amens
**Semaine:** [YYYY-WW]
**Période:** [DD/MM] - [DD/MM]
**Rédigé par:** [Agent/Humain]

---

## 🎯 KPIs de la Semaine

### Attraction
| KPI | Objectif | Réalisé | % | Trend |
|-----|----------|---------|---|-------|
| Visiteurs | 500 | [X] | [X]% | ⬆️/⬇️ |
| Leads | 20 | [X] | [X]% | ⬆️/⬇️ |

### Conversion
| KPI | Objectif | Réalisé | % | Trend |
|-----|----------|---------|---|-------|
| Bookings | 50 | [X] | [X]% | ⬆️/⬇️ |
| Taux conversion | 5% | [X]% | [X]% | ⬆️/⬇️ |

### Revenue
| KPI | Objectif | Réalisé | % | Trend |
|-----|----------|---------|---|-------|
| CA | €500 | €[X] | [X]% | ⬆️/⬇️ |
| Panier moyen | €10 | €[X] | [X]% | ⬆️/⬇️ |

### Social Media
| KPI | Objectif | Réalisé | % | Trend |
|-----|----------|---------|---|-------|
| Followers | 100 | [X] | [X]% | ⬆️/⬇️ |
| Posts | 5 | [X] | [X]% | ⬆️/⬇️ |

---

## 📈 Analyse

### ✅ Ce qui a bien fonctionné
- [Point 1]
- [Point 2]

### ⚠️ Points d'attention
- [Issue 1]
- [Issue 2]

### 💡 Insights
- [Observation 1]
- [Observation 2]

---

## 🎯 Actions Semaine Prochaine

| Priorité | Action | Responsable | Deadline |
|----------|--------|-------------|----------|
| 🔴 | [Action critique] | [Agent] | [Date] |
| 🟠 | [Action importante] | [Agent] | [Date] |
| 🟡 | [Amélioration] | [Agent] | [Date] |

---

## 📊 Cumul Mois/Trimestre

| KPI | Mois Cible | Mois Réalisé | Trimestre Cible | Trimestre Réalisé |
|-----|------------|--------------|-----------------|-------------------|
| Visiteurs | [X] | [X] | [X] | [X] |
| Leads | [X] | [X] | [X] | [X] |
| Bookings | [X] | [X] | [X] | [X] |
| CA | [X] | [X] | [X] | [X] |

```

### 3.2 Checklist de Collecte (Lundi 9h)

- [ ] Exporter GA4: Visiteurs semaine précédente
- [ ] Exporter AgentCRM: Nouveaux leads
- [ ] Query Supabase: Réservations confirmées
- [ ] Exporter Stripe: Revenue total
- [ ] Exporter Instagram: Followers + engagement
- [ ] Calculer les taux de conversion
- [ ] Comparer avec objectifs
- [ ] Rédiger insights
- [ ] Envoyer rapport équipe

### 3.3 Fréquence de Reporting

| Rapport | Fréquence | Destinataires | Canal |
|---------|-----------|---------------|-------|
| Daily | Quotidien (7h) | CEO, CTO | Telegram |
| Weekly | Lundi (11h) | Toute l'équipe | Notion + Email |
| Monthly | 1er du mois (10h) | Board, Investors | PDF + Meeting |
| Quarterly | Début trimestre | Board | Presentation |

---

## 4. ALERTES & SEUILS

### 4.1 Alertes Automatiques

| KPI | Seuil alerte | Action |
|-----|--------------|--------|
| Taux conversion < 2% | 2 jours consécutifs | Review funnel |
| Bookings < 10/semaine | Semaine en cours | Campaign review |
| CA < €200/semaine | Semaine en cours | Pricing review |
| Site down | 5 min | Alert CTO |
| Erreurs paiement > 10% | Quotidien | Technical review |

### 4.2 Escalation Matrix

| Issue | Niveau 1 | Niveau 2 | Niveau 3 |
|-------|----------|----------|----------|
| Technique | Neo (CTO) | Builder | Nadir |
| Marketing | Madmen (CMO) | Hunter | Nadir |
| Revenue | CEO | - | Nadir |
| Urgent | Telegram alert | Phone | - |

---

## 5. RESSOURCES

### 5.1 Liens Utiles

- **Google Analytics:** [Lien](https://analytics.google.com)
- **Stripe Dashboard:** [Lien](https://dashboard.stripe.com)
- **Supabase:** [Lien](https://supabase.com)
- **AgentCRM:** [Lien](http://localhost:3000)
- **Instagram Insights:** App mobile

### 5.2 Contacts

| Rôle | Nom | Contact |
|------|-----|---------|
| CEO | Nadir | Telegram |
| CTO | Neo | agent:neo:* |
| CMO | Madmen | agent:madmen:* |

---

## 6. HISTORIQUE DES VERSIONS

| Version | Date | Auteur | Changes |
|---------|------|--------|---------|
| 1.0 | 2026-03-30 | Writer | Création document |

---

_Document créé: 2026-03-30_
_Dernière mise à jour: 2026-03-30_
