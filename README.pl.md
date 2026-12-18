# Orange FunBox 6 by HTTP

[English documentation](README.md)

Tworzony przez społeczność szablon Zabbix do monitorowania routera Orange FunBox 6 za pomocą jego wewnętrznego API SAH JSON.

**Aktualna wersja:** 1.2.1  
**Format eksportu:** Zabbix 7.0; skrypt v1.2.1 przetestowany na Zabbix 8.0.0 (patrz wyniki testów).  
**Licencja:** MIT

## Funkcjonalności

### Monitorowanie Ethernet

- Automatyczne wykrywanie portów Ethernet (LLD).
- Monitorowanie aktualnej i maksymalnej obsługiwanej prędkości połączenia.
- Monitorowanie stanu połączenia i trybu duplex.
- Wykrywanie obniżonej prędkości połączenia.

### Speedtest WAN

- Automatyczne wykonywanie testów prędkości Internetu bezpośrednio przez router.
- Monitorowanie prędkości pobierania i wysyłania oraz oddzielnych opóźnień w obu kierunkach.
- Konfigurowalne oczekiwane prędkości i progi wydajności.
- Weryfikacja aktualności wyników na podstawie znaczników czasu.
- Ochrona przed uruchomieniem kolejnego testu po wykryciu trwającego pomiaru.
- Wykresy prędkości i opóźnień.

### Monitorowanie GPON

- Monitorowanie mocy optycznej RX i TX.
- Monitorowanie temperatury, napięcia i prądu polaryzacji ONT.
- Monitorowanie stanu połączenia GPON i prędkości łącza optycznego w obu kierunkach.
- Monitorowanie stanu i licznika Rogue ONU.
- Wykrywanie aktywnej wersji oprogramowania ONT.
- Konfigurowalne progi mocy optycznej i temperatury.
- Wykresy mocy optycznej i temperatury ONT.

### Funkcje ogólne

- Konfigurowalne interwały pobierania danych.
- Niezależne monitorowanie dostępności danych Ethernet, GPON i Speedtest.
- Automatyczne logowanie i wylogowywanie z API.
- Optymalizacja zapisu danych.
- Brak konieczności korzystania z SNMP lub dodatkowego agenta na routerze.

## Wymagania

- Router Orange FunBox 6.
- Zabbix 7.0 LTS (wersja bazowa v1.2).
- Dostęp sieciowy z serwera Zabbix do routera.
- Dane logowania administratora FunBoxa.
- Aktywne połączenie GPON do monitorowania parametrów optycznych.

## Instalacja

1. Pobierz plik `zabbix_template_orange_funbox6_v1.2.1.yaml`.
2. Otwórz panel administracyjny Zabbixa.
3. Przejdź do **Data collection → Templates**.
4. Kliknij **Import** i wybierz pobrany plik YAML.
5. Utwórz host dla routera FunBox.
6. Przypisz do hosta szablon **Orange FunBox 6 by HTTP**.
7. Skonfiguruj wymagane makra hosta opisane poniżej.
8. Dostosuj oczekiwane prędkości Internetu do posiadanej usługi.
9. Poczekaj na automatyczne wykrycie portów Ethernet i pierwsze pomiary.
10. Sprawdź pobrane dane w sekcji **Monitoring → Latest data**.

## Aktualizacja z wersji v1.1 lub v1.2

1. Wykonaj kopię zapasową konfiguracji i bazy danych Zabbixa.
2. Pobierz plik YAML w wersji v1.2.1.
3. Przejdź do **Data collection → Templates → Import**.
4. Wybierz nowy plik YAML.
5. Zaznacz opcje **Create new** oraz **Update existing**.
6. Pozostaw opcję **Delete missing** odznaczoną.
7. Sprawdź proponowane zmiany i zatwierdź import.
8. Zweryfikuj istniejące makra hosta oraz dane logowania administratora.
9. Zweryfikuj makra Speedtest i GPON oraz nadpisz adres routera na poziomie hosta, jeśli to konieczne.
10. Sprawdź poprawność pobierania danych.

