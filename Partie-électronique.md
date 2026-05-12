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

"""
Pico W RFID Reader → MQTT
Lit une carte RFID via MFRC522, publie l'UID sur MQTT,
et reçoit la réponse pour piloter les LEDs.

Topics :
- Publish : rfid/scan         {"uid": "AABBCCDD"}
- Subscribe : rfid/response/<UID>  {"status":"ok","ok":true/false,"name":"..."}
                               ou {"status":"pending","uid":"..."}
"""

from machine import Pin, SPI
from mfrc522 import MFRC522
from umqtt.simple import MQTTClient
import network
import ujson
import time
import ubinascii
import machine


# =============================
# CONFIG WIFI  <-- À MODIFIER
# =============================

WIFI_SSID     = "VOTRE_SSID_WIFI"
WIFI_PASSWORD = "VOTRE_MOT_DE_PASSE"

STATIC_IP    = "192.168.1.100"   # Adresse IP fixe désirée pour le Pico W
SUBNET_MASK  = "255.255.255.0"
GATEWAY      = "192.168.1.1"     # IP de votre box/routeur
DNS_SERVER   = "192.168.1.1"     # IP de votre box/routeur ou 8.8.8.8


# =============================
# CONFIG MQTT
# =============================

MQTT_BROKER   = "192.168.1.50"   # Remplacer par l'IP de votre serveur MQTT
MQTT_PORT     = 1883
MQTT_CLIENT_ID = b"pico-rfid-" + ubinascii.hexlify(machine.unique_id())

TOPIC_SCAN     = b"rfid/scan"
TOPIC_RESPONSE = b"rfid/response/"   # + UID

WAIT_RESPONSE_MS = 2000   # attente max d'une réponse après scan


# =============================
# CONFIG MATERIELLE
# =============================

# LEDs
led_entree = Pin(1, Pin.OUT)   # allumée pour entrée (ok=true)
led_sortie = Pin(0, Pin.OUT)   # allumée pour sortie (ok=false)

# RFID MFRC522 (SPI0) - câblage 
spi = SPI(0, baudrate=1_000_000, polarity=0, phase=0,
          sck=Pin(18), mosi=Pin(19), miso=Pin(16))
cs = Pin(17, Pin.OUT)
rst = Pin(22, Pin.OUT)
rst.value(0); time.sleep_ms(50); rst.value(1); time.sleep_ms(50)
reader = MFRC522(spi, cs)


# =============================
# WIFI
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
        print("[WIFI] Connecté :", wlan.ifconfig())
        return True
    print("[WIFI] Echec")
    return False


# =============================
# MQTT
# =============================

# État partagé entre on_message et la boucle
last_response = {"uid": None, "data": None}

def on_mqtt_message(topic, msg):
    """Callback appelée à chaque message MQTT reçu."""
    print("[MQTT] Reçu sur", topic, ":", msg)
    try:
        data = ujson.loads(msg)
        # On vérifie que le topic correspond à une réponse
        if topic.startswith(TOPIC_RESPONSE):
            uid_in_topic = topic[len(TOPIC_RESPONSE):].decode()
            last_response["uid"] = uid_in_topic
            last_response["data"] = data
    except Exception as e:
        print("[MQTT] Erreur parsing :", e)


def connect_mqtt():
    print("[MQTT] Connexion à", MQTT_BROKER, ":", MQTT_PORT)
    client = MQTTClient(
        client_id=MQTT_CLIENT_ID,
        server=MQTT_BROKER,
        port=MQTT_PORT,
        keepalive=60
    )
    client.set_callback(on_mqtt_message)
    client.connect()
    print("[MQTT] Connecté")
    return client


