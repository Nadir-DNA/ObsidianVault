# Composio Setup - Canva, Google Search Console, Google Analytics

**Date:** 2026-03-30

---

## ✅ Installation Status

| Component | Status |
|-----------|--------|
| **@composio/client (npm)** | ✅ Installed |
| **composio-api.sh** | ✅ Created |
| **API Key** | ⏳ À configurer |

---

## 🔧 Setup Steps

### Step 1: Get Composio API Key

1. **Va sur:** https://app.composio.dev
2. **Sign up** avec GitHub ou Google
3. **Settings** → **API Keys**
4. **Create new key**
5. **Copie la clé**

### Step 2: Configurer l'environnement

```bash
# Ajouter au ~/.bashrc
export COMPOSIO_API_KEY="your_api_key_here"

# Recharger
source ~/.bashrc
```

### Step 3: Connecter les apps

```bash
# Via API wrapper
~/.local/bin/composio-api.sh "/api/v1/apps"
```

---

## 📱 Apps à Connecter

| App | Status | Usage |
|-----|--------|-------|
| **Canva** | ⏳ | Design automation |
| **Google Search Console** | ⏳ | SEO tracking |
| **Google Analytics** | ⏳ | Traffic analytics |

---

## 🚀 Une fois l'API key obtenue

Dis-moi ta clé et je configure tout automatiquement!

---

_Created: 2026-03-30_