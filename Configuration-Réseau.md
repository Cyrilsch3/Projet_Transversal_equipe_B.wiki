# ⚙️ **Configuration de l'équipement réseau**

## 📊 Shéma de flux : 

<img width="1154" height="628" alt="image" src="https://github.com/user-attachments/assets/9aa10815-6498-4d57-b25e-929ac6cbb18d" />

## 🔀 Shéma réseau logique :  

<img width="890" height="662" alt="image" src="https://github.com/user-attachments/assets/c53a8dd1-ddfd-4d2b-aa8f-44324025f109" />

## 🌐 **RT-01 :**
```
enable
configure terminal

! --- 1. PARAMETRES GLOBAUX ---
hostname RT-01
no logging console
ip cef
no ip http server
ip domain name formation.lab
ip name-server 8.8.8.8
ip name-server 1.1.1.1

! --- 2. CREATION DES ACCESS-LISTS ---
ip access-list extended PROTECT_IN
 permit tcp any any eq www
 permit tcp any host 10.100.0.2 eq 1886
 permit tcp any host 10.100.0.2 eq www
 permit icmp any any echo-reply
 permit icmp any any unreachable
 permit tcp any any established
 permit udp any any eq domain
 permit udp any eq domain any
exit

access-list 1 permit 10.1.0.0 0.0.255.255
access-list 10 permit 10.1.254.0 0.0.0.255

! --- 3. CONFIGURATION DES INTERFACES ---
interface FastEthernet0/0
 ip address 10.100.0.2 255.255.255.0
 ip access-group PROTECT_IN in
 ip nat outside
 no shutdown
exit

interface FastEthernet0/1
 ip address 10.1.254.254 255.255.255.0
 ip nat inside
 no shutdown
exit

! --- 4. CONFIGURATION DU ROUTAGE ---
router ospf 1
 log-adjacency-changes
 network 10.1.254.0 0.0.0.255 area 0
 default-information originate
exit

ip route 0.0.0.0 0.0.0.0 10.100.0.254

! --- 5. CONFIGURATION DU NAT ---
ip nat inside source list 1 interface FastEthernet0/0 overload
ip nat inside source static tcp 10.1.55.10 80 interface FastEthernet0/0 80
ip nat inside source static tcp 10.1.20.10 1883 interface FastEthernet0/0 1886

! --- 6. SECURISATION DES LIGNES D'ADMINISTRATION ---
line con 0
 logging synchronous
exit

line vty 0 4
 access-class 10 in
 login
 logging synchronous
exit

! --- 7. FIN ET SAUVEGARDE ---
end
write memory
copy running config startup config
```


# 🖧 Configuration CSW-01

 Informations générales

| Paramètre | Valeur |
|-----------|--------|
| Hostname | CSW-01 |
| Rôle | Switch L3 — Cœur de réseau |
| Routage IP | Activé |
| Spanning Tree | Rapid-PVST |
| Protocole de routage | OSPF area 0 |

 Plan d'adressage

| VLAN | Nom | Subnet | Gateway |
|------|-----|--------|---------|
| 10 | R&D | 10.1.10.0/24 | 10.1.10.254 |
| 20 | IT | 10.1.20.0/24 | 10.1.20.254 |
| 30 | PROD | 10.1.30.0/24 | 10.1.30.254 |
| 40 | GUEST | 10.1.40.0/24 | 10.1.40.254 |
| 50 | DMZ | 10.1.50.0/24 | 10.1.50.254 |
| - | Lien rt-01 (F0/1) | 10.1.254.0/24 | 10.1.254.253 |
| - | Lien routé F0/11 | 10.1.55.0/24 | 10.1.55.254 |

 Configuration enière : 

