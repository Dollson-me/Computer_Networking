# NET-05-LS3 — Configure IPv6 Addressing

[Laboratoria](index.md) · [Teoria](../05-ip-routing/index.md)

**Środowisko:** własna sieć/VM lub Cisco Packet Tracer. 


## Task 1 — Review Questions
IPv6: 128 bitów, zapis hex i kompresja zer, typy unicast/multicast/anycast (bez broadcast), global unicast i link-local FE80::/10. Typowy prefix /64; global routing prefix, subnet ID, interface ID. Szczegóły w [IPv6](../05-ip-routing/index.md).

## Task 2 — Configure IPv6
### Part 1 — Global unicast on R1
1. Wejdź w global config.
2. `ipv6 unicast-routing`.
3. Gi0/0: `2001:cafe:abcd:1::/64`.
4. Gi0/1: `2001:cafe:abcd:2::/64`.
5. Włącz oba porty.
6. `show ipv6 interface brief`.

```text
ipv6 unicast-routing
interface gigabitethernet 0/0
ipv6 address 2001:cafe:abcd:1::/64
exit
interface gigabitethernet 0/1
ipv6 address 2001:cafe:abcd:2::/64
exit
interface range gigabitethernet 0/0-1
no shutdown
exit
end
show ipv6 interface brief
```

### Part 2 — PCs and connectivity
7–10. User1 → Desktop → IP Configuration → IPv6 static → adres i brama, pozostaw link-local.
11. User2 analogicznie.
12. User3/4 w drugiej sieci.

| Host | IPv6 /64 | Gateway |
|---|---|---|
| User1 | 2001:CAFE:ABCD:1::1 | 2001:CAFE:ABCD:1:: |
| User2 | 2001:CAFE:ABCD:1::2 | 2001:CAFE:ABCD:1:: |
| User3 | 2001:CAFE:ABCD:2::1 | 2001:CAFE:ABCD:2:: |
| User4 | 2001:CAFE:ABCD:2::2 | 2001:CAFE:ABCD:2:: |

13. User1 ping bramy; 14. ping User2; 15. User3 ping bramy i User4; 16. User1 ping User3 (routing). Używaj CMD, nie ikony koperty PDU, która w historycznej wersji symulatora nie obsługuje poprawnie IPv6.

```text
ping 2001:cafe:abcd:1::
ping 2001:cafe:abcd:1::2
ping 2001:cafe:abcd:2::
ping 2001:cafe:abcd:2::2
ping 2001:cafe:abcd:2::1
```

### Part 3 — Optional: link-local
17. Na obu portach routera ustaw FE80::1.
18. User1 FE80::2.
19. User2 FE80::3.
20. User3 FE80::2, User4 FE80::3 (w osobnym segmencie).
21. Testy ping do FE80::1 i FE80::3 w każdej LAN. Link-local nie jest routowany między LAN.

```text
interface gigabitethernet 0/0
ipv6 address fe80::1 link-local
exit
interface gigabitethernet 0/1
ipv6 address fe80::1 link-local
exit
end
show ipv6 interface brief
```

Wyniki w symulatorze: up/up, prawidłowe global i link-local, pingi lokalne i między LAN dla global unicast.
