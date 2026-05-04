# TP9 : Microservices et Message Broker
 
---
 
## 1. Explication & Réponses aux questions
 
### 1.1 Microservices
 
#### Qu'est-ce qu'un microservice ?
 
Une architecture en microservices consiste à diviser une application monolithique en plusieurs services indépendants, chacun responsable d'une fonctionnalité précise. Ces services communiquent entre eux via le réseau (HTTP, message broker, etc.).
 
**Avantages :**
- Scalabilité indépendante : on peut scaler uniquement le service qui en a besoin
- Déploiement indépendant : une mise à jour d'un service n'impacte pas les autres
- Isolation des pannes : si un service tombe, les autres continuent de fonctionner
#### Découpe de l'application WoodyToys
 
L'API WoodyToys a été découpée en 3 microservices selon les routes/endpoints :
 
| Microservice | Endpoints | Justification |
|---|---|---|
| `misc-service` | `/api/misc/*` | Calculs divers, pas de DB |
| `products-service` | `/api/products/*` | Gestion des produits, accès DB |
| `orders-service` | `/api/orders/*` | Gestion des commandes, accès DB |
 
#### Quels endpoints pourraient être les plus sollicités ou les plus lents ?
 
- `/api/misc/heavy` : très lent (5 secondes de calcul artificiel)
- `/api/products/last` : lent à cause d'une requête SQL avec `sleep(15)` et verrou de table
- `/api/orders/do` : lent à cause du traitement de paiement (`make_heavy_validation`)
#### Vérification de l'indépendance des services
 
En lançant simultanément `/api/misc/heavy` (5s) et `/api/misc/time`, on observe que `/api/misc/time` répond instantanément sans attendre la fin de `/api/misc/heavy`. Avant les microservices (serveur Flask `threaded=False`), le second appel devait attendre le premier.
 
```bash
curl "http://localhost:8080/api/misc/heavy?name=test" &
curl "http://localhost:8080/api/misc/time"
# Résultat : time répond immédiatement (~0ms) sans attendre heavy (~5s)
```
 
---
 
### 1.2 Communication Asynchrone avec RabbitMQ
 
#### Quel bottleneck améliorer avec un Message Broker ?
 
La route `/api/orders/do` appelle `process_order()` qui elle-même appelle `make_heavy_validation()`, une opération lente de 5 secondes. Le code source contient même le commentaire : *"maybe use a message broker ?"*
 
Sans RabbitMQ, le client attend 5 secondes avant de recevoir une réponse. Avec RabbitMQ :
1. L'API dépose le message dans la file d'attente (~37ms)
2. L'API répond immédiatement au client
3. Un container `consumer` traite la commande en arrière-plan
#### Gain en performance mesuré
 
| Situation | Temps de réponse `/api/orders/do` |
|---|---|
| Sans RabbitMQ | ~5 secondes |
| Avec RabbitMQ | ~0.037 secondes |
 
**L'opération lente est-elle toujours effectuée ?** Oui — le consumer continue de traiter la commande en arrière-plan et la sauvegarde en base de données. On peut vérifier avec `/api/orders/?order_id=<uuid>` qui retourne `Success` après quelques secondes.
 
**Est-ce que le système tient la montée en charge ?** Oui — RabbitMQ agit comme un tampon. En cas de pic de commandes, la file se remplit sans noyer le système. On peut scaler le nombre de consumers indépendamment pour absorber la charge.
 
---
 
### 1.3 API Gateway — Rate Limiting
 
#### Pourquoi limiter le nombre de requêtes ?
 
Sans limitation, un attaquant ou un client défaillant peut envoyer des milliers de requêtes et saturer le service (attaque DoS). Le rate limiting protège l'infrastructure en bloquant les abus.
 
#### Configuration mise en place
 
- Limite : **10 requêtes par minute** par IP
- Burst : **5 requêtes** supplémentaires tolérées en rafale
- Réponse en cas de dépassement : **HTTP 503**
#### Preuve de fonctionnement
 
