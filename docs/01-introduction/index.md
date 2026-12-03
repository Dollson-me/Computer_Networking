# 01 — Introduction to Networks

[Indeks](../index.md) · [Laboratoria](../labs/index.md)


## Sieć, historia i podział

Sieć komputerowa jest zbiorem co najmniej dwóch urządzeń komunikujących się za pomocą uzgodnionych protokołów. Pozwala wymieniać informacje i współdzielić usługi, pamięć masową oraz łącza. ARPANET, rozwijany od lat 60. XX wieku, był jednym z poprzedników Internetu. Łącza podmorskie pozwalają przenosić ruch między kontynentami na tysiące kilometrów.

| Typ | Znaczenie i zastosowanie |
|---|---|
| LAN | Local Area Network — dom, biuro, lokalny obszar administracyjny; przewodowy lub bezprzewodowy. |
| WAN | Wide Area Network — połączenie odległych LAN, często przez sieci operatorów. |
| MAN | Metropolitan Area Network — obszar miasta, np. infrastruktura miejska. |
| SAN | Storage Area Network — wydzielona infrastruktura dostępu do pamięci masowej o dużej przepustowości, np. data center. |
| WLAN | Wireless LAN — lokalna sieć radiowa. |
| WPAN | Wireless Personal Area Network — osobista sieć bezprzewodowa, np. Bluetooth. |

## Urządzenia i medium

Endpoint jest źródłem lub odbiorcą danych (PC, laptop, telefon, IoT, serwer). NIC (Network Interface Controller/Card, network adapter, LAN adapter, physical network interface) łączy urządzenie z medium. Medium przenosi sygnał elektryczny, optyczny lub radiowy. Urządzenie pośrednie przekazuje ruch.

| Urządzenie | Funkcja |
|---|---|
| Hub | Regeneruje sygnał na pozostałe porty; warstwa 1, wspólna domena kolizji. |
| Switch L2 | Uczy się adresów MAC źródeł i przekazuje ramki na właściwy port; nieznany unicast rozsyła w VLAN. |
| Switch L3 | Łączy switching z routingiem między sieciami, jeżeli skonfigurowano funkcje L3. |
| Router | Wybiera trasę na podstawie docelowego IP i tablicy routingu, łączy różne sieci. |
| AP | Access Point — umożliwia urządzeniom radiowym dostęp do LAN. |
| Firewall | Egzekwuje reguły dopuszczenia i blokowania ruchu w określonym kierunku. |
| WLC | Wireless LAN Controller — centralne zarządzanie wieloma AP. |
| Home router | Łączy zwykle router, switch, AP, firewall, NAT i DHCP. |

Collision domain to obszar, w którym jednoczesne nadawanie może wywołać kolizję. Hub nie rozdziela domen kolizji, switch oddziela porty; w full-duplex kolizje nie występują. Broadcast domain obejmuje urządzenia otrzymujące ramkę broadcast w danym segmencie L2. Router rozdziela domeny broadcast; VLAN również tworzy osobną domenę. ARP i początkowe komunikaty DHCP korzystają z broadcast. Unicast: jeden odbiorca; multicast: grupa; broadcast: wszyscy w domenie.

Half-duplex (HDX) oznacza naprzemienne nadawanie i odbieranie (walkie-talkie); full-duplex (FDX) jednoczesne nadawanie i odbieranie (rozmowa telefoniczna). Duplex mismatch obniża wydajność i powoduje błędy. Retransmisje w dużej domenie kolizji zmniejszają użyteczną przepustowość.

## Media, okablowanie i złącza

Ethernet po miedzi używa zwykle skrętki i złącza 8P8C określanego jako RJ-45. Skręcenie czterech par ogranicza przesłuchy. UTP nie ma ekranu, STP ma dodatkowe ekranowanie ograniczające EMI (electromagnetic interference) i RFI (radio frequency interference). Sygnał elektryczny ulega osłabieniu wraz z odległością. Parametry ćwiczeniowe:

