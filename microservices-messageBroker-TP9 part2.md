# TP9 : Microservices et Message Broker
 
> **Objectif** : Découper l'application WoodyToys en microservices, mettre en place une communication asynchrone via RabbitMQ, et protéger l'API contre les abus.
>
> **Prérequis** : TP8 terminé — Docker Swarm opérationnel, stack WoodyToys déployée, cache Redis en place.
 
---
 
## Vue d'ensemble
 
```
[Étape 1]  Microservices — découper l'API par fonctionnalité
[Étape 2]  Communication asynchrone — Message Broker RabbitMQ
[Étape 3]  API Gateway — rate limiting avec Nginx
```
 
### Les trois piliers de la scalabilité
 
| Concept | Description |
|---------|-------------|
| **Microservices** | Chaque fonctionnalité est un service indépendant, scalable individuellement |
| **Communication asynchrone** | L'émetteur dépose un message et continue sans attendre la réponse |
| **API Gateway** | Point d'entrée unique qui gère le routage, la sécurité et le rate limiting |
 
---
 
## Étape 1 : Microservices
 
### 1.1. Concept
 
Jusqu'ici, l'API Flask était un seul bloc. Si une route était lente, toutes les requêtes en pâtissaient. L'architecture microservices découpe l'application par fonctionnalité :
 
```
AVANT (monolithe)                    APRÈS (microservices)
┌─────────────────────┐              ┌──────────────────┐
│      API Flask      │              │  api-misc        │  ← /api/misc/*
│  /api/misc/*        │              └──────────────────┘
│  /api/products/*    │   ────►      ┌──────────────────┐
│  /api/orders/*      │              │  api-products    │  ← /api/products/*
└─────────────────────┘              └──────────────────┘
                                     ┌──────────────────┐
                                     │  api-orders      │  ← /api/orders/*
                                     └──────────────────┘
```
 
**Avantage** : on peut scaler uniquement `api-orders` si les commandes explosent, sans toucher aux autres services.
 
### 1.2. Routes de l'application WoodyToys
 
| Endpoint | Fonctionnalité | Microservice dédié |
|----------|---------------|-------------------|
| `/api/misc/time` | Retourne l'heure | `api-misc` |
| `/api/misc/heavy` | Calcul lourd | `api-misc` |
| `/api/products/` | Ajouter un produit | `api-products` |
| `/api/products/last` | Dernier produit (lent) | `api-products` |
| `/api/orders/do` | Passer une commande (très lent) | `api-orders` |
| `/api/orders` | Vérifier une commande | `api-orders` |
 
### 1.3. Modifier docker-compose.yml
 
Remplacer le service `api` unique par trois microservices :
 
```yaml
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
 
  rabbitmq:
    image: rabbitmq:3-management
    ports:
      - "15672:15672"   # Interface web RabbitMQ (optionnel, pour debug)
    deploy:
      replicas: 1
 
  # Microservice : calculs divers
  api-misc:
    image: <username>/woody-api:1.0
    deploy:
      replicas: 3        # Le calcul lourd est très sollicité → plus de réplicas
 
  # Microservice : gestion des produits
  api-products:
    image: <username>/woody-api:1.0
    deploy:
      replicas: 2
 
  # Microservice : gestion des commandes
  api-orders:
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
```
 
### 1.4. Configurer le Reverse Proxy Nginx
 
Éditer la configuration Nginx du service `reverse` pour router chaque endpoint vers le bon microservice :
 
```nginx
server {
    listen 8080;
    server_name _;
 
    # Fichiers statiques → front-end
    location / {
        proxy_pass http://front:80;
        proxy_set_header Host $host;
    }
 
    # Routes /api/misc/* → microservice misc
    location /api/misc {
        proxy_pass http://api-misc:5000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
 
    # Routes /api/products/* → microservice products
    location /api/products {
        proxy_pass http://api-products:5000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
 
    # Routes /api/orders/* → microservice orders
    location /api/orders {
        proxy_pass http://api-orders:5000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```
 
