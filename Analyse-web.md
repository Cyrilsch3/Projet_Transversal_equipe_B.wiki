# 🔍 Analyse web 

## 📱Description de la webapp
Pointeur de présence, un pointeur qui sera mis à l’entrée d’une porte par exemple et qui permettra de savoir qui est à l’intérieur exactement. Sur la webapp, il sera possible de voir qui est là. 

## 🛠️ Explication des choix techniques
### 🎨 Frontend 
- **React** : Pour la gestion efficace des composants, et leur réutilisation rapide. 
### ⚙️ Backend 
- **Sqlite** : Pour la légèreté et l’efficacité 
- **Express** : Pour la gestion des routes et du serveur 
- **Jest** : L’outil des tests  
- **Json web token + bcrypt** : Génération d’un jeton token et hachage des mots de passes 
### 🌐 Admin réseau 
- **Docker / Docker hub** : Gestion des containers 
- **Github action (code coverage + export docker hub)** : Pour les publications des images docker et leur déploiement. 
- **Ngnix** : Le serveur web 
- **Syslog** : Pour les logs 
- **Kea pour DHCP** : Pour gérer le DHCP via un conteneur comme demandé 
- **Broker MQTT** : Mosquitto, afin de pouvoir connecter la partie électronique 

## 📋 Liste des fonctionalités à implementer
- Gestion utilisateurs (Ajouter/supprimer) 
- Scan des badges  
- Identification des utilisateurs 
- Connection avec la partie électronique et lecture des données 