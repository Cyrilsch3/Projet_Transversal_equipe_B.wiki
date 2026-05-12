# 📘 Wiki — Système de comptage Pico W ↔ Serveur HTTP

Projet : deux boutons sur un Raspberry Pi Pico W envoient des requêtes HTTP à un serveur Docker tournant sur un Mac. Le serveur valide chaque clic et renvoie une réponse JSON qui déclenche les LEDs.

---

## ⚠️ Avertissement — Setup de test uniquement

**Ce setup Docker est destiné au développement et au test, PAS à la production.**

Limitations actuelles :

- **Serveur Flask en mode développement** : le message `WARNING: This is a development server. Do not use it in a production deployment.` est explicite. Flask intégré n'est pas conçu pour gérer plusieurs requêtes simultanées de façon robuste ni pour résister à un usage prolongé.
- **Pas d'authentification** : n'importe quel appareil sur le LAN peut envoyer des requêtes au serveur et faire bouger le compteur.
- **HTTP en clair** : les données circulent sans chiffrement. C'est acceptable sur un LAN privé pour du test, mais pas si le service est exposé.
- **Pas de persistance** : si le conteneur redémarre, le compteur (côté Pico) reprend à zéro. Aucune base de données n'est utilisée.
- **Hébergé sur un Mac de développement** : le serveur s'arrête dès que Docker Desktop est fermé ou que le Mac s'endort.
- **Pas de monitoring, pas de logs persistants, pas de reverse proxy, pas de TLS.**

### Pour passer en production il faudrait :

