# 📑 Mémo Docker - TP2 : Volumes, Réseaux et Compose

## Préparation : L'image "Custom"

Pour ne pas réinstaller tes outils à chaque fois, utilise ce Dockerfile
:

``` dockerfile
FROM nginx:latest
RUN apt update && apt install -y nano iproute2 iputils-ping net-tools
```

**Build**

``` bash
docker build -t custom-nginx .
```

------------------------------------------------------------------------

# 1. Les Volumes : Bind Mount vs Docker Volume

## 1.1 Bind Mount (Partage Hôte -\> Container)

On lie un dossier précis de ton PC au container.\
Très utile pour le développement (modifier le code sur l'hôte et voir le
résultat direct).

**Commande :**

``` bash
docker run -d -p 80:80 --name web   --mount type=bind,source="$(pwd)"/html,target=/usr/share/nginx/html/   custom-nginx
```

**Caractéristique**\
Le dossier source doit exister sur ton PC.\
Si tu modifies `index.html` sur ton PC, le site web change
instantanément dans le container.

------------------------------------------------------------------------

## 1.2 Docker Volume (Géré par Docker)

Docker crée et gère un espace de stockage dans ses propres dossiers
système.\
Idéal pour la production et le partage entre containers.

**Commande :**

``` bash
docker run -d -p 80:80 --name web-vol   --mount source=mon-volume,target=/usr/share/nginx/html/   custom-nginx
```

**Avantage**\
Plus performant et plus sûr (isole les données du système de fichiers de
l'hôte).

------------------------------------------------------------------------

# 2. Les Réseaux Docker

## 2.1 Le Bridge par défaut

**Limitation majeure**\
Pas de résolution DNS par nom.\
Tu dois utiliser les adresses IP pour faire communiquer deux containers,
et ces IP changent à chaque redémarrage.

**Accès Internet**\
Oui, via le NAT de l'hôte.

------------------------------------------------------------------------

## 2.2 Réseau Utilisateur (User-defined Bridge)

**Création**

``` bash
docker network create my-net
```

**Avantage clé**\
Résolution DNS automatique.

Si `container_A` veut parler à `container_B`, il fait simplement :

``` bash
ping container_B
```

**Commande avec IP fixe :**

``` bash
docker run -d --net my-net --name web1 --ip 10.10.10.10 custom-nginx
```

------------------------------------------------------------------------

# 3. Docker Compose (Infrastructure as Code)

Compose permet de lancer plusieurs containers, réseaux et volumes avec
une seule commande :

``` bash
docker-compose up -d
```

## Commandes Compose indispensables

**Lancer l'infrastructure**

``` bash
docker-compose up -d
```

**Voir l'état des services**

``` bash
docker-compose ps
```

**Voir les logs en temps réel**

``` bash
docker-compose logs -f
```

**Arrêter et supprimer l'infrastructure**

``` bash
docker-compose down
```

------------------------------------------------------------------------

# 4. Solutions des Exercices Récapitulatifs

## 4.1 Exercice Récapitulatif (Schéma Complexe)

Fichier **docker-compose.yml** correspondant :

``` yaml
version: "3.8"

services:
  container-a:
    image: custom-nginx
    networks:
      - reseau1
    volumes:
      - volume1:/app
      - ./src:/src

  container-b:
    image: custom-nginx
    networks:
      - reseau1
      - reseau2
    volumes:
      - volume1:/app1
      - volume2:/app2

  container-c:
    image: custom-nginx
    networks:
      - reseau2
    volumes:
      - volume2:/app

volumes:
  volume1:
  volume2:

networks:
  reseau1:
  reseau2:
```

------------------------------------------------------------------------

## 4.2 Analyse de l'exemple du cours (Web + DB)

### Partage de données

**Service Web**

    ./src:/app

Bind Mount pour modifier le code directement sur l'hôte.

**Service DB**

    db-data:/var/lib/mysql

Volume Docker pour garantir la persistance des données.

------------------------------------------------------------------------

### Sécurité

La base de données **n'a pas de section `ports`**.\
Elle n'est donc pas accessible depuis Internet, seulement par le
container **web** via le réseau interne.

------------------------------------------------------------------------

### Validation

**Tester l'accès à la base de données**

``` bash
docker exec -it db mysql -u root -p
```

**Tester le DNS interne**

``` bash
ping db
```

Depuis le container **web**.

------------------------------------------------------------------------

# 📌 Résumé pour ton interro

**Bind Mount**

    /home/user/...

Chemin complet → surtout utilisé en développement.

**Volume**

    mon-vol

Nom simple → géré par Docker.

**DNS** Disponible uniquement sur : - les réseaux créés manuellement -
les réseaux créés via Docker Compose

**Docker Compose** - indentation stricte - **espaces uniquement (pas de
tabulations)**
