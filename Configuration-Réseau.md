# **Configuration de l'équipement réseau**


## **RT-01 :**
```
enable
configure terminal
! --- CONFIGURATION DES INTERFACES ---
interface FastEthernet0/0
 description WAN_INTERNET
 ip address dhcp
 ip nat outside
 no shutdown
exit
!
interface FastEthernet0/1
 description VERS_SWITCH_L3
 ip address 10.1.254.254 255.255.255.0
 ip nat inside
 no shutdown
exit

! --- CONFIGURATION DU ROUTAGE (OSPF) ---
router ospf 1
 log-adjacency-changes
 network 10.1.254.0 0.0.0.255 area 0
 default-information originate
exit

! --- CONFIGURATION DU NAT ---
! Note: Une seule ligne suffit pour router tout le subnet 10.1.0.0/16
ip nat inside source list 1 interface FastEthernet0/0 overload

! --- ACCESS-LISTS ---
! ACL 1: Autorise le trafic interne (DMZ et DATA) à être translaté pour Internet
access-list 1 permit 10.1.0.0 0.0.255.255
! ACL 10: Restriction d'accès au management (VTY)
access-list 10 permit 10.1.254.0 0.0.0.255

! --- SERVICES SYSTEME ---
ip cef
no ip http server
```


# Configuration CSW-01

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

# Configuration SW-01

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