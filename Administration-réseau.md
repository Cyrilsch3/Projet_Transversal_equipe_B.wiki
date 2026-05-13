# 🛠️Administration réseau

## 🏗️ 1. Organisations réseaux des conteneurs
## Sur Proxmox (PC TI-ETU-HYP-id)
- Conteneur ns-01: 10.1.20.9
- Conteneur log-01: 10.1.20.12
- Conteneur bh-01: 10.1.20.13
- Conteneur ntp-01: 10.1.20.14
## Sur la DMZ (PC TI-ETU-SRV-id)
- Conteur web : 10.1.55.10 
## ⚙️2. Description des services déployés et de leur configuration 
### Sur Proxmox
#### Conteneur ns-01 (Bind9 + Kea)
Il s'agit du conteneur, qui gère le DHCP, ainsi que la résolution DNS.
- Le **DHCP** permet la distribution automatique des IPs. Nous l'avons mis en place pour nos 4 VLAN (*décrit dans le wiki réseau*),  en définissant une plage d'adresse adapté. 
	--> Ce déploiement a été réalisé avec l'aide du service `kea`
- Pour la résolution **DNS**, nous avons utilisée `bind`. Nous y avons mis le nom de domaine de notre groupe, ainsi que les ip de chacun des conteneur pour assurer la communication entre chacun des services.
##### Procédure de configuration
```bash
# 1. Instllation de la biliothèque pour le dhcp et le DNS et des utilitaires réseaux (pour tester le DHCP et le DNS)
apt install bind9 bind9utils bind9-doc kea -y 

# 2. Configuration du DHCP
nano /etc/kea/kea-dhcp4.conf
```
A l'intérieur on configure les pool pour chacun des vlans, et on connecte au DNS (sauf pour le VLAN 40, on ne veut pas que les utilisateurs voient le DNS, c'est le résolveur qui s'en charge)
``` JSON
{
  "Dhcp4": {
    "interfaces-config": {
      "interfaces": ["eth0"]
    },
    "lease-database": {
      "type": "memfile",
      "lfc-interval": 3600
    },
    "valid-lifetime": 4000,
    "subnet4": [
    {
        "subnet": "10.1.20.0/24",
        "pools": [ { "pool": "10.1.20.50 - 10.1.20.200" } ],
        "option-data": [
            { "name": "routers", "data": "10.1.20.254" },
            { "name": "domain-name-servers", "data": "10.1.20.9" }
        ]
    },
    {
        "subnet": "10.1.10.0/24",
        "pools": [ { "pool": "10.1.10.50 - 10.1.10.200" } ],
        "option-data": [
            { "name": "routers", "data": "10.1.10.254" },
            { "name": "domain-name-servers", "data": "10.1.20.9" }
        ]
    },
    {
        "subnet": "10.1.30.0/24",
        "pools": [ { "pool": "10.1.30.50 - 10.1.30.200" } ],
        "option-data": [
            { "name": "routers", "data": "10.1.30.254" },
            { "name": "domain-name-servers", "data": "10.1.20.9" }
        ]
    },
    {
        "subnet": "10.1.40.0/24",
        "valid-lifetime": 3600,
        "pools": [ { "pool": "10.1.40.50 - 10.1.40.200" } ],
        "option-data": [
            { "name": "routers", "data": "10.1.40.254" },
            { "name": "domain-name-servers", "data": "8.8.8.8, 1.1.1.1" }
        ]
     }
   ]
  }
}
```
```bash
# 3. Configuration du lan comme le chef du domaine de notre groupe
nano /etc/bind/named.conf.local
# On met le contenu ci dessous
```
```
// Zone locale pour les noms internes
zone "lan" {
    type master;
    file "/etc/bind/db.lan";
};
```
``` bash
# 4. Configurations des fowarders, et des ips "trusted"
nano /etc/bind/named.conf.options
# On met le contenu ci dessous
```
```
acl "trusted" {
    10.1.0.0/16;
    127.0.0.0/8;
};

options {
    directory "/var/cache/bind";

    listen-on { any; };
    listen-on-v6 { any; };

    recursion yes;
    allow-query     { trusted; };
    allow-recursion { trusted; };

    forwarders {
        1.1.1.1;
        8.8.8.8;
    };
    forward only;

    dnssec-validation auto;
    auth-nxdomain no;
};
``` 
``` bash
# 5. Fichier de zone on inscrit notre nom de domaine et les ips des conteurs 
nano /etc/bind/db.grp-b.ephec-ti.be
# Avec le contenu suivant
```
```
$TTL    604800
@       IN      SOA     ns-01.grp-b.ephec-ti.be. admin.grp-b.ephec-ti.be. (
                              3         ; Serial 
                         604800         ; Refresh
                          86400         ; Retry
                        2419200         ; Expire
                         604800 )       ; Negative Cache TTL
;
; Serveurs de noms (NS)
@       IN      NS      ns-01.grp-b.ephec-ti.be.

; --- Enregistrements de l'infrastructure ---
ns-01   IN      A       10.1.20.11
log-01  IN      A       10.1.20.12
bh-01   IN      A       10.1.20.13
ntp-01  IN      A       10.1.20.14
proxmox IN      A       10.1.1.50

; --- Enregistrements de la DMZ (Serveur Web) ---
srv-02  IN      A       10.1.55.10

; --- Raccourcis pour le site web ---
@       IN      A       10.1.55.10
www     IN      CNAME   srv-02
```
``` bash
#6. Résolveur DNS
nano /etc/bind/db.lan
# Avec le contenu suivant 
```
```
$TTL    3600
@   IN  SOA  ns-01.lan. admin.lan. (
                2026051202 ; Serial (YYYYMMDDNN)
                3600       ; Refresh
                900        ; Retry
                604800     ; Expire
                3600 )     ; Negative cache TTL

@   IN  NS   ns-01.lan.

; --- Infra serveurs ---
ns-01    IN  A   10.1.20.9
log-01   IN  A   10.1.20.12
bh-01    IN  A   10.1.20.13
ntp-01   IN  A   10.1.20.14
entree   IN   A   10.1.20.52

; --- Hyperviseurs / NAS ---
proxmox  IN  A   10.1.1.50
pve1     IN  A   10.1.1.51
pve2     IN  A   10.1.1.52

; --- Services / DMZ ---
srv-02   IN  A   10.1.55.10

; --- Raccourcis ---
www      IN  CNAME srv-02 
```
#### Conteneur log-01 (syslog)
C'est ici qu'a été mis au point le logs pour l'ensemble de tous les conteneurs (y compris ceux de la `DMZ`). Nous avons crée un dossier dédié (le dossier`/var/log/remote/%HOSTNAME%/`), qui contient les dossiers de chacun des conteneurs. Cela permet de récupérer individuellement les logs de chacun des conteurs séparément. Ceci a été réalisé, en montant dans chaque conteneur dossier pour les logs, et indiquant des les envoyer dans ce conteneur. Nous disposons grâce à ce conteneur d'une base centralisé pour les logs
	--> Les logs ont été mis en place avec `rsyslog`
