# NET-06-LS1 — Subnetting Practice

[Laboratoria](index.md) · [Teoria](../06-subnetting/index.md)

**Środowisko:** własna sieć/VM lub Cisco Packet Tracer. **Czas kursowy:** 30–60 min. 


## Task 1 — CIDR & VLSM
1. /28 = 255.255.255.240, ostatni oktet 11110000 = 128+64+32+16.
2. Klasy A/B/C: /8, /16, /24.
3. 255.255.255.128 (/25) = 126 użytecznych hostów.
4. Podział na mniejsze sieci: efektywne wykorzystanie adresów, mniejsze domeny broadcast i zarządzanie.

## Task 2 — Practice Questions
1. 192.168.1.0/24, 45 hostów na podsieć. Opcje /25, 255.255.224.0, /26, /27. Odpowiedź /26 = 255.255.255.192 (62 hosty; najmniejsza pasująca).
2. 172.16.0.0, 255.255.252.0: 510, 1022, 254, 1024. Odpowiedź 1022 (/22).
3. 192.168.10.0/24 z maską 255.255.255.224 daje 8 podsieci: prawda.
4. 10.0.0.0/24, min. 3 sieci i 35 hostów: /26, 255.255.255.192.

| Network | Hosty | Broadcast |
|---|---|---|
| 10.0.0.0/26 | 10.0.0.1 – 10.0.0.62 | 10.0.0.63 |
| 10.0.0.64/26 | 10.0.0.65 – 10.0.0.126 | 10.0.0.127 |
| 10.0.0.128/26 | 10.0.0.129 – 10.0.0.190 | 10.0.0.191 |
| 10.0.0.192/26 | 10.0.0.193 – 10.0.0.254 | 10.0.0.255 |

5. 10.0.0.0, maska 255.255.255.240: /28 (opcje /25,/30,/27,/28).
6. 192.168.23.61/28: network 192.168.23.48 (opcje .0,.48,.32,.60).
7. Hosty 10.1.16.0/20: z opcji 10.1.15.255, 10.1.16.7, 10.1.80.150, 10.1.16.250, 10.1.32.50, 10.1.30.10 poprawne są **10.1.16.7, 10.1.16.250, 10.1.30.10**.
8. Hosty pierwszej podsieci 192.168.4.0/26: z opcji .67,.128,.15,192.138.4.132,.61,.125 poprawne **192.168.4.15, 192.168.4.61**.
9. 172.16.0.0/24 na 64 sieci po 4 adresy: /30, 255.255.255.252. Pierwsze trzy:

| Network | Hosty | Broadcast |
|---|---|---|
| 172.16.0.0/30 | 172.16.0.1 – 172.16.0.2 | 172.16.0.3 |
| 172.16.0.4/30 | 172.16.0.5 – 172.16.0.6 | 172.16.0.7 |
| 172.16.0.8/30 | 172.16.0.9 – 172.16.0.10 | 172.16.0.11 |

10. 192.168.10.0/24 na 8 sieci: /27, 255.255.255.224. Pierwsze cztery:

| Network | Hosty | Broadcast |
|---|---|---|
| 192.168.10.0/27 | 192.168.10.1 – 192.168.10.30 | 192.168.10.31 |
| 192.168.10.32/27 | 192.168.10.33 – 192.168.10.62 | 192.168.10.63 |
| 192.168.10.64/27 | 192.168.10.65 – 192.168.10.94 | 192.168.10.95 |
| 192.168.10.96/27 | 192.168.10.97 – 192.168.10.126 | 192.168.10.127 |

11. 80.0.0.0/16, maksymalna liczba sieci po min. 500 hostów: /23, 255.255.254.0, 128 podsieci po 510 hostów. Pierwsze cztery:

| Network | Hosty | Broadcast |
|---|---|---|
| 80.0.0.0/23 | 80.0.0.1 – 80.0.1.254 | 80.0.1.255 |
| 80.0.2.0/23 | 80.0.2.1 – 80.0.3.254 | 80.0.3.255 |
| 80.0.4.0/23 | 80.0.4.1 – 80.0.5.254 | 80.0.5.255 |
| 80.0.6.0/23 | 80.0.6.1 – 80.0.7.254 | 80.0.7.255 |

Wyniki wyliczono niezależnie. Adresy publiczne w zadaniach to wyłącznie przykłady rachunkowe.
