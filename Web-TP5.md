# TP5 : Configuration du service web public  
## Mise en place de l'environnement de travail  
### Infrastructure :  
- **VPS utilisé** : vps-8133291d (IP: 91.134.137.240).  
- **Services** : Ce VPS centralise actuellement le serveur Web (Nginx), l'interprète PHP-FPM et le serveur de base de données (MariaDB). Le service DNS (BIND9) tourne également sur cette machine (ou sur un VPS secondaire selon la répartition de votre groupe).  
### Organisation des fichiers :
Sur le VPS, tout est centralisé dans le répertoire /home/debian/web pour faciliter la gestion des volumes Docker :  
- ```docker-compose.yaml :``` Fichier maître d'orchestration.  
- ```nginx/nginx.conf :``` Configuration des Virtual Hosts et du format de log.  
- ```php/Dockerfile :``` Image personnalisée basée sur php:8.3-fpm avec l'extension mysqli.  
- ```html/www/``` et ```html/blog/``` : Dossiers racines contenant les fichiers ```.html``` et ```.php```  
- ```.mysql/woodytoys.sql :``` Script d'initialisation de la base de données.  

Sur **GitHub**, nous suivons la même structure pour permettre un déploiement rapide via un simple ```git pull```.  

## 1. Configuration de base d'un serveur web  
### Configuration et Virtual Hosting
Nous utilisons Nginx pour héberger deux sites sur une seule adresse IP. Le tri se fait via le header ```Host``` de la requête HTTP.Extrait de la configuration Nginx (```nginx.conf```) :
```
http {
    # Format de log personnalisé pour identifier le Virtual Host
    log_format log_per_virtualhost '[$host] $remote_addr [$time_local] $status "$request" $body_bytes_sent';
    access_log /dev/stdout log_per_virtualhost;

    server {
        listen 80;
        server_name www.l2-3.ephec-ti.be;
        root /var/www/html/www/;
        index index.html index.php;

        location ~* \.php$ {
            fastcgi_pass php:9000;
            include fastcgi_params;
            fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
        }
    }

    server {
        listen 80;
        server_name blog.l2-3.ephec-ti.be;
        root /var/www/html/blog/;
        index index.html;
    }
}
```
### Preuves de fonctionnement
- **Logs** : En lançant docker logs -f web, on voit apparaître [www.l2-3.ephec-ti.be] ou [blog.l2-3.ephec-ti.be] devant chaque ligne, confirmant que le format de log personnalisé fonctionne.  
- **Navigation** : L'accès aux deux URLs affiche des contenus différents bien que pointant vers la même IP.

## 2. Site web dynamique
### Mise en œuvre
Le site dynamique permet d'afficher le catalogue WoodyToys.
1. **Base de données** : Un container MariaDB stocke les produits.
2. **Traitement** : Un container PHP traite les requêtes FastCGI envoyées par Nginx.
3. **Affichage** : Le script products.php effectue une requête SQL et génère le tableau HTML.
### Procédure de validation
|   Scénario | Action | Résultat attendu |
| :--------------- |:---------------:|:---------------:|
| Test PHP pur |  Accéder à www.../info.php| Affiche la page phpinfo(). Confirme la liaison Nginx-PHP.
| Test Liaison DB | Accéder à www.../products.php | Affiche le tableau avec "Set de 100 cubes", "Yoyo", etc. Confirme la liaison PHP-DB.
| Test Injection | Ajouter un produit en DB via CLI | Le nouveau produit apparaît instantanément sur la page web.

### Déploiement Docker Compose
Le fichier ```docker-compose.yaml``` automatise le réseau et la résolution de noms. Dans le script PHP, nous n'utilisons plus l'IP mais le nom du service : ```$dbhost = 'db';```.  
**Vérification** : Une fois le ```docker-compose up -d``` exécuté, la procédure de validation ci-dessus est appliquée avec succès. Le catalogue s'affiche sans erreur de connexion.

