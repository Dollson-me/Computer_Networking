# NET-03-LS3 — Backing Up Config Files and Managing the IOS

[Laboratoria](index.md) · [Teoria](../03-switch-ios/index.md)

**Środowisko:** własna sieć/VM lub Cisco Packet Tracer. 


## Cel
Backup running-config, obraz IOS, aktualizacja IOS za pomocą TFTP. Packet Tracer, `NET-03-L3.pka`, S1, TFTP Server 192.168.1.3. Topologia ma wstępnie skonfigurowane adresy; nie nadpisuj bez potrzeby.

## Task 1 — Back Up Configuration Files
1. Z TFTP Server sprawdź ping do urządzeń.
2. S1 → CLI.
3. Utwórz Admin `p@nd@` i Technician `ku@l@` (zapis Technician wymaga potwierdzenia na oryginalnym ekranie; nie stosuj jako realnego hasła).
4. `line console 0` → `login local`.
5. `enable password c!sc0`.
6. `service password-encryption`.
7. Banner MOTD.
8. `no ip domain-lookup`.
9. `copy running-config startup-config` zapisuje konfigurację RAM jako konfigurację startową.
10. Wykonaj zapis lokalny.
11. TFTP Server → Services → TFTP → On.
12. `copy running-config tftp`, remote host 192.168.1.3, plik `S1-config-backup20.9`.
13. Sprawdź plik na liście serwera TFTP.

```text
username Admin password p@nd@
username Technician password ku@l@
line console 0
login local
exit
enable password c!sc0
service password-encryption
banner motd #Access to this device is for authorized personnel only!#
no ip domain-lookup
end
copy running-config startup-config
copy running-config tftp
```

## Task 2 — Back Up and Upgrade the Device IOS
### Part 1 — Backup
1. `show version` — obecny IOS.
2. `show flash` — nazwa obrazu i miejsce.
3. `copy flash tftp`; source `c2960-lanbase-mz.122-25.FX.bin`, remote host `192.168.1.3`, destination `S1-OSimage-backup`.
4. Sprawdź plik w Services → TFTP.

### Part 2 — Upgrade
5. Na serwerze odszukaj `c2960-lanbasek9-mz.150-2.SE4.bin`.
6. `show flash` — sprawdź wolne miejsce.
7. `copy tftp flash` → 192.168.1.3 → nazwa nowego pliku → Enter dla nazwy docelowej.
8. `show flash` potwierdza kopię.
9. `boot system flash: /c2960-lanbasek9-mz.150-2.SE4.bin` w global config (składnia ścieżki zależy od modelu; to wariant ćwiczeniowy).
10. `reload`, zapisz zmiany, potwierdź restart.
11. `show version` po restarcie i potwierdzenie nowej wersji; sprawdź zachowaną konfigurację.

```text
show version
show flash
copy flash tftp
copy tftp flash
show flash
configure terminal
boot system flash: /c2960-lanbasek9-mz.150-2.SE4.bin
end
reload
show version
```

Oczekiwany wynik: pliki backup na TFTP, nowy obraz w flash, urządzenie startuje z niego. W realnej sieci weryfikuj hash obrazu i zgodność modelu, zapewnij rollback i konsolę.
