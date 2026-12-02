# Leśna 60

## Hardware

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

![schemat-elektroniczny](schemat-elektroniczny.jpg)

*Schemat połączeń: spód płytki (lewo), płytka LILYGO T-SIM7080G-S3 (środek), moduł ADXL345 / HW-014 (prawo).*

| Pin ADXL345 (HW-014) | Pin LILYGO T-SIM7080G-S3 | Funkcja |
| --- | --- | --- |
| SDA | IO3 | Linia danych I2C |
| SCL | IO2 | Linia zegara I2C |
| SDO | GND | Wybór adresu I2C = 0x53 |
| CS | IO1 | Stan wysoki na CS wybiera tryb I2C (zamiast SPI) |

#### Obudowa i montaż na drewnie

![physical-setup](physical-setup.jpg)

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

## Zasilanie

#### Parametry ogniwa

Zasilanie: jedno ogniwo Li-ion **Samsung INR18650-35E** w koszyku na płytce, ładowane przez układ PMU płytki.

| Parametr | Wartość |
| --- | --- |
| Pojemność typowa / minimalna | 3450 mAh / 3350 mAh |
| Napięcie nominalne / maks. ładowania | 3,6 V / 4,2 V |
| Napięcie odcięcia | 2,50–2,65 V |
| Pojemność przyjęta do obliczeń (80%) | 2680 mAh |
| Temperatura rozładowania / ładowania | −10…+60 °C / 0…+45 °C |
| Napięcie zmierzone po naładowaniu | 4,15 V (multimetr; odczyt XPowersLib zgodny z dokładnością ok. 10 mV) |

####  Pomiary prądu

Zmierzony prąd snu całego zestawu (ok. 1 mA) jest zbliżony do wartości producenta dla tej płytki (1,1 mA)

| Test | Warunki | Wynik | Szacowany czas pracy |
| --- | --- | --- | --- |
| 1. Ciągłe nadawanie Wi-Fi | stan baterii co 2 s, 2800 s; spadek 99% → 95% | ok. 170 mA średnio | ok. 22–23 h |
| 2. Pełny zestaw (pomiar końcowy) | ADXL345 + modem SIM7080G z wysyłką na serwer | spoczynek 0,975 mA; próbkowanie 34 mA; wysyłanie 120 mA | **ok. 110 dni** (1 wybudzenie na dobę) |

Największą część  energii zużywa prąd spoczynkowy, więc o czasie pracy decyduje sen, a nie liczba alarmów. Algorytm, musiał być dostrajany, aby wybudzenia, były jedynie w momencie prawdziwego alarmu, a nie podczas False Alarm.

####  Kosztorys zasilania

Ceny do uzupełnienia według faktur zakupu. Ładowarka nie jest potrzebna, bo płytka ładuje ogniwo przez USB.

| Element | Cena |
| --- | --- |
| Akumulator Samsung INR18650-35E | 30,- |
| Ładowarka do baterii | 55,- |
| **Razem** | **85,-** |

####  Odrzucone warianty

| Wariant | Powód odrzucenia |
| --- | --- |
| Powerbank | wyłącza się samoczynnie przy bardzo małym poborze w uśpieniu |
| Połączenie równoległe | dodatkowy koszt baterii + koszyka, pojedyncza bateria spełnia wymagania |
| Akumulator | Zbyt duży, aby zmieścić się w małej puszce |

####  Wnioski

- Zestaw działa ok. 110 dni na jednym ogniwie przy 1 wybudzeniu na dobę, jak podaje producent, czas ten zimą może odbiegać od uzyskanego podczas pomiarów.
- Głównym ograniczeniem jest prąd snu płytki (ok. 1 mA), nie łączność ani liczba alarmów.
- Możliwym wydłużeniem czasu pracy płytki może być zastosowanie panelu słonecznego. Ten wariant nie został przetestowany na ten moment. Może być etapem dalszych badań/rozwijania projektu.


