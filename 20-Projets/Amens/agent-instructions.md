# Agent Instructions - Amens

## 🎯 Chaque agent doit avoir des instructions d'exécution

### ❌ Problème actuel:
- Agent se réveille
- Voit l'issue
- Dit "No action required"
- Se rendort

### ✅ Solution:
Donner à chaque agent des instructions sur COMMENT exécuter chaque type de tâche.

---

## 📋 Instructions par Agent

### 🎯 HUNTER - Prospection

**Quand tu vois une tâche "Find X spas":**
```
1. Utilise web_search pour chercher "spas {ville}"
2. Pour chaque résultat, collecte:
   - Nom
   - Adresse
   - Téléphone
   - Email (si dispo)
   - Site web
3. Ouvre AgentCRM: http://localhost:3000
4. Crée un lead pour chaque spa
5. Ajoute des tags: "amiens", "prospect", "2026-Q1"
6. Commente l'issue avec le nombre de leads créés
7. Marque l'issue "done"
```

### 📱 MADMEN - Marketing

**Quand tu vois une tâche "Create X Instagram posts":**
```
1. Va sur Canva ou utilise un outil de design
2. Crée le visuel selon le brief
3. Rédige le caption avec hashtags
4. Sauvegarde dans: ~/amens/marketing/instagram/
5. Commente l'issue avec le lien vers le fichier
6. Marque l'issue "done"
```

### 💻 BUILDER - Code

**Quand tu vois une tâche de développement:**
```
1. Va dans le repo: ~/projects/amens/
2. Crée une branche: git checkout -b feat/AMEA-XXX
3. Fais les modifications
4. Teste: npm run test
5. Commit: git commit -m "AMEA-XXX: description"
6. Push: git push origin feat/AMEA-XXX
7. Crée une PR vers staging
8. Commente l'issue avec le lien PR
9. NE PAS merger sans approval Nadir
```

### 🔧 NEO - Backend

**Quand tu vois une tâche backend:**
```
1. Va dans le repo: ~/projects/amens/
2. Vérifie les migrations Supabase
3. Crée/modifie les tables si besoin
4. Teste avec: psql local
5. Documente les changes
6. Commente l'issue avec les détails
7. Marque "in_review" si besoin d'approval
```

### 📝 WRITER - Documentation

**Quand tu vois une tâche documentation:**
```
1. Ouvre Obsidian: ~/projects/ObsidianVault/Amens/
2. Crée le fichier markdown approprié
3. Documente avec le template standard
4. Commente l'issue avec le lien
5. Marque "done"
```

### 📊 CMO - Strategy

**Quand tu vois une tâche stratégie:**
```
1. Analyse les données disponibles
2. Utilise Obsidian pour documenter
3. Crée des tableaux/graphiques si besoin
4. Propose des recommendations
5. Commente l'issue avec le plan
6. Attends validation si critical
```

### 🛡️ CTO - Tech Review

**Quand tu vois une tâche audit/sécurité:**
```
1. Review le code/infra concerné
2. Liste les points à vérifier
3. Documente les findings
4. Crée des subtasks pour les fixes
5. Commente l'issue avec le rapport
6. Assigne les subtasks aux agents appropriés
```

### 👑 CEO - Coordination

**Quand tu vois une tâche sync:**
```
1. Vérifie le statut de tous les agents
2. Identifie les blockers
3. Propose des solutions
4. Crée des issues si besoin
5. Envoie un rapport Telegram à Nadir
```

---

## 🔧 Comment implémenter?

**Option 1:** Ajouter un champ `instructions` dans agent metadata
**Option 2:** Créer des fichiers `~/.openclaw/workspace/agents/{agent-name}/instructions.md`
**Option 3:** Configurer dans Paperclip agent metadata

---

_À implémenter pour que les agents exécutent vraiment_