# Stripe Testing Setup - Amens

## 🎯 Overview

Complete Stripe testing configuration for local development and production.

---

## 🔑 Environment Variables

### `.env.local` (Development)

```bash
# Live Keys (for production testing)
NEXT_PUBLIC_STRIPE_PRICE_ID_MONTHLY="price_1SwNcEHgc2F67UfqJ1CgpEhX"
NEXT_PUBLIC_STRIPE_PRICE_ID_YEARLY="price_1SwNdnHgc2F67Ufq5PcpWFP2"
NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY="pk_live_..."
STRIPE_SECRET_KEY="sk_live_..."
STRIPE_WEBHOOK_SECRET="whsec_..."

# Test Keys (for local testing)
STRIPE_TEST_PUBLISHABLE_KEY="pk_test_..."
STRIPE_TEST_SECRET_KEY="sk_test_..."
STRIPE_TEST_WEBHOOK_SECRET="whsec_test_..."
NEXT_PUBLIC_APP_URL="http://localhost:3000"
```

### `.env.production` (Production)

```bash
NEXT_PUBLIC_STRIPE_PRICE_ID_MONTHLY="price_..."
NEXT_PUBLIC_STRIPE_PRICE_ID_YEARLY="price_..."
NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY="pk_live_..."
STRIPE_SECRET_KEY="sk_live_..."
STRIPE_WEBHOOK_SECRET="whsec_..."
NEXT_PUBLIC_APP_URL="https://amens.fr"
```

---

## 🧪 Testing Workflow

### 1. Local Testing with Stripe CLI

**Install Stripe CLI:**
```bash
# macOS
brew install stripe/stripe-cli/stripe

# Or download from: https://stripe.com/docs/stripe-cli
```

**Authenticate:**
```bash
stripe login
```

**Start Webhook Forwarding:**
```bash
cd ~/projects/amens
stripe listen --forward-to localhost:3000/api/webhooks/stripe
```

**Trigger Test Events:**
```bash
# Test checkout completion
stripe trigger checkout.session.completed \
  --add payment_intent:object:metadata:professional_id=test_123

# Test subscription update
stripe trigger customer.subscription.updated

# Test payment failure
stripe trigger invoice.payment_failed
```

### 2. Automated Test Script

**Run the test script:**
```bash
cd ~/projects/amens
./scripts/test-stripe-webhook.sh
```

**What it does:**
- Checks Stripe CLI installation
- Verifies authentication
- Starts webhook forwarder
- Triggers test events automatically

---

## 📋 Test Cases

### Checkout Flow Test

| Step | Action | Expected Result |
|------|--------|-----------------|
| 1 | Navigate to `/onboarding/professional` | Form displays |
| 2 | Fill business info | Validation passes |
| 3 | Select Premium plan | Redirects to Stripe |
| 4 | Complete test payment | Success page shows |
| 5 | Webhook received | `checkout.session.completed` processed |
| 6 | DB updated | `professionals.subscription_active = true` |
| 7 | Subscription created | Record in `subscriptions` table |

### Promo Code Test (BIENVENUE3)

| Step | Action | Expected Result |
|------|--------|-----------------|
| 1 | Enter `BIENVENUE3` in promo field | Code validates |
| 2 | Click "Valider" | Shows "3 mois offerts" |
| 3 | Complete checkout | Stripe applies discount |
| 4 | Verify invoice | First 3 months = €0 |

### Webhook Handler Tests

| Event Type | Handler | DB Updates |
|------------|---------|------------|
| `checkout.session.completed` | ✅ Implemented | professionals + subscriptions |
| `customer.subscription.updated` | ✅ Implemented | subscriptions + professionals |
| `customer.subscription.deleted` | ✅ Implemented | subscriptions + professionals |
| `invoice.payment_failed` | ✅ Implemented | subscriptions (past_due) |

---

## 🔍 Debugging

### Check Webhook Logs

**Stripe Dashboard:**
```
https://dashboard.stripe.com/webhooks
→ Select webhook → View attempts
```

**Local Logs:**
```bash
# Watch application logs
tail -f ~/.pm2/logs/amens-*.log

# Or check Vercel logs
vercel logs amens --follow
```

### Common Issues

| Issue | Cause | Solution |
|-------|-------|----------|
| Webhook 400 | Missing signature | Check `stripe-signature` header |
| Webhook 401 | Invalid secret | Update `STRIPE_WEBHOOK_SECRET` |
| Webhook 500 | DB error | Check Supabase connection |
| Subscription not activated | Webhook not called | Verify URL in Stripe Dashboard |
| URL mismatch | www vs non-www | Use `https://amens.fr` (no www) |

---

## 📊 Production Webhook Configuration

**Current Production Webhook:**

| Property | Value |
|----------|-------|
| **URL** | `https://amens.fr/api/webhooks/stripe` |
| **Status** | Active |
| **Events** | `checkout.session.completed`, `customer.subscription.*`, `invoice.payment_failed` |
| **API Version** | 2026-02-25.clover |

**Verify in Stripe Dashboard:**
```
https://dashboard.stripe.com/webhooks
1. Find Amens webhook
2. Click "Edit"
3. Verify URL and events
4. Check "Attempt history" for recent calls
```

---

## 🧪 Test Card Numbers

**Success:**
- `4242 4242 4242 4242` - Visa (always succeeds)

**Decline:**
- `4000 0000 0000 0002` - Declined (insufficient funds)
- `4000 0000 0000 9995` - Declined (expired card)

**3D Secure:**
- `4000 0027 6000 3184` - Requires authentication

**Reference:** https://stripe.com/docs/testing#cards

---

## 📁 Related Files

| File | Purpose |
|------|---------|
| `src/app/api/webhooks/stripe/route.ts` | Webhook handler |
| `src/lib/stripe.ts` | Stripe client config |
| `src/actions/professional.ts` | Checkout session creation |
| `src/actions/promo.ts` | Promo code validation |
| `scripts/test-stripe-webhook.sh` | Automated test script |
| `supabase/migrations/*_promo_codes_table.sql` | Promo codes table |

---

## ✅ Checklist

### Setup
- [x] Stripe CLI installed
- [x] CLI authenticated (`stripe login`)
- [x] Test keys in `.env.local`
- [x] Webhook handler implemented
- [x] Test script created

### Testing
- [ ] Run `./scripts/test-stripe-webhook.sh`
- [ ] Test checkout flow with test card
- [ ] Test BIENVENUE3 promo code
- [ ] Verify webhook events in logs
- [ ] Confirm DB updates

### Production
- [x] Webhook URL configured (no www)
- [x] All events subscribed
- [x] Secret in `.env.production`
- [x] Manual fix applied for Rudy (first customer)

---

## 🚀 Next Steps

1. **Deploy promo code migration:**
   ```bash
   cd ~/projects/amens
   npx supabase db push
   ```

2. **Test BIENVENUE3 end-to-end:**
   - Local dev server
   - Enter promo code
   - Complete checkout
   - Verify 3 months free

3. **Monitor production webhooks:**
   - Check Stripe Dashboard daily
   - Alert on failed webhook attempts

---

_Créé: 2026-03-30 | Neo Agent_
