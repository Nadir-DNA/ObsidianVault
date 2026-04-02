# 📊 KPI Formulas - Amens Dashboard

**Date:** 2026-03-28

---

## 💰 Revenue KPIs

### CA Mensuel (Chiffre d'Affaires Mensuel)
```
CA_Mensuel = COUNT(completed_bookings) × hourly_rate
WHERE booking_date IN current_month
```

---

### CA Prévisionnel
```
CA_Previsionnel = (CA_actuel / jours_écoulés) × jours_total_mois
```

**Exemple:**
- Jour 15 du mois, CA actuel = 700€
- CA Prévisionnel = (700 / 15) × 30 = 1400€

---

### Panier Moyen
```
Panier_Moyen = CA_Total / Nombre_Réservations
```

---

### Évolution CA
```
Evolution = ((CA_période - CA_période_précédente) / CA_période_précédente) × 100
```

---

## 📅 Reservation KPIs

### Taux de Remplissage
```
Taux_Remplissage = MIN(100, (Réservations / Créneaux_Disponibles) × 100)
```

**Défaut:** 86 créneaux/mois (20/semaine × 4.3)

---

## 👥 Client KPIs

### Clients Actifs
```
Clients_Actifs = COUNT(DISTINCT client_email) 
WHERE booking_date IN last_30_days
```

---

### Nouveaux Clients
```
Nouveaux = Clients ayant leur 1ère réservation ce mois
```

---

### Taux de Rétention
```
Retention = (Clients_avec_2+_réservations / Clients_Actifs) × 100
```

---

## 👁️ Visibility KPIs

### Taux de Conversion
```
Conversion = (Réservations / Vues_Profil) × 100
```

**Benchmark:**
- < 5% = Faible
- 5-10% = Moyen
- 10-20% = Bon
- > 20% = Excellent

---

## ⭐ Reputation KPIs

### Note Moyenne
```
Note_Moyenne = AVG(rating) FROM reviews
```

---

### Taux de Réponse
```
Reponse = (Avis_avec_réponse / Total_Avis) × 100
```

---

## 📈 Périodes

| Période | Data Points | Filtre |
|---------|-------------|--------|
| Semaine | 7 (Lun-Dim) | NOW() - 7 days |
| Mois | 4 (S1-S4) | Current month |
| Trimestre | 3 mois | NOW() - 90 days |
| Année | 12 mois | Current year |

---

## 🔧 Implémentation

Fichier: `~/projects/amens/src/lib/kpi-calculations.ts`

```typescript
// Fonctions disponibles:
- calculateRevenueKPIs()
- calculateReservationKPIs()
- calculateClientKPIs()
- calculateVisibilityKPIs()
- calculateReputationKPIs()
- getAllKPIs()
- getChartData()
```

---

*Dernière mise à jour: 2026-03-28*
