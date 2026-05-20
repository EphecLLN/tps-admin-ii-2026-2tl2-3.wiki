# TP8 : Haute disponibilité et optimisation des performances
 
> **Objectif** : Déployer une application web multi-conteneurs sur Docker Swarm avec haute disponibilité, hautes performances et scalabilité.
>
> **Prérequis** : 3 VPS Debian/Ubuntu avec Docker installé, accès SSH, zone DNS configurée, authentification par clé SSH en place.
 
---
 
## Vue d'ensemble
 
```
[Étape 1]  Découverte Docker Swarm
[Étape 2]  Déploiement de l'application WoodyToys
[Étape 3]  Analyse de la robustesse (Round Robin DNS)
[Étape 4]  Analyse et optimisation des performances
```
 
### Concepts clés
 
| Objectif | Description |
|----------|-------------|
| **High Availability (HA)** | Application robuste aux pannes |
| **High Throughput** | Expérience utilisateur fluide, site rapide |
| **High Scalability** | Application prête pour la montée en charge |
 
---
 
## Glossaire Docker Swarm
 
| Élément | Description |
|---------|-------------|
| **Host** | Un ordinateur individuel exécutant Docker |
| **Node** | Un host participant à un Docker Swarm (manager ou worker) |
| **Manager** | Node responsable de la gestion du cluster (ajout/suppression de nodes, planification des tâches) |
| **Worker** | Node qui exécute les tâches des services |
| **Task** | L'exécution d'un conteneur sur un node dans le cadre d'un service |
| **Service** | Application conteneurisée déployée sur le Swarm, sous forme d'une ou plusieurs tasks |
| **Stack** | Groupe de plusieurs services distincts contribuant à une même application |
 
---
 
## Étape 1 : Découverte Docker Swarm
 
### 1.1. Préparer les VPS
 
Renommer chaque VPS pour faciliter la gestion :
 
```bash
sudo hostnamectl set-hostname <votre_hostname>
# Ex : manager1, worker1, worker2
```
 
Vérifier que le changement est dans `/etc/hosts` :
 
```bash
cat /etc/hosts
```
 
Si le hostname n'y apparaît pas, l'ajouter manuellement :
 
```bash
sudo nano /etc/hosts
# Ajouter : 127.0.0.1  manager1
```
 
### 1.2. Initialiser le Swarm
 
Sur le **premier VPS (futur manager)** :
 
```bash
docker swarm init
```
 
La commande affiche un token pour rejoindre le cluster. Pour récupérer le token manager à tout moment :
 
```bash
docker swarm join-token manager
```
 
Pour récupérer le token worker :
 
```bash
docker swarm join-token worker
```
 
### 1.3. Rejoindre le cluster
 
Sur chaque **autre VPS**, coller la commande fournie par `docker swarm init`, par exemple :
 
```bash
docker swarm join --token SWMTKN-1-xxxx <IP_manager>:2377
```
 
Vérifier que le Swarm est bien configuré :
 
```bash
docker info | grep -A 10 Swarm
```
 
### 1.4. Gérer les nodes
 
Depuis un **node manager** uniquement :
 
```bash
# Lister les nodes
docker node ls
 
# Promouvoir un worker en manager
docker node promote <node_id ou hostname>
 
# Rétrograder un manager en worker
docker node demote <node_id ou hostname>
 
# Inspecter un node
docker node inspect <node_id> --pretty
 
# Retirer un node du cluster
docker node rm <node_id>
```
 
> **Important** : Avoir au minimum 3 managers pour éviter tout single point of failure. Ne pas promouvoir son laptop personnel en manager.
 
### 1.5. Publier une image sur Docker Hub
 
Créer une page `index.html` simple, puis le `Dockerfile` :
 
```dockerfile
FROM nginx:1.25.4
COPY ./index.html /usr/share/nginx/html/
```
 
Builder l'image avec votre username Docker Hub :
 
