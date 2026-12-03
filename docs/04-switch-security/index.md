# 04 — Switch Security

[Indeks](../index.md) · [Laboratoria](../labs/index.md)


## Port Security

Port security ogranicza dopuszczalne źródłowe MAC na porcie switcha. Adresy można przypisać statycznie, nauczyć dynamicznie lub sticky (dynamicznie nauczony MAC wpisywany do running-config; aby przetrwał restart należy zapisać konfigurację). Ustawienie maximum określa limit, domyślnie zwykle 1. Nieznany MAC po osiągnięciu limitu wywołuje violation. Mechanizm utrudnia podłączenie nieautoryzowanego urządzenia i przepełnienie tablicy MAC; nie zastępuje 802.1X.

| Mode | Działanie | Licznik/log |
|---|---|---|
| protect | odrzuca niedozwolone ramki; port działa | zwykle bez licznika i powiadomienia |
| restrict | odrzuca niedozwolone ramki; port działa | zwiększa licznik naruszeń, może generować syslog/SNMP |
| shutdown | przełącza port w error-disabled | licznik i powiadomienie |

```text
interface range fastEthernet 0/1-4
switchport mode access
switchport port-security
exit
interface fastEthernet 0/1
switchport port-security mac-address 00D0.9793.87C4
switchport port-security violation shutdown
exit
interface fastEthernet 0/2
switchport port-security mac-address 0009.7C96.0271
switchport port-security violation restrict
exit
interface range fastEthernet 0/3-4
switchport port-security mac-address sticky
switchport port-security maximum 2
exit
interface fastEthernet 0/3
switchport port-security violation restrict
exit
interface fastEthernet 0/4
switchport port-security violation protect
exit
interface range fastEthernet 0/5-24, gigabitEthernet 0/1-2
shutdown
exit
end
show port-security
show port-security address
show port-security interface fastEthernet 0/4
show running-config
```

Powyższe polecenia należą do przykładowej topologii kursowej. Zakres portów należy sprawdzić przed wyłączeniem, aby nie rozłączyć uplinków. Po usunięciu przyczyny err-disabled można w labie przywrócić port `shutdown` → `no shutdown`. `show interfaces status` pokazuje stan portu.

## Remote access: Telnet, SSH, VTY, SVI

Telnet TCP/23 przesyła sesję bez szyfrowania. SSH TCP/22 chroni zdalny terminal przez szyfrowanie, uwierzytelnienie i kontrolę integralności. VTY to wirtualne linie terminala, np. 0–4 lub 0–15; nie są portami fizycznymi. SVI (Switched Virtual Interface) to logiczny interfejs VLAN, pozwala nadać switchowi L2 adres zarządzania; jego stan zależy m.in. od aktywności VLAN. Domyślne SVI w klasycznym labie Cisco to VLAN 1. `ip default-gateway` służy switchowi bez routingu IP do komunikacji poza lokalną podsiecią.

```text
hostname S1
username Admin password p@nd@
enable password c!sc0
service password-encryption
banner motd #Authorized Access only. Hacking is illegal, log out#
ip domain-name CyberPro.com
interface vlan 1
ip address 10.0.0.150 255.255.255.0
no shutdown
exit
ip default-gateway 10.0.0.1
line vty 0 15
login local
transport input ssh
exit
crypto key generate rsa
```

Wybór długości klucza w labie: `1024`. Następnie `ip ssh version 2`, `show ip ssh`, `show ssh`. Klucz publiczny RSA może być ujawniony, prywatny pozostaje na urządzeniu; SSH negocjuje klucze sesyjne i szyfry symetryczne do transmisji. RSA 1024 i hasła szkoleniowe są historycznymi ustawieniami; produkcyjnie dobierz aktualnie wspierane mocne klucze (co najmniej 2048 bitów dla RSA, jeśli platforma wspiera) i ogranicz dostęp VTY do sieci administracyjnej. Przykład klienta w Packet Tracer: `ssh -l Admin 10.0.0.150`. Weryfikuj klucz hosta i nie wystawiaj administracji do Internetu bez kontroli.

## Zagrożenia w środowisku przełączanym

MAC spoofing oznacza zmianę adresu źródłowego MAC w celu podszycia się pod inny interfejs; sam MAC nie jest wiarygodnym dowodem tożsamości. CAM table overflow to przepełnienie zasobów tablicy MAC wieloma adresami źródłowymi; nieznany unicast może być floodowany wewnątrz VLAN. Efekt zależy od implementacji switcha. Port security ogranicza liczbę nauczonych adresów, a monitoring zmian MAC, liczniki naruszeń, 802.1X i segmentacja ograniczają ryzyko.

## Powiązane laboratoria

- [NET-04-LS1 — Configure and Verify Port Security](../labs/net-04-ls1.md)
- [NET-04-LS2 — Remote Access with SSH](../labs/net-04-ls2.md)