Nie usuwaj istniejącego szablonu przed aktualizacją.

Wersja 1.2 zachowuje dotychczasowe klucze elementów monitorujących Ethernet oraz konfigurację automatycznego wykrywania portów. Aktualizacja z v1.1 do v1.2 została pomyślnie przetestowana na osobnej instalacji Zabbix 7.0 LTS.

Zachowanie istniejących danych historycznych oraz indywidualnie skonfigurowanych wartości makr hosta nie zostało niezależnie przetestowane podczas aktualizacji.

## Konfiguracja

Poniższe makra można konfigurować lub nadpisywać na poziomie hosta.

### Połączenie z API

| Makro | Wartość domyślna | Opis |
|---|---|---|
| `{$FUNBOX.URL}` | `http://192.168.1.1/ws` | Adres API routera |
| `{$FUNBOX.USER}` | `admin` | Nazwa użytkownika administratora |
| `{$FUNBOX.PASSWORD}` | Brak | Hasło administratora (Secret text) |

Jeżeli router korzysta z innego adresu IP, odpowiednio zmodyfikuj makro `{$FUNBOX.URL}`.

### Ethernet

| Makro | Wartość domyślna | Opis |
|---|---|---|
| `{$FUNBOX.ETHERNET.INTERVAL}` | `15m` | Interwał pobierania danych Ethernet |
| `{$FUNBOX.ETHERNET.NODATA}` | `45m` | Maksymalny dopuszczalny czas bez danych Ethernet |

### Speedtest WAN

| Makro | Wartość domyślna | Opis |
|---|---|---|
| `{$FUNBOX.SPEEDTEST.INTERVAL}` | `1h` | Interwał wykonywania testów prędkości |
| `{$FUNBOX.SPEEDTEST.NODATA}` | `3h` | Maksymalny dopuszczalny czas bez nowych wyników |
| `{$FUNBOX.SPEEDTEST.DOWNLOAD.EXPECTED}` | `600` | Oczekiwana prędkość pobierania w Mbps |
| `{$FUNBOX.SPEEDTEST.UPLOAD.EXPECTED}` | `100` | Oczekiwana prędkość wysyłania w Mbps |
| `{$FUNBOX.SPEEDTEST.THRESHOLD}` | `80` | Minimalna akceptowalna prędkość jako procent oczekiwanej wartości |

Domyślne wartości odpowiadają połączeniu 600/100 Mbps. Dostosuj je do parametrów posiadanej usługi. Przy domyślnej konfiguracji alarm zostanie wygenerowany poniżej 480 Mbps pobierania lub 80 Mbps wysyłania.

Testy prędkości generują ruch sieciowy i mogą tymczasowo wpływać na wydajność połączenia internetowego. Dostosuj częstotliwość testów do swoich potrzeb.

### GPON

| Makro | Wartość domyślna | Opis |
|---|---|---|
| `{$FUNBOX.GPON.INTERVAL}` | `15m` | Interwał pobierania danych GPON |
| `{$FUNBOX.GPON.NODATA}` | `45m` | Maksymalny dopuszczalny czas bez danych GPON |
| `{$FUNBOX.GPON.RX.MIN.WARN}` | `-25` | Próg ostrzegawczy niskiej mocy optycznej RX w dBm |
| `{$FUNBOX.GPON.RX.MIN.CRIT}` | `-27` | Próg krytyczny niskiej mocy optycznej RX w dBm |
| `{$FUNBOX.GPON.TEMP.MAX}` | `70` | Maksymalna akceptowalna temperatura ONT w °C |

Domyślne progi GPON są orientacyjnymi wartościami monitoringu, a nie oficjalnie potwierdzonymi limitami producenta. Dostosuj je do wymagań swojej sieci optycznej. Próg krytyczny RX powinien być niższy od ostrzegawczego.

Podczas zmiany interwałów pobierania danych należy odpowiednio dostosować progi dostępności. Domyślna konfiguracja dopuszcza brak danych przez okres odpowiadający trzem interwałom pomiarowym.

