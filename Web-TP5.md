# TP5 : Configuration du service web public

## Mise en place de l'environnement de travail

### Infrastructure

| Service | VPS | IP |
|---------|-----|----|
| DNS (BIND9) | VPS L2-3 | 91.134.137.240 |
| Web (nginx + php + mariadb) | VPS L2-3 | 91.134.137.240 |

### Organisation des fichiers

**Sur GitHub :**
tp5-web/  
├── docker-compose.yaml  
├── db.env  
├── nginx.conf  
├── php/  
│   └── Dockerfile  
├── html/  
│   ├── www/  
│   │   ├── index.html  
│   │   └── products.php  
│   └── blog/  
│       └── index.html  
└── db/  
├── root.env  
├── my-resolve.cnf  
├── mysql_data/  
└── sql/  
└── 01_init.sql  

**Sur le VPS :** les fichiers sont clonés dans `/home/zdf/tp5-web/`.

---

# 1. Configuration de base d'un serveur web

## 1.1 Site statique

Le serveur web est basé sur **nginx 1.25** dans un container Docker.  
La configuration de base définit un virtual host `www.l2-3.ephec-ti.be` 
qui sert les fichiers statiques depuis `/var/www/html/www/`.

**`nginx.conf` :**
```nginx
events {}
http {
    server {
        listen 80;
        server_name www.l2-3.ephec-ti.be;
        root /var/www/html/www;
        index index.html;
    }
}
```

**`html/www/index.html` :**
```html
<h1>Groupe L2-3 - WoodyToys</h1>
```

**Validation :**
```bash
curl http://www.l2-3.ephec-ti.be
# Résultat : <h1>Groupe L2-3 - WoodyToys</h1>
```

## 1.2 Virtual Hosting

Un second virtual host `blog.l2-3.ephec-ti.be` a été ajouté dans la 
même configuration nginx. Un enregistrement CNAME dans la zone DNS 
fait pointer `blog` vers `www.l2-3.ephec-ti.be`.

**Ajout dans `nginx.conf` :**
```nginx
server {
    listen 80;
    server_name blog.l2-3.ephec-ti.be;
    root /var/www/html/blog;
    index index.html;
}
```

**`html/blog/index.html` :**
```html
<html><body><h1>Bienvenue sur mon BLOG (Groupe L2-3)</h1></body></html>
```

**Validation :**
```bash
curl http://blog.l2-3.ephec-ti.be
# Résultat : <html><body><h1>Bienvenue sur mon BLOG (Groupe L2-3)</h1></body></html>
```

## 1.3 Configuration des logs

Un format de log personnalisé a été défini pour identifier le virtual 
host concerné par chaque requête. Cela est essentiel dans un contexte 
Docker où tous les logs sont centralisés sur stdout.

**Ajout dans `nginx.conf` :**
```nginx
log_format log_per_virtualhost '[$host] $remote_addr [$time_local] 
    $status "$request" $body_bytes_sent';
access_log /dev/stdout log_per_virtualhost;
```

**Validation :**
```bash
docker logs -f web
# Exemple de log : [www.l2-3.ephec-ti.be] 91.134.137.240 
# [05/Apr/2026:15:20:35 +0000] 200 "GET / HTTP/1.1" 896
```

---

# 2. Site web dynamique

## 2.1 Architecture

Le site dynamique repose sur trois containers :

| Container | Image | Rôle |
|-----------|-------|------|
| `web` | nginx:1.25 | Serveur web, reverse proxy vers PHP |
| `php_new` | php:8.3-fpm + mysqli | Exécution des scripts PHP |
| `db` | mariadb:11.1 | Base de données |

## 2.2 Base de données

La DB `woodytoys` contient une table `products` avec les colonnes 
`id`, `product_name`, `product_price`. Elle est initialisée 
automatiquement au démarrage via le script `01_init.sql`.

Un utilisateur `wt-user` est créé avec des droits limités en SELECT 
uniquement sur la DB `woodytoys`, et uniquement depuis le container `php_new` 
(principe du moindre privilège).
```sql
CREATE USER IF NOT EXISTS 'wt-user'@'php_new' IDENTIFIED BY 'wt-pwd';
GRANT SELECT ON woodytoys.* TO 'wt-user'@'php_new';
```

## 2.3 Script PHP

Le script `products.php` se connecte à la DB via les variables 
d'environnement définies dans `db.env`, ce qui évite de hardcoder 
les credentials dans le code.
```php
$dbname = getenv('MARIADB_DATABASE');
$dbuser = getenv('MARIADB_USER');
$dbpass = getenv('MARIADB_PASSWORD');
$dbhost = getenv('MARIADB_HOST');
$connect = mysqli_connect($dbhost, $dbuser, $dbpass, $dbname);
```

## 2.4 Docker Compose

Docker Compose permet de lancer l'ensemble des containers en une 
seule commande, et fournit une résolution de noms entre containers 
(on utilise le nom du container au lieu de son IP).

Deux réseaux sont définis pour isoler la DB :
- `dmz` : nginx ↔ php
- `db_net` : php ↔ db

Ainsi, nginx n'a **aucun accès réseau direct** à la DB.

## 2.5 Procédure de validation

### Scénario 1 — Site statique www
```bash
curl http://www.l2-3.ephec-ti.be
# Attendu : <h1>Groupe L2-3 - WoodyToys</h1>
```

### Scénario 2 — Site blog
```bash
curl http://blog.l2-3.ephec-ti.be
# Attendu : <h1>Bienvenue sur mon BLOG (Groupe L2-3)</h1>
```

### Scénario 3 — Page dynamique PHP + DB
```bash
curl https://www.l2-3.ephec-ti.be/products.php
# Attendu : tableau HTML avec les produits WoodyToys
```

### Scénario 4 — Isolation réseau
```bash
# php peut joindre db
docker exec php_new ping -c 2 db

# nginx ne peut PAS joindre db
docker exec web ping -c 2 db
# Attendu : Name or service not known
```

### Résultats obtenus

Tous les scénarios ont été validés avec succès :
- Les deux sites sont accessibles
- `products.php` affiche bien les 3 produits depuis la DB
- `web` ne peut pas joindre `db` directement (isolation réseau confirmée)