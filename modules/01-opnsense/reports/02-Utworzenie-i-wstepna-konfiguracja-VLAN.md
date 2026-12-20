# 02 - Utworzenie i wstępna konfiguracja VLAN

## Cel

Wdrożenie segmentacji sieci w standardzie VLAN 802.1Q na zaporze OPNsense i switchu TP-Link TL-SG108E.

## Środowisko

| Element | Wartość |
|---|---|
| System | OPNsense 26.7 |
| Zapora | HP t730 Thin Client |
| Switch | TP-Link TL-SG108E |

Punkt startowy:

- ukończony moduł [01 - Instalacja i konfiguracja początkowa](01-Instalacja-i-konfiguracja-poczatkowa.md),
- GUI OPNsense dostępne pod statycznym adresem IP (`192.168.1.1`),
- switch podłączony kablem Ethernet do komputera.

## Wykonanie

### 1. Kopia zapasowa konfiguracji OPNsense

Przed zmianami w sieci wykonałem kopię zapasową konfiguracji, żeby w razie błędu można było wrócić do działającego stanu. W GUI, w zakładce **System** > **Configuration** > **Backups**, można pobrać plik XML z konfiguracją zapory. Narzędzie pozwala dodatkowo:

- zaszyfrować pobierany plik,
- pominąć dane RRD (historyczne dane o stanie systemu i ruchu sieciowym wraz z wykresami).

Kopia jest przechowywana lokalnie, dlatego nie szyfrowałem pliku i pominąłem dane RRD.

> [!WARNING]
> Plik konfiguracji zawiera m.in. hashe haseł i klucze, więc nie jest przechowywany w repozytorium.

### 2. Przygotowanie oprogramowania do konfiguracji switcha

Ze strony wsparcia TP-Link pobrałem narzędzie _Easy Smart Configuration Utility_. Wykrywa ono urządzenia w sieci lokalnej, także te w innej podsieci niż komputer, pozwala ustawić adres switcha i daje dostęp do jego panelu konfiguracyjnego.

1. Przy pierwszym wejściu do panelu switch wymaga zmiany hasła.
2. W zakładce **IP Setting** ustawiłem statyczny adres `192.168.1.2/24` z bramą domyślną `192.168.1.1` (OPNsense).
3. Gdy adres switcha należy do podsieci komputera (lub brama jest odpowiednio skonfigurowana), panel jest dostępny z przeglądarki. Konfigurację można też kontynuować w _Easy Smart Configuration Utility_.

### 3. Tworzenie VLAN-ów w OPNsense

Dla każdego VLAN-u wykonałem dwa kroki.

1. **Interfaces** > **Devices** > **VLAN**:
   - **Device** zostawiłem puste (nazwa nadawana jest automatycznie),
   - **Parent**: `re0` (LAN), czyli interfejs fizyczny podłączony do switcha,
   - **VLAN tag**: ID VLAN-u (patrz tabela w sekcji Konfiguracja końcowa),
   - **Description**: funkcja VLAN-u (np. `MGMT`),
   - **VLAN priority**: zostawiłem `Best Effort`, bo QoS będę konfigurował później.
2. **Interfaces** > **Assignments**:
   - **Device**: nowo utworzony VLAN,
   - **IPv4 Configuration Type**: `Static IPv4` z adresem bramy VLAN-u (patrz tabela),
   - włączyłem interfejs i zaznaczyłem blokadę przypadkowego usunięcia (**Lock**).

Kroki powtórzyłem dla trzech VLAN-ów: MGMT, USERS i SERVERS.

### 4. Tymczasowa reguła zapory

Na nowo utworzonych interfejsach nie ma żadnych reguł, więc domyślnie cały ruch przychodzący z tych VLAN-ów jest blokowany. Żeby móc korzystać z VLAN-u MGMT, utworzyłem regułę przepuszczającą cały ruch z tej sieci. W **Firewall** > **Rules** dodałem nową regułę:

- **Action**: `Pass`,
- **Interface (rule)**: `MGMT`,
- **Protocol**: `any`,
- **Source**: `MGMT network`,
- **Destination**: `any`.

> [!WARNING]
> To rozwiązanie **tymczasowe**, na czas konfiguracji. Reguła pozwala na cały ruch z VLAN-u MGMT, więc przy konfigurowaniu zapory zastąpię ją regułami zgodnymi z polityką bezpieczeństwa. VLAN-y USERS i SERVERS nie mają na razie żadnych reguł, więc ich ruch jest blokowany.

### 5. Konfiguracja VLAN-ów na switchu

W _Easy Smart Configuration Utility_:

1. Wszedłem w **VLAN** → **802.1Q VLAN** i ustawiłem **802.1Q VLAN Status** na `Enable`.
2. Dla każdego VLAN-u utworzyłem wpis z identyfikatorem z zakresu 1-4094 i przypisałem porty: trunk jako _Tagged_, access jako _Untagged_. Identyfikator musi być taki sam jak **VLAN tag** w OPNsense, a przypisanie portów jest w tabeli w sekcji Konfiguracja końcowa.
3. W **VLAN** → **802.1Q PVID Setting** ustawiłem PVID portów access na ID odpowiedniego VLAN-u (port 7 → 10, port 6 → 20, port 5 → 30).
4. Zmiany zatwierdziłem przyciskiem **Apply**.

