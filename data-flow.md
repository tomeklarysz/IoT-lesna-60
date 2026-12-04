# Przepływ danych w Smart Forest

Na serwer trafiają dwa rodzaje danych: telemetria urządzeń wysyłana przez HTTPS i próbki testowe odbierane na porcie 5005. Pierwsze zapisujemy w ThingsBoard/PostgreSQL, drugie w plikach tekstowych na VM. Diagram przedstawia stan projektu z 30.11.2026 na podstawie konfiguracji serwera i informacji od zespołu.

## Diagram

Linie przerywane oznaczają dodatkowe kanały testowe lub zalecane działania. Filtrowanie jest pokazane logicznie — nie znamy jeszcze miejsca ani algorytmu jego wykonania.

```mermaid
flowchart LR
    D["Czujnik / wykrywanie ruchu"]
    L["Filtrowanie danych o ruchu — szczegóły nieustalone"]
    H["Urządzenie IoT — wysyłka zdarzeniowa"]
    K["Klient testowy MQTT(S)"]
    D --> L --> H
    S["Nadawca próbek — integracja zespołu"]
    U["Użytkownik — panel WWW / aplikacja mobilna ThingsBoard"]
    NSG["Azure NSG / publiczny IPv4"]
    subgraph AZ["Azure VM — Ubuntu 24.04 LTS"]
        direction LR
        R["Skrypt odbiorczy TCP 5005 — uruchamiany na VM"]
        subgraph DC["Sieć Docker Compose"]
            direction LR
            C["Caddy — HTTPS 443 / HTTP 80"]
            M["Transport MQTT / MQTTS — 1883 / 8883"]
            T["ThingsBoard CE 4.3.1.6 — API i identyfikacja urządzenia"]
            E["Rule Engine — kolejka in-memory"]
            A["Alarmy i powiadomienia"]
            W["Web UI / API / dashboardy / alerty"]
            P[("PostgreSQL 16 — 5432")]
            V[("Wolumen postgres-data")]
            C <-->|"HTTP 8080 / WebSocket"| T
            M --> T
            T -->|"Telemetria / zdarzenia"| E
            E -->|"Zapis zgodnie z regułami"| P
            E -->|"Warunki alarmowe"| A
            A -->|"Stan alarmów / powiadomienia"| P
            A --> W
            T <--> W
            T <-->|"Odczyt i zapis SQL"| P
            P <--> V
        end
        B["systemd + pg_dump — codzienny backup"]
        F[("Pliki .dump na VM")]
        P --> B --> F
        NSG -->|"TCP 80 / 443"| C
        NSG -.->|"TCP 1883 / 8883 — dodatkowo"| M
        NSG -.->|"TCP 5005"| R
        R -.->|"Zapis odebranych próbek"| Q[("Pliki TXT na VM — dane testowe")]
    end
    H -->|"HTTPS POST po wykryciu ruchu"| NSG
    K -.->|"MQTT(S) — testy"| NSG
    S -.->|"Próbki TCP"| NSG
    U <-->|"HTTPS — panel, dane i alerty"| NSG
    F -.->|"Zalecane kopiowanie poza VM"| O[("Niezależna kopia zapasowa")]
```

Transport MQTT(S), API i Rule Engine działają wewnątrz tego samego kontenera `thingsboard-ce`. Nie są to osobne mikroserwisy. NSG jest zasobem sieciowym Azure, poza VM.

## Telemetria urządzeń

Czujniki zbierają m.in. dane o ruchu. Informacje są filtrowane, a po wykryciu zdarzenia urządzenie wysyła żądanie HTTPS POST. Nie potrzebujemy stale otwartej sesji MQTT (choć MQTT również pozwala łączyć się okresowo). Szczegóły filtra, nazwy kluczy ruchu i jednostki nie zostały jeszcze ustalone.

Caddy przyjmuje HTTPS na 443 i przekazuje żądanie przez wewnętrzną sieć Docker do ThingsBoard na 8080. Platforma identyfikuje urządzenie na podstawie poświadczeń, przekazuje wiadomość do Rule Engine i, zależnie od reguł, zapisuje dane lub wywołuje alarm. W naszym wdrożeniu kolejka jest typu `in-memory` — oczekujące wiadomości nie są trwałe po restarcie.

Przykład danych używanych do testowania reguły `LowBattery` (nie jest to kontrakt firmware):

```json
{"battery": 18}
```

Alarm powstaje przy `battery < 20`, a jest czyszczony przy `battery > 25`. W teście obciążeniowym używaliśmy też kluczy `load_test_seq` i `load_test_timestamp`. Test 300 żądań z komputera zakończył się bez błędów; nie zastępuje testu z fizycznym sprzętem.

Użytkownik odczytuje dane i alerty w ThingsBoard, w tym w aplikacji mobilnej. Testowe powiadomienie było widoczne na platformie. Nie testowaliśmy osobno powiadomień push, e-mail ani SMS.

## Próbki testowe (TCP 5005)

Według kolegi z zespołu osobny skrypt na VM nasłuchuje na porcie 5005 po uruchomieniu i zapisuje próbki do plików TXT. Z jego relacji wynika, że w katalogu na serwerze są wyniki dwóch testów. Nie sprawdzaliśmy jeszcze kodu, plików ani aktywnego nasłuchu. Odbiornik nie występuje w Compose; nie ma potwierdzonego importu danych do ThingsBoard lub PostgreSQL.

