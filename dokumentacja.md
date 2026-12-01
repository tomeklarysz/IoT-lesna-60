## Leśna 60

### Hardware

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