```bash
docker build -t <username_dockerhub>/<image_name>:<version> .
```
 
Se connecter à Docker Hub :
 
```bash
docker login -u <username_dockerhub>
```
 
Publier l'image :
 
```bash
docker push <username_dockerhub>/<image_name>:<version>
```
 
Vérifier depuis un autre VPS que l'image fonctionne :
 
```bash
docker run -d -p 8080:80 <username_dockerhub>/<image_name>:<version>
```
 
### 1.6. Créer un service Docker Swarm
 
Déployer un service avec 2 réplicas :
 
```bash
docker service create --name web -p 8080:80 --replicas 2 <username_dockerhub>/<image_name>:<version>
```
 
Explorer le service :
 
```bash
# Lister les services
docker service ls
 
# Inspecter un service
docker service inspect web --pretty
 
# Voir les tasks et sur quels nodes elles tournent
docker service ps web
 
# Sur chaque VPS : voir les conteneurs locaux
docker ps
```
 
> **Note** : Le port publié est accessible sur **tous les nodes** du cluster, même ceux qui ne font pas tourner le service (grâce au Load Balancer interne de Swarm).
 
### 1.7. Mettre à jour un service sans interruption
 
Scaler un service (ajouter/retirer des réplicas) :
 
```bash
docker service scale web=3
```
 
Mettre à jour l'image d'un service :
 
```bash
docker service update --image=<nouvelle_image> web
```
 
Supprimer un service :
 
```bash
docker service rm web
```
 
### 1.8. Tester la robustesse
 
Stopper Docker sur un node pour simuler une panne :
 
```bash
sudo systemctl stop docker
# Pour redémarrer :
sudo systemctl start docker
# Pour voir le statut :
sudo systemctl status docker
```
 
Observer comment Swarm réagit avec :
 
```bash
docker service ps web
# Les tasks du node tombé doivent être relancées sur les autres nodes
```
 
---
 
## Étape 2 : Déploiement de l'application WoodyToys
 
### 2.1. Architecture de l'application
 
```
┌─────────────────────────────────────────────────────┐
│                    INTERNET                          │
└──────────────────────┬──────────────────────────────┘
                       │ HTTP :80
                       ▼
┌─────────────────────────────────────────────────────┐
│              Reverse Proxy (Nginx)                   │
│         reçoit et redirige les requêtes             │
└────────────┬───────────────────┬────────────────────┘
             │                   │
             ▼                   ▼
┌────────────────────┐  ┌────────────────────┐
│   Front-End        │  │   API (Flask)       │
│   (fichiers        │  │   (backend)         │
│    statiques)      │  │                     │
└────────────────────┘  └─────────┬──────────┘
                                  │
                                  ▼
                        ┌────────────────────┐
                        │   Base de données  │
                        │   (MySQL)          │
                        └────────────────────┘
```
 
Les quatre services :
 
| Service | Technologie | Rôle |
|---------|-------------|------|
| `reverse` | Nginx | Reverse proxy, point d'entrée unique |
| `front` | Nginx | Fichiers statiques (HTML, JS, CSS, images) |
| `api` | Flask (Python) | API backend, logique métier |
| `db` | MySQL | Base de données |
 
### 2.2. Cloner et tester en local
 
```bash
git clone <repo_woodytoys>
cd woodytoys
docker compose up --build
```
 
Vérifier l'accès depuis le navigateur. Si ça ne fonctionne pas, vérifier le firewall :
 
```bash
sudo ufw status
sudo ufw allow 80/tcp
```
 
### 2.3. Builder et pusher les images sur Docker Hub
 
Adapter le script fourni avec votre username :
 
```bash
sed -i 's/xdubruille/<votre-username-docker-hub>/g' build_push.sh
```
 
Rendre le script exécutable et le lancer :
 
```bash
chmod +x build_push.sh
docker login -u <votre-username-docker-hub>
./build_push.sh
```
 
