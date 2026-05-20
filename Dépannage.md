# 🔧 Dépannage — Problèmes fréquents

## 🔴 OpenDTU

### Pas de données des onduleurs
**Symptôme** : L'interface OpenDTU affiche "offline" sur les onduleurs

**Solutions** :
- Vérifie que les onduleurs sont sous tension (soleil suffisant)
- Rapproche l'ESP32 des onduleurs — portée radio limitée à ~10m
- Redémarre l'ESP32 (débranche/rebranche)
- Vérifie que le numéro de série de l'onduleur est correct

### OpenDTU ne se connecte plus au WiFi
**Symptôme** : L'ESP32 recrée son propre hotspot `OpenDTU-XXXXXX`

**Solutions** :
- Le mot de passe WiFi a peut-être changé → reconfigurer
- L'IP de la box a changé → vérifier dans le routeur
- Reset complet → maintenir le bouton BOOT pendant 10 secondes

### Interface OpenDTU inaccessible
**Symptôme** : L'IP ne répond plus dans le navigateur

**Solutions** :
- Vérifie que l'ESP32 est bien allumé (LED active)
- Vérifie l'IP dans ton routeur (elle a peut-être changé)
- Configure une **IP fixe** dans le routeur pour éviter ce problème

---

## 🔴 Lixee ZLinky

### Pas de données du Linky
**Symptôme** : Les commandes ZLinky sont vides dans Jeedom

**Solutions** :
- Vérifie que le ZLinky est bien branché sur le port TIC du Linky
- Le port TIC est activé ? → appelle Enedis pour l'activer (gratuit)
- Redémarre le démon JeeZigbee dans Jeedom
- Vérifie que le ZLinky est bien appairé (LED verte fixe)

### ZLinky disparu de Jeedom
**Symptôme** : L'équipement n'apparaît plus dans JeeZigbee

**Solutions** :
- Redémarre le démon JeeZigbee
- Si toujours absent → ré-appairer le ZLinky
- Vérifie que la clé USB Zigbee est bien reconnue par le Pi

---

## 🔴 Jeedom

### Le scénario PHP ne s'exécute pas
**Symptôme** : Pas de nouvelles données dans Google Sheet le matin

**Solutions** :
- Vérifie dans les logs du scénario (Outils → Logs)
- Vérifie que le scénario est bien **activé**
- Vérifie le chemin du fichier CSV :
  `/var/www/html/data/histo/ID_COMMANDE.csv`
- Vérifie que l'ID de commande est correct (2875, 13966, 14517)

### Le fichier CSV est vide
**Symptôme** : Le script PHP log "fichier introuvable"

**Solutions** :
- Vérifie que l'historique est activé sur la commande
- Attends 24h — Jeedom génère le CSV après la première journée
- Vérifie les permissions : `chmod 755 /var/www/html/data/histo/`

### Jeedom inaccessible
**Symptôme** : L'interface Jeedom ne répond plus

**Solutions** :
- Vérifie que le Raspberry Pi est allumé
- Vérifie l'IP dans ton routeur
- Redémarre le Pi (SSH : `sudo reboot`)
- Configure une **IP fixe** pour le Pi dans ton routeur

---

## 🔴 Google Sheet

### Données manquantes sur certains jours
**Symptôme** : Des lignes vides ou des trous dans le Sheet

**Causes possibles** :
- Coupure de courant sur le Pi cette nuit-là
- Erreur dans le scénario PHP (voir logs Jeedom)
- Onduleur hors ligne (pas de production = pas de données)

**Solution** :
- Les données manquantes peuvent être reconstituées
  manuellement depuis l'historique Jeedom

### Erreur #DIV/0! dans les colonnes
**Symptôme** : Certaines cellules affichent `#DIV/0!`

**Cause** : La journée en cours n'est pas encore terminée,
la consommation est à 0

**Solution** : Normal — disparaît le soir quand les données arrivent

---

## 🔴 Looker Studio

### Dashboard vide — "Aucune donnée"
**Solutions** :
- Vérifie la connexion au Google Sheet
- Ressource → Gérer les sources → Reconnexion
- Vérifie que le Google Sheet est accessible (pas en mode privé)

### Les chiffres semblent faux
**Solutions** :
- Vérifie le filtre de date actif sur le dashboard
- Vérifie que le prix du kWh (colonne AK) est correct
- Force le refresh : **Ctrl+Shift+E**

---

## 📞 Ressources utiles

| Ressource | Lien |
|---|---|
| Forum Jeedom | [community.jeedom.com](https://community.jeedom.com) |
| GitHub OpenDTU | [github.com/tbnobody/OpenDTU](https://github.com/tbnobody/OpenDTU) |
| Doc Lixee ZLinky | [lixee.fr](https://lixee.fr) |
| Forum Hoymiles | [hoymiles.com/community](https://hoymiles.com) |

---

## 💡 Bonnes pratiques

- Fais une **sauvegarde Jeedom** chaque semaine
- Configure des **IP fixes** pour le Pi et l'ESP32 dans ton routeur
- Vérifie les logs du scénario PHP **chaque semaine**
- Garde un œil sur la **température du Pi** (max 80°C)
- Note les **IDs des commandes Jeedom** quelque part en sécurité