- Remplacer Flask dev server par **Gunicorn** ou **uWSGI** derrière un reverse proxy **nginx** ou **Traefik**
- Ajouter **HTTPS** (Let's Encrypt via le reverse proxy)
- Mettre en place une **authentification** (clé API, token, mTLS pour les Pico)
- Ajouter une **base de données persistante** (SQLite, PostgreSQL) pour le compteur et l'historique
- Héberger sur un serveur stable (VPS, ou ton homelab Proxmox plutôt que le Mac)
- Configurer un `restart: always` et un **healthcheck** Docker
- Centraliser les **logs** (vers ton stack ELK existant par exemple)
- Sécuriser le réseau (VLAN dédié IoT, firewall, etc.)

---

## 🎯 Vue d'ensemble

```
┌──────────────────────┐         Wi-Fi          ┌──────────────────────┐
│   Raspberry Pi W     │   ───── POST ────►    │   Mac (Docker)        │
│   IP: 192.168.1.10   │                        │   IP: 192.168.1.134   │
│                      │   ◄── {"ok": ±1} ──    │   Port: 8080          │
│   - 2 boutons        │                        │   Flask + Docker      │
│   - 2 LEDs           │                        │                       │
└──────────────────────┘                        └──────────────────────┘
```

**Protocole :**
- Bouton Entrée → POST `{"click": 1}` → serveur répond `{"ok": 1}` → LED verte clignote
- Bouton Sortie → POST `{"click": -1}` → serveur répond `{"ok": -1}` → LED rouge clignote
- Délai anti-spam de 5 secondes entre deux appuis du même bouton

---

## 🔌 Câblage matériel

### Boutons (PULL_UP interne)

```
GP15 ── [Bouton Entrée] ── GND
GP14 ── [Bouton Sortie] ── GND
```

Quand `Pin.PULL_UP` est activé, la broche est à 1 par défaut et passe à 0 quand le bouton ferme le circuit vers GND. Pas besoin de résistance externe.

### LEDs

```
GP1  ── LED Entrée  ── 330Ω ── GND
GP0  ── LED Sortie  ── 330Ω ── GND
```

### Récapitulatif des pins

| Élément       | GPIO | Pin physique |
|---------------|------|--------------|
| Bouton Entrée | GP15 | 20           |
| Bouton Sortie | GP14 | 19           |
| LED Entrée    | GP1  | 2            |
| LED Sortie    | GP0  | 1            |
| GND           | —    | 3, 8, 13, 18, 23, 28, 33, 38 |

---

## 💻 Code MicroPython (Pico W)

À sauvegarder en `main.py` sur le Pico pour qu'il démarre automatiquement.

```python
from machine import Pin
import network
import socket
import ujson
import time


# =============================
# CONFIG WIFI  <-- À MODIFIER
# =============================

WIFI_SSID     = "TON_SSID_ICI"
WIFI_PASSWORD = "TON_MOT_DE_PASSE_ICI"

# IP fixe du Pico W
STATIC_IP    = "192.168.1.10"
SUBNET_MASK  = "255.255.255.0"
GATEWAY      = "192.168.1.1"
DNS_SERVER   = "192.168.1.1"


# =============================
# CONFIG SERVEUR DISTANT
# =============================

SERVER_IP   = "192.168.1.134"   # IP du Mac qui héberge le conteneur Docker
SERVER_PORT = 8080
SERVER_PATH = "/click"


# =============================
# CONFIG GLOBALE
# =============================

DELAI_BLOCAGE = 5000  # ms entre deux appuis du même bouton


# =============================
# CONNEXION WIFI
# =============================

def connect_wifi():
    wlan = network.WLAN(network.STA_IF)
    wlan.active(True)
    wlan.ifconfig((STATIC_IP, SUBNET_MASK, GATEWAY, DNS_SERVER))

    print("[WIFI] Connexion à", WIFI_SSID, "...")
    wlan.connect(WIFI_SSID, WIFI_PASSWORD)

    timeout = 15
    while not wlan.isconnected() and timeout > 0:
        print("[WIFI]  ... en attente")
        time.sleep(1)
        timeout -= 1

    if wlan.isconnected():
        print("[WIFI] Connecté ! Config:", wlan.ifconfig())
        return True
    else:
        print("[WIFI] Echec de connexion")
        return False


# =============================
# REQUETE HTTP
# =============================

def send_click(value):
    payload = ujson.dumps({"click": value})
    request = (
        "POST {path} HTTP/1.0\r\n"
        "Host: {host}\r\n"
        "Content-Type: application/json\r\n"
        "Content-Length: {length}\r\n"
        "\r\n"
        "{body}"
    ).format(path=SERVER_PATH, host=SERVER_IP, length=len(payload), body=payload)

    try:
        addr = socket.getaddrinfo(SERVER_IP, SERVER_PORT)[0][-1]
        s = socket.socket()
        s.settimeout(5)
        s.connect(addr)
        s.send(request.encode())

        response = b""
        while True:
            chunk = s.recv(512)
            if not chunk:
                break
            response += chunk
        s.close()

        body = response.split(b"\r\n\r\n", 1)[1] if b"\r\n\r\n" in response else response
        print("[HTTP] Réponse brute:", body)
        return ujson.loads(body)
    except Exception as e:
        print("[HTTP] Erreur:", e)
        return None


# =============================
# CLASSE SYSTEME PORTE
# =============================

class SystemePorte:
    def __init__(self, pin_bouton, pin_led, nom, valeur_retour):
        self.nom = nom
        self.valeur_retour = valeur_retour
        self.bouton = Pin(pin_bouton, Pin.IN, Pin.PULL_UP)
        self.led = Pin(pin_led, Pin.OUT)
        self.dernier_succes = 0

    def detect_click(self):
        if self.bouton.value() == 0:
            maintenant = time.ticks_ms()
            temps_ecoule = time.ticks_diff(maintenant, self.dernier_succes)

            if temps_ecoule < DELAI_BLOCAGE:
                secondes_restantes = (DELAI_BLOCAGE - temps_ecoule) // 1000
                print("Bouton [{}] bloqué. Attendez encore {}s.".format(
                    self.nom, secondes_restantes + 1))
                while self.bouton.value() == 0:
                    pass
                return None

            print("Bouton [{}] pressé !".format(self.nom))
            time.sleep_ms(20)
            while self.bouton.value() == 0:
                pass

            self.dernier_succes = time.ticks_ms()
            return self.valeur_retour
        return None

    def clignoter(self):
        self.led.on()
        time.sleep(0.3)
        self.led.off()


# =============================
# ACTION LED
# =============================

def handle_response(porte, response):
    if response is None:
        print("[LED] Pas de réponse du serveur")
        return

    ok = response.get("ok")
    if ok == porte.valeur_retour:
        print("[LED] Serveur OK pour [{}] (ok={})".format(porte.nom, ok))
        porte.clignoter()
    else:
        print("[LED] Réponse inattendue :", response)


# =============================
# CONFIGURATION MATERIELLE
# =============================

entree = SystemePorte(pin_bouton=15, pin_led=1, nom="Entrée (Vert)", valeur_retour=1)
sortie = SystemePorte(pin_bouton=14, pin_led=0, nom="Sortie (Rouge)", valeur_retour=-1)


# =============================
# BOUCLE PRINCIPALE
# =============================

if not connect_wifi():
    print("[SYS] Pas de WiFi, arrêt.")
else:
    print("Système démarré ! (Délai de 5s entre chaque appui activé)")
    compteur_total = 0

    while True:
        res_entree = entree.detect_click()
        if res_entree is not None:
            response = send_click(res_entree)
            if response is not None and response.get("ok") == entree.valeur_retour:
                compteur_total += res_entree
                print("Total:", compteur_total)
            handle_response(entree, response)

        res_sortie = sortie.detect_click()
        if res_sortie is not None:
            response = send_click(res_sortie)
            if response is not None and response.get("ok") == sortie.valeur_retour:
                compteur_total += res_sortie
                print("Total:", compteur_total)
            handle_response(sortie, response)

        time.sleep_ms(10)
```

---

## 🐳 Serveur Docker (Mac) — environnement de test

> 🚨 **Rappel** : ce conteneur utilise Flask en mode développement. Voir l'avertissement en haut du wiki pour les limites et ce qu'il faudrait pour passer en production.

### Structure des fichiers

```
~/pico-server/
├── app.py
├── requirements.txt
├── Dockerfile
└── docker-compose.yml
```

### `app.py`

```python
from flask import Flask, request, jsonify
from datetime import datetime
import sys

app = Flask(__name__)
sys.stdout.reconfigure(line_buffering=True)

@app.route("/click", methods=["POST"])
def click():
    timestamp = datetime.now().strftime("%H:%M:%S")
    client_ip = request.remote_addr

    print("=" * 60)
    print(f"[{timestamp}] Requête reçue de {client_ip}")
    print(f"  Headers: {dict(request.headers)}")
    print(f"  Body brut: {request.data}")

    try:
        data = request.get_json(force=True, silent=False)
        print(f"  JSON parsé: {data}")
    except Exception as e:
        print(f"  ERREUR parsing JSON: {e}")
        return jsonify({"error": "invalid json"}), 400

    click_value = data.get("click")
    response = {"ok": click_value}
    print(f"  Réponse envoyée: {response}")
    print("=" * 60)

    return jsonify(response)

@app.route("/", methods=["GET"])
def home():
    return "Serveur Pico OK. Endpoint: POST /click\n"

if __name__ == "__main__":
    print("[SERVEUR] Démarrage sur 0.0.0.0:8080")
    app.run(host="0.0.0.0", port=8080, debug=False)
```

### `requirements.txt`

```
flask==3.0.0
```

### `Dockerfile`

```dockerfile
FROM python:3.12-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY app.py .
EXPOSE 8080
CMD ["python", "-u", "app.py"]
```

### `docker-compose.yml`

⚠️ **Important** : le binding `0.0.0.0:` devant `8080:8080` est nécessaire sur Docker Desktop pour Mac pour que le port soit accessible depuis le réseau Wi-Fi (et donc depuis le Pico).

```yaml
services:
  pico-server:
    build: .
    container_name: pico-server
    ports:
      - "0.0.0.0:8080:8080"
    restart: unless-stopped
```

### Commande tout-en-un pour générer les fichiers

```bash
mkdir -p ~/pico-server && cd ~/pico-server && \
cat > app.py << 'EOF'
# (contenu de app.py)
EOF
cat > requirements.txt << 'EOF'
flask==3.0.0
EOF
cat > Dockerfile << 'EOF'
FROM python:3.12-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY app.py .
EXPOSE 8080
CMD ["python", "-u", "app.py"]
EOF
cat > docker-compose.yml << 'EOF'
services:
  pico-server:
    build: .
    container_name: pico-server
    ports:
      - "0.0.0.0:8080:8080"
    restart: unless-stopped
EOF
docker compose up --build
```

---

## ⚙️ Procédure de démarrage

### 1. Lance Docker Desktop sur le Mac

```bash
open -a Docker
# Attendre que la baleine 🐳 soit fixe dans la barre de menu
docker ps   # doit répondre sans erreur
```

### 2. Lance le serveur

```bash
cd ~/pico-server
docker compose up
# (ajoute -d pour le mettre en arrière-plan)
```

Sortie attendue :
```
pico-server  | [SERVEUR] Démarrage sur 0.0.0.0:8080
pico-server  |  * Running on http://0.0.0.0:8080
```

### 3. Trouve l'IP du Mac

```bash
ipconfig getifaddr en0   # ou en1 selon l'interface Wi-Fi
```

→ donne par exemple `192.168.1.134`. À mettre dans `SERVER_IP` du code Pico.

### 4. Test du serveur depuis le Mac

```bash
curl -v http://192.168.1.134:8080/click \
  -H "Content-Type: application/json" \
  -d '{"click": 1}'
```

Réponse attendue : `{"ok":1}`

### 5. Flash et démarre le Pico

Avec Thonny ou `mpremote`, copie le code en tant que `main.py` sur le Pico, puis reset.

Logs Pico attendus :
```
[WIFI] Connecté ! Config: ('192.168.1.10', '255.255.255.0', '192.168.1.1', '192.168.1.1')
Système démarré !
```

---

## 🐛 Dépannage

### Côté serveur

| Symptôme | Cause | Solution |
|----------|-------|----------|
| `Cannot connect to the Docker daemon` | Docker Desktop pas lancé | `open -a Docker`, attendre la baleine fixe |
| `Connection refused` depuis le LAN, OK en localhost | Port mappé uniquement sur 127.0.0.1 | Mettre `"0.0.0.0:8080:8080"` dans `ports` |
| Timeout sur le LAN | Pare-feu macOS bloque | Réglages Système → Réseau → Pare-feu, autoriser ou désactiver |

### Côté Pico

| Symptôme | Cause | Solution |
|----------|-------|----------|
| `[WIFI] Echec de connexion` | Mauvais SSID/mot de passe ou subnet inadapté | Vérifier les credentials ; le subnet `192.168.1.0/24` doit correspondre au réseau |
| Le Pico prend une autre IP que `192.168.1.10` | DHCP qui réattribue, ou `wlan.ifconfig()` appelé trop tôt/tard | Vérifier les logs ; certains réseaux ignorent l'IP statique côté client |
| HTTP timeout | Mauvaise IP serveur, port pas ouvert, mauvais subnet | Tester `curl` depuis le Mac d'abord ; vérifier `ipconfig getifaddr en0` |

### Analyse Wireshark

Filtres utiles :

```
ip.addr == 192.168.1.10                       # tout le trafic du Pico
ip.src == 192.168.1.10 and tcp.dstport == 8080  # requêtes sortantes vers le serveur
```

Pour décoder le HTTP sur le port 8080 dans Wireshark :
`Analyze → Decode As...` → TCP port `8080` → HTTP

#### Lecture des paquets

1. **`[SYN]`** du Pico vers le serveur → connexion demandée
2. **`[SYN, ACK]`** du serveur → connexion acceptée
3. **`[ACK]`** du Pico → handshake terminé
4. **HTTP POST `/click`** → body `{"click": 1}`
5. **HTTP/1.0 200 OK** → body `{"ok": 1}`
6. **`[FIN, ACK]`** des deux côtés → fermeture propre

**Si seuls des `[SYN]` apparaissent sans `[SYN, ACK]`** → le serveur ne répond pas (pas lancé, mauvais port, firewall, mauvais binding).

#### Astuce : Follow TCP Stream

Clic droit sur un paquet → **Follow → TCP Stream** : affiche tout l'échange HTTP en clair dans une fenêtre dédiée.

---

## 📋 Protocole d'échange

### Requête (Pico → Serveur)

```http
POST /click HTTP/1.0
Host: 192.168.1.134
Content-Type: application/json
Content-Length: 12

{"click": 1}
```

Valeurs possibles de `click` : `1` (entrée) ou `-1` (sortie).

### Réponse (Serveur → Pico)

```http
HTTP/1.0 200 OK
Content-Type: application/json
Content-Length: 9

{"ok": 1}
```

Valeurs possibles de `ok` :
- `1` ou `-1` → la LED correspondante clignote, le compteur est mis à jour
- toute autre valeur → LED ignorée, compteur non modifié (cas refus serveur)

---

## 🛠️ Commandes utiles

```bash
# Lancer le serveur en arrière-plan
docker compose up -d

# Suivre les logs en live
docker compose logs -f pico-server

# Arrêter
docker compose down

# Reconstruire après modification du code
docker compose up --build

# Voir les conteneurs qui tournent
docker ps

# Stopper un conteneur isolé
docker stop pico-server

# Voir l'IP locale du Mac
ipconfig getifaddr en0

# Voir la gateway par défaut
netstat -nr | grep default

# Tester le serveur en local
curl http://localhost:8080/click -H "Content-Type: application/json" -d '{"click": 1}'

# Tester depuis l'extérieur (autre machine sur le LAN)
curl http://192.168.1.134:8080/click -H "Content-Type: application/json" -d '{"click": 1}'
```

---

## 📝 Notes & chemin vers la production

Comme rappelé dans l'avertissement initial, **ce setup est un prototype de test**. Voici les évolutions concrètes pour le durcir :

- **Serveur WSGI de production** : remplacer `app.run()` par Gunicorn (`gunicorn -w 4 -b 0.0.0.0:8080 app:app`) pour gérer la concurrence correctement.
- **Reverse proxy** : ajouter nginx ou Traefik devant pour le TLS, le rate-limiting et le routage.
- **Logique métier côté serveur** : on peut rejeter certains clics en renvoyant `{"ok": 0}` (ex. limiter le nombre d'entrées, exiger une authentification, etc.). Le Pico ignorera automatiquement la LED.
- **Compteur partagé persistant** : actuellement le compteur tourne côté Pico et disparaît au reboot. Le déplacer côté serveur dans Redis ou SQLite pour persister et permettre plusieurs Pico.
- **HTTPS** : pas nécessaire en LAN privé pour du test, mais indispensable si exposé. Reverse proxy + Let's Encrypt.
- **Authentification** : token Bearer ou clé API dans les headers, ou mTLS si on veut faire les choses bien.
- **Persistance Docker** : ajouter un volume sur `/data` dans le conteneur pour logger les clics dans un fichier ou une DB.
- **Watchdog Pico** : ajouter un `wlan.isconnected()` périodique pour reconnecter automatiquement en cas de coupure Wi-Fi.
- **Healthcheck Docker** : ajouter un `healthcheck` dans `docker-compose.yml` pour que Docker redémarre automatiquement le conteneur en cas de plantage applicatif.
- **Hébergement stable** : migrer du Mac vers un LXC Proxmox ou un VPS pour que le service ne dépende plus d'une session utilisateur active.

## 🔀Ordinogramme
<p align="center">
<img width="476" height="819" alt="MQTT Connection and RFID-2026-05-12-084822" src="https://github.com/user-attachments/assets/052b90de-0707-40b1-a146-f2bcee47b890" />
</p>

## ⚡Schémas électroniques

