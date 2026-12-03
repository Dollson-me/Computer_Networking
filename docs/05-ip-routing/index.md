# 05 — IP & Routing Concepts

[Indeks](../index.md) · [Laboratoria](../labs/index.md)


## Number systems

Decimal: podstawa 10, cyfry 0–9; binary: podstawa 2, cyfry 0,1; hex: podstawa 16, cyfry 0–9 i A–F (10–15). Bit jest pojedynczą cyfrą binarną, nibble to 4 bity, octet to 8. Wagi oktetu: 128,64,32,16,8,4,2,1. Suma wag jedynek daje liczbę dziesiętną. Dzieląc liczbę przez 2 i czytając reszty od końca uzyskuje się binary. Każdy znak hex odpowiada 4 bitom, 2 znaki hex = oktet. Przykład 56 = 00111000 = 0x38. 172 = 10101100 = AC. MAC `00-B1-17-C2-A2-EE` = `00000000 10110001 00010111 11000010 10100010 11101110`.

## Router, interfejsy i routing

Router łączy różne sieci. Interfejs LAN (Ethernet/FastEthernet/GigabitEthernet), WAN (Ethernet/serial) oraz port konsoli/AUX pełnią różne role. Serial w tradycyjnym labie DCE zapewnia sygnał zegarowy, DTE go odbiera. `clock rate` ustawia zegar po stronie DCE, jeżeli wymagany; `show controllers serial` pozwala rozpoznać stronę. Router ma CPU, RAM, flash, ROM, NVRAM i IOS. Router przekazuje pakiet na podstawie docelowego IP, najdłuższego pasującego prefiksu, next-hop i wyjściowego interfejsu. Jeżeli brak trasy i default route, pakiet jest odrzucany. Router obniża TTL i może wysłać ICMP Time Exceeded. Bezpośrednio podłączona sieć pojawia się w RIB, gdy interfejs jest up/up i ma IP.

```text
show ip interface brief
show interfaces
show ip route
show ip route connected
show controllers serial 0/0/0
```

Stan `administratively down` oznacza `shutdown`, `up/down` fizycznie aktywny, ale problem L2, `up/up` gotowy do pracy na poziomie interfejsu. RIB zawiera kod źródła, prefiks, AD/metric, next-hop, czas i wyjście; FIB służy szybkiemu forwardingowi (uzupełnienie). `C` connected, `L` local host route, `S` static, `R` RIP, `O` OSPF, `D` EIGRP, `B` BGP, `*` candidate default.

## IPv4

Adres ma 32 bity. Unicast jeden host, broadcast cała podsieć, multicast grupa odbiorców (224.0.0.0/4). Historyczne klasy: A 1–126 /8, B 128–191 /16, C 192–223 /24, D 224–239, E 240–255; 127/8 loopback, 0/8 specjalne. RIR (Regional Internet Registry) przydziela zasoby adresowe regionalnie. Publiczne adresy są globalnie routowalne zgodnie z polityką; prywatne RFC1918 mogą być wielokrotnie używane w różnych sieciach: `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`. Link-local APIPA `169.254.0.0/16` w przypadku braku konfiguracji, loopback `127.0.0.1`, limited broadcast `255.255.255.255`. Network i broadcast nie są zwykłymi adresami hostów w typowej podsieci IPv4. Default gateway to osiągalny adres routera w lokalnej podsieci, nie koniecznie pierwszy lub ostatni użyteczny adres.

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
```

## IPv6

IPv6 ma 128 bitów w ośmiu grupach hex oddzielonych dwukropkami. Zera wiodące można pominąć, jeden ciąg zer zastąpić `::` tylko raz. Przykład `2001:0cafe` jest nieprawidłowym hextetem (5 cyfr); poprawny kursowy prefiks `2001:cafe:abcd:1::/64`. IPv6 nie ma broadcastu: używa unicast, multicast i anycast. Global unicast zwykle 2000::/3, link-local FE80::/10, unique local FC00::/7, multicast FF00::/8, loopback ::1, unspecified ::. Typowa sieć /64 ma 64 bity prefiksu i 64 identyfikatora interfejsu. EUI-64 tworzy identyfikator z MAC przez wstawienie FFFE i zmianę bitu U/L; możliwe są losowe/stabilne identyfikatory. SLAAC korzysta z Router Advertisements; DHCPv6 ma odrębną rolę. NDP używa ICMPv6 do wykrywania sąsiadów i routerów.

```text
ipv6 unicast-routing
interface gigabitEthernet 0/0
ipv6 address 2001:cafe:abcd:1::/64
no shutdown
exit
interface gigabitEthernet 0/1
ipv6 address 2001:cafe:abcd:2::/64
no shutdown
exit
show ipv6 interface brief
show ipv6 route
```

Kursowy adres kończący się `::` należy rozumieć jako konkretną konfigurację symulatora; zwykle w praktyce przydziela się routerowi np. `::1` i unika identyfikatora zero związanego z subnet-router anycast. Nie zmieniaj kursowej adresacji po cichu. Link-local można ręcznie ustawić `ipv6 address fe80::1 link-local` na różnych segmentach (unikalny w każdym z nich). Host może używać link-local jako bramy.

## Powiązane laboratoria

- [NET-05-LS1 — Converting Decimal, Binary, and Hex](../labs/net-05-ls1.md)
- [NET-05-LS2 — IPv4 and Initial Router Configuration](../labs/net-05-ls2.md)
- [NET-05-LS3 — Configure IPv6 Addressing](../labs/net-05-ls3.md)
