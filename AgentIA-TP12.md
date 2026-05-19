# TP : Construire un agent IA depuis zéro

> **Objectif** : Comprendre pourquoi chaque composant d'un agent existe, en le construisant soi-même.
> 
> **Prérequis** : Un VPS Debian/Ubuntu avec Docker installé, accès SSH.

---

## Vue d'ensemble

```
[Étape 0]  Ollama : installation + llmfit
[Étape 1]  Premier appel API
[Étape 2]  Mémoire de conversation (assistant.py)
[Étape 3]  Appels d'outils et sortie structurée
[Étape 4]  RAG par grep (clients.csv)
[Étape 5]  Boucle ReAct et validation humaine (HITL)
```

---

## Étape 0 : Installer Ollama et charger le modèle

Ollama est un service qui tourne en local et expose les LLMs via une API REST sur le port 11434.

### 1. Démarrer le service

```bash
docker run -d \
  -v ollama:/root/.ollama \
  -p 11434:11434 \
  -e OLLAMA_KEEP_ALIVE=-1 \
  --name ollama \
  ollama/ollama
```

> `OLLAMA_KEEP_ALIVE=-1` : garde le modèle chargé en RAM en permanence (évite 20-30s de rechargement à chaque exercice).

**RAM insuffisante ? Créer un fichier swap :**

```bash
sudo fallocate -l 2G /swapfile && sudo chmod 600 /swapfile && sudo mkswap /swapfile && sudo swapon /swapfile
```

Vérifier avec `free -h`. Ce swap disparaît au redémarrage.

### 2. Vérifier quel modèle la machine peut faire tourner

```bash
curl -fsSL https://llmfit.axjns.dev/install.sh | sh
llmfit
```

`llmfit` analyse la RAM et le CPU, et liste les modèles compatibles classés par performance. Appuyer sur `q` pour quitter.

> Sur un petit VPS (< 4 GB RAM), utiliser `qwen2.5:1.5b`. Avec plus de RAM, des modèles plus performants sont disponibles.

### 3. Télécharger le modèle

```bash
docker exec -it ollama ollama run qwen2.5:1.5b
```

Tester en posant une question dans le terminal. `/bye` pour sortir.

### 4. Vérifier que l'API répond

```bash
curl http://localhost:11434/api/tags
```

Résultat attendu : du JSON avec `qwen2.5:1.5b` dedans.

---

## Étape 1 : Premier appel API

Ollama écoute sur le port 11434 et expose une API REST.

```bash
curl http://localhost:11434/api/generate -d '{
  "model": "qwen2.5:1.5b",
  "prompt": "Dis bonjour en une phrase.",
  "stream": false
}'
```

Résultat attendu : du JSON avec un champ `response` contenant une phrase.

> **Note** : `/api/generate` prend un prompt simple. Dans le code Python, on utilisera `/api/chat` qui prend un tableau de messages pour gérer l'historique.

### Ce que ça démontre

Le modèle tourne en local. Aucune requête ne part sur internet. C'est pourquoi les hôpitaux et les administrations font tourner les LLMs en local.

---

## Étape 2 : Mémoire de conversation

### Prérequis Python

```bash
sudo apt install python3.11-venv -y
python3 -m venv .venv
source .venv/bin/activate
pip install requests mcp
```

> `source .venv/bin/activate` est à relancer à chaque nouvelle session terminal.

### Concept clé

Un LLM est **amnésique par conception**. Chaque appel API repart de zéro. La "mémoire" est une liste de messages que l'application renvoie à chaque appel.

Les trois rôles de l'API :

| Rôle | Qui parle | Quand l'utiliser |
|------|-----------|-----------------|
| `system` | Le développeur | Instructions permanentes (personnalité, règles, format) |
| `user` | L'humain | Ce que l'utilisateur vient de taper |
| `assistant` | Le modèle | Ce que le modèle a répondu lors d'un tour précédent |

### Code : `assistant.py`

