# TP2 — Docker : Volumes, Réseaux et Docker Compose

## Préparation — Créer l'image custom-nginx
Crée un répertoire de travail avec ces deux fichiers :
```index.html :```
```
<!DOCTYPE html>
<html>
<head><title>Custom Nginx</title></head>
<body>
  <h1>Mon serveur custom-nginx</h1>
</body>
</html>
```
**Dockerfile :**  
```
FROM nginx:latest
RUN apt update
RUN apt install -y nano iproute2 iputils-ping net-tools
COPY index.html /usr/share/nginx/html/index.html
```
**Construire l'image :**
```bashdocker build -t custom-nginx .```

# Les volumes Docker
## 1.1 Bind Mount
```
# 1. Créer le répertoire et le fichier html
mkdir html
echo "<h1>Page via Bind Mount</h1>" > html/index.html

# 2. Lancer le container avec le bind mount
docker run -p 80:80 \
  --name web \
  --mount type=bind,source="$(pwd)"/html,target=/usr/share/nginx/html/ \
  custom-nginx`
  ```
**Tester dans le navigateur : http://localhost**  
**Vérifier que le bind mount fonctionne (modifier depuis l'hôte) :**  
```echo "<h1>Page modifiée depuis l'hôte !</h1>" > html/index.html```  

**Recharge le navigateur → la modification apparaît immédiatement**  
**Stopper et supprimer le container :**  
```
docker stop web
docker rm web
````

## 1.2 Volume Docker
```
# 1. Lancer un premier container avec un volume Docker
docker run -p 80:80 \
  --name web-volume \
  --mount source=mon-volume,target=/usr/share/nginx/html/ \
  custom-nginx
```
**Inspecter le volume créé :**  
```
docker volume inspect mon-volume
```
**Modifier le fichier index.html depuis l'intérieur du container :**  
```
docker exec -it web-volume /bin/bash
echo "<h1>Page modifiée depuis le container</h1>" > /usr/share/nginx/html/index.html
exit
```
**Tester sur http://localhost **  
**Démarrer un second container sur le même volume (port 81) :**  
```
docker run -p 81:80 \
  --name web-volume2 \
  --mount source=mon-volume,target=/usr/share/nginx/html/ \
  custom-nginx
``` 
**Tester sur http://localhost:81 → même page que http://localhost **  
**Différences Bind Mount vs Volume Docker :**  

|   | Bind Mount          | Aligné à droite |
| :--------------- |:---------------:| -----:|
| Source  |   repertoire de l'hôte        |  Géré par Docker |
| Accès depuis l'hôte  | Oui             |   Difficile |
| Partage entre containers  | Possible          |    Oui |
| Usage typique | Développement, édition en live | Production, partage entre containers |

# Les réseaux Docker
## 2.1 Réseau par défaut  
```
# Inspecter l'IP de chaque container depuis l'hôte
docker inspect web-volume | grep IPAddress
docker inspect web-volume2 | grep IPAddress

# Ou depuis l'intérieur du container
docker exec -it web-volume ip addr
docker exec -it web-volume2 ip addr
```
**Tester la connectivité entre containers :**  
```
# Depuis web-volume, pinger web-volume2 (remplace l'IP par celle trouvée)
docker exec -it web-volume ping 172.17.0.3
```
**Tester l'accès Internet :**  
```
docker exec -it web-volume ping -c 3 8.8.8.8
```
**Inconvénients du réseau bridge par défaut :**  
- Pas de résolution DNS par nom de container
- Tous les containers partagent le même réseau → pas d'isolation
- Communication uniquement par IP


## 2.2 Réseaux définis par l'utilisateur
```
# 1. Créer le réseau
docker network create my-net

# 2. Vérifier sa création
docker network ls

# 3. Voir le subnet attribué
docker network inspect my-net

# 4. Démarrer un container sur ce réseau
docker run --net=my-net --name=web-my-net custom-nginx
```
**Tester la connectivité depuis web-my-net :**  
```
# Accès Internet
docker exec -it web-my-net ping -c 3 8.8.8.8

# Tenter de joindre un container sur le bridge par défaut (doit échouer)
docker exec -it web-my-net ping 172.17.0.2
```
**Démarrer un second container sur my-net et tester le DNS :**  
```
docker run --net=my-net --name=web-my-net2 custom-nginx

# Ping par IP
docker exec -it web-my-net2 ping $(docker inspect -f '{{range.NetworkSettings.Networks}}{{.IPAddress}}{{end}}' web-my-net)

# Ping par NOM (résolution DNS automatique)
docker exec -it web-my-net2 ping web-my-net
```
**Réseau avec subnet personnalisé et IP fixe :**  
```
docker network create --subnet=10.10.10.0/24 custom-network

docker run --net=custom-network \
  --name web-custom \
  --ip "10.10.10.10" \
  custom-nginx
```
**Comparaison bridge par défaut vs réseau utilisateur :**  
|   | Bridge par défaut          | Réseau utilisateur |
| :--------------- |:---------------:| -----:|
| Résolution DNS  |   Non        |  Par nom de container |
| Isolation  | Tous ensemble            |   Réseau dédié |
| Subnet personnalisable  | Non          |    Oui |
| Usage recommandé | Tests rapides | Production |

