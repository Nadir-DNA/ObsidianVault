# Plan de Build A-Z — Amens Bien-Être Rendezvous

> Reconstruction complète de la plateforme de réservation de rendez-vous bien-être.
> Chaque phase est séquentielle. Les items au sein d'une phase peuvent être parallélisés.

---

## Phase 0 — Fondations & Infrastructure

### 0.1 Initialisation du projet
- [ ] Créer le projet Next.js (App Router, TypeScript, Tailwind CSS)
- [ ] Configurer ESLint, Prettier, path aliases (`@/`)
- [ ] Installer et configurer **shadcn/ui** (thème, composants de base)
- [ ] Configurer les variables d'environnement (`.env.local`)
- [ ] Mettre en place la structure de dossiers : `app/`, `components/`, `hooks/`, `lib/`, `actions/`, `types/`, `integrations/`

### 0.2 Base de données (Supabase)
- [ ] Créer le projet Supabase
- [ ] Définir les **enums** :
  - `user_role` : `client`, `professional`, `admin`
  - `booking_status` : `pending`, `confirmed`, `cancelled`, `completed`
  - `specialty_type` : 18 spécialités (coach_sportif, nutritionniste, osteopathe, massage, sophrologie, yoga, pilates, physiotherapie, psychologue, medecine_douce, kinesitherapie, medecin_sport, acupuncture, chiropractie, reflexologie, naturopathie, hypnotherapie, aromatherapie, autre)