Ou builder et pusher manuellement chaque image :
 
```bash
# Base de données
docker build -t <username>/woody-db:1.0 ./database
docker push <username>/woody-db:1.0
 
# API
docker build -t <username>/woody-api:1.0 ./api
docker push <username>/woody-api:1.0
 
# Front
docker build -t <username>/woody-front:1.0 ./front
docker push <username>/woody-front:1.0
 
# Reverse Proxy
docker build -t <username>/woody-reverse:1.0 ./reverse-proxy
docker push <username>/woody-reverse:1.0
```
 
### 2.4. Adapter le docker-compose.yml pour Swarm
 
Modifier le fichier pour remplacer les `build` par des `image` pointant vers Docker Hub, et ajouter les `replicas` :
 
```yaml
version: "3.9"
 
services:
  db:
    image: <username>/woody-db:1.0
    cap_add:
      - SYS_NICE
    restart: always
    environment:
      - MYSQL_DATABASE=woody
      - MYSQL_ROOT_PASSWORD=pass
    deploy:
      replicas: 1
      placement:
        constraints:
          - node.role == manager
 
  api:
    image: <username>/woody-api:1.0
    restart: always
    deploy:
      replicas: 2
 
  front:
    image: <username>/woody-front:1.0
    deploy:
      replicas: 2
 
  reverse:
    image: <username>/woody-reverse:1.0
    ports:
      - "80:8080"
    depends_on:
      - front
      - api
    deploy:
      replicas: 1
```
 
### 2.5. Déployer la stack sur Swarm
 
```bash
docker stack deploy -c docker-compose.yml woodytoys
```
 
Vérifier le déploiement :
 
```bash
# Lister les stacks
docker stack ls
 
# Lister les services de la stack
docker stack services woodytoys
 
# Voir les tasks de la stack
docker stack ps woodytoys
```
 
---
 
## Étape 3 : Analyse de la robustesse
 
### 3.1. Load Balancer interne Swarm
 
Docker Swarm utilise un Load Balancer interne : l'application est accessible depuis **n'importe quel node** du cluster, même si le service ne tourne pas dessus.
 
Tester depuis chaque VPS :
 
```bash
curl http://localhost:80
```
 
### 3.2. Mise en place du Round Robin DNS
 
Le Round Robin DNS permet d'associer plusieurs IPs à un même nom de domaine. En cas de panne d'un node, les utilisateurs pointant vers les autres IPs restent servis.
 
Dans votre zone DNS, ajouter plusieurs enregistrements A pour le même nom :
 
```
www   IN A  <IP_VPS1>
www   IN A  <IP_VPS2>
www   IN A  <IP_VPS3>
```
 
Vérifier que le DNS retourne bien plusieurs IPs :
 
```bash
dig www.<votre_domaine>
# Doit afficher les 3 IPs
```
 
### 3.3. Récapitulatif de robustesse
 
| Scénario de panne | Mécanisme de protection | Résultat |
|-------------------|------------------------|---------|
| Un container plante | Swarm le relance automatiquement | ✅ Transparent pour l'utilisateur |
| Un node tombe | Swarm redémarre les tasks sur les autres nodes | ✅ Interruption brève |
| Le point d'entrée tombe | Round Robin DNS redirige vers une autre IP | ⚠️ Dépend du TTL DNS et du cache client |
 
---
 
## Étape 4 : Analyse et optimisation des performances
 
### 4.1. Endpoints de l'application
 
| Route | Type | Description | Problème connu |
|-------|------|-------------|----------------|
| `/` | GET | Chargement initial (HTML, JS, CSS, images) | Images potentiellement lourdes |
| `/api/misc/time` | GET | Retourne l'heure (calcul léger) | Peu |
| `/api/misc/heavy?name=X` | GET | Calcul lourd | Très lent, 1 connexion simultanée |
| `/api/products/` | POST | Ajoute un produit en DB | Lent (écriture DB) |
| `/api/products/last` | GET | Récupère le dernier produit | Requête SQL très lente |
| `/api/orders/do` | POST | Passe une commande | Lent (traitement paiement) |
| `/api/orders` | GET | Vérifie un ID de commande | Correct |
 
