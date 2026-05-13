<p align="center">
  
<img width="308" height="296" alt="Capture d&#39;écran 2026-05-13 085100" src="https://github.com/user-attachments/assets/4e939afb-4a14-4e7b-8a2d-309e73d7a316" />

</p>

# 📖 Bienvenue sur le Wiki de The **B-TEAM**

Vous êtes sur l'espace de documentation centrale de notre projet de **Système de Contrôle d'Accès RFID**. Ce Wiki regroupe l'ensemble des spécifications techniques, les schémas d'architecture et les guides d'installation.

---

## 🎯 Présentation du Projet

Ce projet transversal consiste à concevoir une solution complète de sécurité physique :
* **IoT** : Un Raspberry Pi Pico W lit les tags RFID et communique via MQTT.
* **Infrastructure** : Un broker Mosquitto assure le transit des messages.
* **Cerveau** : Un serveur Node.js/TypeScript gère la logique métier et une base SQLite.
* **Interface** : Un tableau de bord React permet d'administrer les utilisateurs en temps réel.

---

## 🗺️ Navigation rapide

Utilisez les liens ci-dessous pour explorer les différentes sections de notre documentation :

### 📡 Matériel & IoT
* [Configuration du Pico W](Hardware-Setup) : Schémas de câblage (MFRC522) et code MicroPython.
* [Protocole MQTT](MQTT-Topics) : Liste des topics (`rfid/scan`, `rfid/response`) et formats JSON.

### ⚙️ Backend & Données
* [🗄️ Schéma de la base de données](Database-Schema) : Structure des tables Sequelize (Users, id_carte, inside).
* [🛠️ API Documentation](API-Endpoints) : Détails des routes et du contrôleur.

### 💻 Frontend & UX
* [🎨 Interface React](Frontend-Design) : Guide du tableau de bord et composants.
* [📖 User Stories](User-Stories) : Liste des besoins utilisateurs et critères d'acceptation.

### 🚀 Déploiement
* [🐳 Docker & Infrastructure](Docker-Setup) : Comment lancer le projet avec Docker Compose.

---

## 👥 Notre Équipe

Nous sommes des étudiants en informatique à l'**EPHEC**.
* **Schweicher Cyril**
* **Kinet Rayan**
* **Charlier Thomas**
* **Roger Louis**
* **Fofana Oumou**
* **Fiaty Maelys**
* **Ngassam Paule**
* **Lawson Clara**
* **Peeters Arnaud** 
* **Daub Justin** 



---
<p align="center">
  <i>Dernière mise à jour : Mai 2026</i>
</p>