> **Note** : Docker Swarm gère le load balancing entre les réplicas d'un même service automatiquement. Nginx n'a qu'à pointer vers le nom du service.
 
### 1.5. Rebuilder et redéployer
 
```bash
# Rebuilder l'image reverse proxy avec la nouvelle config Nginx
docker build -t <username>/woody-reverse:2.0 ./reverse-proxy
docker push <username>/woody-reverse:2.0
 
# Mettre à jour la stack
docker stack deploy -c docker-compose.yml woodytoys
 
# Vérifier
docker stack services woodytoys
docker stack ps woodytoys
```
 
### 1.6. Vérifier l'indépendance des microservices
 
Tester que les endpoints sont bien isolés — si `api-misc` est surchargé, `api-orders` doit rester réactif :
 
```bash
# Saturer api-misc avec des requêtes simultanées
for i in {1..20}; do
  curl -s -o /dev/null http://<hostname>/api/misc/heavy?name=test &
done
 
# Pendant ce temps, tester api-orders (doit répondre normalement)
curl -s -w "Temps orders: %{time_total}s\n" http://<hostname>/api/orders
```
 
---
 
## Étape 2 : Communication Asynchrone avec RabbitMQ
 
### 2.1. Concept
 
Sans communication asynchrone :
 
```
Utilisateur → API → Traitement lent (5s) → Réponse
(l'utilisateur attend 5 secondes)
```
 
Avec RabbitMQ :
 
```
Utilisateur → API → Dépôt message dans la file → Réponse immédiate (50ms)
                              │
                              ▼
                    Consommateur traite en arrière-plan (5s)
```
 
### 2.2. Architecture RabbitMQ
 
```
┌──────────────┐     message      ┌────────────┐     message      ┌──────────────────┐
│   API Flask  │ ──────────────►  │  RabbitMQ  │ ──────────────►  │   Consommateur   │
│  (producteur)│                  │  (broker)  │                  │   (worker Python) │
└──────────────┘                  └────────────┘                  └──────────────────┘
       │                                                                    │
       │ réponse immédiate                                          traitement lent
       ▼                                                            (en arrière-plan)
┌──────────────┐
│  Utilisateur │
└──────────────┘
```
 
### 2.3. Identifier les endpoints à déclencher de façon asynchrone
 
D'après le code de l'application :
 
| Endpoint | Durée | Candidat asynchrone ? |
|----------|-------|----------------------|
| `/api/misc/time` | Rapide | ❌ Non |
| `/api/misc/heavy` | Lent (calcul) | ✅ Oui |
| `/api/products/last` | Lent (SQL) | ✅ Oui |
| `/api/orders/do` | Très lent (paiement) | ✅ **Prioritaire** |
| `/api/orders` | Rapide | ❌ Non |
 
### 2.4. Ajouter RabbitMQ dans docker-compose.yml
 
```yaml
  rabbitmq:
    image: rabbitmq:3-management
    environment:
      - RABBITMQ_DEFAULT_USER=admin
      - RABBITMQ_DEFAULT_PASS=admin
    ports:
      - "15672:15672"   # Interface web de gestion
    deploy:
      replicas: 1
```
 
Accéder à l'interface web RabbitMQ : `http://<hostname>:15672` (login : admin/admin)
 
### 2.5. Modifier le code producteur (main.py)
 
Installer la librairie Python dans l'image API :
 
```
# requirements.txt
flask
mysql-connector-python
redis
pika          # ← librairie RabbitMQ pour Python
```
 
Modifier le endpoint `/api/orders/do` pour envoyer un message au lieu d'appeler la fonction lente :
 
