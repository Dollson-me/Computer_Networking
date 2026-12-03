# Final Project — Cisco enterprise network

[Indeks](../index.md) · [Subnetting](../06-subnetting/index.md) · [VLAN](../09-vlan-trunk/index.md) · [OSPF](../08-dynamic-routing/index.md) · [ACL](../11-acl/index.md)

Projekt integruje subnetting, VLAN, trunk, konfigurację interfejsów, Router-on-a-Stick, port security, OSPF, ACL i SSH. Poniżej oddzielono ustawienia wykonane w projekcie od proponowanych korekt. Nie jest to dowód, że konfiguracja została poprawnie uruchomiona w całości.

## Task 1 — 172.16.10.0/24 na 8 podsieci

Maska 255.255.255.224, /27. 32 adresy na blok, 30 użytecznych.

| # | Network | Usable | Broadcast |
|---:|---|---|---|
| 1 | 172.16.10.0/27 | 172.16.10.1 – 172.16.10.30 | 172.16.10.31 |
| 2 | 172.16.10.32/27 | 172.16.10.33 – 172.16.10.62 | 172.16.10.63 |
| 3 | 172.16.10.64/27 | 172.16.10.65 – 172.16.10.94 | 172.16.10.95 |
| 4 | 172.16.10.96/27 | 172.16.10.97 – 172.16.10.126 | 172.16.10.127 |
| 5 | 172.16.10.128/27 | 172.16.10.129 – 172.16.10.158 | 172.16.10.159 |
| 6 | 172.16.10.160/27 | 172.16.10.161 – 172.16.10.190 | 172.16.10.191 |
| 7 | 172.16.10.192/27 | 172.16.10.193 – 172.16.10.222 | 172.16.10.223 |
| 8 | 172.16.10.224/27 | 172.16.10.225 – 172.16.10.254 | 172.16.10.255 |

## Task 2 — VLAN, access ports, trunk

```text
en
conf t
vlan 10
name Management
exit
vlan 20
name Marketing
exit
vlan 30
name Accounting
exit
vlan 100
name Native
exit
interface range FastEthernet 0/1-10
switchport mode access
switchport access vlan 10
exit
interface range FastEthernet 0/11-20
switchport mode access
switchport access vlan 20
exit
interface range FastEthernet 0/21-24
switchport mode access
switchport access vlan 30
exit
```

Oryginalny zapis kolejnych czynności:

```text
Interface range gigabitethernet 0/1-2
Switchport mode trunk
Switchport trunk native vlan 100
do show interfaces switchport
Do show interfaces trunk
Interface range fastethernet 0/1-24
Switchport mode access
Switchport nonegotiate
Exit
Show interfaces switchport
copy running-config startup-config
```

`show interfaces trunk` pokazuje Gi0/2 na jednym switchu i Gi0/1 na drugim, 802.1Q, status trunking, native 100, allowed 1–1005, active VLAN 1,10,20,30,100. Na portach access widać `Negotiation of Trunking: Off`. Upewnij się, że `show` i `copy` wykonujesz z EXEC lub z prefiksem `do` w trybie config. Nie wyłączaj aktywnych uplinków.

## Task 3 — IPv4 interfaces

| Router | Interface | IPv4 /27 | Peer/rola |
|---|---|---|---|
| R3 | Gi0/0 | 172.16.10.1 | Office 3 |
| R3 | Gi0/1 | 172.16.10.33 | Office 2 |
| R1 | Se0/0/0 | 172.16.10.97 | R3 |
| R1 | Se0/0/1 | 172.16.10.65 | R2 |
| R2 | Se0/0/0 | 172.16.10.66 | R1 |
| R2 | Se0/0/1 | 172.16.10.129 | R3 |
| R3 | Se0/0/0 | 172.16.10.98 | R1 |
| R3 | Se0/0/1 | 172.16.10.130 | R2 |

