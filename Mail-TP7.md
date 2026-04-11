# TP7 : Sécurisation du service mail

**Noms des auteurs :** Groupe 2TL2-3  
**Date de réalisation :** 11 Avril 2026

---

# Introduction

Ce TP a pour objectif la mise en place et la sécurisation d'un serveur mail public pour le domaine `l2-3.ephec-ti.be`. Nous avons configuré le serveur mail avec les mécanismes d'authentification SPF, DKIM et DMARC, ainsi que le filtrage anti-spam via Rspamd.

---

# Environnement de travail et organisation

Tous les services (DNS, Web, Mail) sont hébergés sur le même VPS OVH (`vps-8133291d`, IP : `91.134.137.240`). Les services sont conteneurisés via Docker :

- `dns` → serveur Bind9 autoritaire
- `web-nginx-1`, `web-mariadb-1`, `php` → service web
- `mailserver` → docker-mailserver v15.1.0

---

# 1. Mise en place du service mail

## Étapes principales de configuration

### 1.1 Configuration DNS

Ajout des records suivants dans la zone `l2-3.ephec-ti.be` :

```dns
@     IN  MX  10  mail.l2-3.ephec-ti.be.
mail  IN  A       91.134.137.240
```

Le PTR record a été demandé au professeur (en attente de configuration).

### 1.2 Récupération des fichiers

```bash
mkdir ~/mail && cd ~/mail
DMS_GITHUB_URL="https://raw.githubusercontent.com/docker-mailserver/docker-mailserver/master"
wget "${DMS_GITHUB_URL}/compose.yaml"
wget "${DMS_GITHUB_URL}/mailserver.env"
```

### 1.3 Configuration du `compose.yaml`

- `hostname: mail.l2-3.ephec-ti.be`
- Volume `/etc/letsencrypt` monté en lecture seule
- Volume `./docker-data/dms/config/opendkim/keys:/etc/opendkim/keys`

### 1.4 Configuration de `mailserver.env`

```
SSL_TYPE=letsencrypt
ENABLE_RSPAMD=1
SPAMASSASSIN_SPAM_TO_INBOX=1
```

### 1.5 Création des utilisateurs

```bash
docker exec -it mailserver setup email add user1@l2-3.ephec-ti.be
docker exec -it mailserver setup email add user2@l2-3.ephec-ti.be
docker exec -it mailserver setup alias add postmaster@l2-3.ephec-ti.be user1@l2-3.ephec-ti.be
```

## Procédure de validation

```bash
# Vérifier que le container tourne
docker ps | grep mailserver

# Vérifier les logs de démarrage
docker logs mailserver | tail -20

# Tester la résolution DNS
dig MX l2-3.ephec-ti.be
dig A mail.l2-3.ephec-ti.be

# Vérifier l'envoi dans les logs
docker logs mailserver | grep "status=sent"
```

Tests effectués :
- Envoi de mails entre user1 et user2 (interne) 
- Envoi depuis user1 vers une adresse externe (Gmail) 
- Réception d'un mail depuis l'extérieur 



## Réponses aux questions

**1. Comment sont gérés les utilisateurs ?**

Les utilisateurs sont gérés via un **fichier plat** : `/tmp/docker-mailserver/postfix-accounts.cf`. Chaque ligne contient l'adresse email et le hash du mot de passe. Ce n'est donc ni via les utilisateurs Unix, ni via une base de données SQL.

**2. Quel est le format de mailbox utilisé ?**

Le format **Maildir** est utilisé. Chaque utilisateur dispose d'un répertoire dédié (`~/mail/docker-data/dms/mail-data/l2-3.ephec-ti.be/<user>/`) contenant trois sous-dossiers :
- `new/` → mails non lus
- `cur/` → mails lus
- `tmp/` → mails en cours de réception

Chaque mail est stocké dans un fichier séparé, contrairement au format mbox qui stocke tous les mails dans un seul fichier.

---

# 2. Sécurisation du service mail

## 2.1. Analyse du chiffrement TLS

### Ports ouverts