# Docker Compose
**Fichier ```docker-compose.yaml```**  
```
version: "3"
name: tp2
services:
  web1:
    image: custom-nginx
    ports:
      - 80:80
    networks:
      - my-net
    volumes:
      - web-volume:/usr/share/nginx/html/
  web2:
    image: custom-nginx
    ports:
      - 81:80
    volumes:
      - web-volume:/usr/share/nginx/html/
    networks:
      - my-net
volumes:
  web-volume:

networks:
  my-net:
    driver: bridge
    ipam:
      config:
        - subnet: 10.0.1.0/24`
```
**Lancer l'infrastructure :**  
```
docker-compose up -d
```
**Vérifier les objets créés :**  
```
# Containers
docker container ls

# Réseaux
docker network ls

# Volumes
docker volume ls
```
**Trouver les IPs et tester le ping entre containers :**  
```
# IPs des containers
docker inspect tp2-web1-1 | grep IPAddress
docker inspect tp2-web2-1 | grep IPAddress

# Ping par nom depuis web1 vers web2
docker exec -it tp2-web1-1 ping tp2-web2-1
```
**Tester les deux serveurs web :**

- http://localhost → web1
- http://localhost:81 → web2

**Personnaliser la page partagée :**
```
docker exec -it tp2-web1-1 /bin/bash
echo "<h1>Page partagée entre web1 et web2</h1>" > /usr/share/nginx/html/index.html
exit
```
**Les deux serveurs affichent la même page**  
**Éteindre l'infrastructure :**  
```
bashdocker-compose down
```
# Exercices récapitulatifs
## 4.1 Mise en application simple
```docker-compose.yaml :```  
```
version: "3"
name: exo41
services:
  containerA:
    image: custom-nginx
    volumes:
      - Volume1:/app
      - /src:/src
    networks:
      - Reseau1

  containerB:
    image: custom-nginx
    volumes:
      - Volume1:/app1
      - Volume2:/app2
    networks:
      - Reseau1
      - Reseau2

  containerC:
    image: custom-nginx
    volumes:
      - Volume2:/app
    networks:
      - Reseau2

volumes:
  Volume1:
  Volume2:

networks:
  Reseau1:
    driver: bridge
  Reseau2:
    driver: bridge
```
**Lancer et valider :**  
```
bashdocker-compose up -d

# Vérifier les containers
docker container ls

# Vérifier les volumes
docker volume ls

# Vérifier les réseaux
docker network ls

# Vérifier qu'A et B se voient (Reseau1)
docker exec -it exo41-containerA-1 ping exo41-containerB-1

# Vérifier que B et C se voient (Reseau2)
docker exec -it exo41-containerB-1 ping exo41-containerC-1

# Vérifier qu'A et C ne se voient PAS (réseaux différents)
docker exec -it exo41-containerA-1 ping exo41-containerC-1
# → doit échouer 
```
## 4.2 Exemple du cours théorique
```docker-compose.yaml :```
```
version: "3"
name: app-web-exemple
services:
  web:
    image: nginx
    ports:
      - 3000:80
    networks:
      - net
    volumes:
      - ./src:/app
  db:
    image: mysql
    volumes:
      - db-data:/var/lib/mysql
    networks:
      - net
    environment:
      - MYSQL_ROOT_PASSWORD=my-secure-pwd
volumes:
  db-data:
networks:
  net:
```
**Créer le répertoire src avant de lancer :**  
```
mkdir src
docker-compose up -d
```
**Valider l'infrastructure :**
```
# Vérifier les containers
docker container ls

# Vérifier le réseau partagé
docker network inspect app-web-exemple_net

# Vérifier le volume MySQL
docker volume inspect app-web-exemple_db-data

# Tester que web et db se voient
docker exec -it app-web-exemple-web-1 ping app-web-exemple-db-1

# Vérifier le bind mount sur le container web
docker exec -it app-web-exemple-web-1 ls /app`
```
**Analyse de l'infrastructure :**  
|   Container | Image          | Partage de données | Réseau |
| :--------------- |:---------------:| -----:| -----:| 
| DNS  |  nginx       |  Bind Mount ```./src:/app``` (dev, édition live) | net |
| db | mysql      |   Volume Docker ```db-data``` (persistance DB) | net |


- Le Bind Mount sur web permet d'éditer les fichiers sources depuis l'hôte en temps réel
- Le Volume Docker sur db assure la persistance des données MySQL même si le container est supprimé
- Les deux containers communiquent via le réseau net par leur nom (web, db)

**Éteindre :**  
```
bashdocker-compose down
```