### 4.2. Campagne de mesures
 
#### Depuis le navigateur
 
1. Ouvrir les DevTools (`F12` → onglet `Réseau`)
2. Vider le cache (`Ctrl+Shift+R`)
3. Recharger la page et noter le temps de chargement total
4. Identifier les ressources les plus lentes
#### Mesures en ligne de commande — requêtes séquentielles
 
```bash
# Requête GET répétée 10 fois
for i in {1..10}; do
  curl -X GET \
    -H "Content-Type: application/json" \
    -o /dev/null -s \
    -w "Temps $i: %{time_total}s\n" \
    http://<hostname>/api/misc/heavy?name=test
done
```
 
```bash
# Requête POST répétée 10 fois
for i in {1..10}; do
  curl -X POST \
    -H "Content-Type: application/json" \
    -d '{"name":"test"}' \
    -o /dev/null -s \
    -w "Temps $i: %{time_total}s\n" \
    http://<hostname>/api/orders/do
done
```
 
#### Mesures en ligne de commande — requêtes simultanées
 
```bash
# 10 requêtes lancées en parallèle (le & lance en arrière-plan)
for i in {1..10}; do
  curl -X GET \
    -H "Content-Type: application/json" \
    -o /dev/null -s \
    -w "Temps $i: %{time_total}s\n" \
    http://<hostname>/api/misc/heavy?name=test &
done
wait
```
 
> **Documenter** : temps moyen, temps min/max, variabilité, comportement sous charge simultanée.
 
### 4.3. Augmenter le nombre de réplicas
 
Augmenter les réplicas des services lents sans interruption :
 
```bash
# Scaler l'API à 3 réplicas
docker service scale woodytoys_api=3
 
# Scaler le front à 3 réplicas
docker service scale woodytoys_front=3
 
# Vérifier
docker stack ps woodytoys
```
 
Relancer la campagne de mesures et comparer les résultats.
 
> **Limite** : La base de données reste en 1 réplica (les BDD stateful ne se scalent pas simplement). Le scaling de l'API aide pour les calculs lourds et les requêtes simultanées, mais pas pour les requêtes qui attendent la DB.
 
#### Options avancées Swarm
 
Ajouter un healthcheck sur l'API :
 
```yaml
deploy:
  replicas: 2
healthcheck:
  test: ["CMD", "curl", "-f", "http://localhost:5000/api/misc/time"]
  interval: 30s
  timeout: 10s
  retries: 3
```
 
Contraindre la DB à un node spécifique (évite les migrations de données) :
 
```yaml
deploy:
  replicas: 1
  placement:
    constraints:
      - node.role == manager
```
 
### 4.4. Mise en place d'un cache Redis
 
#### Concept : Cache Aside
 
```
Requête → Redis (cache) → Donnée présente ? → Oui → Retourner la donnée
                                             → Non → Calculer/DB → Stocker dans Redis → Retourner
```
 
#### Ajouter Redis dans docker-compose.yml
 
```yaml
services:
  redis:
    image: redis:7-alpine
    deploy:
      replicas: 1
 
  api:
    image: <username>/woody-api:1.0
    depends_on:
      - db
      - redis
    deploy:
      replicas: 2
```
 
#### Adapter le code Flask (fichier `main.py`)
 
```python
import redis
 
redis_db = redis.Redis(host='redis', port=6379, db=0)
 
# Exemple pour l'endpoint /api/misc/heavy
@app.route('/api/misc/heavy')
def heavy():
    name = request.args.get('name', 'default')
    
    # Vérifier si la réponse est en cache
    cached = redis_db.get(name)
    if cached:
        return cached.decode('utf-8')
    
    # Sinon, calculer et mettre en cache 60 secondes
    result = heavy_computation(name)
    redis_db.setex(name, 60, result)
    return result
```
 
