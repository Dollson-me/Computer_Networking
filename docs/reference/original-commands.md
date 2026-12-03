# Original Commands — sesje i konfiguracje

[Indeks](../index.md) · [Indeks poleceń](commands.md)

Poniższe sesje zachowują zapis CLI (w tym prompt, skróty, powtórzenia i próby). Nie są jednym skryptem. Każdy blok wykonuj tylko na właściwym urządzeniu i w odpowiednim trybie. Hasła są danymi demonstracyjnymi z izolowanych ćwiczeń. Wykonanie wymaga topologii i odpowiednich uprawnień. Polecenia z projektów i laboratoriów są również w ich osobnych instrukcjach.

## Windows i analiza ruchu

```text
Ping - używa protokołu ICMP - Internet Control Message Protocol, dosł. internetowy protokół
nslookup -q=TXT  hackampus.com
edit>>preferences>>packet diagram
arp -a 
arp -d
```

## Cisco IOS — konfiguracja początkowa

```text
logging synchronous
configure terminal
hostname S1-Floor1
username Admin password p@nd@
show running-config
conf t
service password-encryption
exit
show running-config
copy running-config startup-config
show interfaces FastEthernet 0/1
show mac-address-table
```

## SSH, SVI, VTY i port security

```text
hostname S1
username Admin password p@nd@
service password-encryption
banner motd #Authorized Access only. Hacking is illegal, log out#
ip domain-name CyberPro.com
exit
wr
line vty 0 15
login local
transport input ssh
exit
interface vlan 1
ip add
ip address 10.0.0.150 255.255.255.0
no shutdown
exit
crypto key generate rsa
1024
S1#show ip ssh
conf t
interface range fastEthernet 0/1-4
switchport mode access
switchport port-security
exit
S1(config)#interface fastEthernet 0/1
S1(config-if)#switchport port-security mac-address 00D0.9793.87C4
S1(config-if)#exit
S1(config)#interface fastEthernet 0/2
S1(config-if)#switchport port-security mac-address 0009.7C96.0271
S1(config-if)#exit
S1(config)#interface fastEthernet 0/3
S1(config-if)#switchport port-security mac-address sticky
S1(config-if)#exit
S1(config)#interface fastEthernet 0/4
S1(config-if)#switchport port-security mac-address sticky
S1(config-if)#exit
S1(config)#interface fastEthernet 0/1
S1(config-if)#switchport port-security violation shutdown
S1(config-if)#exit
S1(config)#interface range fastEthernet 0/2-3
S1(config-if-range)#switchport port-security violation restrict
S1(config-if-range)#exit
S1(config)#interface range fastEthernet 0/4
S1(config-if-range)#switchport port-security violation protect
S1(config-if-range)#exit
S1(config)#interface range fastEthernet 0/5-24, gigabitEthernet 0/1-2
S1(config-if-range)#shutdown
S1(config-if-range)#exit
S1>enable
S1#show port-security
S1#show port-security address
S1#show  port-security interface fastEthernet 0/4
S1#show running-config
interface FastEthernet0/3
switchport mode access
switchport port-security
switchport port-security maximum 2
switchport port-security mac-address sticky
switchport port-security violation restrict
switchport port-security mac-address sticky 0004.9A8B.2832
switchport port-security mac-address sticky 0090.0C26.3CEE
S1#show port-security interface fastEthernet 0/4
Switch>enable
Switch#conf t
Switch(config)#hostname S1
S1(config)#username Admin password p@nd@
S1(config)#enable password c!sc0
S1(config)#ip ssh version 2
S1(config)#do show ip ssh
enable
Router>enable
Router#conf t
Router(config)#hostname R1
R1(config)#username Admin password p@nd@
R1(config)#enable password c!sc0
R1(config)#service password-encryption
R1(config)#banner motd #Access to this device is for authorized personnel only!#
R1(config)#line console 0
R1(config-line)#login local
R1(config-line)#exit
R1(config)#exit
R1#show running-config
```

## IPv4, IPv6 i routing routera