```python
import requests

OLLAMA_URL = "http://localhost:11434/api/chat"
MODEL = "qwen2.5:1.5b"

messages = [
    {"role": "system", "content": "Tu es un assistant technique concis. Réponds en 2 phrases maximum."}
]

print("=== Assistant IA Démarré (tapez 'quit' pour quitter) ===")

while True:
    user_input = input("\nVous: ")
    if user_input.lower() in ['quit', 'exit']:
        break

    messages.append({"role": "user", "content": user_input})

    payload = {"model": MODEL, "messages": messages, "stream": False}
    response = requests.post(OLLAMA_URL, json=payload).json()
    bot_reply = response["message"]["content"]
    print(f"\nAgent: {bot_reply}")

    messages.append({"role": "assistant", "content": bot_reply})

    print(f"  [DEBUG] Historique : {len(messages)} messages en mémoire")
```

### Test

Dire "Je m'appelle Alice", puis "Comment je m'appelle ?". L'agent doit s'en souvenir.

Le compteur `[DEBUG]` augmente à chaque échange — c'est la mémoire qui grandit.

---

## Étape 3 : Appels d'outils et sortie structurée

### Concept clé

Un LLM génère du texte, rien d'autre. Ce qui donne l'illusion d'action, c'est le script qui surveille ce texte et déclenche quelque chose quand il y repère un motif convenu.

### 3a — Le problème : parsing de chaîne fragile

Modifier le System Prompt et ajouter la gestion d'outil :

```python
import requests
import datetime

OLLAMA_URL = "http://localhost:11434/api/chat"
MODEL = "qwen2.5:1.5b"

messages = [
    {"role": "system", "content": "Si l'utilisateur demande l'heure, réponds UNIQUEMENT par le texte <GET_TIME>. Ne dis rien d'autre."}
]

print("=== Assistant IA Démarré (tapez 'quit' pour quitter) ===")

while True:
    user_input = input("\nVous: ")
    if user_input.lower() in ['quit', 'exit']:
        break

    messages.append({"role": "user", "content": user_input})

    payload = {"model": MODEL, "messages": messages, "stream": False}
    response = requests.post(OLLAMA_URL, json=payload).json()
    bot_reply = response["message"]["content"]
    messages.append({"role": "assistant", "content": bot_reply})

    print(f"  [DEBUG] Sortie brute du modèle : {bot_reply}")

    if "<GET_TIME>" in bot_reply:
        heure = datetime.datetime.now().strftime("%H:%M:%S")
        print(f"  [OUTIL] Heure système → {heure}")
        messages.append({
            "role": "user",
            "content": f"[SYSTÈME - Résultat Outil] Heure : {heure}. Formule ta réponse finale."
        })
        response2 = requests.post(OLLAMA_URL, json={"model": MODEL, "messages": messages, "stream": False}).json()
        final_reply = response2["message"]["content"]
        messages.append({"role": "assistant", "content": final_reply})
        print(f"\nAgent: {final_reply}")
    else:
        print(f"\nAgent: {bot_reply}")
```

**Problème observé** : demander l'heure 3 fois de suite donne des sorties différentes :
- `GET_TIME` (sans les `< >`) → le `if` ne matche pas
- `14:00` directement → le modèle hallucine l'heure au lieu d'appeler l'outil

### 3b — La solution : forcer une sortie JSON

