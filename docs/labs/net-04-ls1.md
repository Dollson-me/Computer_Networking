# NET-04-LS1 — Configure and Verify Port Security

[Laboratoria](index.md) · [Teoria](../04-switch-security/index.md)

**Środowisko:** własna sieć/VM lub Cisco Packet Tracer. 


## Cel i topologia
S1, Rachel Fa0/1, Ross Fa0/2, Joey Fa0/3, Monica Fa0/4, rogue laptop jako dodatkowe urządzenie testowe w symulatorze. Statyczne MAC dla dwóch portów, sticky dla dwóch pozostałych, trzy violation modes. `NET-04-L1.pka` nie jest dołączony.

## Task 1 — Configure and Verify Port Security
1. S1 → CLI.
2. Wygeneruj ruch między PC, by wypełnić MAC table.
3. `show mac-address-table` i przypisanie MAC do portów.
4. Fa0/1–4 → access, port security.
5. Fa0/1: 00D0.9793.87C4; Fa0/2: 0009.7C96.0271.
6. Fa0/3 i Fa0/4: sticky.
7. Fa0/1 shutdown; Fa0/2–3 restrict; Fa0/4 protect.
8. Fa0/3 maximum 2.
9. Fa0/4 maximum 2.
10. Wyłącz nieużywane Fa0/5–24, Gi0/1–2.
11. Zapisz konfigurację.
12. Rachel ping do wszystkich PC (prawidłowe hosty komunikują się).

```text
enable
configure terminal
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
interface fastEthernet 0/3
switchport port-security mac-address sticky
switchport port-security violation restrict
switchport port-security maximum 2
exit
interface fastEthernet 0/4
switchport port-security mac-address sticky
switchport port-security violation protect
switchport port-security maximum 2
exit
interface range fastEthernet 0/5-24, gigabitEthernet 0/1-2
shutdown
exit
end
copy running-config startup-config
show port-security
show port-security address
show port-security interface fastEthernet 0/4
show running-config
```

## Task 2 — Verify Port Security
1. `show port-security`: limit, current, violation, action.
2. Odłącz Rachel od S1 (Delete połączenia w Packet Tracer).
3. Podłącz rogue laptop do Fa0/1 straight-through.
4. Ping Ross; ma nie przejść, port przechodzi w secure-shutdown/err-disabled.
5. Sprawdź port `show interfaces fastEthernet 0/1` i port-security.
6. Podłącz ponownie Rachel do Fa0/1.
7. W config-if `shutdown`, `no shutdown`; ping i kontrola stanu.
8. Odłącz Ross, podłącz laptop do Fa0/2, ping; restrict blokuje nieznany MAC bez wyłączenia portu.
9. `show port-security interface fastEthernet 0/2` — limit 1 i licznik naruszeń.
10. Podłącz Ross z powrotem i sprawdź ping.
11. Odłącz Joey, podłącz laptop do Fa0/3; drugi MAC może zostać nauczony przy limicie 2.
12. Sprawdź port-security Fa0/3 — limit 2, tablica sticky.
13. Przenieś połączenie Monica z Fa0/4 na laptop zgodnie z topologią testową.
14. Sprawdź ping z Monica do Rachel w konfiguracji testowej; port z osiągniętym limitem blokuje dodatkowy MAC. Nie odtwarzaj niepewnej kolejności przełączeń jako pewnego wyniku.
15. Sprawdź port-security Fa0/4 — protect odrzuca nadmiarowe ramki bez takiego samego raportowania jak restrict.
16. Przywróć pierwotne połączenia i testuj legalne hosty; jeśli sticky cache blokuje legalny MAC, przejrzyj przypisania.

```text
show port-security interface fastEthernet 0/1
show port-security interface fastEthernet 0/2
show port-security interface fastEthernet 0/3
show port-security interface fastEthernet 0/4
show port-security address
show interfaces status
```

Wyłącznie symulator. Test naruszeń ma potwierdzić różnice między trzema trybami, nie omijać ochrony.
