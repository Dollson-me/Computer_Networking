# 02 — Network Fundamentals

[Indeks](../index.md) · [Laboratoria](../labs/index.md)


## Client–Server i modele komunikacji

Klient inicjuje żądanie, serwer odbiera je i udostępnia zasób lub wykonuje operację. Podział zadań i obciążeń pozwala obsłużyć wielu klientów przez wspólną usługę. Przykłady: WWW, FTP, SMTP, Samba, DNS. Alternatywą dystrybucji informacji są transmisje broadcast i multicast. Modele warstwowe opisują granice odpowiedzialności, zapewniają interoperacyjność i pozwalają izolować błędy.

| OSI | Odpowiedzialność | Przykłady | TCP/IP (4 warstwy) |
|---|---|---|---|
| 7 Application | Usługi sieciowe aplikacji | DNS, DHCP, SSH, HTTP(S), FTP, SMTP, POP3, SNMP | Application |
| 6 Presentation | Reprezentacja, kodowanie, kompresja, szyfrowanie | ASCII, EBCDIC, JPEG, GIF, TIFF, PICT, MPEG, MIDI, TLS | Application |
| 5 Session | Sesja, punkty kontrolne, odtwarzanie | RPC, NetBIOS, NFS, SQL (przykłady dydaktyczne) | Application |
| 4 Transport | Segmentacja, porty, kontrola przepływu i niezawodności zależnie od protokołu | TCP, UDP, SCTP, RTP (przykład uproszczony) | Transport |
| 3 Network | Adresacja logiczna, routing i datagramy | IPv4, IPv6, ICMP, IPX | Internet |
| 2 Data Link | Ramki, adresacja lokalna, wykrywanie błędów; MAC i LLC | Ethernet, PPP, FDDI, ATM, HDLC, Frame Relay, IEEE 802.2/802.5 | Network Access |
| 1 Physical | Bity jako sygnały, medium, złącza | Ethernet PHY, Wi-Fi PHY, B8ZS, V.35, V.24, RJ45 | Network Access |

OSI jest modelem odniesienia ISO; TCP/IP opisuje praktyczny stos Internetu, rozwijany przez DARPA. Spotyka się model pięciowarstwowy z osobną warstwą fizyczną. Warstwy nie są ścisłą klasyfikacją wszystkich technologii, np. TLS i RTP nie muszą dokładnie odpowiadać pojedynczej warstwie OSI. TCP jest stanowy, mimo że IP jest bezpołączeniowy. Mnemoniki OSI: Please Do Not Throw Sausage Pizza Away; Please Do Not Touch Steve’s Pet Alligator; All People Seem To Need Data Processing (od L7 do L1).

## Encapsulation / Decapsulation

Dane aplikacji otrzymują nagłówek transportowy (segment TCP lub datagram UDP), następnie nagłówek IP (packet), dalej nagłówek i trailer L2 (frame) i są transmitowane jako bity. Odbiorca usuwa kolejne nagłówki. MTU ogranicza rozmiar pakietu transportowanego w ramce; FCS wykrywa błędy ramki, nie zapewnia kryptograficznej integralności. Router usuwa nagłówek L2 i tworzy nowy dla kolejnego łącza, zmniejsza TTL/Hop Limit i wybiera next-hop. Adresy IP zwykle pozostają te same (wyjątki np. NAT), adresy MAC zmieniają się na granicach routingu.

```mermaid
flowchart LR
 A[Application data] --> T[TCP/UDP + data] --> I[IP + transport] --> E[Ethernet + IP + FCS] --> B[Bits]
```

## TCP, UDP, flags i handshake

TCP (Transmission Control Protocol) jest connection-oriented i zapewnia aplikacji uporządkowany strumień bajtów, potwierdzenia, retransmisje, kontrolę przepływu i przeciążenia. UDP (User Datagram Protocol) wysyła niezależne datagramy, nie zestawia połączenia, nie retransmituje, nie porządkuje datagramów, ma mały narzut; używany m.in. do DNS, transmisji audio/wideo i usług czasu. Oba mają checksum (dla UDP/IPv4 dopuszczalne zero; zwykle obowiązkowy dla IPv6). Błędne datagramy są odrzucane. TCP nie gwarantuje dostawy mimo trwałej awarii; informuje aplikację o błędzie. Historyczne RFC 793 (TCP) i RFC 768 (UDP).

| Flaga TCP | Funkcja |
|---|---|
| SYN | Synchronizacja numerów sekwencyjnych przy ustanawianiu połączenia |
| ACK | Pole potwierdzenia jest ważne |
| RST | Reset połączenia |
| FIN | Nadawca kończy wysyłanie |
| PSH | Żądanie szybkiego przekazania danych odbiorcy |
| URG | Pole urgent pointer jest ważne |

