# Short practices & examples

[Indeks](../index.md)

## Konwersja IPv4/IPv6
Użyj Browserling IP-to-bin / bin-to-IP oraz kalkulatora 42.pl jako kontroli, ale najpierw policz sam. Dla `192.168.23.61/28`: .48 network, .49–.62 hosty, .63 broadcast. [NET-06-LS1](../labs/net-06-ls1.md).

## Porównanie lokalnego ARP i routingu
W Windows `arp -a`, wykonaj ping do drugiego hosta własnego segmentu, ponownie `arp -a`, porównaj MAC. Dla adresu spoza podsieci obserwuj wpis bramy. Wireshark display `arp`, `icmp`, `dns`.

## Troubleshooting routerów z zajęć

`do show ip interface brief` / `show ip interface brief`: R1 Gi0/0 192.168.0.1 up/up, Gi0/1 10.0.0.1 up/up, Gi0/0/0 7.7.7.1 up/up, VLAN1 unassigned administratively down/down. Nie traktuj nieużywanego SVI jako awarii routingu. Jeżeli usunięto konfigurację portu, odtwórz przypisanie IP i `no shutdown` z właściwego labu. S1 SVI 192.168.0.4/24, S2 10.0.0.4/24, S2 gateway 10.0.0.1.

## SSH i packet analysis
CloudShark zawiera zapis ruchu SSH; porównaj widoczne metadane połączenia i zaszyfrowany payload z jawnym HTTP. Link w [Resources](../reference/resources.md). W Wireshark `Edit → Preferences → Packet Diagram` i `Follow TCP Stream`.

## Dodatkowa wiedza — plan IPAM i segmentation
Zapisuj subnet, VLAN, gateway, statyczne rezerwacje i pule DHCP. Izoluj admin, gości, użytkowników i serwery przez VLAN i ACL, utrzymuj logi i czas NTP. Weryfikuj nie tylko łączność, ale również brak łączności tam, gdzie polityka zabrania.
