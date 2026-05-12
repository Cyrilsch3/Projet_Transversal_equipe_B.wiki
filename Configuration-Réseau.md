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