**R3 (LAN)**
```text
interface gigabitEthernet 0/0
ip address 172.16.10.1 255.255.255.224
no shutdown
interface gigabitEthernet 0/1
ip address 172.16.10.33 255.255.255.224
no shutdown
exit
do show ip route
```

W logu oba Gi up/up, connected 172.16.10.0/27 i .32/27, local .1/32 i .33/32, gateway of last resort nieustawiony.

**R1 (serial)**
```text
interface Serial0/0/0
ip address 172.16.10.97 255.255.255.224
no shutdown
interface Serial0/0/1
exit
interface Serial0/0/1
ip address 172.16.10.65 255.255.255.224
```

**R2 (wystąpiła błędna maska i korekta)**
```text
interface Serial0/0/0
ip address 172.16.10.66 255.255.0.0
ip address 172.16.10.66 255.255.255.224
exit
interface Serial0/0/1
ip address 172.16.10.129 255.255.255.224
ip address 172.16.10.129 255.255.255.224
```

**R3 (serial)**
```text
interface Serial0/0/1
ip address 172.16.10.130 255.255.255.224
ip address 172.16.10.130 255.255.255.224
exit
interface Serial0/0/0
ip address 172.16.10.98 255.255.255.224
```

Dodatkowo potwierdź `no shutdown` na każdym używanym serialu i ewentualny clock rate po stronie DCE; nie ma dowodu wykonania tych czynności na każdym porcie w tym etapie.

### Task 3.6–9 — Host addressing

Desktop → IP Configuration → Static. Wszystkie maski `/27`, DNS `0.0.0.0` w wykonanych ustawieniach. Bramy wpisane w projekcie są adresami sieci, nie hostami. Poniżej zachowano oryginał i korektę wynikającą z IP interfejsów routerów.

| Host | IP | Oryginalna brama (błędna) | Poprawna brama |
|---|---|---|---|
| CEO1 | 172.16.10.189 | 172.16.10.160 | 172.16.10.161 |
| CEO2 | 172.16.10.190 | 172.16.10.160 | 172.16.10.161 |
| Copyrighter1 | 172.16.10.221 | 172.16.10.192 | 172.16.10.193 |
| Copyrighter2 | 172.16.10.222 | 172.16.10.192 | 172.16.10.193 |
| Dialer1 | 172.16.10.253 | 172.16.10.224 | 172.16.10.225 |
| Dialer2 | 172.16.10.254 | 172.16.10.224 | 172.16.10.225 |
| Employee1 | 172.16.10.62 | 172.16.10.32 | 172.16.10.33 |
| Employee2 | 172.16.10.61 | 172.16.10.32 | 172.16.10.33 |
| Guest | 172.16.10.60 | 172.16.10.32 | 172.16.10.33 |
| E-mail Server | 172.16.10.30 | 172.16.10.0 | 172.16.10.1 |
| Syslog/NTP Server | 172.16.10.29 | 172.16.10.0 | 172.16.10.1 |
| Admin | 172.16.10.28 | 172.16.10.0 | 172.16.10.1 |

## Task 4 — Router-on-a-Stick

```text
interface GigabitEthernet 0/0
no shutdown
interface gigabitEthernet 0/0.10
encapsulation dot1Q 10
ip address 172.16.10.161 255.255.255.224
exit
interface gigabitEthernet 0/0.20
encapsulation dot1Q 20
ip address 172.16.10.193 255.255.255.224
exit
interface gigabitEthernet 0/0.30
encapsulation dot1Q 30
ip address 172.16.10.225 255.255.255.224
exit
```

Task 4.5: `show ip interface brief` wskazuje R1 Gi0/0 i subinterfaces .10/.20/.30 up/up, serial 0/0/0 i 0/0/1 up/up; Gi0/1 administratively down/down. Task 4.6: switch Gi0/1 i Gi0/2 na pierwszym, Gi0/1 na drugim — trunk; native 100. Task 4.7: `show interfaces trunk`, active VLAN 1,10,20,30,100; forwarding/not pruned takie same VLAN. Brak dowodu testu end-to-end wszystkich VLAN.

