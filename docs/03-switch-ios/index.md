# 03 — Switch & IOS Fundamentals

[Indeks](../index.md) · [Laboratoria](../labs/index.md)


## Switching i budowa urządzenia

Switch Ethernet utrzymuje MAC address table (CAM), zawierającą VLAN, MAC, typ wpisu i port. Uczy się źródłowych adresów z ramek. Znany unicast trafia do odpowiedniego portu, unknown unicast i broadcast są floodowane w obrębie VLAN poza portem wejściowym. Wpisy dynamiczne wygasają. Switch może obsługiwać przekazywanie store-and-forward (cała ramka i sprawdzenie FCS) lub cut-through (przekazywanie po odczytaniu celu, krótsze opóźnienie kosztem możliwości propagowania błędnych ramek).

Cisco IOS (Internetwork Operating System) zarządza przełącznikami i routerami. CPU wykonuje procesy, RAM przechowuje running-config, tablice i bieżące dane, NVRAM przechowuje startup-config, flash obraz IOS i inne pliki, ROM kod startowy. Start: POST, bootstrap, odczyt ustawień bootowania, załadowanie obrazu, wczytanie startup-config. Jeżeli nie ma konfiguracji, możliwy jest initial configuration dialog. Konsola szeregowa daje dostęp lokalny bez adresu IP; GUI Packet Tracer pozwala symulować ten proces.

## IOS modes

| Prompt | Tryb | Dostęp |
|---|---|---|
| `Switch>` | User EXEC | ograniczone polecenia diagnostyczne |
| `Switch#` | Privileged EXEC | `enable`, pełne polecenia show/copy/debug |
| `Switch(config)#` | Global configuration | `configure terminal` |
| `Switch(config-if)#` | Interface configuration | `interface fastEthernet 0/1` |
| `Switch(config-line)#` | Line configuration | `line console 0` lub `line vty 0 15` |
| `Switch(config-router)#` | Routing process | `router rip`, `router ospf 1` |

`?` pomoc kontekstowa, `show ?` podpolecenia, TAB uzupełnia jednoznaczne słowo, `exit` poziom w górę, `end` lub Ctrl+Z powrót do privileged, `do` uruchamia polecenia EXEC z trybu konfiguracji. Ctrl+R odświeża linię, `logging synchronous` ogranicza mieszanie logów z wpisywanym poleceniem na linii konsoli. `conf t`, `en`, `wr` to skróty. `show running-config` pokazuje RAM, `show startup-config` zapis trwały.

## Initial configuration i zabezpieczenie konsoli

Przykład szkoleniowy (hasła demonstracyjne, nie używać poza labem):

```text
configure terminal
hostname S1-Floor1
username Admin password p@nd@
enable password c!sc0
banner motd #Access to this device is for authorized personnel only!#
line console 0
login local
logging synchronous
exit
service password-encryption
no ip domain-lookup
end
show running-config
copy running-config startup-config
show startup-config
show interfaces FastEthernet 0/1
show mac-address-table
```

`login local` wymaga konta lokalnego. `enable password` ustawia hasło privileged EXEC; w produkcji preferować `enable secret` i `username ... secret`, AAA oraz unikalne sekrety. `service password-encryption` ukrywa jawne hasła za pomocą słabej odwracalnej obfuskacji (type 7), nie stanowi silnego szyfrowania. `banner motd` ustawia komunikat, znaki delimitera nie są częścią treści. `no ip domain-lookup` zapobiega próbom rozwiązywania błędnie wpisanych poleceń jako nazw. `clock set` w trybie EXEC ustawia czas ręcznie. `show interfaces` pokazuje stan, duplex, prędkość, MTU, błędy, liczniki; `show mac-address-table` (także `show mac address-table` zależnie od wersji) pokazuje nauczone MAC.

## Backup konfiguracji i IOS

TFTP (UDP/69 dla żądania, kolejne porty transferu) jest prostym protokołem bez uwierzytelnienia i szyfrowania. W izolowanym labie można kopiować running-config i obraz flash na serwer. Przed zmianą IOS sprawdź model, kompatybilność, wersję, miejsce w flash, integralność obrazu oraz dostęp konsolowy i kopię zapasową. Przykład:

```text
show version
show flash
copy running-config tftp
copy flash tftp
copy tftp flash
configure terminal
boot system flash: /c2960-lanbasek9-mz.150-2.SE4.bin
end
copy running-config startup-config
reload
show version
```

Podczas `copy` podaje się adres serwera i nazwy plików. `reload` restartuje urządzenie; po restarcie sprawdź wersję i zachowaną konfigurację. Register konfiguracji (np. 0x2102 na wielu routerach IOS) steruje zachowaniem rozruchu; `show version` wyświetla wartość. Różne platformy mogą mieć inne wartości i mechanizmy; nie zmieniaj rejestru bez dokumentacji właściwego modelu. Produkcyjnie stosuj uwierzytelnione kanały i kontrolę dostępu do kopii.

## Powiązane laboratoria

- [NET-03-LS1 — Packet Tracer Installation](../labs/net-03-ls1.md)
- [NET-03-LS2 — Initial Cisco Device Configuration](../labs/net-03-ls2.md)
- [NET-03-LS3 — Backing Up Config Files and Managing the IOS](../labs/net-03-ls3.md)