def publish_scan(client, uid):
    """Publie l'UID et s'abonne au topic de réponse pour cet UID."""
    response_topic = TOPIC_RESPONSE + uid.encode()

    # On s'abonne au topic de réponse spécifique
    client.subscribe(response_topic)
    print("[MQTT] Abonné à", response_topic)

    # On reset l'état avant publication
    last_response["uid"] = None
    last_response["data"] = None

    # Publication du scan
    payload = ujson.dumps({"uid": uid})
    client.publish(TOPIC_SCAN, payload, qos=1)
    print("[MQTT] Publié sur", TOPIC_SCAN, ":", payload)

    # Attente active de la réponse (max WAIT_RESPONSE_MS)
    start = time.ticks_ms()
    while time.ticks_diff(time.ticks_ms(), start) < WAIT_RESPONSE_MS:
        client.check_msg()  # non-bloquant
        if last_response["data"] is not None and last_response["uid"] == uid:
            response = last_response["data"]
            client.unsubscribe(response_topic)
            return response
        time.sleep_ms(20)

    # Timeout
    client.unsubscribe(response_topic)
    print("[MQTT] Pas de réponse dans le délai")
    return None


# =============================
# LED
# =============================

def handle_response(response):
    if response is None:
        # Pas de réponse : flash rapide des 2 LEDs
        for _ in range(2):
            led_entree.on(); led_sortie.on()
            time.sleep_ms(80)
            led_entree.off(); led_sortie.off()
            time.sleep_ms(80)
        return

    status = response.get("status")

    # Carte nouvelle ou en attente d'enregistrement
    if status == "pending":
        print("[LED] Carte en attente d'enregistrement")
        # Clignotement orange (les 2 LEDs alternées)
        for _ in range(3):
            led_entree.on(); led_sortie.off()
            time.sleep_ms(150)
            led_entree.off(); led_sortie.on()
            time.sleep_ms(150)
        led_sortie.off()
        return

    # Carte connue
    if status == "ok":
        name = response.get("name", "?")
        if response.get("ok") is True:
            print("[LED] ENTREE -", name)
            led_entree.on()
            time.sleep(2)
            led_entree.off()
        else:
            print("[LED] SORTIE -", name)
            led_sortie.on()
            time.sleep(2)
            led_sortie.off()
        return

    print("[LED] Réponse inattendue :", response)


# =============================
# LECTURE RFID
# =============================

def read_uid():
    """Retourne l'UID en hex MAJUSCULE ou None."""
    (stat, _) = reader.request(reader.REQIDL)
    if stat != reader.OK:
        return None

    (stat, raw_uid) = reader.anticoll()
    if stat != reader.OK or len(raw_uid) != 5:
        return None

    # Gestion UID 7 octets (cascade)
    if raw_uid[0] == 0x88:
        full_uid = raw_uid[1:4]
        reader.select_tag(raw_uid)
        reader._wreg(0x0D, 0x00)
        ser2 = [0x95, 0x20]
        (s2, recv2, _) = reader._tocard(0x0C, ser2)
        if s2 == reader.OK and len(recv2) == 5:
            full_uid += recv2[:4]
        else:
            full_uid = raw_uid[:4]
    else:
        full_uid = raw_uid[:4]

    uid_hex = "".join("{:02X}".format(b) for b in full_uid)
    reader.stop_crypto1()
    return uid_hex


# =============================
# BOUCLE PRINCIPALE
# =============================

if not connect_wifi():
    print("[SYS] Pas de WiFi, arrêt.")
else:
    # Connexion MQTT avec retry
    mqtt_client = None
    while mqtt_client is None:
        try:
            mqtt_client = connect_mqtt()
        except Exception as e:
            print("[MQTT] Échec :", e, "- retry dans 5s")
            time.sleep(5)

    print("Système RFID prêt. Approchez une carte du lecteur.")

    last_uid = None
    last_seen = 0
    DELAI_BLOCAGE = 3000   # ms anti-spam même carte

    while True:
        try:
            uid = read_uid()

            if uid is not None:
                now = time.ticks_ms()

                # Anti-spam : ignore si même carte trop rapide
                if uid == last_uid and time.ticks_diff(now, last_seen) < DELAI_BLOCAGE:
                    time.sleep_ms(100)
                    continue

                print("=" * 40)
                print("[RFID] Carte détectée :", uid)
                last_uid = uid
                last_seen = now

                # Publication + attente de réponse
                response = publish_scan(mqtt_client, uid)
                print("[MAIN] Réponse :", response)
                handle_response(response)

            # Reset last_uid si plus rien depuis 500ms
            elif time.ticks_diff(time.ticks_ms(), last_seen) > 500:
                last_uid = None

            time.sleep_ms(50)

        except OSError as e:
            print("[MQTT] Connexion perdue :", e, "- reconnexion")
            try:
                mqtt_client.disconnect()
            except:
                pass
            time.sleep(2)
            try:
                mqtt_client = connect_mqtt()
            except Exception as e2:
                print("[MQTT] Échec reconnexion :", e2)
                time.sleep(5)