## Liste des manipulations (Checklist de reconstruction)
###  Préparation de l'arborescence
```
mkdir -p ~/web/nginx ~/web/php ~/web/html/www ~/web/html/blog ~/web/mysql
cd ~/web
```
### Configuration de PHP (avec MySQLi)
Création du fichier php/Dockerfile :
```
FROM php:8.3-fpm
RUN docker-php-ext-install mysqli
```
### Configuration de Nginx (Virtual Hosts)
Création du fichier nginx/nginx.conf :
```
events {}
http {
    log_format log_per_virtualhost '[\$host] \$remote_addr [\$time_local] \$status "\$request" \$body_bytes_sent';
    access_log /dev/stdout log_per_virtualhost;

    server {
        listen 80;
        server_name www.l2-3.ephec-ti.be;
        root /var/www/html/www/;
        index index.html index.php;

        location ~* \.php\$ {
            fastcgi_pass php:9000;
            include fastcgi_params;
            fastcgi_param SCRIPT_FILENAME \$document_root\$fastcgi_script_name;
        }
    }

    server {
        listen 80;
        server_name blog.l2-3.ephec-ti.be;
        root /var/www/html/blog/;
        index index.html;
    }
}
```
### Création des pages Web (HTML/PHP)
Création des fichiers de base :
```
# Page du Blog
echo "<h1>Bienvenue sur le Blog du Groupe L2-3</h1>" > html/blog/index.html

# Page d'accueil WWW
echo "<h1>Site Officiel WoodyToys - Groupe L2-3</h1>" > html/www/index.html

# Script de test PHP (V1)
echo "<?php phpinfo(); ?>" > html/www/info.php
```
### Mettre dans html/php/products.php
```
<html><body><h1>Catalogue WoodyToys</h1>
<?php
\$dbhost = 'db'; \$dbuser = 'root'; \$dbpass = 'mypass'; \$dbname = 'woodytoys';
\$conn = mysqli_connect(\$dbhost, \$dbuser, \$dbpass, \$dbname);
\$result = mysqli_query(\$conn, "SELECT id, product_name, product_price FROM products");
echo "<table border='1'><tr><th>ID</th><th>Nom</th><th>Prix</th></tr>";
while(\$row = mysqli_fetch_array(\$result)) {
    printf("<tr><td>%s</td><td>%s</td><td>%s €</td></tr>", \$row[0], \$row[1], \$row[2]);
}
echo "</table>";
?>
</body></html>
```
### Script SQL d'initialisation
Création du fichier mysql/woodytoys.sql :
```
CREATE DATABASE IF NOT EXISTS woodytoys;
USE woodytoys;
CREATE TABLE IF NOT EXISTS products (
    id mediumint(8) unsigned NOT NULL auto_increment,
    product_name varchar(255) default NULL,
    product_price varchar(255) default NULL,
    PRIMARY KEY (id)
);
INSERT INTO products (product_name,product_price) VALUES 
("Set de 100 cubes multicolores","50"),
("Yoyo","10"),
("Circuit de billes","75"),
("Arc à flèches","20"),
("Maison de poupées","150");
```
### Le fichier Docker Compose
Création du fichier docker-compose.yaml à la racine (~/web/) :
```
services:
  db:
    image: mariadb
    restart: always
    environment:
      MYSQL_ROOT_PASSWORD: mypass
      MYSQL_DATABASE: woodytoys
    volumes:
      - ./mysql:/docker-entrypoint-initdb.d # Injection auto au premier démarrage

  php:
    build: ./php
    restart: always
    volumes:
      - ./html:/var/www/html

  web:
    image: nginx
    restart: always
    ports:
      - "80:80"
    volumes:
      - ./nginx/nginx.conf:/etc/nginx/nginx.conf:ro
      - ./html:/var/www/html
    depends_on:
      - php
      - db
```
### Lancement final
Pour tout démarrer, il faut taper simplement :
```
docker compose up -d --build
```
Note importante : Si la base de données ne s'est pas remplie automatiquement via le dossier initdb.d, force l'injection avec cette commande :
```
docker exec -i web-db-1 mysql -u root -pmypass woodytoys < mysql/woodytoys.sql
```