# Rapport de résolution de bug
 
- **Nom du groupe :** 2tl1-3
- **Auteurs du rapport :** Daniel Gokalp Louis Roger Diego Ducamp
- **Lien vers l'issue Github du bug considéré :** https://github.com/EphecLLN/tps-admin-ii-2026-2tl1-3/issues/2
- **Utilisation de l'IA:** Correction de faute d'orthographe.

---
 
## 1. Retour sur la reproduction du bug
 
La reproduction du bug a été très facile et la procédure fournie par le groupe auteur était complète et suffisante. La procédure de reproduction était claire et reproductible.
 
## 2. Analyse du problème
### Symptôme 1 : Netstat
 
- **Commande :** `netstat -tulnp | grep -E "8080|4433"`
- **Résultat obtenu :**
  ```
  (aucun résultat)
  ```
- **Conclusions :**
  - Les ports 8080 et 4433 n'écoutent aucune connexion
  - Le service Nginx n'a jamais pu démarrer correctement
  - Docker a créé le container mais n'a pas pu initialiser les bindings de ports
  - Cela confirme que Nginx a crashé avant même d'initialiser l'écoute réseau
### Symptôme 2 : logs Nginx
 
- **Commande :** `docker compose logs web`
- **Résultat obtenu :**
  ```
  web-1  | 2026/05/15 12:09:08 [emerg] 1#1: host not found in upstream "php" 
  web-1  | in /etc/nginx/nginx.conf:26
  web-1  | nginx: [emerg] host not found in upstream "php" in /etc/nginx/nginx.conf:26
  ```
- **Conclusions :**
  - Nginx tente de résoudre le DNS `php` lors de sa configuration (startup)
  - La résolution échoue : **host not found**
  - C'est une erreur `[emerg]` (emergency) qui provoque l'arrêt du serveur
  - Le problème se situe à la ligne 26 de `nginx.conf` : `fastcgi_pass php:9000;`
  - C'est la **cause racine** de la non-écoute sur les ports
### Symptôme 3 : Inspection des réseaux Docker
 
- **Commande :** `docker network inspect tp6_web_dmz`
- **Résultat obtenu (extrait) :**
  ```json
  {
    "Name": "tp6_web_dmz",
    "Containers": {}
  }
  ```
- **Conclusions :**
  - Le réseau `dmz` existe et est créé correctement
  - **AUCUN container n'est connecté à ce réseau**
  - Le container Nginx devrait y être, mais il n'y est pas (ou y est seul)
  - Nginx ne peut pas y résoudre le service `php`
### Symptôme 4 : Inspection des réseaux Docker
 
- **Commande :** `docker network inspect tp6_web_db_net`
- **Résultat obtenu (extrait) :**
  ```json
  {
    "Name": "tp6_web_db_net",
    "Containers": {
      "513579b6be730749fe32fd06ff086beccf891751032314f50ee346a7f46e5b52": {
        "Name": "tp6_web-php-1"
      },
      "f2472e064198d6aeb6539b7af3b3bdd9088bca3a76c9e43e0a50d5184e89efcb": {
        "Name": "tp6_web-db-1"
      }
    }
  }
  ```
- **Conclusions :**
  - Le réseau `db_net` contient les containers `php` et `db` (corrects)
  - **PHP n'est connecté QUE au réseau `db_net`, pas au réseau `dmz`**
  - Nginx (sur le réseau `dmz`) ne peut pas accéder au service `php` (sur le réseau `db_net`)
  - Les deux réseaux sont complètement isolés (comportement normal de Docker)
### Symptôme 5 : Netstat
 
- **Commande :** `docker compose exec web netstat -tulnp`
- **Résultat obtenu :** 
  ```
  service "web" is not running
  ```
- **Conclusions :**
  - Nginx n'a jamais pu démarrer ses services d'écoute
  - Les ports 8080 et 4433 ne sont pas occupés par Nginx
  - L'erreur de configuration survient avant l'initialisation réseau
  - Impossible de tester la connectivité réseau car le service n'existe pas
### Symptôme 6 : Netstat
 
