# Docker-compose manip

1. créer un fichier html nano index.html et y mettre une ligne en html <p>salut beau gosse</p>

2. créer le Dockerfile (Dockerfile avec une majuscule attention) nano Dockerfile

3. dans ce Dockerfile ajouter ces lignes: from nginx  copy index.html /usr/share/nginx/html

4. Il faut ensuite construire le docker :
docker build -t  "nom de limage" "endroit ou on se trouve"

    **docker build -t eval .** "." => répertoire courant, actuel

5. nano docker-compose.yml avec dedans:

```  
services:
  <name>: (ca sera surement le service web a l'interro)
    image: <image-name> => rappel: on a donné un nom a l'étape précédente
    ports:
      - "<externe>:<interne>"
```



exemple:
```
services:
  web:
    image: eval
    ports:
      - "8080:80"
```

6. lancer le docker-compose: docker-compose up

7. si tout marche comme prévu vous devrez tomber sur votre phrase mise dans votre index.html si vous allez sur votre navigateur a l'adresse
```http://localhost:8080```