```text
R1#copy  running-config startup-config
R1#conf t
R1(config)#interface gigabitEthernet 0/0
R1(config-if)#ip address 192.168.0.1 255.255.255.0
R1(config-if)#no shutdown
R1(config-if)#exit
R1(config)#interface gigabitEthernet 0/1
R1(config-if)#ip address 10.0.0.1 255.255.255.0
R1(config-if)#no shutdown
R1(config-if)#exit
R1(config)#do show ip interface brief
R1(config)#do show ip route
banner motd # Access to this device is for authorized personnel only!#
R1(config)#do show ip interface brief
Interface
R1# show ip interface brief
Interface
S1>enable
S1#conf t
S1(config)#interface vlan 1
S1(config-if)#ip address 192.168.0.4 255.255.255.0
S1(config-if)#no shutdown
S1(config-if)#exit
S1(config)#
S2>enable
S2#conf t
S2(config)#interface vlan 1
S2(config-if)#ip address 10.0.0.4 255.255.255.0
S2(config-if)#no shutdown
S2(config-if)#exit
S2(config)#
S2(config)#ip default-gateway 10.0.0.1
R1>enable
R1#conf t
R1(config)#ipv6 unicast-routing
R1(config)#interface gigabitEthernet 0/0
R1(config-if)#ipv6 address 2001:cafe:abcd:1::/64
R1(config-if)#exit
R1(config)#
```

## Trasy statyczne i domyślne

```text
route print
route add 0.0.0.0 mask 0.0.0.0 192.168.100.1 metric 1
route delete 0.0.0.0
R1>enable
R1#show ip route
R1(config)#ip route 192.168.0.64 255.255.255.192 serial 0/0/0
R1(config)#ip route 192.168.0.128 255.255.255.192 serial 0/0/0
R1(config)#ip route 192.168.0.196 255.255.255.252 serial 0/0/0
R1(config)#do show ip route
R2(config)#ip route 192.168.0.0 255.255.255.192 192.168.0.193
R2(config)#ip route 192.168.0.128 255.255.255.192 192.168.0.198
R2(config)#exit
no ip route 192.168.0.0 255.255.255.192 192.168.0.193
no ip route 192.168.0.128 255.255.255.192 192.168.0.198
R3#conf terminal
R3(config)#ip route 192.168.0.0 255.255.255.192 ser
R3(config)#ip route 192.168.0.0 255.255.255.192 serial 0/0/1
R3(config)#ip route 192.168.0.64 255.255.255.192 serial 0/0/1
R3(config)#ip route 192.168.0.192 255.255.255.252 serial 0/0/1
R3(config)#exit
R3#show ip route
ping 192.168.0.194
R1(config)#ip route 192.168.0.64 255.255.255.192 serial 0/0/0
R1(config)#ip route 192.168.0.128 255.255.255.192 serial 0/0/0
R1(config)#ip route 192.168.0.196 255.255.255.252 serial 0/0/0
R1(config)#do show ip route
R1>enable
R1#conf t
R1(config)#ip route 0.0.0.0 0.0.0.0 serial 0/0/0
R2#conf t
R2(config)#ip route 0.0.0.0 0.0.0.0 serial 0/1/0
R2(config)#do show ip route static
R3>enable
R3#conf t
R3(config)#ip route 0.0.0.0 0.0.0.0 serial 0/0/1
R3(config)#do show ip route static
R1#enable
R1#conf t
```

## RIPv2

