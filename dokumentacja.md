## Leśna 60

### Hardware

### Zasilanie

# Power Dokumentacja

## 1. Parametry ogniwa

Zasilanie: jedno ogniwo Li-ion **Samsung INR18650-35E** w koszyku na płytce, ładowane przez układ PMU płytki.

| Parametr | Wartość |
| --- | --- |
| Pojemność typowa / minimalna | 3450 mAh / 3350 mAh |
| Napięcie nominalne / maks. ładowania | 3,6 V / 4,2 V |
| Napięcie odcięcia | 2,50–2,65 V |
| Pojemność przyjęta do obliczeń (80%) | 2680 mAh |
| Temperatura rozładowania / ładowania | −10…+60 °C / 0…+45 °C |
| Napięcie zmierzone po naładowaniu | 4,15 V (multimetr; odczyt XPowersLib zgodny z dokładnością ok. 10 mV) |

## 2. Pomiary prądu

Zmierzony prąd snu całego zestawu (ok. 1 mA) jest zbliżony do wartości producenta dla tej płytki (1,1 mA)

| Test | Warunki | Wynik | Szacowany czas pracy |
| --- | --- | --- | --- |
| 1. Ciągłe nadawanie Wi-Fi | stan baterii co 2 s, 2800 s; spadek 99% → 95% | ok. 170 mA średnio | ok. 22–23 h |
| 2. Pełny zestaw (pomiar końcowy) | ADXL345 + modem SIM7080G z wysyłką na serwer | spoczynek 0,975 mA; próbkowanie 34 mA; wysyłanie 120 mA | **ok. 110 dni** (1 wybudzenie na dobę) |

Największą część  energii zużywa prąd spoczynkowy, więc o czasie pracy decyduje sen, a nie liczba alarmów. Algorytm, musiał być dostrajany, aby wybudzenia, były jedynie w momencie prawdziwego alarmu, a nie podczas False Alarm.

## 3. Kosztorys zasilania

Ceny do uzupełnienia według faktur zakupu. Ładowarka nie jest potrzebna, bo płytka ładuje ogniwo przez USB.

| Element | Cena |
| --- | --- |
| Akumulator Samsung INR18650-35E | 30,- |
| Ładowarka do baterii | 55,- |
| **Razem** | **85,-** |

## 4. Odrzucone warianty

| Wariant | Powód odrzucenia |
| --- | --- |
| Powerbank | wyłącza się samoczynnie przy bardzo małym poborze w uśpieniu |
| Połączenie równoległe | dodatkowy koszt baterii + koszyka, pojedyncza bateria spełnia wymagania |
| Akumulator | Zbyt duży, aby zmieścić się w małej puszce |

## 5. Wnioski

- Zestaw działa ok. 110 dni na jednym ogniwie przy 1 wybudzeniu na dobę, jak podaje producent, czas ten zimą może odbiegać od uzyskanego podczas pomiarów.
- Głównym ograniczeniem jest prąd snu płytki (ok. 1 mA), nie łączność ani liczba alarmów.
- Możliwym wydłużeniem czasu pracy płytki może być zastosowanie panelu słonecznego. Ten wariant nie został przetestowany na ten moment. Może być etapem dalszych badań/rozwijania projektu.


### Radio

Urządzenie wysyła pojedyncze zdarzenia przez LTE-M w sieci Orange, po HTTPS, do ThingsBoard na Azure. Modem jest włączany tylko na czas wysyłki.

## Architektura łączności

![radio-image](/IoT-lesna-60/radio-image.png)

ESP32-S3 steruje modemem SIM7080G przez UART, a PMU włącza zasilanie modemu tylko na czas wysyłki.

## Wybór łączności

Wybrano LTE-M, bo modem jest już na płytce i nie trzeba stawiać własnych bramek.

