# TP4 — Mise en place et sécurisation du DNS public
## 1.1 Préparation
**Hiérarchie de répertoires conseillée sur le VPS**  
```
# Créer un utilisateur non privilégié
sudo adduser devops
sudo usermod -aG docker devops

# Structure de répertoires recommandée
/home/devops/
└── dns/
    ├── named.conf
    ├── <votre-zone>.zone
    └── Dockerfile
```
## 1.2 Mise en place du serveur autoritaire
### 1.2.1 Premier test du container
```
# Lancer le container Bind de base
docker run \
  -d \
  --name=dns \
  -p 53:53/udp \
  -p 53:53/tcp \
  internetsystemsconsortium/bind9:9.18

# Tester depuis le VPS
dig @localhost www.google.com`
```
>**Observation :** Par défaut, Bind est configuré comme résolveur récursif : il répond aux requêtes DNS en allant chercher la réponse sur Internet. Ce n'est pas le comportement voulu pour un serveur autoritaire.

### 1.2.2 Configuration du mode autoritaire
**Réponses aux questions :**  
|   Fonctionnalités | Instruction(s) |
| :--------------- |:---------------:| 
| Interdire la récursion et le cache |  ```recursion no; et allow-query-cache { none; };``` | 
| Accepter les requêtes depuis Internet | ```allow-query { any; };``` |
| Définir le serveur comme maître de zone | ```type master; + file "/etc/bind/<zone>.zone";```  |
| Désactiver le transfert de zone | ```allow-transfer { none; };```    |
>Pourquoi interdire la récursion ?
Un serveur autoritaire public ne doit pas faire de récursion pour éviter d'être utilisé comme amplificateur dans des attaques DDoS (DNS amplification attack). La récursion est réservée aux résolveurs internes.  

>Faut-il configurer une zone inverse ?
Non. La zone inverse (PTR records) est gérée par le fournisseur de l'adresse IP (ici OVH), pas par nous. On ne contrôle pas le bloc IP du VPS.

------------------------------------
**```named.conf``` (à adapter avec ton groupe, ex: l1-1) :**
```
options {
  directory "/var/cache/bind";
  version "not currently available";
  allow-query { any; };
  allow-query-cache { none; };
  recursion no;
};

zone "l1-1.ephec-ti.be." {
  type master;
  file "/etc/bind/l1-1.zone";
  allow-transfer {
    none;
  };
};
```
--------------------------
**```l1-1.zone``` (fichier de zone — adapte avec ton groupe) :**
```
dns$TTL 86400
@   IN  SOA ns.l1-1.ephec-ti.be. admin.l1-1.ephec-ti.be. (
        2024031701  ; Serial (format YYYYMMDDNN — à incrémenter à chaque modif!)
        3600        ; Refresh
        1800        ; Retry
        604800      ; Expire
        86400 )     ; Negative TTL

; Serveur de noms
@       IN  NS  ns.l1-1.ephec-ti.be.

; Glue record
ns      IN  A   1.2.3.4        ; <- remplace par l'IP de ton VPS

; Records A
www     IN  A   1.2.3.4        ; <- IP du VPS
mail    IN  A   1.2.3.4        ; <- IP du VPS
ftp     IN  A   1.2.3.4        ; <- IP du VPS
```
> Remplace l1-1 par le nom de ton groupe, et 1.2.3.4 par l'IP réelle de ton VPS.

------------------
**Lancer le container avec les fichiers montés :**  
```
docker run \
  -d \
  --name=dns \
  -p 53:53/udp \
  -p 53:53/tcp \
  --mount type=bind,source=/home/devops/dns/named.conf,target=/etc/bind/named.conf \
  --mount type=bind,source=/home/devops/dns/l1-1.zone,target=/etc/bind/l1-1.zone \
  internetsystemsconsortium/bind9:9.18
```
**Validation :**  
```
# Ne doit PLUS répondre comme résolveur récursif
dig @localhost www.google.com
# → doit retourner REFUSED ou SERVFAIL

# Doit répondre correctement pour ta zone
dig @localhost www.l1-1.ephec-ti.be
# → doit retourner l'IP configurée dans le fichier de zone

