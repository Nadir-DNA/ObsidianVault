# Amens - Investigation: Compte non Premium après paiement Stripe

## 📋 Problème

**User report:** "Le compte est toujours pas prémium, après avoir confirmé sur Stripe"

---

## 🔍 Causes Possibles

### 1. **Webhook non appelé** (PLUS PROBABLE)

| Cause | Solution |
|-------|----------|
| Webhook URL non configurée | Ajouter `https://amens.fr/api/webhooks/stripe` |
| URL incorrecte | Vérifier dans Stripe Dashboard |
| SSL/HTTPS | Vérifier certificat |

### 2. **Webhook en erreur**

| Cause | Solution |
|-------|----------|
| Signature invalide | Vérifier `STRIPE_WEBHOOK_SECRET` |
| Code 500 | Vérifier logs Vercel |
| Metadata manquante | Vérifier `professional_id` |

### 3. **Base de données non mise à jour**

| Cause | Solution |
|-------|----------|
| Webhook OK mais DB fail | Vérifier Supabase logs |
| Constraint violation | Vérifier subscriptions table |

---

## 🔧 Investigation Steps

### Step 1: Vérifier Stripe Dashboard

```
1. Aller sur: https://dashboard.stripe.com/webhooks
2. Chercher le webhook pour Amens
3. Vérifier l'URL: https://amens.fr/api/webhooks/stripe
4. Cliquer sur "Attempts" pour voir les appels récents
5. Regarder les erreurs (si 4xx/5xx)
```

### Step 2: Vérifier les Events Stripe

```
1. Aller sur: https://dashboard.stripe.com/events
2. Filtrer par type: checkout.session.completed
3. Chercher le paiement récent
4. Vérifier metadata.professional_id
```

### Step 3: Vérifier Vercel Logs

```
1. Aller sur Vercel Dashboard
2. Functions → /api/webhooks/stripe
3. Vérifier les erreurs récentes
```

---

## 🚨 Solution Immédiate (Manuelle)

Si le webhook a échoué, mettre à jour manuellement:

### Option A: Via Stripe CLI

```bash
# Récupérer la subscription ID depuis Stripe Dashboard
stripe subscriptions retrieve sub_XXXXX

# Puis appeler le webhook manuellement avec les bonnes données
```

### Option B: Via SQL Supabase

```sql
-- Trouver le professionnel
SELECT id, user_id, subscription_active 
FROM professionals 
WHERE email = 'email_du_client@example.com';

-- Mettre à jour manuellement
UPDATE professionals 
SET subscription_active = true,
    subscription_end_date = '2026-04-30' -- 1 mois
WHERE id = 'professional_id';

-- Insérer dans subscriptions si pas présent
INSERT INTO subscriptions (
  id, professional_id, user_id, 
  stripe_subscription_id, status, plan_type,
  current_period_start, current_period_end
) VALUES (
  gen_random_uuid(),
  'professional_id',
  'user_id',
  'sub_XXXXX',
  'active',
  'premium_monthly',
  NOW(),
  NOW() + INTERVAL '1 month'
);
```

---

## 📊 Checklist Debug

- [ ] Webhook existe dans Stripe Dashboard?
- [ ] URL = `https://amens.fr/api/webhooks/stripe`?
- [ ] `STRIPE_WEBHOOK_SECRET` match dans .env?
- [ ] Events `checkout.session.completed` présents?
- [ ] `metadata.professional_id` présent dans l'event?
- [ ] Logs Vercel sans erreur?
- [ ] Subscription créée en DB?

---

## 🔧 Fix Permanent

### Vérifier Vercel Environment Variables:

```
STRIPE_SECRET_KEY=sk_live_...
STRIPE_WEBHOOK_SECRET=whsec_...
NEXT_PUBLIC_STRIPE_PRICE_ID_MONTHLY=price_...
NEXT_PUBLIC_STRIPE_PRICE_ID_YEARLY=price_...
NEXT_PUBLIC_APP_URL=https://amens.fr
```

### Vérifier Stripe Webhook Config:

1. Endpoints → Add endpoint
2. URL: `https://amens.fr/api/webhooks/stripe`
3. Events: `checkout.session.completed`, `customer.subscription.*`, `invoice.payment_failed`
4. Copier le `whsec_...` dans `STRIPE_WEBHOOK_SECRET`

---

## 📞 Questions à poser au client

1. A-t-il reçu un email de confirmation Stripe?
2. Quel email a-t-il utilisé?
3. A-t-il vu une page de succès?
4. À quelle date/heure a-t-il payé?

---

_Créé: 2026-03-30_
_Status: Investigation en cours_