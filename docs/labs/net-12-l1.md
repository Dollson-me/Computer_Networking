# NET-12-L1 — Configure DHCPv4 on a Cisco Router

[Laboratoria](index.md) · [Teoria](../12-infrastructure/index.md)

**Środowisko:** własna sieć/VM lub Cisco Packet Tracer. **Czas kursowy:** 30–60 min. 


## Status ćwiczenia
Dostępny jest cel i wykaz czterech etapów, ale nie ma szczegółowej instrukcji rozwiązania ani pliku `NET-12-L1.pka`. Nie przypisuję przykładowych adresów do nieznanej topologii oryginalnego labu.

## Cel i etapy kursowe
1. Odpowiedzieć na pytania dotyczące DHCP.
2. Skonfigurować usługę DHCPv4 na R1.
3. Zweryfikować konfigurację DHCP.
4. Skonfigurować DHCP relay.

Packet Tracer 7.2.2 lub wyższy, wszystkie platformy, czas 30–60 min. Szczegółowe rozwiązanie poniżej jest **dodatkowym samodzielnym ćwiczeniem**, nie oryginalną odpowiedzią.

## Dodatkowe ćwiczenie — działający DHCP i relay
Topologia: R1 Gi0/0 = 192.168.1.1/24 do klienta A, Gi0/1 = 10.1.1.1/30 do R2 Gi0/0 = 10.1.1.2/30, R2 Gi0/1 = 192.168.2.1/24 do klienta B. Wszystkie porty up/up. Ustaw trasy statyczne między routerami. Na R1 skonfiguruj pule i wykluczenia:

```text
ip dhcp excluded-address 192.168.1.1 192.168.1.10
ip dhcp excluded-address 192.168.2.1 192.168.2.10
ip dhcp pool LOCAL
network 192.168.1.0 255.255.255.0
default-router 192.168.1.1
dns-server 8.8.8.8
exit
ip dhcp pool REMOTE
network 192.168.2.0 255.255.255.0
default-router 192.168.2.1
dns-server 8.8.8.8
exit
ip route 192.168.2.0 255.255.255.0 10.1.1.2
```

R2:

```text
ip route 192.168.1.0 255.255.255.0 10.1.1.1
interface gigabitEthernet 0/1
ip helper-address 10.1.1.1
exit
```

Klienci: Desktop → IP Configuration → DHCP. Na R1 `show ip dhcp binding`, `show ip dhcp pool`, `show ip dhcp conflict`. Sprawdź bramy i adresy w odpowiednich podsieciach; ping bramy, następnie hosta w drugiej sieci. W Simulation Mode obserwuj DORA. W razie problemu sprawdź `giaddr`, routing zwrotny, wykluczenia i stan interfejsów.
