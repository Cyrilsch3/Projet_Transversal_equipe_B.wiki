## hostname CSW-01
!
!
no aaa new-model
system mtu routing 1500
ip subnet-zero
ip routing
!
spanning-tree mode rapid-pvst
spanning-tree etherchannel guard misconfig
spanning-tree extend system-id
spanning-tree vlan 10,20,30,40 priority 24576
!
vlan internal allocation policy ascending
!
!
!
!
interface Port-channel1
 switchport trunk encapsulation dot1q
 switchport mode trunk
!
interface FastEthernet0/1
 no switchport
 ip address 10.1.254.253 255.255.255.0
!
interface FastEthernet0/2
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
!
interface FastEthernet0/5
 switchport access vlan 20
 switchport mode access
!
interface FastEthernet0/6
!
interface FastEthernet0/7
!
interface FastEthernet0/8
!
interface FastEthernet0/9
!
interface FastEthernet0/10
!
interface FastEthernet0/11
 no switchport
 ip address 10.1.55.254 255.255.255.0
 ip helper-address 10.1.20.9
!
interface FastEthernet0/12
!
interface FastEthernet0/13
!
interface FastEthernet0/14
!
interface FastEthernet0/15
!
interface FastEthernet0/16
!
interface FastEthernet0/17
!
interface FastEthernet0/18
!
interface FastEthernet0/19
!
interface FastEthernet0/20
!
interface FastEthernet0/21
!
interface FastEthernet0/22
!
interface FastEthernet0/23
 switchport access vlan 40
 switchport trunk encapsulation dot1q
 switchport mode access
!
interface FastEthernet0/24
!
interface GigabitEthernet0/1
!
interface GigabitEthernet0/2
!
interface Vlan1
 no ip address
!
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
!
router ospf 1
 log-adjacency-changes
 network 10.1.10.0 0.0.0.255 area 0
 network 10.1.20.0 0.0.0.255 area 0
 network 10.1.30.0 0.0.0.255 area 0
 network 10.1.40.0 0.0.0.255 area 0
 network 10.1.55.0 0.0.0.255 area 0
 network 10.1.254.0 0.0.0.255 area 0
!
ip classless
ip http server
ip http secure-server
!
!
access-list 1 permit 10.1.20.13
!
!
control-plane
!
!
line con 0
 logging synchronous
line vty 0 4
 access-class 1 in
 login local
 transport input ssh
line vty 5 15
 login
!
