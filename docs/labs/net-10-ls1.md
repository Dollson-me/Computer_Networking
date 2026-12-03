# NET-10-LS1 — Configure NTP and Syslog

[Laboratoria](index.md) · [Teoria](../10-troubleshooting/index.md)

**Środowisko:** własna sieć/VM lub Cisco Packet Tracer. 


## Task 1 — Revision Questions
1. Syslog server zbiera logi urządzeń.
2. Bieżące logi Cisco mogą znajdować się w ulotnym buforze i konsoli zależnie od konfiguracji; nie zakładaj trwałego pliku.
3. 8 severity: Emergency, Alert, Critical, Error, Warning, Notification, Informational, Debugging (0–7).
4. NTP server synchronizuje czas urządzeń.

## Task 2 — Configure Syslog
1. R1 `copy running-config startup-config` (NVRAM).
2. Syslog Server → Services → SYSLOG → On.
3. Logging buffer: pamięć RAM na lokalne komunikaty.
4. R1 `ping 192.168.0.10`.
5. `logging host 192.168.0.10`.
6. `logging trap debugging` i exit.
7. `debug ip icmp`, `ping 172.16.0.2` (PC1); odczytaj ICMP echo reply, src 172.16.0.2, dst 172.16.0.1, przykładowo 5/5, 0/0/0 ms.
8. `show running-config` — sprawdź logging.
9. Syslog Server → Services → SYSLOG — odczytaj zebrane logi.

```text
copy running-config startup-config
ping 192.168.0.10
configure terminal
logging host 192.168.0.10
logging trap debugging
exit
debug ip icmp
ping 172.16.0.2
show running-config
```

Dodatkowo po teście `undebug all`.

## Task 3 — Configure NTP
1. NTP server Services → NTP → On.
2–3. Sprawdź opcje serwera i poprawny czas/datę; dostosuj jeśli potrzeba.
4. R1 `ping 192.168.0.20`.
5. `ntp server 192.168.0.20`.
6. `show clock`, poczekaj na synchronizację.
7. `service timestamps log datetime msec`.
8. Ping NTP server, aby wygenerować logi.
9. Odczytaj SYSLOG, porównaj timestampy z czasem NTP.

```text
configure terminal
do ping 192.168.0.20
ntp server 192.168.0.20
exit
show clock
configure terminal
service timestamps log datetime msec
exit
ping 192.168.0.20
```

Dodatkowa weryfikacja: `show ntp associations`, `show ntp status`, `show logging`. W przypadku braku logów sprawdź IP, routing, service On, poziom severity; przy błędnej dacie sprawdź strefę czasową i synchronizację.