```
À sauvegarder en `mfrc522.py` sur le Pico

```python
from machine import Pin, SPI
from os import uname


class MFRC522:

	OK = 0
	NOTAGERR = 1
	ERR = 2

	REQIDL = 0x26
	REQALL = 0x52
	AUTHENT1A = 0x60
	AUTHENT1B = 0x61

	def __init__(self, spi, cs):

		self.spi = spi
		self.cs = cs
		self.cs.value(1)
		self.spi.init()
		self.init()

	def _wreg(self, reg, val):

		self.cs.value(0)
		self.spi.write(b'%c' % int(0xff & ((reg << 1) & 0x7e)))
		self.spi.write(b'%c' % int(0xff & val))
		self.cs.value(1)

	def _rreg(self, reg):

		self.cs.value(0)
		self.spi.write(b'%c' % int(0xff & (((reg << 1) & 0x7e) | 0x80)))
		val = self.spi.read(1)
		self.cs.value(1)

		return val[0]

	def _sflags(self, reg, mask):
		self._wreg(reg, self._rreg(reg) | mask)

	def _cflags(self, reg, mask):
		self._wreg(reg, self._rreg(reg) & (~mask))

	def _tocard(self, cmd, send):

		recv = []
		bits = irq_en = wait_irq = n = 0
		stat = self.ERR

		if cmd == 0x0E:
			irq_en = 0x12
			wait_irq = 0x10
		elif cmd == 0x0C:
			irq_en = 0x77
			wait_irq = 0x30

		self._wreg(0x02, irq_en | 0x80)
		self._cflags(0x04, 0x80)
		self._sflags(0x0A, 0x80)
		self._wreg(0x01, 0x00)

		for c in send:
			self._wreg(0x09, c)
		self._wreg(0x01, cmd)

		if cmd == 0x0C:
			self._sflags(0x0D, 0x80)

		i = 2000
		while True:
			n = self._rreg(0x04)
			i -= 1
			if ~((i != 0) and ~(n & 0x01) and ~(n & wait_irq)):
				break

		self._cflags(0x0D, 0x80)

		if i:
			if (self._rreg(0x06) & 0x1B) == 0x00:
				stat = self.OK

				if n & irq_en & 0x01:
					stat = self.NOTAGERR
				elif cmd == 0x0C:
					n = self._rreg(0x0A)
					lbits = self._rreg(0x0C) & 0x07
					if lbits != 0:
						bits = (n - 1) * 8 + lbits
					else:
						bits = n * 8

					if n == 0:
						n = 1
					elif n > 16:
						n = 16

					for _ in range(n):
						recv.append(self._rreg(0x09))
			else:
				stat = self.ERR

		return stat, recv, bits

	def _crc(self, data):

		self._cflags(0x05, 0x04)
		self._sflags(0x0A, 0x80)

		for c in data:
			self._wreg(0x09, c)

		self._wreg(0x01, 0x03)

		i = 0xFF
		while True:
			n = self._rreg(0x05)
			i -= 1
			if not ((i != 0) and not (n & 0x04)):
				break

		return [self._rreg(0x22), self._rreg(0x21)]

	def init(self):

		self.reset()
		self._wreg(0x2A, 0x8D)
		self._wreg(0x2B, 0x3E)
		self._wreg(0x2D, 30)
		self._wreg(0x2C, 0)
		self._wreg(0x15, 0x40)
		self._wreg(0x11, 0x3D)
		self.antenna_on()

	def reset(self):
		self._wreg(0x01, 0x0F)

	def antenna_on(self, on=True):

		if on and ~(self._rreg(0x14) & 0x03):
			self._sflags(0x14, 0x03)
		else:
			self._cflags(0x14, 0x03)

	def request(self, mode):

		self._wreg(0x0D, 0x07)
		(stat, recv, bits) = self._tocard(0x0C, [mode])

		if (stat != self.OK) | (bits != 0x10):
			stat = self.ERR

		return stat, bits

	def anticoll(self):

		ser_chk = 0
		ser = [0x93, 0x20]

		self._wreg(0x0D, 0x00)
		(stat, recv, bits) = self._tocard(0x0C, ser)

		if stat == self.OK:
			if len(recv) == 5:
				for i in range(4):
					ser_chk = ser_chk ^ recv[i]
				if ser_chk != recv[4]:
					stat = self.ERR
			else:
				stat = self.ERR

		return stat, recv

	def select_tag(self, ser):

		buf = [0x93, 0x70] + ser[:5]
		buf += self._crc(buf)
		(stat, recv, bits) = self._tocard(0x0C, buf)
		return self.OK if (stat == self.OK) and (bits == 0x18) else self.ERR

	def auth(self, mode, addr, sect, ser):
		return self._tocard(0x0E, [mode, addr] + sect + ser[:4])[0]

	def stop_crypto1(self):
		self._cflags(0x08, 0x08)

	def read(self, addr):

		data = [0x30, addr]
		data += self._crc(data)
		(stat, recv, _) = self._tocard(0x0C, data)
		return recv if stat == self.OK else None

	def write(self, addr, data):

		buf = [0xA0, addr]
		buf += self._crc(buf)
		(stat, recv, bits) = self._tocard(0x0C, buf)

		if not (stat == self.OK) or not (bits == 4) or not ((recv[0] & 0x0F) == 0x0A):
			stat = self.ERR
		else:
			buf = []
			for i in range(16):
				buf.append(data[i])
			buf += self._crc(buf)
			(stat, recv, bits) = self._tocard(0x0C, buf)
			if not (stat == self.OK) or not (bits == 4) or not ((recv[0] & 0x0F) == 0x0A):
				stat = self.ERR

		return stat