- [ ] Créer les **tables** (dans l'ordre des dépendances) :
  1. `profiles` (id, first_name, last_name, email, role, roles[], avatar_url, city, address, postal_code, phone, profile_completed, created_at, updated_at)
  2. `professionals` (id, user_id FK, business_name, description, specialties[], city, address, postal_code, phone, website_url, profile_image_url, diploma_url, hourly_rate, travel_distance_km, is_verified, is_active, subscription_active, subscription_end_date, lunch_break_enabled, lunch_break_start, lunch_break_end, min_advance_booking_hours, max_advance_booking_days, max_bookings_per_day, created_at, updated_at)
  3. `availability_slots` (id, professional_id FK, day_of_week 0-6, start_time, end_time, duration_minutes, is_active, created_at)
  4. `recurring_availability` (id, professional_id FK, day_of_week, start_time, end_time, duration_minutes, is_active, valid_from, valid_until, created_at)
  5. `availability_exceptions` (id, professional_id FK, title, start_date, end_date, start_time, end_time, exception_type, description, is_recurring, recurrence_pattern, created_at, updated_at)
  6. `buffer_settings` (id, professional_id FK, service_name, buffer_before_minutes, buffer_after_minutes, duration_minutes, created_at)
  7. `bookings` (id, professional_id FK, client_id FK, booking_date, start_time, end_time, duration_minutes, status, notes, client_email, client_phone, client_first_name, client_last_name, created_at, updated_at)
  8. `reviews` (id, professional_id FK, client_id FK, rating 1-5, comment, is_verified, created_at)
  9. `patient_notes` (id, professional_id FK, client_id FK, client_email, content, created_at, updated_at)
  10. `pricing_plans` (id, professional_id FK, plan_name, price, duration_minutes, description, is_active, created_at, updated_at)
  11. `subscriptions` (id PK text, professional_id FK UNIQUE, amount, plan_type, status, stripe_customer_id, stripe_subscription_id, current_period_start, current_period_end, created_at, updated_at)
  12. `subscribers` (id, user_id FK, email UNIQUE, stripe_customer_id, subscribed, subscription_tier, subscription_end, created_at, updated_at)
- [ ] Créer les **fonctions SQL** :
  - `get_available_slots(professional_id, date, duration_minutes)` → retourne les créneaux disponibles
  - `get_professional_patients_stats(professional_id)` → retourne stats patients (client_id, email, phone, nom, prénom, dernier rdv, total rdv)
- [ ] Créer le **trigger** : auto-création du profil à l'inscription (`auth.users` → `profiles`)
- [ ] Configurer le **Row Level Security (RLS)** :
  - `profiles` : lecture publique, modification par le propriétaire uniquement
  - `professionals` : lecture publique, modification par le propriétaire uniquement
  - `availability_slots` : lecture publique, gestion par le professionnel propriétaire
  - `recurring_availability` : lecture publique, gestion par le professionnel propriétaire
  - `availability_exceptions` : gestion par le professionnel propriétaire
  - `buffer_settings` : gestion par le professionnel propriétaire
  - `bookings` : lecture par le client ET le professionnel concerné, insertion par le client
  - `reviews` : lecture publique, écriture par le client uniquement
  - `patient_notes` : accès exclusif au professionnel propriétaire
  - `subscriptions` : lecture par le professionnel propriétaire
  - `subscribers` : accès par user_id ou email correspondant
- [ ] Générer les **types TypeScript** depuis le schéma Supabase

### 0.3 Intégrations tierces
- [ ] Configurer **Stripe** (clé publique/secrète, webhook secret)
- [ ] Configurer **Resend** (clé API pour envoi d'emails)
- [ ] Configurer **Supabase Storage** (bucket pour avatars et diplômes)

---

## Phase 1 — Authentification & Gestion des utilisateurs

### 1.1 Système d'authentification
- [ ] Créer la page `/auth` avec formulaire login/inscription
- [ ] Implémenter le **toggle inscription/connexion**
- [ ] Champs inscription : prénom, nom, email, mot de passe, **sélection du rôle** (client/professionnel)
- [ ] Stocker le rôle dans `user_metadata` lors de l'inscription
- [ ] Implémenter la **vérification d'email** (page de confirmation)
- [ ] Gérer la **redirection post-connexion** selon le rôle et l'état du profil :
  - Profil incomplet → onboarding correspondant
  - Professionnel → `/dashboard/professional`
  - Client → `/dashboard/client`

### 1.2 Hook `useAuth`
- [ ] Gestion de la session utilisateur (listener `onAuthStateChange`)
- [ ] Récupération du profil depuis la BDD
- [ ] Fonctions : `signOut()`, `hasRole()`, `addRole()`, `updateUserRole()`
- [ ] État de chargement et gestion d'erreurs
- [ ] Support **multi-rôles** (un user peut être admin + professionnel)

### 1.3 Onboarding professionnel
- [ ] Page `/onboarding/professional`
- [ ] Formulaire : nom d'activité, ville, code postal, spécialité principale, téléphone
- [ ] À la soumission : créer l'entrée `professionals`, définir les valeurs par défaut (pause déjeuner 12h-14h), marquer `profile_completed = true`
- [ ] Redirection vers le dashboard professionnel

### 1.4 Onboarding client
- [ ] Page `/onboarding/client`
- [ ] Formulaire de complétion du profil (prénom, nom, ville, téléphone)
- [ ] Marquer `profile_completed = true`
- [ ] Redirection vers le dashboard client

### 1.5 Hook `useProfileRedirect`
- [ ] Vérification de l'état du profil à chaque navigation
- [ ] Redirection automatique vers l'onboarding si profil incomplet

---

## Phase 2 — Landing Page & Interface publique

### 2.1 Header & Navigation
- [ ] Logo Amens
- [ ] Liens de navigation (Accueil, Recherche, Tarifs)
- [ ] Boutons Connexion / Inscription (ou nom utilisateur si connecté)
- [ ] Menu responsive mobile (hamburger)
- [ ] Hook `useMobile` pour détection responsive

### 2.2 Page d'accueil (`/`)
- [ ] **HeroSection** :
  - Titre animé avec rotation de mots dynamiques ("sport", "bien-être", "santé")
  - Compteur de témoignages (1 500+ professionnels)
  - **ModernSearchBar** intégré (recherche par spécialité + ville)
  - CTA principal vers la recherche
- [ ] **FeaturesSection** :
  - 6 cartes de fonctionnalités (professionnels qualifiés, réservation instantanée, sécurité, communauté, personnalisation, interface intuitive)
  - Carousel avec auto-scroll
- [ ] **PricingSection** :
  - Toggle Mensuel / Annuel
  - Carte Standard (gratuit) vs Premium (29€/mois ou 290€/an)
  - Comparaison des fonctionnalités
  - CTA vers Stripe checkout
- [ ] **ScreenshotSection** : vitrine visuelle de la plateforme
- [ ] **FAQSection** : questions/réponses fréquentes (Accordion)
- [ ] **Footer** : navigation, informations légales, liens

---

## Phase 3 — Recherche & Découverte de professionnels

### 3.1 Page de recherche (`/search`)
- [ ] **SearchBar** : sélecteur de spécialité, champ ville avec autocomplétion, bouton rechercher
- [ ] **Filtrage côté serveur** :
  - Par spécialité (18 types)
  - Par ville/localisation
  - Par texte libre (nom d'activité, description)
- [ ] **Tri des résultats** :
  - Abonnés Premium en premier
  - Professionnels vérifiés mis en avant
- [ ] **ProfessionalCard** pour chaque résultat :
  - Nom, localisation, tarif horaire
  - Badges de spécialités
  - Badge de vérification
  - Badge Premium
  - Boutons "Voir" et "Réserver"
- [ ] **SEO dynamique** : métadonnées générées selon la ville et la spécialité recherchées
- [ ] **État vide** : message encourageant à élargir la recherche si aucun résultat

### 3.2 Page profil professionnel (`/professional/[id]`)
- [ ] Affichage du nom complet avec badge de vérification
- [ ] Adresse complète avec code postal
- [ ] Tarif horaire (€/h)
- [ ] Liste des spécialités avec badges
- [ ] Description détaillée
- [ ] Coordonnées (téléphone, site web)
- [ ] **ReviewList** : affichage des avis
  - Note moyenne (étoiles 1-5)
  - Nombre total d'avis
  - Graphique de distribution des étoiles
  - Cartes d'avis individuels (commentaire, note, date)
- [ ] **ReviewForm** : dialogue pour soumettre un avis (1-5 étoiles + commentaire optionnel)
- [ ] Bouton "Réserver" vers le flux de réservation
- [ ] Navigation retour vers les résultats de recherche

---

## Phase 4 — Système de réservation (Client)

### 4.1 Page de réservation (`/booking/[id]`)
- [ ] **Étape 1 — Informations du professionnel** :
  - Affichage du nom, spécialités, localisation
  - Prochaine disponibilité (server action `getNextAvailability`)
- [ ] **Étape 2 — Sélection de la date** :
  - Widget calendrier (2 semaines à venir)
  - Respect de `min_advance_booking_hours` (24h par défaut)
  - Respect de `max_advance_booking_days` (30 jours par défaut)
- [ ] **Étape 3 — Sélection du créneau** (`TimeSlotSelector`) :
  - Affichage des créneaux disponibles pour la date sélectionnée
  - Durées supportées : 30, 45, 60, 90, 120 minutes
  - Vérification des conflits avec les réservations existantes
  - Prise en compte des exceptions (vacances, pauses, indisponibilités)
  - Prise en compte de la pause déjeuner
  - Prise en compte des buffers entre rendez-vous
- [ ] **Étape 4 — Formulaire client** (`BookingForm`) :
  - Prénom, nom, email (pré-rempli si connecté), téléphone, notes optionnelles
- [ ] **Étape 5 — Confirmation** :
  - Message de succès avec détails du rendez-vous
  - Bouton d'ajout **Google Calendar**
  - Email de confirmation envoyé au client

### 4.2 Server Action `createBooking`
- [ ] Validation de l'authentification utilisateur
- [ ] Vérification des conflits de créneaux (race condition check)
- [ ] Validation de la fenêtre de réservation (24h minimum)
- [ ] Insertion en BDD avec statut `confirmed`
- [ ] Envoi d'email de confirmation via **Resend**
- [ ] Revalidation du cache (paths)

### 4.3 Hook `useSchedulrOperations`
- [ ] Récupération des créneaux récurrents par jour de la semaine
- [ ] Chargement des rendez-vous existants pour une date donnée
- [ ] Gestion des exceptions de disponibilité (vacances, pauses)
- [ ] Génération des créneaux disponibles selon la durée
- [ ] Détection de collision avec les réservations existantes
- [ ] Gestion des exceptions partielles (demi-journée)

### 4.4 Server Action `getNextAvailability`
- [ ] Recherche du prochain créneau libre sur les 14 prochains jours
- [ ] Respect des horaires de travail et des exceptions
- [ ] Retour d'une chaîne lisible ("Aujourd'hui à 15:00", "Mardi 25 mars à 10:00")

### 4.5 Templates d'email
- [ ] Template HTML de confirmation de réservation (`lib/email-templates.ts`)
- [ ] Contenu : nom du professionnel, date, heure, localisation
- [ ] Configuration du service Resend (`lib/resend.ts`)

---

## Phase 5 — Dashboard Professionnel

### 5.1 Layout du dashboard (`/dashboard/professional`)
- [ ] Structure en onglets (Tabs) : Aperçu, Rendez-vous, Disponibilités, Abonnement, Patients, Vacances, Profil
- [ ] Protection de route (accès réservé aux professionnels)
- [ ] Récupération des données du professionnel connecté

### 5.2 Onglet Aperçu (`OverviewTab`)
- [ ] Message de bienvenue personnalisé ("Bonjour {prénom}")
- [ ] **Carte statut abonnement** : badge actif/inactif, bouton "Réactiver" si inactif
- [ ] **Grille de statistiques** (3 cartes) :
  - Rendez-vous aujourd'hui
  - Total rendez-vous ce mois
  - Clients fidèles
- [ ] **Section "Rendez-vous du jour"** :
  - Liste des RDV planifiés aujourd'hui
  - Email client, heure, statut (Confirmé/En attente/Annulé)
  - État vide si aucun RDV
- [ ] **Section "Prochains rendez-vous"** :
  - 5 prochains RDV à venir
  - Date, heure, info client, statut
  - Lien "Voir tout" si plus de 5

### 5.3 Onglet Rendez-vous (`AppointmentsTab`)
- [ ] **Filtrage** : dropdown par statut (Tous, En attente, Confirmé, Terminé, Annulé)
- [ ] **Cartes de stats** (3) :
  - RDV aujourd'hui
  - RDV à venir
  - RDV confirmés ce mois
- [ ] **Sous-onglets** :
  - **Tous les RDV** : tableau complet avec colonnes (Date, Heure, Client email/téléphone, Statut, Actions)
  - **Aujourd'hui** : liste en cartes avec boutons rapides confirmer/terminer
  - **À venir** : 10 prochains RDV avec possibilité d'envoyer un message
- [ ] **Actions par RDV** :
  - Envoyer un message (dialogue avec textarea)
  - Modifier les notes (stockées dans `booking.notes`)
  - Confirmer (si en attente)
  - Annuler (si confirmé ou en attente)
  - Marquer terminé (si confirmé)
- [ ] Mises à jour de statut en temps réel avec notifications toast

### 5.4 Onglet Disponibilités (`AvailabilityManagementTab`)
- [ ] **Bouton "Générer une semaine type"** : Lun-Ven 9h-12h, 14h-18h
- [ ] **Dialogue d'ajout de créneau** :
  - Sélecteur de jour de la semaine
  - Heures de début/fin
  - Sélecteur de durée (30, 45, 60, 90, 120 min)
- [ ] **Cartes de stats** (3) :
  - Total créneaux actifs
  - Jours couverts
  - Durée moyenne des créneaux
- [ ] **Affichage par jour** : groupement des 7 jours avec :
  - Plages horaires
  - Labels de durée
  - Toggle actif/inactif
  - Bouton supprimer
- [ ] **État vide** : encouragement à ajouter un premier créneau

### 5.5 Onglet Abonnement (`SubscriptionTab`)
- [ ] **Si abonnement actif** :
  - Carte de succès verte avec icône
  - Avantages affichés (RDV illimités, visibilité Top, 0% commission)
  - Bouton "Gérer l'abonnement" → portail Stripe
- [ ] **Si abonnement inactif** :
  - Grille comparative Standard (Gratuit) vs Premium (29€/mois ou 290€/an)
  - Toggle mensuel/annuel avec badge "2 mois offerts"
  - Liste des avantages Premium :
    - Visibilité boostée (Top recherche)
    - Badge "Vérifié"
    - Rappels SMS illimités
    - Support prioritaire 24/7
    - Analyses avancées
    - Gestion multi-cabinet
  - Bouton checkout Stripe
  - Note de paiement sécurisé

### 5.6 Hook `useSubscription`
- [ ] Récupération du statut d'abonnement actif
- [ ] Création de session Stripe Checkout
- [ ] Redirection vers le portail client Stripe
- [ ] Monitoring du statut (active, trialing, canceled, past_due)

### 5.7 Onglet Patients (`PatientsTab`)
- [ ] **Barre de recherche** : filtrage par nom, email, téléphone
- [ ] **Carte stat** : nombre total de patients
- [ ] **Tableau patients** :
  - Nom du patient
  - Email et téléphone
  - Date de la dernière visite (formatée)
  - Nombre total de rendez-vous
  - Bouton "Voir le dossier"
- [ ] **Panneau latéral détail patient** (Sheet) :
  - Nom du patient et nombre de RDV
  - Coordonnées (email, téléphone, dernière visite)
  - **Section Notes** :
    - Liste scrollable des notes précédentes
    - Date/heure pour chaque note
    - Textarea pour ajouter une nouvelle note
    - Bouton "Ajouter une note"
  - Style notes en post-it jaune avec horodatage formaté

### 5.8 Server Actions patients
- [ ] `getPatientsStats(professionalId)` : appel RPC pour récupérer la liste des patients avec stats
- [ ] `getPatientNotes(professionalId, clientId)` : récupérer les notes du professionnel sur un patient
- [ ] `addPatientNote(professionalId, clientId, content)` : créer une nouvelle note

### 5.9 Onglet Vacances / Absences (`VacationTab` + `VacationManager`)
- [ ] **Types de période** : Vacances, Congé, Indisponible, Personnalisé
- [ ] **Dialogue d'ajout de période** :
  - Titre (obligatoire)
  - Description (optionnel)
  - Dates de début/fin
  - Heures de début/fin (optionnel, pour demi-journée)
  - Sélecteur de type d'exception (`unavailable`, `available`, `lunch_break`)
  - Toggle récurrence
- [ ] **Liste des exceptions** :
  - Type avec badge coloré
  - Plage de dates
  - Boutons Modifier / Supprimer
  - Tri par date la plus récente
- [ ] Intégration serveur : blocage de la génération de créneaux sur ces dates

### 5.10 Onglet Profil (`ProfileTab` + `ProfileSection`)
- [ ] **Section avatar** :
  - Affichage de l'avatar actuel (fallback initiales)
  - Clic pour uploader une nouvelle photo de profil
  - Stockage dans Supabase Storage
- [ ] **Informations professionnelles** (affichage) :
  - Nom complet
  - Nom d'activité
  - Ville
  - Distance de déplacement (si applicable)
  - Badges de spécialités
  - Tarif horaire (€/h)
  - Numéro de téléphone
  - Adresse complète avec code postal
- [ ] Bouton d'édition (lien vers éditeur de profil)

---

## Phase 6 — Dashboard Client

### 6.1 Layout du dashboard (`/dashboard/client`)
- [ ] Structure en onglets : Aperçu, Mes rendez-vous, Profil
- [ ] Protection de route (accès réservé aux clients)
- [ ] Récupération des données du client connecté

### 6.2 Section d'aperçu
- [ ] Message d'accueil ("Bonjour {prénom}, voici vos rendez-vous")
- [ ] **Carte prochain rendez-vous** (bleu) :
  - Nom du professionnel
  - Date, heure, localisation
  - Bouton "Voir les détails"
- [ ] **Actions rapides** : bouton "Réserver un créneau"
- [ ] **3 cartes statistiques** :
  - Rendez-vous à venir
  - Rendez-vous terminés
  - Professionnels suivis

### 6.3 Onglet Mes rendez-vous (`MyBookings`)
- [ ] **Filtrage** : À venir / Passés / Tous
- [ ] **Liste des réservations** :
  - Nom du professionnel
  - Date et heure
  - Localisation
  - Badge de statut (Confirmé / En attente / Terminé / Annulé)
  - Bouton d'annulation (si plus de 24h avant le RDV)
  - Coordonnées du professionnel (téléphone, email)
- [ ] **Logique de statut** :
  - RDV passés confirmés → "Terminé"
  - Annulés → "Annulé" (rouge)
  - En attente → "En attente" (gris)
  - Confirmé futur → "Confirmé" (vert)
- [ ] **État vide** avec icône si aucun RDV

### 6.4 Onglet Profil
- [ ] Section informations personnelles
- [ ] Édition du prénom, nom, email, téléphone, ville

---

## Phase 7 — Système d'avis

### 7.1 Affichage des avis (`ReviewList`)
- [ ] Note moyenne avec affichage étoiles (1-5)
- [ ] Nombre total d'avis
- [ ] Graphique de distribution des étoiles (barres)
- [ ] Cartes d'avis individuels : commentaire, note, date formatée

### 7.2 Soumission d'avis (`ReviewForm`)
- [ ] Dialogue modal pour soumettre un avis
- [ ] Sélection de la note (1-5 étoiles cliquables)
- [ ] Commentaire optionnel (textarea)
- [ ] Vérification que le client a bien eu un RDV avec le professionnel
- [ ] Empêcher les doublons d'avis

### 7.3 Server Action `getAverageRating`
- [ ] Récupération de tous les avis pour un professionnel
- [ ] Calcul de la moyenne
- [ ] Retour : `{ average: number, count: number }`

---

## Phase 8 — Paiement & Abonnement (Stripe)

### 8.1 Configuration Stripe
- [ ] Initialisation du client Stripe (`lib/stripe.ts`)
- [ ] Définition des plans :
  - Standard : gratuit
  - Premium mensuel : 29€/mois
  - Premium annuel : 290€/an (2 mois offerts)

### 8.2 Flux de paiement
- [ ] Création de session Stripe Checkout depuis le dashboard professionnel
- [ ] Redirection vers la page de paiement Stripe
- [ ] Webhook Stripe pour mise à jour du statut d'abonnement en BDD
- [ ] Redirection vers le portail client Stripe pour gestion (annulation, changement de plan)

### 8.3 Impact de l'abonnement sur la plateforme
- [ ] Professionnels Premium apparaissent en premier dans les résultats de recherche
- [ ] Badge "Vérifié" pour les abonnés Premium
- [ ] Mise à jour automatique de `subscription_active` et `subscription_end_date`

---

## Phase 9 — Notifications Email

### 9.1 Emails transactionnels
- [ ] Template HTML de confirmation de réservation
- [ ] Envoi via Resend à la confirmation d'un RDV
- [ ] Contenu : nom du professionnel, date, heure, localisation

### 9.2 Infrastructure email
- [ ] Configuration du service Resend (`lib/resend.ts`)
- [ ] Gestion des erreurs d'envoi (fail silencieux, pas de blocage du booking)

---

## Phase 10 — Fonctionnalités transversales

### 10.1 Localisation & Formatage
- [ ] Langue française sur toute la plateforme
- [ ] Formatage des dates avec `date-fns` et locale `fr`
- [ ] Formatage des montants en euros (€)

### 10.2 Composants UI partagés (shadcn/ui)
- [ ] Card, Button, Input, Label, Dialog, Sheet, Textarea
- [ ] Calendar, Carousel, Accordion
- [ ] Select, RadioGroup, Checkbox, Switch
- [ ] Badge, Avatar, Alert
- [ ] Table, Tabs, Sidebar, Drawer
- [ ] Breadcrumb, Pagination, Slider
- [ ] Toast notifications (Sonner)

### 10.3 Responsive design
- [ ] Hook `useMobile` pour détection du breakpoint mobile
- [ ] Adaptation de tous les composants au mobile
- [ ] Menu hamburger sur mobile
- [ ] Tableaux → cartes sur mobile

### 10.4 SEO & Metadata
- [ ] Metadata dynamique par page (titre, description)
- [ ] Pages de recherche avec metadata contextuelles (ville, spécialité)
- [ ] Favicon et Open Graph tags

---

## Phase 11 — Tests & Qualité

### 11.1 Tests
- [ ] Tests unitaires des server actions (booking, availability, reviews, patients)
- [ ] Tests du moteur de calcul de disponibilité (créneaux, conflits, exceptions)
- [ ] Tests d'intégration du flux de réservation
- [ ] Tests de la logique RLS (Row Level Security)

### 11.2 Qualité
- [ ] Audit d'accessibilité (a11y)
- [ ] Audit de performance (Lighthouse)
- [ ] Vérification de la sécurité (injections, XSS, CSRF)
- [ ] Validation des formulaires côté client ET serveur

---

## Phase 12 — Déploiement

### 12.1 Mise en production
- [ ] Configuration Vercel (ou hébergeur cible)
- [ ] Variables d'environnement de production
- [ ] Domaine personnalisé
- [ ] SSL/HTTPS
- [ ] Monitoring et logs

### 12.2 Post-déploiement
- [ ] Vérification des webhooks Stripe en production
- [ ] Test end-to-end du flux complet (inscription → réservation → confirmation email)
- [ ] Vérification des politiques RLS en production
- [ ] Configuration du domaine d'envoi email (Resend)

---

## Résumé des entités et relations

```
auth.users (Supabase Auth)
    │
    ├── profiles (1:1)
    │
    ├── professionals (1:1)
    │   ├── availability_slots (1:N)
    │   ├── recurring_availability (1:N)
    │   ├── availability_exceptions (1:N)
    │   ├── buffer_settings (1:N)
    │   ├── bookings (1:N)
    │   ├── pricing_plans (1:N)
    │   ├── subscriptions (1:1)
    │   ├── reviews (1:N)
    │   └── patient_notes (1:N)
    │
    ├── bookings (1:N via client_id)
    ├── reviews (1:N via client_id)
    └── subscribers (1:N)
```

---

## Stack technique

| Couche | Technologie |
|--------|------------|
| Framework | Next.js (App Router) |
| Langage | TypeScript |
| UI | Tailwind CSS + shadcn/ui |
| BDD & Auth | Supabase (PostgreSQL + Auth) |
| Paiement | Stripe |
| Email | Resend |
| Stockage fichiers | Supabase Storage |
| Déploiement | Vercel |
| Formatage dates | date-fns (locale fr) |
