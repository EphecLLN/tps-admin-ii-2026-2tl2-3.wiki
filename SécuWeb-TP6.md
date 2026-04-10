# TP6 : Sécurisation du service web public
Noms des auteurs : Daniel Gokalp

Date de réalisation : 8 avril 2026

## Sécurisation serveur
Le serveur a été sécurisé selon plusieurs axes :
- Mise à jour système : Utilisation de needrestart pour s'assurer que tous les services utilisent les dernières bibliothèques.  
- Pare-feu Docker : Seuls les ports nécessaires (53 pour DNS, 80 et 443 pour le Web) sont exposés vers l'extérieur.  
- Gestion des accès : Utilisation de clés SSH pour l'accès au VPS et désactivation (recommandée) de l'accès root par mot de passe.

## Sécurisation des données
### Isolation de la base de données
- **Modifications** : Création de deux réseaux Docker distincts : dmz (pour Nginx) et db_net (pour PHP et MariaDB). Le container MariaDB n'est pas présent dans le réseau dmz, ce qui le rend invisible depuis l'extérieur.

- **Validation** : Depuis l'hôte, la commande docker network inspect web_dmz montre que MariaDB n'y figure pas. Une tentative de connexion directe sur le port 3306 de l'IP publique du VPS échoue.

### Configuration d'un utilisateur non privilégié
- **Modifications** : Création d'un utilisateur wt-user dans le script woodytoys.sql. Cet utilisateur ne possède que le droit SELECT sur la base woodytoys.

- **Validation** : Tenter une requête DROP TABLE products; via le script products.php génère une erreur de permission Access Denied, prouvant que l'utilisateur ne peut pas détruire les données.

### Backup de la DB
Procédure : Utilisation de mariadb-dump via Docker :   
```
docker exec web-mariadb-1 mariadb-dump -u root -p$(cat db/root.env) woodytoys > backup_woodytoys.sql
```
### Logs de la DB
Les logs sont consultables en temps réel via Docker : docker compose logs -f mariadb.

## Sécurisation des communications avec HTTPS
### HTTPS via un certificat auto-signé
#### Génération du certificat auto-signé avec OpenSSL
Commande :  
```
openssl req -x509 -nodes -days 365 -newkey rsa:4096 -keyout ...
```
**Question** : Le navigateur affiche une alerte de sécurité ("Votre connexion n'est pas privée").

**Explication** : Le navigateur ne connaît pas l'entité qui a signé le certificat (le serveur lui-même). Sans une Autorité de Certification (CA) de confiance, l'identité du site ne peut être garantie, même si le flux est chiffré.

#### Configuration de Nginx en HTTPS  
**Configuration** : Utilisation de listen 443 ssl et des directives ssl_certificate pointant vers les fichiers générés.

## Obtention d'un certificat Let's Encrypt
- **Challenges ACME** : Certbot utilise le challenge HTTP-01. Le token est placé dans un dossier temporaire .well-known/acme-challenge/.

- **Configuration Nginx** : Certbot crée un serveur temporaire ou modifie le server existant pour répondre à l'URL http://www.l2-3.ephec-ti.be/.well-known/acme-challenge/<TOKEN>.

- **Certificat** : Il se compose de deux parties principales : fullchain.pem (certificat + chaîne) et privkey.pem (clé privée).

- **Stockage** : /etc/letsencrypt/live/www.l2-3.ephec-ti.be/.

- **Changement Nginx** : Les chemins SSL pointent désormais vers les fichiers de Let's Encrypt.

- **Signature** : Dans les détails du certificat, on voit l'Issuer : R3 ou Let's Encrypt.

- **Blog** : Le certificat actuel est spécifique à www. Pour le blog, il faut soit un certificat SAN (incluant les deux noms), soit un second certificat, soit un Wildcard.