# Vérifier que le port 53 est bien écouté
netstat -tlnp | grep 53
```
**En cas de problème :**  
```
# Vérifier la syntaxe de named.conf
docker exec -it dns named-checkconf /etc/bind/named.conf

# Vérifier la syntaxe du fichier de zone
docker exec -it dns named-checkzone l1-1.ephec-ti.be /etc/bind/l1-1.zone

# Voir les logs Bind
docker logs dns

# Lancer Bind manuellement pour voir les erreurs
docker exec -it dns named -g -u bind
```
### 1.2.3 Construction de l'image Docker
**Dockerfile :**  
```
FROM internetsystemsconsortium/bind9:9.18

ADD named.conf /etc/bind/named.conf
ADD l1-1.zone /etc/bind/l1-1.zone
RUN chown -R bind:bind /etc/bind/

CMD ["/usr/sbin/named", "-g", "-c", "/etc/bind/named.conf", "-u", "bind"]
```
**Construire et tester l'image :**  
```
# Se placer dans le répertoire de travail
cd /home/devops/dns

# Construire l'image
docker build -t mon-dns-autoritaire .

# Vérifier l'image
docker image ls

# Stopper et supprimer l'ancien container
docker stop dns
docker rm dns

# Lancer un container depuis la nouvelle image
docker run \
  -d \
  --name=dns \
  -p 53:53/udp \
  -p 53:53/tcp \
  mon-dns-autoritaire

# Valider
dig @localhost www.l1-1.ephec-ti.be
```
## 1.3 Délégation de la zone
```
Resource Records à envoyer au professeur par mail :
dnsl1-1        IN    NS    ns.l1-1.ephec-ti.be.
ns.l1-1     IN    A     1.2.3.4
```
> Remplace l1-1 par ton groupe et 1.2.3.4 par l'IP de ton VPS.

**Vérifier que la délégation a bien été encodée par le prof :**
```
# Interroger le serveur OVH de la zone parente
dig @ns110.ovh.net l1-1.ephec-ti.be

# Doit retourner le NS record et le Glue record
```
**Tester depuis n'importe quelle machine :**  
```
bashping www.l1-1.ephec-ti.be
```
## 1.4 Validation avec Zonemaster  
Tester sur https://zonemaster.net en entrant ton domaine l1-1.ephec-ti.be.  

**Explication des tests Zonemaster :**  
|   Test | Description |
| :--------------- |:---------------:| 
| Connectivity |  Vérifie que le serveur DNS est joignable depuis Internet | 
| Consistency | Vérifie la cohérence des réponses entre plusieurs serveurs NS |
| DNSSEC | Vérifie la présence et la validité des signatures DNSSEC  |
| Deleguation | Vérifie que la délégation depuis la zone parente est correcte (NS + Glue record)    |
| Name server | Vérifie la configuration du serveur (récursion désactivée, etc.)|
| Syntax |  Vérifie la syntaxe des noms de domaine et des records |
| Zone |  Vérifie l'intégrité du fichier de zone (SOA, TTL, etc.)  |

**Points d'amélioration courants :**
- Absence de serveur secondaire (NS unique) → ajouter un second serveur DNS
- DNSSEC non configuré → voir section 2
- SOA mal configuré (serial, TTL) → corriger les valeurs


# Sécurisation DNSSEC
## 2.1 Génération des clés et signature de la zone
**Modifier named.conf pour activer le DNSSEC :**  
```
confoptions {
  directory "/var/cache/bind";
  version "not currently available";
  allow-query { any; };
  allow-query-cache { none; };
  recursion no;
};

zone "l1-1.ephec-ti.be." {
  type master;
  file "/etc/bind/l1-1.zone";
  inline-signing yes;
  dnssec-policy default;
  allow-transfer {
    none;
  };
};
```
> Le répertoire /etc/bind/ doit être accessible en écriture par Bind pour stocker le fichier .signed et les clés.

**Adapter le Dockerfile pour donner les droits d'écriture :**  
```
FROM internetsystemsconsortium/bind9:9.18