```enable
configure terminal

! --- 1. PARAMETRES GLOBAUX ET ROUTAGE ---
hostname CSW-01
ip routing
ip domain name formation.lab
no ip http server
no ip http secure-server
no logging console

! --- 2. GESTION DU SPANNING-TREE ---
spanning-tree mode rapid-pvst
spanning-tree etherchannel guard misconfig
spanning-tree extend system-id
spanning-tree vlan 10,20,30,40 priority 24576

! --- 3. CREATION DES VLANS DANS LA BASE DE DONNEES ---
vlan 10,20,30,40,50
exit

! --- 4. CONFIGURATION DES PORTS ROUTÉS (L3) ---
interface FastEthernet0/1
 description VERS_RT-01
 no switchport
 ip address 10.1.254.253 255.255.255.0
 no shutdown
exit

interface FastEthernet0/11
 description DMZ_SERVEUR_WEB
 no switchport
 ip address 10.1.55.254 255.255.255.0
 ip helper-address 10.1.20.9
 no shutdown
exit

! --- 5. AGREGATION DE LIENS (ETHERCHANNEL VERS L2) ---
interface Port-channel1
 switchport trunk encapsulation dot1q
 switchport mode trunk
 no shutdown
exit

interface FastEthernet0/3
 switchport trunk encapsulation dot1q
 switchport mode trunk
 channel-protocol lacp
 channel-group 1 mode active
 no shutdown
exit

interface FastEthernet0/4
 switchport trunk encapsulation dot1q
 switchport mode trunk
 channel-protocol lacp
 channel-group 1 mode active
 no shutdown
exit

! --- 6. CONFIGURATION DES PORTS D'ACCES (L2) ---
interface FastEthernet0/5
 switchport access vlan 20
 switchport mode access
 spanning-tree portfast
 no shutdown
exit

interface FastEthernet0/17
 switchport access vlan 20
 switchport mode access
 spanning-tree portfast
 no shutdown
exit

interface FastEthernet0/23
 switchport access vlan 40
 switchport mode access
 spanning-tree portfast
 no shutdown
exit

! --- 7. INTERFACES VIRTUELLES (SVI / PASSERELLES) ---
interface Vlan10
 ip address 10.1.10.254 255.255.255.0
 ip helper-address 10.1.20.9
 no shutdown
exit

interface Vlan20
 ip address 10.1.20.254 255.255.255.0
 ip helper-address 10.1.20.9
 no shutdown
exit

interface Vlan30
 ip address 10.1.30.254 255.255.255.0
 ip helper-address 10.1.20.9
 no shutdown
exit

interface Vlan40
 ip address 10.1.40.254 255.255.255.0
 ip helper-address 10.1.20.9
 no shutdown
exit

interface Vlan50
 ip address 10.1.50.254 255.255.255.0
 no shutdown
exit

! --- 8. ROUTAGE DYNAMIQUE (OSPF) ---
router ospf 1
 log-adjacency-changes
 network 10.1.10.0 0.0.0.255 area 0
 network 10.1.20.0 0.0.0.255 area 0
 network 10.1.30.0 0.0.0.255 area 0
 network 10.1.40.0 0.0.0.255 area 0
 network 10.1.55.0 0.0.0.255 area 0
 network 10.1.254.0 0.0.0.255 area 0
exit

! --- 9. SERVICES (SYSLOG ET SECURITE) ---
logging 10.1.20.12

! Creation d'un utilisateur local pour le SSH
username admin privilege 15 secret formation

! ACL pour restreindre qui peut se connecter au switch
access-list 1 permit 10.1.20.13

line con 0
 logging synchronous
exit

line vty 0 4
 access-class 1 in
 login local
 transport input ssh
 logging synchronous
exit

line vty 5 15
 login local
 transport input ssh
exit

! --- 10. FIN ET SAUVEGARDE ---
end
write memory
```
 Spanning Tree

```cisco
spanning-tree mode rapid-pvst
spanning-tree etherchannel guard misconfig
spanning-tree extend system-id
spanning-tree vlan 10,20,30,40 priority 24576
```

 LACP (Port-channel 1)

Interfaces membres : F0/3, F0/4 — mode active — trunk 802.1Q

