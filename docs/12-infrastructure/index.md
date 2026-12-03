# 12 — Infrastructure Services

[Indeks](../index.md) · [Laboratoria](../labs/index.md)


## DHCP overview

Dynamic Host Configuration Protocol automatyzuje przydzielanie adresów i ustawień sieciowych. DHCPv4 klient UDP/68, serwer UDP/67. DORA: Discover (szuka serwera, początkowo broadcast z 0.0.0.0), Offer (propozycja adresu i opcji), Request (wybór oferty), ACK (potwierdzenie dzierżawy). DHCPNAK odrzuca żądanie, DECLINE sygnalizuje konflikt, RELEASE zwalnia dzierżawę, INFORM prosi o opcje bez przydziału. Lease ogranicza czas użycia adresu; typowo T1=50% i T2=87,5% czasu dzierżawy (o ile nie ustawiono inaczej). Dynamic allocation wybiera wolny adres z puli, automatic allocation może nadawać trwały adres, manual/reservation wiąże go z klientem. Options: maska, router/default gateway (3), DNS (6), domain name (15), lease time (51). Excluded addresses nie są przydzielane z puli. DHCP broadcast nie przechodzi przez router bez relay; relay przekazuje żądanie do serwera i identyfikuje podsieć klienta przez giaddr. Weryfikacja obejmuje binding, konflikty, poprawną bramę/DNS i łączność.

```text
ip dhcp excluded-address 192.168.1.1 192.168.1.10
ip dhcp pool LAN
network 192.168.1.0 255.255.255.0
default-router 192.168.1.1
dns-server 8.8.8.8
domain-name cyber.local
lease 7
exit
show ip dhcp pool
show ip dhcp binding
show ip dhcp conflict
```

To dodatkowy przykład konfiguracji, nie odtworzony plik `.pka`. Na interfejsie od strony klientów innej sieci `ip helper-address <IP serwera>`. Router może być też klientem DHCP na interfejsie: `ip address dhcp`. Windows `ipconfig /release`, `ipconfig /renew`, `ipconfig /all`. DHCP snooping ogranicza zaufane porty serwerowe; rogue DHCP i wyczerpanie puli są zagrożeniami. IPAM to zarządzanie przestrzenią adresową (plan, rezerwacje, wykorzystanie, powiązanie z DNS/DHCP).

## NAT overview

Network Address Translation zmienia adresy w nagłówkach IP; PAT (Port Address Translation, NAT overload) rozróżnia również porty transportowe i pozwala wielu hostom współdzielić jeden publiczny adres. Zwykle na urządzeniu brzegowym (router/firewall). RFC1918 daje prywatną przestrzeń, NAT ogranicza zużycie globalnych IPv4. NAT nie jest firewallem ani samodzielną gwarancją bezpieczeństwa. Utrudnia połączenia przychodzące, troubleshooting i niektóre protokoły end-to-end. Translation table mapuje wartości i przechowuje stan.

| Termin | Znaczenie |
|---|---|
| Inside local | Adres hosta wewnętrznego widziany w LAN, np. 10.0.0.10 |
| Inside global | Reprezentacja wewnętrznego hosta po translacji, np. 209.15.10.1 |
| Outside local | Adres hosta zewnętrznego widziany od wewnątrz |
| Outside global | Adres hosta zewnętrznego w sieci zewnętrznej |

Static NAT 1:1 tworzy stałe mapowanie, dynamic NAT wybiera wolny adres z publicznej puli, PAT multiple-to-one mapuje połączenia na adres/port. Port forwarding mapuje wybrany port publiczny na konkretną usługę w LAN; nie wystawiaj SSH bez kontroli dostępu. Liczba możliwych sesji nie jest prostym 65 536 na publiczny IP — zależy od implementacji, protokołu, portów i destination tuple.

## NAT implementation

Konfiguracja laboratoryjna z adresami 10.0.0.0/24 i 209.15.10.0/24 (wyłącznie symulator). `ip nat inside` po stronie LAN, `ip nat outside` po stronie WAN. Warianty alternatywne:

```text
interface gigabitEthernet 0/0
ip add 10.0.0.1 255.255.255.0
ip nat inside
no shutdown
exit
interface serial 0/0/0
ip add 209.15.10.1 255.255.255.0
ip nat outside
no shutdown
exit
```

```text
ip nat inside source static 10.0.0.10 209.15.10.1
ip nat inside source static tcp 10.0.0.10 22 209.15.10.1 8080
```

```text
ip nat pool ToFreedom 209.15.10.1 209.15.10.10 netmask 255.255.255.0
access-list 1 permit 10.0.0.0 0.0.0.255
ip nat inside source list 1 pool ToFreedom
```

```text
ip nat inside source list 1 pool ToFreedom overload
ip nat inside source list 1 interface serial 0/0/0 overload
```

Ostatnie dwie linie to alternatywne sposoby PAT, nie wykonuj obu jako jednego ćwiczenia. Pula musi być przydzielona i routowana przez ISP, unikaj konfliktu z adresem samego interfejsu; adresy publiczne w przykładzie nie są do używania na rzeczywistym łączu bez uprawnienia. `show ip nat statistics` pokazuje interfejsy, liczbę translacji, hits/misses, alokację puli; `show ip nat translations` pokazuje inside/outside local/global i porty, statyczne mapowania widoczne stale. Weryfikuj po wygenerowaniu ruchu z hosta i sprawdzeniu routingu zwrotnego.


## DHCP — konfiguracja LAN1 w Cisco IOS

Kursowy wariant używa 192.168.0.0/24, rezerwuje bramę 192.168.0.1 oraz blok 192.168.0.100–150 (np. serwery). DNS 192.168.0.105, domena Cyber.com, dzierżawa 0 dni, 4 godziny, 30 minut.

```text
ip dhcp excluded-address 192.168.0.1
ip dhcp excluded-address 192.168.0.100 192.168.0.150
ip dhcp pool LAN1
network 192.168.0.0 255.255.255.0
default-router 192.168.0.1
dns-server 192.168.0.105
domain-name Cyber.com
lease 0 4 30
exit
show ip dhcp pool
show ip dhcp binding
show ip dhcp conflict
```

W używanej wersji Packet Tracer polecenie `lease 0 4 30` może nie być obsługiwane, podczas gdy właściwe Cisco IOS je obsługuje. `show ip dhcp pool` pokazuje zakres i wykorzystanie puli, `show ip dhcp binding` przydziały i identyfikatory klientów, `show ip dhcp conflict` wykryte konflikty. DHCP na routerze jest wygodne dla małych sieci i oddziałów; centralny serwer DHCP daje rozbudowane zarządzanie i skalowanie, wymaga prawidłowych relay oraz dostępności serwera.

### IPv6 — trzy modele przydziału

SLAAC: klient otrzymuje prefiks i informację o routerze przez ICMPv6 RA i sam tworzy adres. Stateless DHCPv6: adres przez SLAAC, dodatkowe parametry (np. DNS) przez DHCPv6. Stateful DHCPv6: serwer zarządza przydziałem adresu i opcjami; domyślna brama IPv6 nadal wynika z Router Advertisements. DHCPv6 używa UDP 546 (client) i 547 (server). EUI-64 to jedna z metod tworzenia identyfikatora interfejsu, nie osobny protokół DHCP.

## Powiązane laboratoria

- [NET-12-L1 — Configure DHCPv4 on a Cisco Router](../labs/net-12-l1.md)