| Port | Protocole | Type TLS |
|------|-----------|----------|
| 25   | SMTP      | Explicite (STARTTLS) |
| 143  | IMAP      | Explicite (STARTTLS) |
| 465  | ESMTP     | Implicite |
| 587  | ESMTP     | Explicite (STARTTLS) |
| 993  | IMAP      | Implicite |

### Réponses aux questions

**Pour l'envoi (Thunderbird → serveur) :**

Port **587** (STARTTLS). Il s'agit de **TLS explicite** : la connexion démarre en clair, puis le client envoie la commande `STARTTLS` pour basculer en TLS. Dans Wireshark, on voit d'abord les commandes SMTP en clair (`EHLO`, `STARTTLS`), puis le handshake TLS.

**Pour la réception (serveur → Thunderbird) :**

Port **993** (IMAPS). Il s'agit de **TLS implicite** : la connexion est chiffrée dès le début, sans négociation préalable. Dans Wireshark, on voit directement le handshake TLS sans commandes en clair.

## 2.2. Authentification du domaine

### 2.2.1. L'alignement des records MX-PTR-A

Les records configurés :

- **MX** : `l2-3.ephec-ti.be. IN MX 10 mail.l2-3.ephec-ti.be.`
- **A** : `mail.l2-3.ephec-ti.be. IN A 91.134.137.240`
- **PTR** : en attente (`91.134.137.240` → `mail.l2-3.ephec-ti.be`)

Ces trois records doivent être cohérents : le MX pointe vers un nom, ce nom a un record A, et l'IP a un PTR correspondant. Cette cohérence permet aux serveurs destinataires de vérifier la légitimité du serveur expéditeur lors de la réception d'un mail.

### 2.2.2. SPF

**Record configuré :**

```dns
@ IN TXT "v=spf1 ip4:91.134.137.240 mx -all"
```

Ce record indique que seuls le MX et l'IP `91.134.137.240` sont autorisés à envoyer des mails pour le domaine. Tout autre serveur doit être rejeté (`-all`). L'ajout de `ip4:` en plus de `mx` apporte plus de robustesse en cas de désynchronisation entre le MX et l'IP réelle.

**Résultat MXToolbox SPF Lookup :** record valide 

**Envoi vers Gmail :** Le mail arrive (dans les spams sans PTR), ce qui confirme que SPF est accepté.

### 2.2.3. DKIM

**Étapes de mise en place :**

```bash
# 1. Générer les clés DKIM
docker exec mailserver setup config dkim domain l2-3.ephec-ti.be

# 2. Récupérer la clé publique
sudo cat ~/mail/docker-data/dms/config/opendkim/keys/l2-3.ephec-ti.be/mail.txt

# 3. Ajouter le record dans la zone DNS (incrémenter le serial !)
# mail._domainkey IN TXT "v=DKIM1; h=sha256; k=rsa; p=<clé publique>"

# 4. Corriger les permissions de la clé privée
docker exec -u root mailserver chown -R opendkim:opendkim /etc/opendkim/keys/
docker exec -u root mailserver chmod 640 /etc/opendkim/keys/l2-3.ephec-ti.be/mail.private

# 5. Redémarrer
docker compose down && docker compose up -d
```

**En-tête DKIM dans un mail reçu :**

```
DKIM-Signature: v=1; a=rsa-sha256; c=relaxed/simple; d=l2-3.ephec-ti.be;
    s=mail; t=1775767431;
    bh=ztfyxvahrPTFtR3w1huSke2WGX5lkMGLqmeIFbMxFBQ=;
    h=To:From:Subject;
    b=jDmxfSCs5IPAMXEtuuQkjmiBPruDm58mRZit0PYGKj1yCzpzzBg...
```

La présence de ce header confirme que le mail est bien signé avec la clé privée du domaine. Le serveur destinataire peut vérifier la signature en récupérant la clé publique via le DNS (`mail._domainkey.l2-3.ephec-ti.be`).

**Score mail-tester.com : 10/10** 

### 2.2.4. DMARC

**Record configuré :**

```dns
_dmarc IN TXT "v=DMARC1; p=none; rua=mailto:postmaster@l2-3.ephec-ti.be"
```

