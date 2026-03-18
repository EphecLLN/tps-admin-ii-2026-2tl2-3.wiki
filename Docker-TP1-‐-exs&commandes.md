# Guide Docker TP1 -- Exercices et Commandes

## 1. Premier container

### 1.1 Hello World

**Commande**

``` bash
docker run hello-world
```

**Explication**\
Docker cherche l'image localement. S'il ne la trouve pas, il la
télécharge (**pull**) depuis le **Docker Hub**, crée un container,
l'exécute et affiche un message de succès.

------------------------------------------------------------------------

### 1.2 Observer un container

**Commande**

``` bash
docker container ls -a
```

**Réponses aux questions**

-   **ID / Nom** : Colonnes `CONTAINER ID` et `NAMES`
-   **État** : Colonne `STATUS` (ex: `Exited (0)`)
-   **Image** : Colonne `IMAGE` (provenant du registre public Docker
    Hub)
-   **Commande** : Colonne `COMMAND` (ex: `/hello`)

------------------------------------------------------------------------

### 1.3 Les images

**Lister les images**

``` bash
docker image ls
```

**Supprimer une image**

``` bash
docker rmi hello-world
```

**Note**\
On voit le **nom**, le **tag (version)** et la **taille** de l'image.\
Il faut supprimer le **container** avant de pouvoir supprimer son
**image**.

------------------------------------------------------------------------

## 2. Utiliser un container

### 2.1 Interagir avec un container Ubuntu

**Commande**

``` bash
docker run -it ubuntu bash
```

**Options** - `-i` : mode interactif (garde l'entrée ouverte) - `-t` :
simule un terminal

**Processus**

``` bash
ps -ef
```

Tu verras `bash` avec le **PID 1**.

**Utilisateur**

``` bash
whoami
```

Par défaut : **root**.

**Internet / DNS**

``` bash
cat /etc/resolv.conf
```

Docker utilise souvent **127.0.0.11**, son **résolveur DNS interne**.

------------------------------------------------------------------------

### 2.2 Inspecter un container

**IP du container**

``` bash
docker inspect <ID_OU_NOM> | grep IPAddress
```

**Ports**

``` bash
docker inspect <ID_OU_NOM> | grep Ports
```

**Arrêt du container**

``` bash
exit
```

ou depuis l'extérieur :

``` bash
docker stop <nom>
```

------------------------------------------------------------------------

### 2.3 Service Nginx (Publication de ports)

**Lancement simple**

``` bash
docker run --name mon-serveur-web -d nginx
```

`-d` lance le container en **arrière‑plan**.

**Publication de port**

``` bash
docker run -p 80:80 --name mon-serveur-web-public -d nginx
```

**Explication**\
`-p 80:80` lie le **port 80 de la machine hôte** au **port 80 du
container**.\
Sans cela, le serveur reste **isolé**.

------------------------------------------------------------------------

## 3. Construire des images

### 3.1 Figer un container (Commit)

``` bash
docker exec -it mon-serveur-web bash
```

Dans le container :

``` bash
apt update && apt install -y nano
echo "Ma page perso" > /usr/share/nginx/html/index.html
exit
```

**Créer une image**

``` bash
docker commit mon-serveur-web mon-nginx-custom
```

------------------------------------------------------------------------

### 3.2 Dockerfile (méthode propre)

Créer un fichier **Dockerfile** :

``` dockerfile
FROM nginx:latest
RUN apt update && apt install -y nano net-tools
COPY index.html /usr/share/nginx/html/index.html
```

**Build**

``` bash
docker build -t mon-image-final .
```

**Run**

``` bash
docker run -d -p 80:80 mon-image-final
```

------------------------------------------------------------------------

## 4. Exercices récapitulatifs

### 4.1 Serveur Apache

**Image**

    httpd

**Run**

``` bash
docker run -d -p 8080:80 --name mon-apache httpd
```

**Dockerfile pour 2 VirtualHosts (schématique)**

``` dockerfile
FROM httpd:latest
# Copier vos confs personnalisées
COPY ./my-httpd.conf /usr/local/apache2/conf/httpd.conf
```

------------------------------------------------------------------------

### 4.2 Résolveur DNS (Bind9)

**Lancer**

``` bash
docker run -d -p 53:53/udp -p 53:53/tcp --name mon-dns ubuntu/bind9
```

**Pourquoi UDP ?**\
Le **DNS** utilise principalement le protocole **UDP sur le port 53**.

**Test**

``` bash
dig @localhost -p 53 google.com
```

**Wireshark**\
Tu verras des requêtes sortantes du container vers **8.8.8.8** si le
**forwarding DNS** est actif.

------------------------------------------------------------------------

### 4.3 Script Python

**script.py**

``` python
from datetime import datetime
print(f"Nous sommes le {datetime.now()}")
```

**Dockerfile**

``` dockerfile
FROM python:3.9-slim
COPY script.py /script.py
CMD ["python", "/script.py"]
```

**Build**

``` bash
docker build -t python-clock .
```

**Run**

``` bash
docker run python-clock
```

Résultat : affiche l'heure puis le container **s'arrête
automatiquement**.
