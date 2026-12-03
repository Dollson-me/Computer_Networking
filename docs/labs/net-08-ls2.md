# NET-08-LS2 — Configuring & Verifying OSPFv2

[Laboratoria](index.md) · [Teoria](../08-dynamic-routing/index.md)

**Środowisko:** własna sieć/VM lub Cisco Packet Tracer. 


## Task 1 — Configure OSPFv2
Trzy routery R0, R1 i R2, LAN 192.168.0.0/24, 192.168.1.0/24, 192.168.2.0/24, łącza 172.16.0.0/30, .4/30 i .8/30. Process 1, area 0, reference bandwidth 1000 Mb/s. Wszystkie polecenia w odpowiednim routerze.

1–4. R0: router ospf 1, router-id 1.1.1.0, ogłoś connected, passive Gi0/1.

```text
router ospf 1
router-id 1.1.1.0
network 192.168.0.0 0.0.0.255 area 0
network 172.16.0.0 0.0.0.3 area 0
network 172.16.0.8 0.0.0.3 area 0
auto-cost reference-bandwidth 1000
passive-interface gigabitEthernet 0/1
exit
exit
```

5. R1 i R2 analogicznie, unikalne ID.

**R1**
```text
router ospf 1
router-id 1.1.1.1
network 192.168.1.0 0.0.0.255 area 0
network 172.16.0.4 0.0.0.3 area 0
network 172.16.0.8 0.0.0.3 area 0
auto-cost reference-bandwidth 1000
passive-interface gigabitEthernet 0/1
exit
exit
```

**R2**
```text
router ospf 1
router-id 1.1.1.2
network 192.168.2.0 0.0.0.255 area 0
network 172.16.0.4 0.0.0.3 area 0
network 172.16.0.0 0.0.0.3 area 0
auto-cost reference-bandwidth 1000
passive-interface gigabitEthernet 0/1
exit
```

Weryfikacja: `show ip protocols`, `show ip ospf interface`, `show ip ospf neighbor`, `show ip route`, pingi między LAN. Na wszystkich routerach reference-bandwidth musi być spójne.

## Task 2 — Default Route with OSPF
1. R2 default route skierowana ku symulowanemu Internetowi przez Gi0/0.
2. Rozgłoś default route w OSPF.
3. Sprawdź tablice wszystkich routerów oraz łączność.

```text
ip route 0.0.0.0 0.0.0.0 gigabitEthernet 0/0
router ospf 1
default-information originate
exit
exit
show ip route
```

Na rzeczywistym łączu Ethernet preferowany jest next-hop lub fully specified route; zachowano ćwiczeniowy wariant interfejsowy. Oczekiwany wpis default z OSPF u pozostałych routerów, kod O*E2 typowo przy domyślnej redystrybucji. Nie deklaruj zaliczenia bez testu aktywności `.pka`.