En envoyant 20 requêtes simultanées :
- Les 15 premières (10 + burst de 5) reçoivent **HTTP 200**
- Les suivantes reçoivent **HTTP 503**
```bash
for i in {1..20}; do
  curl -o /dev/null -s -w "Req $i: %{http_code}\n" "http://localhost:8080/api/misc/time" &
done
wait
# Résultat : 200 200 200 ... 503 503 503 ...
```
 
---
 
## 2. Mémo — Commandes étape par étape
 
> Ce mémo permet de refaire entièrement le TP9 sur un VPS vierge disposant déjà de Docker et de la stack WoodyToys de base (TP8).
 
### Prérequis
- Avoir un compte DockerHub  
- Avoir fait le TP8
---
 
### Étape 1 — Modifier le docker-compose.yml
 
```bash
nano ~/swarm/woodytoys/services/docker-compose.yml
```
 
Contenu complet :
 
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
 
  misc-service:
    image: superzdf/woody-api:1.2
    restart: always
    networks:
      - woodytoys_net
 
  products-service:
    image: superzdf/woody-api:1.2
    restart: always
    networks:
      - woodytoys_net
 
  orders-service:
    image: superzdf/woody-api:1.2
    restart: always
    networks:
      - woodytoys_net
 
  consumer:
    image: superzdf/woody-consumer:1.0
    restart: always
    networks:
      - woodytoys_net
 
  front:
    image: superzdf/woody-front:1.0
    networks:
      - woodytoys_net
 
  reverse:
    image: superzdf/woody-reverse:1.2
    ports:
      - "8080:8080"
    networks:
      - woodytoys_net
 
  redis:
    image: redis:alpine
    networks:
      - woodytoys_net
 
  rabbitmq:
    image: rabbitmq:3-management
    networks:
      - woodytoys_net
    ports:
      - "15672:15672"
 
networks:
  woodytoys_net:
    driver: overlay
```
 
---
 
### Étape 2 — Modifier la config nginx (microservices + rate limiting)
 
```bash
nano ~/swarm/woodytoys/services/reverse-proxy/default.conf
```
 
Contenu :
 
```nginx
limit_req_zone $binary_remote_addr zone=api_limit:10m rate=10r/m;
 
server {
  listen 8080;
 
  location /api/misc {
    limit_req zone=api_limit burst=5 nodelay;
    proxy_pass http://misc-service:5000;
  }
 
  location /api/products {
    limit_req zone=api_limit burst=5 nodelay;
    proxy_pass http://products-service:5000;
  }
 
  location /api/orders {
    limit_req zone=api_limit burst=5 nodelay;
    proxy_pass http://orders-service:5000;
  }
 
  location / {
    proxy_pass http://front:80;
    limit_rate 300k;
  }
}
```
 
---
 
### Étape 3 — Modifier main.py (RabbitMQ producer)
 
```bash
nano ~/swarm/woodytoys/services/api/main.py
```
 
Contenu complet :
 
```python
import uuid
import redis
import pika
import json
from datetime import datetime
 
from flask import Flask, request
from flask_cors import CORS
 
import woody
 
app = Flask('my_api')
cors = CORS(app)
 
redis_db = redis.Redis(host='redis', port=6379, db=0)
 
@app.get('/api/ping')
def ping():
    return 'ping'
 
@app.route('/api/misc/time', methods=['GET'])
def get_time():
    return f'misc: {datetime.now()}'
 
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
 
@app.route('/api/products', methods=['GET'])
def add_product():
    product = request.args.get('product')
    woody.add_product(str(product))
    return str(product) or "none"
 
@app.route('/api/products/<int:product_id>', methods=['GET'])
def get_product(product_id):
    return "not yet implemented"
 
@app.route('/api/products/last', methods=['GET'])
def get_last_product():
    cache_key = "last_product_cache"
    cached_data = redis_db.get(cache_key)
    if cached_data:
        return f'CACHE: {datetime.now()} - {cached_data.decode("utf-8")}'
    last_product = woody.get_last_product()
    redis_db.setex(cache_key, 30, str(last_product))
    return f'db: {datetime.now()} - {last_product}'
 