La politique `p=none` signifie que les mails échouant aux vérifications SPF/DKIM sont quand même livrés, mais un rapport est envoyé à `postmaster@l2-3.ephec-ti.be`. C'est la politique recommandée pour commencer, avant de passer à `p=quarantine` ou `p=reject` une fois la configuration stabilisée.

**Résultat MXToolbox DMARC Lookup :** record valide 

**Score SpamAssassin (via mail-tester.com) :** 10/10

Les points positifs sont la présence de SPF, DKIM et DMARC valides. Pour optimiser davantage :
- Configurer le PTR record (en attente du prof)
- Passer DMARC à `p=quarantine` une fois stable
- S'assurer que le contenu des mails ne contient pas de mots-clés suspects

---

## 2.3. Filtrage du spam

### Activation de Rspamd

> Note : docker-mailserver v15.1.0 a remplacé SpamAssassin par **Rspamd**. La variable `ENABLE_SPAMASSASSIN=1` n'a plus d'effet. Il faut utiliser `ENABLE_RSPAMD=1`.

Dans `mailserver.env` :

```
ENABLE_RSPAMD=1
```

Redémarrage :

```bash
docker compose down && docker compose up -d

# Vérifier que Rspamd tourne
docker exec mailserver ps aux | grep rspamd
```

### Validation avec un mail valide

En envoyant un mail de user1 vers user2, les logs montrent :

```
amavis: Passed CLEAN {RelayedInbound}, Hits: 0.523
```

Score très bas (0.523) → mail propre, non identifié comme spam ✅

### Validation avec un mail suspect

Pour tester avec un mail à haut score de spam, envoyer un mail contenant le texte **GTUBE** (Generic Test for Unsolicited Bulk Email) :

```
XJS*C4JDBQADN1.NSBN3*2IDNEN*GTUBE-STANDARD-ANTI-UBE-TEST-EMAIL*C.34X
```

Ce contenu est reconnu par tous les filtres anti-spam et devrait générer un score élevé, déplaçant le mail dans le dossier Junk (selon la configuration `SPAMASSASSIN_SPAM_TO_INBOX=1` et `MOVE_SPAM_TO_JUNK=1`).

# 📋 MÉMO — TP7 : Toutes les commandes du début à la fin

## Étape 1 — Préparer le DNS

```bash
nano ~/dns/l2-3.zone
```

Ajouter dans le fichier de zone (et incrémenter le serial !) :

```dns
@      IN  MX  10  mail.l2-3.ephec-ti.be.
mail   IN  A       <IP_VPS>
@      IN  TXT "v=spf1 ip4:<IP_VPS> mx -all"
_dmarc IN  TXT "v=DMARC1; p=none; rua=mailto:postmaster@l2-3.ephec-ti.be"
```

Redémarrer le DNS et vérifier :

```bash
docker restart dns
dig @<IP_VPS> MX l2-3.ephec-ti.be
dig @<IP_VPS> TXT l2-3.ephec-ti.be
```

## Étape 2 — Récupérer les fichiers docker-mailserver

```bash
mkdir ~/mail && cd ~/mail
DMS_GITHUB_URL="https://raw.githubusercontent.com/docker-mailserver/docker-mailserver/master"
wget "${DMS_GITHUB_URL}/compose.yaml"
wget "${DMS_GITHUB_URL}/mailserver.env"
```

## Étape 3 — Configurer compose.yaml

```bash
nano ~/mail/compose.yaml
```

Modifier/ajouter :

```yaml
hostname: mail.l2-3.ephec-ti.be
volumes:
  - ./docker-data/dms/mail-data/:/var/mail/
  - ./docker-data/dms/mail-state/:/var/mail-state/
  - ./docker-data/dms/mail-logs/:/var/log/mail/
  - ./docker-data/dms/config/:/tmp/docker-mailserver/
  - /etc/letsencrypt:/etc/letsencrypt:ro
  - ./docker-data/dms/config/opendkim/keys:/etc/opendkim/keys
```

## Étape 4 — Configurer mailserver.env

```bash
nano ~/mail/mailserver.env
```

Modifier :

```
SSL_TYPE=letsencrypt
ENABLE_RSPAMD=1
SPAMASSASSIN_SPAM_TO_INBOX=1
MOVE_SPAM_TO_JUNK=1
```