```text
R1(config)#router rip
R1(config-router)#version 2
R1(config-router)#no auto-summary
R1(config-router)#network 172.16.0.0
R1(config-router)#network 172.16.0.8
R1(config-router)#network 192.168.10.0
R1(config-router)#passive-interface gigabitEthernet 0/0
R1(config-router)#exit
R1(config)#
R1>en
R1#conf t
R1(config)#router rip
R1(config-router)#version 2
R1(config-router)#no auto-summary
R1(config-router)#network 172.16.0.0
R1(config-router)#network 172.16.0.8
R1(config-router)#network 192.168.10.0
R1(config-router)#passive-interface gigabitEthernet 0/0
R1(config-router)#exit
R1(config)#exit
R1#copy running-config startup-config
R1#
R2>en
R2#show ip route  connected
R2#conf t
R2(config)#router rip
R2(config-router)#version 2
R2(config-router)#no auto-summary
R2(config-router)#network 172.16.0.0
R2(config-router)#network 172.16.0.4
R2(config-router)#network 192.168.20.0
R2(config-router)#passive-interface gigabitEthernet 0/0
R2(config-router)#exit
R2(config)#exit
R2#copy running-config startup-config
R2#
R3>en
R3#show ip route connected
R3#conf t
R3(config)#router rip
R3(config-router)#version 2
R3(config-router)#no auto-summary
R3(config-router)#network 172.16.0.4
R3(config-router)#network 172.16.0.8
R3(config-router)#network 192.168.30.0
R3(config-router)#network 210.10.10.0
R3(config-router)#no auto-summary
R3(config-router)#passive-interface gigabitEthernet 0/0
R3(config-router)#exit
R3(config)#exit
R3#copy running-config startup-config
R3#show ip route rip
R3>enable
R3#conf t
R3(config)#ip route 0.0.0.0 0.0.0.0 serial 0/2/0
R3(config)#exit
R3#show ip route
R3>enable
R3#conf t
R3(config)#ip route 0.0.0.0 0.0.0.0 serial 0/2/0
R3(config)#exit
R3#show ip route
R3#
R3#conf t
R3(config)#router rip
R3(config-router)#default-information originate
R3(config-router)#exit
R3(config)#
R0#conf t
```

## OSPF, VLAN i trunk

```text
R0(config)#router ospf 1
R0(config-router)#router-id 1.1.1.0
R0(config-router)#network 192.168.0.0 0.0.0.255 area 0
R0(config-router)#network 172.16.0.0 0.0.0.3 area 0
R0(config-router)#network 172.16.0.8 0.0.0.3 area 0
R0(config-router)#auto-cost reference-bandwidth 1000
R0(config-router)#passive-interface gigabitEthernet 0/1
R0(config-router)#exit
R0(config)#exit
R0#
R1>en
R1#conf t
R1(config)#router ospf 1
R1(config-router)#router-id 1.1.1.1
R1(config-router)#network 192.168.1.0 0.0.0.255 area 0
R1(config-router)#network 172.16.0.4 0.0.0.3 area 0
R1(config-router)#network 172.16.0.8 0.0.0.3 area 0
R1(config-router)#auto-cost reference-bandwidth 1000
R1(config-router)#passive-interface gigabitEthernet 0/1
R1(config-router)#exit
R1(config)#exit
R1#
R2>en
R2#conf t
R2(config)#router ospf 1
R2(config-router)#router-id 1.1.1.2
R2(config-router)#network 192.168.2.0 0.0.0.255 area 0
R2(config-router)#network 172.16.0.4 0.0.0.3 area 0
R2(config-router)#network 172.16.0.0 0.0.0.3 area 0
R2(config-router)#auto-cost reference-bandwidth 1000
R2(config-router)#passive-interface gigabitEthernet 0/1
R2(config-router)#exit
R2(config)#
R2(config)#exit
R2#show ip route ospf
S2#conf t
S2(config)#vlan 10
S2(config-vlan)#name Workstation
S2(config-vlan)#exit
S2(config)#vlan 20
S2(config-vlan)#name Servers
S2(config-vlan)#exit
S2(config)#do show vlan brief
S2(config)#interface range fastEthernet 0/1-4
S2(config-if-range)#switchport mode access
S2(config-if-range)#switchport access vlan 10
S2(config-if-range)#exit
S2(config)#interface range fastEthernet 0/5-6
S2(config-if-range)#switchport mode access
S2(config-if-range)#switchport access vlan 20
S2(config-if-range)#exit
S2(config)#do show vlan brief
S1>enable
S1#conf t
S1(config)#vlan 10
S1(config-vlan)#name Workstation
S1(config-vlan)#exit
S1(config)#vlan 20
S1(config-vlan)#name Servers
S1(config-vlan)#exit
S1(config)#interface range fastEthernet 0/1-2
S1(config-if-range)#switchport mode access
S1(config-if-range)#switchport access vlan 10
S1(config-if-range)#exit
S1(config)#interface fastEthernet 0/3
S1(config-if)#switchport mode access
S1(config-if)#switchport access vlan 20
S1(config-if)#exit
S1(config)#do show vlan brief
S1>enable
S1#conf t
S1(config)#interface range gigabitEthernet 0/1-2
S1(config-if-range)#switchport mode trunk
S1(config-if-range)#
S1(config-if-range)#exit
```

