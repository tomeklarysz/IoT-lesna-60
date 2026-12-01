## Leśna 60

### Hardware

Autor części: Jan Ogiegło

Warstwa sprzętowa obejmuje dobór i zakup mikrokontrolera oraz czujnika ruchu, połączenie elektroniki, a także obudowę i jej montaż na drewnie. Celem było urządzenie, które leży w lesie przy stosie drewna, przez większość czasu śpi i budzi się dopiero wtedy, gdy ktoś poruszy kłodę.

#### Wykorzystane komponenty

| Element | Model | Rola w systemie |
| --- | --- | --- |
| Płytka główna | LILYGO T-SIM7080G-S3 (ESP32-S3-WROOM-1, modem SIMCom SIM7080G, kontroler zasilania AXP2101) | Sterowanie, odczyt czujnika, tryb Deep Sleep, łączność LTE-M / NB-IoT, gniazdo karty SIM |
| Czujnik ruchu | Moduł HW-014 z akcelerometrem ADXL345 (3 osie, I2C/SPI) | Wykrywanie przesunięcia lub wstrząsu kłody i wybudzanie ESP32 przerwaniem |
| Obudowa | Hermetyczna puszka elektryczna o stopniu ochrony IP65, pokrywa na 4 wkręty | Ochrona przed pyłem, deszczem i wilgocią; przykręcona bezpośrednio do kłody |

#### Schemat połączeń

Akcelerometr połączony jest z ESP32-S3 przez I2C. Oba układy pracują na tym samym poziomie logiki, więc nie są potrzebne konwertery poziomów. Pin SDO zwarty do masy ustawia adres I2C czujnika na 0x53.

![schemat-elektroniczny](/IoT-lesna-60/schemat-elektroniczny.jpg)

*Schemat połączeń: spód płytki (lewo), płytka LILYGO T-SIM7080G-S3 (środek), moduł ADXL345 / HW-014 (prawo).*

| Pin ADXL345 (HW-014) | Pin LILYGO T-SIM7080G-S3 | Funkcja |
| --- | --- | --- |
| SDA | IO3 | Linia danych I2C |
| SCL | IO2 | Linia zegara I2C |
| SDO | GND | Wybór adresu I2C = 0x53 |
| CS | IO1 | Stan wysoki na CS wybiera tryb I2C (zamiast SPI) |

#### Obudowa i montaż na drewnie

![physical-setup](/IoT-lesna-60/physical-setup.jpg)

Elektronika zamknięta jest w hermetycznej puszce o stopniu ochrony IP65 z pokrywą przykręcaną czterema wkrętami. Obudowa jest pyłoszczelna i odporna na strugi wody, więc chroni płytkę przed deszczem, rosą i brudem. Ciemny kolor ułatwia jej ukrycie w stosie.

Obudowa jest przykręcona bezpośrednio do kłody drewna, tak aby cały system był sztywno związany z jednym kawałkiem drewna. Akcelerometr porusza się wtedy razem z kłodą: każde jej podniesienie, przesunięcie lub zrzucenie przenosi się na czujnik i wybudza system. Zostało to przetestowane: przy poruszeniu kłody z przykręconą obudową system działa i wykrywa ruch.

Przy montażu ważne jest, by moduł ADXL345 był zamocowany w obudowie na sztywno (bez luzu). Luźny czujnik mógłby drgać sam z siebie i powodować fałszywe alarmy albo tłumić rzeczywisty ruch.

#### Uzasadnienie wyboru sprzętu

- **ESP32-S3 zamiast mikrokomputera.** ESP32 nie uruchamia systemu operacyjnego i ma sprzętowy tryb Deep Sleep z bardzo małym poborem energii. Budzi się niemal natychmiast i od razu wraca do snu.
- **Zintegrowany modem SIM7080G.** Łączność LTE-M / NB-IoT dobrze sprawdza się w lesie, a modem ma własny tryb oszczędzania energii. Płytka ma gotowe gniazdo karty SIM, więc nie trzeba dołączać osobnego modułu komunikacyjnego.
- **ADXL345.** Cyfrowy, 3-osiowy czujnik z wbudowaną funkcją wykrywania aktywności (Activity/Inactivity) i wyjściem przerwania. Sam czuwa nad ruchem przy małym poborze energii, gdy ESP32 śpi, i reaguje dopiero na wyraźne poruszenie kłody.

