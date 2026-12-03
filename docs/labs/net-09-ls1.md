# NET-09-LS1 — Configuring VLANs, Trunks, and More

[Laboratoria](index.md) · [Teoria](../09-vlan-trunk/index.md)

**Środowisko:** własna sieć/VM lub Cisco Packet Tracer. 


## Task 1 — Revision Questions
1. VLAN: segmentacja, mniejszy broadcast domain, zarządzanie i polityki.
2. Broadcast pozostaje w danej VLAN.
3. Hosty różnych VLAN wymagają routingu.
4. Standardowy zakres Cisco 1–1005 (z zarezerwowanymi 1002–1005).
5. Trunk przenosi wiele VLAN.

## Task 2 — Configure and Verify VLANs
### Part 1
1–2. S1 i S2: `show vlan brief` — domyślnie VLAN 1, 1002–1005 historyczne wpisy.

### Part 2
3–4. Utwórz VLAN 10 Workstation i 20 Servers na obu switchach.

### Part 3
5. S1 Fa0/1–2 VLAN 10, Fa0/3 VLAN 20.
6. S2 Fa0/1–4 VLAN 10, Fa0/5–6 VLAN 20.
7. `do show vlan brief` na obu.

```text
vlan 10
name Workstation
exit
vlan 20
name Servers
exit
```

**S1**
```text
interface range fastethernet 0/1-2
switchport mode access
switchport access vlan 10
exit
interface fastethernet 0/3
switchport mode access
switchport access vlan 20
exit
do show vlan brief
```

**S2**
```text
interface range fastethernet 0/1-4
switchport mode access
switchport access vlan 10
exit
interface range fastethernet 0/5-6
switchport mode access
switchport access vlan 20
exit
do show vlan brief
```

### Part 4
8. PC1–PC6: 10.0.0.1–10.0.0.6/24, gateway 10.0.0.254.
9. Server1–Server3: 192.168.0.1–192.168.0.3/24, gateway 192.168.0.254.
10. PC1 ping PC2 (na S1).
11. Test PC3–PC6 (na S2).
12. PC1 → PC6 przed trunk: oczekiwany brak łączności.

## Task 3 — Configure Trunks and Native VLAN
1–3. S1 Gi0/1 i Gi0/2 trunk, S2 Gi0/1 trunk. Gi0/2 S1 prowadzi do routera.
4. VLAN 30 Native na obu.
5–6. Native VLAN30 na obu końcach Gi0/1.
7. `do show interfaces switchport`.
8. `do show interfaces trunk`.
9. Zapis na obu.
10. Ping PC1 → PC3: sukces.
11. PC1 → Server2: brak routingu, nieudany.

**S1**
```text
interface range gigabitEthernet 0/1-2
switchport mode trunk
exit
vlan 30
name Native
exit
interface gigabitEthernet 0/1
switchport trunk native vlan 30
exit
do show interfaces switchport
do show interfaces trunk
do copy running-config startup-config
```

**S2**
```text
interface gigabitEthernet 0/1
switchport mode trunk
exit
vlan 30
name Native
exit
interface gigabitEthernet 0/1
switchport trunk native vlan 30
exit
do show interfaces trunk
do copy running-config startup-config
```

## Task 4 — Inter-VLAN Routing (Router-on-a-Stick)
1. S1 Gi0/2 trunk.
2. R1 global config.
3. Gi0/0 no shutdown.
4–6. Gi0/0.10, dot1Q 10, IP 10.0.0.254/24.
7–9. Gi0/0.20, dot1Q 20, IP 192.168.0.254/24.
10. `show ip interface brief`, `show running-config`.
11. Zapis.
12. PC1 ping wszystkie PC i serwery; oczekiwany sukces, o ile nie ma ACL.

```text
interface gigabitEthernet 0/0
no shutdown
exit
interface gigabitEthernet 0/0.10
encapsulation dot1Q 10
ip address 10.0.0.254 255.255.255.0
exit
interface gigabitEthernet 0/0.20
encapsulation dot1Q 20
ip address 192.168.0.254 255.255.255.0
exit
end
show ip interface brief
show running-config
copy running-config startup-config
```
