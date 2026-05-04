
 
### 1.2 Différences entre flask_app_1 et flask_app_2
 
Les deux applications utilisent le même code (`app.py`) mais sont configurées différemment via des variables d'environnement :
 
| Variable | flask_app_1 | flask_app_2 |
|---|---|---|
| `APP_INSTANCE_ID` | `app1` | `app2` |
| `APP_TIMESTAMP_OFFSET_SECONDS` | `0` (pas de décalage) | `-3600` (1 heure de retard simulé) |
 
**flask_app_2 simule une désynchronisation d'horloge d'une heure en arrière.** C'est le cœur de la démonstration sur l'importance de NTP.
 
---
 
### 1.3 Routes disponibles
 
Les deux applications exposent les mêmes endpoints :
 
| Route | Niveau de log | Description |
|---|---|---|
| `/` | INFO | Page d'accueil visitée |
| `/action` | WARNING | Action sensible déclenchée |
| `/error` | ERROR | Division par zéro intentionnelle avec traceback |
 
---
 
### 1.4 Format des logs
 
Les logs sont envoyés au format **JSON** via TCP à Logstash. Chaque log contient notamment :
 
- `@timestamp` : heure de réception par Logstash (fiable, centralisée)
- `message` : le message de log
- `level` : niveau de sévérité (INFO, WARNING, ERROR)
- `extra.source_app` : identifiant de l'application (`app1` ou `app2`)
- `extra.event_timestamp` : heure de l'événement selon l'application (peut être décalée)
- `extra.func_name` : nom de la fonction Python qui a généré le log
---
 
### 1.5 Rôle de Logstash dans le pipeline
 
Logstash agit comme un **ETL** :
- **Extract** : reçoit les logs via TCP (port 5000) au format JSON
- **Transform** : peut parser, enrichir, filtrer ou normaliser les données (section `filter` du pipeline)
- **Load** : envoie les données transformées vers Elasticsearch
**Question — quel plugin utiliser pour convertir un timestamp non standard ?**
 
Si flask_app_1 générait des timestamps au format `DD/MM/YYYY HH:MM:SS` dans `extra.custom_event_time`, il faudrait modifier la **section `filter`** de `logstash.conf` en utilisant le plugin **`date`** :
 
```
filter {
  date {
    match => [ "[extra][custom_event_time]", "dd/MM/yyyy HH:mm:ss" ]
    target => "@timestamp"
  }
}
```
 
---
 
### 1.6 Timestamps et synchronisation des horloges
 
#### Différence observée entre @timestamp et extra.event_timestamp pour flask_app_2
 
- `@timestamp` : heure correcte (ex: `21:10:53`) — ajoutée par Logstash à la réception
- `extra.event_timestamp` : heure avec 1h de retard (ex: `20:10:53`) — générée par l'application
**Quel timestamp est le plus trompeur si utilisé seul ?**
 
`extra.event_timestamp` est le plus trompeur car il dépend de l'horloge de l'application, qui peut être désynchronisée. Si on trie les logs par `extra.event_timestamp`, les logs de `app2` apparaîtront 1 heure en avance sur la chronologie réelle, rendant impossible la corrélation avec les événements d'autres services.
 
**Pourquoi la synchronisation NTP est-elle cruciale ?**
 
Dans un système distribué, plusieurs services génèrent des événements qui doivent être corrélés. Si les horloges ne sont pas synchronisées :
- Il est impossible de reconstituer l'ordre réel des événements
- Les analyses de performance (temps entre deux événements) sont fausses
- Les certificats TLS et les systèmes d'authentification peuvent échouer (ils valident des timestamps)
Avec des horloges synchronisées via NTP, `@timestamp` (ajouté par Logstash centralisé) devient le timestamp **le plus fiable** pour retracer l'ordre des événements.
 
---
 
### 1.7 Synchronisation dans différents contextes
 
