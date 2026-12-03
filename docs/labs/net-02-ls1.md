# NET-02-LS1 — Network Examination with Wireshark

[Laboratoria](index.md) · [Teoria](../02-fundamentals/index.md)

**Środowisko:** własna sieć/VM lub Cisco Packet Tracer. **Czas kursowy:** 30–60 min. 


## Cel i wymagania
Przechwytywanie ruchu i analiza enkapsulacji, Windows 10 VM, NAT, przeglądarka, Internet, Wireshark 4.0.5 64-bit, Npcap 1.71 (wersje kursowe). Podstawy TCP/IP i filtrów.

## Task 1 — OSI & TCP/IP
1. Transport Layer koordynuje transfer między hostami, TCP i UDP.
2. DNS, HTTP, SSH: OSI Application L7.
3. Logiczne źródło/cel IP: OSI Network L3 / TCP/IP Internet (L2 w modelu czterowarstwowym, L3 w pięciowarstwowym).
4. Fizyczne źródło/cel: OSI Data Link L2 / TCP/IP Network Access L1.
5. UDP nie porządkuje ani nie odzyskuje datagramów, błędne datagramy są odrzucane.

## Task 2 — Wireshark Installation
1. Ustaw adapter VM na NAT.
2. Uruchom `Wireshark-win64-4.0.5.exe` (na nowym systemie pobierz aktualny podpisany instalator z oficjalnej strony).
3. UAC → Yes.
4. Welcome → Next.
5. License → Noted.
6. Wybierz komponenty → Next.
7. Additional Tasks → wybierz opcje skrótów i asocjacji → Next.
8. Wybierz folder instalacji → Next.
9. Zaznacz Install Npcap 1.71 → Next.
10. USB capture: pozostaw ustawienia → Install.
11. Npcap License → I Agree.
12. Opcje Npcap pozostaw niezaznaczone → Install.
13. Next → Finish dla Npcap, Wireshark kontynuuje instalację.
14. Next → Finish (bez Show News).

## Task 3 — Use Wireshark to Examine Live Network Traffic
### Part 1 — Dashboard
1. Wybierz aktywny adapter po wykresie.
2. Rozpoznaj toolbar/filtr, listę ramek, rozwijane nagłówki i bajty.

### Part 2 — Live network traffic
3. Start capture (płetwa).
4. Uruchom Edge lub Firefox.
5. Otwórz `http://juice-shop.herokuapp.com/#/`, zatrzymaj capture po załadowaniu. To historyczny adres labu; jeśli niedostępny, użyj własnego Juice Shop lub własnego HTTP.
6. Display filter `http`.
7. Wybierz HTTP GET lokalnego klienta.
8. Rozwiń nagłówki TCP, IPv4, Ethernet.
9. Zapisz porty, IP, MAC; porównaj odpowiedź (adresy źródłowe i docelowe zamienione). Przykładowe dane z ćwiczenia:

| Warstwa | Source | Destination |
|---|---|---|
| TCP | 49930 | 80 |
| IPv4 | 10.0.2.15 | 52.16.211.175 |
| Ethernet | 08:00:27:1c:ba:0c | 52:54:00:12:35:00 |

Port dynamiczny może być inny. MAC celu należy do next-hop w wirtualnej sieci NAT. Flagi SYN wskazują pierwszy segment handshake; sam HTTP GET zwykle występuje później, po handshake — nie utożsamiaj tych dwóch pakietów.

## Task 4 — Capture Network Traffic to a File and Analyze it
1. Start capture.
2. CMD → `ping 8.8.8.8`.
3. Otwórz `http://hack-yourself-first.com/` (historyczne źródło ruchu HTTP).
4. Stop.
5. File → Save As, Desktop, nazwa `capture1`.
6. Zamknij Wireshark.
7. Otwórz `capture1.pcap` (lub `.pcapng` zależnie od wybranego formatu).
8. Display filter `dns`. Jeżeli brak zapytania, `ipconfig /flushdns` i powtórz capture.
9. UDP, port źródłowy 61464, docelowy 53, przykładowy DNS 8.8.8.8; odczytaj własne dane z warstwy IP.
10. Filtr portu docelowego 53: `udp.dstport == 53` (dla TCP analogicznie `tcp.dstport == 53`).
11. Filtr `icmp`.
12. Przykładowo 4 Echo Request i 4 Echo Reply; ICMP nie ma portów transportowych, bo działa w warstwie sieci.
13. `ip.dst == 8.8.8.8`.

```bat
ping 8.8.8.8
ipconfig /flushdns
```

```text
http
dns
udp.dstport == 53
icmp
ip.dst == 8.8.8.8
```

## Weryfikacja
Zapisany capture, poprawne odczytanie trzech nagłówków, DNS query/response, ICMP request/reply i kierunkowy filtr IP. Wyniki w różnych sieciach różnią się.
