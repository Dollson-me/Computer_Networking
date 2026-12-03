# NET-03-LS2 — Initial Cisco Device Configuration

[Laboratoria](index.md) · [Teoria](../03-switch-ios/index.md)

**Środowisko:** własna sieć/VM lub Cisco Packet Tracer. 


## Cel i środowisko
Dostęp do konsoli, IOS modes, początkowa konfiguracja i zabezpieczenie switcha, test lokalnej łączności. Packet Tracer, `NET-03-L2.pka` (niezałączony).

## Task 1 — Access the Device
1. Connections → Console cable.
2. Połącz RS-232 na Admin PC z Console na switchu.
3. Admin PC → Desktop → Terminal; pozostaw ustawienia portu szeregowego (typowo 9600 bps, 8 data bits, no parity, 1 stop bit, no flow control).
4. Po rozruchu naciśnij Enter.
5. Rozpoznaj prompt User EXEC `Switch>`; konsola nie wymaga IP; konfiguracja urządzenia obejmuje nazwę, użytkowników, hasła i inne parametry.

## Task 2 — IOS Navigation
1. Wpisz `?` i obejrzyj dostępne polecenia.
2. `show ?` — pomoc podpoleceń.
3. `enable` — przejdź do privileged EXEC.
4. Ustaw zegar, używając `?` na kolejnych pozycjach; sprawdź czas.
5. Wpisz `conf`, TAB, dokończ `configure terminal`.

```text
?
show ?
enable
clock set ?
clock set 19:41:00 ?
clock set 19:41:00 14 september ?
clock set 19:41:00 14 september 2019
show clock
configure terminal
```

## Task 3 — Initial and Security Settings
1. Hostname `S1-Floor1`.
2. Konto Admin, hasło szkoleniowe `p@nd@`.
3. Enable password `c!sc0`.
4. Banner MOTD informujący o dostępie wyłącznie upoważnionych osób.
5. Konsola: `line console 0`, `login local`.
6. Wróć do privileged EXEC.
7. `show running-config`, odczytaj ustawienia.
8. Pytania: `login` sprawdza hasło linii, `login local` konto i hasło; running-config jest w RAM, startup-config w NVRAM; przed włączeniem szyfrowania hasła są jawne.
9. Włącz `service password-encryption`.
10. `end`, `show running-config`; odczytaj wpisy type 7.
11. `copy running-config startup-config` (Enter przy pytaniu o nazwę).
12. `show startup-config`, sprawdź zapis.

```text
hostname S1-Floor1
username Admin password p@nd@
enable password c!sc0
banner motd #Access to this device is for authorized personnel only!#
line console 0
login local
exit
end
show running-config
configure terminal
service password-encryption
end
show running-config
copy running-config startup-config
show startup-config
```

13. User1 → Desktop → IP Configuration.
14. Ustaw User1 10.0.0.1/24.
15. User2 10.0.0.2/24.
16. Polecenie konfiguracji hosta: `ipconfig`.
17. User1 → Desktop → Command Prompt.
18. `ping 10.0.0.2` (oczekiwane odpowiedzi).
19. `show interfaces FastEthernet 0/1`, rozpoznaj duplex, bandwidth, stan i liczniki.
20. `show mac-address-table` — powiąż MAC z portami.
21. Przepustowość mierzy się w bitach na sekundę (b/s).
22. Odczytaj MAC PC na Fa0/2 z tablicy własnej topologii; nie zgaduj wartości.

## Task 4 — Alternative Lab Opening
Packet Tracer → File → Open → wybierz aktywność `.pka`, sprawdź Activity/Assessment Items.