## Radio

Urządzenie wysyła pojedyncze zdarzenia przez LTE-M w sieci Orange, po HTTPS, do ThingsBoard na Azure. Modem jest włączany tylko na czas wysyłki.

#### Architektura łączności

![radio-image](radio-image.png)

ESP32-S3 steruje modemem SIM7080G przez UART, a PMU włącza zasilanie modemu tylko na czas wysyłki.

#### Wybór łączności

Wybrano LTE-M, bo modem jest już na płytce i nie trzeba stawiać własnych bramek.

| Opcja | Plusy | Minusy | Koszt | Decyzja |
| --- | --- | --- | --- | --- |
| **LTE-M** | Modem na płytce; bez bramek; Orange deklaruje LTE-M w całym kraju w paśmie 800 MHz | Abonament lub opłata za dane; zasięg w lesie niezweryfikowany | Dane ok. €0,000035 za zdarzenie; anteny ok. 25–40 zł | **Wybrana** |
| NB-IoT | Ten sam modem; lepsza penetracja sygnału | 1NCE podaje brak NB-IoT w Polsce; dane T-Mobile o 94% kraju są z 2020 r. | Jak LTE-M | Niewybrana - niepewny zasięg |
| Satelita | Działa na otwartych polanach | Płytka nie obsługuje; korony drzew zasłaniają niebo; drogie moduły | RockBLOCK 9704 ok. 280 USD + abonament; Astronode S ok. 300 zł | Odrzucona |
| LoRa / LoRaWAN | Tanie, mały pobór, jedna bramka na wiele urządzeń, brak abonamentu | Zasięg ok. 800–1000 m; bramki potrzebują internetu; rozproszone stosy = wiele bramek | Moduł radiowy + bramka; cen brak | Alternatywa dla stosów skupionych |
| GSM / 2G | - | SIM7080G nie obsługuje | - | Niemożliwa |
| Wi-Fi | Używane w testach na biurku | Brak sieci w lesie | - | Tylko testy |

#### Karta SIM i sieć

- Karta M2M SimBase, APN `simbase`
- Sieć Orange LTE-M, pasmo B20, jako roaming. W trybie automatycznym rejestracja jest odrzucana, więc operator jest wymuszany komendą `AT+COPS=1,2,"26003"`

#### Konfiguracja modemu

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

#### Wysyłka

1. Wybudzenie ruchem albo zimny start.
2. Włączenie zasilania modemu i rejestracja w sieci, maksymalnie 180 s.
3. HTTPS POST do ThingsBoard z ramką `{"event": "..."}`, gdzie event to `theft_suspect`, `false_alarm` albo `install_test`. Maksymalnie 2 próby.
4. `AT+CPOWD=1`, odłączenie zasilania modemu i deep sleep, także po błędzie.

Wybraliśmy HTTPS zamiast MQTT, bo urządzenie i tak rozłącza się i zasypia po każdej wysyłce.

#### Koszt transmisji

Jedno zapytanie HTTPS to ok. 7 kB. Przy stawce SimBase €0,005/MB jedno zdarzenie kosztuje ok. €0,000035, a rok z jednym zdarzeniem dziennie ok. €0,013 na urządzenie.


## Algorytm

Autor części: Karol Arabasz

Oprogramowanie składa się z dwóch algorytmów. **Algorytm 1** odpowiada za oszczędzanie energii: ESP32 śpi w trybie Deep Sleep, a ruchu pilnuje sam ADXL345, który go wybudza. **Algorytm 2** uruchamia się po wybudzeniu i odróżnia prawdziwe poruszenie kłody od fałszywego alarmu. Po każdym wybudzeniu program wykonuje się raz w `setup()` i wraca do snu.

```mermaid
flowchart LR
    A["ALG 1: Deep Sleep"] -->|"ruch kłody"| B["ALG 2: prawdziwy czy fałszywy alarm?"]
    B --> C["Kalibracja pozycji"]
    C --> A
```

