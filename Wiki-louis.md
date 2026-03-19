# 🛠️ Setup Serveur Debian (SSH, UFW, Fail2Ban, Docker)

## 🔄 Mettre à jour le système

```bash
sudo apt update && sudo apt upgrade -y && sudo apt autoremove -y
```

---

## 🔐 Modifier le port SSH

```bash
sudo nano /etc/ssh/sshd_config
# mettre : Port 54321
sudo systemctl restart ssh
```

---

## 👤 Créer un utilisateur (principe du moindre privilège)

```bash
sudo adduser devuser
sudo usermod -aG sudo devuser
sudo usermod -aG docker devuser
```

---

## 🔑 Authentification SSH par clé

### PC (Windows)

```powershell
ssh-keygen
type $env:USERPROFILE\.ssh\id_ed25519.pub
```

### Serveur

```bash
ssh devuser@IP -p PORT

mkdir -p ~/.ssh
nano ~/.ssh/authorized_keys
chmod 700 ~/.ssh
chmod 600 ~/.ssh/authorized_keys
```

### Test

```bash
ssh devuser@IP -p PORT
```

### Alternative rapide

```powershell
type $env:USERPROFILE\.ssh\id_ed25519.pub | ssh devuser@IP -p PORT "cat >> ~/.ssh/authorized_keys"
```

### Sécurité (optionnel)

```bash
sudo nano /etc/ssh/sshd_config
# mettre : PasswordAuthentication no
sudo systemctl restart ssh
```

---

## 🚫 Désactiver le login root SSH

```bash
sudo nano /etc/ssh/sshd_config
# mettre : PermitRootLogin no

sudo systemctl restart ssh

# test
ssh root@IP -p PORT
```

---

## 🔥 Pare-feu UFW

```bash
sudo apt install ufw -y
sudo ufw reset

sudo ufw default deny incoming
sudo ufw default allow outgoing

sudo ufw allow 54321/tcp
sudo ufw allow 53/tcp
sudo ufw allow 53/udp

sudo ufw enable
sudo ufw status verbose
```

### Modifier un port

```bash
sudo ufw allow NEW_PORT/tcp
sudo ufw delete allow OLD_PORT/tcp
sudo ufw status numbered
```

---

## 🛡️ Fail2Ban (anti brute-force)

```bash
sudo apt update
sudo apt install fail2ban -y

sudo cp /etc/fail2ban/jail.conf /etc/fail2ban/jail.local
sudo nano /etc/fail2ban/jail.local
```

Dans la section `[sshd]`, mettre :

```ini
[sshd]
enabled = true
port = 54321
maxretry = 5
bantime = 1h
findtime = 10m
```

Puis :

```bash
sudo systemctl enable fail2ban
sudo systemctl restart fail2ban

sudo fail2ban-client status
sudo fail2ban-client status sshd
```

---

## 🐳 Docker Compose (Hello World)

### 1. Créer le fichier

```bash
nano docker-compose.yml
```

### 2. Contenu du fichier

```yaml
version: "3.8"

services:
  hello:
    image: nginx:latest
    container_name: hello_world
    ports:
      - "8080:80"
    restart: unless-stopped
```

### 3. Lancer

```bash
docker compose up -d
```

### 4. Vérifier

```bash
docker ps
```

### 5. Tester

```bash
curl http://localhost:8080
# ou http://IP:8080
```




# 🛠️ Serveur DNS Autoritaire BIND (Docker)

## 🔧 Désactivation du DNS système

``` bash
sudo systemctl stop systemd-resolved
sudo systemctl disable systemd-resolved
```

------------------------------------------------------------------------

## 🚀 Lancer un conteneur BIND simple

``` bash
docker run -d \
  --name=dns \
  -p 53:53/udp \
  -p 53:53/tcp \
  internetsystemsconsortium/bind9:9.18
```

Supprimer un conteneur :

``` bash
docker rm -f dns
```

------------------------------------------------------------------------

## 🔍 Installer dig (test DNS)

``` bash
sudo apt install dnsutils -y
dig @localhost www.google.com
```

------------------------------------------------------------------------

## 📁 Création des fichiers de configuration

### named.conf

``` conf
options {
    directory "/var/cache/bind";

    version "not currently available";

    allow-query { any; };
    allow-query-cache { none; };
    recursion no;
};

zone "l2-3.ephec-ti.be" {
    type master;
    file "/etc/bind/l2-3.zone";
    allow-transfer { none; };
};
```

### l2-3.zone

``` dns
$TTL 86400
@   IN  SOA ns.l2-3.ephec-ti.be. admin.l2-3.ephec-ti.be. (
        2026031901
        3600
        1800
        604800
        86400
)

@       IN  NS  ns.l2-3.ephec-ti.be.
ns      IN  A   91.134.137.55
www     IN  A   91.134.137.55
web     IN  A   91.134.137.55
test    IN  A   91.134.137.55
```

------------------------------------------------------------------------

## 🐳 Lancer BIND avec les fichiers montés

``` bash
docker run -d \
  --name=dns \
  -p 53:53/udp \
  -p 53:53/tcp \
  --mount type=bind,source=$(pwd)/named.conf,target=/etc/bind/named.conf \
  --mount type=bind,source=$(pwd)/l2-3.zone,target=/etc/bind/l2-3.zone \
  internetsystemsconsortium/bind9:9.18
```

------------------------------------------------------------------------

## 🏗️ Construction d'une image Docker

### Dockerfile

``` dockerfile
FROM internetsystemsconsortium/bind9:9.18

COPY named.conf /etc/bind/named.conf
COPY l2-3.zone /etc/bind/l2-3.zone

RUN chown -R bind:bind /etc/bind/

CMD ["-g", "-c", "/etc/bind/named.conf", "-u", "bind"]
```

### Build et run

``` bash
docker build -t bind-l2-3 .

docker run -d \
  --name=dns \
  -p 53:53/udp \
  -p 53:53/tcp \
  bind-l2-3
```

------------------------------------------------------------------------

## 🔐 DNSSEC

Ajouter dans la zone dans named.conf :

``` conf
inline-signing yes;
dnssec-policy default;
```

### Test

``` bash
dig @localhost www.l2-3.ephec-ti.be +dnssec
```