#### Rozwiązania rozważane, ale niezastosowane

- **Raspberry Pi Zero:** pełny Linux, duży pobór energii nawet w bezczynności i długi rozruch. Bateria wystarczyłaby na bardzo krótko.
- **Płytka Pycom (ESP32 dostępny na uczelni):** znana wada sprzętowa powoduje zwiększony pobór energii w trybie Deep Sleep, co przekreśla pracę bateryjną.
- **MPU-9250:** 9-osiowy czujnik (akcelerometr, żyroskop, magnetometr) projektowany pod drony. Zużywa więcej energii i trudniej go skalibrować, a do wykrywania poruszenia wystarczą 3 osie.

#### Źródła

- [Dokumentacja płytki LILYGO T-SIM7080G-S3](https://github.com/Xinyuan-LilyGO/LilyGo-Modem-Series/tree/main/docs/en/esp32s3/sim7080-s3-standard)
- [Płytka LILYGO T-SIM7080G-S3 (Amazon)](https://www.amazon.pl/dp/B0BW3NN54L)
- [Karta katalogowa ADXL345 (Analog Devices)](https://www.analog.com/media/en/technical-documentation/data-sheets/ADXL345.pdf)
- Akcelerometr ProRock ADXL345 3-Axis Accelerometer I2C/SPI (moduł HW-014)
- [Problem z Deep Sleep na płytkach Pycom (Hackster.io)](https://www.hackster.io/news/the-pycom-deep-sleep-problem-f1042ea1a706)
- Obudowa: hermetyczna puszka elektryczna IP65 zakupiona w serwisie Allegro

### Zasilanie

# Power Dokumentacja

## Parametry ogniwa

Zasilanie: jedno ogniwo Li-ion **Samsung INR18650-35E** w koszyku na płytce, ładowane przez układ PMU płytki.

| Parametr | Wartość |
| --- | --- |
| Pojemność typowa / minimalna | 3450 mAh / 3350 mAh |
| Napięcie nominalne / maks. ładowania | 3,6 V / 4,2 V |
| Napięcie odcięcia | 2,50–2,65 V |
| Pojemność przyjęta do obliczeń (80%) | 2680 mAh |
| Temperatura rozładowania / ładowania | −10…+60 °C / 0…+45 °C |
| Napięcie zmierzone po naładowaniu | 4,15 V (multimetr; odczyt XPowersLib zgodny z dokładnością ok. 10 mV) |

##  Pomiary prądu

Zmierzony prąd snu całego zestawu (ok. 1 mA) jest zbliżony do wartości producenta dla tej płytki (1,1 mA)

| Test | Warunki | Wynik | Szacowany czas pracy |
| --- | --- | --- | --- |
| 1. Ciągłe nadawanie Wi-Fi | stan baterii co 2 s, 2800 s; spadek 99% → 95% | ok. 170 mA średnio | ok. 22–23 h |
| 2. Pełny zestaw (pomiar końcowy) | ADXL345 + modem SIM7080G z wysyłką na serwer | spoczynek 0,975 mA; próbkowanie 34 mA; wysyłanie 120 mA | **ok. 110 dni** (1 wybudzenie na dobę) |

Największą część  energii zużywa prąd spoczynkowy, więc o czasie pracy decyduje sen, a nie liczba alarmów. Algorytm, musiał być dostrajany, aby wybudzenia, były jedynie w momencie prawdziwego alarmu, a nie podczas False Alarm.

##  Kosztorys zasilania

Ceny do uzupełnienia według faktur zakupu. Ładowarka nie jest potrzebna, bo płytka ładuje ogniwo przez USB.

| Element | Cena |
| --- | --- |
| Akumulator Samsung INR18650-35E | 30,- |
| Ładowarka do baterii | 55,- |
| **Razem** | **85,-** |

##  Odrzucone warianty

| Wariant | Powód odrzucenia |
| --- | --- |
| Powerbank | wyłącza się samoczynnie przy bardzo małym poborze w uśpieniu |
| Połączenie równoległe | dodatkowy koszt baterii + koszyka, pojedyncza bateria spełnia wymagania |
| Akumulator | Zbyt duży, aby zmieścić się w małej puszce |

##  Wnioski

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

Leśniczy dostaje push o podejrzeniu kradzieży, a w aplikacji widzi swoje stosy, alarmy i mapę. Nie pisano własnej aplikacji. Użyto [flutter_thingsboard_app](https://github.com/thingsboard/flutter_thingsboard_app) (gałąź `release/1.8.1`, commit [`63bc934`](https://github.com/thingsboard/flutter_thingsboard_app/tree/63bc93420c87188352a27e5d87fce04a222e9e42), Flutter 3.29.0, Android), zgodnej z ThingsBoard CE 4.3 wg [tabeli kompatybilności](https://thingsboard.io/docs/mobile/compatibility/). Cała logika to konfiguracja ThingsBoard. Gotowy APK: [release `app-v0.1.0`](https://github.com/tomeklarysz/IoT-lesna-60/releases/tag/app-v0.1.0).

<img width="200" alt="Alarmy" src="https://github.com/user-attachments/assets/f021e56b-6ba8-4f0f-ad70-5aa94d11e54a" /> <img width="200" alt="Mapa" src="https://github.com/user-attachments/assets/0436bb5d-50a6-44f9-9e87-e498b59fa531" /> <img width="200" alt="Powiadomienie push" src="https://github.com/user-attachments/assets/c9f3e9e5-a700-4d55-a240-953b0f34c85f" />

```mermaid
flowchart TD
    D["Urządzenie ESP32-S3"] -->|"HTTPS POST, event = theft_suspect"| TB["ThingsBoard CE (Azure)"]
    TB -->|"reguła alarmu"| A["Alarm: Podejrzenie kradzieży"]
    A -->|"reguła powiadomień"| F["Firebase Cloud Messaging"]
    F -->|"push"| APP["Aplikacja leśniczego"]
    TB -.->|"dashboardy i alarmy (REST, WebSocket)"| APP
```

#### Aplikacja

1. **Rejestracja (sysadmin):** **Mobile center → Bundles → +**, pakiet `org.thingsboard.app`, OAuth 2.0 wyłączone. Pobrany z kreatora `configs.json` zawiera adres serwera i sekret aplikacji. Te wartości są wkompilowane w aplikację ([`build.gradle#L52`](https://github.com/thingsboard/flutter_thingsboard_app/blob/63bc93420c87188352a27e5d87fce04a222e9e42/android/app/build.gradle#L52)), więc każdy serwer wymaga osobnego buildu.
2. **Push:** projekt w [Firebase](https://firebase.google.com/docs/flutter/setup) i `flutterfire configure` w folderze aplikacji ([inicjalizacja w `main.dart`](https://github.com/thingsboard/flutter_thingsboard_app/blob/63bc93420c87188352a27e5d87fce04a222e9e42/lib/main.dart#L37-L39)). Klucz service account z Firebase wgrać jako sysadmin w **Settings → Notifications → Mobile settings**. Klucz nie trafia do repozytorium.
3. **Build:**
   ```bash
   git clone -b release/1.8.1 https://github.com/thingsboard/flutter_thingsboard_app.git
   cd flutter_thingsboard_app
   fvm use 3.29.0
   fvm flutter build apk --debug --dart-define-from-file configs.json
   ```

#### Leśniczy, alarm i push (tenant)

Utworzono klienta `Nadleśnictwo` z kontem leśniczego i grupą odbiorców powiadomień. Każde urządzenie ma profil `default`, jest przypisane do klienta i ma atrybuty serwerowe `latitude` / `longitude`.

Nazwy zdarzeń uzgodniono z częścią Radio (#31, #34):

| `event` | Znaczenie | Reakcja serwera |
| --- | --- | --- |
| `theft_suspect` | ALG 2: prawdziwy alarm | alarm **Podejrzenie kradzieży** (Critical) i push |
| `false_alarm` | ALG 2: ruch odfiltrowany | tylko zapis |
| `install_test` | zimny start (montaż / restart) | tylko zapis |

Reguła alarmu w profilu `default` ([Alarm rules](https://thingsboard.io/docs/user-guide/alarm-rules/), [TBEL](https://thingsboard.io/docs/user-guide/tbel/)):

```js
return event == "theft_suspect";
```

Reguła w [Notification center](https://thingsboard.io/docs/user-guide/notifications/) wysyła push po utworzeniu alarmu. Kliknięcie w powiadomienie otwiera mapę z tym stosem:

```text
🚨 Podejrzenie kradzieży: ${alarmOriginatorName}
Wykryto przemieszczenie kłód na stosie ${alarmOriginatorName}. Sprawdź lokalizację na mapie i potwierdź alarm w aplikacji.
```

Kolejny alarm z tego samego stosu powstaje dopiero po wyczyszczeniu poprzedniego (**Clear**).

#### Dashboardy

Dolne zakładki aplikacji (**Mobile center → bundle → Layout**):
- **Moje stosy**: home dashboard klienta z ukrytym paskiem,
- **Alarmy**: wbudowana strona aplikacji,
- **Mapa**: strona Custom `/dashboard/<id>` ([trasa](https://github.com/thingsboard/flutter_thingsboard_app/blob/63bc93420c87188352a27e5d87fce04a222e9e42/lib/config/routes/v2/routes_config/routes/dashboard_routes.dart#L36-L42)) ze znacznikami z `latitude` / `longitude`,
- **Profil**.

Tabela „Moje stosy” pokazuje status, baterię, ostatni kontakt i ostatnie zdarzenie. Czytelne wartości dają funkcje komórek (**Use cell content function**):

```js
// active
return (value === true || value === 'true') ? '🟢 Aktywny' : '🔴 Brak kontaktu';
// lastActivityTime
return value ? new Date(Number(value)).toLocaleString('pl-PL') : '—';
// event
var map = { theft_suspect: '🚨 Podejrzenie kradzieży', false_alarm: 'Ruch odfiltrowany', install_test: '✅ Zamontowano / restart' };
return value ? (map[value] || value) : '—';
```

Test bez urządzenia ([HTTP API](https://thingsboard.io/docs/reference/http-api/)):

```bash
curl -X POST "https://lesna-60.swedencentral.cloudapp.azure.com/api/v1/<TOKEN>/telemetry" -H "Content-Type: application/json" -d '{"event":"theft_suspect"}'
```

#### Rozważane, ale niewdrożone

- **Własna aplikacja**: logowanie, push i mapy trzeba by pisać od zera. Gotowa aplikacja wymaga tylko konfiguracji serwera.
- **Osobny kanał powiadomień dla alarmów**: aplikacja ma jeden kanał `general` ([`notification_service.dart`](https://github.com/thingsboard/flutter_thingsboard_app/blob/63bc93420c87188352a27e5d87fce04a222e9e42/lib/utils/services/notification_service.dart#L140-L145)), więc push nie omija trybu cichego. Zmiana wymaga forka.
- **Alarmy niskiej baterii i braku kontaktu**: urządzenie nie wysyła `battery` i nie ma heartbeatu (#36).
- **Alarm „Awaria czujnika”** (`event: "fault"`): zaproponowany w #36, nie ma go w firmware.
- **Lokalizacja z GPS albo wpisywana przez leśniczego**: na razie lokalizację wpisuje się ręcznie w panelu.
- **iOS**: wymaga Maca i konta Apple Developer.

#### Źródła

[flutter_thingsboard_app](https://github.com/thingsboard/flutter_thingsboard_app), [ThingsBoard Mobile](https://thingsboard.io/docs/mobile/getting-started/), [Device profiles](https://thingsboard.io/docs/user-guide/device-profiles/), [Alarmy](https://thingsboard.io/docs/user-guide/alarms/), [Dashboards](https://thingsboard.io/docs/user-guide/ui/dashboards/), [Customers](https://thingsboard.io/docs/user-guide/ui/customers/), [Firebase Cloud Messaging](https://firebase.google.com/docs/cloud-messaging), [FVM](https://fvm.app/documentation/getting-started/installation)