```mermaid
flowchart LR
 S2[S2 access VLAN 10/20/30] ---|trunk native 100| S1[S1 access VLAN 10/20/30]
 S1 ---|802.1Q| R1[R1: .161 .193 .225]
 R1 ---|.65 to .66| R2[R2]
 R2 ---|.129 to .130| R3[R3]
 R1 ---|.97 to .98| R3
 R3 --- A[Office 2: .33/27]
 R3 --- B[Office 3: .1/27]
```

Schemat rekonstruuje połączenia logiczne z adresacji; nie jest oryginalnym plikiem Packet Tracer.

## Task 5 — Port Security

Oryginalna notatka:

```text
Show port-security address.
Interface fastEthernet 0/2
switchport mode access
switchport port-security
switchport port-security violation restrict
switchport port-security mac-address sticky
Show interfaces status
Interface fast….
Shut down
ExitCopy running-config startup-config
```

Na S1 i S2 powtórzono dla Fa0/1, Fa0/11, Fa0/21; w terminalu widoczny przykład Fa0/1. Niekompletne `Interface fast….` i sklejone `ExitCopy` nie są wykonalnymi komendami. Na zrzucie widać m.in. wyłączenie Fa0/12–20. Sprawdź status wszystkich portów przed zamknięciem nieużywanych.

```text
interface range fastEthernet 0/12-20
shutdown
exit
end
copy running-config startup-config
show interfaces status
show port-security address
```

## Task 6 — OSPF

Oryginalne skrócone notatki:

```text
Show ip route connected
Serial interface
No shutdown
R3: gigabitethernet no shutdown
Router ospf 1
router-id 1.1.1.1
Network 111.111.111.111 0.0.0.255 area 0
Passive-interface
Show ip protocols
Show ip ospf interface
Show ip ospf neighbor
Copy running-config startup-config
```

`111.111.111.111` nie należy do żadnej pokazanej sieci projektu; niepełne `Passive-interface` wymaga argumentu. To skrót notatki, nie dowód użytej konfiguracji. Na zrzutach `show ip protocols` widać proces OSPF 1 i ID 1.1.1.1, 2.2.2.2, 3.3.3.3 oraz prefiksy 172.16.10.x z wildcard 0.0.0.31. Proponowana spójna konfiguracja wyprowadzona z tabeli (nie zastępuje oryginalnej próby):

**R1**
```text
router ospf 1
router-id 1.1.1.1
network 172.16.10.64 0.0.0.31 area 0
network 172.16.10.96 0.0.0.31 area 0
network 172.16.10.160 0.0.0.31 area 0
network 172.16.10.192 0.0.0.31 area 0
network 172.16.10.224 0.0.0.31 area 0
passive-interface GigabitEthernet0/0.10
passive-interface GigabitEthernet0/0.20
passive-interface GigabitEthernet0/0.30
exit
```

**R2**
```text
router ospf 1
router-id 2.2.2.2
network 172.16.10.64 0.0.0.31 area 0
network 172.16.10.128 0.0.0.31 area 0
exit
```

**R3**
```text
router ospf 1
router-id 3.3.3.3
network 172.16.10.0 0.0.0.31 area 0
network 172.16.10.32 0.0.0.31 area 0
network 172.16.10.96 0.0.0.31 area 0
network 172.16.10.128 0.0.0.31 area 0
passive-interface GigabitEthernet0/0
passive-interface GigabitEthernet0/1
exit
```

Wszystkie routery: `show ip protocols`, `show ip ospf neighbor`, `show ip ospf interface`, `show ip route ospf`, ping między podsieciami, zapis.

## Task 7 — ACL

Oryginalny terminal:

