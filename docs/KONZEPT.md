# Konzept

## Ziel

Ein neustartfester, selbstregelnder Monitor für Anstellgut. Der ESP32 ist die einzige Wahrheit (SSOT). Alles außerhalb (REST, Sinric Pro, Desktop-App) beobachtet nur und beeinflusst nie die Regelung.

## Schichten (Aufrufe nur von oben nach unten)

| Schicht | Inhalt |
|---|---|
| 7 Beobachtung | WS2812B-Status-LEDs, Sinric Pro (nur lesen: Phase, Temperatur, Feuchte) |
| 6 Kommunikation | REST (Status, Export, Fütterung starten/abbrechen), WebSocket-Telemetrie (nur lesen), Token-Auth |
| 5 Persistenz | NVS (Konfig, Zustand nach Neustart), SD (Chargenhistorie, append-only, atomar) |
| 4 Lebenszyklus | Zustandsautomat des Anstellguts |
| 3 Regelung und Sicherheit | PID-Temperatur, Fütterungsautomat (IDLE, HEATING, HOLDING), Temperaturgrenze, Watchdog, Not-Aus |
| 2 Signalverarbeitung | Skalierung, Tiefpass (α = 0,15 Temperatur), gleitender Mittelwert (N = 5 Feuchte) |
| 1 Hardware | abstrakte Sensor-/Aktor-Klassen, I²C-Multiplexer, OneWire, SPI |

## Sensorik und Aktorik

- Abstand VL53L0X (Gärhöhe), Temperatur DS18B20, Feuchte AM2320 oder AHT10, Gewicht HX711, Leistung INA226
- Heizung (PWM), Lüfter (PWM), Servoventil

## Lebenszyklus

INIT → POST_FEED → ACTIVE → PEAK → DECLINING → OVERRIPE, daneben DORMANT (Lagerung). Übergänge ausschließlich aus Temperatur und Zeit, nie von außen.

## Regelung

PID auf Heizerleistung, Startwerte Kp 2,5 / Ki 0,1 / Kd 0,5 (zu tunen), Anti-Windup. Bei Neustart wird der Zustand aus NVS/SD wiederhergestellt, Betrieb auch ohne Netz.

## Schnittstellen

- Sinric Pro: drei reine Lesewerte (Phase, Heizungstemperatur, Feuchte), Aktualisierung alle 30 s. Alexa kann nur fragen, nie steuern.
- Desktop-App (Python): Anzeige, Anstellgut-Verwaltung, Mock-Modus ohne ESP32.

## Offene Punkte

- [ ] Sensorliste final festlegen (die Teileliste enthält mehr als nötig)
- [ ] PID-Gains am echten Glas tunen
- [ ] Firmware-Repo anlegen, sobald die Umsetzung startet
- [ ] Zugangsdaten über den zentralen Passwortmanager beziehen, nie ins Repo