##### Procédure de configuration pour ce conteneur
```bash
# 1. Installation du paquet rsyslog 
sudo apt update && apt install rsyslog -y

# 2. On active l'écoute vers les autres serveurs
nano /etc/rsyslog.conf
```
Puis on décommente ces lignes : 
```
module(load="imudp")
input(type="imudp" port="514")
module(load="imtcp")
input(type="imtcp" port="514")
```
```bash
# 3. Création d'une template de log pour ne pas mélanger les logs
# On met ceci à la fin du fichier rsyslog.conf

$template RemoteLogs,"/var/log/remote/%HOSTNAME%/%PROGRAMNAME%.log" 
*.* ?RemoteLogs 
& ~

# 4. On relance le service pour appliquer les nouvelles configs
systemctl restart rsyslog
```
##### Procédure de configuration pour les autres conteneurs
Pour que la synchronisation s'effectue, on installe cette bibliothèque aussi sur les autres conteurs, et on crée le fichier `/etc/rsyslog.d/99-forward.conf` dedans on y met le contenu suivant `*.* @@10.1.20.12:514` cela permet de rediriger les logs vers conteneur de logs. Puis enfin on redémarre rsyslog.

Et pour vérifier que les logs soit bien présent sur le conteneur des logs on fait `ls -l /var/log/remote/` et on doit trouver des dossiers avec le nom de chaque conteneur et leur logs à l'intérieur.
#### Conteneur ntp-01 (Serveur NTP)
Serveur central qui récupère le temps actuel, et synchronise l'ensemble des autres conteneurs. `Chrony` est la bibliothèque qui permet de réaliser cette tâche, on définit ce conteur comme celui qui récupère le temps, et pour tous les autres conteur on indique l'adresse IP de ce conteneur pour lui donner ce conteneur comme base de référence pour l'heure.
##### Procédure de configuration
```bash
# 1. Installation du paquet chrony
sudo apt update && sudo apt install chrony -y

# 2. Configuration du pointage : On dit aux contneurs d'écouter le serveur NTP pour avoir l'heure (SEULLEMENT POUR LES AUTRES CONTENEURS)
sudo nano /etc/chrony/chrony.conf

# - On met un # devant les lignes commençant par `pool` ou `server`
# - On indique le serveur d'écoute en mettant tout en haut du fichier `server 10.1.20.14 iburst` (POUR LES AUTRES CONTENERUS SEULEMENT)

# 3. Désactivation de l'accès à l'horologe (on veut celui du NTP, et non celui en local)
nano /etc/default/chrony

# On définit la ligne `DAEMON_OPTS="-F 1"`à `DAEMON_OPTS="-F 1 -x"`

# 4. Désactivation de la mise à jour matérielle pour éviter les avertissemment 
nano /etc/chrony/chrony.conf

# On décommente les lignes ci-dessous
#rtcsync
#makestep 1 3

# 5. Redémarage du service pour la prise en compte des modifications
sudo systemctl restart chrony

# 6. Vérification de la synchronisation (on doit observer un ^* devant l'IP, cela indique que la machine est syncrhonisé avec le serveur)
chronyc sources -v
```
### Dans la DMZ
#### Conteneur docker du site public 
C'est ici que ce trouve le site public qui est en ligne sur le domaine de notre groupe. Nous avons crée un dockerfle pour inclure la configuration du serveur du fichier `nginx.conf` :
```Dockerfile
FROM nginx:1.27-alpine
RUN rm /etc/nginx/conf.d/default.conf
COPY nginx.conf /etc/nginx/conf.d/default.conf
COPY site/ /usr/share/nginx/html/
EXPOSE 80
``` 
Fichier `nginx.conf` : 
``` nginx
server {
    listen 80;
    server_name _;
    root /usr/share/nginx/html;
    index index.html;
    gzip on;
    gzip_types text/plain text/css application/javascript;
    add_header X-Frame-Options "SAMEORIGIN" always;
    add_header X-Content-Type-Options "nosniff" always;
    location / { try_files $uri $uri/ =404; }
    location = /healthz { access_log off; return 200 "ok\n"; add_header Content-Type text/plain; }
}
```
Et nous avons construit un `docker-compose.yml` avec l'image du site de notre groupe tout en reprenant les config de l'image du `dockerfile` 
``` YAML
services:
  web:
    build: .
    image: groupe-b/web:latest
    container_name: groupe-b-web
    restart: unless-stopped
    ports:
      - "80:80"
```
Puis enfin nous avons stocké les fichiers du site dans un sous-dossier `site`
## 🛡️3. Gestion de la sécurité
### Fail2Ban (Sur proxmox et la DMZ)  
Utilisé pour faire face aux bots qui scannent des ports et tente de deviner les mots de passe. Tout personne essayant de se connecter se retrouve alors bannis.
#### Procédure de configuration 
```bash
# 1. Installation de fail2ban
sudo apt install fail2ban -y

# 2. Création de la configuration
nano /etc/fail2ban/jail.local
```
La configuration est celle-ci :
``` TOML
[DEFAULT]
ignoreip = 127.0.0.1/8 10.1.20.0/24 193.190.0.0/16 # Toujours ignorer le LAN et le Proxy EPHEC !
bantime = 3600
findtime = 600
maxretry = 3

[sshd]
enabled = true
port    = ssh
logpath = /var/log/auth.log

# Bannit ceux qui cherchent des failles (ex: /phpmyadmin, /wp-admin)
[nginx-botsearch]
enabled  = true
port     = http,https
filter   = nginx-botsearch
logpath  = logs/nginx/error.log
maxretry = 2
```
```bash
# 3. Redémarage du service pour activer fail2ban
systemctl restart fail2ban
```
### UFW (Sur la DMZ) 
Très important sur la DMZ, on expose le site sur internet, et donc par défaut tous les ports du serveur. Nous avons donc fermer l'accès à tous les ports inutiles et nous avons que gardé ceux essentiels à la communication des services.
#### Procédure de configuration 
```bash
# 1. Installation du parfeu ufw
sudo apt update && apt install ufw -y

# 2. Configuration des règles de bases (on bloque tout ce qui entre, on autorise ce qui sort)
sudo ufw default deny incoming 
sudo ufw default allow outgoing

# 3. Ouveture des service vitaux
# Autoriser le trafic Web (depuis le Reverse Proxy de l'école)
ufw allow 80/tcp
ufw allow 443/tcp

# Autoriser le trafic MQTT
ufw allow 1883/tcp 

# Autoriser le SSH UNIQUEMENT depuis l'IP du Bastion
ufw allow from 10.1.20.13 to any port 22

# 4. Activation du parfeu
ufw enable
# Pour vérifier que tout est bien en place :
ufw status numbered
```

