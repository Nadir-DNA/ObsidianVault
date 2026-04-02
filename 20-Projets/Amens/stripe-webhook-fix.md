# Amens - Stripe Webhook Fix

**Date:** 2026-03-30 12:45
**Issue:** Subscription non activée après paiement Stripe

---

## 🔴 Problème

**Client:** De Sadeleer Rudy
**Email:** charleroi@chmainfluxvital.com
**Issue:** Compte non passé en premium après paiement

---

## 📊 Diagnostic

| Élément | Status |
|---------|--------|
| **Paiement Stripe** | ✅ Effectué |
| **Subscription Stripe** | ✅ Active (sub_1TGbr6Hgc2F67UfqtVEv01pL) |
| **Code promo** | ✅ BETAAMENS (100% OFF 12 mois) |
| **Webhook** | ❌ URL incorrecte (www vs non-www) |
| **DB mise à jour** | ❌ Non (webhook pas appelé) |

---

## ✅ Actions Effectuées

### 1. Fix Manuel pour Rudy

```sql
-- Updated professionals table
UPDATE professionals
SET subscription_active = true,
    subscription_end_date = '2027-03-30'
WHERE id = 'be2a41cb-b1ca-419a-99ae-d9ae7867c30a';

-- Created subscription record
INSERT INTO subscriptions (...)
VALUES (sub_rudy_manual_1774867351, ...);
```

### 2. Fix Permanent Webhook

| Action | Détail |
|--------|--------|
| **URL corrigée** | `www.amens.fr` → `amens.fr` |
| **Webhooks supprimés** | 3 anciens webhooks supprimés |
| **Webhook actif** | 1 seul: `https://amens.fr/api/webhooks/stripe` |

---

## 📋 Webhook Final

```
ID: we_1TCe4jHgc2F67Ufqb3sppWfr
URL: https://amens.fr/api/webhooks/stripe
Status: enabled
Events:
  - checkout.session.completed
  - customer.subscription.updated
  - customer.subscription.deleted
  - invoice.payment_failed
```

---

## 🔧 Cause Racine

**Le webhook utilisait `www.amens.fr` mais le site est sur `amens.fr` (sans www).**

Quand Stripe appelait le webhook, la redirection www → non-www pouvait perdre le POST body, causant l'échec silencieux.

---

## 🎯 Résultat

- ✅ **Rudy** → Compte premium activé (jusqu'au 30/03/2027)
- ✅ **Webhook** → Corrigé pour les futurs paiements
- ✅ **Base de données** → À jour

---

## 📞 Message au Client

```
Bonjour Rudy,

✅ Votre compte est maintenant activé !

Votre abonnement Premium est actif jusqu'au 30 mars 2027
grâce au code promo BETAAMENS (12 mois gratuits).

Bienvenue sur Amens ! 🎉

L'équipe Amens
```

---

_Fix appliqué le 2026-03-30 12:45_