```text
Router(config)#access-list 137 deny ip host 172.16.10.60 host 172.16.10.29
Router(config)#exit
Router#show access-lists
Extended IP access list 137
    10 deny ip host 172.16.10.60 host 172.16.10.29
```

Oryginalna notatka:

```text
Access-list 2137 deny ip host 172.16.10.60 host 172.16.10.29
```

Oba numery są w zakresach extended ACL; różnica numerów jest niespójnością, nie błędem zakresu. Brak widocznego permit i przypisania do interfejsu. Jeżeli celem jest wyłącznie blokada Guest → Syslog/NTP Server, dodatkowa propozycja na R3:

```text
access-list 137 deny ip host 172.16.10.60 host 172.16.10.29
access-list 137 permit ip any any
interface GigabitEthernet0/1
ip access-group 137 in
exit
```

Przed użyciem sprawdź istniejącą ACL. Test Guest → .29 ma być zablokowany, Guest → .30 (jeśli polityka pozwala) i Employee → .29 mają działać. Jeżeli wymaganie zadania było szersze, dopasuj reguły do rzeczywistej polityki.

## Task 8 — Initial security on 7 devices

Oryginalny zapis (dane wyłącznie szkoleniowe):

```text
Username Admin password ACDC1973
Enable password beatles1960
Service password-encryption
Banner motd #Only authorized personnel are allowed accessing this device#
Wr
Exit
```

W terminalu `wr` z `Switch(config)#` zwróciło `% Invalid input detected at '^' marker.` Po `exit` wpisane `wr` dało `Building configuration... [OK]`. Poprawne `end` → `write memory` lub `do write memory` (jeśli wspierane), `copy running-config startup-config`. `service password-encryption` nie jest silnym zabezpieczeniem. Produkcyjnie preferuj `secret` i unikalne hasła; nie używaj tych haseł poza labem.

## Task 9 — SSH

Oryginalny zapis:

```text
Ip domain-name Cyber.local
Crypto key generate rsa 1024
Ip ssh version 2
Line vty 0 4
Login local
Transport input SSH
Show ip ssh
Show ssh
```

W terminalu `crypto key generate rsa` przed ustawieniem hostname zwróciło `% Please define a hostname other than Router.` Następnie `hostname R1`, ponowna próba, pytanie o zastąpienie istniejących kluczy `R1.Cyber.com` → `yes`, nowy name `R1.Cyber.local`, wybór 1024 bitów (zakres pokazany 360–4096, default 512), komunikat `[OK]`, `%SSH-5-ENABLED: SSH 1.99 has been enabled`. Potem `ip ssh version 2`, `line vty 0 4`, `login local`, `transport input ssh`, `exit`. `show ip ssh`: SSH Enabled - version 2.0, Authentication timeout 120 secs, retries 3.

```text
ssh -l Admin 172.16.10.1
```

Pierwsza próba `% Login invalid`, druga zakończona bannerem i promptem `R3>`. `show ssh` na R3: sesje IN/OUT, version 1.99, AES128-CBC, HMAC-SHA1, `Session Started`, Admin, `%No SSHv1 server connections running.` To historyczny wynik symulatora; nie należy mylić oznaczenia 1.99 z aktywnym SSHv1. Pokazuje jeden udany dostęp do R3, nie wszystkich siedmiu urządzeń.

## Plan weryfikacji (dodatkowy)

1. Sprawdź maski i bramy wszystkich hostów (Task 3).
2. Sprawdź VLAN/trunki i interfejsy routerów (Task 2,4).
3. Sprawdź secure MAC i nieużywane porty (Task 5).
4. Sprawdź sąsiadów OSPF i trasy do wszystkich 8 podsieci (Task 6).
5. Sprawdź ACL: przypadek zabroniony i przypadki dopuszczone, liczniki (Task 7).
6. Test SSH na każdym wymaganym urządzeniu, z dozwolonej stacji zarządzającej; Telnet ma być zabroniony na VTY.
7. Zapisz konfiguracje i sprawdź po restarcie symulatora.