#### Środowisko i biblioteki

Wymagane biblioteki: **Adafruit ADXL345**, **Adafruit Unified Sensor** i **XPowersLib**.
```cpp
#include <Wire.h>
#include <Adafruit_Sensor.h>
#include <Adafruit_ADXL345_U.h>
#include "esp_sleep.h"
#include "driver/gpio.h"

#define XPOWERS_CHIP_AXP2101
#include "XPowersLib.h"

Adafruit_ADXL345_Unified accel = Adafruit_ADXL345_Unified(12345);

const int PIN_SDA = 3;
const int PIN_SCL = 2;
const int PIN_CS  = 1;

const int PIN_WAKE    = 10;
const int PMU_I2C_SDA = 15;
const int PMU_I2C_SCL = 7;
XPowersPMU PMU;
```

#### Parametry

```cpp
// --- Algorytm 1: czuwanie / wybudzenie
const float WAKE_THRESHOLD_G      = 0.10f;  // próg wybudzenia (rozdzielczość rejestru: 62.5 mg)

// --- Algorytm 2: filtrowanie fałszywych alarmów
const int   WINDOW_SAMPLES        = 100;    // liczba próbek w oknie
const int   WINDOW_INTERVAL_MS    = 30;     // okno trwa ok. 3 s
const float FILTER_THRESHOLD_G    = 0.15f;  // próg odchylenia całkowitego od pozycji bazowej
const float ALARM_RATIO           = 0.6f;   // min. część próbek ponad progiem = prawdziwy alarm

// --- Pozycja bazowa
const int   CALIB_SAMPLES         = 10;
const int   CALIB_INTERVAL_MS     = 50;
const int   COOLDOWN_MS           = 1000;

RTC_DATA_ATTR float baseX = 0, baseY = 0, baseZ = 1;
```

#### Pozycja bazowa

Algorytm 2 porównuje odczyty z pozycją kłody w spoczynku (pozycją bazową). `readAccel` przelicza odczyt z m/s² na g, a `calibrateBaseline` uśrednia 10 próbek i zapisuje wynik w pamięci:

```cpp
bool readAccel(float &x, float &y, float &z) {
    sensors_event_t event;
    if (!accel.getEvent(&event)) {
        return false;
    }
    x = event.acceleration.x / SENSORS_GRAVITY_STANDARD;
    y = event.acceleration.y / SENSORS_GRAVITY_STANDARD;
    z = event.acceleration.z / SENSORS_GRAVITY_STANDARD;
    return true;
}

// Uśrednia kilka próbek w spoczynku i zapamiętuje jako pozycję bazową.
void calibrateBaseline() {
    float sx = 0, sy = 0, sz = 0;
    int n = 0;
    for (int i = 0; i < CALIB_SAMPLES; i++) {
        float x, y, z;
        if (readAccel(x, y, z)) {
            sx += x;
            sy += y;
            sz += z;
            n++;
        }
        delay(CALIB_INTERVAL_MS);
    }
    if (n > 0) {
        baseX = sx / n;
        baseY = sy / n;
        baseZ = sz / n;
    }
}
```

Kalibracja odbywa się przed każdym zaśnięciem. Jeśli kłoda zostanie w nowym miejscu, staje się ono nową bazą, więc kolejne wybudzenie jest oceniane względem nowego położenia.

#### Algorytm 1: czuwanie w Deep Sleep

ESP32 konfiguruje rejestry ADXL345 tak, aby czujnik sam wykrywał ruch i podawał stan wysoki na INT1, a następnie zasypia:

