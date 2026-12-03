# Lab environment — przygotowanie środowiska

[Indeks](../index.md)

**Dodatkowy poradnik**, nie zastępuje instrukcji instalacyjnych ani plików `.pka`.

1. Zainstaluj oficjalny Cisco Packet Tracer zgodny z systemem hosta. Utwórz własną topologię `.pkt` lub otwórz dostarczoną aktywność `.pka` przez File → Open. Nie zmieniaj Answer Network; kryteria sprawdzaj w Check Results → Assessment Items.
2. Windows VM do Wireshark/CMD: pobierz legalny obraz, utwórz VM, włącz NAT tylko gdy potrzebny jest dostęp do zewnętrznych zasobów. Dla ćwiczeń izolowanych użyj Internal Network lub host-only bez mostkowania. W VMware Workstation odpowiednik to LAN Segment, ewentualnie host-only przy świadomej konfiguracji.
3. Przed zmianą interfejsu zrób snapshot i zapis konfiguracji. Na komputerze wykorzystywanym zdalnie nie wyłączaj aktywnej karty.
4. Capture: tylko własny ruch lub autoryzowany lab; w symulatorze używaj adresów dokumentacyjnych lub kursowych, bez realnego ruchu do cudzych adresów.
5. Każde ćwiczenie kończ zapisaniem konfiguracji, testem pozytywnym i negatywnym oraz dokumentacją (wyniki `show`, adresacja, zrzuty, przyczyna ewentualnego błędu).

## Kolejność ćwiczeń

Po teorii wykonaj laby NET-01–NET-12 w kolejności programu. Zadanie domowe: Chapter 3 Task 3 — samodzielnie przećwicz backup i zarządzanie IOS; zapisz problemy i screeny. Powtarzaj materiał, ponownie wykonuj laby, czytaj uzupełnienia, notuj niezrozumiałe zagadnienia. [Laboratoria](../labs/index.md).
