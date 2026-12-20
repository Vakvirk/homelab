# 01 - Instalacja i konfiguracja początkowa

## Cel

Zainstalowanie i wstępna konfiguracja zapory sieciowej OPNsense na dedykowanym urządzeniu.

## Środowisko

| Element | Wartość |
|---|---|
| System | OPNsense 26.7 |
| Urządzenie docelowe | HP t730 Thin Client |
| RAM | 8GB DDR3 |
| Dysk | 32GB |
| Stacja robocza | Laptop z Linux Mint (dostęp do internetu, przygotowanie nośnika) |

## Wykonanie

### 1. Przygotowanie nośnika instalacyjnego

Obraz instalacyjny pobrałem ze strony [OPNsense](https://opnsense.org/download/). Dostępne są cztery typy obrazów:

- `vga` - USB instalacyjne dla urządzenia obsługiwanego bezpośrednio (monitor i klawiatura),
- `dvd` - płyta DVD lub obraz dla maszyn wirtualnych,
- `serial` - USB instalacyjne dla urządzenia obsługiwanego przez port szeregowy,
- `nano` - lekki, wstępnie przygotowany obraz zapisywany bezpośrednio na nośniku docelowym (np. karcie SD), przeznaczony do instalacji embedded.

Wybrałem obraz `vga`, ponieważ t730 podłączam bezpośrednio do monitora i klawiatury. Nośnik przygotowałem aplikacją USB Image Writer na Linux Mint.

### 2. Pierwsze uruchomienie

Po uruchomieniu z nośnika system startuje w trybie live i prosi o skonfigurowanie LAGG i VLAN oraz o przypisanie interfejsów sieciowych. LAGG i VLAN można skonfigurować później w interfejsie graficznym, a interfejsy mogą zostać przypisane automatycznie.

Gdy system wyświetli monit logowania, należy użyć danych instalatora:

- login: `installer`
- hasło: `opnsense`

Połączenie jest możliwe również przez SSH na adres `192.168.1.1`.

### 3. Instalacja

1. **Układ klawiatury.**
2. **System plików: ZFS lub UFS.**
   - ZFS to zaawansowany system plików z mechanizmami integralności danych. Wymaga więcej RAM-u i miejsca na dysku.
   - UFS to klasyczny system plików z rodziny BSD.
   - ZFS jest dobrym wyborem w większości zastosowań. UFS ma sens przy bardzo słabym sprzęcie (≤ 2 GB RAM, < 32 GB dysku).
   - **Mój wybór: ZFS**, ponieważ parametry t730 (patrz tabela w sekcji Środowisko) przekraczają te progi.
3. **Partycjonowanie.** Przy jednym dysku wybiera się `stripe`, a przy wielu dyskach można skonfigurować mirroring lub RAID. Po wyborze dysku następuje formatowanie i instalacja. Użyłem `stripe` (jeden dysk).
4. **Zmiana hasła roota.** Domyślne hasło trzeba zmienić już na tym etapie.

### 4. Konfiguracja wstępna (kreator)

Po instalacji i restarcie urządzenia kreator konfiguracji jest dostępny w interfejsie graficznym pod adresem `192.168.1.1`. Wybrane ustawienia:

- **Nazwa hosta, język, strefa czasowa i domena.** Zostawiłem domyślną domenę `.internal`. Domena `.local` jest niewskazana, bo powoduje konflikty z mDNS. Ważne jest też wybranie właściwej strefy czasowej.
- **Połączenia z sieci prywatnych na interfejsie WAN: zezwolone** (patrz uwaga poniżej).
- **Serwer DHCP na interfejsie LAN: wyłączony.** Usługi sieciowe konfiguruję osobno w kolejnych modułach.
- **Optymalizacja pod Multi-WAN: wyłączona.**
- **Automatyczna rejestracja DHCP/DNS: wyłączona.**
- **Ustawienia DNS: domyślne.**

> [!WARNING]
> Zezwolenie na ruch z sieci prywatnych (RFC 1918) na interfejsie WAN to ustawienie **tymczasowe**. Jest potrzebne tylko dlatego, że zapora stoi obecnie w sieci prywatnej. Po podłączeniu do prawdziwego łącza (publiczny adres IP) blokowanie sieci prywatnych na WAN trzeba włączyć z powrotem.

Po wstępnej konfiguracji zaktualizowałem system: na ekranie **Dashboard** wybrałem **Check for updates**, a następnie **Update**.

### 5. Serwer NTP

Domyślne serwery NTP okazały się niedostępne dla zapory (szczegóły w sekcji [Problemy i rozwiązania](#problemy-i-rozwiązania)), więc zmieniłem pulę serwerów:

1. Przejdź do **Services** → **Network Time** → **General**.
2. Dodaj serwery udostępniane przez Główny Urząd Miar: `tempus1.gum.gov.pl` i `tempus2.gum.gov.pl`.
3. W zakładce **Services** → **Network Time** → **Status** sprawdź, czy pojawił się aktywny peer (*Active Peer*). Może to potrwać kilka minut.
4. Jeżeli peer jest aktywny, a czas w GUI wciąż jest nieprawidłowy, uruchom urządzenie ponownie.

## Konfiguracja końcowa

| Parametr | Wartość |
|---|---|
| Interfejs LAN | Broadcom, `bge0` |
| Interfejs WAN | wbudowany, `re0` |
| System plików | ZFS (`stripe`, jeden dysk) |
| Domena | `.internal` (domyślna) |
| DHCP na LAN | wyłączony |
| Ruch z sieci prywatnych na WAN | dozwolony (tymczasowo) |
| Serwery NTP | `tempus1.gum.gov.pl`, `tempus2.gum.gov.pl` |

## Weryfikacja

| Co sprawdziłem | Jak | Wynik |
|---|---|---|
| Dostęp do GUI | Przeglądarka, `https://192.168.1.1` | Panel logowania dostępny |
| Aktualizacja systemu | **Dashboard** → **Check for updates** → **Update** | Aktualizacja zakończona |
| Synchronizacja czasu | **Services** → **Network Time** → **Status** | *Active Peer* widoczny |
| Poprawność czasu | Zegar na dashboardzie vs. czas rzeczywisty | Zgodny po restarcie |

## Problemy i rozwiązania

### Przesunięty czas systemowy

- **Objaw:** czas systemowy pokazywany w GUI był przesunięty o kilka godzin, mimo wybranej poprawnej strefy czasowej.
- **Przyczyna:** zapora nie mogła połączyć się z domyślnymi serwerami NTP, więc czas nie był synchronizowany.
- **Rozwiązanie:** zmiana puli serwerów na `tempus1.gum.gov.pl` i `tempus2.gum.gov.pl` (patrz [krok 5](#5-serwer-ntp)). Gdy status pokazał aktywnego peera, a czas nadal był błędny, pomógł restart urządzenia.

## Screenshots

![Okno widoczne po pierwszym zalogowaniu do interfejsu graficznego.](../screenshots/OPNsense-conf-wizard.png "Okno widoczne po pierwszym zalogowaniu do interfejsu graficznego.")

![Konfiguracja podstawowa.](../screenshots/OPNsense-conf-general.png "Konfiguracja podstawowa.")

![Dashboard po zainstalowaniu.](../screenshots/OPNsense-dashboard.png "Dashboard po zainstalowaniu.")

![Okno puli serwerów NTP.](../screenshots/OPNsense-conf-NTP.png "Okno puli serwerów NTP.")

## Rezultat

OPNsense 26.7 został zainstalowany na HP t730 i wstępnie skonfigurowany. Interfejs graficzny jest dostępny, system jest zaktualizowany, a czas synchronizuje się z serwerami GUM. Jedyny napotkany problem dotyczył synchronizacji czasu (opis wyżej).

## Uwagi

- Blokowanie sieci prywatnych na WAN trzeba przywrócić przy podłączeniu do publicznego łącza.
- Kolejne kroki: VLAN, DNS, DHCP, NAT i reguły zapory.
