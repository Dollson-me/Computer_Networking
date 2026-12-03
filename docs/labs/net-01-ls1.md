# NET-01-LS1 — Local Network Configuration

[Laboratoria](index.md) · [Teoria](../01-introduction/index.md)

**Środowisko:** własna sieć/VM lub Cisco Packet Tracer. **Czas kursowy:** 15–30 min. 


## Cel i wymagania
Konfiguracja i dokumentowanie sieci lokalnej z CMD. Windows 7/8/10 (w ćwiczeniu Windows 10 VM), dostęp do Internetu, podstawy CMD i `nslookup`.

## Task 1 — Windows 10 Virtual Machine Installation
Jeżeli nie ma maszyny Windows 10, utwórz ją. Osobna instrukcja Windows 10 Installation Guide nie jest częścią tego zestawu; [dodatkowy poradnik VM](../examples/lab-environment.md) nie jest oryginalnym rozwiązaniem tego kroku.

## Task 2 — Local Network Configuration
1. Win+R → `CMD` → Enter.
2. `ipconfig`: zapisz IPv4, maskę, bramę. Przykład Wi-Fi: 10.21.0.139, 255.255.255.0, 10.21.0.100.
3. Ile kart sieciowych? Wynik zależy od hosta; narzędzie pokazuje wszystkie interfejsy, np. Wi-Fi, Ethernet, Bluetooth (może być disconnected).
4. Zapisz dane w Notepad/notatniku.
5. Wyświetl rozszerzone dane, w tym Physical Address, DHCP Enabled i DNS Servers: `ipconfig /all`. Przykładowy DNS: 8.8.8.8 i 1.1.1.1.
6. Pomoc: `ipconfig /?`.
7. MAC: `ipconfig /all`.
8. Wyczyść ekran: `cls`.

```bat
ipconfig
ipconfig /all
ipconfig /?
cls
```

## Task 3 — Test Connectivity
1. Ping innego hosta we własnej LAN (np. 10.21.0.3) lub bramy.
2. Zapisz sent/received/lost i min/max/avg RTT.
3. Tracert do tego samego hosta.
4. Hop to etap na ścieżce; zwykle router, a ostatni wpis to cel.
5. Zapisz liczbę hopów.
6. Ping zewnętrznego celu, np. 8.8.8.8 lub www.facebook.com.
7. Zapisz statystyki.
8. Tracert do tego samego celu.
9. Policz hopy.
10. Porównaj: LAN nie wymaga routera między hostami tej samej podsieci, zewnętrzna trasa przechodzi przez wiele routerów i może mieć większe RTT.

```bat
ping 10.21.0.3
tracert 10.21.0.3
ping 8.8.8.8
tracert 8.8.8.8
```

| Przykładowy cel | Sent/received/lost | Min/max/avg | Hops |
|---|---|---|---:|
| 10.21.0.3 | 4/4/0 | 4/31/12 ms | 1 |
| 8.8.8.8 | 4/4/0 | 57/60/58 ms | 8 |

## Task 4 — Domain Names and IPs
1. `nslookup` w trybie interaktywnym; zapisz domyślny serwer DNS (przykładowo dns.google 8.8.8.8).
2. Wpisz `www.cisco.com`; zapisz zwrócony adres i aliasy. DNS może dziś zwrócić inne wartości niż podczas ćwiczenia.
3. Wpisz `185.60.216.35`; historyczny PTR wskazywał nazwę w domenie facebook.com.
4. Ctrl+C lub `exit`, zamknij CMD.

```bat
nslookup
www.cisco.com
185.60.216.35
exit
```

## Task 5 — Domain CLI vs GUI
1. Uruchom CMD jako administrator, wyłącznie w lokalnej VM (zmiana adresu może zerwać zdalną sesję).
2. `netsh interface ip show config` — odczytaj nazwę interfejsu.
3. Ustaw statyczne IPv4. W wymaganiach jest `192.168.0.5/24`, brama `192.168.0.1`; w oryginalnej komendzie występuje **192.168.10.5**.

```bat
netsh interface ip set address "Ethernet" static 192.168.10.5 255.255.255.0 192.168.0.1
```

**Korekta zgodna z wymaganiami (dodatkowa):** `netsh interface ip set address "Ethernet" static 192.168.0.5 255.255.255.0 192.168.0.1`. Brama i host muszą być w tej samej podsieci w tej topologii.

4. Sprawdź konfigurację tym samym show.
5. Jaki protokół przydziela adresy dynamicznie? DHCP.
6. Wróć do DHCP.
7. Wyłącz interfejs.
8. Włącz interfejs.
9. Ping 8.8.8.8.

```bat
netsh interface ip show config
netsh interface ip set address "Ethernet" dhcp
netsh interface set interface "Ethernet" admin=DISABLED
netsh interface set interface "Ethernet" admin=ENABLE
Ping 8.8.8.8
```

Nazwę Ethernet zastąp rzeczywistą. Kanoniczne słowo dla aktywacji to `admin=ENABLED` (oryginalne `ENABLE` zachowano). Zweryfikuj, że DHCP działa, interfejs jest aktywny i nie pozostawiono nieprawidłowej bramy.