## Étape 5 — Démarrer le serveur mail

```bash
cd ~/mail
docker compose up -d
docker logs mailserver -f  # Surveiller le démarrage
```

## Étape 6 — Créer les utilisateurs (dans les 2 minutes !)

```bash
docker exec -it mailserver setup email add user1@l2-3.ephec-ti.be
docker exec -it mailserver setup email add user2@l2-3.ephec-ti.be
docker exec -it mailserver setup alias add postmaster@l2-3.ephec-ti.be user1@l2-3.ephec-ti.be

# Vérifier
docker exec mailserver setup email list
```

## Étape 7 — Configurer DKIM

```bash
# Générer les clés
docker exec mailserver setup config dkim domain l2-3.ephec-ti.be

# Récupérer la clé publique
sudo cat ~/mail/docker-data/dms/config/opendkim/keys/l2-3.ephec-ti.be/mail.txt

# Ajouter le record dans la zone DNS (incrémenter le serial !)
nano ~/dns/l2-3.zone
# Ajouter :
# mail._domainkey IN TXT ( "v=DKIM1; h=sha256; k=rsa; " "p=<clé publique>" )

# Corriger les permissions de la clé privée
docker exec -u root mailserver chown -R opendkim:opendkim /etc/opendkim/keys/
docker exec -u root mailserver chmod 640 /etc/opendkim/keys/l2-3.ephec-ti.be/mail.private

# Redémarrer le DNS et le serveur mail
docker restart dns
cd ~/mail && docker compose restart

# Vérifier que DKIM signe bien les mails
docker logs mailserver | grep "DKIM-Signature field added"
```

## Étape 8 — Demander le PTR au professeur

Envoyer un mail à M. Van den Schrieck avec :
- **Nom souhaité :** `mail.l2-3.ephec-ti.be`
- **IP :** `91.134.137.240`
- **Nom DNS actuel :** `vps-8133291d.vps.ovh.net`

## Étape 9 — Vérifications finales

```bash
# Vérifier tous les records DNS publiquement
dig @<IP_VPS> MX l2-3.ephec-ti.be
dig @<IP_VPS> TXT l2-3.ephec-ti.be                    # SPF
dig @<IP_VPS> TXT _dmarc.l2-3.ephec-ti.be             # DMARC
dig @<IP_VPS> TXT mail._domainkey.l2-3.ephec-ti.be    # DKIM

# Vérifier que DKIM signe les mails
docker logs mailserver | grep "DKIM-Signature field added"

# Vérifier que Rspamd tourne
docker exec mailserver ps aux | grep rspamd

# Vérifier le score anti-spam dans les logs
docker logs mailserver | grep "Hits:"
```

## Étape 10 — Tests externes

```bash
# Test complet sur mail-tester.com (max 3 fois/jour)
# Aller sur https://www.mail-tester.com
# Envoyer un mail depuis Thunderbird vers l'adresse générée
# → Score attendu : 10/10

# Test authentification automatique
# Envoyer un mail depuis Thunderbird vers check-auth2@verifier.port25.com
# → Réponse automatique avec rapport SPF/DKIM/DMARC

# Test MXToolbox
# https://mxtoolbox.com → "Test Email Server" → l2-3.ephec-ti.be
```

## Résolution des problèmes courants

| Problème | Cause probable | Solution |
|----------|---------------|----------|
| `no signing table match` | KeyTable pointe vers mauvais chemin | Vérifier que la clé est dans `/etc/opendkim/keys/` |
| `Permission denied` sur la clé | Mauvais propriétaire | `chown -R opendkim:opendkim /etc/opendkim/keys/` |
| `key data is not secure` | Clé dans `/tmp` | Copier la clé dans `/etc/opendkim/keys/` |
| SERVFAIL sur DNS | Anciens fichiers DNSSEC en conflit | Utiliser un volume Docker propre : `docker volume create bind-cache` |
| Rspamd ne démarre pas | Variable mal configurée | Vérifier `ENABLE_RSPAMD=1` dans mailserver.env et faire `docker compose down && up` |
| Mail rejeté par Gmail | PTR manquant + DKIM non signé | Configurer PTR + vérifier signature DKIM dans les logs |