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