```cpp
void goToSleep() {
    uint8_t thresh = (uint8_t)constrain(lroundf(WAKE_THRESHOLD_G / 0.0625f), 1, 255);

    accel.writeRegister(0x2D, 0x00);    // POWER_CTL: standby na czas konfiguracji
    accel.writeRegister(0x24, thresh);  // THRESH_ACT: próg ruchu
    accel.writeRegister(0x27, 0xF0);    // ACT_INACT_CTL: Activity AC, osie X, Y, Z
    accel.writeRegister(0x2F, 0x00);    // INT_MAP: wszystko na INT1
    accel.writeRegister(0x2E, 0x10);    // INT_ENABLE: przerwanie Activity
    accel.writeRegister(0x2D, 0x08);    // POWER_CTL: tryb pomiarowy
    accel.readRegister(0x30);           // INT_SOURCE: skasowanie oczekujących przerwań

    gpio_hold_en((gpio_num_t)PIN_CS);

    // ... (komunikat na port szeregowy)

    esp_sleep_enable_ext0_wakeup((gpio_num_t)PIN_WAKE, 1);
    PMU.disableDC3();
    esp_deep_sleep_start();
}
```

Czujnik pracuje w trybie AC: zapamiętuje odczyt z chwili zaśnięcia i wybudza ESP32 przez wyjście INT1 gdy na dowolnej osi zmiana przekroczy próg. Przy każdym zasypianiu wartość odniesienia jest ustalana od nowa, więc kłoda pozostawiona w nowym położeniu nie wybudza urządzenia w kółko.

#### Algorytm 2: filtrowanie fałszywych alarmów

Przez ok. 3 s algorytm liczy długość wektora odchylenia od pozycji bazowej, **√(ΔX² + ΔY² + ΔZ²)**, i sprawdza, w jakiej części próbek przekracza ona 0,15 g:

```cpp
bool algorithm2_isRealAlarm() {
    int valid = 0, hits = 0;

    for (int i = 0; i < WINDOW_SAMPLES; i++) {
        float x, y, z;
        if (readAccel(x, y, z)) {
            float dx = x - baseX, dy = y - baseY, dz = z - baseZ;
            float accTotal = sqrtf(dx * dx + dy * dy + dz * dz);
            valid++;
            if (accTotal > FILTER_THRESHOLD_G) {
                hits++;
            }
        }
        delay(WINDOW_INTERVAL_MS);
    }

    float ratio = 0.0f;
    if (valid > 0) {
        ratio = (float)hits / valid;
    }

    // ... (wypisanie wyniku okna na port szeregowy)

    return ratio >= ALARM_RATIO;
}
```

Krótki wstrząs daje pojedynczy pik, po którym kłoda wraca do pozycji bazowej, więc przekracza próg tylko w kilku próbkach. Przetoczenie lub podniesienie kłody powoduje trwałe odchylenie przez większość okna. Długość wektora nie zależy od kierunku, więc wynik nie zależy od tego, jak puszka jest przykręcona.

#### Główny przebieg programu

```cpp
void setup() {
    bool wokenByMotion = (esp_sleep_get_wakeup_cause() == ESP_SLEEP_WAKEUP_EXT0);

    Serial.begin(115200);
    if (!wokenByMotion) {
        delay(2000);
    }

    gpio_hold_dis((gpio_num_t)PIN_CS);
    pinMode(PIN_CS, OUTPUT);
    digitalWrite(PIN_CS, HIGH);
    delay(10);

    if (PMU.begin(Wire1, AXP2101_SLAVE_ADDRESS, PMU_I2C_SDA, PMU_I2C_SCL)) {
        PMU.disableTSPinMeasure();
    } else {
        Serial.println("Blad zasilania PMU!");
    }

    Wire.begin(PIN_SDA, PIN_SCL);

    if (!accel.begin()) {
        Serial.println("Blad: nie wykryto ADXL345!");
        while (true) {
            delay(1000);
        }
    }

    if (wokenByMotion) {
        Serial.println("\n[ALG 1] Wykryto ruch - wybudzenie.");
        Serial.println("[ALG 2] Start okna pomiarowego.");

        if (algorithm2_isRealAlarm()) {
            Serial.println("[ALG 2] Wynik: PRAWDZIWY ALARM.");
        } else {
            Serial.println("[ALG 2] Wynik: FALSZYWY ALARM.");
        }

        delay(COOLDOWN_MS);
    } else {
        Serial.println("System uruchomiony.");
    }

    calibrateBaseline();
    goToSleep();
}

void loop() {
}
```