Trzy etapy: klient wysyła SYN SEQ=100, serwer SYN+ACK SEQ=300 ACK=101, klient ACK SEQ=101 ACK=301. SYN zużywa jeden numer sekwencyjny. Zamknięcie: FIN → ACK → FIN → ACK, przy czym ACK i FIN mogą być połączone w jednej odpowiedzi. Każdy kierunek zamyka się niezależnie.

```mermaid
sequenceDiagram
 participant C as Client
 participant S as Server
 C->>S: SYN seq=100
 S->>C: SYN ACK seq=300 ack=101
 C->>S: ACK seq=101 ack=301
 C->>S: FIN
 S->>C: ACK
 S->>C: FIN
 C->>S: ACK
```

## Logical ports

Port to 16-bitowy identyfikator końca komunikacji transportowej, oddzielny dla TCP i UDP: 0–65535. Well-known 0–1023, registered 1024–49151, dynamic/private 49152–65535 (zakres rzeczywistych portów efemerycznych zależy od OS). Serwer nasłuchuje na porcie usługi, klient zwykle wybiera efemeryczny port źródłowy. Połączenie TCP identyfikuje zestaw adresów i portów obu stron. ICMP nie ma portów. [Tabela protokołów](../reference/protocols-ports.md).

```bat
netstat -ab
```

`-a` wyświetla połączenia i porty nasłuchujące; `-b` programy uczestniczące w połączeniach (może wymagać uprawnień).

## Wireshark

Wireshark jest analizatorem protokołów, dekoduje zarejestrowane ramki. Npcap umożliwia przechwytywanie na Windows. Wybierz aktywny interfejs po wykresie aktywności, uruchom capture ikoną płetwy, zatrzymaj czerwonym kwadratem. Packet List wyświetla czas, źródło, cel, protokół, długość i Info; Packet Details rozwija nagłówki; Packet Bytes pokazuje hex i ASCII. Edit → Preferences → Packet Diagram umożliwia wizualizację nagłówka w wersjach mających tę funkcję. File → Save As zapisuje PCAP/PCAPNG; File → Open wczytuje. Follow TCP Stream rekonstruuje dane strumienia; TLS bez kluczy sesji pozostaje zaszyfrowany. Kolory pomagają odróżniać protokoły.

| Display filter | Znaczenie |
|---|---|
| `http` | Rozpoznane HTTP |
| `dns` | Pakiety DNS |
| `icmp` | ICMPv4 |
| `arp` | ARP |
| `tcp` / `udp` | Protokoły transportowe |
| `tcp.port == 80` | Źródło lub cel TCP/80 |
| `udp.dstport == 53` | Docelowy UDP/53 |
| `ip.dst == 8.8.8.8` | Pakiety do adresu |
| `ip.addr == 8.8.8.8` | Źródło lub cel |
| `tcp.flags.syn == 1 && tcp.flags.ack == 0` | Pierwszy SYN (dodatkowy przykład) |

Capture filter ogranicza zapisywany ruch już podczas przechwytywania (BPF np. `host 8.8.8.8`, `port 53`). Display filter działa na istniejącym capture. Analizuj wyłącznie ruch własnego/autoryzowanego labu. Przy braku DNS można opróżnić lokalny cache: `ipconfig /flushdns`. Nie każde zapytanie DNS jest jawne (np. DoH).

## ARP

Address Resolution Protocol rozwiązuje IPv4 next-hop do MAC w lokalnym segmencie. Jeśli cel jest w tej samej podsieci, host pyta o jego MAC; dla odległej sieci pyta o MAC bramy. ARP Request jest broadcast (`ff:ff:ff:ff:ff:ff`), odpowiedź zwykle unicast, a wynik trafia do cache. Gratuitous ARP informuje o własnym adresie. ARP nie uwierzytelnia odpowiedzi; nie należy ufać samemu MAC jako tożsamości. IPv6 używa Neighbor Discovery, nie ARP.

```bat
arp -a
arp -d
```

Pierwsze polecenie wyświetla cache; drugie usuwa wskazane wpisy (składnia i wymagania zależą od Windows; `arp -d *` usuwa wszystkie, dodatkowe doprecyzowanie). Static ARP: `arp -s <IPv4> <MAC>` (wymaga uprawnień).

## Powiązane laboratoria

- [NET-02-LS1 — Network Examination with Wireshark](../labs/net-02-ls1.md)