```python
import requests
import json
import datetime

OLLAMA_URL = "http://localhost:11434/api/chat"
MODEL = "qwen2.5:1.5b"

messages = [
    {"role": "system", "content": """\
Tu es un assistant. Pour CHAQUE message, réponds UNIQUEMENT en JSON valide, rien d'autre.
Format si l'utilisateur veut l'heure : {"action": "GET_TIME"}
Format pour toute autre réponse   : {"action": "RESPOND", "message": "ta réponse ici"}"""}
]

print("=== Assistant IA Démarré (tapez 'quit' pour quitter) ===")

while True:
    user_input = input("\nVous: ")
    if user_input.lower() in ['quit', 'exit']:
        break

    messages.append({"role": "user", "content": user_input})

    # "format": "json" force Ollama à produire du JSON syntaxiquement valide
    payload = {"model": MODEL, "messages": messages, "stream": False, "format": "json"}
    response = requests.post(OLLAMA_URL, json=payload).json()
    raw_reply = response["message"]["content"]
    messages.append({"role": "assistant", "content": raw_reply})

    print(f"  [DEBUG] Sortie brute : {raw_reply}")

    try:
        data = json.loads(raw_reply)
        if data["action"] == "GET_TIME":
            heure = datetime.datetime.now().strftime("%H:%M:%S")
            print(f"  [OUTIL] Heure → {heure}")
            messages.append({"role": "user", "content": f"[SYSTÈME] Heure : {heure}. Formule ta réponse en JSON."})
            response2 = requests.post(OLLAMA_URL, json={"model": MODEL, "messages": messages, "stream": False, "format": "json"}).json()
            final = json.loads(response2["message"]["content"])
            messages.append({"role": "assistant", "content": response2["message"]["content"]})
            print(f"\nAgent: {final.get('message', final)}")
        elif data["action"] == "RESPOND":
            print(f"\nAgent: {data['message']}")
    except (json.JSONDecodeError, KeyError) as e:
        print(f"  [⚠️ ERREUR] Réponse non-JSON : {raw_reply}")
```

Avec `"format": "json"`, l'outil se déclenche de façon fiable à chaque fois.

---

## Étape 4 : RAG par grep

### Concept clé

**RAG = Retrieval-Augmented Generation** : chercher une information dans une source externe, et la coller dans le prompt avant que le LLM réponde. Un simple grep suffit pour commencer.

### 1. Créer `clients.csv`

```bash
nano clients.csv
```

```
1,Jean Dupont,Premium,Paris
2,Alice Martin,Standard,Lyon
3,Bob Lee,Premium,Marseille
4,Sophie Renard,Standard,Bordeaux
5,Marc Girard,Enterprise,Paris
```

### 2. Mettre à jour `assistant.py`

```python
import requests
import json
import datetime

OLLAMA_URL = "http://localhost:11434/api/chat"
MODEL = "qwen2.5:1.5b"

messages = [
    {"role": "system", "content": """\
Tu es un assistant CRM. Pour CHAQUE message, réponds UNIQUEMENT en JSON valide.
Si l'utilisateur veut l'heure              : {"action": "GET_TIME"}
Si l'utilisateur parle d'un client         : {"action": "SEARCH_CLIENT", "nom": "prénom nom exact"}
Pour toute autre réponse                   : {"action": "RESPOND", "message": "ta réponse"}"""}
]

print("=== Assistant CRM Démarré (tapez 'quit' pour quitter) ===")

while True:
    user_input = input("\nVous: ")
    if user_input.lower() in ['quit', 'exit']:
        break

    messages.append({"role": "user", "content": user_input})

    payload = {"model": MODEL, "messages": messages, "stream": False, "format": "json"}
    response = requests.post(OLLAMA_URL, json=payload).json()
    raw_reply = response["message"]["content"]
    messages.append({"role": "assistant", "content": raw_reply})

    print(f"  [DEBUG] Sortie brute : {raw_reply}")

    try:
        data = json.loads(raw_reply)

        if data["action"] == "GET_TIME":
            heure = datetime.datetime.now().strftime("%H:%M:%S")
            print(f"  [OUTIL] Heure → {heure}")
            messages.append({"role": "user", "content": f"[SYSTÈME] Heure : {heure}. Formule ta réponse en JSON."})
            response2 = requests.post(OLLAMA_URL, json={"model": MODEL, "messages": messages, "stream": False, "format": "json"}).json()
            final = json.loads(response2["message"]["content"])
            messages.append({"role": "assistant", "content": response2["message"]["content"]})
            print(f"\nAgent: {final.get('message', final)}")

        elif data["action"] == "SEARCH_CLIENT":
            nom = data.get("nom", "")
            print(f"  [OUTIL] Recherche '{nom}' dans clients.csv")
            resultat = "Client non trouvé."
            with open("clients.csv", "r") as f:
                for ligne in f:
                    if nom.lower() in ligne.lower():
                        resultat = ligne.strip()
                        break
            print(f"  [RAG] Résultat → {resultat}")
            messages.append({
                "role": "user",
                "content": f"[SYSTÈME - Résultat RAG] {resultat}. Formule ta réponse finale en JSON."
            })
            response2 = requests.post(OLLAMA_URL, json={"model": MODEL, "messages": messages, "stream": False, "format": "json"}).json()
            final = json.loads(response2["message"]["content"])
            messages.append({"role": "assistant", "content": response2["message"]["content"]})
            print(f"\nAgent: {final.get('message', final)}")

        elif data["action"] == "RESPOND":
            print(f"\nAgent: {data['message']}")

    except (json.JSONDecodeError, KeyError) as e:
        print(f"  [⚠️ ERREUR] Réponse non-JSON : {raw_reply}")
```