## ACL i pozostałe konfiguracje VLAN

```text
do show interfaces switchport
S2>en
S2#conf t
S2(config)#interface gigabitEthernet 0/1
S2(config-if)#switchport mode trunk
S2(config-if)#exit
S2(config)#vlan 30
S2(config-vlan)#name Native
S2(config-vlan)#exit
S2(config)#interface gigabitEthernet 0/1
S2(config-if)#switchport trunk native vlan 30
S2(config-if)#exit
S1#copy running-config startup-config
S2#copy running-config startup-config
do copy running-config startup-config
R1>enable
R1#conf t
R1(config)#interface gigabitEthernet 0/0
R1(config-if)#no shutdown
R1(config-if)#exit
R2>enable
R2#conf terminal
R2(config)#ip access-list standard 1
R2(config-std-nacl)#exit
R2(config)#access-list 1 deny 172.16.2.0 0.0.0.255
R2(config)#access-list 1 permit any
R2(config)#interface gigabitEthernet 0/0
R2(config-if)#ip access-group 1 out
R2(config-if)#exit
R1>enable
R1#configure  terminal
R1(config)#ip access-list standard BLOCK_HOST
R1(config-std-nacl)#deny host 192.168.2.1
R1(config-std-nacl)#permit any
R1(config-std-nacl)#exit
R1(config)#interface gigabitEthernet 0/0
R1(config-if)#ip access-group BLOCK_HOST out
R1(config-if)#exit
R1(config)#do show access-list
R2>enable
R2#conf t
R2(config)#ip access-list extended 100
R2(config-ext-nacl)#exit
R2(config)#access-list 100 deny ip host 172.16.2.1 host 192.168.1.2
R2(config)#access-list 100 permit ip any any
R2(config)#interface gigabitEthernet 0/1
R2(config-if)#ip access-group 100 in
R2(config-if)#exit
R2(config)#do show access-list
R1(config)#ip access-list extended BLOCK_HTTP
R1(config-ext-nacl)#deny tcp host 192.168.1.2 host 172.16.1.2 eq 80
R1(config-ext-nacl)#permit ip any any
R1(config-ext-nacl)#exit
R1(config)#interface gigabitEthernet 0/0
R1(config-if)#ip access-group BLOCK_HTTP in
R1(config-if)#exit
R1(config)#do show access-list
```

## Uwagi do wariantów

- `ip add`, `R3(config)#ip route 192.168.0.0 255.255.255.192 ser` i inne urwane polecenia to próby wpisywania składni — kolejne linie pokazują pełne formy. Nie wykonuj ich automatycznie.
- `wr` wymaga privileged EXEC, `do wr` może działać z global config.
- `interface range fastEthernet 0/4` może działać jako zakres jednoelementowy; prostsze `interface fastEthernet 0/4`.
- `route delete 0.0.0.0` może odciąć domyślną trasę hosta; wykonuj tylko w VM.
- `arp -d` wymaga określenia wpisu lub `*` zależnie od implementacji. Nie zmieniaj oryginału bez oznaczenia.
- `network` w RIP ma semantykę classful na IOS, a w OSPF dopasowuje interfejsy przez wildcard.
- `show running-config` może wyświetlać sekrety, dlatego nie publikuj konfiguracji z rzeczywistych urządzeń.