**Containers Docker sur le même hôte :**
Les containers partagent le noyau de l'hôte et donc son horloge système. La synchronisation est automatique — si l'hôte est synchronisé via NTP, tous les containers le sont aussi.
 
**Containers dans un Docker Swarm multi-nœuds :**
Chaque nœud a sa propre horloge. Il faut s'assurer que **chaque nœud** est synchronisé via NTP indépendamment. Une dérive entre nœuds peut causer des incohérences dans les logs et les certificats.
 
**Machines virtuelles et hyperviseur :**
Les VMs peuvent dériver par rapport à l'hyperviseur, surtout après une mise en veille ou une migration. Il faut configurer NTP à la fois sur l'hyperviseur et dans chaque VM. Certains hyperviseurs (VMware, Hyper-V) proposent des outils de synchronisation d'horloge dédiés.
 
**Comment assurer la synchronisation dans les TPs 4 à 7 ?**
Ces TPs utilisent des VPS individuels. Il faut s'assurer que `systemd-timesyncd` ou `ntpd` est actif sur chaque VPS :
```bash
sudo timedatectl status
sudo systemctl enable --now systemd-timesyncd
```
 
**Comment assurer la synchronisation dans les TPs 8 et 9 ?**
Ces TPs utilisent Docker Swarm sur plusieurs VPS. Il faut synchroniser l'horloge de **chaque nœud** du Swarm. La solution la plus simple est de s'assurer que NTP est actif sur chaque VPS (voir ci-dessus). Pour le projet transversal, on pourrait déployer un serveur NTP interne accessible à tous les nœuds.
 
---
 
### 1.8 Filtrage et recherche dans Kibana (Partie 3)
 
#### Requêtes KQL utiles
 
```
# Uniquement les erreurs
level : "ERROR"
 
# Erreurs DIV_BY_ZERO
extra.error_code : "DIV_BY_ZERO"
 
# Logs de app2 uniquement
extra.source_app : "app2"
 
# Messages contenant "accueil"
message : "accueil"
 
# WARNING de app2 contenant "sensible"
extra.source_app : "app2" and level : "WARNING" and message : "sensible"
 
# Combiné : erreurs de app1 dans calculation_module
extra.source_app : "app1" and level : "ERROR" and extra.context : "calculation_module"
```
 
**Requête pour les WARNING de flask_app_2 contenant "sensible" :**
```
extra.source_app : "app2" and level : "WARNING" and message : "sensible"
```
 
#### Principal avantage d'Elasticsearch vs fichiers texte
 
Elasticsearch permet de **rechercher simultanément sur plusieurs applications et plusieurs jours** avec des requêtes complexes en temps quasi-réel. Avec des fichiers texte, il faudrait se connecter manuellement sur chaque serveur, grep dans chaque fichier, et corréler les résultats manuellement. Elasticsearch centralise tout et indexe chaque champ, rendant les recherches instantanées même sur des millions de logs.
 
## 2. Mémo — Commandes étape par étape
### Étape 1 — Créer la swap (obligatoire, ELK est gourmand en RAM)
 
```bash
sudo dd if=/dev/zero of=/swapfile bs=1M count=2048 status=progress
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab
```
 
---
 
### Étape 2 — Créer la structure de dossiers
 
```bash
mkdir -p ~/elk-flask-exercice/logstash/pipeline
mkdir -p ~/elk-flask-exercice/app
cd ~/elk-flask-exercice
```
 
---
 
### Étape 3 — Créer docker-compose.yml
 
```bash
nano ~/elk-flask-exercice/docker-compose.yml
```
 
Contenu :
 
```yaml
services:
  elasticsearch:
    image: docker.elastic.co/elasticsearch/elasticsearch:7.17.9
    container_name: elasticsearch
    environment:
      - discovery.type=single-node
      - ES_JAVA_OPTS=-Xms128m -Xmx256m
      - xpack.security.enabled=false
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
      LS_JAVA_OPTS: "-Xms256m -Xmx512m"
 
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
      - APP_TIMESTAMP_OFFSET_SECONDS=0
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
      - APP_TIMESTAMP_OFFSET_SECONDS=-3600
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
 
---
 
### Étape 4 — Créer logstash.conf
 
```bash
nano ~/elk-flask-exercice/logstash/pipeline/logstash.conf
```
 
Contenu :
 
```
input {
  tcp {
    port => 5000
    codec => json
  }
}
 
