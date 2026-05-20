# TP10 : Centralisation des logs avec la stack ELK
 
> **Objectif** : Centraliser les logs de deux applications Flask via la stack Elastic (ELK), visualiser et filtrer les logs dans Kibana, et comprendre l'importance de la synchronisation des horloges.
>
> **Prérequis** : Un VPS Debian/Ubuntu avec Docker installé, accès SSH.
 
---
 
## Vue d'ensemble
 
```
[Partie 1]  Mise en place de l'environnement ELK + Flask
[Partie 2]  Génération et visualisation des logs dans Kibana
[Partie 3]  Filtrage et recherche avec KQL
[Bonus]     Synchronisation des horloges et NTP
```
 
### Les trois composants de la stack ELK
 
| Composant | Rôle | Port |
|-----------|------|------|
| **Elasticsearch** | Base de données NoSQL, stocke et indexe les logs en JSON | 9200 |
| **Logstash** | Pipeline ETL : ingère, transforme et envoie les logs vers Elasticsearch | 5000 |
| **Kibana** | Interface web de visualisation et d'exploration des logs | 5601 |
 
### Flux de données
 
```
┌─────────────┐        ┌──────────┐        ┌───────────────┐        ┌────────┐
│ Flask App 1 │ ──────► │          │        │               │        │        │
│  (app1)     │  JSON   │ Logstash │ ──────► │ Elasticsearch │ ◄───── │ Kibana │
│ Flask App 2 │ ──────► │  :5000   │        │    :9200      │        │  :5601 │
│  (app2)     │        │          │        │               │        │        │
└─────────────┘        └──────────┘        └───────────────┘        └────────┘
```
 
---
 
## Partie 1 : Mise en place de l'environnement
 
### 1.1. Préparer la mémoire (swap)
 
La stack ELK est gourmande en RAM. Créer un swap avant de commencer :
 
```bash
sudo dd if=/dev/zero of=/swapfile bs=1M count=2048 status=progress
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab
```
 
Vérifier :
 
```bash
free -h
```
 
### 1.2. Arborescence des fichiers
 
```
elk-flask-exercice/
├── docker-compose.yml
├── logstash/
│   └── pipeline/
│       └── logstash.conf
└── app/
    ├── Dockerfile
    ├── requirements.txt
    └── app.py
```
 
Créer la structure :
 
```bash
mkdir -p elk-flask-exercice/logstash/pipeline
mkdir -p elk-flask-exercice/app
cd elk-flask-exercice
```
 
### 1.3. Créer docker-compose.yml
 
```bash
nano docker-compose.yml
```
 
```yaml
services:
  elasticsearch:
    image: docker.elastic.co/elasticsearch/elasticsearch:7.17.9
    container_name: elasticsearch
    environment:
      - discovery.type=single-node
      - ES_JAVA_OPTS=-Xms256m -Xmx256m
      - xpack.security.enabled=false   # Sécurité désactivée pour simplifier
    ulimits:
      memlock:
        soft: -1
        hard: -1
      nofile:
        soft: 65536
        hard: 65536
    volumes:
      - es_data:/usr/share/elasticsearch/data
    ports:
      - "9200:9200"
    networks:
      - elk_net
 
  logstash:
    image: docker.elastic.co/logstash/logstash:7.17.9
    container_name: logstash
    volumes:
      - ./logstash/pipeline:/usr/share/logstash/pipeline:ro
    ports:
      - "5000:5000/tcp"
    depends_on:
      - elasticsearch
    networks:
      - elk_net
    environment:
      LS_JAVA_OPTS: "-Xms128m -Xmx128m"
 
  kibana:
    image: docker.elastic.co/kibana/kibana:7.17.9
    container_name: kibana
    ports:
      - "5601:5601"
    depends_on:
      - elasticsearch
    networks:
      - elk_net
    environment:
      ELASTICSEARCH_HOSTS: '["http://elasticsearch:9200"]'
 
  flask_app_1:
    build: ./app
    container_name: flask_app_1
    ports:
      - "5001:8000"
    environment:
      - LOGSTASH_HOST=logstash
      - LOGSTASH_PORT=5000
      - APP_INSTANCE_ID=app1
      - APP_TIMESTAMP_OFFSET_SECONDS=0   # Pas de décalage
    depends_on:
      - logstash
    networks:
      - elk_net
 
  flask_app_2:
    build: ./app
    container_name: flask_app_2
    ports:
      - "5002:8000"
    environment:
      - LOGSTASH_HOST=logstash
      - LOGSTASH_PORT=5000
      - APP_INSTANCE_ID=app2
      - APP_TIMESTAMP_OFFSET_SECONDS=-3600   # Simule un décalage d'1h en arrière
    depends_on:
      - logstash
    networks:
      - elk_net
 
volumes:
  es_data:
 
networks:
  elk_net:
    driver: bridge
```
 