```cisco
interface Port-channel1
 switchport trunk encapsulation dot1q
 switchport mode trunk
!
interface FastEthernet0/3
 switchport trunk encapsulation dot1q
 switchport mode trunk
 channel-protocol lacp
 channel-group 1 mode active
!
interface FastEthernet0/4
 switchport trunk encapsulation dot1q
 switchport mode trunk
 channel-protocol lacp
 channel-group 1 mode active
```

 Interfaces physiques

| Interface | Type | VLAN / IP | Description |
|-----------|------|-----------|-------------|
| F0/1 | Routée | 10.1.254.253/24 | Lien vers rt-01 |
| F0/3, F0/4 | Trunk LACP | Po1 | Agrégation |
| F0/5 | Access | VLAN 20 | Poste IT |
| F0/11 | Routée | 10.1.55.254/24 | Lien routé L3 |
| F0/23 | Access | VLAN 40 | Poste GUEST |

```cisco
interface FastEthernet0/1
 no switchport
 ip address 10.1.254.253 255.255.255.0
!
interface FastEthernet0/5
 switchport access vlan 20
 switchport mode access
!
interface FastEthernet0/11
 no switchport
 ip address 10.1.55.254 255.255.255.0
 ip helper-address 10.1.20.9
!
interface FastEthernet0/23
 switchport access vlan 40
 switchport mode access
```

 Interfaces SVI

| SVI | IP | Helper-address |
|-----|-----|----------------|
| Vlan10 | 10.1.10.254/24 | 10.1.20.9 |
| Vlan20 | 10.1.20.254/24 | 10.1.20.9 |
| Vlan30 | 10.1.30.254/24 | 10.1.20.9 |
| Vlan40 | 10.1.40.254/24 | 10.1.20.9 |
| Vlan50 | 10.1.50.254/24 | - |

```cisco
interface Vlan10
 ip address 10.1.10.254 255.255.255.0
 ip helper-address 10.1.20.9
!
interface Vlan20
 ip address 10.1.20.254 255.255.255.0
 ip helper-address 10.1.20.9
!
interface Vlan30
 ip address 10.1.30.254 255.255.255.0
 ip helper-address 10.1.20.9
!
interface Vlan40
 ip address 10.1.40.254 255.255.255.0
 ip helper-address 10.1.20.9
!
interface Vlan50
 ip address 10.1.50.254 255.255.255.0
```

 Routage OSPF

```cisco
router ospf 1
 log-adjacency-changes
 network 10.1.10.0 0.0.0.255 area 0
 network 10.1.20.0 0.0.0.255 area 0
 network 10.1.30.0 0.0.0.255 area 0
 network 10.1.40.0 0.0.0.255 area 0
 network 10.1.55.0 0.0.0.255 area 0
 network 10.1.254.0 0.0.0.255 area 0
```

 Sécurité

Accès SSH restreint au bastion `10.1.20.13`.

```cisco
access-list 1 permit 10.1.20.13
!
line vty 0 4
 access-class 1 in
 login local
 transport input ssh
line vty 5 15
 login
```

# 💠 Configuration SW-01

 Informations générales

| Paramètre | Valeur |
|-----------|--------|
| Hostname | SW-01 |
| Domain name | formation.lab |
| Rôle | Switch L2 d'accès |
| Spanning Tree | Rapid-PVST |
| IP de management | 10.1.20.253/24 (Vlan20) |
| Gateway | 10.1.20.254 |

 VLANs autorisés

| VLAN | Nom |
|------|-----|
| 10 | R&D |
| 20 | IT |
| 30 | PROD |
| 40 | GUEST |

 Spanning Tree

```cisco
spanning-tree mode rapid-pvst
spanning-tree extend system-id
```

 LACP (Port-channel 1)

Interfaces membres : F0/1, F0/2 — mode active — trunk

