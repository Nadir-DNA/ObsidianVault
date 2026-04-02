# Amens - Rapport Inscriptions & Abonnements

**Date:** 30 mars 2026

---

## 📊 Résumé Exécutif

| Métrique | Valeur |
|----------|--------|
| **Professionnels inscrits** | 12 |
| **Abonnés actifs** | 3 (25%) |
| **Non abonnés** | 9 (75%) |
| **Subscriptions Stripe** | 14 actives |

---

## 📅 Inscriptions par Mois

| Mois | Nouveaux |
|------|----------|
| **Février 2026** | 5 |
| **Mars 2026** | 7 |
| **Total** | **12** |

---

## 👥 Liste des Professionnels

| Business | Sub | Fin abonnement | Date inscription |
|----------|-----|----------------|------------------|
| L'Essence Ciel | ❌ | - | 29/03/2026 |
| Thomas Bernard - CrossFit Coach | ✅ | 30/03/2027 | 27/03/2026 |
| Jean-Marc Perrin - Ostéopathe | ❌ | - | 27/03/2026 |
| Alexandre Chen - Coach Running | ❌ | - | 26/03/2026 |
| Émilie Martin - Sophrologue | ❌ | - | 26/03/2026 |
| Julie Nguyen - Kinésithérapeute | ❌ | - | 19/03/2026 |
| Thomas Martin - Coach Sportif | ✅ | - | 19/03/2026 |
| Camille Dubois - Naturopathe | ❌ | - | 22/02/2026 |
| Marie Petit - Coach Pilates | ❌ | - | 17/02/2026 |
| Cabinet Berthier | ✅ | 12/02/2027 | 12/02/2026 |
| Matthieu Laurent - Coach Personnel | ❌ | - | 03/02/2026 |
| Sophie Moreau - Yoga & Bien-être | ❌ | - | 03/02/2026 |

---

## 💳 Stripe Stats

| Métrique | Valeur |
|----------|--------|
| **Customers** | 13 |
| **Subscriptions actives** | 14 |
| **Charges réussies** | 0€ (promo codes) |
| **Checkout sessions** | 20 |
| **Sessions complétées** | 1 |
| **Sessions ouvertes** | 1 |

---

## ⚠️ Écart Identifié

| Source | Subscriptions |
|--------|---------------|
| **Stripe** | 14 actives |
| **Supabase** | 3 actives |
| **Écart** | **11 non synchronisées** |

### Cause:
- Webhook Stripe pas toujours appelé
- Certaines subscriptions créées manuellement dans Stripe
- Pas de synchronisation automatique

---

## 🎯 Taux de Conversion

| Funnel | Nombre | Taux |
|--------|--------|------|
| **Inscrits** | 12 | 100% |
| **Ont tenté paiement** | 2 | 17% |
| **Abonnés actifs** | 3 | 25% |

---

## 📋 Recommandations

### 1. Fix Webhook (URGENT)
- Vérifier que le webhook est bien appelé
- Logger tous les événements Stripe

### 2. Synchronisation
- Script de sync Stripe → Supabase
- Vérifier les subscriptions orphelines

### 3. Améliorer Conversion
- 9/12 n'ont pas d'abonnement
- Relancer par email
- Offre d'essai?

---

_Rapport généré le 30/03/2026_