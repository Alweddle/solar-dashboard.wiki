# ⚡ Installation OpenDTU

## C'est quoi OpenDTU ?

OpenDTU est un firmware open-source pour ESP32 qui permet de 
communiquer avec les micro-onduleurs Hoymiles sans passer 
par le cloud Hoymiles. Tout reste **100% local**.

---

## 🛒 Ce qu'il faut

- Un ESP32 (type ESP32-D0WD-V3 ou compatible)
- Un câble USB pour le flasher
- Un PC sous Windows
- Le firmware OpenDTU : [github.com/tbnobody/OpenDTU](https://github.com/tbnobody/OpenDTU)

---

## 📥 Étape 1 — Télécharger le firmware

1. Va sur [github.com/tbnobody/OpenDTU/releases](https://github.com/tbnobody/OpenDTU/releases)
2. Télécharge le fichier **`opendtu-generic_esp32.bin`**
3. Télécharge aussi **ESP Flash Tool** ou utilise **esptool**

---

## 💾 Étape 2 — Flasher l'ESP32

1. Connecte l'ESP32 en USB au PC
2. Ouvre **ESP Flash Tool**
3. Sélectionne le port COM de l'ESP32
4. Charge le fichier `.bin` téléchargé
5. Clique **Flash**
6. Attends la fin (~2 minutes)

---

## 📶 Étape 3 — Première configuration WiFi

1. Après le flash, l'ESP32 crée un hotspot WiFi
   - SSID : `OpenDTU-XXXXXX`
   - Mot de passe : `openDTU42`
2. Connecte ton PC à ce hotspot
3. Ouvre un navigateur → `192.168.4.1`
4. Configure ta connexion WiFi maison
5. L'ESP32 redémarre et rejoint ton réseau

---

## 🔍 Étape 4 — Trouver l'IP de l'OpenDTU

1. Connecte-toi à ton routeur
2. Cherche le device **"OpenDTU-XXXXXX"** dans la liste DHCP
3. Note son IP locale (ex: `192.168.1.XX`)
4. Ouvre cette IP dans un navigateur → interface OpenDTU

---

## 🔆 Étape 5 — Appairer les onduleurs Hoymiles

1. Dans l'interface OpenDTU → **Paramètres** → **Onduleurs**
2. Clique **Ajouter un onduleur**
3. Entre le **numéro de série** de ton onduleur Hoymiles
   (visible sur l'étiquette de l'onduleur)
4. Sauvegarde
5. Attends quelques minutes → les données apparaissent

---

## 🔗 Étape 6 — Connecter à Jeedom

1. Dans Jeedom → Plugin **JeeZigbee**
2. Ajoute un équipement **OpenDTU**
3. Entre l'IP de ton OpenDTU
4. Les commandes apparaissent automatiquement :
   - Production instantanée (W)
   - Production journalière (kWh)
   - Tension, courant, température...

---

## ✅ Vérification

Dans l'interface OpenDTU tu dois voir :
- **Durée de fonctionnement** : compteur qui tourne
- **Onduleurs** : statut "en ligne" avec données en temps réel
- **CPU Temperature** : ~44°C (normal)

---

## ⚠️ Points d'attention

- L'ESP32 doit être **proche des onduleurs** pour capter le signal radio
- Si pas de signal → rapprocher l'ESP32 ou ajouter une antenne
- Le port TIC du flash doit correspondre à **`generic_esp32`**