## Monitorowane parametry

### Ethernet

| Parametr | Opis |
|---|---|
| Current link speed | Aktualna wynegocjowana prędkość połączenia w Mbps |
| Maximum link speed | Maksymalna obsługiwana prędkość portu |
| Link status | Connected lub Disconnected |
| Duplex mode | Aktualny tryb duplex |
| API availability | Poprawność pobierania danych Ethernet z API |

### Speedtest WAN

| Parametr | Jednostka |
|---|---|
| Download speed | Mbps |
| Upload speed | Mbps |
| Download latency | ms |
| Upload latency | ms |

Wartości opóźnień są pobierane bezpośrednio z API Speedtest routera. Nie są odpowiednikiem pomiarów ICMP ping.

### GPON

| Parametr | Jednostka lub format |
|---|---|
| Optical RX power | dBm |
| Optical TX power | dBm |
| ONT temperature | °C |
| ONT voltage | V |
| ONT bias current | mA |
| Connection state | Tekst |
| Rogue ONU status | Wartość logiczna (0/1) |
| Rogue ONU count | Licznik |
| Downstream link rate | Mbps |
| Upstream link rate | Mbps |
| Active ONT firmware version | Tekst |
| GPON data availability | Poprawność pobierania danych GPON |

Prędkości łącza GPON reprezentują parametry połączenia optycznego raportowane przez router, a nie rzeczywistą prędkość wykupionej usługi internetowej.

## Alarmy

### Ethernet

| Alarm | Poziom | Warunek |
|---|---|---|
| Reduced link speed | Warning | Aktywne połączenie pracuje poniżej maksymalnej prędkości portu |
| API unavailable | Warning | Brak poprawnego pobrania danych Ethernet przez domyślnie 45 minut |

Odłączone porty nie generują alarmu obniżonej prędkości.

### Speedtest WAN

| Alarm | Poziom | Warunek |
|---|---|---|
| Low download speed | Warning | Pobieranie poniżej skonfigurowanego procentu oczekiwanej prędkości |
| Low upload speed | Warning | Wysyłanie poniżej skonfigurowanego procentu oczekiwanej prędkości |
| No recent speedtest results | Warning | Brak nowego wyniku pobierania przez domyślnie 3 godziny |

### GPON

| Alarm | Poziom | Warunek |
|---|---|---|
| GPON low optical RX power | Warning | RX poniżej -25 dBm i jednocześnie co najmniej -27 dBm (domyślnie) |
| GPON critical optical RX power | High | RX poniżej -27 dBm (domyślnie) |
| GPON high ONT temperature | Warning | Temperatura ONT powyżej domyślnie 70°C |
| GPON connection not operational | High | Stan połączenia inny niż `O5_Operation` |
| GPON rogue ONU detected | Warning | Aktywny stan Rogue ONU |
| GPON data unavailable | Warning | Brak poprawnego pobrania danych GPON przez domyślnie 45 minut |

Warunki alarmu ostrzegawczego i krytycznego mocy optycznej RX wzajemnie się wykluczają przy prawidłowej konfiguracji progów.

## Wykresy

Wersja 1.2 zawiera cztery predefiniowane wykresy:

- FunBox: WAN speedtest
- FunBox: WAN speedtest latency
- FunBox: GPON optical power
- FunBox: GPON ONT temperature

## Optymalizacja zapisu danych

Szablon wykorzystuje trzy niezależne główne elementy monitorujące (master items) oraz elementy zależne (dependent items).

| Moduł | Domyślny interwał pobierania danych |
|---|---|
| Ethernet | 15 minut |
| GPON | 15 minut |
| Speedtest WAN | 1 godzina |

Parametry Ethernet oraz większość parametrów GPON są zapisywane przy zmianie wartości lub raz na godzinę, jeśli pozostają niezmienione. Wyniki Speedtest oraz parametry dostępności danych są zapisywane po każdym poprawnym pomiarze.

