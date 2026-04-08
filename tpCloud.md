# Installation d’ownCloud avec Docker et Docker Compose

## 1. Préparation de l’environnement
Nous utilisons le dépôt **TP-Final** pour installer **Docker** et **Docker Compose** via **Git**.

```bash
git clone <URL_DU_REPO_TP-Final>
cd TP-Final
```

## 2. Création du fichier *docker-compose.yml*
Crée le fichier avec la commande suivante :

```bash
nano docker-compose.yml
```

Puis copie et colle le contenu suivant :

```yaml
# ownCloud avec MariaDB/MySQL
# Accès : http://localhost:8080
# (ou http://$(docker-machine ip):8080 si vous utilisez docker-machine)
# Lors de la configuration initiale d’ownCloud :
#   - Sélectionnez "Storage & database" → "Configure the database"
#   - Type de base de données : MySQL / MariaDB
#   - Utilisateur : root
#   - Mot de passe : example
#   - Nom de la base : au choix
#   - Hôte : remplacez "localhost" par "mysql"

version: '3.1'

services:
  owncloud:
    image: owncloud
    restart: always
    ports:
      - 8080:80

  mysql:
    image: mariadb
    restart: always
    environment:
      MYSQL_ROOT_PASSWORD: example
```

## 3. Lancement des conteneurs
Démarre les services avec :

```bash
docker-compose up -d
```

## 4. Accès à ownCloud
Une fois le déploiement terminé, ouvre ton navigateur et rends-toi à :  
👉 [http://localhost:8080](http://localhost:8080)

Tu devrais alors voir l’interface de configuration initiale d’ownCloud.
Nous créons par la suite le compte administrateur puis nous accèdons à l'interface.

![Capture d’écran d’ownCloud](image.png)


# Configuration client

## Sur le serveur

Pour configurer le client, nous allons dans la rubrique **Utilisateur** :  
![alt text](</images/Screenshot 2026-04-08 095206.png>)

Puis nous créons le **nouvel utilisateur** :  
![alt text](<Screenshot 2026-04-08 095225.png>)

L'utilisateur se rajoute bien :  
![alt text](<Screenshot 2026-04-08 095240.png>)

---

## Sur le client

Pour installer le client, nous allons sur ce site :  
➡️ [https://owncloud.com/desktop-app/](https://owncloud.com/desktop-app/)

Une fois installé, nous le lançons et nous entrons l’IP du serveur :  
![alt text](<Screenshot 2026-04-08 095458.png>)

Nous nous connectons :  
![alt text](<Screenshot 2026-04-08 101655.png>)

Nous arrivons bien sur le client :  
![alt text](<Screenshot 2026-04-08 102011.png>)

Un "disque" **ownCloud** s’est créé :  
![alt text](<Screenshot 2026-04-08 103815.png>)

Nous pouvons aller directement dans le répertoire **Documents** de base et y placer un document :  
![alt text](<Screenshot 2026-04-08 103824.png>)

Ici, nous faisons pareil en créant notre répertoire et en mettant également un fichier dedans :  
![alt text](<Screenshot 2026-04-08 103832.png>)

On peut voir que tout fonctionne bien et que tout s’est transféré :  
![alt text](image-1.png)  
![alt text](image-2.png)  
![alt text](image-3.png)

---

## Le script de sauvegarde

Nous créons les deux répertoires :

```bash
mkdir -p ~/toip/archive
touch ~/toip/data.csv
```

Création du script :

```bash
nano ~/toip/backup_toip.sh
```

Contenu du script :

```bash
#!/bin/bash

# Variables
DATE=$(date +"%d-%m-%Y_%H:%M:%S")
BASE_DIR=~/toip
ARCHIVE_DIR=$BASE_DIR/archive
CSV_FILE=$BASE_DIR/data.csv

# 1. Sauvegarde du CSV
cp $CSV_FILE $ARCHIVE_DIR/sio2-$DATE.csv

# 2. Compression du dossier toip
zip -r $BASE_DIR/sio2-$DATE.zip $BASE_DIR

# 3. Transfert FTP vers OMV
ftp -n <<END_SCRIPT
open IP_DU_SERVEUR_OMV
user UTILISATEUR_FTP MOTDEPASSE
cd archives_toip
put $BASE_DIR/sio2-$DATE.zip
bye
END_SCRIPT
```

Rendre le script exécutable :

```bash
chmod +x ~/toip/backup_toip.sh
```

---

## Planification automatique

Éditer la crontab :

```bash
crontab -e
```

Ajouter la ligne suivante :

```bash
45 23 * * * /home/USER/toip/backup_toip.sh
```

### Explications

- `45` → minute  
- `23` → heure  
- `* * *` → tous les jours  

➡️ Donc exécution **tous les jours à 23h45**.

---

## Préparer le serveur OMV

Sur votre serveur **OMV**, créer le dossier suivant dans le répertoire FTP :

```bash
/srv/ftp/archives_toip
```

---

## Exemple de résultat

Chaque jour, vous aurez :

- Dans `archive/` :  
  `sio2-29-09-2021_23:45:01.csv`
- Dans `toip/` :  
  `sio2-29-09-2021_23:45:01.zip`

Et le fichier `.zip` sera envoyé automatiquement sur le **FTP OMV**.
