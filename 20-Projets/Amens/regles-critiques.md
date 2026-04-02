# Amens - Règles Critiques

## ⚠️ Règles de Déploiement

### 🔴 RÈGLE ABSOLUE

**JAMAIS DE PUSH EN PRODUCTION SANS APPROBATION DE NADIR**

| Action | Statut |
|--------|--------|
| Deploy PROD | ❌ Interdit sans validation |
| Merge main | ❌ Interdit sans validation |
| Push live | ❌ Interdit sans validation |
| Changes visibles | ❌ Interdit sans validation |

### ✅ Workflow Obligatoire

```
Code → STAGING → Test → Demande validation → Nadir OK → PROD
```

### 📋 Checklist Avant PROD

- [ ] Code review fait
- [ ] Tests E2E passent
- [ ] Testé sur STAGING
- [ ] **Validation Nadir obtenue** ← OBLIGATOIRE
- [ ] Plan de rollback prêt

---

## 📣 Code Promotionnel BIENVENUE3

### Offre

| Élément | Valeur |
|---------|--------|
| **Code** | `BIENVENUE3` |
| **Réduction** | 3 mois gratuits |
| **Cible** | Nouveaux professionnels |
| **Validité** | Illimitée |

### Implémentation

**Places à intégrer:**
- [ ] Landing page (section pricing)
- [ ] Formulaire inscription pro
- [ ] Email de bienvenue
- [ ] Posts Instagram/TikTok
- [ ] Démonstrations commerciales

**Code à ajouter:**
```typescript
// Dans le formulaire d'inscription pro
const PROMO_CODE = 'BIENVENUE3';
const PROMO_DISCOUNT = {
  months: 3,
  type: 'free'
};

// Validation
if (promoCode === PROMO_CODE && isNewUser) {
  applyPromo(PROMO_DISCOUNT);
}
```

### Marketing

**Message type:**
> "🎁 **BIENVENUE3** - 3 mois gratuits pour démarrer votre activité sur Amens!"

---

## 🔗 Liens

- [[MEMORY.md|Règles globales]]
- [[boucle-objectifs|Objectifs]]

---

_Created: 2026-03-29_
_Critical rules - DO NOT DELETE_