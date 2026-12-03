# 11 — Access Control Lists

[Indeks](../index.md) · [Laboratoria](../labs/index.md)


## ACL overview

Access Control List to uporządkowany zestaw Access Control Entries (ACE) dopuszczających lub odrzucających ruch. Router sprawdza pakiet od góry, stosuje pierwszą pasującą regułę, a na końcu istnieje implicit deny (odrzucenie wszystkiego niepasującego). ACL nie wykonuje kolejnych reguł po dopasowaniu. Standard IPv4 ACL filtruje przede wszystkim źródłowy IP, extended dodatkowo cel, protokół, porty i opcje. Numbered ACL: standard 1–99 oraz 1300–1999, extended 100–199 oraz 2000–2699. Named ACL umożliwia czytelną nazwę i edycję reguł. Wildcard: 0 oznacza bit wymagający zgodności, 1 ignorowany; `host` = wildcard 0.0.0.0, `any` = 255.255.255.255. `in` sprawdza ruch wchodzący przez interfejs przed routingiem, `out` wychodzący. Na dany protokół i kierunek interfejsu zwykle jedna ACL. Standard umieszczaj blisko celu, aby nie blokować innych destynacji; extended blisko źródła (zasada projektowa, zależna od polityki).

## Standard ACL

```text
access-list 1 deny 172.16.2.0 0.0.0.255
access-list 1 permit any
interface gigabitEthernet 0/0
ip access-group 1 out
exit
show access-lists
```

Named standard:

```text
ip access-list standard BLOCK_HOST
deny host 192.168.2.1
permit any
exit
interface gigabitEthernet 0/0
ip access-group BLOCK_HOST out
exit
```

`permit any` zachowuje pozostały ruch, jeśli taki jest cel polityki. `no ip access-group ...` odpina ACL od interfejsu; `no access-list ...` usuwa ACL (sprawdź zależności przed wykonaniem).

## Extended ACL

```text
access-list 100 deny ip host 172.16.2.1 host 192.168.1.2
access-list 100 permit ip any any
interface gigabitEthernet 0/1
ip access-group 100 in
exit
ip access-list extended BLOCK_HTTP
deny tcp host 192.168.1.2 host 172.16.1.2 eq 80
permit ip any any
exit
interface gigabitEthernet 0/0
ip access-group BLOCK_HTTP in
exit
```

`eq 80` dopasowuje port docelowy HTTP w tym położeniu; `eq www` jest aliasem. Inne operatory: `neq`, `lt`, `gt`, `range`. `ip` obejmuje wszystkie protokoły IPv4, `tcp`, `udp`, `icmp` wybierają konkretne. `established` sprawdza flagę ACK/RST, nie zastępuje pełnego stateful firewall. Sekwencje 10,20 pozwalają wstawić ACE między nimi:

```text
ip access-list extended BLOCK_HTTP
15 deny tcp host 192.168.1.2 host 172.16.1.2 eq 443
exit
do show access-lists
```

ACL musi być przypisana do interfejsu w odpowiednim kierunku; sama definicja nie filtruje ruchu. Weryfikuj zarówno ruch zabroniony, jak i dopuszczony oraz liczniki dopasowań. Unikaj odcięcia dostępu zarządzającego. [Lab](../labs/net-11-ls1.md).

## Powiązane laboratoria

- [NET-11-LS1 — Implement Standard and Extended ACLs](../labs/net-11-ls1.md)
