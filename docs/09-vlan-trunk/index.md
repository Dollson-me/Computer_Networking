# 09 — VLANs & Trunk

[Indeks](../index.md) · [Laboratoria](../labs/index.md)


## VLAN

Virtual LAN to logiczny segment L2, odrębna domena broadcast na przełączniku lub wielu switchach. Pozwala grupować urządzenia według roli, ograniczać broadcast i egzekwować polityki między segmentami. VLAN 1 jest domyślny w klasycznych Cisco; standardowy zakres 1–1005 (1002–1005 zarezerwowane historycznie), rozszerzony 1006–4094. VLAN 0 i 4095 zarezerwowane przez 802.1Q. Typy: data, management, voice, native, default. Access port należy do jednej VLAN danych, wysyła zwykle ramki bez tagu. Voice VLAN umożliwia osobną segmentację telefonu IP (uzupełnienie).

```text
vlan 10
name Workstation
exit
vlan 20
name Servers
exit
interface range fastEthernet 0/1-2
switchport mode access
switchport access vlan 10
exit
interface fastEthernet 0/3
switchport mode access
switchport access vlan 20
exit
do show vlan brief
```

## Trunking, 802.1Q i DTP

Trunk przenosi ruch wielu VLAN. IEEE 802.1Q wstawia czterobajtowy tag do ramki Ethernet: TPID 0x8100, TCI (PCP 3 bity, DEI 1 bit, VID 12 bitów). Native VLAN jest domyślnie wysyłana bez tagu na klasycznych trunkach Cisco; konfiguracja obu końców musi być zgodna. ISL to starszy mechanizm Cisco (enkapsuluje ramkę). DTP (Dynamic Trunking Protocol) negocjuje tryb portu: dynamic auto czeka na partnera, dynamic desirable aktywnie negocjuje; access/trunk ustawiają tryb ręcznie; `switchport nonegotiate` wyłącza DTP przy statycznie ustawionym trybie. Dwa porty dynamic auto zwykle nie utworzą trunku. Nie pozostawiaj niepotrzebnych trunków i automatycznej negocjacji na portach końcowych.

```text
interface range gigabitEthernet 0/1-2
switchport mode trunk
exit
vlan 30
name Native
exit
interface gigabitEthernet 0/1
switchport trunk native vlan 30
exit
do show interfaces switchport
do show interfaces trunk
```

Allowed VLAN list ogranicza przenoszone VLAN (dodatkowy przykład: `switchport trunk allowed vlan 10,20,30`). `show interfaces trunk` pokazuje mode, encapsulation, status, native, allowed, active, forwarding/not pruned. `show vlan brief` nie wyświetla portów trunk jako access członkostwa. Zapis `copy running-config startup-config` po zakończeniu.

## Inter-VLAN routing

Switch L2 nie routuje pomiędzy VLAN. Router-on-a-stick używa jednego fizycznego łącza trunk i osobnego subinterfejsu z `encapsulation dot1Q <VID>` oraz IP bramy danej podsieci. Alternatywa: router z osobnym portem na VLAN lub switch L3 z SVI i `ip routing`. Każdy host potrzebuje adresu, maski i właściwej bramy. Native VLAN powinna być uzgodniona z partnerem; jeśli router ma obsługiwać nietagowane ramki, subinterfejs wymaga słowa `native`.

```text
interface gigabitEthernet 0/0
no shutdown
exit
interface gigabitEthernet 0/0.10
encapsulation dot1Q 10
ip address 10.0.0.254 255.255.255.0
exit
interface gigabitEthernet 0/0.20
encapsulation dot1Q 20
ip address 192.168.0.254 255.255.255.0
exit
show ip interface brief
show ip route
```

```mermaid
flowchart LR
 A[Workstation VLAN 10] --- S1[Switch S1]
 B[Server VLAN 20] --- S1
 S1 -- 802.1Q trunk --> R[Router R1: subinterfaces .10 and .20]
 S1 -- trunk --> S2[Switch S2]
```

Routing między VLAN nie jest sam w sobie zabezpieczeniem: ACL/firewall muszą ograniczyć ruch zgodnie z polityką. Testuj łączność w obrębie VLAN, między switchami po trunku, między VLAN przed i po routingu.

## Powiązane laboratoria

- [NET-09-LS1 — Configuring VLANs, Trunks, and More](../labs/net-09-ls1.md)
