# 📑 Mémo Docker & SysAdmin - TP3 : Sécurisation VPS

Ce TP traite de la **protection périphérique autour des containers**
afin de sécuriser un VPS.

------------------------------------------------------------------------

# 1. Hygiène Système & Utilisateurs

Avant toute chose, on met à jour le système pour corriger les **failles
de sécurité connues**.

## Mise à jour

``` bash
sudo apt update && sudo apt upgrade -y
```

## Utilisateur restreint

Ne jamais travailler directement en **root**.

``` bash
adduser mon_user
usermod -aG sudo mon_user
usermod -aG docker mon_user
```

-   `adduser` : crée un nouvel utilisateur
-   `sudo` : permet d'exécuter des commandes administrateur
-   `docker` : permet d'utiliser Docker sans `sudo`

### Principe du moindre privilège

On utilise **sudo uniquement lorsque c'est nécessaire**.

------------------------------------------------------------------------

# 2. Sécurisation de SSH (le point le plus sensible)

Le fichier de configuration SSH :

    /etc/ssh/sshd_config

------------------------------------------------------------------------

## 2.1 Authentification par clés SSH

Plus sécurisé que l'utilisation d'un mot de passe.

### Sur ton PC (hôte)

``` bash
ssh-keygen -t ed25519
```

Cette commande génère : - une **clé privée** - une **clé publique**

### Envoyer la clé au VPS

``` bash
ssh-copy-id -p <PORT> mon_user@<IP_VPS>
```

### Tester la connexion

Si tout fonctionne, **aucun mot de passe ne sera demandé**.

------------------------------------------------------------------------

## 2.2 Durcir la configuration SSH

Modifier la configuration :

``` bash
sudo nano /etc/ssh/sshd_config
```

Paramètres recommandés :

    Port 2222
    PermitRootLogin no
    PasswordAuthentication no

Explication :

-   `Port 2222` : change le port SSH pour éviter les bots
-   `PermitRootLogin no` : empêche la connexion directe en root
-   `PasswordAuthentication no` : désactive les mots de passe (clés
    uniquement)

 **Important :** ne désactiver les mots de passe **qu'après avoir
testé les clés SSH**.

### Redémarrer le service

``` bash
sudo systemctl restart ssh
```

------------------------------------------------------------------------

# 3. Pare-feu (Firewall) : UFW

`ufw` (**Uncomplicated Firewall**) est une interface simple pour gérer
`iptables`.

## Stratégie

-   Bloquer **tout par défaut**
-   Autoriser uniquement les services nécessaires

### Configuration

``` bash
sudo ufw default deny incoming
sudo ufw default allow outgoing

sudo ufw allow 2222/tcp
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
sudo ufw allow 53/udp

sudo ufw enable
```

### Vérification

``` bash
sudo ufw status
```

Depuis ton PC :

``` bash
nmap -p 1-1000 <IP_VPS>
```

------------------------------------------------------------------------

# 4. Prévention d'intrusion : Fail2Ban

Fail2Ban surveille les logs et **bannit automatiquement les IP** qui
échouent trop de connexions.

Exemple de log surveillé :

    /var/log/auth.log

## Installation

``` bash
sudo apt install fail2ban
```

## Configuration

Créer un fichier local :

``` bash
sudo nano /etc/fail2ban/jail.local
```

Configuration :

``` ini
[sshd]
enabled = true
port = 2222
filter = sshd
logpath = /var/log/auth.log
maxretry = 3
bantime = 1h
```

### Redémarrer Fail2Ban

``` bash
sudo systemctl restart fail2ban
```

### Vérifier les IP bannies

``` bash
sudo fail2ban-client status sshd
```

------------------------------------------------------------------------

# 5. Outils de diagnostic utiles

  -----------------------------------------------------------------------
  Outil                               Utilité
  ----------------------------------- -----------------------------------
  `netstat -tunlp`                    Voir quels services écoutent sur
                                      quels ports

  `nmap <IP>`                         Scanner les ports ouverts depuis
                                      l'extérieur

  `sudo journalctl -u ssh`            Voir les logs de connexion SSH

  `systemctl status <service>`        Vérifier qu'un service tourne
                                      correctement
  -----------------------------------------------------------------------

------------------------------------------------------------------------

# 📌 Résumé rapide

**Bonnes pratiques :**

-   ne jamais travailler en **root**
-   utiliser **SSH par clés**
-   changer le **port SSH**
-   utiliser un **pare-feu**
-   surveiller les **tentatives d'intrusion**

La combinaison **SSH sécurisé + UFW + Fail2Ban** constitue la base de la
**sécurisation d'un VPS**.
