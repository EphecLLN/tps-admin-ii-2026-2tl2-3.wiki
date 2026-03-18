# TP5 : Configuration du service web public

### Mise en place de l'environnement de travail

> Documentez ou mettez à jour votre documentation concernant votre infrastructure et votre environnement de travail : quels VPS sont utilisés pour quels services?  

 Nous avons utilisé le vps attribué par l'école hebergeant à la fois le service **DNS** du tp4 et le sevice **WEB** du tp5.

>Pour le service Web en particulier : quelle organisation utilisez-vous pour vos fichiers de config, sur Github et sur le VPS qui héberge le service Web?  

- ~/dns/ : Contient les fichiers de zone (l2-3.zone), les clés DNSSEC (.key, .private) et le fichier signé (l2-3.zone.signed).

- ~/web/ : Contient le docker-compose.yml.

- ~/web/nginx/ : Configuration Nginx (nginx.conf) et Dockerfile.

- ~/web/php/ : Dockerfile pour l'image PHP-FPM.

- ~/web/html/ : Code source divisé en www/ (site dynamique) et blog/ (site statique).

- ~/web/db/ : Script SQL d'initialisation de la base de données.


# 1. Configuration de base d'un serveur web

> Documentez la première version de votre configuration Web avec : 
- la configuration de base pour le premier site  

Configuration du bloc **WWW** : Gère les requêtes pour www.l2-3.ephec-ti.be, pointe vers /var/www/html/www et traite le PHP via le container php.

Configuration du bloc **BLOG** : Gère blog.l2-3.ephec-ti.be, pointe vers /var/www/html/blog pour du contenu statique.
- le Virtual Hosting  

Le Virtual Hosting est géré via des blocs server basés sur le server_name.
- la configuration des logs.  

Les logs sont gérés par Docker. On peut les consulter via docker compose logs -f web. Nginx envoie par défaut ses flux access et error vers la sortie standard du container.  

- Preuve de fonctionnement:  

Accès réussi à http://blog.l2-3.ephec-ti.be montrant le message "Hello World" ou le contenu du blog.  
Terminal montrant docker ps avec le container web actif sur le port 80.




# 2. Site web dynamique

> Documentez la mise en oeuvre de votre site web dynamique.  

Le site dynamique utilise une architecture LEMP (Linux, Nginx, MariaDB, PHP) entièrement containerisée.
- PHP-FPM communique avec Nginx via le protocole FastCGI sur le port 9000.
- MariaDB stocke les données de WoodyToys, initialisées via le fichier woodytoys.sql
> Rédigez une procédure de validation et les scenario qu'elle comporte.  
- Résolution DNS : Vérifier que nslookup www.l2-3.ephec-ti.be renvoie l'IP du VPS.
- Accessibilité Web : Charger http://www.l2-3.ephec-ti.be/products.php dans un navigateur.
- Intégrité des données : Vérifier que la liste des produits s'affiche (prouve la connexion PHP -> DB).
- DNSSEC : Vérifier la signature de la zone avec dnssec-signzone et la présence du fichier .signed.
> Appliquez votre procédure de validation à votre configuration et prouvez, via quelques screenshots bien choisis et soigneusement expliqués, que chaque élément fonctionne comme attendu.  

> Documentez votre déploiement Docker Compose, et vérifiez, via la même procédure de validation que plus haut, que tout fonctionne de la même manière qu'à l'étape précédente.  
- Preuve de fonctionnement:

Le catalogue WoodyToys affiché dans le navigateur via l'URL finale.  

Résultat de la commande docker compose ps montrant les 3 services (db, php, web) en état "Up".