### Tests

- `Donne-moi les infos sur Bob Lee` → trouve la ligne CSV et reformule en langage naturel
- `Qui sont les clients Premium ?` → limite du grep : s'arrête au premier résultat

> **Limite** : le grep ne gère pas les requêtes sémantiques ("le client VIP de la capitale"). Un vrai système utilise une base vectorielle (ChromaDB) pour ça.

---

## Étape 5 : Boucle ReAct et validation humaine (HITL)

### Concept clé

Différence fondamentale :

- **Chatbot** : question → réponse (1 aller-retour)
- **Agent** : question → [réflexion → action → observation] × N → réponse finale

Cette boucle s'appelle **ReAct** (Reason + Act) — formalisée par Google DeepMind et Princeton en 2022. C'est l'architecture de base de la quasi-totalité des agents IA modernes.

**HITL** (Human-In-The-Loop) : approbation humaine avant chaque action critique.

### Code : `assistant.py` final

```python
import requests
import json
import datetime

OLLAMA_URL = "http://localhost:11434/api/chat"
MODEL = "qwen2.5:1.5b"

messages = [
    {"role": "system", "content": """\
Tu es un assistant CRM. Pour CHAQUE message, réponds UNIQUEMENT en JSON valide.
Si l'utilisateur veut l'heure              : {"action": "GET_TIME"}
Si l'utilisateur parle d'un client         : {"action": "SEARCH_CLIENT", "nom": "prénom nom exact"}
Pour toute autre réponse                   : {"action": "RESPOND", "message": "ta réponse"}"""}
]

print("=== Assistant CRM Démarré (tapez 'quit' pour quitter) ===")

while True:
    user_input = input("\nVous: ")
    if user_input.lower() in ['quit', 'exit']:
        break

    messages.append({"role": "user", "content": json.dumps({"question": user_input})})

    max_iterations = 5
    iteration = 0
    tache_terminee = False

    while iteration < max_iterations and not tache_terminee:
        iteration += 1
        print(f"  [Réflexion {iteration}/{max_iterations}]")

        payload = {"model": MODEL, "messages": messages, "stream": False, "format": "json"}
        raw = requests.post(OLLAMA_URL, json=payload).json()["message"]["content"]
        messages.append({"role": "assistant", "content": raw})

        try:
            data = json.loads(raw)
        except json.JSONDecodeError:
            print(f"  [⚠️ ERREUR JSON] {raw}")
            break

        action = data.get("action", "RESPOND")

        if action == "GET_TIME":
            print(f"  [HITL] L'agent veut lire l'heure système.")
            confirmation = input("  Autoriser ? (o/n) : ")
            if confirmation.lower() != 'o':
                messages.append({"role": "user", "content": "[SYSTÈME] Action refusée. Adapte ta réponse."})
                continue
            heure = datetime.datetime.now().strftime("%H:%M:%S")
            print(f"  [OUTIL] Heure → {heure}")
            messages.append({"role": "user", "content": f"[SYSTÈME] Heure : {heure}. Continue."})

        elif action == "SEARCH_CLIENT":
            nom = data.get("nom", "")
            print(f"  [HITL] L'agent veut chercher '{nom}' dans la base clients.")
            confirmation = input("  Autoriser ? (o/n) : ")
            if confirmation.lower() != 'o':
                messages.append({"role": "user", "content": "[SYSTÈME] Action refusée. Adapte ta réponse."})
                continue
            resultat = "Client non trouvé."
            with open("clients.csv", "r") as f:
                for ligne in f:
                    if nom.lower() in ligne.lower():
                        resultat = ligne.strip()
                        break
            print(f"  [OUTIL] RAG → {resultat}")
            messages.append({"role": "user", "content": f"[SYSTÈME] {resultat}. Continue."})

        elif action == "RESPOND":
            print(f"\nAgent: {data.get('message', '')}")
            tache_terminee = True

    if not tache_terminee:
        print(f"\n[⚠️ TIMEOUT] L'agent n'a pas conclu en {max_iterations} itérations.")
```