- Standardowy okres przechowywania historii: 3 dni.
- Przechowywanie trendów wybranych parametrów liczbowych: 30 dni.
- Historia wersji oprogramowania ONT: 30 dni.
- Zapis niezmienionej wersji oprogramowania ONT: raz na dobę.
- Zapisywanie surowych odpowiedzi API: wyłączone.

Rozwiązanie ogranicza liczbę zbędnych sesji API oraz operacji zapisu do bazy danych, dzięki czemu sprawdza się w środowiskach o ograniczonych zasobach. Rzeczywisty okres przechowywania danych może również zależeć od globalnych ustawień Housekeeping w Zabbixie.

## Bezpieczeństwo

- Hasło administratora jest konfigurowane jako makro typu Secret text.
- Eksportowany szablon nie zawiera danych uwierzytelniających.
- Po pobraniu danych skrypt podejmuje próbę zamknięcia sesji API, również w przypadku wystąpienia błędu.
- Makra Secret text ukrywają hasła w interfejsie Zabbixa, ale nie należy traktować ich jako szyfrowanego magazynu sekretów.
- Komunikacja HTTP nie jest szyfrowana.
- Szablon powinien być używany wyłącznie w zaufanej sieci lokalnej.
- Nie należy udostępniać API administracyjnego routera bezpośrednio w Internecie.

## Środowisko testowe (wersja bazowa v1.2)

- Orange FunBox 6 z aktywnym połączeniem GPON.
- Zabbix 7.0 LTS.
- Fedora Linux 43.
- Kontenery Podman.
- PostgreSQL 16.
- Intel NUC.

### Wyniki testów

| Test | Wynik |
|---|---|
| Monitorowanie i automatyczne wykrywanie portów Ethernet | Pozytywny |
| Pobieranie wyników Speedtest wykonywanego przez router | Pozytywny |
| Pobieranie danych GPON | Pozytywny |
| Całonocny test stabilności monitoringu | Pozytywny |
| Konfigurowalne interwały 15-minutowe | Pozytywny |
| Czysty import na osobnej instalacji Zabbixa | Pozytywny |
| Kompletność zaimportowanego szablonu | Pozytywny |
| Ponowny import bez zmian | Pozytywny |
| Aktualizacja istniejącego szablonu z v1.1 do v1.2 | Pozytywny |
| Symulowane scenariusze działania skryptu Speedtest | 6/6 pozytywnych |

Symulowane scenariusze działania Speedtest obejmują:

- Pierwsze uruchomienie bez wcześniejszych wyników.
- Prawidłowe wykonanie testu.
- Odrzucenie nieaktualnych wyników.
- Obsługę błędu API.
- Obsługę przekroczenia limitu czasu.
- Wykrycie już trwającego testu.

### Walidacja v1.2.1 (18.12.2026)

- Poprawiony skrypt Speedtest zweryfikowano na Orange FunBox 6 z Zabbix 8.0.0, Fedora 44, Podman i PostgreSQL 16: jeden pomiar ręczny i dwa automatyczne zakończyły się poprawnie; wszystkie pięć elementów Speedtest otrzymało dane, a host nie miał elementów Not supported.
- Dziewięć symulowanych scenariuszy JavaScript zakończyło się pozytywnie: brak rekordów, pusty rekord (zera liczbowe i tekstowe), prawidłowy wynik, uszkodzony rekord poprzedni, nieaktualne wyniki, błąd API, przekroczenie czasu i trwający test.
- Plik publikacji zachowuje format eksportu 7.0, wszystkie 43 UUID, klucze i dotychczasowe ustawienia poza skryptem Speedtest. Skrypt jest identyczny z wersją produkcyjną.
- Nie wykonano czystego importu ani aktualizacji z użyciem pliku v1.2.1 na Zabbix 7.0 LTS lub 8.0. Wcześniejsze wyniki v1.2 mają charakter historyczny.

## Znane ograniczenia