### 1.4. Créer la configuration Logstash
 
```bash
nano logstash/pipeline/logstash.conf
```
 
```
# logstash/pipeline/logstash.conf
 
input {
  tcp {
    port => 5000
    codec => json_lines   # On attend des lignes JSON de Flask
  }
}
 
# Section filter (optionnelle) — c'est ici qu'on pourrait :
# - parser des dates non standard
# - enrichir les logs (géolocalisation IP)
# - normaliser des champs
# Exemple pour utiliser event_timestamp comme @timestamp principal :
# filter {
#   if [extra][event_timestamp] {
#     date {
#       match => [ "[extra][event_timestamp]", "ISO8601" ]
#       target => "@timestamp"
#     }
#   }
# }
 
output {
  elasticsearch {
    hosts => ["http://elasticsearch:9200"]
    index => "flask-logs-%{+YYYY.MM.dd}"   # Index quotidien
  }
  # Pour déboguer, afficher aussi dans la console Logstash :
  # stdout { codec => rubydebug }
}
```
 
> **Rôle de Logstash** : c'est un ETL (Extract, Transform, Load). Il reçoit les logs, peut les transformer, puis les envoie à Elasticsearch.
 
### 1.5. Créer l'application Flask
 
**`app/requirements.txt`** :
 
```
Flask
python-logstash-async
```
 
**`app/Dockerfile`** :
 
```dockerfile
FROM python:3.9-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
EXPOSE 8000
CMD ["python", "app.py"]
```
 
**`app/app.py`** :
 
```python
import logging
import os
import time
import random
from datetime import datetime, timezone, timedelta
from flask import Flask
from logstash_async.handler import AsynchronousLogstashHandler
 
app = Flask(__name__)
 
# Configuration depuis les variables d'environnement
logstash_host = os.environ.get('LOGSTASH_HOST', 'localhost')
logstash_port = int(os.environ.get('LOGSTASH_PORT', 5000))
app_instance_id = os.environ.get('APP_INSTANCE_ID', 'unknown_flask_app')
timestamp_offset_seconds = int(os.environ.get('APP_TIMESTAMP_OFFSET_SECONDS', 0))
 
# Créer le logger Python
logger = logging.getLogger(f'flask-logstash-logger-{app_instance_id}')
logger.setLevel(logging.INFO)
 
# Handler qui envoie les logs à Logstash via TCP
logstash_handler = AsynchronousLogstashHandler(
    host=logstash_host,
    port=logstash_port,
    database_path=None   # Pas de cache disque
)
logger.addHandler(logstash_handler)
 
def log_with_custom_fields(level, message, extra_fields=None):
    # Simuler une latence réseau (0 à 2 secondes)
    time.sleep(random.uniform(0, 2))
 
    # Timestamp de l'événement côté application (avec décalage simulé)
    event_time_utc = datetime.now(timezone.utc) + timedelta(seconds=timestamp_offset_seconds)
 
    base_log_data = {
        'source_app': app_instance_id,
        'event_timestamp': event_time_utc.isoformat()
    }
    if extra_fields:
        base_log_data.update(extra_fields)
 
    if level == logging.INFO:
        logger.info(message, extra=base_log_data)
    elif level == logging.WARNING:
        logger.warning(message, extra=base_log_data)
    elif level == logging.ERROR:
        logger.error(message, extra=base_log_data)
 
@app.route('/')
def index():
    log_with_custom_fields(
        logging.INFO,
        "Page d'accueil visitée.",
        extra_fields={'client_ip': '127.0.0.1', 'endpoint': '/'}
    )
    return f"Hello from {app_instance_id}! Log INFO envoyé."
 
@app.route('/action')
def action():
    log_with_custom_fields(
        logging.WARNING,
        "Une action sensible a été déclenchée.",
        extra_fields={'user_id': 'dev_user', 'action_name': 'trigger_event'}
    )
    return f"Action effectuée par {app_instance_id}. Log WARNING envoyé."
 
@app.route('/error')
def error_route():
    try:
        x = 10 / 0
    except ZeroDivisionError as e:
        time.sleep(random.uniform(0, 2))
        event_time_utc = datetime.now(timezone.utc) + timedelta(seconds=timestamp_offset_seconds)
        log_data = {
            'source_app': app_instance_id,
            'event_timestamp': event_time_utc.isoformat(),
            'error_code': 'DIV_BY_ZERO',
            'context': 'calculation_module'
        }
        logger.error(
            f"Une erreur de division par zéro s'est produite: {str(e)}",
            exc_info=True,
            extra=log_data
        )
    return f"Erreur intentionnelle générée et loguée par {app_instance_id}.", 500
 
if __name__ == '__main__':
    startup_message = f"Application Flask {app_instance_id} démarrée. Timestamp offset: {timestamp_offset_seconds}s."
    logger.info(startup_message, extra={'source_app': app_instance_id})
    print(startup_message)
    app.run(host='0.0.0.0', port=8000, debug=False)
```
 
