# Computer Networking — Knowledge Base

> Baza wiedzy technicznej do nauki sieci, Cisco IOS, Packet Tracer i cyberbezpieczeństwa. Opracowanie w języku polskim z angielską terminologią techniczną. Przykładowe konfiguracje są przeznaczone do własnego, izolowanego labu. Nie stanowią automatycznego skryptu do zastosowania na realnej sieci.

## Table of Contents

- [Learning Path](LEARNING-PATH.md)
- [Indeks dokumentacji](docs/index.md)
- [Laboratories](docs/labs/index.md)
- [Final Project](docs/projects/final-project.md)
- [Commands Reference](docs/reference/commands.md)
- [Original Commands](docs/reference/original-commands.md)
- [Protocols & Ports](docs/reference/protocols-ports.md)
- [Glossary](docs/reference/glossary.md)
- [Lab environment](docs/examples/lab-environment.md)
- [Short practices](docs/examples/practice.md)

## Knowledge Base / Technologies

- [01 — Introduction to Networks](docs/01-introduction/index.md)
- [02 — Network Fundamentals](docs/02-fundamentals/index.md)
- [03 — Switch & IOS Fundamentals](docs/03-switch-ios/index.md)
- [04 — Switch Security](docs/04-switch-security/index.md)
- [05 — IP & Routing Concepts](docs/05-ip-routing/index.md)
- [06 — Subnetting Concepts](docs/06-subnetting/index.md)
- [07 — IPv4 & IPv6 Static Routing](docs/07-static-routing/index.md)
- [08 — Dynamic Routing](docs/08-dynamic-routing/index.md)
- [09 — VLANs & Trunk](docs/09-vlan-trunk/index.md)
- [10 — Diagnostics & Troubleshooting](docs/10-troubleshooting/index.md)
- [11 — Access Control Lists](docs/11-acl/index.md)
- [12 — Infrastructure Services](docs/12-infrastructure/index.md)

## Laboratories

- [NET-01-LS1 — Local Network Configuration](docs/labs/net-01-ls1.md)
- [NET-02-LS1 — Network Examination with Wireshark](docs/labs/net-02-ls1.md)
- [NET-03-LS1 — Packet Tracer Installation](docs/labs/net-03-ls1.md)
- [NET-03-LS2 — Initial Cisco Device Configuration](docs/labs/net-03-ls2.md)
- [NET-03-LS3 — Backing Up Config Files and Managing the IOS](docs/labs/net-03-ls3.md)
- [NET-04-LS1 — Configure and Verify Port Security](docs/labs/net-04-ls1.md)
- [NET-04-LS2 — Remote Access with SSH](docs/labs/net-04-ls2.md)
- [NET-05-LS1 — Converting Decimal, Binary, and Hex](docs/labs/net-05-ls1.md)
- [NET-05-LS2 — IPv4 and Initial Router Configuration](docs/labs/net-05-ls2.md)
- [NET-05-LS3 — Configure IPv6 Addressing](docs/labs/net-05-ls3.md)
- [NET-06-LS1 — Subnetting Practice](docs/labs/net-06-ls1.md)
- [NET-07-LS1 — Configuring IPv4 Static and Default Routes](docs/labs/net-07-ls1.md)
- [NET-08-LS1 — Configuring and Verifying RIPv2](docs/labs/net-08-ls1.md)
- [NET-08-LS2 — Configuring & Verifying OSPFv2](docs/labs/net-08-ls2.md)
- [NET-09-LS1 — Configuring VLANs, Trunks, and More](docs/labs/net-09-ls1.md)
- [NET-10-LS1 — Configure NTP and Syslog](docs/labs/net-10-ls1.md)
- [NET-11-LS1 — Implement Standard and Extended ACLs](docs/labs/net-11-ls1.md)
- [NET-12-L1 — Configure DHCPv4 on a Cisco Router](docs/labs/net-12-l1.md) *(brak pełnej instrukcji kursowej)*

## Final Project

[Projekt Cisco — 9 zadań](docs/projects/final-project.md): subnetting, VLAN, trunk, addressing, Router-on-a-Stick, port security, OSPF, ACL, hasła i SSH. Oryginalna konfiguracja oraz jawnie opisane korekty.

## Tools & Software

