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
