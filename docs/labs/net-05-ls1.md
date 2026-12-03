# NET-05-LS1 — Converting Decimal, Binary, and Hex

[Laboratoria](index.md) · [Teoria](../05-ip-routing/index.md)

**Środowisko:** własna sieć/VM lub Cisco Packet Tracer. **Czas kursowy:** 30–45 min. 


## Task 1 — Decimal and Binary
1. Podstawa 2, cyfry 0 i 1.
2. Bit: najmniejsza jednostka danych o wartości 0 albo 1.
3. Octet: 8 bitów.
4. Konwersja decimal → binary: wagi 128,64,32,16,8,4,2,1. Przykład 56 = 00111000.

| Decimal | Binary |
|---:|---|
| 26 | `00011010` |
| 65 | `01000001` |
| 91 | `01011011` |
| 151 | `10010111` |
| 168 | `10101000` |
| 192 | `11000000` |
| 254 | `11111110` |

5. Binary → decimal (przykład 00000010 = 2):

| Binary | Decimal |
|---|---:|
| `00000111` | 7 |
| `00010010` | 18 |
| `00101110` | 46 |
| `01011111` | 95 |
| `10010010` | 146 |
| `11011110` | 222 |
| `11111111` | 255 |

6. Bonus — IPv4 do zapisu binarnego:

| IPv4 | Binary |
|---|---|
| 10.0.0.5 | `00001010.00000000.00000000.00000101` |
| 172.16.10.2 | `10101100.00010000.00001010.00000010` |
| 192.168.1.1 | `11000000.10101000.00000001.00000001` |
| 8.8.8.8 | `00001000.00001000.00001000.00001000` |

## Task 2 — Binary and Hexadecimal
1. Podstawa 16, 0–9 i A–F.
2. Binary nibbles → hex:

| Binary | Hex |
|---|---|
| `0010` | 2 |
| `1101` | D |
| `0110` | 6 |
| `1100` | C |
| `1000` | 8 |
| `1011` | B |
| `0000` | 0 |
| `1110` | E |
| `1111` | F |

3. Hex → binary, MAC (każdy oktet MAC zapisujemy jako 8 bitów):

| MAC | Binary |
|---|---|
| 00-B1-17-C2-A2-EE | `00000000 10110001 00010111 11000010 10100010 11101110` |
| B3-00-13-A1-02-3E | `10110011 00000000 00010011 10100001 00000010 00111110` |
| 04-01-0A-DD-CC-FF | `00000100 00000001 00001010 11011101 11001100 11111111` |

Uwaga: MAC ma 12 cyfr szesnastkowych, nie dziesiętnych. Wyniki policzono niezależnie, aby uniknąć błędów odczytu zer i jedynek. Kalkulator opcjonalny.
