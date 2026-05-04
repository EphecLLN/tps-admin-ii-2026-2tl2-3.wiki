# TP8 : Haute disponibilité et optimisation des performances
 
---
 
## 1. Explication & Réponses aux questions
 
### 1.1 Docker Swarm
 
#### Qu'est-ce que Docker Swarm ?
 
Docker Swarm est l'outil d'orchestration natif de Docker. Il permet de gérer un cluster de machines (nodes) qui exécutent des containers Docker de manière coordonnée. Il remplace la gestion manuelle des containers en assurant automatiquement :
- Le redémarrage des containers en cas de panne
- La répartition de la charge entre les nodes
- Les mises à jour sans interruption de service (rolling updates)
#### Terminologie
 
| Terme | Description |
|---|---|
| **Host** | Une machine individuelle exécutant Docker |
| **Node** | Un host participant au Swarm |
| **Manager** | Node qui gère le cluster (planification, gestion des services) |
| **Worker** | Node qui exécute les tâches |
| **Task** | L'exécution d'un container sur un node |
| **Service** | Application déployée sous forme d'une ou plusieurs tasks identiques |
| **Stack** | Groupe de plusieurs services constituant une application complète |
 
#### Comment changer le type d'un node ?
 
```bash
docker node promote <node_id>   # Passe un worker en manager
docker node demote <node_id>    # Passe un manager en worker
```
 
#### Commandes docker node utiles
 
```bash
docker node ls                    # Lister tous les nodes
docker node inspect <node_id>     # Détails d'un node
docker node promote <node_id>     # Promouvoir en manager
docker node demote <node_id>      # Rétrograder en worker
docker node rm <node_id>          # Supprimer un node
docker node update <node_id>      # Modifier les paramètres d'un node
```
 
---
 
### 1.2 Comportement du Swarm face aux pannes
 
#### Que se passe-t-il si on stoppe un node ?
 