Przy każdym starcie pin CS jest zwalniany z blokady i ponownie ustawiany w stan wysoki. Zdarzenia odpowiadające wynikom opisano w częściach Radio oraz UI & UX.

#### Rozwiązania rozważane, ale niezastosowane

- **Cykliczne budzenie ESP32 timerem i odczyt czujnika:** każde wybudzenie to start mikrokontrolera, nawet gdy kłoda leży nieruchomo. Przerwanie z ADXL345 budzi ESP32 tylko wtedy, gdy coś się dzieje.
- **Alarm od razu po przerwaniu, bez Algorytmu 2:** każdy wstrząs, np. uderzenie gałęzi, kończyłby się wysyłką oraz fałszywym powiadomieniem dla leśniczego.
- **Średnie odchylenie w oknie zamiast odsetka próbek:** jeden silny pik mógłby podnieść średnią ponad próg. Odsetek próbek ponad progiem nie zależy od siły pojedynczego wstrząsu, tylko od tego, jak długo trwa odchylenie.

#### Ograniczenia

- Progi (0,10 g, 0,15 g, 60%) mogą wymagać dostrojenia dla innych kłód i warunków pogodowych.


## Backend

Autor części: Karol Gawełek

Backend odpowiada za odbiór zdarzeń z urządzeń, przechowywanie telemetrii i obsługę alarmów. Zamiast pisać całą aplikację serwerową od podstaw, wykorzystaliśmy ThingsBoard Community Edition 4.3.1.6. W ramach tej części projektu przygotowano środowisko serwerowe, skonfigurowano komunikację i bazę danych, zautomatyzowano utrzymanie usług oraz wykonano testy.

#### Wybór technologii

