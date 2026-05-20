# 🏠 Installation Jeedom

## C'est quoi Jeedom ?

Jeedom est une plateforme domotique open-source qui tourne 
en local sur Raspberry Pi. Elle centralise tous les équipements 
de la maison et permet l'automatisation via des scénarios.

---

## 🛒 Ce qu'il faut

- Raspberry Pi (3B+ ou 4 recommandé)
- Carte SD 16Go minimum (ou SSD USB)
- Alimentation officielle Raspberry Pi
- Câble réseau RJ45 (recommandé vs WiFi)
- Clé USB Zigbee compatible JeeZigbee

---

## 💾 Étape 1 — Installer Jeedom sur Raspberry Pi

1. Télécharge l'image Jeedom sur [jeedom.com](https://www.jeedom.com)
2. Flash la carte SD avec **Raspberry Pi Imager**
3. Insère la carte SD dans le Pi
4. Connecte le Pi en filaire à ta box
5. Branche l'alimentation
6. Attends 5 minutes le premier démarrage

---

## 🌐 Étape 2 — Accéder à Jeedom

1. Trouve l'IP du Pi dans ton routeur
2. Ouvre `http://IP_DU_PI` dans un navigateur
3. Identifiants par défaut :
   - Login : `admin`
   - Mot de passe : `admin`
4. **Change immédiatement le mot de passe !**

---

## 🔌 Étape 3 — Installer le plugin JeeZigbee

1. Dans Jeedom → **Plugins** → **Gestion des plugins**
2. Cherche **JeeZigbee**
3. Installe et active le plugin
4. Va dans la config du plugin
5. Sélectionne le port USB de ta clé Zigbee
6. Démarre le démon

---

## 📡 Étape 4 — Appairer le Lixee ZLinky

1. Dans JeeZigbee → **Inclusion**
2. Appuie sur le bouton du ZLinky pendant 5 secondes
3. Le ZLinky apparaît dans la liste
4. Jeedom crée automatiquement les commandes :

| Commande | ID | Description |
|---|---|---|
| Conso J | 2875 | kWh consommés aujourd'hui |
| Production J | 13966 | kWh produits aujourd'hui |
| Injection J | 14517 | kWh injectés aujourd'hui |

---

## 📊 Étape 5 — Activer l'historique

1. Pour chaque commande → clic sur **l'engrenage ⚙️**
2. Active **"Historiser"**
3. Jeedom crée automatiquement le CSV dans :
   `/var/www/html/data/histo/ID_COMMANDE.csv`

---

## 🤖 Étape 6 — Créer le scénario d'export

1. Dans Jeedom → **Outils** → **Scénarios**
2. Crée un nouveau scénario
3. Déclencheur : **Programmé** → chaque soir à 23h30
4. Ajoute un bloc **Code PHP**
5. Colle le contenu du fichier `scripts/import_historique.php`
   du dépôt GitHub
6. Sauvegarde et active le scénario

---

## 📋 Étape 7 — Configurer l'export Google Sheet

1. Dans le scénario PHP, configure :
   - `$cmd_id` → ID de la commande à exporter
   - `$file_path` → chemin vers le CSV correspondant
2. Le script insère les données dans `historyArch`
3. Depuis Google Sheet, connecte la source de données Jeedom

---

## ✅ Vérification

Dans Jeedom tu dois voir :
- **ZLinky** : données qui se mettent à jour toutes les minutes
- **OpenDTU** : production en temps réel pendant la journée
- **Scénario** : statut "OK" chaque soir après 23h30
- **Google Sheet** : nouvelle ligne ajoutée chaque matin

---

## ⚠️ Points d'attention

- Utilise une **alimentation officielle** Raspberry Pi — les coupures
  de courant corrompent la carte SD
- Configure une **IP fixe** pour le Pi dans ton routeur
- Fais des **sauvegardes Jeedom** régulières (Réglages → Sauvegardes)
- Le scénario doit tourner **après minuit** pour capturer la journée complète