| Kategoria | Przepustowość i odległość |
|---|---|
| CAT-5 | 100 Mb/s, 100 m |
| CAT-5e | 1 Gb/s, 100 m |
| CAT-6 | 1 Gb/s, 100 m; 10 Gb/s do około 55 m |
| CAT-6a | 10 Gb/s, 100 m |
| CAT-7 | 10 Gb/s, 100 m |

**Doprecyzowanie techniczne:** deklaracja 100 Gb/s na CAT-7 do 50 m nie jest standardowym trybem Ethernet po skrętce CAT-7. Parametry zależą od standardu PHY i toru transmisyjnego. Światłowód przenosi światło, jest odporny na EMI/RFI, pozwala na większe zasięgi i prędkości, ale wymaga właściwych transceiverów i ostrożności przy zginaniu. Porównanie szkoleniowe: miedź 10 Mb/s–10 Gb/s do 100 m, światłowód 10 Mb/s–100 Gb/s do 100 km, Wi-Fi 54 Mb/s–14 Gb/s (wartości orientacyjne, nie gwarantowane).

| Pin | T568A | T568B |
|---|---|---|
| 1 | biało-zielony | biało-pomarańczowy |
| 2 | zielony | pomarańczowy |
| 3 | biało-pomarańczowy | biało-zielony |
| 4 | niebieski | niebieski |
| 5 | biało-niebieski | biało-niebieski |
| 6 | pomarańczowy | zielony |
| 7 | biało-brązowy | biało-brązowy |
| 8 | brązowy | brązowy |

Straight-through: identyczne zakończenia, tradycyjnie host–switch. Crossover: T568A–T568B, skrzyżowane pary pinów 1/2 i 3/6, tradycyjnie podobne urządzenia. Rollover: odwrócona kolejność pinów, kabel konsolowy. Auto-MDI/MDIX w nowoczesnych portach usuwa konieczność ręcznego doboru crossover.

## Topologie i architektura

Point-to-point łączy dwa węzły; awaria łącza zrywa komunikację. Star opiera się na centralnym urządzeniu; łatwa rozbudowa, ale awaria centrum jest krytyczna. Mesh daje alternatywne ścieżki kosztem większej liczby łączy i złożoności; pełna siatka n węzłów ma n(n−1)/2 połączeń. Hybrid łączy różne topologie. Topologia logiczna opisuje sposób przepływu ruchu, fizyczna — rzeczywiste połączenia i urządzenia.

Architektura 3-tier rozdziela Access (podłączenie endpointów), Distribution (agregacja, granice polityk, routing) i Core (szybki szkielet do innych segmentów i usług). Collapsed core łączy Core i Distribution w mniejszych sieciach. Redundancja łączy i urządzeń podnosi odporność, zarządzanie warstwowe upraszcza rozbudowę.

```mermaid
flowchart TD
  C1[Core 1] --- C2[Core 2]
  C1 --- D1[Distribution 1]
  C2 --- D2[Distribution 2]
  C1 --- D2
  C2 --- D1
  D1 --- A1[Access 1]
  D2 --- A2[Access 2]
  A1 --- PC[Endpoints]
  A2 --- PC2[Endpoints]
```

## Adres fizyczny i logiczny

MAC (Media Access Control) w Ethernet to 48 bitów, sześć oktetów hex, np. `00:0d:83:b1:c0:8e`, `91-8D-89-2D-D5-A6`, w IOS `000d.83b1.c08e`. Tradycyjny globalnie przydzielony adres zawiera OUI producenta i część identyfikującą interfejs. Adresy lokalnie administrowane i losowe nie muszą wskazywać producenta; MAC może zostać zmieniony programowo. Adres IP identyfikuje interfejs logicznie i zawiera informację o prefiksie sieci. Interfejs może mieć kilka adresów IP.