```python
import pika
import json
 
def send_to_queue(queue_name, message):
    """Envoie un message dans une file RabbitMQ."""
    connection = pika.BlockingConnection(
        pika.ConnectionParameters(host='rabbitmq')
    )
    channel = connection.channel()
    channel.queue_declare(queue=queue_name, durable=True)
    channel.basic_publish(
        exchange='',
        routing_key=queue_name,
        body=json.dumps(message),
        properties=pika.BasicProperties(delivery_mode=2)  # message persistant
    )
    connection.close()
 
# Endpoint orders/do — version asynchrone
@app.route('/api/orders/do', methods=['POST'])
def do_order():
    data = request.json
    # Au lieu d'appeler la fonction lente directement :
    # result = process_payment(data)   ← AVANT (bloquant)
    
    # On envoie un message dans la file et on répond immédiatement
    send_to_queue('orders', data)
    return jsonify({"status": "accepted", "message": "Commande en cours de traitement"}), 202
```
 
### 2.6. Créer le consommateur (worker)
 
Créer un fichier `consumer.py` dans un nouveau dossier `worker/` :
 
```python
import pika
import json
import time
import sys
 
# Import de la logique métier depuis l'API
sys.path.append('/app')
from woody import process_payment   # adapter selon le vrai nom de la fonction
 
def callback(ch, method, properties, body):
    """Fonction appelée à la réception d'un message."""
    print(f" [x] Message reçu : {body}")
    data = json.loads(body)
    
    # Traitement lent effectué ici, en arrière-plan
    result = process_payment(data)
    print(f" [✓] Traitement terminé : {result}")
    
    # Accusé de réception : retire le message de la file
    ch.basic_ack(delivery_tag=method.delivery_tag)
 
def main():
    connection = pika.BlockingConnection(
        pika.ConnectionParameters(host='rabbitmq')
    )
    channel = connection.channel()
    channel.queue_declare(queue='orders', durable=True)
    
    # Ne pas prendre plus d'un message à la fois
    channel.basic_qos(prefetch_count=1)
    channel.basic_consume(queue='orders', on_message_callback=callback)
    
    print(' [*] En attente de messages. Ctrl+C pour quitter.')
    channel.start_consuming()
 
if __name__ == '__main__':
    main()
```
 
Créer le `Dockerfile` du worker :
 
```dockerfile
FROM python:3.11-slim
WORKDIR /app
COPY ./api/woody.py .
COPY ./worker/consumer.py .
COPY ./worker/requirements.txt .
RUN pip install -r requirements.txt
CMD ["python", "consumer.py"]
```
 
`requirements.txt` du worker :
 
```
pika
mysql-connector-python
```
 
### 2.7. Ajouter le worker dans docker-compose.yml
 
```yaml
  worker-orders:
    image: <username>/woody-worker:1.0
    depends_on:
      - rabbitmq
    deploy:
      replicas: 3    # Scaler le worker indépendamment pour absorber les pics
```
 
### 2.8. Builder et déployer
 
```bash
# Builder le worker
docker build -t <username>/woody-worker:1.0 ./worker
docker push <username>/woody-worker:1.0
 
# Builder la nouvelle API (avec pika)
docker build -t <username>/woody-api:2.0 ./api
docker push <username>/woody-api:2.0
 
# Redéployer
docker stack deploy -c docker-compose.yml woodytoys
```
 
### 2.9. Valider le fonctionnement
 
```bash
# Tester le endpoint orders/do — doit répondre en < 100ms
curl -X POST \
  -H "Content-Type: application/json" \
  -d '{"product_id": 1}' \
  -w "\nTemps: %{time_total}s\n" \
  http://<hostname>/api/orders/do
 
# Résultat attendu :
# {"status": "accepted", "message": "Commande en cours de traitement"}
# Temps: 0.05s   ← beaucoup plus rapide qu'avant !
```
 
Vérifier dans l'interface RabbitMQ (`http://<hostname>:15672`) que les messages passent bien dans la file.
 
### 2.10. Test de montée en charge
 
```bash
# 20 commandes simultanées — la file absorbe le pic
for i in {1..20}; do
  curl -X POST \
    -H "Content-Type: application/json" \
    -d "{\"product_id\": $i}" \
    -s -w "Temps $i: %{time_total}s\n" \
    http://<hostname>/api/orders/do &
done
wait
```
 
Toutes les réponses doivent être quasi-immédiates. Le traitement se fait en arrière-plan par les workers.
 