output {
  elasticsearch {
    hosts => ["http://elasticsearch:9200"]
    index => "flask-logs-%{+YYYY.MM.dd}"
  }
}
```
 
> **Important :** utiliser `codec => json` et non `codec => json_lines` (non disponible par défaut).
 
---
 
### Étape 5 — Créer requirements.txt
 
```bash
nano ~/elk-flask-exercice/app/requirements.txt
```
 
Contenu :
 
```
Flask
python-logstash-async
```
 
---
 
### Étape 6 — Créer le Dockerfile
 
```bash
nano ~/elk-flask-exercice/app/Dockerfile
```
 
Contenu :
 
```dockerfile
FROM python:3.9-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
EXPOSE 8000
CMD ["python", "app.py"]
```
 
---
 
### Étape 7 — Créer app.py
 
```bash
nano ~/elk-flask-exercice/app/app.py
```
 
Contenu : *(coller le contenu complet de app.py fourni dans l'énoncé du TP10)*
 
---
 
### Étape 8 — Lancer la stack
 
```bash
cd ~/elk-flask-exercice
docker compose up -d --build
```
 
Attendre 2-3 minutes que tout démarre. Vérifier :
 
```bash
docker compose ps
# Les 5 services doivent être Up : elasticsearch, logstash, kibana, flask_app_1, flask_app_2
```
 
Vérifier que Logstash a bien démarré ses pipelines :
 
```bash
docker compose logs logstash | grep "Pipeline started"
# Doit afficher : Pipeline started {"pipeline.id"=>"main"}
```
 
---
 
### Étape 9 — Générer des logs
 
```bash
# Répéter plusieurs fois
curl http://localhost:5001/
curl http://localhost:5001/action
curl http://localhost:5001/error
 
curl http://localhost:5002/
curl http://localhost:5002/action
curl http://localhost:5002/error
```
 
Attendre 15 secondes (latence simulée dans app.py), puis vérifier que l'index est créé :
 
```bash
curl http://localhost:9200/_cat/indices?v
# Doit afficher une ligne : flask-logs-YYYY.MM.dd
```
 
---
 
### Étape 10 — Configurer Kibana
 
1. Ouvrir `http://<IP_VPS>:5601`
2. Menu **☰** → **Management** → **Stack Management**
3. **Kibana** → **Index Patterns** → **Create index pattern**
4. Index pattern name : `flask-logs-*`
5. Time field : `@timestamp`
6. Cliquer **Create index pattern**
Visualiser les logs :
1. Menu **☰** → **Analytics** → **Discover**
2. Changer la plage de temps sur **Last 1 hour**
3. Ajouter les colonnes : `extra.source_app`, `extra.event_timestamp`, `level`
---
 
### Étape 11 — Dépannage courant
 
**Logstash crashe avec OutOfMemoryError :**
```bash
# Dans docker-compose.yml, augmenter la mémoire logstash :
# LS_JAVA_OPTS: "-Xms256m -Xmx512m"
docker compose down
docker compose up -d
```
 
**Flask ne trouve pas logstash (Name or service not known) :**
```bash
# Logstash a démarré après Flask. Redémarrer les apps :
docker compose restart flask_app_1 flask_app_2
```
 
**Pas d'index flask-logs-* dans Elasticsearch :**
```bash
# Vérifier que le pipeline main est démarré :
docker compose logs logstash | grep "Pipeline started"
# Tester la connectivité :
docker exec flask_app_1 python3 -c "import socket; s=socket.socket(); s.connect(('logstash', 5000)); print('OK')"
```
 
**Arrêter proprement la stack :**
```bash
docker compose down -v
```