- **Commande :** `docker compose exec php netstat -tan`
- **Résultat obtenu :**
  ```
  Active Internet connections (servers and established)
  Proto Recv-Q Send-Q Local Address           Foreign Address         State
  tcp        0      0 127.0.0.1:9000          0.0.0.0:*               LISTEN
  tcp        0      0 172.18.0.2:3306         0.0.0.0:*               LISTEN (relayé depuis db)
  ```
- **Conclusions :**
  - PHP écoute sur le port 9000 (FastCGI) - correcto
  - PHP peut communiquer avec MariaDB sur le réseau `db_net`
  - **MAIS :** PHP n'écoute que sur `127.0.0.1` et l'adresse du réseau `db_net` (172.18.0.2)
  - PHP n'a pas d'interface réseau sur le réseau `dmz` (pas de 172.19.x.x)
  - Confirmation que PHP n'est connecté qu'à un seul réseau

 
## 3. Explication du problème
 
### Le bug en lui-même
 
Dans le fichier `docker-compose.yml`, la section du service `php` était définie ainsi :
 
```yaml
php:
  build:
    context: .
    dockerfile: php.Dockerfile
  env_file:
    - ./db.env
  networks:
    - db_net          
  volumes:
    - ./html:/var/www/html
```
 
**Le problème :** PHP était connecté **uniquement** au réseau `db_net`, alors que Nginx (sur le réseau `dmz`) essaie de communiquer avec lui via `fastcgi_pass php:9000`.
 
### L'explication du problème
- Nginx démarre sur le réseau `dmz`
- Nginx lit sa configuration et essaie de résoudre `php:9000`
- Il cherche le service `php` sur le réseau `dmz`
- Le service `php` n'existe que sur le réseau `db_net`
- La résolution DNS échoue → Nginx génère une erreur `[emerg]` → Arrêt immédiat du serveur 
## 4. Correction du bug
 
### Étape 1 : Modifier le fichier `docker-compose.yml`
 
Dans la section du service `php`, ajouter le réseau `dmz` avant le réseau `db_net` :
 
```
php:
  build:
    context: .
    dockerfile: php.Dockerfile
  env_file:
    - ./db.env
  networks:
    - dmz              
    - db_net           
  volumes:
    - ./html:/var/www/html
```
 
**Justification :** PHP doit être connecté à DEUX réseaux :
- `dmz` : pour communiquer avec Nginx
- `db_net` : pour communiquer avec MariaDB
### Étape 2 : Arrêter l'infrastructure actuelle
 
```
docker compose down
```
### Étape 3 : Redémarrer avec la nouvelle configuration
 
```
docker compose up -d --build
```
## 5. Validation
### Docker compose ps
- **Commande:** ``docker compose ps``  
- **Résultat attendu:** Affichage de tout les containers ``UP``
- **Résultat obtenu:**  
```
NAME            IMAGE          COMMAND                  SERVICE   CREATED          STATUS          PORTS
tp6_web-db-1    mariadb:11.1   "docker-entrypoint.s…"   db        17 minutes ago   Up 17 minutes   3306/tcp
tp6_web-php-1   tp6_web-php    "docker-php-entrypoi…"   php       17 minutes ago   Up 17 minutes   9000/tcp
tp6_web-web-1   nginx:1.25     "/docker-entrypoint.…"   web       17 minutes ago   Up 17 minutes   0.0.0.0:8080->80/tcp, [::]:8080->80/tcp, 0.0.0.0:4433->44
```
### logs Nginx  
- **Commande:** ``docker compose logs web``  
- **Résultat attendu:** Démarrage du container ``web`` normalement.  
- **Résultat obtenu:**  
```
web-1  | /docker-entrypoint.sh: Configuration complete; ready for start up
```  

### Accès à la page php
- **Commande:** ``curl -k https://localhost:4433/products.php``
- **Résultat attendu:** Liste des produits du catalogue Woodytoys.  
- **Résultat obtenu:**  
```
<h1>Catalogue WoodyToys Sécurisé (L1-3)</h1><ul><li>Set de 100 cubes multicolores : 50€</li><li>Yoyo : 10€</li>
```  

### Affichage de la page sur Internet
- **Résultat attendu:** Affichage des produits du cataglogue Woodytoys sur le site.
- **Résultat obtenu:** ![NAV](https://github.com/EphecLLN/tps-admin-ii-2026-2tl2-3/blob/main/img/affichage-page-groupe2tl1-3.png)
