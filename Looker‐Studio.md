# 📊 Looker Studio — Configuration du dashboard

## Vue d'ensemble

Le dashboard Looker Studio se connecte au Google Sheet en temps réel.
Il contient **5 pages** et est intégré en iFrame dans Jeedom.

🔗 [Accéder au dashboard](https://datastudio.google.com/reporting/83718eaa-c527-4e4a-a45c-089a4e793b75)

---

## 📄 Pages du dashboard

### Page 1 — Accueil
Synthèse rapide avec les indicateurs clés :
- Production J-3 / J-2 / Hier / Semaine / Mois / Année
- Taux d'autoconsommation par période
- Gains journaliers en €
- ROI cumulé et date de fin d'amortissement
- Graphique taux de couverture
- Graphique gains de production

### Page 2 — Trim / Sais / Ans
Analyse sur les grandes périodes :
- Comparaison par trimestre
- Comparaison par saison (Printemps / Été / Automne / Hiver)
- Évolution annuelle

### Page 3 — Sem / Mens
Analyse fine :
- Production par semaine
- Production par mois
- Comparaison mois N vs mois N-1

### Page 4 — Record
Les meilleures performances :
- Meilleure journée de production
- Meilleur mois
- Record d'autoconsommation

### Page 5 — Page sans titre
En cours de développement

---

## 🔗 Connexion à la source de données

1. Dans Looker Studio → **Ressource** → **Gérer les sources**
2. Vérifie que `Data_Solaire` est bien connecté
3. Si déconnecté → **Modifier** → resélectionner le Google Sheet
4. Clique **Reconnexion**

---

## 🎨 Configuration des métriques principales

### Indicateurs de production (cercles)
| Métrique | Dimension | Période |
|---|---|---|
| Production kWh | Production J | Hier / Semaine / Mois / Année |
| Taux autoconso % | Taux AutoConso J | Même périodes |
| Gains € | Gain J € | Même périodes |

### Graphiques
| Graphique | Type | Axe X | Axe Y |
|---|---|---|---|
| Taux couverture | Courbe | Date | Taux couverture J |
| Gains production | Barres | Date | Gain J € |
| Production vs Conso | Barres groupées | Date | Production / Conso |

---

## 🖼 Intégration iFrame dans Jeedom

1. Dans Looker Studio → **Fichier** → **Paramètres du rapport**
2. Active **"Accès public"** en lecture
3. Clique **Partager** → **Intégrer le rapport**
4. Copie le code iFrame généré
5. Dans Jeedom → crée un widget **HTML**
6. Colle le code iFrame
7. Ajuste la hauteur : `height="600px"`

### Code iFrame type
```html
<iframe
  width="100%"
  height="600"
  src="https://datastudio.google.com/embed/reporting/83718eaa-c527-4e4a-a45c-089a4e793b75"
  frameborder="0"
  allowfullscreen>
</iframe>
```

---

## 🔄 Actualisation des données

- Looker Studio se **rafraîchit automatiquement** toutes les 15 minutes
- Les données du jour arrivent chaque soir après **23h32**
- Pour forcer le refresh → **Ctrl+Shift+E** dans Looker Studio

---

## ⚠️ Points d'attention

- Si le dashboard affiche **"Aucune donnée"** → vérifier la connexion
  au Google Sheet
- Les filtres de date doivent être en format **DD/MM/YYYY**
- Le taux de couverture peut dépasser 100% les très bonnes journées
- Ne pas supprimer les champs calculés dans la source de données