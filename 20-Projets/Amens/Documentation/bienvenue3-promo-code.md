# Code Promo BIENVENUE3 - Implementation

## 🎁 Offre

- **Code:** `BIENVENUE3`
- **Offre:** 3 mois gratuits
- **Cible:** Nouveaux professionnels
- **Validité:** Illimitée

---

## 📁 Fichiers Créés/Modifiés

### 1. `src/actions/promo.ts` (Nouveau)
**Purpose:** Validation des codes promo

**Functions:**
- `validatePromoCode(code: string)` - Valide un code promo (local + Stripe)
- `validateBienvenue3()` - Hardcoded BIENVENUE3 validation

---

### 2. `supabase/migrations/20260330_create_promo_codes_table.sql` (Nouveau)
**Purpose:** Table de stockage des codes promo

**Schema:**
```sql
promo_codes (
  id, code, description,
  discount_type (percent|fixed),
  discount_value,
  duration_months,
  is_active,
  usage_limit, usage_count,
  expires_at, metadata
)
```

**À déployer:**
```bash
cd ~/projects/amens
npx supabase db push
```

---

### 3. `src/app/onboarding/professional/page.tsx` (Modifié)
**Changes:**
- Ajout import `validatePromoCode`
- Ajout state: `promoCode`, `promoValidated`, `promoValidating`, `promoError`
- Ajout fonction `handleValidatePromoCode()`
- Ajout fonction `handleRemovePromoCode()`
- Update `handleSubscribe()` pour passer le promo code
- UI: Section code promo dans step 4 (Abonnement)

**UI Features:**
- Input field avec validation en temps réel
- Affichage du code validé avec durée
- Bouton pour retirer le code
- Message d'erreur si invalide

---

### 4. `src/actions/professional.ts` (Modifié)
**Changes:**
- `createCheckoutSession()` accepte maintenant `promoCode?: string`
- Passe le code promo à Stripe via `discounts` array
- Ajoute le code promo dans les metadata de session
- URL de succès inclut le code promo en query param

---

### 5. `src/components/landing/PricingSection.tsx` (Déjà présent)
**Contient:**
- Encart "OFFRE DE BIENVENUE" avec code BIENVENUE3
- Mention "3 mois gratuits"
- Visible sur la landing page

---

## 🔄 Workflow Utilisateur

```
1. Professional s'inscrit
   ↓
2. Remplit activité + localisation
   ↓
3. Step 4: Choix abonnement
   ↓
4. Voit section "Code promotionnel"
   ↓
5. Saisit "BIENVENUE3"
   ↓
6. Clique "Valider"
   ↓
7. Code appliqué: "3 mois offerts"
   ↓
8. Clique "Souscrire"
   ↓
9. Stripe Checkout avec discount appliqué
   ↓
10. Paiement → 3 mois gratuits puis 29€/mois
```

---

## 🔧 Déploiement

### 1. Push migration Supabase
```bash
cd ~/projects/amens
npx supabase db push
```

### 2. Vérifier table promo_codes
```sql
SELECT * FROM promo_codes WHERE code = 'BIENVENUE3';
```

### 3. Test local
```bash
npm run dev
# Naviguer vers /onboarding/professional
# Tester code BIENVENUE3
```

---

## ✅ Checklist

- [x] Action promo.ts créée
- [x] Migration SQL créée
- [x] Onboarding page mise à jour
- [x] Checkout session mis à jour
- [x] Pricing section landing page (déjà fait)
- [ ] Migration déployée sur Supabase
- [ ] Test end-to-end effectué
- [ ] Email de bienvenue mis à jour (TODO)

---

## 📧 Email de Bienvenue (TODO)

**À ajouter dans `src/lib/email/templates.ts`:**

```typescript
interface WelcomeEmailParams {
  clientFirstName: string
  promoCode?: string
  discountMonths?: number
}

export function welcomeEmail({ clientFirstName, promoCode, discountMonths }: WelcomeEmailParams) {
  const content = `
    <h1>Bienvenue sur Amens, ${clientFirstName} !</h1>
    ${promoCode ? `
      <p>Votre code promo <strong>${promoCode}</strong> a été appliqué.</p>
      <p><strong>${discountMonths} mois offerts !</strong></p>
    ` : ''}
    ...
  `
  return shell(content)
}
```

---

## 🎯 Metrics à Tracker

| Event | Property | Value |
|-------|----------|-------|
| `promo_code_entered` | code | BIENVENUE3 |
| `promo_code_validated` | code, duration | BIENVENUE3, 3 |
| `checkout_started` | promo_applied | true/false |
| `subscription_created` | promo_code, discount_months | BIENVENUE3, 3 |

---

_Créé: 2026-03-30 | Builder Agent_