| Narzędzie | Zastosowanie |
|---|---|
| Cisco Packet Tracer | Symulacja routerów, switchy, PC, serwerów i połączeń; Realtime/Simulation, CLI, PKA/Pkt, Check Results. |
| Cisco IOS | CLI urządzeń sieciowych; konfiguracja switchingu, routingu, usług i kontroli dostępu. |
| Wireshark | Przechwytywanie i dekodowanie ramek, filtry, analiza TCP/DNS/ICMP/ARP. |
| Npcap | Sterownik capture dla Wireshark na Windows. |
| Windows 7/8/10 | Maszyny klienckie ćwiczeniowe; starsze wersje wyłącznie izolowany lab. |
| CMD / Command Prompt | ping, ipconfig, nslookup, tracert, netsh, route, arp, netstat. |
| Notepad | Zapisywanie parametrów i wyników. |
| VirtualBox | Uruchamianie VM Windows, NAT do kontrolowanego ruchu. |
| Edge / Firefox / Chrome / Safari | Przeglądarki do pracy z HTTP(S) i generowania ruchu w labie. |
| TFTP Server (Packet Tracer) | Backup konfiguracji i IOS, symulowana usługa UDP. |
| Syslog Server (Packet Tracer) | Centralny odbiór logów Cisco. |
| NTP Server (Packet Tracer) | Synchronizacja zegara IOS. |
| DNS / DHCP / Web / E-mail Server (Packet Tracer) | Symulowane usługi infrastruktury. |
| CloudShark | Przeglądanie przykładów zapisanych capture, w tym SSH. |
| HackCampus / Canvas | Kurs, instrukcje, pliki PKA, ćwiczenia i ocena. |
| NetAcad / Cisco account | Rejestracja i dostęp do oficjalnych instalatorów Packet Tracer. |
| Browserling IP-to-bin / bin-to-IP | Konwersja adresów IPv4 między zapisem dziesiętnym i binarnym. |
| 42.pl ipcalc / Calculator | Obliczenia podsieci i maski, kontrola wyników. |
| AdminSub MAC Address Finder | Wyszukiwanie identyfikatorów producenta MAC/OUI. |
| Submarine Cable Map | Mapa infrastruktury światłowodowej podmorskiej. |
| N2YO | Śledzenie satelitów. |
| Bestpartner Fresnel calculator | Obliczanie strefy Fresnela. |
| Snipboard | Udostępniony przykład tabeli standardów Wi-Fi. |
| pfSense | Pojawia się jako DNS resolver w przykładzie nslookup. |
| Linux ip / ifconfig | Konfiguracja i odczyt interfejsów na Linux. |
| ASUS ZenWiFi AX Hybrid XP4 | Przykład urządzeń domowej sieci mesh, nie wymaganie kursowe. |

## References

- [Tools & Software](docs/reference/tools.md)
- [Resources](docs/reference/resources.md)
- [Commands Reference](docs/reference/commands.md)
- [Original Commands](docs/reference/original-commands.md)
- [Protocols & Ports](docs/reference/protocols-ports.md)
- [Glossary](docs/reference/glossary.md)

## Resources — link library

Historyczne adresy i odnośniki z zajęć. Nie sprawdzono ich dostępności ani plików do pobrania. Linki do prywatnych archiwów kursowych oddzielono od publicznej wiki.

