# NET-08-LS1 — Configuring and Verifying RIPv2

[Laboratoria](index.md) · [Teoria](../08-dynamic-routing/index.md)

**Środowisko:** własna sieć/VM lub Cisco Packet Tracer. 


## Task 1 — Revision Questions
1. RIP AD 120.
2. Kod R.
3. Aktualizacje 30 s, typowe hold-down 180 s; RIP nie ma osobnych Hello jak OSPF.
4. RIPv2 wspiera VLSM i uwierzytelnianie.

## Task 2 — Configure RIPv2
### Part 1 — Enable and configure
Uruchom na R1, zapisz, następnie R2 i R3. Sprawdź connected przed wyborem sieci. Komendy `network` zachowują kursowe adresy podsieci, choć IOS może je normalizować do classful network.

**R1**
```text
router rip
version 2
do show ip route connected
network 172.16.0.0
network 172.16.0.8
network 192.168.10.0
no auto-summary
passive-interface gigabitethernet 0/0
exit
exit
copy running-config startup-config
```

**R2**
```text
router rip
version 2
do show ip route connected
network 172.16.0.0
network 172.16.0.4
network 192.168.20.0
no auto-summary
passive-interface gigabitethernet 0/0
exit
exit
copy running-config startup-config
```

**R3**
```text
router rip
version 2
do show ip route connected
network 172.16.0.4
network 172.16.0.8
network 192.168.30.0
network 210.10.10.0
no auto-summary
passive-interface gigabitethernet 0/0
exit
exit
copy running-config startup-config
```

### Part 2 — Verify
4. R1 `show ip route`, porównaj remote networks z kodem R.
5. `show ip protocols`, sprawdź version, timers, passive interfaces, networks.
6. Powtórz na R2 i R3.

### Part 3 — Connectivity
7. Z PC1 ping wszystkie pozostałe PC. Oczekiwany sukces po convergence.

## Task 3 — Propagating a Default Route
1. PC1 ping 8.8.8.8 przed default route — oczekiwany brak.
2. R3 trasa domyślna przez Serial0/2/0.
3. R2 `show ip route` przed rozgłoszeniem.
4. R3 default-information originate.
5. R1/R2/R3: `show ip route` i porównanie, R1/R2 powinny mieć RIP default route (R*).
6. Ponów ping 8.8.8.8 z hostów.

```text
ip route 0.0.0.0 0.0.0.0 serial 0/2/0
router rip
default-information originate
exit
end
show ip route
show ip route rip
show ip protocols
```

Przy braku trasy sprawdź adresy i maski serial, stan up/up, passive na właściwym LAN, `network`, version 2 i default route na R3.
