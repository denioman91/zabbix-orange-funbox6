# Orange FunBox 6 by HTTP

[English documentation](README.md)

Szablon Zabbix do monitorowania routera Orange FunBox 6 za pomocą jego wewnętrznego API SAH JSON.

**Aktualna wersja:** 1.1  
**Kompatybilność:** Zabbix 7.0 LTS  
**Licencja:** MIT

## Funkcjonalności

- Automatyczne wykrywanie portów Ethernet (LLD).
- Monitorowanie aktualnej prędkości połączenia.
- Monitorowanie maksymalnej obsługiwanej prędkości portów.
- Monitorowanie stanu połączenia.
- Monitorowanie trybu duplex.
- Wykrywanie obniżonej prędkości połączenia.
- Monitorowanie dostępności API.
- Automatyczne logowanie i wylogowywanie z API.
- Optymalizacja zapisu danych.
- Brak konieczności korzystania z SNMP lub dodatkowego agenta na routerze.

## Wymagania

- Router Orange FunBox 6.
- Zabbix 7.0 LTS.
- Dostęp sieciowy z serwera Zabbix do routera.
- Dane logowania administratora FunBoxa.

## Instalacja

1. Pobierz plik `zabbix_template_orange_funbox6_v1.1.yaml`.
2. Otwórz panel administracyjny Zabbixa.
3. Przejdź do **Data collection → Templates**.
4. Kliknij **Import** i wybierz pobrany plik YAML.
5. Utwórz host dla routera FunBox.
6. Przypisz do hosta szablon **Orange FunBox 6 by HTTP**.
7. Skonfiguruj makra hosta.
8. Poczekaj na automatyczne wykrycie portów Ethernet.

## Konfiguracja

Na poziomie hosta skonfiguruj następujące makra:

| Makro | Wartość domyślna | Opis |
|---|---|---|
| `{$FUNBOX.URL}` | `http://192.168.1.1/ws` | Adres API routera |
| `{$FUNBOX.USER}` | `admin` | Nazwa użytkownika |
| `{$FUNBOX.PASSWORD}` | Brak | Hasło administratora (Secret text) |

Jeżeli router korzysta z innego adresu IP, odpowiednio zmodyfikuj makro `{$FUNBOX.URL}`.

## Monitorowane parametry

| Parametr | Opis |
|---|---|
| Current link speed | Aktualna prędkość połączenia w Mbps |
| Maximum link speed | Maksymalna obsługiwana prędkość portu |
| Link status | Stan połączenia |
| Duplex mode | Aktualny tryb duplex |
| API availability | Poprawność pobierania danych z API |

## Alarmy

### Reduced link speed

Poziom: Warning

Alarm jest generowany, gdy aktywne połączenie Ethernet pracuje z prędkością niższą niż maksymalna obsługiwana przez port.

Odłączone porty nie generują tego alarmu.

### API unavailable

Poziom: Warning

Alarm jest generowany, gdy przez pięć minut nie uda się poprawnie pobrać danych z API.

## Optymalizacja zapisu danych

Router jest odpytywany co minutę przez jeden główny element monitorujący.

Parametry portów Ethernet są zapisywane przy zmianie wartości lub raz na godzinę, jeśli pozostają niezmienione.

- Przechowywanie historii: 3 dni.
- Przechowywanie trendów prędkości: 30 dni.
- Zapisywanie surowych odpowiedzi API: wyłączone.

Rozwiązanie ogranicza zbędne operacje zapisu do bazy danych i sprawdza się w środowiskach o ograniczonych zasobach.

## Bezpieczeństwo

- Hasło administratora jest konfigurowane jako makro typu Secret text.
- Eksportowany szablon nie zawiera danych uwierzytelniających.
- Po pobraniu danych skrypt wywołuje procedurę zamknięcia sesji API.
- Komunikacja HTTP nie jest szyfrowana.
- Makro Secret text ukrywa hasło w interfejsie, ale nie zapewnia szyfrowania komunikacji.
- Szablon powinien być używany wyłącznie w zaufanej sieci lokalnej.
- Nie należy udostępniać API administracyjnego routera bezpośrednio w Internecie.

## Środowisko testowe

- Orange FunBox 6.
- Zabbix 7.0 LTS.
- Fedora Linux 43.
- Kontenery Podman.
- Intel NUC.

## Znane ograniczenia

- Szablon wykorzystuje wewnętrzne API routera, które może ulec zmianie po aktualizacji oprogramowania.
- Nie testowano kompatybilności z innymi modelami FunBoxa.
- Nie zweryfikowano działania z innymi wersjami Zabbixa.
- Nie przeprowadzono jeszcze testu importu na osobnej instalacji Zabbixa.
- Statystyki połączenia internetowego, parametry Wi-Fi oraz parametry sygnału optycznego nie są obecnie monitorowane.
- Alarm obniżonej prędkości może wystąpić również wtedy, gdy podłączone urządzenie obsługuje niższą prędkość Ethernet.

## Historia zmian

### v1.1

- Poprawiono zamykanie sesji API poprzez zastosowanie nagłówka autoryzacji X-Sah-Logout.
- Zoptymalizowano zapisywanie parametrów Ethernet.
- Pierwsze publiczne wydanie szablonu.

## Współtworzenie projektu

Zgłoszenia błędów, propozycje nowych funkcji oraz pull requesty są mile widziane.

Podczas zgłaszania problemów podaj wersję oprogramowania FunBoxa oraz wersję Zabbixa. Nigdy nie udostępniaj haseł, tokenów sesji ani innych poufnych informacji.

## Informacja prawna

Projekt jest niezależną inicjatywą społecznościową. Nie jest powiązany z Orange ani Zabbix i nie posiada ich oficjalnego wsparcia.

## Licencja

Projekt udostępniany jest na licencji MIT. Szczegóły znajdują się w pliku [LICENSE](LICENSE).