### 1.6. Lancer la stack
 
```bash
docker compose up -d --build
```
 
Suivre les logs de démarrage :
 
```bash
docker compose logs -f elasticsearch kibana logstash flask_app_1 flask_app_2
```
 
> Attendre 2-3 minutes que tous les services soient prêts, surtout Elasticsearch qui est long à démarrer.
 
Vérifier qu'Elasticsearch répond :
 
```bash
curl http://localhost:9200
```
 
---
 
## Partie 2 : Génération et visualisation des logs
 
### 2.1. Générer des logs
 
Visiter plusieurs fois chaque URL depuis un navigateur ou avec curl :
 
**Application 1** (pas de décalage d'horloge) :
 
```bash
curl http://<VPS>:5001/
curl http://<VPS>:5001/action
curl http://<VPS>:5001/error
```
 
**Application 2** (décalage d'1h en arrière simulé) :
 
```bash
curl http://<VPS>:5002/
curl http://<VPS>:5002/action
curl http://<VPS>:5002/error
```
 
### 2.2. Les routes disponibles
 
| Route | Niveau de log | Champs custom |
|-------|--------------|---------------|
| `/` | INFO | `client_ip`, `endpoint` |
| `/action` | WARNING | `user_id`, `action_name` |
| `/error` | ERROR | `error_code`, `context`, traceback |
 
### 2.3. Les deux timestamps dans les logs
 
| Champ | Qui l'ajoute | Ce qu'il représente |
|-------|-------------|---------------------|
| `@timestamp` | Logstash | Heure de réception du log par Logstash (centralisée, fiable) |
| `extra.event_timestamp` | L'application Flask | Heure de l'événement côté appli (peut être décalée) |
 
### 2.4. Configurer Kibana
 
Accéder à Kibana : `http://<VPS>:5601`
 
**Créer un Index Pattern (une seule fois)** :
 
1. Menu hamburger (☰) → **Management** → **Stack Management**
2. Sous Kibana → **Index Patterns**
3. Cliquer **Create index pattern**
4. Dans "Index pattern name" : `flask-logs-*`
5. "Time field" : choisir `@timestamp`
6. Cliquer **Create index pattern**
**Visualiser les logs** :
 
1. Menu hamburger (☰) → **Analytics** → **Discover**
2. Si aucun log n'apparaît : vérifier le sélecteur de temps en haut à droite (ex: "Last 1 hour")
3. Ajouter les colonnes utiles : dans "Available fields" à gauche, cliquer sur `extra.source_app` puis `+`, idem pour `extra.event_timestamp`
### 2.5. Observer le décalage de flask_app_2
 
Générer des logs depuis app1 puis immédiatement depuis app2, puis dans Kibana :
 
- Trier par `@timestamp` (le plus récent en premier)
- Comparer `@timestamp` et `extra.event_timestamp` pour les logs de app2
**Observation attendue** : les logs de app2 ont un `extra.event_timestamp` avec 1h de retard sur `@timestamp`. Si on triait par `extra.event_timestamp`, les logs de app2 apparaîtraient faussement avant les logs de app1.
 
---
 
## Partie 3 : Filtrage et recherche avec KQL
 
Kibana utilise le **KQL (Kibana Query Language)** dans la barre de recherche de Discover.
 
### 3.1. Exemples de requêtes KQL
 
```
# Filtrer par niveau d'erreur
level : "ERROR"
 
# Filtrer par code d'erreur (champ imbriqué dans extra)
extra.error_code : "DIV_BY_ZERO"
 
# Filtrer par source applicative
extra.source_app : "app2"
 
# Filtrer par texte dans le message
message : "Page d'accueil"
 
# Combiner plusieurs filtres
extra.source_app : "app1" and level : "ERROR" and extra.context : "calculation_module"
 
# Logs WARNING de app2 contenant "sensible"
extra.source_app : "app2" and level : "WARNING" and message : "sensible"
```
 
### 3.2. Avantages d'Elasticsearch vs fichiers texte
 
| Critère | Fichiers texte par serveur | Elasticsearch |
|---------|--------------------------|---------------|
| Recherche multi-sources | Connexion SSH sur chaque serveur | Une seule interface Kibana |
| Recherche sur plusieurs jours | `grep` sur de nombreux fichiers | Requête KQL instantanée |
| Corrélation d'événements | Très difficile | Trivial (tous les logs centralisés) |
| Visualisation | Impossible | Tableaux, graphiques, dashboards |
| Indexation | Séquentielle (lente) | Indexée par champ (rapide) |
 
---
 
## Synchronisation des horloges et NTP
 
### Pourquoi c'est crucial
 
Un décalage d'horloge entre serveurs cause :
- Des logs dans le mauvais ordre chronologique
- Des difficultés de corrélation d'événements entre services
- Des échecs de validation de certificats TLS
- Des problèmes d'authentification (tokens expirés par erreur)
### NTP (Network Time Protocol)
 
NTP synchronise les horloges des machines avec une précision de l'ordre de la milliseconde. Il fonctionne de façon hiérarchique :
 
```
Stratum 0 : horloge atomique (GPS, césium)
    │
Stratum 1 : serveur NTP de référence
    │
Stratum 2 : serveurs NTP intermédiaires
    │
Stratum 3 : vos serveurs/VPS
```
 
### Cas pratiques
 
| Contexte | Synchronisation |
|----------|----------------|
| **Containers Docker sur le même hôte** | Partagent le noyau de l'hôte → même horloge système → automatiquement synchronisés |
| **Containers Docker Swarm sur plusieurs nodes** | Chaque node a sa propre horloge → NTP indispensable sur chaque node physique |
| **VMs et hyperviseur** | L'hyperviseur peut synchroniser les VMs, mais des dérives peuvent apparaître → NTP recommandé sur chaque VM |
 
### Installer et configurer NTP sur un VPS Debian
 
```bash
sudo apt install ntp -y
sudo systemctl enable ntp
sudo systemctl start ntp
 
# Vérifier la synchronisation
ntpq -p
timedatectl status
```
 
### Pour les infrastructures des TPs précédents
 
**TPs 4 à 7 (VPS indépendants)** : installer NTP sur chaque VPS pour que les logs soient cohérents entre machines.
 
**TPs 8 et 9 (Docker Swarm multi-nodes)** : installer NTP sur chaque **node physique** du Swarm. Les containers partagent l'horloge du node qui les héberge.
 
---
 
## Conclusion : Ce que vous avez appris
 
```
┌─────────────────────────────────────────────────────────────────┐
│                   ARCHITECTURE ELK FINALE                        │
│                                                                 │
│  ┌─────────────┐    ┌─────────────┐                             │
│  │ Flask app1  │    │ Flask app2  │                             │
│  │ (app_id=1)  │    │ (app_id=2)  │                             │
│  │ offset: 0s  │    │ offset: -1h │                             │
│  └──────┬──────┘    └──────┬──────┘                             │
│         │    JSON          │    JSON                            │
│         └────────┬─────────┘                                    │
│                  ▼ TCP :5000                                    │
│         ┌─────────────────┐                                     │
│         │    Logstash      │  ← ETL : parse, enrichit, route    │
│         │  + @timestamp    │                                     │
│         └────────┬─────────┘                                    │
│                  ▼ HTTP :9200                                   │
│         ┌─────────────────┐                                     │
│         │  Elasticsearch   │  ← stocke, indexe (flask-logs-*)   │
│         └────────┬─────────┘                                    │
│                  ▼                                              │
│         ┌─────────────────┐                                     │
│         │     Kibana       │  ← visualise, filtre (KQL)         │
│         │    :5601         │                                     │
│         └─────────────────┘                                     │
└─────────────────────────────────────────────────────────────────┘
```
 
| Concept | Ce que vous avez appris |
|---------|------------------------|
| Stack ELK | Elasticsearch + Logstash + Kibana = centralisation des logs |
| Logstash | ETL pour logs : ingère, transforme, envoie |
| Index Pattern | Regrouper des index Elasticsearch pour les exploiter dans Kibana |
| @timestamp vs event_timestamp | L'heure Logstash est fiable, l'heure applicative peut être décalée |
| KQL | Filtrer des logs par champ, niveau, texte, combinaisons |
| NTP | Indispensable pour cohérence temporelle dans les systèmes distribués |
 
---
 
## Arrêter la stack
 
```bash
# Arrêter et supprimer conteneurs, volumes et réseaux
docker compose down -v
```
 
---
 
---
 
# MÉMO : Refaire le TP10 de A à Z
 
## 1. Préparer le VPS
 
```bash
# Créer un swap (obligatoire pour ELK)
sudo dd if=/dev/zero of=/swapfile bs=1M count=2048 status=progress
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab
free -h   # Vérifier
```
 
---
 
## 2. Créer la structure de fichiers
 
```bash
mkdir -p elk-flask-exercice/logstash/pipeline
mkdir -p elk-flask-exercice/app
cd elk-flask-exercice
```
 
---
 
## 3. Créer les fichiers
 
```bash
# requirements.txt
cat > app/requirements.txt << 'EOF'
Flask
python-logstash-async
EOF
 
# Dockerfile
cat > app/Dockerfile << 'EOF'
FROM python:3.9-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
EXPOSE 8000
CMD ["python", "app.py"]
EOF
```
 
Créer `app/app.py` et `logstash/pipeline/logstash.conf` avec les contenus de la Partie 1.
 
---
 
## 4. Lancer la stack
 
```bash
docker compose up -d --build
 
# Suivre le démarrage
docker compose logs -f elasticsearch logstash kibana
 
# Vérifier Elasticsearch
curl http://localhost:9200
```
 
---
 
## 5. Générer des logs
 
```bash
# App 1
for i in {1..5}; do
  curl -s http://<VPS>:5001/ > /dev/null
  curl -s http://<VPS>:5001/action > /dev/null
  curl -s http://<VPS>:5001/error > /dev/null
done
 
# App 2
for i in {1..5}; do
  curl -s http://<VPS>:5002/ > /dev/null
  curl -s http://<VPS>:5002/action > /dev/null
  curl -s http://<VPS>:5002/error > /dev/null
done
```
 
---
 
## 6. Configurer Kibana
 
1. `http://<VPS>:5601`
2. ☰ → Management → Stack Management → Index Patterns
3. Create index pattern → `flask-logs-*` → Time field : `@timestamp`
4. ☰ → Analytics → Discover
---
 
## 7. Requêtes KQL utiles
 
```
# Toutes les erreurs
level : "ERROR"
 
# Erreurs de app1 uniquement
extra.source_app : "app1" and level : "ERROR"
 
# Warnings de app2 avec mot "sensible"
extra.source_app : "app2" and level : "WARNING" and message : "sensible"
 
# Erreurs de division par zéro
extra.error_code : "DIV_BY_ZERO"
 
# Tous les logs d'une action spécifique
extra.action_name : "trigger_event"
```
 
---
 
## 8. Commandes utiles
 
```bash
# État des containers
docker compose ps
 
# Logs d'un container spécifique
docker compose logs -f logstash
docker compose logs -f flask_app_1
 
# Vérifier les index dans Elasticsearch
curl http://localhost:9200/_cat/indices?v
 
# Vérifier qu'Elasticsearch reçoit des données
curl http://localhost:9200/flask-logs-*/_count
 
# Redémarrer un service sans tout couper
docker compose restart flask_app_1
 
# Arrêter proprement (supprime aussi les volumes)
docker compose down -v
```
 
---
 
## 9. Vérification rapide
 
| Test | Commande | Résultat attendu |
|------|----------|-----------------|
| Elasticsearch up | `curl localhost:9200` | JSON avec cluster name |
| Logs reçus | `curl localhost:9200/flask-logs-*/_count` | `count > 0` |
| Kibana accessible | Navigateur `http://<VPS>:5601` | Interface Kibana |
| App1 fonctionne | `curl http://<VPS>:5001/` | "Hello from app1!" |
| App2 fonctionne | `curl http://<VPS>:5002/` | "Hello from app2!" |
| Rate limiting | Vérifier dans Kibana que les logs des 2 apps apparaissent | Logs visibles |
