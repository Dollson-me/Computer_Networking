# 06 — Subnetting Concepts

[Indeks](../index.md) · [Laboratoria](../labs/index.md)


## Subnetting, CIDR i VLSM

Subnetting dzieli przestrzeń adresową na mniejsze sieci, aby oddzielić domeny broadcast, poprawić zarządzanie, zastosować polityki bezpieczeństwa i wykorzystać adresy efektywnie. Maska IPv4 ma ciąg jedynek od lewej i zer od prawej. CIDR (Classless Inter-Domain Routing) zapisuje liczbę bitów prefiksu jako `/n`, niezależnie od dawnych klas. VLSM (Variable Length Subnet Mask) używa podsieci różnej wielkości, aby przydzielać adresy według potrzeb.

Dla klasycznej podsieci /p: liczba bitów hosta h=32−p, liczba adresów 2^h, zwykle 2^h−2 adresów hostów. Network = IP AND maska, broadcast = network OR odwrotność maski. Pierwszy host = network+1, ostatni = broadcast−1. /31 na point-to-point i /32 to wyjątki od odejmowania dwóch. Liczba równych podsieci po pożyczeniu k bitów = 2^k. Wildcard mask = 255.255.255.255 − subnet mask. Krok w zmiennym oktecie = 256 − wartość maski. 

| Prefix | Maska | Adresy | Typowa liczba hostów |
|---|---|---:|---:|
| /8 | 255.0.0.0 | 16777216 | 16777214 |
| /9 | 255.128.0.0 | 8388608 | 8388606 |
| /10 | 255.192.0.0 | 4194304 | 4194302 |
| /11 | 255.224.0.0 | 2097152 | 2097150 |
| /12 | 255.240.0.0 | 1048576 | 1048574 |
| /13 | 255.248.0.0 | 524288 | 524286 |
| /14 | 255.252.0.0 | 262144 | 262142 |
| /15 | 255.254.0.0 | 131072 | 131070 |
| /16 | 255.255.0.0 | 65536 | 65534 |
| /17 | 255.255.128.0 | 32768 | 32766 |
| /18 | 255.255.192.0 | 16384 | 16382 |
| /19 | 255.255.224.0 | 8192 | 8190 |
| /20 | 255.255.240.0 | 4096 | 4094 |
| /21 | 255.255.248.0 | 2048 | 2046 |
| /22 | 255.255.252.0 | 1024 | 1022 |
| /23 | 255.255.254.0 | 512 | 510 |
| /24 | 255.255.255.0 | 256 | 254 |
| /25 | 255.255.255.128 | 128 | 126 |
| /26 | 255.255.255.192 | 64 | 62 |
| /27 | 255.255.255.224 | 32 | 30 |
| /28 | 255.255.255.240 | 16 | 14 |
| /29 | 255.255.255.248 | 8 | 6 |
| /30 | 255.255.255.252 | 4 | 2 |
| /31 | 255.255.255.254 | 2 | 2 |
| /32 | 255.255.255.255 | 1 | 1 |

Przykład: `192.168.23.61/28`: maska 255.255.255.240, blok 16, network .48, broadcast .63, hosty .49–.62. 10.1.16.0/20 obejmuje 10.1.16.0–10.1.31.255. /22 ma 1024 adresy, 1022 hosty. /26 wystarcza dla 45 hostów i daje cztery podsieci w /24; /27 daje osiem po 30 hostów.

## Projektowanie planu adresowego

Zbierz wymagania hostów dla LAN, VLAN i łączy. Wybierz najmniejszy blok mieszczący hosty i adresy infrastruktury. W VLSM przydzielaj największe bloki najpierw, wyrównując granice do rozmiaru bloku; następnie mniejsze, zachowując rezerwę na rozwój. Zapisz network, maskę, pierwszy/ostatni host, broadcast, bramę, VLAN, statyczne adresy i zakres DHCP. Nigdy nie używaj adresu sieci jako bramy hosta. Ustal miejsce agregacji tras tak, aby agregat nie obejmował nieosiągalnych lub obcych sieci bez świadomej decyzji.

Przykład kursowy: 172.16.10.0/24 na 8 podsieci:

| Network | Hosty | Broadcast |
|---|---|---|
| 172.16.10.0/27 | 172.16.10.1 – 172.16.10.30 | 172.16.10.31 |
| 172.16.10.32/27 | 172.16.10.33 – 172.16.10.62 | 172.16.10.63 |
| 172.16.10.64/27 | 172.16.10.65 – 172.16.10.94 | 172.16.10.95 |
| 172.16.10.96/27 | 172.16.10.97 – 172.16.10.126 | 172.16.10.127 |
| 172.16.10.128/27 | 172.16.10.129 – 172.16.10.158 | 172.16.10.159 |
| 172.16.10.160/27 | 172.16.10.161 – 172.16.10.190 | 172.16.10.191 |
| 172.16.10.192/27 | 172.16.10.193 – 172.16.10.222 | 172.16.10.223 |
| 172.16.10.224/27 | 172.16.10.225 – 172.16.10.254 | 172.16.10.255 |

Narzędzia: [kalkulator IP](https://42.pl/ipcalc/), [IP → binary](https://www.browserling.com/tools/ip-to-bin), [binary → IP](https://www.browserling.com/tools/bin-to-ip). [Ćwiczenia](../labs/net-06-ls1.md), [projekt Cisco](../projects/final-project.md).

## Powiązane laboratoria

- [NET-06-LS1 — Subnetting Practice](../labs/net-06-ls1.md)