**Remarque pour le par-feu du conteneur bh-01 : Ici on a utilisé le parfeu intégré de l'interface proxmos il a donc pas été nécessaire de mettre en place ufw**
### Sécurisation de l'accès SSH (Sur bh-01 et la DMZ) 
C'est très important pour le conteur bh-01, c'est celui qui permet de faire de la configuration. C'est également le cas pour la DMZ, pour ces 2 systèmes cette accès doit être restreint pour s’assurer que personne d'autre que l'admin pourra configurer.
#### Procédure de configuration 
``` Bash
# 1. Ajouter un utlisateur (pour le bh-01, pas obligé sur la DMZ)
adduser admin_it

# 2. Conffiguration de la sécurité ssh
# On sauvegarde l'original par prudence
cp /etc/ssh/sshd_config /etc/ssh/sshd_config.bak

# On édite le fichier
nano /etc/ssh/sshd_config
```
A l'intérieur on édite les lignes ci dessous avec les valeurs suivantes : 
- `PermitRootLogin no` Interdit à root de se connecter à distance
- `AllowUsers admin_it` Seul l’utilisateur choisis peut enterrer (seulement sur `bh-01`)
- `MaxAuthTries 3` Autorise 3 essais avant de refuser la connexion

Et on redémarre le service ssh : `systemctl restart ssh`