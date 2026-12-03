# 07 — IPv4 & IPv6 Static Routing

[Indeks](../index.md) · [Laboratoria](../labs/index.md)


## Router operation i trasy statyczne

Trasa statyczna jest ręcznie skonfigurowanym wpisem do sieci docelowej. Może wskazywać next-hop (recursive lookup), interfejs wyjściowy (directly connected static) lub oba (fully specified). Na Ethernet preferuj next-hop lub pełną trasę, ponieważ samo wskazanie interfejsu może generować ARP dla każdego celu. Standardowa trasa statyczna ma w IOS domyślnie AD=1. RIB wybiera najbardziej szczegółowy prefiks; AD porównuje źródła tej samej trasy, metryka porównuje ścieżki wewnątrz protokołu. Default route `0.0.0.0/0` pasuje do każdego IPv4, ale przegrywa z bardziej szczegółowymi trasami; w IOS `S*` oznacza kandydata na gateway of last resort. Trasa floating static ma podwyższone AD, działa jako zapasowa. Summary route agreguje sieci, redukuje RIB i konfigurację, może jednak objąć nieistniejące sieci.

```text
ip route 192.168.0.64 255.255.255.192 serial 0/0/0
ip route 192.168.0.128 255.255.255.192 serial 0/0/0
ip route 192.168.0.196 255.255.255.252 serial 0/0/0
ip route 192.168.0.0 255.255.255.192 192.168.0.193
ip route 192.168.0.128 255.255.255.192 192.168.0.198
ip route 0.0.0.0 0.0.0.0 serial 0/0/0
show ip route
show ip route static
```

Usunięcie konkretnego wpisu wymaga `no ip route` z odpowiadającymi parametrami. Trasa statyczna jest przewidywalna, nie generuje aktualizacji dynamicznego routingu, ale ręczna konfiguracja słabo skaluje się i nie reaguje automatycznie na wszystkie awarie. Weryfikuj routing w obu kierunkach.

Windows CMD (zmienia lokalną trasę domyślną; wyłącznie własna VM):

```bat
route print
route add 0.0.0.0 mask 0.0.0.0 192.168.100.1 metric 1
route delete 0.0.0.0
```

IPv6: `ipv6 route <prefix>/<length> <next-hop lub interface>`, default `ipv6 route ::/0 <next-hop>`. Jeżeli next-hop jest link-local, podaj również interfejs wyjściowy. `show ipv6 route`, `show ipv6 interface brief`. Dodatkowy przykład poprawnej składni: `ipv6 route 2001:db8:2::/64 GigabitEthernet0/0 fe80::2`.

## Powiązane laboratoria

- [NET-07-LS1 — Configuring IPv4 Static and Default Routes](../labs/net-07-ls1.md)