@app.route('/api/orders/do', methods=['GET'])
def create_order():
    product = request.args.get('order')
    order_id = str(uuid.uuid4())
    connection = pika.BlockingConnection(pika.ConnectionParameters(host='rabbitmq'))
    channel = connection.channel()
    channel.queue_declare(queue='orders')
    channel.basic_publish(
        exchange='',
        routing_key='orders',
        body=json.dumps({'order_id': order_id, 'product': product})
    )
    connection.close()
    return f"Your order {order_id} has been queued for product: {product}"
 
@app.route('/api/orders/', methods=['GET'])
def get_order():
    order_id = request.args.get('order_id')
    status = woody.get_order(order_id)
    return f'order "{order_id}": {status}'
 
def process_order(order_id, order):
    status = woody.make_heavy_validation(order)
    woody.save_order(order_id, status, order)
 
if __name__ == "__main__":
    woody.launch_server(app, host='0.0.0.0', port=5000)
```
 
---
 
### Étape 4 — Créer consumer.py
 
```bash
nano ~/swarm/woodytoys/services/api/consumer.py
```
 
Contenu :
 
```python
import pika
import json
import woody
 
def callback(ch, method, properties, body):
    data = json.loads(body)
    order_id = data['order_id']
    product = data['product']
    print(f"Processing order {order_id} for product {product}")
    status = woody.make_heavy_validation(product)
    woody.save_order(order_id, status, product)
    print(f"Order {order_id} done: {status}")
    ch.basic_ack(delivery_tag=method.delivery_tag)
 
connection = pika.BlockingConnection(pika.ConnectionParameters(host='rabbitmq'))
channel = connection.channel()
channel.queue_declare(queue='orders')
channel.basic_consume(queue='orders', on_message_callback=callback)
print('Waiting for orders...')
channel.start_consuming()
```
 
---
 
### Étape 5 — Créer Dockerfile.consumer
 
```bash
nano ~/swarm/woodytoys/services/api/Dockerfile.consumer
```
 
Contenu :
 
```dockerfile
FROM python:3.12.3-bookworm
RUN pip install -U pip setuptools wheel
WORKDIR /project
COPY requirements.txt ./
RUN pip install -r requirements.txt --no-cache-dir
RUN pip install pika
COPY . .
CMD ["python", "consumer.py"]
```
 
---
 
### Étape 6 — Ajouter pika aux requirements
 
```bash
echo "pika" >> ~/swarm/woodytoys/services/api/requirements.txt
```
 
---
 
### Étape 7 — Builder et pusher toutes les images
 
```bash
cd ~/swarm/woodytoys/services/api
 
# Image API
docker build --no-cache -t superzdf/woody-api:1.2 .
docker push superzdf/woody-api:1.2
 
# Image consumer
docker build --no-cache -f Dockerfile.consumer -t superzdf/woody-consumer:1.0 .
docker push superzdf/woody-consumer:1.0
 
# Image reverse proxy
cd ~/swarm/woodytoys/services/reverse-proxy
docker build -t superzdf/woody-reverse:1.2 .
docker push superzdf/woody-reverse:1.2
```
 
---
 
### Étape 8 — Déployer la stack
 
```bash
cd ~/swarm/woodytoys/services
docker stack deploy -c docker-compose.yml woodytoys
```
 
Attendre 30 secondes puis vérifier :
 
```bash
docker stack services woodytoys
```
 
Tous les services doivent être à `1/1`.
 
---
 
### Étape 9 — Initialiser la base de données
 
```bash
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
 
### Étape 10 — Vérification finale
 
```bash
# Test microservices
curl "http://localhost:8080/api/misc/time"
curl "http://localhost:8080/api/products/last"
curl "http://localhost:8080/api/orders/?order_id=test"
 
# Test indépendance des services
curl "http://localhost:8080/api/misc/heavy?name=test" &
curl "http://localhost:8080/api/misc/time"
 
# Test RabbitMQ (doit répondre en <100ms)
time curl "http://localhost:8080/api/orders/do?order=Yoyo"
 
# Test rate limiting (chercher des 503)
for i in {1..20}; do
  curl -o /dev/null -s -w "Req $i: %{http_code}\n" "http://localhost:8080/api/misc/time" &
done
wait
```
