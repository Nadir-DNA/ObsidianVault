# FlashCert — Business Plan

**Date:** Avril 2026  
**Statut:** Pre-launch

---

## 1. Executive Summary

**FlashCert** est une plateforme B2B de tests blancs (mock exams) destinée aux organismes de formation CPF et aux entreprises qui envoient leurs apprenants en certification.

**Modèle:** Licence payante par utilisateur/examen  
**Marché:** France, B2B uniquement  
**Certifications launch:** PSPO (Scrum) + ISTQB (Test logiciel)  
**Différenciation:** Simulateurs d'examens ciblés vs. LMS génériques (Digiforma, 360Learning)

---

## 2. Problème & Solution

### Le problème

| Pain point | Qui souffre | Impact |
|---|---|---|
| Taux de réussite certifs variable (40-70%) | Organismes CPF | Remboursements, réputation, perte de financement |
| Pas d'outil de préparation ciblé | Formateurs | Temps perdu à créer des mock exams manuellement |
| Aucun tracking de progression | Entreprises | Impossible de savoir si l'employé est prêt |
| Contenu certifié inexistant en FR | Apprenants | Stress, échec, coût reprised'examen (200-500€) |

### La solution

- Simulateurs d'examens réalistes (même format, même timing que l'examen réel)
- Questions créées par des certifiés experts
- Dashboard progression par apprenant
- Rapport de réussite estimé pour l'organisme
- White-label possible (marque de l'organisme)

---

## 3. Marché

### TAM / SAM / SOM

| Segment | Estimation |
|---|---|
| **TAM** | ~15 000 organismes CPF en France × ~1 000€/an = 15M€/an |
| **SAM** | Orgas CPF tech/agile + entreprises IT = ~3 000 potentiels |
| **SOM (année 1)** | 30-50 clients × 500-2 000€/an = **15-100K€ année 1** |

### Certifications cibles (launch)

| Certif | Marché FR/an | Prix examen | Taux échec | Opportunité |
|---|---|---|---|---|
| **PSPO I** (Scrum.org) | ~3 000-5 000 | 200$ | ~35% | Élevée |
| **ISTQB Foundation** | ~2 000-3 000 | 250€ | ~30% | Élevée |

### Extensions futures (priorité)

| Priorité | Certification | Rationale |
|---|---|---|
| P1 | PSM I, PSPO II, PSM II | Écosystème Scrum complet |
| P2 | ISTQB Advanced, Agile Tester | Suite ISTQB |
| P3 | AWS Cloud Practitioner | Demande forte |
| P4 | Azure Fundamentals, Google Cloud | Diversification cloud |
| P5 | Prince2, ITIL | Marché public/grandes entreprises |

---

## 4. Business Model

### Structure de prix (proposition)

| Plan | Prix | Inclus | Cible |
|---|---|---|---|
| **Starter** | 9€/apprenant ou 299€/batch 20 | 1 certif, mock exams illimités, progression | Petits organismes |
| **Pro** | 599€/mois | Toutes certs, dashboard manager, white-label, API | Organismes CPF |
| **Enterprise** | Sur devis | SSO, intégration LMS, support dédié | Grandes entreprises |

### Revenue Streams

```
Année 1:  Licence Starter + quelques Pro     → 15-50K€
Année 2:  Scale Pro + Enterprise              → 100-300K€
Année 3:  Marketplace certs + API             → 300K-1M€
```

### Unit Economics (estimés)

| Métrique | Valeur |
|---|---|
| Coût acquisition client (CAC) | 50-150€ (outbound B2B) |
| Lifetime value (LTV) | 1 500-6 000€ (sur 2-3 ans) |
| LTV/CAC | 10-40x |
| Marge brute | ~85% (SaaS) |
| Break-even | ~20-30 clients Pro |

---

## 5. Concurrence & Différenciation

### Concurrents directs/indirects

| Concurrent | Ce qu'il fait | Ce qu'il NE fait PAS |
|---|---|---|
| **Digiforma** | LMS complet pour organismes CPF | Pas de mock exams certifs spécifiques |
| **360Learning** | LMS collaboratif entreprise | Pas de préparation certif ciblée |
| **Scrum.org** (practice assessment) | Mock exam gratuit PSPO | Pas de tracking, pas B2B, limité |
| **ISTQB sample exams** | quelques questions gratuites | Pas de simulateur complet |
| **Udemy/Coursera** | Formation vidéo | Pas de test blanc immersif |

### Notre avantage compétitif

1. **Spécialisé certification** — pas un LMS générique
2. **Simulateur réaliste** — même conditions que l'examen (timer, format, difficulté)
3. **B2B native** — dashboard manager, progression tracking, white-label
4. **Contenu expert** — questions créées par des certifiés, pas du crowd-sourcing
5. **CPF-ready** — adaptable aux exigences de financement CPF

---

## 6. Go-to-Market

### Phase 1: MVP & Validation (Mois 1-3)

- [ ] Finaliser plateforme (FlashCert actuel)
- [ ] Créer contenu PSPO I (120+ questions)
- [ ] Créer contenu ISTQB Foundation (120+ questions)
- [ ] Tester avec 3-5 organismes pilotes (gratuit)
- [ ] Collecter feedback et itérer

### Phase 2: Launch & Premiers Clients (Mois 4-6)

- [ ] Landing page avec pricing
- [ ] Outbound vers 100 organismes CPF (email + LinkedIn)
- [ ] Partenariats avec 2-3 organismes de formation agile/test
- [ ] Objectif: 5-10 clients payants

### Phase 3: Scale (Mois 7-12)

- [ ] Ajouter PSM I, ISTQB Advanced
- [ ] Références clients + case studies
- [ ] SEO (blog certification, guides de préparation)
- [ ] Objectif: 30-50 clients, 15-50K€ ARR

### Canaux d'acquisition

| Canal | Coût | Reach | Priorité |
|---|---|---|---|
| Outbound LinkedIn/email | Bas | Organismes CPF | P0 |
| Partenariats formateurs | Nul | Qualitatif | P0 |
| SEO blog certifs | Bas | Long terme | P1 |
| Salons pro (Agile, testing) | Moyen | Ciblé | P2 |
| Google Ads | Moyen | Large | P3 |

---

## 7. Roadmap Produit

### V1 — MVP (actuel)

- [x] Auth (login/signup)
- [x] Dashboard apprenant
- [x] Dashboard manager
- [x] Dashboard admin
- [x] Quiz practice mode
- [x] Protection des routes par rôle
- [x] Loading skeletons
- [x] Error tracking Sentry
- [x] Bundle optimisé

### V1.5 — Launch ready

- [ ] Mode examen (timer, conditions réelles)
- [ ] 120+ questions PSPO I
- [ ] 120+ questions ISTQB Foundation
- [ ] Dashboard progression détaillé
- [ ] Rapport de score + estimation réussite
- [ ] Page pricing + paiement (Stripe)
- [ ] White-label basique (logo orga)

### V2 — Scale

- [ ] API pour intégration LMS
- [ ] Multi-certifications (PSM, ISTQB Advanced)
- [ ] Certificat de complétion
- [ ] Mobile responsive优化
- [ ] Mode hors-ligne (PWA)
- [ ] Analytics avancés (heatmaps, temps par question)

### V3 — Platform

- [ ] Marketplace de certifications (contributeurs externes)
- [ ] IA: questions auto-générées
- [ ] Comparaison peer (anonymisée)
- [ ] Integration CPF directe
- [ ] Multi-langue (EN, ES, DE)

---

## 8. Équipe & Opérations

### Besoins launch

| Rôle | Qui | Temps |
|---|---|---|
| Product & Code | Nadir + AI agents | Full-time |
| Contenu PSPO | Expert certifié PSPO | Freelance (500-1 000€) |
| Contenu ISTQB | Expert certifié ISTQB | Freelance (500-1 000€) |
| Sales/Outreach | Nadir | 20% du temps |
| Design | AI + templates | — |

### Coûts launch (3 mois)

| Poste | Coût |
|---|---|
| Hosting (Vercel Pro) | 60€ |
| Supabase Pro | 60€ |
| Domaine | 15€ |
| Contenu PSPO (freelance) | 500-1 000€ |
| Contenu ISTQB (freelance) | 500-1 000€ |
| Stripe frais | Variable |
| **Total launch** | **1 100-2 100€** |

---

## 9. Objectifs

### Mois 1-3 (Validation)

- [ ] Produit fonctionnel avec PSPO + ISTQB
- [ ] 3-5 organismes pilotes (gratuit)
- [ ] 100+ quiz attempts sur la plateforme
- [ ] Taux satisfaction pilotes > 80%

### Mois 4-6 (Premiers revenus)

- [ ] 5-10 clients payants
- [ ] 1 000-3 000€ MRR
- [ ] 500+ quiz attempts/mois
- [ ] 1 case study publiée

### Mois 7-12 (Scale)

- [ ] 30-50 clients
- [ ] 5 000-15 000€ MRR (60-180K€ ARR)
- [ ] 3+ certifications disponibles
- [ ] Break-even atteint

### Année 2

- [ ] 100+ clients
- [ ] 30-50K€ MRR
- [ ] Marketplace certifications
- [ ] Expansion EN/UE

---

## 10. Risques & Mitigation

| Risque | Probabilité | Impact | Mitigation |
|---|---|---|---|
| Pas assez de clients B2B | Moyen | Élevé | Valider avec pilotes avant d'investir |
| Contenu de mauvaise qualité | Faible | Élevé | Engager des certifiés experts |
| Concurrence (Scrum.org ajoute des mocks) | Faible | Moyen | Différencier sur B2B + tracking |
| Organismes CPF = cycle de vente long | Élevé | Moyen | Commencer par entreprises IT directement |
| Problème de financement CPF (réformes) | Faible | Élevé | Pas dépendant que du CPF, entreprises aussi |

---

## 11. KPIs à tracker

| KPI | Cible M3 | Cible M6 | Cible M12 |
|---|---|---|---|
| Clients payants | 0 | 5-10 | 30-50 |
| MRR | 0€ | 1-3K€ | 5-15K€ |
| Quiz attempts/mois | 100 | 500 | 2 000 |
| Taux réussite certif (avec FlashCert) | — | >75% | >80% |
| NPS | — | >50 | >60 |
| Churn mensuel | — | <10% | <5% |

---

*Dernière mise à jour: Avril 2026*  
*Prochaine revue: Après validation pilotes (M3)*
