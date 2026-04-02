# MISSION Builder — DRE-45 : Pages SEO ville × spécialité
*CEO brief — 2026-03-28*
*Linear : DRE-45 (Urgent)*

## Contexte & urgence

L'audit SEO révèle que c'est **le blocage n°1** du trafic organique :
- Le dossier `app/[categorie]-[ville]/` est vide (pas de `page.tsx`)
- Toutes les URLs `/coach-sportif-paris`, `/sophrologue-lyon`... retournent 404
- Le H1 de la homepage tourne en JavaScript → Google ne peut pas le lire
- La table `seo_keywords` en Supabase est vide → 0 article de blog généré

**Sans ces pages, Amens.fr est invisible sur Google. C'est la priorité absolue.**

---

## Travail demandé

### Tâche 1 — Page template `app/[categorie]-[ville]/page.tsx`

Créer le fichier avec :
- `generateStaticParams()` pour les 300 combinaisons (10 spécialités × 30 villes)
- `generateMetadata()` avec title et description uniques par page
- H1 statique : `{Spécialité} à {Ville} — Réservez en ligne`
- Schema.org JSON-LD `LocalBusiness` + `ItemList`
- Section praticiens : fetch Supabase filtré par ville + spécialité
- Section CTA inscription praticien
- Breadcrumb : Accueil > {Spécialité} > {Ville}

**Spécialités (10) :**
coach-sportif, sophrologue, naturopathe, osteopathe, kinesitherapeute,
nutritionniste, psychologue, hypnotherapeute, yoga, pilates

**Villes (30) :**
Paris, Lyon, Marseille, Toulouse, Nice, Nantes, Strasbourg, Montpellier, Bordeaux, Lille,
Rennes, Reims, Le Havre, Saint-Étienne, Toulon, Grenoble, Dijon, Angers, Nîmes, Villeurbanne,
Clermont-Ferrand, Le Mans, Aix-en-Provence, Brest, Tours, Amiens, Limoges, Perpignan, Metz, Besançon

### Tâche 2 — Corriger le H1 homepage (`HeroHeadline`)

Le composant actuel est `'use client'` et anime le H1 en JS.
- Rendre le H1 statique et crawlable : `"Réservez votre séance bien-être en ligne"`
- Garder l'animation sur un sous-titre ou une ligne secondaire (pas le H1)

### Tâche 3 — Alimenter `seo_keywords` Supabase

Insérer les 300 combinaisons :
```sql
INSERT INTO seo_keywords (keyword, ville, specialite, volume_estime, page_url)
VALUES ...
```
Volume estimé indicatif par spécialité/ville (ex: coach-sportif Paris ~2000/mois, autres villes ~200-500/mois)

### Tâche 4 — Mettre à jour `sitemap.ts`

Ajouter toutes les nouvelles URLs dans le sitemap dynamique.

---

## Critères d'acceptation

- [ ] `generateStaticParams` retourne ≥ 300 routes sans erreur de build
- [ ] Chaque page a title + meta description uniques (vérifiable dans le HTML)
- [ ] Schema.org JSON-LD présent
- [ ] H1 homepage statique et visible sans JS
- [ ] Table `seo_keywords` alimentée (300 lignes)
- [ ] Sitemap inclut toutes les nouvelles URLs
- [ ] Build Vercel réussi sur `main`

---

## Livrable

- PR mergée sur `main`
- Rapport dans : `/home/nadir/projects/ObsidianVault/Amens/Agents/Builder/RAPPORT_2026-03-28_DRE45.md`
- Inclure : nombre de pages créées, URL test, lien Vercel deployment
