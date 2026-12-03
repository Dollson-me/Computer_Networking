# NET-07-LS1 — Configuring IPv4 Static and Default Routes

[Laboratoria](index.md) · [Teoria](../07-static-routing/index.md)

**Środowisko:** własna sieć/VM lub Cisco Packet Tracer. 


## Cel i topologia
Trzy routery R1–R3, trzy LAN z prefiksami /26, dwa serial /30, symulowana sieć zewnętrzna. `NET-07-L1.pka` nie dołączono. R1 LAN 192.168.0.0/26, R2 .64/26, R3 .128/26, łącza .192/30 oraz .196/30. PC2 192.168.0.66, PC3 192.168.0.130.

## Task 1 — Revision Questions
1. Standard static wskazuje określoną sieć, default zastępuje brak bardziej szczegółowej trasy.
2. `show ip route`.
3. S i S*.
4. AD 1.
5. Statyczny routing nie wymaga wymiany aktualizacji, jest przewidywalny i ma mały narzut; kosztem skalowalności i ręcznego utrzymania.

## Task 2 — Configure IPv4 Standard Routes
1. Z PC1 ping PC2 — nie powinien się udać przed routingiem.
2. Odczytaj connected na routerach; R1 ma LAN i łącze do R2, R2 LAN i dwa łącza, R3 LAN i łącze do R2 (bez segmentu zewnętrznego).
3–4. R1 — trasy przez interfejs, kontrola tablicy:

```text
ip route 192.168.0.64 255.255.255.192 serial 0/0/0
ip route 192.168.0.128 255.255.255.192 serial 0/0/0
ip route 192.168.0.196 255.255.255.252 serial 0/0/0
end
show ip route
```

5–6. R2 — trasy next-hop:

```text
ip route 192.168.0.0 255.255.255.192 192.168.0.193
ip route 192.168.0.128 255.255.255.192 192.168.0.198
end
show ip route
```

7–8. R3 — trasy przez serial:

```text
ip route 192.168.0.0 255.255.255.192 serial 0/0/1
ip route 192.168.0.64 255.255.255.192 serial 0/0/1
ip route 192.168.0.192 255.255.255.252 serial 0/0/1
end
show ip route
```

9. PC1 ping PC2 i PC3 — oczekiwany sukces.
10. `tracert 192.168.0.66`, odczytaj trasę.

## Task 3 — Configure IPv4 Default Routes
1. PC1 `ping 8.8.8.8` — przed default route nieudany.
2. R1 `ip route 0.0.0.0 0.0.0.0 serial 0/0/0`.
3. `show ip route` i gateway of last resort.
4. R2 `ip route 0.0.0.0 0.0.0.0 serial 0/1/0`; R3 `ip route 0.0.0.0 0.0.0.0 serial 0/0/1` (oryginalne porty ćwiczenia, sprawdź dokąd rzeczywiście prowadzą w `.pka`).
5. Ping 8.8.8.8 z PC1/2/3.
6. `tracert 8.8.8.8` z PC1.

```text
show ip route static
```

## Task 4 — Optional: IPv4 Summary Route
1. R1: odczytaj statyczne trasy.
2. Usuń trzy standardowe wpisy.
3. Agregacja wspólnego prefiksu: 192.168.0.0/24 obejmuje wszystkie trzy LAN i oba seriale.
4. Dodaj summary route przez serial 0/0/0.
5. Wyświetl tablicę i porównaj.
6. Ping PC2 i 8.8.8.8.

```text
no ip route 192.168.0.64 255.255.255.192 serial 0/0/0
no ip route 192.168.0.128 255.255.255.192 serial 0/0/0
no ip route 192.168.0.196 255.255.255.252 serial 0/0/0
ip route 192.168.0.0 255.255.255.0 serial 0/0/0
end
show ip route
```

Po agregacji connected /26 i /30 mają pierwszeństwo. Sprawdź brak pętli na default routes (jeśli routery wskazują wzajemnie na siebie bez rzeczywistego wyjścia, ruch do nieznanych sieci zapętli się).
