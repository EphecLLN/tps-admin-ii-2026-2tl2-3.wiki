
# Rapport de résolution de bug 

- Nom du groupe : 2tl2-3
- Auteurs du rapport : Daniel Gokalp Louis Roger Diego Ducamp
- https://github.com/RayanKLEBOSS/Exercice-de-Bug-report/issues/1
- Utilisation de l'IA: Correction de faute d'orthographe.

## 1. Retour sur la reproduction du bug

Lorsque j'ai cloné le dossier sur mon vps, j'ai simplement suivi les étapes données dans le bug report et cela m'a conduit au mesage d'erreur affiché sur le site ``www.l2-6.ephec-ti.be/products.php``. La procédure donnée par le groupe auteur du bug était suffisante.
## 2. Analyse du problème
### Visualisation du problème  
Comme indiquer dans l'issue du repository, j'ai été voir le site: ``https://www.l2-6.ephec-ti.be/products.php`` et effectivement il y avait une erreur. C'est alors que j'ai compris qu'il y avait belle et bien un problème:
```
Catalogue WoodyToys

Warning: mysqli_connect(): php_network_getaddresses: getaddrinfo for DB failed: Name or service not known in /var/www/html/www/products.php on line 15

Fatal error: Uncaught mysqli_sql_exception: php_network_getaddresses: getaddrinfo for DB failed: Name or service not known in /var/www/html/www/products.php:15 Stack trace: #0 /var/www/html/www/products.php(15): mysqli_connect('DB', 'wt-user', Object(SensitiveParameterValue), 'woodytoys') #1 {main} thrown in /var/www/html/www/products.php on line 15
```
### Collecte d'informations  
#### 1) Logs
J'ai été regarder les logs du container ``php``, mais je n'ai rien trouvé d'intéressant.
- **Commande**: ``docker logs web-php-1``  
- **Résultat**: ![log](https://github.com/EphecLLN/tps-admin-ii-2026-2tl2-3/blob/main/img/Capture%20d%E2%80%99%C3%A9cran%20logs.png)    
- **Conclusions**: Ce résultat m'indique seulement que le container PHP n'as pas planté et qu'il est prêt à recevoir des informations.
#### 2) Vérification du fichier docker-compose.yml
J'ai été vérifié qu'il y avait bien un service ``PHP`` et ``db`` et ils étaient bien présents.   
- **Commande**: ``cat docker-compose.yml``
- **Résultat**: ![DockeCompose](https://github.com/EphecLLN/tps-admin-ii-2026-2tl2-3/blob/main/img/Capture%20d%E2%80%99%C3%A9cran%20dockerCompose.png)  
- **Conclusion**: Si ce n'est pas un problème du container PHP et que ce n'est pas non plus un problème dans le fichier ``docker-compose``, c'est peux-être le fichier ``products.php`` qui n'arrive pas à être chargé.
#### 3) Netstat
J'ai tenté d'utilisé ``Netstat`` sur les containers ``PHP`` et ``MariaDB``.
- **Commandes**: ``docker exec web-php-1 netstat -ant``
- **Résultat**: ![PHP](https://github.com/EphecLLN/tps-admin-ii-2026-2tl2-3/blob/main/img/Capture%20d%E2%80%99%C3%A9cran%20netstatPHP.png)  
- **Commande**: ``docker exec web-database-1 ss -lnt``
- **Résultat**: ![database](https://github.com/EphecLLN/tps-admin-ii-2026-2tl2-3/blob/main/img/Capture%20d%E2%80%99%C3%A9cran%20netstatDatabase.png)  
- **Conclusion**: Nous pouvons voir que MariaDB écoute sur toutes les interfaces réseau du conteneur sur le port ``3306`` mais que le conteneur PHP n'écoute pas sur le port ``3306``, ce qui signifie que le ce dernier n’établit pas de connexion vers la base de données et donc il y a sûrement une erreur avant que le conteneur puisse se connecter. 
#### 4) Vérification du fichier products.php
- **Commande**: ``cat products.php``
- **Résultat**: ![productsPHP](https://github.com/EphecLLN/tps-admin-ii-2026-2tl2-3/blob/main/img/Capture%20d%E2%80%99%C3%A9cran%20productsPHP.png)  
**Conclusion**: Il y avait bien là un problème, le paramètre ``dbhost``, n'était pas le même que le processeur de la base de donnée qui était ``database``. 
## 3. Explication du problème 
- **Le bug en lui-même** : Le nom du paramètre ``dbhost`` n'est pas le même que le nom du service de base de données.
- **L'explication** : Comme le nom d'hôte ainsi que le nom du service de base de données ne sont pas les mêmes, le DNS interne ne sait pas résoudre les noms car il ne connait que le service sous le nom ``database`` ce qui empêche la création de la socket TCP vers MariaDB et provoque une erreur.

# 4. Correction du bug
- Changer le nom ``DB`` par ``database``.  
- Éteindre les containers.  
- Redémarrer les containers.

# 5. Validation
## Netstat
- **Commande**: ``docker exec web-php-1 netstat -ant``
- **Résultat attendu**: Connection active et avoir l'ip du conteneur ``database`` dans ``foreign address`` pour voir qu'il cible bien le port 3306 (MariaDB)
- **Preuve**: ![PHPResolu](https://github.com/EphecLLN/tps-admin-ii-2026-2tl2-3/blob/main/img/Capture%20d%E2%80%99%C3%A9cran%20NetstatPHPResolu.png)  
- **Constatation**: Il y a bien un établissement de connexion réussi avec la base de donnée grâce au message ``ESTABLISH`` et Nous avons bien l'ip de la DB avec le bon port.

## Affichage dans le navigateur
- **Commande**: https://www.l2-6.ephec-ti.be/products.php  
- **Résultat attendu**: Affichage des produits dans le navigateur
- **Preuve**: ![Nav](https://github.com/EphecLLN/tps-admin-ii-2026-2tl2-3/blob/main/img/Capture%20d%E2%80%99%C3%A9cran%20CatalogueWoodytoys.png)  
- **Constatation**: Le catalogue s'affiche bien.