Podczas konfiguracji wystąpił problem z tagowaniem po stronie switcha, opisany w sekcji [Problemy i rozwiązania](#problemy-i-rozwiązania).

## Konfiguracja końcowa

```mermaid
flowchart RL
    NET["Sieć nadrzędna (prywatna)"] ---|"WAN: bge0"| FW["OPNsense<br/>HP t730"]
    FW ---|"port 8<br/>LAN: re0<br/>trunk (tagged 10, 20, 30)"| SW["TP-Link TL-SG108E<br/>"]
    SW ---|"port 7, VLAN 10"| MGMT["MGMT<br/>10.10.10.0/24"]
    SW ---|"port 6, VLAN 20"| USERS["USERS<br/>10.10.20.0/24"]
    SW ---|"port 5, VLAN 30"| SERVERS["SERVERS<br/>10.10.30.0/24"]
```

| VLAN ID | Nazwa | Podsieć | Adres OPNsense (brama) | Port trunk (Tagged) | Port access (Untagged) |
|---|---|---|---|---|---|
| 10 | MGMT | `10.10.10.0/24` | `10.10.10.1` | 8 | 7 |
| 20 | USERS | `10.10.20.0/24` | `10.10.20.1` | 8 | 6 |
| 30 | SERVERS | `10.10.30.0/24` | `10.10.30.1` | 8 | 5 |

Zarządzanie switchem: `192.168.1.2/24`, brama `192.168.1.1` (domyślna sieć nieoznakowana, poza VLAN-ami 10, 20 i 30).

## Weryfikacja

Test przeprowadzam na komputerze podłączonym do portu access ze statycznym adresem IP, ponieważ DHCP nie jest jeszcze skonfigurowany.

| Co sprawdzam | Jak | Oczekiwany wynik |
|---|---|---|
| Komunikacja z bramą VLAN-u MGMT | Komputer w porcie 7: IP `10.10.10.x/24`, brama `10.10.10.1`, `ping 10.10.10.1` | Odpowiedź na ping |
| Poprawne tagowanie | **Interfaces** > **Diagnostics** > **ARP Table** w OPNsense | Adres komputera widoczny na interfejsie MGMT |
| Blokada ruchu z VLAN-ów bez reguł | Komputer w porcie 6: IP `10.10.20.x/24`, `ping 10.10.20.1` | Brak odpowiedzi, blokada widoczna w logu zapory |

## Problemy i rozwiązania

### Problem z VLAN na switchu

- **Objaw:** po konfiguracji VLAN na switchu komputer nie komunikował się z OPNsense
- **Przyczyna:** nieustalona. Przypuszczenie: błąd bufora i niepoprawne przeładowanie reguł po zatwierdzeniu konfiguracji (niepotwierdzone).
- **Rozwiązanie:** Wyłączenie i włączenie switcha.

## Screenshots

![Zakładka pozwalająca na tworzenie kopii zapasowych.](../screenshots/OPNsense-VLAN-backup.png)

![Ustawienia IP w Easy Smart Configuration Utility.](../screenshots/OPNsense-VLAN-EasySmartIP.png)

![Tworzenie VLAN w OPNsense.](../screenshots/OPNsense-VLAN-Create.png)
![Przypisywanie VLAN w OPNsense.](../screenshots/OPNsense-VLAN-Assign.png)

![Tymczasowa reguła zapory.](../screenshots/OPNsense-VLAN-TempRule.png)
![Utworzenie VLAN na switchu.](../screenshots/OPNsense-VLAN-switchVLANcreate.png)
![Tabela VLAN na switchu.](../screenshots/OPNsense-VLAN-tabelaVLANnaSwitch.png)
![Tabela PVID na switchu.](../screenshots/OPNsense-VLAN-tabelaPVIDswitch.png)

## Rezultat

Na OPNsense i switchu TL-SG108E skonfigurowałem trzy VLAN-y: MGMT, USERS i SERVERS. Jedyny napotkany problem dotyczył VLAN na switchu i został rozwiązany resetem urządzenia (opis wyżej).

## Uwagi

- Tymczasową regułę dla VLAN-u MGMT trzeba zastąpić regułami zgodnymi z polityką bezpieczeństwa. Do tego czasu VLAN-y USERS i SERVERS pozostają bez reguł, więc ich ruch jest blokowany.
- Switch jest zarządzany z domyślnej sieci nieoznakowanej (`192.168.1.0/24`), a nie z VLAN-u MGMT. Przenieść zarządzanie do MGMT.
- Do zrobienia: poczytać o mechanizmach QoS i je wdrożyć.
- Kolejne kroki: DHCP dla VLAN-ów, DNS i reguły zapory.