Docker Swarm détecte la panne et redistribue automatiquement les tasks du node tombé sur les autres nodes disponibles. Le service reste accessible sans interruption (si des replicas existent sur d'autres nodes).
 
#### Que se passe-t-il si on scale à 1 replica et qu'on stoppe ce node ?
 
Le service devient temporairement indisponible. Docker Swarm tente de relancer le container sur un autre node disponible. C'est pourquoi il est recommandé d'avoir **au minimum 2 replicas** pour tout service critique.
 
---
 
### 1.3 Technologies derrière chaque service WoodyToys
 
| Service | Technologie | Rôle |
|---|---|---|
| **reverse** | Nginx | Reverse proxy, reçoit toutes les requêtes et les redirige |
| **front** | Nginx | Serveur de fichiers statiques (HTML, CSS, JS, images) |
| **api** | Python Flask | Backend API REST |
| **db** | MySQL | Base de données relationnelle |
 
#### Flux de données
 
```
Client ──HTTP──► Nginx (reverse proxy)
                    ├──HTTP──► Nginx (front) ──► fichiers statiques
                    └──HTTP──► Flask (api) ──MySQL──► MySQL (db)
```
 
---
 
### 1.4 Analyse des performances — Bottlenecks identifiés
 
| Endpoint | Problème | Cause |
|---|---|---|
| `/api/misc/heavy` | ~5 secondes | `sleep(5)` artificiel dans `woody.py` |
| `/api/products/last` | ~15 secondes | `sleep(15)` dans la requête SQL + verrou de table |
| `/api/orders/do` | ~5 secondes | `make_heavy_validation()` bloquante |
| Chargement page | Lent | `limit_rate 300k` sur le front + image 5Mo |
 
#### Pourquoi le serveur Flask est-il si limité ?
 
Dans `woody.py`, le serveur est lancé avec `threaded=False` :
```python
run_simple(host, port, app, use_reloader=True, threaded=False)
```
Cela signifie qu'il ne peut traiter **qu'une seule requête à la fois**. Les requêtes suivantes sont mises en attente.
 
---
 
### 1.5 Augmentation du nombre de replicas
 
#### Est-ce que l'augmentation des replicas résout les problèmes ?
 
**Oui, partiellement.** En ajoutant des replicas de l'API (ex: 3 replicas), le load balancer de Swarm distribue les requêtes entre les replicas. Ainsi, si un replica est occupé avec une requête lente, les autres peuvent traiter les nouvelles requêtes.
 
- **Avant** (1 replica) : 10 requêtes simultanées vers `/api/misc/heavy` → toutes attendent en file → temps total ~50s
- **Après** (3 replicas) : les requêtes sont distribuées → temps réduit d'environ 3x
**Nuance critique** : les limitations artificielles (threaded=False, sleep) ne sont pas représentatives de la réalité. En production, Flask avec Gunicorn et plusieurs workers serait la vraie solution, pas juste multiplier les replicas.
 
#### Autres améliorations Docker Swarm
 
- **Healthchecks** : permet à Swarm de détecter qu'un container est "vivant mais non fonctionnel" et de le redémarrer
- **Placement constraints** : forcer la DB sur un node spécifique avec un disque rapide, éviter de la déplacer entre nodes
---
 
### 1.6 Cache Redis (Cache Aside)
 
#### Quelles fonctionnalités améliorer avec un cache ?
 
- `/api/misc/heavy` : le résultat du calcul lourd peut être mis en cache (même paramètre = même résultat)
- `/api/products/last` : la requête SQL lente peut être mise en cache pendant 30 secondes
#### Stratégie Cache Aside
 
```
1. L'API reçoit une requête
2. Elle vérifie si la réponse est dans Redis
3. Si oui (cache hit) → retourne immédiatement la valeur cachée
4. Si non (cache miss) → calcule/interroge la DB, stocke le résultat dans Redis avec TTL, retourne la réponse
```
 
#### Est-ce que la cache améliore les performances ?
 
**Oui, considérablement pour les requêtes répétées :**
 
| Endpoint | Sans cache | Avec cache (2ème appel) |
|---|---|---|
| `/api/misc/heavy` | ~5 secondes | ~0ms |
| `/api/products/last` | ~15 secondes | ~0ms |
 
**Limitation** : la cache n'aide pas pour la **première** requête (cache miss). Elle est efficace surtout pour les données fréquemment demandées et peu changeantes.
 
---
 
### 1.7 Robustesse grâce à Docker Swarm + DNS Round Robin
 
#### Récapitulatif des protections mises en place
 
| Type de panne | Solution | Résultat |
|---|---|---|
| Container qui plante | Docker Swarm relance automatiquement | Service continu |
| Node qui tombe | Swarm redistribue les tasks sur les autres nodes | Service continu |
| Point d'entrée indisponible | DNS Round Robin avec plusieurs IPs | Réduction du risque |
 
#### Limites du DNS Round Robin
 
- Le basculement n'est pas instantané (dépend du TTL DNS)
- Les caches DNS peuvent retarder la propagation
- Ne garantit pas une haute disponibilité parfaite
---
 
## 2. Mémo — Commandes étape par étape
 
### Étape 1 — Initialiser Docker Swarm
 
```bash
# Sur le VPS principal (manager)
docker swarm init
 
# Récupérer le token pour ajouter d'autres managers (optionnel)
docker swarm join-token manager
 
# Vérifier que le Swarm est actif
docker info | grep -A 5 "Swarm"
 
# Lister les nodes
docker node ls
```
 
---
 
### Étape 2 — Test basique avec un service Nginx statique
 
```bash
# Créer une page HTML de test
mkdir ~/swarm-test && cd ~/swarm-test
echo "<h1>Hello from Swarm!</h1>" > index.html
 
# Créer le Dockerfile
cat > Dockerfile << 'EOF'
FROM nginx:1.25.4
COPY ./index.html /usr/share/nginx/html/
EOF
 
# Builder l'image
docker build -t superzdf/woody-test:1.0 .
 
# Se connecter à Docker Hub
docker login -u superzdf
 
# Pusher l'image
docker push superzdf/woody-test:1.0
 
# Créer un service avec 2 replicas
docker service create --name web -p 8080:80 --replicas 2 superzdf/woody-test:1.0
 
# Vérifier le service
docker service ls
docker service inspect web --pretty
docker service ps web
```
 
---
 
### Étape 3 — Cloner le repo WoodyToys
 
```bash
mkdir -p ~/swarm && cd ~/swarm
git clone https://github.com/xdubruille/woodytoys.git
cd woodytoys/services
```
 
---
 
### Étape 4 — Builder et pusher les images WoodyToys
 
```bash
cd ~/swarm/woodytoys/services
 
# Se connecter à Docker Hub
docker login -u superzdf
 
# Builder chaque image
docker build -t superzdf/woody-db:1.0 ./database
docker build -t superzdf/woody-api:1.0 ./api
docker build -t superzdf/woody-front:1.0 ./front
docker build -t superzdf/woody-reverse:1.0 ./reverse-proxy
 
# Pusher toutes les images
docker push superzdf/woody-db:1.0
docker push superzdf/woody-api:1.0
docker push superzdf/woody-front:1.0
docker push superzdf/woody-reverse:1.0
```
 
---
 
### Étape 5 — Créer le docker-compose.yml pour Swarm
 
```bash
nano ~/swarm/woodytoys/services/docker-compose.yml
```
 
Contenu :
 
```yaml
version: "3.9"
 
services:
  db:
    image: superzdf/woody-db:1.0
    cap_add:
      - SYS_NICE
    restart: always
    environment:
      - MYSQL_DATABASE=woody
      - MYSQL_ROOT_PASSWORD=pass
    ports:
      - '3306:3306'
    networks:
      - woodytoys_net
 
  api:
    image: superzdf/woody-api:1.0
    restart: always
    networks:
      - woodytoys_net
 
  front:
    image: superzdf/woody-front:1.0
    networks:
      - woodytoys_net
 
  reverse:
    image: superzdf/woody-reverse:1.0
    ports:
      - "8080:8080"
    depends_on:
      - front
      - api
    networks:
      - woodytoys_net
 
networks:
  woodytoys_net:
    driver: overlay
```
 
---
 
### Étape 6 — Déployer la stack sur Swarm
 
```bash
cd ~/swarm/woodytoys/services
docker stack deploy -c docker-compose.yml woodytoys
 
# Vérifier que tout tourne
docker stack services woodytoys
 
# Attendre que tous les services soient à 1/1
# Tester l'accès
curl http://localhost:8080/
```
 
---
 
### Étape 7 — Initialiser la base de données
 
```bash
# Créer la base et les tables
docker exec $(docker ps -q -f name=woodytoys_db) mysql -uroot -ppass -e "CREATE DATABASE IF NOT EXISTS woody;"
 
docker exec $(docker ps -q -f name=woodytoys_db) mysql -uroot -ppass woody -e "
CREATE TABLE IF NOT EXISTS woody.product (
    id int auto_increment primary key,
    name varchar(200) null
);
INSERT INTO woody.product (id, name) VALUES (1, 'Yoyo');
INSERT INTO woody.product (id, name) VALUES (2, 'Joli train');
CREATE TABLE IF NOT EXISTS woody.order (
    order_id VARCHAR(200) NOT NULL,
    status VARCHAR(200) NOT NULL,
    product VARCHAR(200) NOT NULL
);
"
 
docker exec $(docker ps -q -f name=woodytoys_db) mysql -uroot -ppass -e "GRANT ALL PRIVILEGES ON woody.* TO 'root'@'%'; FLUSH PRIVILEGES;"
```
 
---
 
### Étape 8 — Campagne de mesures (avant optimisations)
 
```bash
# Mesure séquentielle de heavy computation
for i in {1..5}; do
  curl -o /dev/null -s -w "Temps $i: %{time_total}s\n" "http://localhost:8080/api/misc/heavy?name=test"
done
 
# Mesure de products/last
for i in {1..3}; do
  curl -o /dev/null -s -w "Temps $i: %{time_total}s\n" "http://localhost:8080/api/products/last"
done
 
# Test de charge simultanée (10 requêtes en parallèle)
for i in {1..10}; do
  curl -o /dev/null -s -w "Req $i: %{time_total}s\n" "http://localhost:8080/api/misc/heavy?name=test" &
done
wait
```
 
---
 
### Étape 9 — Augmenter les replicas
 
```bash
# Scaler l'API à 3 replicas
docker service scale woodytoys_api=3
 
# Vérifier
docker stack services woodytoys
 
# Refaire la campagne de mesures pour comparer
for i in {1..10}; do
  curl -o /dev/null -s -w "Req $i: %{time_total}s\n" "http://localhost:8080/api/misc/heavy?name=test" &
done
wait
```
 
---
 
### Étape 10 — Ajouter Redis et modifier main.py
 
Ajouter Redis au docker-compose.yml :
 
```bash
nano ~/swarm/woodytoys/services/docker-compose.yml
```
 
Ajouter dans la section `services` :
 
```yaml
  redis:
    image: redis:alpine
    networks:
      - woodytoys_net
```
 
Modifier `main.py` pour utiliser le cache :
 
```bash
nano ~/swarm/woodytoys/services/api/main.py
```
 
Ajouter en haut du fichier :
 
```python
import redis
redis_db = redis.Redis(host='redis', port=6379, db=0)
```
 
Modifier la route `/api/misc/heavy` :
 
```python
@app.route('/api/misc/heavy', methods=['GET'])
def get_heavy():
    name = request.args.get('name', 'default')
    cached_response = redis_db.get(name)
    if cached_response:
        return f"{datetime.now()} (DEPUIS CACHE): {cached_response.decode('utf-8')}"
    r = woody.make_some_heavy_computation(name)
    result = f"{datetime.now()}: {r}"
    redis_db.setex(name, 60, str(r))
    return f"Source: CALCUL -> {result}"
```
 
Modifier la route `/api/products/last` :
 
```python
@app.route('/api/products/last', methods=['GET'])
def get_last_product():
    cache_key = "last_product_cache"
    cached_data = redis_db.get(cache_key)
    if cached_data:
        return f'CACHE: {datetime.now()} - {cached_data.decode("utf-8")}'
    last_product = woody.get_last_product()
    redis_db.setex(cache_key, 30, str(last_product))
    return f'db: {datetime.now()} - {last_product}'
```
 
Rebuilder et pusher l'image API :
 
```bash
cd ~/swarm/woodytoys/services/api
docker build -t superzdf/woody-api:1.1 .
docker push superzdf/woody-api:1.1
```
 
Mettre à jour le docker-compose.yml pour utiliser `woody-api:1.1` et redéployer :
 
```bash
cd ~/swarm/woodytoys/services
sed -i 's/woody-api:1.0/woody-api:1.1/' docker-compose.yml
docker stack deploy -c docker-compose.yml woodytoys
docker service update --image superzdf/woody-api:1.1 --force woodytoys_api
```
 
---
 
### Étape 11 — Vérification finale
 
```bash
# Test misc/time
curl "http://localhost:8080/api/misc/time"
 
# Test heavy (1er appel : calcul, 2ème appel : cache)
curl "http://localhost:8080/api/misc/heavy?name=test"
curl "http://localhost:8080/api/misc/heavy?name=test"
 
# Test products/last (1er appel : DB, 2ème appel : cache)
curl "http://localhost:8080/api/products/last"
curl "http://localhost:8080/api/products/last"
 
# Test orders
curl "http://localhost:8080/api/orders/do?order=Yoyo"
 
# Vérifier tous les services
docker stack services woodytoys
```
 
---
 
### Étape 12 — DNS Round Robin (optionnel)
 
Dans ta zone DNS, ajouter plusieurs enregistrements A pour le même nom :
 
```
api    IN    A    <IP_VPS_1>
api    IN    A    <IP_VPS_2>
api    IN    A    <IP_VPS_3>
```
 
Vérifier :
 
```bash
dig api.<ton_domaine>
# Doit retourner plusieurs IPs
```
 
---
 
### Commandes utiles Docker Swarm
 
```bash
# Gérer les services
docker stack services woodytoys          # Lister les services
docker stack ps woodytoys                # Lister toutes les tasks
docker service logs woodytoys_api        # Voir les logs d'un service
docker service scale woodytoys_api=3     # Scaler un service
docker service update --force <service>  # Forcer la mise à jour
 
# Gérer les nodes
docker node ls                           # Lister les nodes
docker node promote <node>               # Promouvoir en manager
docker node demote <node>                # Rétrograder en worker
 
# Arrêter/démarrer Docker sur un node
sudo systemctl stop docker               # Simuler une panne
sudo systemctl start docker              # Relancer Docker
```
