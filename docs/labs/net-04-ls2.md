# NET-04-LS2 — Remote Access with SSH

[Laboratoria](index.md) · [Teoria](../04-switch-security/index.md)

**Środowisko:** własna sieć/VM lub Cisco Packet Tracer. 


## Cel i wymagania
Zarządzanie switch S1 po SSH; Admin PC, prekonfigurowany R1, SVI VLAN 1, Packet Tracer, `NET-04-L2.pka`.

## Task 1 — Configure SSH
### Part 1 — Initial access and settings
1. Console cable i terminal.
2. Hostname S1.
3. Konto Admin / `p@nd@` (laboratoryjne).
4. Enable password `c!sc0`, service password-encryption.
5. Banner MOTD.
6. Domain name `CyberPro.com`.

### Part 2 — Layer 3 connectivity
1. SVI VLAN1 `10.0.0.150/24`, no shutdown.
2. Default gateway `10.0.0.1`.
3. Na Admin PC otwórz CMD i ping SVI.

### Part 3 — Permit remote access
1. `line vty 0 15`.
2. `login local`.
3. `motd-banner`.
4. `transport input ssh`, exit.
5. RSA: public key i private key; prywatny chroniony, publiczny używany do operacji kryptograficznych i weryfikacji.

### Part 4 — Configure SSH
1. `crypto key generate rsa`, 1024 bitów (historyczny lab).
2. `ip ssh version 2`.
3. Maksymalna długość klucza zależy od platformy/wersji IOS; sprawdź zakres w CLI (w projekcie 360–4096). Nie traktuj jej jako uniwersalnej granicy RSA.

```text
hostname S1
username Admin password p@nd@
enable password c!sc0
service password-encryption
banner motd #Access to this device is for authorized personnel only!#
ip domain-name CyberPro.com
interface vlan 1
ip address 10.0.0.150 255.255.255.0
no shutdown
exit
ip default-gateway 10.0.0.1
line vty 0 15
login local
motd-banner
transport input ssh
exit
crypto key generate rsa
```

Wybierz `1024`, następnie:

```text
ip ssh version 2
end
show ip ssh
show running-config
```

## Task 2 — Verify SSH Configuration
### Part 5 — Verify settings
`show ip ssh`, `show running-config`, kontrola adresu SVI i linii VTY.

### Part 6 — Establish an SSH session
1. Zamknij terminal, odłącz konsolę, otwórz CMD.
2. `ssh -l Admin 10.0.0.150`, hasło testowe, banner, `enable`, hasło privileged.
3. Zainicjuj drugi dostęp do R1 `ssh -l Admin 10.0.0.1`; R1 ma wstępnie skonfigurowane te same dane logowania.
4. Telnet TCP 23, SSH TCP 22.
5. RSA = asymetryczna kryptografia; SSH używa również szyfrowania symetrycznego danych po negocjacji.

```text
ssh -l Admin 10.0.0.150
enable
ssh -l Admin 10.0.0.1
show ssh
```

Dodatkowo: mocniejsze klucze i `secret` zamiast `password` na realnych urządzeniach.