### Test

Demander : `Quelle heure est-il et quel est le statut de Bob Lee ?`  
Répondre `o` aux deux confirmations HITL.

Les logs `[Réflexion]` montrent la boucle ReAct en action : réflexion → outil → observation → réflexion.

---

## Conclusion : Architecture complète

```
┌─────────────────────────────────────────────────────────────┐
│                    ARCHITECTURE FINALE                       │
│                                                             │
│  [Utilisateur]                                              │
│       │                                                     │
│       ▼                                                     │
│  ┌────────────────────────────────────────┐                 │
│  │            assistant.py                │                 │
│  │  System Prompt  ─► Identité & Format  │                 │
│  │  Historique     ─► Mémoire            │                 │
│  │  JSON structuré ─► Robustesse         │                 │
│  │  Boucle ReAct   ─► Autonomie          │                 │
│  │  HITL           ─► Gouvernance        │                 │
│  └──────────────┬─────────────────────────┘                 │
│                 │                                           │
│                 ▼                                           │
│  ┌──────────────────────────┐                               │
│  │     Ollama :11434         │  ← service local, zéro cloud │
│  │     qwen2.5:1.5b          │                               │
│  └──────────────────────────┘                               │
└─────────────────────────────────────────────────────────────┘
```

| Étape | Composant | Principe clé |
|-------|-----------|-------------|
| 0 | Ollama | Un LLM local = un service Docker sur un port |
| 1 | Premier appel API | Un LLM = un POST HTTP avec du JSON |
| 2 | Historique | La mémoire = une liste Python renvoyée à chaque appel |
| 3 | JSON structuré | Des sorties prévisibles rendent le code robuste |
| 4 | RAG grep | Injecter du contexte externe = base de tout assistant IA |
| 5 | ReAct + HITL | Autonomie bornée + validation humaine |

---

---

# MÉMO : Refaire le TP de A à Z

## Prérequis

- VPS Debian/Ubuntu avec Docker installé
- Accès SSH

---

## 1. Démarrer Ollama

```bash
docker run -d \
  -v ollama:/root/.ollama \
  -p 11434:11434 \
  -e OLLAMA_KEEP_ALIVE=-1 \
  --name ollama \
  ollama/ollama
```

## 2. (Optionnel) Créer un swap si RAM < 4 GB

```bash
sudo fallocate -l 2G /swapfile && sudo chmod 600 /swapfile && sudo mkswap /swapfile && sudo swapon /swapfile
```

## 3. Télécharger le modèle

```bash
docker exec -it ollama ollama run qwen2.5:1.5b
# Tester, puis /bye pour sortir
```

## 4. Vérifier l'API

```bash
curl http://localhost:11434/api/tags
# Doit afficher du JSON avec qwen2.5:1.5b
```

## 5. Préparer l'environnement Python

```bash
sudo apt install python3.11-venv -y
python3 -m venv .venv
source .venv/bin/activate
pip install requests mcp
```

## 6. Créer clients.csv

```bash
cat > clients.csv << 'EOF'
1,Jean Dupont,Premium,Paris
2,Alice Martin,Standard,Lyon
3,Bob Lee,Premium,Marseille
4,Sophie Renard,Standard,Bordeaux
5,Marc Girard,Enterprise,Paris
EOF
```

## 7. Créer assistant.py (version finale étape 5)