```cisco
interface Port-channel1
 switchport trunk allowed vlan 10,20,30,40
 switchport mode trunk
!
interface FastEthernet0/1
 switchport trunk allowed vlan 10,20,30,40
 switchport mode trunk
 channel-protocol lacp
 channel-group 1 mode active
!
interface FastEthernet0/2
 switchport trunk allowed vlan 10,20,30,40
 switchport mode trunk
 channel-protocol lacp
 channel-group 1 mode active
```

 Interfaces physiques

| Interface | Type | Description |
|-----------|------|-------------|
| F0/1, F0/2 | Trunk LACP | Agrégation vers CSW-01 |
| F0/11 | Trunk | Lien trunk |
| G0/1 | Trunk | Trunk link |

```cisco
interface FastEthernet0/11
 switchport mode trunk
!
interface GigabitEthernet0/1
 description trunk link
 switchport mode trunk
```

 Interfaces SVI

| SVI | IP | État |
|-----|-----|------|
| Vlan1 | - | shutdown |
| Vlan10 | - | up |
| Vlan20 | 10.1.20.253/24 | up (management) |
| Vlan30 | - | up |
| Vlan40 | - | up |

```cisco
interface Vlan20
 ip address 10.1.20.253 255.255.255.0
!
ip default-gateway 10.1.20.254
```

Sécurité

Accès SSH restreint au bastion `10.1.20.13`.

```cisco
access-list 1 permit 10.1.20.13
!
line vty 0 4
 access-class 1 in
 login
 transport input ssh
line vty 5 15
 login
```


## Config finale avec ACL

Pour le routeur : 

```enable
configure terminal

! --- 1. PARAMETRES GLOBAUX ET DNS ---
hostname RT-01
ip cef
no ip http server
no logging console
ip domain name formation.lab
ip name-server 8.8.8.8
ip name-server 1.1.1.1

! --- 2. CREATION DES ACCESS-LISTS (PARE-FEU BORDURE) ---
ip access-list extended INTERNET_IN
 remark === Trafic entrant depuis Internet ===
 remark Acces public au web DMZ
 permit tcp any host 10.1.55.10 eq www
 permit tcp any host 10.1.55.10 eq 443
 remark Retours de connexions etablies
 permit tcp any any established
 permit icmp any any echo-reply
 permit icmp any any unreachable
 remark Deny all implicite
 deny   ip any any log
exit

ip access-list extended LAN_OUT
 remark === Trafic sortant vers Internet ===
 remark Web DMZ vers Internet (MAJ)
 permit tcp host 10.1.55.10 any eq www
 permit tcp host 10.1.55.10 any eq 443
 remark VLAN 10 R&D vers Internet
 permit tcp 10.1.10.0 0.0.0.255 any eq www
 permit tcp 10.1.10.0 0.0.0.255 any eq 443
 remark VLAN 20 IT vers Internet
 permit tcp 10.1.20.0 0.0.0.255 any eq www
 permit tcp 10.1.20.0 0.0.0.255 any eq 443
 remark VLAN 30 Prod vers Internet
 permit tcp 10.1.30.0 0.0.0.255 any eq www
 permit tcp 10.1.30.0 0.0.0.255 any eq 443
 remark VLAN 40 Guest vers Internet
 permit tcp 10.1.40.0 0.0.0.255 any eq www
 permit tcp 10.1.40.0 0.0.0.255 any eq 443
 remark Guest vers DNS publics
 permit udp 10.1.40.0 0.0.0.255 host 8.8.8.8 eq domain
 permit udp 10.1.40.0 0.0.0.255 host 1.1.1.1 eq domain
 permit tcp 10.1.40.0 0.0.0.255 host 8.8.8.8 eq domain
 permit tcp 10.1.40.0 0.0.0.255 host 1.1.1.1 eq domain
 remark ns-01 DNS forwarding
 permit udp host 10.1.20.9 any eq domain
 permit tcp host 10.1.20.9 any eq domain
 remark ntp-01 sync externe
 permit udp host 10.1.20.14 any eq ntp
 remark Serveurs vers Internet (updates)
 permit tcp 10.1.55.0 0.0.0.255 any eq www
 permit tcp 10.1.55.0 0.0.0.255 any eq 443
 remark ICMP sortant
 permit icmp any any echo
 remark Deny all implicite
 deny   ip any any log
exit

! ACL 1 : Pour le NAT dynamique
access-list 1 permit 10.1.0.0 0.0.255.255
! ACL 10 : Pour l'administration du routeur (depuis le lien d'interconnexion)
access-list 10 permit 10.1.254.0 0.0.0.255

! --- 3. CONFIGURATION DES INTERFACES ---
interface FastEthernet0/0
 description WAN_INTERNET
 ip address 10.100.0.2 255.255.255.0
 ip access-group INTERNET_IN in
 ip access-group LAN_OUT out
 ip nat outside
 no shutdown
exit

interface FastEthernet0/1
 description LAN_VERS_CSW-01
 ip address 10.1.254.254 255.255.255.0
 ip nat inside
 no shutdown
exit

! --- 4. CONFIGURATION DU ROUTAGE ---
ip route 0.0.0.0 0.0.0.0 10.100.0.254

router ospf 1
 log-adjacency-changes
 network 10.1.254.0 0.0.0.255 area 0
 default-information originate
exit

! --- 5. CONFIGURATION DU NAT ---
ip nat inside source list 1 interface FastEthernet0/0 overload
ip nat inside source static tcp 10.1.55.10 80 interface FastEthernet0/0 80
ip nat inside source static tcp 10.1.55.10 443 interface FastEthernet0/0 443
ip nat inside source static tcp 10.1.20.10 1883 interface FastEthernet0/0 1886

! --- 6. SERVICES D'ADMINISTRATION ET SECURITE LIGNES ---
! Creation d'un compte local pour acces SSH/Console
username admin privilege 15 secret formation

line con 0
 logging synchronous
exit

line vty 0 4
 access-class 10 in
 login local
 transport input ssh
 logging synchronous
exit

! --- 7. FIN ET SAUVEGARDE ---
end
write memory
```


