# TP1 1 — Premier container
## 1.1 Hello World  

```docker run hello-world```  

**Ce qui se passe :**  
Docker cherche l'image hello-world en local → elle n'existe pas → il la télécharge automatiquement depuis le Docker Hub → il crée un container basé sur cette image → le container exécute son programme qui affiche un message de confirmation → le container s'arrête tout seul.

## 1.2 Observer un container
```docker container ls -a```  

Le -a est important : sans lui, les containers arrêtés ne s'affichent pas.

**On verra une ligne comme celle-ci :**  
```
CONTAINER ID    IMAGE    COMMAND CREATED STATUS PORTS NAMES  
a1b2c3d4e5f6 hello-world "/hello" X sec agoExited(0)  funny_name
```
- Identifiant → colonne CONTAINER ID
- Nom → colonne NAMES (généré aléatoirement par Docker)
- État → Exited (0) = s'est arrêté normalement
- Nom de l'image → hello-world, téléchargée depuis le Docker Hub (registre public officiel)
- Commande exécutée → /hello


## 1.3 Les images  
```docker image ls```  

Tu verras l'image ```hello-world``` avec son tag, sa taille, et sa date de création. C'est l'image qui a servi à créer le container observé au point 1.2.  

**Supprimer l'image :**  
```docker image rm hello-world```

> Si le container existe encore, supprime-le d'abord :

```
docker container rm <CONTAINER_ID>  
docker image rm hello-world
```
# Utiliser un container
## 2.1 Interagir avec un container
```docker run -it ubuntu bash```

- -i (interactive) : garde le STDIN ouvert pour pouvoir taper des commandes
- -t (tty) : alloue un pseudo-terminal, ce qui donne un vrai prompt shell
- Commande unique du container : ```bash``` — c'est le seul processus principal

```
Une fois dans le container :
Voir les processus
ps aux

# → Tu verras uniquement "bash" avec PID 1, et "ps" lui-même
# PID 1 = bash (processus principal du container)

# Utilisateur connecté
whoami
# → root

# Tester l'accès Internet
ping -c 3 8.8.8.8

# Voir le résolveur DNS
cat /etc/resolv.conf
# → nameserver 127.0.0.11  (résolveur interne Docker)
```

## 2.2 Inspecter un container
Dans un autre terminal (le container doit toujours tourner) :

```
# Obtenir l'adresse IP du container
docker inspect <nom_ou_id_container> | grep IPAddress

# Voir les ports
docker inspect <nom_ou_id_container> | grep -i port
```

- Adresse IP → généralement dans le réseau 172.17.0.0/16, ex: 172.17.0.2
- Ports ouverts → un container Ubuntu de base n'a aucun port publié vers l'hôte.  

**Arrêter le container :**
```
# Option 1 : depuis l'intérieur du container
exit

# Option 2 : depuis un autre terminal
docker stop <nom_ou_id_container>
```
## 2.3 Faire tourner un service (nginx)

**Lancement sans publication de port :**  
```
docker run --name=mon-serveur-web nginx
→ nginx tourne sur le port 80 à l'intérieur du container, mais inaccessible depuis l'hôte.
Arrêter et relancer avec publication de port :
bash# Arrêter et supprimer l'ancien container
docker stop mon-serveur-web
docker rm mon-serveur-web

# Relancer avec redirection de port
docker run -p 80:80 --name mon-serveur-web nginx
```
- -p 80:80 → port_hôte:port_container : le port 80 de ta machine redirige vers le port 80 du container

**Vérification :**
 
```
# Sur Linux, vérifier que le port 80 est bien écouté sur l'hôte
netstat -tlnp | grep 80
Puis ouvre http://localhost dans ton navigateur → tu vois la page d'accueil nginx 
```
**Différence ports avant/après -p :**

- Sans -p : PORTS affiche 80/tcp → port interne uniquement
- Avec -p : PORTS affiche 0.0.0.0:80->80/tcp → port hôte mappé vers le container


# Construire des images
## 3.1 Figer un container (commit)
```
# 1. Le container nginx doit tourner
docker run -p 80:80 --name mon-serveur-web nginx

# 2. Ouvrir un shell dans le container
docker exec -it mon-serveur-web /bin/bash

# 3. Dans le container, installer des outils et modifier la page d'accueil
apt update
apt install -y nano net-tools
echo "<h1>Ma page perso</h1>" > /usr/share/nginx/html/index.html
exit

# 4. Créer une image depuis le container modifié
docker container commit mon-serveur-web mon-nginx-perso

# 5. Vérifier que l'image apparaît
docker image ls

# 6. Arrêter l'ancien container
docker stop mon-serveur-web
docker rm mon-serveur-web

# 7. Démarrer un nouveau container depuis ta propre image
docker run -p 80:80 --name mon-nouveau-web mon-nginx-perso


Ouvre **http://localhost** → tu vois ta page personnalisée 

---

## 3.2 Créer une image avec un Dockerfile

**Structure du répertoire de travail :**

mon-projet/
├── Dockerfile
└── index.html
```

**index.html :**  
```
<!DOCTYPE html>
<html>
<head><title>Mon serveur</title></head>
<body>
  <h1>Bienvenue sur mon serveur nginx personnalisé !</h1>
</body>
</html>`
 ```
**Dockerfile :**
```
FROM nginx:latest
RUN apt update
RUN apt install -y nano net-tools
COPY index.html /usr/share/nginx/html/index.html
```
**Construire et tester l'image :**  
``` 
# Se placer dans le répertoire de travail
cd mon-projet

# Construire l'image (le point final = répertoire courant)
docker build -t mon-nginx-dockerfile .

# Vérifier que l'image est bien créée
docker image ls

# Lancer un container basé sur cette image
docker run -p 80:80 --name test-dockerfile mon-nginx-dockerfile  
```
Ouvre http://localhost → ta page s'affiche  