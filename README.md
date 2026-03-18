# 🧠 ObsidianVault - Mémoire Externe

> **Créé:** 2026-03-17 | **Version:** 2.0 | **Méthode:** PARA + Zettelkasten

---

## 📁 Structure du Vault

```
ObsidianVault/
├── 00-Inbox/           # Notes temporaires, à trier
├── 10-Daily/           # Notes quotidiennes (journaling)
├── 20-Projets/         # Suivi de projets (actifs)
├── 30-Domaines/        # Domaines de responsabilité (Areas)
├── 40-Ressources/      # Ressources, références, snippets
├── 50-Archives/        # Projets et notes terminés
├── Templates/          # Templates de notes
└── Attachments/        # Images, PDF, pièces jointes
```

### 📂 Description des dossiers

| Dossier | Usage | Exemple |
|---------|-------|---------|
| **00-Inbox** | Capture rapide, à trier chaque jour | Notes de réunion, idées en vrac |
| **10-Daily** | Journal quotidien | `2026-03-17.md` |
| **20-Projets** | Projets actifs avec échéance | `Refonte-site-web.md` |
| **30-Domaines** | Responsabilités continues | `Santé.md`, `Finances.md` |
| **40-Ressources** | Connaissances, snippets, références | `React-patterns.md`, `SQL-cheatsheet.md` |
| **50-Archives** | Tout ce qui est terminé/archivé | `Projet-X-2025.md` |
| **Templates** | Modèles de notes | `note-quotidienne.md` |
| **Attachments** | Fichiers multimédias | Screenshots, diagrams |

---

## 📝 Templates Disponibles

| Template | Usage | Raccourci |
|----------|-------|-----------|
| `note-quotidienne.md` | Journal quotidien | QuickAdd |
| `note-projet.md` | Nouveau projet | Manual |
| `note-session.md` | Session de travail | Manual |
| `snippet-code.md` | Snippet de code | Manual |
| `note-zettelkasten.md` | Note permanente | Manual |

---

## 🔧 Plugins Recommandés

### Essentials
- **Templater** - Templates dynamiques
- **QuickAdd** - Capture rapide
- **Dataview** - Requêtes dans les notes
- **Calendar** - Navigation dans les daily notes
- **Tag Wrangler** - Gestion des tags

### Bonus
- **Obsidian Git** - Versioning automatique
- **Projects** - Vue tableau type Notion
- **Kanban** - Tableaux Kanban
- **Excalidraw** - Dessins et diagrams

---

## 🔄 Workflow Quotidien

### Matin (5 min)
1. Ouvrir la note du jour (Calendar → aujourd'hui)
2. Remplir "Intentions du jour"
3. Vérifier 00-Inbox et trier

### Soir (5 min)
1. Remplir "Accomplissements"
2. Reporter les tâches non faites
3. Noter 1 apprentissage du jour

### Hebdomadaire (15 min)
1. Archiver les projets terminés
2. Nettoyer 00-Inbox
3. Review des notes Zettelkasten

---

## 🏷️ Système de Tags

```
#daily          - Notes quotidiennes
#projet         - Notes de projet
#session        - Sessions de travail
#snippet/code   - Snippets de code
#zettelkasten   - Notes permanentes
#meeting        - Réunions
#idee           - Idées à explorer
#ressource      - Ressources de référence
```

---

## 🔐 Sensibles & Secrets

**⚠️ NE JAMAIS STOCKER DANS LE VAULT:**
- API keys
- Mots de passe
- Tokens d'authentification
- Données bancaires

**Alternative:** Utiliser un gestionnaire de mots de passe (1Password, Bitwarden)

---

## 📊 Stats (Dataview)

### Projets en cours
```dataview
TABLE statut, priorite, date_fin_prevue
FROM "20-Projets"
WHERE statut = "en-cours"
SORT priorite ASC
```

### Notes récentes
```dataview
TABLE file.day AS "Date", tags
FROM "10-Daily" OR "20-Projets"
SORT file.day DESC
LIMIT 5
```

---

## 💾 Backup & Sync

### Git (Recommandé)
```bash
# Initial setup
git init
git add .
git commit -m "Initial commit"
git remote add origin <repo-url>
git push -u origin main

# Sync quotidien
git add . && git commit -m "daily-$(date +%Y-%m-%d)" && git push
```

### Obsidian Git Plugin
- Auto-commit every 30 min
- Auto-push on close
- .gitignore déjà configuré

---

## 🚀 Démarrage Rapide

1. **Installer Obsidian** → https://obsidian.md
2. **Ouvrir ce vault** → File → Open Vault → Choose folder
3. **Installer les plugins** → Settings → Community Plugins → Browse
4. **Configurer Templater** → Settings → Templater → Template folder = `Templates`
5. **Configurer QuickAdd** → Settings → QuickAdd → Add new macro
6. **Commencer une note** → Calendar → Cliquez sur aujourd'hui

---

## 📚 Ressources Utiles

- [Obsidian Help](https://help.obsidian.md)
- [Obsidian Discord](https://discord.gg/obsidian)
- [r/ObsidianMD](https://reddit.com/r/ObsidianMD)
- [Awesome Obsidian](https://github.com/Obsidian-Awesome/awesome-obsidian)

---

*Dernière mise à jour: 2026-03-17*
