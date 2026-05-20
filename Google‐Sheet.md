# 📊 Google Sheet — Data_Solaire

## Vue d'ensemble

Le Google Sheet reçoit chaque soir les données de Jeedom.
Il contient **34 colonnes** et **660+ lignes** depuis le 01/08/2024.
C'est la source de données de Looker Studio.

---

## 📥 Colonnes sources (données brutes Jeedom)

| Col | Nom | Unité | Source |
|---|---|---|---|
| A | Date | dd/mm/YYYY | Jeedom |
| B | Conso J | kWh | Linky via Lixee ZLinky |
| C | Production J | kWh | Hoymiles via OpenDTU |
| D | Injection J | kWh | Linky via Lixee ZLinky |

---

## 🧮 Colonnes calculées

### Temps
| Col | Nom | Description |
|---|---|---|
| E | DateTime | Format SQL `YYYY-MM-DD 23:32:00` |

### Production & cumuls
| Col | Nom | Formule |
|---|---|---|
| F | Production Cumul kWh | Somme cumulée production |
| G | AutoConso J kWh | `Production J - Injection J` |
| H | AutoConso Cumul kWh | Somme cumulée autoconso |
| K | Injection Cumul kWh | Somme cumulée injection |

### Gains financiers
| Col | Nom | Formule |
|---|---|---|
| I | AutoConso J € | `AutoConso J × prix kWh` |
| J | AutoConso Cumul € | Somme cumulée gains autoconso |
| L | Injection J € | `Injection J × tarif injection` |
| M | Injection Cumul € | Somme cumulée gains injection |
| N | Gain J € | `AutoConso J € + Injection J €` |
| O | Gain Cumul € | Somme cumulée gains totaux |
| P | Gain J Moyen € | `Gain Cumul / Nb jours` |
| Q | Gain Cumul Moyen € | Moyenne glissante |

### Consommation totale
| Col | Nom | Formule |
|---|---|---|
| R | Conso Total J kWh | `Conso J + AutoConso J` |
| S | Conso Total Cumul kWh | Somme cumulée conso totale |

### Taux & ratios
| Col | Nom | Description |
|---|---|---|
| T | Taux couverture J | Part du besoin couverte par le solaire |
| U | Taux couverture Cumul | Cumul taux couverture |
| V | Taux AutoConso J | Part de la prod consommée sur place |
| W | Taux Injection J | Part de la prod injectée réseau |
| X | Taux AutoConso Cumul | Cumul autoconso |
| Y | Taux Injection Cumul | Cumul injection |

### ROI & amortissement
| Col | Nom | Description |
|---|---|---|
| Z | Taux Amortissement J | Gain J / Coût total installation |
| AA | Taux Amortissement Cumul | Gain Cumul / Coût installation |
| AB | Nb Jours restants | Jours avant remboursement total |
| AC | Date de fin | Date estimée fin d'amortissement |
| AD | Nb années | Durée restante en années |

### Segmentation temporelle
| Col | Nom | Valeurs |
|---|---|---|
| AE | SEMAINE | Numéro semaine 1-52 |
| AF | MENSU | Format `mois-YYYY` |
| AG | SAISON | 1 Printemps / 2 Été / 3 Automne / 4 Hiver |
| AH | ANNEE | Année |
| AK | Euro / kWh | Prix du kWh ce jour |

---

## 📈 Chiffres clés au 20/05/2026

| Indicateur | Valeur |
|---|---|
| Production cumulée | **7 352 kWh** |
| Autoconso cumulée | **2 837 kWh** |
| Injection cumulée | **4 516 kWh** |
| Gains totaux | **1 353 €** |
| Taux autoconso moyen | **40%** |
| Taux couverture moyen | **30%** |
| Prix kWh moyen | **0,184 €** |
| ROI estimé | **~2048** |

---

## 🔗 Connexion Looker Studio

1. Looker Studio → **Ajouter une source** → **Google Sheets**
2. Sélectionner `Data_Solaire`
3. Activer **"Utiliser la première ligne comme en-tête"**
4. Configurer les types de données :
   - Dates → `Date`
   - kWh et € → `Nombre`
   - Taux → `Pourcentage`
5. Cliquer **Connecter**

---

## ⚠️ Points d'attention

- La dernière ligne peut contenir des `#DIV/0!` si la journée
  n'est pas encore terminée — c'est normal
- Le prix du kWh évolue chaque jour (colonne AK)
- Ne jamais supprimer la ligne d'en-tête (ligne 1)
- Le sheet est alimenté automatiquement chaque soir à 23h32