- <https://www.hackampus.com/book/480> — HackCampus — dostęp może wymagać konta kursowego
- <https://pl.wikipedia.org/wiki/ARPANET>
- <https://pl.wikipedia.org/wiki/Model_OSI>
- <https://pl.wikipedia.org/wiki/Model_TCP/IP>
- <https://www.dipol.com.pl/skretka_komputerowa_-_oznaczenia_standardy_pomiary_bib526.htm>
- <https://www.submarinecablemap.com/>
- <https://blog.programster.org/ethernet-cheatsheet>
- <https://www.electronics-notes.com/articles/connectivity/ethernet-ieee-802-3/cables-types-pinout-cat-5-5e-6.php>
- <https://www.boston.co.uk/blog/2019/05/01/network-cables-reference-guide.aspx>
- <https://www.universalnetworks.co.uk/faq/what-does-utp-s-utp-ftp-stp-and-sftp-mean/>
- <https://www.n2yo.com/>
- <https://www.netia.pl/pl/blog/ipv4-vs-ipv6-%E2%80%93-co-to-za-protokoly-i-jakie-sa-miedz>
- <http://kti.eti.pg.gda.pl/ktilab/ipv6-adr/ipv6-adresy.pdf>
- <https://www.soisk-me.pl/klasa-iv-sieci/klasy-adresow-ip>
- <https://i.ytimg.com/vi/D1avGPpSJHs/maxresdefault.jpg>
- <http://www.lomilowka.pl/upload/file/PiMLSK/klasyadres%C3%B3wIP.pdf>
- <https://www.itbridge.pl/baza-wiedzy/adresacja-ip-publiczne-i-prywatne-adresy-ipv4>
- <https://pl.wikipedia.org/wiki/Strefa_Fresnela>
- <https://www.bestpartner.pl/index.php?d=kfresnel>
- <https://pl.wikipedia.org/wiki/Internet_Control_Message_Protocol>
- <https://en.wikipedia.org/wiki/List_of_TCP_and_UDP_port_numbers>
- <https://snipboard.io/rvm902.jpg>
- <https://pl.wikipedia.org/wiki/EBCDIC>
- <https://pl.wikipedia.org/wiki/Frame_Relay>
- <https://www.guru99.com/types-of-ip-addresses.html>
- <https://pmr.ii.pw.edu.pl/~pmr/ws/>
- <https://www.wireshark.org/>
- <https://www.adminsub.net/mac-address-finder/eui>
- <https://access.redhat.com/sites/default/files/attachments/rh_ip_command_cheatsheet_1214_jcs_print.pdf>
- <https://www.asus.com/pl/networking-iot-servers/whole-home-mesh-wifi-system/zenwifi-wifi-systems/asus-zenwifi-ax-hybrid-xp4/>
- <https://sieci.infopl.info/>
- <https://miroslawzelent.pl/nauka/the-slight-edge-jeff-olson/>
- <https://www.komputronik.pl/informacje/co-to-jest-switch-czym-przelacznik-sieciowy-rozni-sie-od-routera/>
- <https://community.fs.com/blog/different-types-of-routers-in-networking.html>
- <https://www.spiceworks.com/tech/networking/articles/what-is-network-switch/>
- <https://sieci.infopl.info/index.php/urzadzenia/switch>
- <https://soisk.info/index.php/Typy_transmisji_danych:_unicast,_multicast,_broadcast>
- <https://www.guru99.com/collision-broadcast-domain.html>
- <https://www.vssmonitoring.com/types-of-ethernet-cables/>
- <https://www.unitek-products.com/blogs/products>
- <https://www.komputronik.pl/informacje/jaki-kabel-sieciowy-kabel-do-internetu/>
- <https://cablesupply.com/rj45-ethernet-wiring-color-guides/>
- <https://blog.laptopcontrol.pl/informatyka/kategorie-kabel-sieciowy-lan-skretka/>
- <https://pasja-informatyki.pl/sieci-komputerowe/topologie-sieci/>
- <https://pl.wikipedia.org/wiki/Regional_Internet_Registry>
- <https://pl.wikipedia.org/wiki/Maska_podsieci>
- <https://pasja-informatyki.pl/sieci-komputerowe/model-tcp-ip-iso-osi/>
- <https://www.soisk-me.pl/klasa-iv-sieci/model-iso-osi-i-tcp-ip>
- <http://oprogramowaniu.pl/czym-jest-enkapsulacja/>
- <https://wiki.wireshark.org/CaptureFilters>
- <https://www.wireshark.org/docs/wsug_html_chunked/>
- <https://bugs.wireshark.org/bugzilla/attachment.cgi?id=11612>
- <https://wiki.wireshark.org/SampleCaptures>
- <https://wiki.wireshark.org/uploads/__moin_import__/attachments/SampleCaptures/dhcp.pcap>
- <https://rioco.pl/komendy/komendy-ciscoios/>
- <https://wiki.wireshark.org/uploads/__moin_import__/attachments/SampleCaptures/dns-icmp.pcapng.gz>
- <https://ia601604.us.archive.org/20/items/cisco-packet-tracer-821-ubuntu-64bit/CiscoPacketTracer_821_Windows_64bit.exe> — Historyczny link instalatora Packet Tracer (nieoficjalny mirror; preferuj Cisco, nie zweryfikowano pliku)
- <https://www.hackampus.com/practices/book/480/chapter/2945> — HackCampus — dostęp może wymagać konta kursowego
- <https://www.cloudshark.org/captures/849d3c7f09d3>
- <https://www.cisco.com/c/en/us/support/docs/routers/7200-series-routers/12219-17.html>
- <https://www.browserling.com/tools/ip-to-bin>
- <https://www.browserling.com/tools/bin-to-ip>
- <https://42.pl/ipcalc/>
- <https://ipwithease.com/ospf-timers/>
- <https://www.ciscopress.com/articles/article.asp?p=2294214&seqNum=2>
- <https://pasja-informatyki.pl/sieci-komputerowe/>
- <https://id.cisco.com/signin/register>
- <https://www.netacad.com/courses/packet-tracer/introduction-packet-tracer>
- <http://www.cisco.com/techsupport>
- <http://www.cyber.com>
- <http://www.facebook.com>
- <http://www.cisco.com>
- <http://juice-shop.herokuapp.com/#/>
- <http://hack-yourself-first.com/>
- <http://www.bing.com>
- <http://www.google-analytics.com>
- <http://www.cyberpro.com> — Nazwa web servera używana w Packet Tracer — nie testować poza symulatorem

## Local documentation

Repozytorium działa bez budowania strony (GitHub Markdown). Opcjonalnie MkDocs:

```bash
python -m venv .venv
source .venv/bin/activate
pip install mkdocs
mkdocs serve
```

Na Windows użyj `.venv\Scripts\activate` w odpowiedniej powłoce. Zawartość ZIP rozpakuj w katalogu repozytorium, bez dodatkowego folderu nadrzędnego. Diagramy Mermaid renderuje GitHub; podstawowy MkDocs może wyświetlać je jako bloki kodu.