- Szablon wykorzystuje wewnętrzne API routera, które może ulec zmianie po aktualizacji oprogramowania.
- Nie testowano kompatybilności z innymi modelami FunBoxa.
- Nie potwierdzono zgodności poza środowiskami i testami opisanymi powyżej.
- Jednostki opóźnień Speedtest oraz niektóre przeliczniki parametrów GPON ustalono na podstawie wartości API i obserwacji interfejsu routera, a nie oficjalnej dokumentacji API.
- Pusty rekord zgłaszany przez fizyczny FunBox przetestowano na Zabbix 8.0.0. Odpowiedź z zerową liczbą rekordów sprawdzono wyłącznie w symulacji.
- Jednoczesne żądania uruchomienia Speedtest mogą nadal powodować konflikty czasowe.
- Nie odtworzono wszystkich warunków alarmowych na fizycznym sprzęcie.
- Zachowanie historii danych podczas aktualizacji szablonu nie zostało niezależnie przetestowane.
- Krótkotrwałe zdarzenia Ethernet lub GPON mogą zostać pominięte pomiędzy pomiarami.
- Alarm obniżonej prędkości może wystąpić również wtedy, gdy podłączone urządzenie celowo obsługuje niższą prędkość Ethernet.
- Liczniki ruchu WAN, czas pracy systemu, publiczny adres IP, parametry Wi-Fi oraz wykrywanie podłączonych urządzeń nie są obecnie obsługiwane.
- Monitorowanie GPON wymaga dostępności odpowiednich danych diagnostycznych w API routera.

## Historia zmian

### v1.2.1

- Naprawiono błąd Speedtest `Invalid previous timestamp: Downstream` występujący, gdy router zgłasza pusty rekord mimo niezerowej liczby wyników.
- Dodano obsługę potwierdzonego niezainicjalizowanego rekordu bez rezygnacji z kontroli błędnych znaczników czasu i świeżości wyników.
- Zachowano oryginalną strukturę eksportu 7.0, UUID, makra, interwały i wykresy.
- Udokumentowano testy fizyczne, symulacje oraz ograniczenia dotyczące testów importu.

### v1.2

- Dodano automatyczne monitorowanie Speedtest WAN wykonywanego przez router.
- Dodano pomiary prędkości i opóźnień pobierania oraz wysyłania.
- Dodano weryfikację aktualności wyników Speedtest.
- Dodano konfigurowalne progi wydajności Internetu.
- Dodano monitorowanie parametrów optycznych GPON i diagnostyki ONT.
- Dodano wykrywanie aktywnej wersji oprogramowania ONT.
- Dodano alarmy stanu i dostępności GPON.
- Dodano cztery predefiniowane wykresy.
- Dodano konfigurowalne interwały pomiarowe i progi dostępności danych.
- Zmieniono domyślny interwał Ethernet z 1 minuty na 15 minut.
- Zoptymalizowano częstotliwość sesji API i zapis danych.
- Pomyślnie przetestowano czysty import, ponowny import oraz aktualizację z v1.1.
- Rozszerzono dokumentację angielską i polską.

### v1.1

- Poprawiono zamykanie sesji API poprzez zastosowanie nagłówka autoryzacji X-Sah-Logout.
- Zoptymalizowano zapisywanie parametrów Ethernet.
- Pierwsze publiczne wydanie szablonu.

## Współtworzenie projektu

Zgłoszenia błędów, propozycje nowych funkcji oraz pull requesty są mile widziane.

Podczas zgłaszania problemów podaj wersję oprogramowania FunBoxa, wersję Zabbixa oraz odpowiednie komunikaty błędów. Nigdy nie udostępniaj haseł, tokenów sesji ani innych poufnych informacji.

## Informacja prawna

Projekt jest niezależną inicjatywą społecznościową. Nie jest powiązany z Orange ani Zabbix i nie posiada ich oficjalnego wsparcia.

Szablon wykorzystuje nieudokumentowane wewnętrzne API routera i jest udostępniany bez gwarancji zgodności z przyszłymi wersjami oprogramowania.

## Licencja

Projekt udostępniany jest na licencji MIT. Szczegóły znajdują się w pliku [LICENSE](LICENSE).