```bash
cat > assistant.py << 'PYEOF'
import requests
import json
import datetime

OLLAMA_URL = "http://localhost:11434/api/chat"
MODEL = "qwen2.5:1.5b"

messages = [
    {"role": "system", "content": """\
Tu es un assistant CRM. Pour CHAQUE message, réponds UNIQUEMENT en JSON valide.
Si l'utilisateur veut l'heure              : {"action": "GET_TIME"}
Si l'utilisateur parle d'un client         : {"action": "SEARCH_CLIENT", "nom": "prénom nom exact"}
Pour toute autre réponse                   : {"action": "RESPOND", "message": "ta réponse"}"""}
]

print("=== Assistant CRM Démarré (tapez 'quit' pour quitter) ===")

while True:
    user_input = input("\nVous: ")
    if user_input.lower() in ['quit', 'exit']:
        break

    messages.append({"role": "user", "content": json.dumps({"question": user_input})})

    max_iterations = 5
    iteration = 0
    tache_terminee = False

    while iteration < max_iterations and not tache_terminee:
        iteration += 1
        print(f"  [Réflexion {iteration}/{max_iterations}]")

        payload = {"model": MODEL, "messages": messages, "stream": False, "format": "json"}
        raw = requests.post(OLLAMA_URL, json=payload).json()["message"]["content"]
        messages.append({"role": "assistant", "content": raw})

        try:
            data = json.loads(raw)
        except json.JSONDecodeError:
            print(f"  [⚠️ ERREUR JSON] {raw}")
            break

        action = data.get("action", "RESPOND")

        if action == "GET_TIME":
            print(f"  [HITL] L'agent veut lire l'heure système.")
            confirmation = input("  Autoriser ? (o/n) : ")
            if confirmation.lower() != 'o':
                messages.append({"role": "user", "content": "[SYSTÈME] Action refusée. Adapte ta réponse."})
                continue
            heure = datetime.datetime.now().strftime("%H:%M:%S")
            print(f"  [OUTIL] Heure → {heure}")
            messages.append({"role": "user", "content": f"[SYSTÈME] Heure : {heure}. Continue."})

        elif action == "SEARCH_CLIENT":
            nom = data.get("nom", "")
            print(f"  [HITL] L'agent veut chercher '{nom}' dans la base clients.")
            confirmation = input("  Autoriser ? (o/n) : ")
            if confirmation.lower() != 'o':
                messages.append({"role": "user", "content": "[SYSTÈME] Action refusée. Adapte ta réponse."})
                continue
            resultat = "Client non trouvé."
            with open("clients.csv", "r") as f:
                for ligne in f:
                    if nom.lower() in ligne.lower():
                        resultat = ligne.strip()
                        break
            print(f"  [OUTIL] RAG → {resultat}")
            messages.append({"role": "user", "content": f"[SYSTÈME] {resultat}. Continue."})

        elif action == "RESPOND":
            print(f"\nAgent: {data.get('message', '')}")
            tache_terminee = True

    if not tache_terminee:
        print(f"\n[⚠️ TIMEOUT] L'agent n'a pas conclu en {max_iterations} itérations.")
PYEOF
```

## 8. Lancer l'agent

```bash
source .venv/bin/activate   # si nouvelle session terminal
python3 assistant.py
```

## 9. Tests rapides

| Question | Outil attendu | Résultat attendu |
|----------|--------------|-----------------|
| `Quelle heure est-il ?` | GET_TIME | Heure système après confirmation HITL |
| `Infos sur Bob Lee` | SEARCH_CLIENT | `3,Bob Lee,Premium,Marseille` reformulé |
| `Bonjour, comment vas-tu ?` | RESPOND | Réponse directe sans outil |
| `Quelle heure est-il et statut de Bob Lee ?` | GET_TIME + SEARCH_CLIENT | Les deux outils enchaînés (selon le modèle) |

## Commandes de dépannage

```bash
# Vérifier qu'Ollama tourne
docker ps | grep ollama

# Relancer Ollama si arrêté
docker start ollama

# Vérifier l'API
curl http://localhost:11434/api/tags

# Réactiver l'environnement Python
source .venv/bin/activate

# Vérifier les fichiers présents
ls -la assistant.py clients.csv
```