# 08 — Dynamic Routing

[Indeks](../index.md) · [Laboratoria](../labs/index.md)


## Dynamic routing

Protokoły dynamiczne wymieniają informacje o osiągalności, obliczają trasy i reagują na zmiany topologii. Convergence to czas dojścia routerów do spójnej informacji o sieci. IGP działa wewnątrz AS (RIP, OSPF, EIGRP, IS-IS), EGP między AS (BGP). Distance-vector opiera się na informacjach od sąsiadów, link-state buduje bazę stanu łączy i oblicza SPF, path-vector uwzględnia ścieżkę AS i politykę. Routing loops ograniczają m.in. split horizon, route poisoning, hold-down i TTL. Metryka zależy od protokołu (hop count, cost, parametry łącza). Administrative Distance to lokalne zaufanie IOS do źródła trasy: connected 0, static 1, eBGP 20, EIGRP internal 90, OSPF 110, IS-IS 115, RIP 120, iBGP 200, nieosiągalne 255 (typowe wartości Cisco, konfigurowalne).

## RIPv2

Routing Information Protocol v2 jest IGP distance-vector, hop count 1–15, 16 = unreachable. UDP/520, multicast 224.0.0.9, okresowe aktualizacje zwykle co 30 s; invalid 180 s, hold-down 180 s, flush 240 s (typowe IOS). RIPv1 classful, broadcast, nie przesyła maski; RIPv2 classless, wspiera VLSM/CIDR i uwierzytelnianie. RIPng dla IPv6 działa na UDP/521, multicast FF02::9. `network` w Cisco RIP aktywuje protokół na interfejsach pasującej sieci głównej; wpisy podsieci mogą być normalizowane do sieci classful. `no auto-summary` wyłącza automatyczną agregację. `passive-interface` blokuje wysyłanie aktualizacji na interfejsie, ale może nadal ogłaszać jego sieć innymi interfejsami. `default-information originate` rozgłasza default route; wcześniej zapewnij faktyczną trasę wyjściową.

```text
router rip
version 2
no auto-summary
network 172.16.0.0
network 172.16.0.8
network 192.168.10.0
passive-interface gigabitEthernet 0/0
exit
show ip protocols
show ip route rip
```

Przykład R1 z laboratorium; odrębne konfiguracje R2 i R3 są w [NET-08-LS1](../labs/net-08-ls1.md).

## OSPFv2

Open Shortest Path First jest IGP link-state dla IPv4 (OSPFv3 obsługuje IPv6). IP protocol 89 (nie port TCP/UDP), AD 110. Routery wymieniają Hello, tworzą sąsiedztwo, rozgłaszają LSA, synchronizują LSDB (Link State Database) i obliczają SPF Dijkstry. Hierarchia obszarów: backbone area 0, router wewnętrzny, ABR między obszarami, ASBR rozgłasza trasy zewnętrzne. Router ID jest 32-bitowym identyfikatorem w zapisie IPv4, unikalnym w domenie OSPF; ręcznie ustawiony ma pierwszeństwo, inaczej wybór zwykle najwyższy adres loopback, następnie aktywnego interfejsu. Process ID lokalny dla routera. DR/BDR ograniczają liczbę sąsiedztw na sieciach multiaccess; wybór według priority i router ID, priority 0 wyklucza wybór. Multicast 224.0.0.5 (AllSPFRouters) i .6 (AllDRouters).

Hello/Dead zwykle 10/40 s na Ethernet i point-to-point, zależnie od network type. Do sąsiedztwa potrzebna zgodność m.in. area, timerów, uwierzytelnienia, rodzaju sieci i często maski. Stany: Down, Init, 2-Way, ExStart, Exchange, Loading, Full. Typy pakietów: Hello, Database Description, Link State Request, Link State Update, Link State Acknowledgment. Cost = reference bandwidth / bandwidth interfejsu (minimum 1); wartość referencyjna historycznie 100 Mb/s, w labie `auto-cost reference-bandwidth 1000` (Mb/s), ustaw spójnie na wszystkich routerach. `network <IP> <wildcard> area <id>` wybiera interfejsy, nie jest dowolną reklamą sieci niepodłączonej.

```text
router ospf 1
router-id 1.1.1.0
network 192.168.0.0 0.0.0.255 area 0
network 172.16.0.0 0.0.0.3 area 0
network 172.16.0.8 0.0.0.3 area 0
auto-cost reference-bandwidth 1000
passive-interface gigabitEthernet 0/1
exit
show ip protocols
show ip ospf interface
show ip ospf neighbor
show ip route ospf
```

Passive interface ogłasza prefiks, ale nie tworzy sąsiedztwa na tym interfejsie. Default originate rozprowadza default route (typowo istniejącą, chyba że użyto `always`). OSPF route codes: O intra-area, O IA inter-area, O E1/E2 external, O N1/N2 NSSA external. Weryfikuj sąsiadów, LSDB, metryki, tablice, test end-to-end. [OSPF lab](../labs/net-08-ls2.md).

## Powiązane laboratoria

- [NET-08-LS1 — Configuring and Verifying RIPv2](../labs/net-08-ls1.md)
- [NET-08-LS2 — Configuring & Verifying OSPFv2](../labs/net-08-ls2.md)