Pour le switch layer 3 : 

```enable
configure terminal

! --- 1. PARAMETRES GLOBAUX ET ROUTAGE ---
hostname CSW-01
ip routing
ip subnet-zero
ip classless
ip domain name formation.lab
no ip http server
no ip http secure-server
no logging console

! --- 2. CREATION DES ACCESS-LISTS (SECURITE INTER-VLAN) ---
ip access-list extended ACL_DMZ_IN
 remark === DMZ vers LAN ===
 remark Envoi logs vers log-01
 permit tcp host 10.1.55.10 host 10.1.20.12 eq cmd
 remark Sync horaire vers ntp-01
 permit udp host 10.1.55.10 host 10.1.20.14 eq ntp
 remark DNS vers ns-01
 permit udp host 10.1.55.10 host 10.1.20.9 eq domain
 permit tcp host 10.1.55.10 host 10.1.20.9 eq domain
 remark Bloquer reste du LAN
 deny   ip host 10.1.55.10 10.1.0.0 0.0.255.255 log
 remark Autoriser sortie Internet
 permit ip host 10.1.55.10 any
exit

ip access-list extended ACL_GUEST_IN
 remark === Guest - Internet uniquement ===
 remark Bloquer tout le LAN prive
 deny   ip 10.1.40.0 0.0.0.255 10.0.0.0 0.255.255.255 log
 deny   ip 10.1.40.0 0.0.0.255 172.16.0.0 0.15.255.255 log
 deny   ip 10.1.40.0 0.0.0.255 192.168.0.0 0.0.255.255 log
 remark Autoriser sortie Internet uniquement
 permit ip 10.1.40.0 0.0.0.255 any
exit

ip access-list extended ACL_IT_IN
 remark === IT - Acces admin complet ===
 remark Services internes (DNS, NTP, logs, web)
 permit udp 10.1.20.0 0.0.0.255 host 10.1.20.9 eq domain
 permit tcp 10.1.20.0 0.0.0.255 host 10.1.20.9 eq domain
 permit udp 10.1.20.0 0.0.0.255 host 10.1.20.14 eq ntp
 permit tcp 10.1.20.0 0.0.0.255 host 10.1.20.12 eq cmd
 permit tcp 10.1.20.0 0.0.0.255 host 10.1.20.52 eq www
 remark Admin Proxmox
 permit tcp 10.1.20.0 0.0.0.255 10.1.20.0 0.0.0.255 eq 22
 permit tcp 10.1.20.0 0.0.0.255 10.1.20.0 0.0.0.255 eq 8006
 remark Admin web DMZ
 permit tcp 10.1.20.0 0.0.0.255 host 10.1.55.10 eq 22
 permit tcp 10.1.20.0 0.0.0.255 host 10.1.55.10 eq www
 permit tcp 10.1.20.0 0.0.0.255 host 10.1.55.10 eq 443
 remark Admin equipements reseau (RT-01, CSW-01)
 permit tcp 10.1.20.0 0.0.0.255 host 10.1.254.254 eq 22
 permit tcp 10.1.20.0 0.0.0.255 host 10.1.254.254 eq 443
 permit tcp 10.1.20.0 0.0.0.255 host 10.1.254.253 eq 22
 permit tcp 10.1.20.0 0.0.0.255 host 10.1.254.253 eq 443
 remark Admin autres VLAN (SSH/RDP)
 permit tcp 10.1.20.0 0.0.0.255 10.1.10.0 0.0.0.255 eq 22
 permit tcp 10.1.20.0 0.0.0.255 10.1.10.0 0.0.0.255 eq 3389
 permit tcp 10.1.20.0 0.0.0.255 10.1.30.0 0.0.0.255 eq 22
 permit tcp 10.1.20.0 0.0.0.255 10.1.30.0 0.0.0.255 eq 3389
 remark Autoriser tout le reste (sortie Internet + admin)
 permit ip 10.1.20.0 0.0.0.255 any
exit

ip access-list extended ACL_PROD_IN
 remark === Prod vers services internes ===
 remark DNS interne
 permit udp 10.1.30.0 0.0.0.255 host 10.1.20.9 eq domain
 permit tcp 10.1.30.0 0.0.0.255 host 10.1.20.9 eq domain
 remark DHCP vers ns-01 (relay)
 permit udp 10.1.30.0 0.0.0.255 host 10.1.20.9 eq bootps
 remark NTP interne
 permit udp 10.1.30.0 0.0.0.255 host 10.1.20.14 eq ntp
 remark Acces web interne
 permit tcp 10.1.30.0 0.0.0.255 host 10.1.20.52 eq www
 remark Acces web DMZ
 permit tcp 10.1.30.0 0.0.0.255 host 10.1.55.10 eq www
 permit tcp 10.1.30.0 0.0.0.255 host 10.1.55.10 eq 443
 remark Bloquer reste du LAN
 deny   ip 10.1.30.0 0.0.0.255 10.1.0.0 0.0.255.255 log
 remark Autoriser sortie Internet
 permit ip 10.1.30.0 0.0.0.255 any
exit

ip access-list extended ACL_RD_IN
 remark === R&D vers services internes ===
 remark DNS interne
 permit udp 10.1.10.0 0.0.0.255 host 10.1.20.9 eq domain
 permit tcp 10.1.10.0 0.0.0.255 host 10.1.20.9 eq domain
 remark DHCP vers ns-01 (relay)
 permit udp 10.1.10.0 0.0.0.255 host 10.1.20.9 eq bootps
 remark NTP interne
 permit udp 10.1.10.0 0.0.0.255 host 10.1.20.14 eq ntp
 remark Acces web DMZ
 permit tcp 10.1.10.0 0.0.0.255 host 10.1.55.10 eq www
 permit tcp 10.1.10.0 0.0.0.255 host 10.1.55.10 eq 443
 remark Bloquer reste du LAN
 deny   ip 10.1.10.0 0.0.0.255 10.1.0.0 0.0.255.255 log
 remark Autoriser sortie Internet
 permit ip 10.1.10.0 0.0.0.255 any
exit

access-list 1 permit 10.1.20.13

! --- 3. SPANNING-TREE ET VLANS ---
spanning-tree mode rapid-pvst
spanning-tree etherchannel guard misconfig
spanning-tree extend system-id
spanning-tree vlan 10,20,30,40 priority 24576

vlan 10,20,30,40,50
exit

! --- 4. INTERFACES PHYSIQUES ET ETHERCHANNEL ---
interface Port-channel1
 switchport trunk encapsulation dot1q
 switchport mode trunk
 no shutdown
exit

interface FastEthernet0/1
 no switchport
 ip address 10.1.254.253 255.255.255.0
 no shutdown
exit

interface FastEthernet0/3
 switchport trunk encapsulation dot1q
 switchport mode trunk
 channel-protocol lacp
 channel-group 1 mode active
 no shutdown
exit

interface FastEthernet0/4
 switchport trunk encapsulation dot1q
 switchport mode trunk
 channel-protocol lacp
 channel-group 1 mode active
 no shutdown
exit

interface FastEthernet0/5
 switchport access vlan 20
 switchport mode access
 spanning-tree portfast
 no shutdown
exit

interface FastEthernet0/11
 no switchport
 ip address 10.1.55.254 255.255.255.0
 ip access-group ACL_DMZ_IN in
 ip helper-address 10.1.20.9
 no shutdown
exit

interface FastEthernet0/17
 switchport access vlan 20
 switchport mode access
 spanning-tree portfast
 no shutdown
exit

interface FastEthernet0/23
 switchport access vlan 40
 switchport mode access
 spanning-tree portfast
 no shutdown
exit

! --- 5. INTERFACES VIRTUELLES (SVI / PASSERELLES) ---
interface Vlan10
 ip address 10.1.10.254 255.255.255.0
 ip access-group ACL_RD_IN in
 ip helper-address 10.1.20.9
 no shutdown
exit

interface Vlan20
 ip address 10.1.20.254 255.255.255.0
 ip access-group ACL_IT_IN in
 ip helper-address 10.1.20.9
 no shutdown
exit

interface Vlan30
 ip address 10.1.30.254 255.255.255.0
 ip access-group ACL_PROD_IN in
 ip helper-address 10.1.20.9
 no shutdown
exit

interface Vlan40
 ip address 10.1.40.254 255.255.255.0
 ip access-group ACL_GUEST_IN in
 ip helper-address 10.1.20.9
 no shutdown
exit

interface Vlan50
 ip address 10.1.50.254 255.255.255.0
 no shutdown
exit

! --- 6. ROUTAGE DYNAMIQUE (OSPF) ---
router ospf 1
 log-adjacency-changes
 network 10.1.10.0 0.0.0.255 area 0
 network 10.1.20.0 0.0.0.255 area 0
 network 10.1.30.0 0.0.0.255 area 0
 network 10.1.40.0 0.0.0.255 area 0
 network 10.1.55.0 0.0.0.255 area 0
 network 10.1.254.0 0.0.0.255 area 0
exit

! --- 7. SERVICES (SYSLOG, SSH, SECURITE LIGNES) ---
logging 10.1.20.12

! Creation d'un compte local pour acces SSH/Console
username admin privilege 15 secret formation

line con 0
 logging synchronous
exit

line vty 0 4
 access-class 1 in
 login local
 transport input ssh
 logging synchronous
exit

line vty 5 15
 access-class 1 in
 login local
 transport input ssh
 logging synchronous
exit

! --- 8. FIN ET SAUVEGARDE ---
end
write memory
```