## Liste des manipulations pour refaire le TP (Aide-mémoire)
1. Préparation de l'arborescence:  
```
mkdir -p ~/web/html/www ~/web/html/blog ~/web/nginx ~/web/php ~/web/db/sql ~/web/certificate
```
2. Configuration Docker (~/web/docker-compose.yml):
```
services:
  nginx:
    build: ./nginx
    ports: ["80:80", "443:443"]
    networks: [dmz]
    volumes:
      - ./html:/var/www/html
      - ./nginx/nginx.conf:/etc/nginx/nginx.conf
      - /etc/letsencrypt:/etc/letsencrypt
  php:
    build: ./php
    container_name: php
    networks: [dmz, db_net]
    volumes: ["./html:/var/www/html"]
    env_file: [db.env]
  mariadb:
    image: mariadb:11.1
    networks: [db_net]
    env_file: [db.env]
    volumes:
      - ./db/sql:/docker-entrypoint-initdb.d/
      - db_data:/var/lib/mysql

networks:
  dmz:
  db_net:

volumes:
  db_data:
```
3. Environnement et SQL
- Fichier ~/web/db.env :
```
Extrait de code
MARIADB_ROOT_PASSWORD=root-pwd
MARIADB_DATABASE=woodytoys
MARIADB_USER=wt-user
MARIADB_PASSWORD=wt-pwd
```
- Fichier ~/web/db/sql/woodytoys.sql :
```
CREATE DATABASE IF NOT EXISTS woodytoys;
USE woodytoys;
CREATE USER IF NOT EXISTS 'wt-user'@'%' IDENTIFIED BY 'wt-pwd';
GRANT SELECT ON woodytoys.* TO 'wt-user'@'%';
FLUSH PRIVILEGES;

CREATE TABLE products (id INT AUTO_INCREMENT PRIMARY KEY, product_name VARCHAR(255), product_price DECIMAL(10,2));
INSERT INTO products (product_name, product_price) VALUES ('Train', 25.0), ('Poupée', 15.0);
```
4. Configuration Nginx (~/web/nginx/nginx.conf)
```
events {}
http {
    include /etc/nginx/mime.types;
    server {
        listen 80;
        server_name www.l2-3.ephec-ti.be;
        return 301 https://$host$request_uri;
    }
    server {
        listen 443 ssl;
        server_name www.l2-3.ephec-ti.be;
        ssl_certificate /etc/letsencrypt/live/www.l2-3.ephec-ti.be/fullchain.pem;
        ssl_certificate_key /etc/letsencrypt/live/www.l2-3.ephec-ti.be/privkey.pem;
        
        root /var/www/html/www;
        index index.php index.html;
        location ~ \.php$ {
            fastcgi_pass php:9000;
            include fastcgi_params;
            fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
        }
    }
}
```
5. Script PHP (~/web/html/www/products.php)
```
<?php
$conn = mysqli_connect('mariadb', 'wt-user', 'wt-pwd', 'woodytoys');
$res = mysqli_query($conn, "SELECT * FROM products");
echo "<table>";
while($row = mysqli_fetch_assoc($res)) {
    echo "<tr><td>".$row['product_name']."</td><td>".$row['product_price']."€</td></tr>";
}
echo "</table>";
?>
```
6. Commandes de déploiement (Terminal)
```
# 1. Lancer l'infra initiale (sans SSL pour l'instant)
docker compose up -d

# 2. Obtenir le certificat Let's Encrypt (Nginx doit être arrêté)
docker compose stop nginx
sudo certbot certonly --standalone -d www.l2-3.ephec-ti.be

# 3. Relancer avec la config finale
docker compose up -d

# 4. Vérifier les logs en cas de souci
docker compose logs -f
7. Maintenance et Backup
Bash
# Backup de la DB
docker exec web-mariadb-1 mariadb-dump -u root -proot-pwd woodytoys > backup.sql

# Reset complet (supprime les données de la DB pour repartir à zéro)
docker compose down -v
```