ADD named.conf /etc/bind/named.conf
ADD l1-1.zone /etc/bind/l1-1.zone
RUN chown -R bind:bind /etc/bind/

CMD ["/usr/sbin/named", "-g", "-c", "/etc/bind/named.conf", "-u", "bind"]
```
**Reconstruire et relancer :**  
```
docker stop dns && docker rm dns
docker build -t mon-dns-autoritaire .

docker run \
  -d \
  --name=dns \
  -p 53:53/udp \
  -p 53:53/tcp \
  mon-dns-autoritaire

# Vérifier que le fichier .signed a bien été créé
docker exec -it dns ls /etc/bind/
# → doit afficher l1-1.zone.signed

# Vérifier que les clés ont été générées
docker exec -it dns ls /var/cache/bind/
```
**Vérifier que les records sont bien signés :**  
```
# Vérifier la présence du RRSIG sur le record A de www
dig @localhost www.l1-1.ephec-ti.be +dnssec

# Récupérer la clé publique DNSKEY
dig @localhost l1-1.ephec-ti.be DNSKEY
```
## 2.2 Création du DS Record pour la zone parente
```
# Entrer dans le container
docker exec -it dns /bin/bash

# Lister les fichiers de clés générés par Bind
ls /var/cache/bind/
# → tu verras des fichiers K<zone>.+NNN+NNNNN.key et .private

# Identifier la clé KSK (flag 257)
cat /var/cache/bind/K*.key
# → la ligne avec "257" est la KSK

# Générer le DS record depuis la clé KSK
dnssec-dsfromkey /var/cache/bind/K<zone>.+NNN+NNNNN.key
```
**Exemple de DS record généré :**  
```
l1-1.ephec-ti.be. IN DS 12345 13 2 ABCDEF1234567890...


> Ce DS record est à **noter dans le Wiki GitHub** du groupe (la zone parente OVH ne permet pas de l'ajouter directement).

---

### 2.3 Tester la configuration DNSSEC

**Outil 1 — DNSSEC Analyzer (Verisign) :**

https://dnssec-analyzer.verisignlabs.com/

Entrer `l1-1.ephec-ti.be` → tous les tests doivent être verts **sauf** le DS record dans la zone parente.

---

**Outil 2 — DNSViz :**

https://dnsviz.net/
```
> Visualisation graphique de la chaîne DNSSEC. Le lien entre ta zone et la zone parente sera en rouge/pointillés (DS manquant), mais le reste doit être valide.

**Outil 3 — dig :**
```
# Vérifier le RRSIG sur le record A de www
dig @localhost www.l1-1.ephec-ti.be +dnssec A
# → doit retourner un record A + un record RRSIG
# → les flags doivent contenir "ad" pour indiquer que la validation DNSSEC a réussi

# Récupérer la clé publique DNSKEY
dig @localhost l1-1.ephec-ti.be DNSKEY

# Vérifier la chaîne de confiance depuis la racine
dig @8.8.8.8 l1-1.ephec-ti.be DS
dig @8.8.8.8 ephec-ti.be DS
dig @8.8.8.8 be. DS

# Vérification rapide avec delv
delv @localhost www.l1-1.ephec-ti.be
# → doit afficher "; fully validated"
```
## 2.4 Configurer un résolveur pour valider le DNSSEC
**Instructions Bind pour contrôler la validation DNSSEC :**  
```
options {
  # Activer la validation DNSSEC (activé par défaut dans les versions récentes)
  dnssec-validation auto;

  # Désactiver explicitement la validation DNSSEC
  # dnssec-validation no;
};
```
|   Valeur | Comportement |
| :--------------- |:---------------:| 
| ```dnssec-validation auto;``` |  Validation activée, utilise la clé racine intégrée à Bind | 
| ```dnssec-validation yes;``` | Validation activée, nécessite une ```trusted-keys``` ou ```managed-keys``` manuelle | 
| ```dnssec-validation no;``` | Validation désactivée |

> Depuis Bind 9.18, dnssec-validation auto est activé par défaut. Si la validation échoue, le résolveur retourne SERVFAIL au client plutôt que de lui transmettre une réponse potentiellement falsifiée.
