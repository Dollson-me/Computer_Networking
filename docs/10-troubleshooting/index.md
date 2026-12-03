# 10 — Diagnostics & Troubleshooting

[Indeks](../index.md) · [Laboratoria](../labs/index.md)


## Troubleshooting methodology

Rozpoznaj problem, zbierz objawy i zakres, porównaj z baseline, wyznacz hipotezę, sprawdź bezpiecznym testem, wprowadź minimalną zmianę, zweryfikuj usługę i udokumentuj. Bottom-up zaczyna od kabli i warstwy fizycznej, top-down od aplikacji, divide-and-conquer od warstwy pośredniej (np. L3), follow-the-path śledzi trasę, substitution porównuje z działającym elementem. Nie zmieniaj wielu parametrów naraz. Sprawdź zasilanie, diody, kabel, port, duplex/speed, VLAN, IP/maskę/bramę, ARP, routing, ACL, DNS, port usługi. `ping` i `tracert` sprawdzają różne aspekty osiągalności. Packet capture pomaga ustalić czy żądanie i odpowiedź rzeczywiście pojawiają się w sieci.

```text
show interfaces status
show interfaces
show ip interface brief
show mac-address-table
show vlan brief
show interfaces trunk
show ip route
show ip protocols
show access-lists
show logging
```

## CDP i LLDP

CDP (Cisco Discovery Protocol) jest protokołem L2 Cisco do wykrywania bezpośrednio podłączonych urządzeń, ujawnia device ID, lokalny i zdalny port, platformę, capabilities, wersję i adres zarządzania. Typowe timery 60 s / holdtime 180 s. LLDP (IEEE 802.1AB) jest standardem wieloproducentowym, wymienia TLV z chassis ID, port ID, TTL, system name, capabilities i management address. Nie wymaga routingu IP. Dane discovery pomagają odtworzyć topologię, ale ujawniają metadane; wyłącz na niezaufanych portach, jeśli niepotrzebne.

```text
show cdp neighbors
show cdp neighbors detail
show cdp interface
show cdp
cdp run
no cdp run
interface fastEthernet 0/1
no cdp enable
exit
lldp run
show lldp neighbors
show lldp neighbors detail
show lldp interface
```

`no cdp run` globalnie wyłącza CDP; `no cdp enable` per-interface. LLDP transmit/receive można kontrolować na interfejsie. Powyższe warianty nie są sekwencją do jednoczesnego wykonania.

## Syslog

Syslog przesyła komunikaty zdarzeń do zewnętrznego kolektora, ułatwia korelację i analizę incydentów. Cisco może logować na console, terminal monitor (VTY), bufor RAM i serwer. Buffer jest ulotny i ograniczony rozmiarem. Standardowy syslog UDP/514; inne warianty TCP/TLS (np. 6514). Severity 0–7: niższa liczba oznacza większą ważność. Ustawienie `logging trap debugging` dopuszcza 0–7 (wszystkie poziomy).

| Severity | Nazwa |
|---:|---|
| 0 | Emergency |
| 1 | Alert |
| 2 | Critical |
| 3 | Error |
| 4 | Warning |
| 5 | Notification |
| 6 | Informational |
| 7 | Debugging |

```text
logging host 192.168.0.10
logging trap debugging
end
show logging
debug ip icmp
ping 192.168.0.20
undebug all
```

Debug może obciążyć urządzenie; uruchamiaj go w labie i wyłącz po teście. Logi zawierają czas, facility, severity, mnemonic i wiadomość, np. `%LINK-5-CHANGED`, `%LINEPROTO-5-UPDOWN`. Centralny log bez poprawnego czasu utrudnia analizę.

## NTP

Network Time Protocol synchronizuje zegar systemowy przez UDP/123. Stratum 0 to źródło referencyjne, stratum 1 serwer bezpośrednio z nim połączony, kolejne stratum to kolejne poziomy; 16 oznacza brak synchronizacji. Spójny czas jest niezbędny dla syslog, uwierzytelniania, korelacji SIEM i forensic timeline. `ntp server` konfiguruje źródło, `ntp master` może udostępnić własny zegar (stosować świadomie). Uwierzytelnienie NTP i ACL ograniczają ryzyko nieautoryzowanego źródła czasu.

```text
ntp server 192.168.0.20
service timestamps log datetime msec
end
show clock
show ntp status
show ntp associations
```

W Packet Tracer Services → NTP → On, ustaw poprawny czas, sprawdź łączność i poczekaj na synchronizację w symulacji. [Lab Syslog/NTP](../labs/net-10-ls1.md).

## Powiązane laboratoria

- [NET-10-LS1 — Configure NTP and Syslog](../labs/net-10-ls1.md)