---
 
## Étape 3 : API Gateway — Rate Limiting
 
### 3.1. Concept
 
Le rate limiting protège l'API contre :
- Les attaques par déni de service (DoS)
- Les scripts abusifs
- Les clients défectueux qui bouclent
**Principe** : limiter le nombre de requêtes par IP par unité de temps.
 
### 3.2. Configurer le rate limiting dans Nginx
 
Modifier la configuration du reverse proxy :
 
```nginx
# Définir une zone de rate limiting (à mettre HORS du bloc server)
# "api_limit" = nom de la zone
# $binary_remote_addr = clé = adresse IP du client
# zone=api_limit:10m = 10 MB de mémoire pour stocker les IPs
# rate=10r/m = 10 requêtes par minute maximum
limit_req_zone $binary_remote_addr zone=api_limit:10m rate=10r/m;
 
server {
    listen 8080;
    server_name _;
 
    # Fichiers statiques — pas de rate limiting
    location / {
        proxy_pass http://front:80;
        proxy_set_header Host $host;
    }
 
    # API — avec rate limiting
    location /api/ {
        # Appliquer la limitation
        # burst=5 : autoriser un pic de 5 requêtes supplémentaires
        # nodelay : ne pas mettre en file d'attente, rejeter immédiatement
        limit_req zone=api_limit burst=5 nodelay;
 
        # Réponse HTTP 429 si la limite est dépassée
        limit_req_status 429;
 
        proxy_pass http://api-misc:5000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
 
    location /api/misc {
        limit_req zone=api_limit burst=5 nodelay;
        limit_req_status 429;
        proxy_pass http://api-misc:5000;
        proxy_set_header Host $host;
    }
 
    location /api/products {
        limit_req zone=api_limit burst=5 nodelay;
        limit_req_status 429;
        proxy_pass http://api-products:5000;
        proxy_set_header Host $host;
    }
 
    location /api/orders {
        limit_req zone=api_limit burst=5 nodelay;
        limit_req_status 429;
        proxy_pass http://api-orders:5000;
        proxy_set_header Host $host;
    }
}
```
 
### 3.3. Rebuilder et redéployer le reverse proxy
 
```bash
docker build -t <username>/woody-reverse:3.0 ./reverse-proxy
docker push <username>/woody-reverse:3.0
docker service update --image=<username>/woody-reverse:3.0 woodytoys_reverse
```
 
### 3.4. Prouver le bon fonctionnement
 
Envoyer 20 requêtes rapides depuis la même IP — les premières passent, les suivantes doivent recevoir un `429` :
 
```bash
for i in {1..20}; do
  STATUS=$(curl -s -o /dev/null -w "%{http_code}" http://<hostname>/api/misc/time)
  echo "Requête $i : HTTP $STATUS"
done
```
 
Résultat attendu :
 
```
Requête 1  : HTTP 200
Requête 2  : HTTP 200
...
Requête 6  : HTTP 200   ← burst de 5 autorisé
Requête 7  : HTTP 429   ← rate limit atteint
Requête 8  : HTTP 429
...
```
 
Vérifier les logs Nginx pour confirmer :
 
```bash
docker service logs woodytoys_reverse
# Chercher les lignes "limiting requests"
```
 
---
 
## Conclusion : Architecture finale
 