```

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
from flask import Flask, request, jsonify, render_template, redirect, url_for
from datetime import datetime
import sqlite3
import sys
import os
import json
import threading
import paho.mqtt.client as mqtt

app = Flask(__name__)
sys.stdout.reconfigure(line_buffering=True)

# =============================
# CONFIG MQTT
# =============================

MQTT_HOST = os.environ.get("MQTT_HOST", "localhost")
MQTT_PORT = int(os.environ.get("MQTT_PORT", "1883"))
MQTT_TOPIC_SCAN     = "rfid/scan"            # le Pico publie ici
MQTT_TOPIC_RESPONSE = "rfid/response"        # le serveur publie ici (+/<uid>)
MQTT_TOPIC_EVENTS   = "rfid/events"          # broadcast pour dashboards externes


# =============================
# BASE DE DONNEES
# =============================

DB_PATH = "/data/rfid.db"

def get_db():
    conn = sqlite3.connect(DB_PATH)
    conn.row_factory = sqlite3.Row
    return conn

def init_db():
    os.makedirs(os.path.dirname(DB_PATH), exist_ok=True)
    conn = get_db()
    cur = conn.cursor()
    cur.executescript("""
        CREATE TABLE IF NOT EXISTS persons (
            id INTEGER PRIMARY KEY AUTOINCREMENT,
            name TEXT,
            uid TEXT NOT NULL UNIQUE,
            inside INTEGER NOT NULL DEFAULT 0,
            registered INTEGER NOT NULL DEFAULT 0,
            created_at TEXT NOT NULL,
            last_seen TEXT
        );

        CREATE TABLE IF NOT EXISTS logs (
            id INTEGER PRIMARY KEY AUTOINCREMENT,
            uid TEXT NOT NULL,
            name TEXT,
            action TEXT NOT NULL,
            timestamp TEXT NOT NULL
        );
    """)
    conn.commit()
    conn.close()

init_db()


def now_str():
    return datetime.now().strftime("%Y-%m-%d %H:%M:%S")


# =============================
# LOGIQUE METIER : traiter un scan
# =============================

def process_scan(uid):
    """
    Traite un scan d'UID et retourne un dict de réponse.
    Identique pour MQTT et HTTP.
    """
    timestamp = now_str()
    uid = uid.upper().strip()

    conn = get_db()
    cur = conn.cursor()
    cur.execute("SELECT * FROM persons WHERE uid = ?", (uid,))
    person = cur.fetchone()

    # ---- Cas 1 : carte totalement inconnue ----
    if person is None:
        print(f"  Nouvelle carte: {uid}  ->  ATTENTE d'enregistrement")
        cur.execute(
            "INSERT INTO persons (name, uid, inside, registered, created_at, last_seen) VALUES (?, ?, 0, 0, ?, ?)",
            (None, uid, timestamp, timestamp)
        )
        cur.execute(
            "INSERT INTO logs (uid, name, action, timestamp) VALUES (?, ?, ?, ?)",
            (uid, None, "NEW", timestamp)
        )
        conn.commit()
        conn.close()
        return {"status": "pending", "uid": uid}

    # ---- Cas 2 : carte connue mais pas encore nommée ----
    if not person["registered"]:
        print(f"  Carte {uid} encore en attente")
        cur.execute("UPDATE persons SET last_seen = ? WHERE uid = ?", (timestamp, uid))
        cur.execute(
            "INSERT INTO logs (uid, name, action, timestamp) VALUES (?, ?, ?, ?)",
            (uid, None, "PENDING", timestamp)
        )
        conn.commit()
        conn.close()
        return {"status": "pending", "uid": uid}

    # ---- Cas 3 : carte enregistrée : bascule entrée/sortie ----
    new_state = 0 if person["inside"] else 1
    action = "ENTREE" if new_state else "SORTIE"

    cur.execute(
        "UPDATE persons SET inside = ?, last_seen = ? WHERE uid = ?",
        (new_state, timestamp, uid)
    )
    cur.execute(
        "INSERT INTO logs (uid, name, action, timestamp) VALUES (?, ?, ?, ?)",
        (uid, person["name"], action, timestamp)
    )
    conn.commit()
    conn.close()

    print(f"  {person['name']} ({uid}) -> {action}")

    return {
        "status": "ok",
        "ok": bool(new_state),
        "name": person["name"],
        "uid": uid
    }


# =============================
# CLIENT MQTT
# =============================

mqtt_client = None
mqtt_connected = False


def on_connect(client, userdata, flags, reason_code, properties):
    global mqtt_connected
    if reason_code == 0:
        mqtt_connected = True
        print(f"[MQTT] Connecté à {MQTT_HOST}:{MQTT_PORT}")
        client.subscribe(MQTT_TOPIC_SCAN, qos=1)
        print(f"[MQTT] Abonné à '{MQTT_TOPIC_SCAN}'")
    else:
        mqtt_connected = False
        print(f"[MQTT] Échec connexion: code {reason_code}")


def on_disconnect(client, userdata, flags, reason_code, properties):
    global mqtt_connected
    mqtt_connected = False
    print(f"[MQTT] Déconnecté (code {reason_code})")


def on_message(client, userdata, msg):
    short_time = datetime.now().strftime("%H:%M:%S")
    print("=" * 60)
    print(f"[{short_time}] [MQTT] {msg.topic} = {msg.payload!r}")

    try:
        data = json.loads(msg.payload.decode("utf-8"))
    except Exception as e:
        print(f"  ERREUR parsing JSON: {e}")
        return

    uid = data.get("uid")
    if not uid:
        print("  Pas d'UID dans le message")
        return

    response = process_scan(uid)
    print(f"  Réponse: {response}")

    # 1) Réponse ciblée par UID (pour le Pico émetteur)
    response_topic = f"{MQTT_TOPIC_RESPONSE}/{response['uid']}"
    client.publish(response_topic, json.dumps(response), qos=1)
    print(f"  Publié sur '{response_topic}'")

    # 2) Broadcast d'événement (pour autres dashboards/automatisations)
    client.publish(MQTT_TOPIC_EVENTS, json.dumps(response), qos=0)

    print("=" * 60)


def start_mqtt():
    global mqtt_client
    mqtt_client = mqtt.Client(
        mqtt.CallbackAPIVersion.VERSION2,
        client_id="pico-server-flask"
    )
    mqtt_client.on_connect = on_connect
    mqtt_client.on_disconnect = on_disconnect
    mqtt_client.on_message = on_message

    # Reconnexion automatique
    mqtt_client.reconnect_delay_set(min_delay=1, max_delay=30)

    print(f"[MQTT] Connexion à {MQTT_HOST}:{MQTT_PORT} ...")

    def loop():
        while True:
            try:
                mqtt_client.connect(MQTT_HOST, MQTT_PORT, keepalive=60)
                mqtt_client.loop_forever()
            except Exception as e:
                print(f"[MQTT] Erreur: {e}, retry dans 5s")
                import time
                time.sleep(5)

    t = threading.Thread(target=loop, daemon=True)
    t.start()


# =============================
# ENDPOINT HTTP (gardé pour debug/compatibilité)
# =============================

@app.route("/rfid", methods=["POST"])
def rfid():
    short_time = datetime.now().strftime("%H:%M:%S")
    print("=" * 60)
    print(f"[{short_time}] [HTTP] Scan reçu de {request.remote_addr}")

    try:
        data = request.get_json(force=True, silent=False)
    except Exception as e:
        return jsonify({"error": "invalid json"}), 400

    uid = data.get("uid")
    if not uid:
        return jsonify({"error": "missing uid"}), 400

    response = process_scan(uid)
    print(f"  Réponse: {response}")
    print("=" * 60)

    return jsonify(response)


# =============================
# INTERFACE WEB
# =============================

@app.route("/", methods=["GET"])
def home():
    conn = get_db()
    cur = conn.cursor()

    cur.execute("SELECT * FROM persons WHERE registered = 1 ORDER BY name COLLATE NOCASE")
    persons = cur.fetchall()

    cur.execute("SELECT * FROM persons WHERE registered = 0 ORDER BY last_seen DESC")
    pending = cur.fetchall()

    cur.execute("SELECT * FROM logs ORDER BY id DESC LIMIT 25")
    logs = cur.fetchall()

    inside_count = sum(1 for p in persons if p["inside"])
    total_count = len(persons)

    conn.close()

    return render_template(
        "index.html",
        persons=persons,
        pending=pending,
        logs=logs,
        inside_count=inside_count,
        total_count=total_count,
        mqtt_connected=mqtt_connected,
        mqtt_host=MQTT_HOST,
    )


@app.route("/register/<int:person_id>", methods=["POST"])
def register_person(person_id):
    name = request.form.get("name", "").strip()
    if not name:
        return redirect(url_for("home"))

    conn = get_db()
    cur = conn.cursor()
    cur.execute("SELECT * FROM persons WHERE id = ?", (person_id,))
    person = cur.fetchone()
    if person:
        cur.execute(
            "UPDATE persons SET name = ?, registered = 1 WHERE id = ?",
            (name, person_id)
        )
        cur.execute(
            "INSERT INTO logs (uid, name, action, timestamp) VALUES (?, ?, ?, ?)",
            (person["uid"], name, "REGISTERED", now_str())
        )
        conn.commit()
        print(f"[REG] {person['uid']} -> {name}")
    conn.close()
    return redirect(url_for("home"))


@app.route("/add", methods=["POST"])
def add_person():
    name = request.form.get("name", "").strip()
    uid = request.form.get("uid", "").strip().upper()

    if not name or not uid:
        return redirect(url_for("home"))

    conn = get_db()
    cur = conn.cursor()
    try:
        cur.execute(
            "INSERT INTO persons (name, uid, inside, registered, created_at) VALUES (?, ?, 0, 1, ?)",
            (name, uid, now_str())
        )
        conn.commit()
        print(f"[ADD] {name} - {uid}")
    except sqlite3.IntegrityError:
        cur.execute(
            "UPDATE persons SET name = ?, registered = 1 WHERE uid = ?",
            (name, uid)
        )
        conn.commit()
        print(f"[ADD] {uid} mis à jour avec nom {name}")
    finally:
        conn.close()

    return redirect(url_for("home"))


@app.route("/delete/<int:person_id>", methods=["POST"])
def delete_person(person_id):
    conn = get_db()
    cur = conn.cursor()
    cur.execute("DELETE FROM persons WHERE id = ?", (person_id,))
    conn.commit()
    conn.close()
    return redirect(url_for("home"))


@app.route("/toggle/<int:person_id>", methods=["POST"])
def toggle_person(person_id):
    conn = get_db()
    cur = conn.cursor()
    cur.execute("SELECT * FROM persons WHERE id = ?", (person_id,))
    person = cur.fetchone()
    if person and person["registered"]:
        new_state = 0 if person["inside"] else 1
        action = "ENTREE (manuel)" if new_state else "SORTIE (manuel)"
        cur.execute("UPDATE persons SET inside = ? WHERE id = ?", (new_state, person_id))
        cur.execute(
            "INSERT INTO logs (uid, name, action, timestamp) VALUES (?, ?, ?, ?)",
            (person["uid"], person["name"], action, now_str())
        )
        conn.commit()
    conn.close()
    return redirect(url_for("home"))


@app.route("/api/state", methods=["GET"])
def api_state():
    conn = get_db()
    cur = conn.cursor()

    cur.execute("SELECT id, name, uid, inside, last_seen FROM persons WHERE registered = 1 ORDER BY name COLLATE NOCASE")
    persons = [dict(row) for row in cur.fetchall()]

    cur.execute("SELECT id, uid, last_seen FROM persons WHERE registered = 0 ORDER BY last_seen DESC")
    pending = [dict(row) for row in cur.fetchall()]

    cur.execute("SELECT id, uid, name, action, timestamp FROM logs ORDER BY id DESC LIMIT 25")
    logs = [dict(row) for row in cur.fetchall()]

    conn.close()
    return jsonify({
        "persons": persons,
        "pending": pending,
        "logs": logs,
        "inside_count": sum(1 for p in persons if p["inside"]),
        "total_count": len(persons),
        "mqtt_connected": mqtt_connected,
    })


# =============================
# MAIN
# =============================

start_mqtt()

if __name__ == "__main__":
    print("[SERVEUR] Démarrage Flask sur 0.0.0.0:8080")
    app.run(host="0.0.0.0", port=8080, debug=False, use_reloader=False)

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
  mosquitto:
    image: eclipse-mosquitto:2
    container_name: mosquitto
    ports:
      - "0.0.0.0:1883:1883"   # MQTT
      - "0.0.0.0:9001:9001"   # WebSocket (utile pour debug avec MQTT Explorer)
    volumes:
      - ./mosquitto/config:/mosquitto/config
      - ./mosquitto/data:/mosquitto/data
      - ./mosquitto/log:/mosquitto/log
    restart: unless-stopped

  pico-server:
    build: .
    container_name: pico-server
    ports:
      - "0.0.0.0:8080:8080"
    volumes:
      - ./data:/data
    environment:
      - MQTT_HOST=mosquitto
      - MQTT_PORT=1883
    depends_on:
      - mosquitto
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

<img width="1443" height="856" alt="image" src="https://github.com/user-attachments/assets/33e9f28c-82a9-41b6-b88c-f4d93a485519" />

