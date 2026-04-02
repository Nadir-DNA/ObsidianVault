# Fieat - Rapport d'Amélioration

**Date:** 2026-03-30
**Version:** 1.0.0
**Status:** En développement

---

## 🔴 P0 - CRITIQUE (Bloquant pour production)

### 1. **Rotation des clés Supabase** 🔴

**Problème:** Les clés ont été exposées sur GitHub (même si l'historique a été nettoyé).

**Action:**
```
1. Aller sur https://supabase.com/dashboard
2. Projet → Settings → API
3. Cliquer "Reset" sur la clé anon
4. Copier la nouvelle clé dans .env
```

**Estimation:** 5 min

---

### 2. **Erreur Tracking (Sentry)** 🔴

**Problème:** Aucun système de tracking d'erreurs en production.

**Impact:** Impossible de diagnostiquer les bugs utilisateurs.

**Action:**
```bash
npm install @sentry/react
```

```typescript
// src/main.tsx
import * as Sentry from "@sentry/react";

if (import.meta.env.PROD) {
  Sentry.init({
    dsn: import.meta.env.VITE_SENTRY_DSN,
    tracesSampleRate: 0.1,
  });
}
```

**Estimation:** 2h

---

### 3. **Tests de Build Android** 🔴

**Problème:** L'app n'a jamais été testée sur un vrai device Android.

**Action:**
```bash
cd ~/projects/fieat
npx cap open android
# Run sur émulateur ou device physique
```

**Tests à effectuer:**
- [ ] Login/Signup fonctionne
- [ ] Génération de plans fonctionne
- [ ] Offline mode fonctionne
- [ ] Notifications (si implémentées)

**Estimation:** 4h

---

### 4. **Variables d'environnement en Production** 🔴

**Problème:** Les variables ne sont pas configurées pour le build de production.

**Action:**
- Créer `.env.production` pour Vercel/Netlify
- Ou configurer via dashboard (Vercel Environment Variables)

**Estimation:** 30 min

---

## 🟠 P1 - HAUTE PRIORITÉ (Avant Play Store)

### 5. **Keystore de signature** 🟠

**Problème:** Impossible de publier sur Play Store sans signature.

**Action:**
```bash
cd ~/projects/fieat/android
keytool -genkey -v -keystore fieat-release.keystore \
  -alias fieat \
  -keyalg RSA \
  -keysize 2048 \
  -validity 10000

# Garder ce fichier SÉCURISÉ (pas dans git!)
```

**Estimation:** 30 min

---

### 6. **Assets Play Store** 🟠

**Problème:** Manquent pour la publication.

| Asset | Taille | Status |
|-------|--------|--------|
| App icon | 512x512 | ⚠️ Existe |
| Feature graphic | 1024x500 | ❌ Manquant |
| Screenshots phone | 1080x1920 | ❌ Manquant (min 2) |
| Screenshots tablet | 16:9 | ❌ Manquant |

**Estimation:** 2h

---

### 7. **Privacy Policy + Terms** 🟠

**Problème:** Obligatoires pour Play Store.

**Action:**
- Créer `privacy-policy.md`
- Créer `terms-of-service.md`
- Héberger sur le site ou GitHub Pages

**Template:** https://app-privacy-policy-generator.com/

**Estimation:** 1h

---

### 8. **Console.logs restants** 🟠

**Problème:** ~100 console.logs dans le code source.

**Impact:** Information leakage, performance.

**Action:**
```bash
# Option 1: Script de suppression
grep -rl "console\." src/ | xargs sed -i '/console\./d'

# Option 2: Remplacer par logger
import { logger } from '@/lib/logger';
logger.debug('message'); // Only logs in dev
```

**Estimation:** 1h

---

### 9. **Bundle Size** 🟠

**Problème:** Bundle > 500KB (warning lors du build).

**Actuel:** 872 KB (256 KB gzipped)

**Action:**
```typescript
// vite.config.ts - Add code splitting
build: {
  rollupOptions: {
    output: {
      manualChunks: {
        vendor: ['react', 'react-dom', 'react-router-dom'],
        supabase: ['@supabase/supabase-js'],
        ui: ['@radix-ui/react-dialog', '@radix-ui/react-dropdown-menu']
      }
    }
  }
}
```

**Estimation:** 2h

---

### 10. **Tests Unitaires** 🟠

**Problème:** 0% coverage.

**Action:**
```bash
npm install -D vitest @testing-library/react jsdom
```

**Priorité tests:**
1. `AuthContext.tsx` - Login/signup flow
2. `api.ts` - API calls
3. `AIPlanGenerator.tsx` - Plan generation

**Estimation:** 8h

---

## 🟡 P2 - MOYENNE PRIORITÉ (Post-lancement)

### 11. **Internationalisation complète** 🟡

**Problème:** Textes hardcoded en français.

**Action:** Extraire tous les textes vers `translations/fr.json` et `translations/en.json`

**Estimation:** 4h

---

### 12. **Accessibilité (a11y)** 🟡

**Problème:** Labels ARIA manquants.

**Action:**
- Ajouter `aria-label` sur les boutons
- Tester avec screen reader
- Contraste couleurs

**Estimation:** 4h

---

### 13. **Performance Images** 🟡

**Problème:** Images non optimisées.

**Action:**
- WebP conversion
- Lazy loading
- Responsive images

**Estimation:** 2h

---

### 14. **Deep Links** 🟡

**Problème:** Pas de support pour ouvrir l'app depuis un lien.

**Action:** Configurer Android App Links

**Estimation:** 3h

---

### 15. **Push Notifications** 🟡

**Problème:** Configuré mais pas implémenté.

**Action:**
- Firebase Cloud Messaging
- Backend pour envoyer les notifs
- UI pour gérer les préférences

**Estimation:** 8h

---

## 📊 Résumé par Priorité

| Priorité | Items | Temps estimé |
|----------|-------|--------------|
| **P0** | 4 | ~7h |
| **P1** | 6 | ~15h |
| **P2** | 5 | ~21h |
| **Total** | 15 | ~43h |

---

## 📅 Roadmap Suggérée

### Semaine 1: P0 (Bloquant)
```
Lundi:    Rotation clés + Sentry setup
Mardi:    Tests Android device
Mercredi: Variables prod + Fixes
Jeudi:    Validation P0 complète
```

### Semaine 2: P1 (Play Store)
```
Lundi:    Keystore + Build signé
Mardi:    Assets Play Store
Mercredi: Privacy Policy + Terms
Jeudi:    Console.logs + Bundle size
Vendredi: Soumission Play Store
```

### Semaine 3-4: P2 (Amélioration)
```
Tests unitaires
Internationalisation
Accessibilité
Performance
```

---

## 🎯 Checklist Go-Live

### Avant soumission Play Store:

- [ ] ✅ Clés Supabase rotées
- [ ] ✅ Sentry configuré
- [ ] ✅ Tests sur device Android
- [ ] ✅ Keystore créé
- [ ] ✅ APK/AAB signé généré
- [ ] ✅ Assets complets
- [ ] ✅ Privacy Policy publiée
- [ ] ✅ Terms of Service publiées
- [ ] ✅ Console.logs supprimés
- [ ] ✅ Version number correct

---

## 🔗 Ressources

| Ressource | URL |
|-----------|-----|
| Play Store Console | https://play.google.com/console |
| Sentry | https://sentry.io |
| Privacy Policy Generator | https://app-privacy-policy-generator.com |
| Android Asset Studio | https://romannurik.github.io/AndroidAssetStudio |
| Capacitor Docs | https://capacitorjs.com/docs |

---

_Rapport généré le 2026-03-30_
_Projet: Fieat - AI Fitness Coach_