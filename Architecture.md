# 🏗 Architecture du système

## Vue d'ensemble

Le système repose sur 3 couches : captation → traitement → visualisation.

---

## 📡 Couche 1 — Captation

### Production solaire
- Panneaux solaires connectés à des **micro-onduleurs Hoymiles**
- Les onduleurs communiquent en radio avec **OpenDTU** (chip ESP32-D0WD-V3)
- Firmware OpenDTU : **v24.6.29**
- OpenDTU expose les données en **WiFi** sur le réseau local

### Consommation & Injection réseau
- Compteur **Linky** (EDF)
- Lu en temps réel par **Lixee ZLinky** via protocole **TIC**
- ZLinky transmet en **Zigbee** vers Jeedom

---

## 🧠 Couche 2 — Traitement

Tout tourne sur un **Raspberry Pi** avec **Jeedom** installé dessus.

- Plugin **JeeZigbee** reçoit les données OpenDTU et ZLinky
- Jeedom **historise automatiquement** chaque commande en CSV
- Chaque soir un **scénario PHP** lit les CSV et exporte vers Google Sheet

### IDs des commandes Jeedom
| ID | Donnée |
|---|---|
| 2875 | Consommation journalière (kWh) |
| 13966 | Production journalière (kWh) |
| 14517 | Injection journalière (kWh) |
| 14740 | Historique injection CSV |

---

## 📊 Couche 3 — Visualisation

- **Google Sheet** reçoit les données chaque soir
- 34 colonnes calculées automatiquement (cumuls, gains €, taux, ROI)
- **Looker Studio** se connecte au Sheet en temps réel
- Le dashboard est intégré en **iFrame dans Jeedom**

### Pages du dashboard Looker Studio
| Page | Contenu |
|---|---|
| Accueil | Synthèse J-3 / J-2 / Hier / Semaine / Mois / An / ROI |
| Trim / Sais / Ans | Analyse par trimestre, saison, année |
| Sem / Mens | Analyse par semaine et par mois |
| Record | Les meilleures journées |

---

## 🔄 Flux complet

```
Hoymiles
    → OpenDTU (ESP32, WiFi)
        → JeeZigbee
            → Jeedom (Raspberry Pi)

Linky
    → Lixee ZLinky (Zigbee)
        → JeeZigbee
            → Jeedom (Raspberry Pi)

Jeedom
    → Historique CSV
        → Scénario PHP (chaque soir)
            → Google Sheet (34 colonnes)
                → Looker Studio (dashboard temps réel)
                    → iFrame Jeedom
```