Na początku projektu sprawdzono trzy podejścia ([#6](https://github.com/tomeklarysz/IoT-lesna-60/issues/6)):

| Rozwiązanie | Wnioski |
| --- | --- |
| ThingsBoard CE | Gotowy rejestr urządzeń, HTTP/MQTT, historia telemetrii, alarmy, REST API i dashboardy. W lokalnym prototypie udało się dodać urządzenie i przesłać dane. Wybrana wersja ma licencję Apache 2.0. |
| FastAPI + PostgreSQL | Powstał prosty prototyp API z metodami GET i POST oraz trwałym zapisem danych. Pozostałe funkcje, w tym alarmy i zarządzanie urządzeniami, trzeba byłoby napisać samodzielnie. |
| ChirpStack | Rozważany jako serwer sieci LoRaWAN, możliwy do połączenia z ThingsBoard. Nie testowano go, ponieważ wybór technologii radiowej nie był jeszcze ustalony. Po wyborze LTE-M nie był potrzebny. |

Wybraliśmy ThingsBoard ze względu na dostępność gotowych funkcji i krótszy czas integracji. Porównano też oferty VPS (OVHcloud, Hetzner, netcup, Contabo) oraz możliwości hostingu w ramach programów studenckich. Ostatecznie skorzystano z kredytu Azure for Students ([#12](https://github.com/tomeklarysz/IoT-lesna-60/issues/12)).

#### Środowisko serwerowe

| Element | Konfiguracja |
| --- | --- |
| Maszyna wirtualna | Microsoft Azure, Sweden Central, 2 vCPU, 4 GB RAM |
| System | Ubuntu 24.04 LTS |
| Kontenery | Docker Compose |
| Platforma IoT | `thingsboard/tb-node:4.3.1.6` |
| Baza danych | `postgres:16`, trwały wolumen `postgres-data` |
| Reverse proxy | `caddy:2` |

```mermaid
flowchart TD
    D[Urządzenie IoT] -->|HTTPS POST 443| C[Caddy]
    subgraph VM[Azure VM]
        C -->|HTTP 8080| TB[ThingsBoard CE]
        TB <-->|SQL 5432| PG[(PostgreSQL)]
        PG --> B[Backup .dump]
        R[Odbiornik próbek TCP 5005] --> TXT[Pliki TXT]
    end
    T[Nadawca próbek testowych] -->|TCP 5005| R
    U[Panel WWW / aplikacja mobilna] <-->|HTTPS| C
```

Środowisko działa pod adresem [lesna-60.swedencentral.cloudapp.azure.com](https://lesna-60.swedencentral.cloudapp.azure.com/). Jest to instalacja jednowęzłowa z kolejką `in-memory`, wystarczająca do testów niewielkiej liczby urządzeń. Nie wdrażano klastra ani wysokiej dostępności.

#### Wdrożenie i komunikacja

Konfiguracja znajduje się na VM w katalogu `/home/azureuser/lesna_60`. Podzielono ją na `compose.yaml` (ThingsBoard i PostgreSQL), `compose.public.yaml` (Caddy) oraz `compose.mqtts.yaml` (TLS dla MQTT). Caddy przekazuje ruch HTTPS do ThingsBoard według następującego `Caddyfile`:

```caddyfile
lesna-60.swedencentral.cloudapp.azure.com {
    reverse_proxy thingsboard-ce:8080
}
```

Po przygotowaniu konfiguracji, pliku `.env`, certyfikatów i inicjalizacji bazy wszystkie usługi uruchamia się poleceniem:

```bash
sudo docker compose -f compose.yaml -f compose.public.yaml -f compose.mqtts.yaml up -d
```

Pełna procedura instalacji, w tym inicjalizacja pustej bazy, znajduje się w [deployment.md](https://github.com/user-attachments/files/35623935/deployment.md). Hasła i klucze nie są częścią publicznej dokumentacji.

Urządzenia wysyłają zdarzenia przez HTTPS na port 443 (szczegóły ramki w części Radio). Uruchomiono również MQTT (1883) i MQTTS (8883), jednak podczas prób z SIM7080G wystąpił problem negocjacji TLS dla MQTT. Finalnie wybrano HTTPS, ponieważ urządzenie wysyła pojedyncze zdarzenia i wraca do uśpienia. PostgreSQL nie jest wystawiony publicznie, a port 8080 ThingsBoard jest dostępny na hoście tylko lokalnie. Certyfikat HTTPS obsługuje Caddy, a certyfikat MQTTS odnawia Certbot z hookami aktualizującymi pliki PEM i restartującymi ThingsBoard.

Port TCP 5005 służył do zbierania próbek na potrzeby testów algorytmu. Osobny skrypt zapisuje je do plików TXT na VM; nie jest to część głównego toru telemetrii ThingsBoard.

#### Baza danych i utrzymanie

Korzystamy ze schematu PostgreSQL dostarczanego przez ThingsBoard. Najważniejsze tabele to `device` (urządzenia), `device_credentials` (poświadczenia), `ts_kv` (partycjonowana historia telemetrii), `ts_kv_latest` (ostatnie wartości) i `alarm` (alarmy). Strukturę przeanalizowano na podstawie eksportu `pg_dump --schema-only`.

Skrypt `smartforest-backup.sh` wykonuje `pg_dump -Fc`, sprawdza możliwość odczytu archiwum przez `pg_restore --file=/dev/null`, a następnie zapisuje kopię. Timer systemd uruchamia go codziennie o 03:00 UTC, z 14-dniową retencją i wykonaniem zaległego zadania po wznowieniu VM. Przetestowano pełne odtworzenie jednej kopii w odizolowanym kontenerze PostgreSQL. Do 6 listopada potwierdzono utworzenie pięciu automatycznych kopii po ok. 20 MB.

Backupy są lokalne i nie obejmują plików TXT z próbkami; należy je przechowywać także poza VM. Publiczny, nieszyfrowany MQTT pozostawiono do testów i należy go ograniczyć lub zamknąć, gdy nie będzie potrzebny.

#### Testy

Sprawdzono odbiór telemetrii HTTP/MQTT, odczyt danych i obsługę alarmów przez REST API, odbiór danych przez WebSocket, HTTPS/MQTTS z klienta testowego, przykładową regułę alarmu niskiej baterii i powiadomienie w panelu. Finalne alarmy kradzieży i push opisano w części UI & UX; test baterii nie oznacza, że firmware wysyła jej poziom.

W ramach audytu pamięci ([#33](https://github.com/tomeklarysz/IoT-lesna-60/issues/33)) wykonano 300 sekwencyjnych żądań HTTPS:

| Parametr | Wynik |
| --- | --- |
| Poprawne żądania / błędy | 300 / 0 |
| Średnia przepustowość | 4,57 żądania/s |
| Dostępna RAM przed / po | 2,2 / 2,1 GiB |
| RAM ThingsBoard przed / po | 985 / 1025 MiB |
| RAM PostgreSQL | ok. 150 MiB |
| Maksymalna sterta JVM | ok. 964 MiB |

Nie stwierdzono presji pamięci przy tym obciążeniu, więc pozostawiono dotychczasowe parametry JVM i PostgreSQL. Nie był to test maksymalnej przepustowości ani długotrwałej pracy.

#### Dokumentacja i implementacja

- [deployment.md](https://github.com/user-attachments/files/35623935/deployment.md) — kompletne listingi Compose, Caddyfile, skryptu backupu, jednostek systemd i hooków Certbota oraz instrukcja wdrożenia i odzyskiwania bazy.
- [database.md](https://github.com/user-attachments/files/34478103/database.md) — schemat bazy, relacje i zapytania SQL.
- [data-flow.md](https://github.com/user-attachments/files/35623934/data-flow.md) — szczegółowy diagram komunikacji.
- [technology-choice.md](https://github.com/user-attachments/files/35623936/technology-choice.md) — porównanie technologii (również Azure IoT Hub i Node-RED jako alternatywy analizowane na potrzeby dokumentacji).

Wkład własny obejmował wybór i prototypowanie backendu, wdrożenie VM, konfigurację transportów i bazy, testy alarmów, automatyzację TLS i backupów, audyt pamięci i dokumentację. Nie pisano własnego silnika IoT ani schematu bazy. Instrukcja odtwarza główną infrastrukturę, lecz nie testowano jej w całości na nowej VM. Do pełnego odtworzenia projektu potrzebna jest też konfiguracja aplikacyjna ThingsBoard.

#### Źródła

[ThingsBoard — Docker](https://thingsboard.io/docs/installation/docker/), 
[HTTP API](https://thingsboard.io/docs/reference/http-api/), 
[MQTT API](https://thingsboard.io/docs/reference/mqtt-api/getting-connected/), 
[Docker Engine](https://docs.docker.com/engine/install/ubuntu/), 
[Caddy](https://caddyserver.com/docs/automatic-https), 
[Certbot](https://eff-certbot.readthedocs.io/en/stable/using.html), 
[PostgreSQL — pg_dump](https://www.postgresql.org/docs/16/app-pgdump.html), 
[PostgreSQL — pg_restore](https://www.postgresql.org/docs/16/app-pgrestore.html), 
[Azure NSG](https://learn.microsoft.com/en-us/azure/virtual-network/network-security-groups-overview).


## UI & UX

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

## Project Management

PM: Tomasz Larysz

Koordynacja projektu, zarządzanie zespołem oraz zadaniami.
Kontakt z LP oraz Nadleśnictwami.