## Porty i komunikacja

| Nadawca → odbiorca | Transport / port | Znaczenie i status |
|---|---|---|
| Urządzenie → Caddy → ThingsBoard | HTTPS 443 → HTTP 8080 | Główny kanał zdarzeniowy po wykryciu ruchu według zespołu; test 300 żądań HTTPS z komputera zakończony bez błędów |
| Klient → ThingsBoard | MQTT TCP 1883 | Skonfigurowany publiczny port; brak szyfrowania; ścieżka testowa dla integracji urządzeń |
| Klient → ThingsBoard | MQTTS TCP 8883 | TLS bezpośrednio w ThingsBoard; przetestowany z klienta komputerowego; końcowa zgodność z SIM7080G niepotwierdzona |
| ThingsBoard → PostgreSQL | JDBC / TCP 5432 | Prywatna sieć Compose; zapis i odczyt danych |
| Użytkownik ↔ ThingsBoard | HTTPS 443 | Panel WWW i aplikacja mobilna; odczyt danych i alertów zgodnie z uprawnieniami |
| Nadawca próbek → VM | TCP 5005 | Dodatkowy tor testowy: skrypt na VM zapisuje próbki do TXT (relacja członka zespołu). Reguła NSG i aktywny listener wymagają potwierdzenia |
| Administrator → VM | SSH TCP 22 | Zarządzanie serwerem; nie jest kanałem telemetrii |

Port 80 obsługuje ACME i przekierowania. Caddy nie pośredniczy w MQTT(S). Porty 8080 i 5432 nie powinny być dostępne z Internetu. Zobacz [instrukcję wdrożenia](deployment.md) po szczegóły reguł NSG.

## Zapis w bazie

| Obiekt PostgreSQL | Rola |
|---|---|
| `device`, `device_credentials` | Rejestr i poświadczenia urządzeń |
| `key_dictionary` | Mapowanie tekstowych kluczy na identyfikatory |
| `ts_kv` | Historia wartości z czasem pomiaru; partycjonowanie zakresowe według `ts` |
| `ts_kv_latest` | Ostatnia wartość dla pary encja–klucz |
| `attribute_kv` | Atrybuty encji i ustawienia |
| `alarm`, `entity_alarm` | Stan alarmów oraz powiązania z encjami |
| `notification`, `notification_request`, `notification_rule` | Powiadomienia i ich konfiguracja |

Token urządzenia jest sekretem: w HTTP API występuje w URL, w MQTT może być nazwą użytkownika. Urządzenia korzystają z API ThingsBoard, nie z bezpośrednich zapisów SQL. Szczegóły tabel i relacji, w tym rozróżnienie kluczy obcych od powiązań logicznych, są w [database.md](database.md).

PostgreSQL przechowuje dane na wolumenie `postgres-data`. Timer systemd wykonuje kopie zapasowe bazy niezależnie od odbioru telemetrii.

## Ograniczenia i rzeczy do sprawdzenia

- MQTT 1883 jest nieszyfrowany i pozostaje dostępny do testów. HTTPS oraz MQTTS zapewniają TLS do serwera; od Caddy do ThingsBoard ruch jest wewnętrznym HTTP.
- Dla TCP 5005 nie znamy mechanizmu uwierzytelniania, szyfrowania ani formatu ramek. Dostęp należy ograniczyć do zaufanych źródeł. Trzeba ustalić nazwę i ścieżkę skryptu, sposób startu, katalog wynikowy oraz sprawdzić NSG i nasłuch.
- `pg_dump` nie archiwizuje TXT. Potrzebne próbki i kopie bazy warto przechowywać poza VM.
- Wyłączenie jedynej VM zatrzymuje odbiór. Wiadomości mogą zostać utracone, jeśli brak trwałej kolejki lub ponawiania po stronie urządzenia.
- Do uzupełnienia pozostają pełny kontrakt danych czujników i test end-to-end z rzeczywistym sprzętem (w tym zgodność MQTTS z SIM7080G).

## Źródła

- Informacje przekazane przez zespół w ostatnim sprincie: dane o ruchu, filtrowanie, zdarzeniowy HTTPS, aplikacja mobilna oraz odbiór próbek TCP 5005 i zapis do TXT (relacja autora/uczestnika integracji; dwa testy według jego pamięci).
- Konfiguracje projektu: `compose.yaml`, `compose.public.yaml`, `compose.mqtts.yaml`, `Caddyfile`.
- Eksport schematu `postgresql-schema.sql` z 6 listopada 2026 r. i wyniki testów projektowych.
- [ThingsBoard — HTTP telemetry API](https://thingsboard.io/docs/reference/http-api/telemetry/)
- [ThingsBoard — MQTT API](https://thingsboard.io/docs/reference/mqtt-api/getting-connected/)
- [ThingsBoard — alarmy](https://thingsboard.io/docs/user-guide/alarms/)
- [ThingsBoard — kolejka wiadomości](https://thingsboard.io/docs/reference/architecture/queue/)