```
┌─────────────────────────────────────────────────────────────────────┐
│                       ARCHITECTURE FINALE TP9                        │
│                                                                     │
│  DNS Round Robin ──► VPS1 / VPS2 / VPS3                            │
│                            │                                        │
│                     Nginx (Rate Limiting)                           │
│                            │                                        │
│          ┌─────────────────┼─────────────────┐                      │
│          ▼                 ▼                 ▼                      │
│   ┌────────────┐   ┌────────────┐   ┌────────────┐                  │
│   │ api-misc   │   │api-products│   │ api-orders │  microservices   │
│   │ (3 répl.)  │   │ (2 répl.)  │   │ (2 répl.)  │                  │
│   └────────────┘   └─────┬──────┘   └─────┬──────┘                  │
│                          │                │                         │
│                          ▼                ▼                         │
│                   ┌─────────────────────────┐                       │
│                   │        RabbitMQ         │  ← file d'attente     │
│                   └────────────┬────────────┘                       │
│                                │                                    │
│                   ┌────────────▼────────────┐                       │
│                   │   Workers (3 répl.)     │  ← traitement async   │
│                   └────────────┬────────────┘                       │
│                                │                                    │
│          ┌─────────────────────┼───────────────┐                    │
│          ▼                     ▼               ▼                    │
│   ┌────────────┐        ┌────────────┐  ┌────────────┐             │
│   │   MySQL    │        │   Redis    │  │   Front    │             │
│   │   (DB)     │        │  (Cache)   │  │ (2 répl.)  │             │
│   └────────────┘        └────────────┘  └────────────┘             │
└─────────────────────────────────────────────────────────────────────┘
```
 
| Problème | Solution | Impact |
|----------|----------|--------|
| Un endpoint lent pénalise tout | Microservices isolés | Isolation des pannes |
| Traitement lent bloque l'utilisateur | RabbitMQ asynchrone | Réponse immédiate |
| Pics de charge noient le système | File d'attente RabbitMQ | Absorption des pics |
| Abus / DoS | Rate limiting Nginx | Protection API |
| Scaling inutilement global | Scaling par microservice | Économie de ressources |
 
---
 
---
 
# MÉMO : Refaire le TP9 de A à Z
 
## Prérequis
 
- TP8 terminé : Docker Swarm opérationnel, stack WoodyToys déployée
- Images WoodyToys disponibles sur Docker Hub
---
 
## 1. Microservices — Modifier docker-compose.yml
 
Remplacer le service `api` unique par :
 
```yaml
  api-misc:
    image: <username>/woody-api:1.0
    deploy:
      replicas: 3
 
  api-products:
    image: <username>/woody-api:1.0
    deploy:
      replicas: 2
 
  api-orders:
    image: <username>/woody-api:1.0
    deploy:
      replicas: 2
```
 
---
 
## 2. Microservices — Modifier la config Nginx
 
Dans le fichier de config du reverse proxy :
 
```nginx
location /api/misc {
    proxy_pass http://api-misc:5000;
    proxy_set_header Host $host;
}
 
location /api/products {
    proxy_pass http://api-products:5000;
    proxy_set_header Host $host;
}
 
location /api/orders {
    proxy_pass http://api-orders:5000;
    proxy_set_header Host $host;
}
 
location / {
    proxy_pass http://front:80;
    proxy_set_header Host $host;
}
```
 
Rebuilder et pusher :
 
```bash
docker build -t <username>/woody-reverse:2.0 ./reverse-proxy
docker push <username>/woody-reverse:2.0
docker stack deploy -c docker-compose.yml woodytoys
```
 
---
 
## 3. RabbitMQ — Ajouter dans docker-compose.yml
 
```yaml
  rabbitmq:
    image: rabbitmq:3-management
    environment:
      - RABBITMQ_DEFAULT_USER=admin
      - RABBITMQ_DEFAULT_PASS=admin
    ports:
      - "15672:15672"
    deploy:
      replicas: 1
 
  worker-orders:
    image: <username>/woody-worker:1.0
    deploy:
      replicas: 3
```
 
---
 
## 4. RabbitMQ — Créer le worker
 
```bash
mkdir worker
```
 
`worker/consumer.py` :
 
```python
import pika, json, sys
sys.path.append('/app')
from woody import process_payment
 
def callback(ch, method, properties, body):
    data = json.loads(body)
    process_payment(data)
    ch.basic_ack(delivery_tag=method.delivery_tag)
 
connection = pika.BlockingConnection(pika.ConnectionParameters(host='rabbitmq'))
channel = connection.channel()
channel.queue_declare(queue='orders', durable=True)
channel.basic_qos(prefetch_count=1)
channel.basic_consume(queue='orders', on_message_callback=callback)
channel.start_consuming()
```
 