IPv4 to 32 bity w czterech oktetach 0–255 (2^32 adresów); IPv6 to 128 bitów, osiem hextetów (2^128). Maska oddziela część sieci i hosta. Klasy historyczne A /8, B /16, C /24, D multicast, E zarezerwowane; dziś routing używa CIDR. Szczegóły: [Subnetting](../06-subnetting/index.md).

## Protokoły i diagnostyka

Protokół to zestaw uzgodnionych zasad formatowania danych i zachowania uczestników. IP dostarcza datagramy best effort, DNS rozwiązuje nazwy i inne typy rekordów, DHCP przydziela konfigurację, HTTP przesyła zasoby web, HTTPS chroni HTTP przez TLS. ICMP przenosi komunikaty diagnostyczne i błędy. ARP mapuje lokalny next-hop IPv4 na MAC.

```bat
ping 8.8.8.8
ipconfig
ipconfig /all
ipconfig /release
ipconfig /renew
nslookup www.cyber.com
nslookup 199.244.49.102
nslookup -q=TXT hackampus.com
tracert 8.8.8.8
netsh interface ip set address "Ethernet" static 192.168.10.5 255.255.255.0 192.168.10.1
netsh interface ip show config
```

Ping mierzy dostępność ICMP Echo i RTT, nie przepustowość. Tracert zwiększa TTL i korzysta z odpowiedzi ICMP Time Exceeded; brak odpowiedzi hopu nie oznacza automatycznie awarii. Nslookup odpytuje DNS, nie plik hosts. Netsh konfiguruje interfejsy, DNS, bramę i inne parametry; zmiana interfejsu używanego do zdalnego dostępu może rozłączyć sesję. Linux: `ifconfig` (starsze net-tools), `ip addr`, `ip route` (iproute2; dodatkowe odpowiedniki).

## Wireless Technologies

WLAN używa radiowego medium współdzielonego, zwykle z półdupleksową pracą na kanale. AP łączy klientów z przewodową infrastrukturą, wireless NIC może być wbudowany lub zewnętrzny. Zasięg zależy od mocy, częstotliwości, przeszkód i zakłóceń (np. kuchenki mikrofalowe, inne urządzenia radiowe); większa liczba aktywnych klientów konkuruje o czas antenowy. Strefa Fresnela zależy od długości łącza i częstotliwości, a drzewa i przeszkody tłumią sygnał. WiMAX (IEEE 802.16) służy do szerokiego zasięgu; Bluetooth służy m.in. parowaniu urządzeń WPAN (do ok. 100 m zależnie od klasy). Wi-Fi (IEEE 802.11) — nazwa handlowa, nie formalny skrót Wireless Fidelity.

| Standard | Przykładowa maks. szybkość PHY | Pasmo |
|---|---|---|
| 802.11a | 54 Mb/s | 5 GHz |
| 802.11b | 11 Mb/s | 2,4 GHz |
| 802.11g | 54 Mb/s | 2,4 GHz |
| 802.11n | 600 Mb/s | 2,4/5 GHz |
| 802.11ac | 1,3 Gb/s w przykładowej konfiguracji | 5 GHz |
| 802.11ax | zależy od liczby strumieni i szerokości kanału; do ok. 9,6 Gb/s | 2,4/5 GHz, Wi-Fi 6E także 6 GHz |

Filtrowanie MAC jest słabym mechanizmem kontroli, ponieważ adres MAC nie jest dowodem tożsamości. Dodatkowe zalecenie: WPA2/WPA3, silne uwierzytelnianie, segmentacja gości, aktualizacje AP. Nie należy traktować historycznych zestawień prędkości jako gwarantowanych wyników.

Ciekawostki: [mapa światłowodów podmorskich](https://www.submarinecablemap.com), [śledzenie satelitów](https://www.n2yo.com), [biblioteka odnośników](../reference/resources.md).

## Powiązane laboratoria

- [NET-01-LS1 — Local Network Configuration](../labs/net-01-ls1.md)
