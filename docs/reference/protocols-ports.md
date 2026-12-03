# Protocols & Ports

[Indeks](../index.md)

Wartości typowe; numery protokołu IP i EtherType to nie porty transportowe.

| Protokół | Transport | Port/ID | Funkcja |
|---|---|---|---|
| HTTP | TCP | 80 | Web (jawny) |
| HTTPS | TCP | 443 | HTTP przez TLS; HTTP/3 używa QUIC/UDP 443 |
| DNS | UDP/TCP | 53 | Zapytania i transfery DNS |
| DHCPv4 | UDP | 67, 68 | Server, client |
| DHCPv6 | UDP | 547, 546 | Server, client |
| SMTP | TCP | 25 | Mail transport |
| POP3 | TCP | 110 | Odbiór poczty |
| SSH | TCP | 22 | Zdalny terminal |
| Telnet | TCP | 23 | Nieszyfrowany terminal |
| RDP | TCP/UDP | 3389 | Zdalny pulpit |
| SMB | TCP | 445 | Udostępnianie zasobów |
| FTP | TCP | 20, 21 | Dane active / kontrola; passive używa uzgodnionych portów |
| TFTP | UDP | 69 | Początkowe żądanie transferu |
| NTP | UDP | 123 | Synchronizacja czasu |
| SNMP | UDP | 161, 162 | Monitoring, trap |
| Syslog | UDP | 514 | Logi (inne transporty też istnieją) |
| RIPv2 | UDP | 520 | Routing distance-vector |
| RIPng | UDP | 521 | RIP dla IPv6 |
| BGP | TCP | 179 | Routing między AS |
| OSPF | IP | 89 (nr protokołu) | Bez TCP/UDP |
| ICMPv4 | IP | 1 (nr protokołu) | Diagnostyka, bez portu |
| ICMPv6 | IPv6 | 58 (nr next-header) | NDP, diagnostyka |
| ARP | Ethernet | 0x0806 (EtherType) | IPv4 → MAC, bez portu |
| CDP | L2 | — | Discovery Cisco |
| LLDP | L2 | 0x88CC (EtherType) | Discovery standardowe |
| DTP | L2 | — | Trunk negotiation |
| 802.1Q | L2 | 0x8100 (TPID) | Tag VLAN |