`worker/Dockerfile` :
 
```dockerfile
FROM python:3.11-slim
WORKDIR /app
COPY ./api/woody.py .
COPY ./worker/consumer.py .
RUN pip install pika mysql-connector-python
CMD ["python", "consumer.py"]
```
 
Builder et pusher :
 
```bash
docker build -t <username>/woody-worker:1.0 -f worker/Dockerfile .
docker push <username>/woody-worker:1.0
```
 
---
 
## 5. RabbitMQ — Modifier le code producteur (main.py)
 
Ajouter `pika` dans `requirements.txt` de l'API, puis modifier le endpoint `/api/orders/do` :
 
```python
import pika, json
 
def send_to_queue(queue_name, message):
    connection = pika.BlockingConnection(pika.ConnectionParameters(host='rabbitmq'))
    channel = connection.channel()
    channel.queue_declare(queue=queue_name, durable=True)
    channel.basic_publish(exchange='', routing_key=queue_name, body=json.dumps(message),
        properties=pika.BasicProperties(delivery_mode=2))
    connection.close()
 
@app.route('/api/orders/do', methods=['POST'])
def do_order():
    send_to_queue('orders', request.json)
    return jsonify({"status": "accepted"}), 202
```
 
Rebuilder et pusher l'API :
 
```bash
docker build -t <username>/woody-api:2.0 ./api
docker push <username>/woody-api:2.0
docker stack deploy -c docker-compose.yml woodytoys
```
 
---
 
## 6. Rate Limiting — Modifier la config Nginx
 
Ajouter en dehors du bloc `server` :
 
```nginx
limit_req_zone $binary_remote_addr zone=api_limit:10m rate=10r/m;
```
 
Ajouter dans chaque `location /api/` :
 
```nginx
limit_req zone=api_limit burst=5 nodelay;
limit_req_status 429;
```
 
Rebuilder et pusher :
 
```bash
docker build -t <username>/woody-reverse:3.0 ./reverse-proxy
docker push <username>/woody-reverse:3.0
docker service update --image=<username>/woody-reverse:3.0 woodytoys_reverse
```
 
---
 
## 7. Tests de validation
 
```bash
# Test microservices isolés
curl -w "Temps: %{time_total}s\n" http://<hostname>/api/misc/time
curl -w "Temps: %{time_total}s\n" http://<hostname>/api/orders
 
# Test async RabbitMQ (doit répondre en < 100ms)
curl -X POST -H "Content-Type: application/json" \
  -d '{"product_id":1}' \
  -w "\nTemps: %{time_total}s\n" \
  http://<hostname>/api/orders/do
 
# Test rate limiting (requêtes 7+ doivent donner HTTP 429)
for i in {1..15}; do
  STATUS=$(curl -s -o /dev/null -w "%{http_code}" http://<hostname>/api/misc/time)
  echo "Requête $i : HTTP $STATUS"
done
 
# Test montée en charge async
for i in {1..20}; do
  curl -X POST -H "Content-Type: application/json" \
    -d "{\"product_id\": $i}" \
    -s -w "Temps $i: %{time_total}s\n" \
    http://<hostname>/api/orders/do &
done
wait
```
 
---
 
## 8. Commandes utiles
 
```bash
# État de la stack
docker stack services woodytoys
docker stack ps woodytoys
 
# Logs d'un service
docker service logs woodytoys_worker-orders
docker service logs woodytoys_reverse
 
# Interface web RabbitMQ
# http://<hostname>:15672  (admin/admin)
 
# Scaler un microservice
docker service scale woodytoys_api-misc=5
 
# Mettre à jour une image
docker service update --image=<username>/woody-api:2.0 woodytoys_api-misc
docker service update --image=<username>/woody-api:2.0 woodytoys_api-products
docker service update --image=<username>/woody-api:2.0 woodytoys_api-orders
 
# Redéployer toute la stack
docker stack deploy -c docker-compose.yml woodytoys
```