#### Installer la dépendance Python
 
Ajouter dans le `requirements.txt` de l'API :
 
```
redis
```
 
#### Rebuilder et redéployer
 
```bash
docker build -t <username>/woody-api:2.0 ./api
docker push <username>/woody-api:2.0
docker service update --image=<username>/woody-api:2.0 woodytoys_api
```
 
#### Relancer la campagne de mesures
 
Comparer les temps **avant** et **après** le cache, notamment pour :
- `/api/misc/heavy` (première requête vs. suivantes)
- `/api/products/last` (requête SQL coûteuse)
---
 
## Conclusion : Architecture finale
 
```
┌─────────────────────────────────────────────────────────────────┐
│                    ARCHITECTURE FINALE                           │
│                                                                 │
│  DNS Round Robin ──► VPS1 / VPS2 / VPS3                        │
│                           │                                     │
│                    Docker Swarm Cluster                         │
│                           │                                     │
│              ┌────────────┴────────────┐                        │
│              ▼                         ▼                        │
│      ┌──────────────┐         ┌──────────────┐                  │
│      │  Reverse     │         │  Reverse     │  (réplicas)      │
│      │  Proxy       │         │  Proxy       │                  │
│      └──────┬───────┘         └──────┬───────┘                  │
│             │                        │                          │
│    ┌────────┴────────┐    ┌──────────┴────────┐                 │
│    ▼                 ▼    ▼                   ▼                 │
│ ┌───────┐        ┌───────┐ ┌───────┐      ┌───────┐            │
│ │ Front │        │ Front │ │  API  │      │  API  │ (réplicas) │
│ └───────┘        └───────┘ └───┬───┘      └───┬───┘            │
│                                │              │                 │
│                           ┌────┴──────────────┘                 │
│                           ▼                                     │
│                    ┌─────────────┐   ┌─────────────┐           │
│                    │    MySQL    │   │    Redis    │           │
│                    │    (DB)     │   │   (Cache)   │           │
│                    └─────────────┘   └─────────────┘           │
└─────────────────────────────────────────────────────────────────┘
```
 
| Problème | Solution appliquée | Impact |
|----------|-------------------|--------|
| Panne d'un container | Réplicas + Swarm auto-restart | HA garantie |
| Panne d'un node | Swarm redistribue les tasks | HA garantie |
| Panne du point d'entrée | Round Robin DNS | HA améliorée |
| Calculs lents | Scaling de l'API | Throughput amélioré |
| Requêtes SQL coûteuses | Cache Redis | Latence réduite |
| Charge simultanée | Réplicas front + API | Scalabilité améliorée |
 
---
 
---
 
# MÉMO : Refaire le TP8 de A à Z sur de nouveaux VPS
 
## Prérequis
 
- 3 VPS Debian/Ubuntu avec Docker installé
- Accès SSH avec clé
- Zone DNS configurée et délégation active
- Compte Docker Hub
---
 
## 1. Préparer les VPS
 
Sur chaque VPS, renommer l'hôte :
 
```bash
# Sur VPS1
sudo hostnamectl set-hostname manager1
 
# Sur VPS2
sudo hostnamectl set-hostname worker1
 
# Sur VPS3
sudo hostnamectl set-hostname worker2
```
 
---
 
## 2. Initialiser le Swarm
 
```bash
# Sur manager1
docker swarm init
 
# Récupérer le token manager
docker swarm join-token manager
 
# Récupérer le token worker
docker swarm join-token worker
```
 
```bash
# Sur worker1 et worker2 : coller la commande fournie, ex :
docker swarm join --token SWMTKN-1-xxxx <IP_manager1>:2377
```
 
```bash
# Vérifier depuis manager1
docker node ls
```
 