| Opcja | Plusy | Minusy | Koszt | Decyzja |
| --- | --- | --- | --- | --- |
| **LTE-M** | Modem na płytce; bez bramek; Orange deklaruje LTE-M w całym kraju w paśmie 800 MHz | Abonament lub opłata za dane; zasięg w lesie niezweryfikowany | Dane ok. €0,000035 za zdarzenie; anteny ok. 25–40 zł | **Wybrana** |
| NB-IoT | Ten sam modem; lepsza penetracja sygnału | 1NCE podaje brak NB-IoT w Polsce; dane T-Mobile o 94% kraju są z 2020 r. | Jak LTE-M | Niewybrana - niepewny zasięg |
| Satelita | Działa na otwartych polanach | Płytka nie obsługuje; korony drzew zasłaniają niebo; drogie moduły | RockBLOCK 9704 ok. 280 USD + abonament; Astronode S ok. 300 zł | Odrzucona |
| LoRa / LoRaWAN | Tanie, mały pobór, jedna bramka na wiele urządzeń, brak abonamentu | Zasięg ok. 800–1000 m; bramki potrzebują internetu; rozproszone stosy = wiele bramek | Moduł radiowy + bramka; cen brak | Alternatywa dla stosów skupionych |
| GSM / 2G | - | SIM7080G nie obsługuje | - | Niemożliwa |
| Wi-Fi | Używane w testach na biurku | Brak sieci w lesie | - | Tylko testy |

## Karta SIM i sieć

- Karta M2M SimBase, APN `simbase`
- Sieć Orange LTE-M, pasmo B20, jako roaming. W trybie automatycznym rejestracja jest odrzucana, więc operator jest wymuszany komendą `AT+COPS=1,2,"26003"`

## Konfiguracja modemu

| Etap | Komenda AT | Co robi |
| --- | --- | --- |
| Start | `AT` | Sprawdza, czy modem odpowiada. |
|  | `AT+CPIN?` | Sprawdza, czy karta SIM jest gotowa. |
| Radio | `AT+CFUN=0` | Wyłącza radio na czas konfiguracji. |
|  | `AT+CNMP=38` | Ustawia tryb tylko LTE. |
|  | `AT+CMNB=1` | Ustawia tylko LTE-M (Cat-M). |
|  | `AT+CGDCONT` | Ustawia APN dla połączenia danych. |
|  | `AT+CNCFG` | Ustawia APN dla wbudowanego stosu IP modemu. |
|  | `AT+CFUN=1` | Włącza radio z nowymi ustawieniami. |
| Rejestracja | `AT+COPS=1,2,"26003"` | Wymusza rejestrację w sieci Orange. |
|  | `AT+CEREG?` | Sprawdza, czy modem jest zarejestrowany w sieci. |
|  | `AT+CSQ` | Odczytuje siłę sygnału. |
| Dane | `AT+CNACT=0,1` | Włącza transmisję danych i pobiera adres IP. |
| HTTPS | `AT+CSSLCFG` | Ustawia wersję TLS i nazwę serwera. |
|  | `AT+SHSSL` | Włącza szyfrowanie TLS dla połączenia HTTP. |
|  | `AT+SHCONF` | Ustawia adres serwera i rozmiary buforów. |
|  | `AT+SHCONN` | Łączy się z serwerem. |
|  | `AT+SHAHEAD` | Dodaje nagłówek `Content-Type: application/json`. |
|  | `AT+SHBOD` | Wgrywa treść zapytania w JSON. |
|  | `AT+SHREQ` | Wysyła zapytanie POST i zwraca kod odpowiedzi. |
|  | `AT+SHDISC` | Zamyka połączenie z serwerem. |
| Koniec | `AT+CPOWD=1` | Wyłącza modem przed odcięciem zasilania. |

## Wysyłka

1. Wybudzenie ruchem albo zimny start.
2. Włączenie zasilania modemu i rejestracja w sieci, maksymalnie 180 s.
3. HTTPS POST do ThingsBoard z ramką `{"event": "..."}`, gdzie event to `theft_suspect`, `false_alarm` albo `install_test`. Maksymalnie 2 próby.
4. `AT+CPOWD=1`, odłączenie zasilania modemu i deep sleep, także po błędzie.

Wybraliśmy HTTPS zamiast MQTT, bo urządzenie i tak rozłącza się i zasypia po każdej wysyłce.

## Koszt transmisji

Jedno zapytanie HTTPS to ok. 7 kB. Przy stawce SimBase €0,005/MB jedno zdarzenie kosztuje ok. €0,000035, a rok z jednym zdarzeniem dziennie ok. €0,013 na urządzenie.


### Algorytm

### Backend

### UI & UX
