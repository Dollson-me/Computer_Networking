# NET-05-LS2 — IPv4 and Initial Router Configuration

[Laboratoria](index.md) · [Teoria](../05-ip-routing/index.md)

**Środowisko:** własna sieć/VM lub Cisco Packet Tracer. **Czas kursowy:** 30–60 min. 


## Cel i topologia
Packet Tracer, R1, S1/S2, User1–4, wstępnie podłączony segment WAN 7.7.7.0/30. `NET-05-L2.pka`.

## Task 1 — Initial Router Configuration
### Part 1
1. Straight-through R1 Gi0/0 → S1 Gi0/1.
2. Straight-through R1 Gi0/1 → S2 Gi0/1.

### Part 2
3. R1 CLI, `enable`, `configure terminal`.
4. Hostname R1.
5. Konto Admin / p@nd@.
6. Enable password c!sc0.
7. Banner.
8. Service password-encryption.
9. Console login local.
10. Show running-config i zapis.

```text
hostname R1
username Admin password p@nd@
enable password c!sc0
banner motd #Access to this device is for authorized personnel only!#
service password-encryption
line console 0
login local
exit
end
show running-config
copy running-config startup-config
```

## Task 2 — Configure IPv4
### Part 1 — Review Questions
1. IPv4 i maska: 32 bity.
2. Class D: multicast.
3. Publiczne IP są globalnie routowalne; prywatne RFC1918 nie są globalnie routowane.
4. Unicast jeden cel; broadcast cała domena.
5. RFC1918: 10/8, 172.16/12, 192.168/16.
6. Suffix/prefix: długość maski, np. /8 = 255.0.0.0.
7. Default gateway: adres lokalnego routera do innych sieci.
8. Router używa adresu docelowego i tablicy routingu (prefiks/next-hop).

### Part 2 — Router interfaces
9. Global configuration.
10. Gi0/0 `192.168.0.1/24`, no shutdown.
11. Gi0/1 `10.0.0.1/24`, no shutdown.
12–13. `do show ip interface brief`.
14. `do show ip route` — sprawdź connected, local, istniejącą trasę WAN.
15. C = connected, L = local /32.
16. Zapisz konfigurację.

```text
interface gigabitEthernet 0/0
ip address 192.168.0.1 255.255.255.0
no shutdown
exit
interface gigabitEthernet 0/1
ip address 10.0.0.1 255.255.255.0
no shutdown
exit
do show ip interface brief
do show ip route
end
copy running-config startup-config
```

### Part 3–4 — Configure PCs
17. User1 → Desktop.
18. IP Configuration.
19. User1 192.168.0.2/24.
20. Gateway 192.168.0.1.
21. User2 192.168.0.3/24.
22. Gateway 192.168.0.1.
23. `ipconfig` na User1/2.
24. User3 10.0.0.2/24, User4 10.0.0.3/24, gateway 10.0.0.1.

### Part 5 — Verify
25. User1 Desktop → Command Prompt.
26. `ipconfig`.
27. `ping 192.168.0.1`.
28. Ping User2, User3, User4.
29. `ping 8.8.8.8` w symulowanej sieci Internet.

```bat
ipconfig
ping 192.168.0.1
ping 192.168.0.3
ping 10.0.0.2
ping 10.0.0.3
ping 8.8.8.8
```

### Part 6 — Bonus: switch management IP
30–34. S1 CLI → VLAN1 → 192.168.0.4/24, no shutdown; `ip default-gateway 192.168.0.1`, ping R1.
35. S2 analogicznie 10.0.0.4/24, gateway 10.0.0.1.

**S1**
```text
interface vlan 1
ip address 192.168.0.4 255.255.255.0
no shutdown
exit
ip default-gateway 192.168.0.1
end
ping 192.168.0.1
```

**S2**
```text
interface vlan 1
ip address 10.0.0.4 255.255.255.0
no shutdown
exit
ip default-gateway 10.0.0.1
end
ping 10.0.0.1
```