---
 
## 3. Cloner et builder l'application
 
```bash
git clone <repo_woodytoys>
cd woodytoys
 
# Adapter le script avec votre username
sed -i 's/xdubruille/<votre-username>/g' build_push.sh
 
# Se connecter et pusher
docker login -u <votre-username>
chmod +x build_push.sh
./build_push.sh
```
 
---
 
## 4. Créer le docker-compose.yml pour Swarm
 
```bash
cat > docker-compose.yml << 'EOF'
version: "3.9"
 
services:
  db:
    image: <username>/woody-db:1.0
    cap_add:
      - SYS_NICE
    environment:
      - MYSQL_DATABASE=woody
      - MYSQL_ROOT_PASSWORD=pass
    deploy:
      replicas: 1
      placement:
        constraints:
          - node.role == manager
 
  redis:
    image: redis:7-alpine
    deploy:
      replicas: 1
 
  api:
    image: <username>/woody-api:1.0
    deploy:
      replicas: 2
 
  front:
    image: <username>/woody-front:1.0
    deploy:
      replicas: 2
 
  reverse:
    image: <username>/woody-reverse:1.0
    ports:
      - "80:8080"
    deploy:
      replicas: 1
EOF
```
 
---
 
## 5. Déployer la stack
 
```bash
docker stack deploy -c docker-compose.yml woodytoys
 
# Vérifier
docker stack ps woodytoys
docker stack services woodytoys
```
 
---
 
## 6. Configurer le Round Robin DNS
 
Dans votre zone DNS, ajouter :
 
```
www   IN A  <IP_VPS1>
www   IN A  <IP_VPS2>
www   IN A  <IP_VPS3>
```
 
Vérifier :
 
```bash
dig www.<votre_domaine>
```
 
---
 
## 7. Campagne de mesures
 
```bash
# Requêtes séquentielles
for i in {1..10}; do
  curl -X GET -o /dev/null -s \
    -w "Temps $i: %{time_total}s\n" \
    http://<hostname>/api/misc/heavy?name=test
done
 
# Requêtes simultanées
for i in {1..10}; do
  curl -X GET -o /dev/null -s \
    -w "Temps $i: %{time_total}s\n" \
    http://<hostname>/api/misc/heavy?name=test &
done
wait
```
 
---
 
## 8. Scaler les services
 
```bash
docker service scale woodytoys_api=3
docker service scale woodytoys_front=3
```
 
---
 
## 9. Commandes utiles de dépannage
 
```bash
# État du cluster
docker node ls
docker stack ps woodytoys
 
# Logs d'un service
docker service logs woodytoys_api
 
# Inspecter un service
docker service inspect woodytoys_api --pretty
 
# Mettre à jour une image
docker service update --image=<username>/woody-api:2.0 woodytoys_api
 
# Supprimer la stack
docker stack rm woodytoys
 
# Stopper/démarrer Docker sur un node (simulation de panne)
sudo systemctl stop docker
sudo systemctl start docker
 
# Quitter le Swarm (depuis un worker)
docker swarm leave
 
# Quitter le Swarm (depuis un manager, forcer)
docker swarm leave --force
```
 
---
 
## 10. Tests rapides de validation
 
| Test | Commande | Résultat attendu |
|------|----------|-----------------|
| API accessible | `curl http://<hostname>/api/misc/time` | Retourne l'heure en JSON |
| Front accessible | `curl http://<hostname>/` | HTML de la page |
| Calcul lourd | `curl http://<hostname>/api/misc/heavy?name=test` | Réponse (lente sans cache) |
| Ajout produit | `curl -X POST http://<hostname>/api/products/ -H "Content-Type: application/json" -d '{"name":"test"}'` | Confirmation d'ajout |
| Round Robin DNS | `dig www.<domaine>` | 3 IPs retournées |
| Swarm healthy | `docker node ls` | Tous les nodes `Ready` |
