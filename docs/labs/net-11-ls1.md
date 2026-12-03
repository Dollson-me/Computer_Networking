# NET-11-LS1 — Implement Standard and Extended ACLs

[Laboratoria](index.md) · [Teoria](../11-acl/index.md)

**Środowisko:** własna sieć/VM lub Cisco Packet Tracer. 


## Task 1 — Revision Questions
1. Named ACL identyfikowana nazwą, numbered numerem; named pozwala czytelniej zarządzać wpisami.
2. Standard ACL filtruje tylko docelowe IP: fałsz, filtruje źródło.
3. Implicit deny na końcu.
4. Router sprawdza od góry do pierwszego dopasowania, nie wszystkie wpisy po dopasowaniu.

## Task 2 — Numbered Standard ACL
1–2. R2 ACL 1: zabroń ruchu Marketing 172.16.2.0/24 do Server Farm, reszta dozwolona.
3. Wybierz interfejs blisko celu (R2 Gi0/0).
4. Zastosuj **out**. W instrukcji kroku pojawia się „inbound”, ale rozwiązanie i konfiguracja Riseup używają `out` — jawna sprzeczność.
5. `show access-lists`, `show running-config`.
6. Ping z Marketing do serwerów powinien być blokowany, pozostałe dozwolone źródła powinny działać.

```text
ip access-list standard 1
exit
access-list 1 deny 172.16.2.0 0.0.0.255
access-list 1 permit any
interface gigabitEthernet 0/0
ip access-group 1 out
exit
do show access-lists
```

## Task 3 — Named Standard ACL
1. R1 named `BLOCK_HOST`.
2. Blokuj 192.168.2.1, pozostałe źródła permit any.
3. Standard 1–99 (rozszerzony 1300–1999).
4. Gi0/0 out.
5. Show ACL i running config.
6. Z hosta 192.168.2.1 ping obu PC sieci 192.168.1.0/24 — zablokowany; sprawdź też inny host.

```text
ip access-list standard BLOCK_HOST
deny host 192.168.2.1
permit any
exit
interface gigabitEthernet 0/0
ip access-group BLOCK_HOST out
exit
do show access-lists
```

## Task 4 — Numbered Extended ACL
1. R2 ACL 100.
2. Deny ip host 172.16.2.1 host 192.168.1.2; permit ip any any.
3. Extended 100–199 (także 2000–2699).
4. Pierwsze `deny ip any any` blokuje wszystkie pakiety, następne ACE stają się nieosiągalne. Samo `deny any` nie jest pełną składnią extended.
5. Gi0/1 in.
6. Show ACL i running config.
7. Ping między tymi hostami: test powinien potwierdzić blokadę (ACL jest kierunkowa; ping obejmuje request i reply). Sprawdź dozwolone hosty.

```text
ip access-list extended 100
exit
access-list 100 deny ip host 172.16.2.1 host 192.168.1.2
access-list 100 permit ip any any
interface gigabitEthernet 0/1
ip access-group 100 in
exit
do show access-lists
```

## Task 5 — Named Extended ACL (Bonus)
1. R1 `BLOCK_HTTP`.
2. Deny TCP z 192.168.1.2 do web server 172.16.1.2 na port 80, pozostałe permit.
3. Gi0/0 in (kierunek rozwiązania CLI; nie mylić z out dla standardowej ACL).
4. Show ACL i running config.
5. PC 192.168.1.2 → Desktop → Web Browser → `www.cyberpro.com`: Request Timeout; PC 192.168.1.1: strona działa. Adres w symulatorze nie jest poleceniem testowania rzeczywistej domeny.

```text
ip access-list extended BLOCK_HTTP
deny tcp host 192.168.1.2 host 172.16.1.2 eq 80
permit ip any any
exit
interface gigabitEthernet 0/0
ip access-group BLOCK_HTTP in
exit
do show access-lists
```

Dodatkowe wyzwanie kursowe: zablokuj przychodzące ICMP Echo do Server Farm, pozostaw pozostały ruch. Pamiętaj, by uwzględnić istniejące ACE i nie zastąpić bezmyślnie działającej ACL; dokładne wdrożenie zależy od topologii.

## Task 6 — Modify an Extended ACL (Bonus)
1. `show access-lists`: ACE 10 deny HTTP, ACE 20 permit ip any any.
2. Nowa polityka blokuje również HTTPS z tego samego hosta do tego serwera; wstaw ACE 15.
3. `do show access-lists`, oczekiwane kolejno 10 deny tcp ... eq www, 15 deny tcp ... eq 443, 20 permit ip any any.

```text
configure terminal
ip access-list extended BLOCK_HTTP
15 deny tcp host 192.168.1.2 host 172.16.1.2 eq 443
exit
do show access-lists
```

## Weryfikacja końcowa
Sprawdź połączenie w obu kierunkach, dozwolone i zabronione źródła/usługi, interfejsy i liczniki. Samo utworzenie listy nie oznacza, że ruch jest filtrowany.
