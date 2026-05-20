# 🔧 Matériel utilisé

## ☀️ Production solaire

### Micro-onduleurs Hoymiles
- Convertissent le courant DC des panneaux en AC
- Communiquent en radio propriétaire avec OpenDTU
- Avantage : monitoring panneau par panneau

### OpenDTU — ESP32
- **Chip** : ESP32-D0WD-V3 — 2 cœurs 240 MHz
- **Firmware** : v24.6.29
- **Rôle** : passerelle entre les onduleurs Hoymiles et le réseau WiFi
- **Interface** : web locale accessible sur le réseau
- **Connexion Jeedom** : via plugin JeeZigbee en WiFi

---

## 🔌 Comptage réseau

### Lixee ZLinky
- **Protocole** : Zigbee
- **Rôle** : lecture du compteur Linky via port TIC
- **Données remontées** : 
  - Consommation journalière
  - Injection réseau journalière
  - Puissance instantanée
  - Index EAST, EAIT, EASFxx...
- **Connexion Jeedom** : via plugin JeeZigbee

---

## 🧠 Serveur domotique

### Raspberry Pi
- Héberge **Jeedom** en local
- Tourne 24h/24 — 7j/7
- Connecté en filaire au réseau
- Stocke les historiques CSV de toutes les commandes

---

## 📡 Réseau & Communication

| Protocole | Utilisé par |
|---|---|
| **WiFi** | OpenDTU → Jeedom |
| **Zigbee** | Lixee ZLinky → JeeZigbee |
| **TIC** | Linky → ZLinky |
| **Radio Hoymiles** | Panneaux → OpenDTU |

---

## 💰 Coût estimé du système

| Composant | Prix indicatif |
|---|---|
| OpenDTU (ESP32) | ~15 € |
| Lixee ZLinky | ~40 € |
| Raspberry Pi 4 | ~80 € |
| **Total monitoring** | **~135 €** |

> Les panneaux et micro-onduleurs ne sont pas inclus dans ce tableau.