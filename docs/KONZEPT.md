# Konzept: temperaturkontrolliertes Sauerteig-Glas

Nur Konzept. Alle Zahlen sind Entwurfswerte und müssen am echten Glas geprüft werden.

## Ziel

Ein Glas hält das Anstellgut auf konstanter Temperatur und misst per ToF-Sensor, wie hoch es steigt. Eine Auswertelogik erkennt daraus, in welcher Phase es ist und wann es den Höhepunkt erreicht hat.

## Aufbau

- **Glas** in einer isolierten Kammer, Deckel mit Öffnung für den Sensor
- **Heizung** (Heizmatte oder Heizfolie am Glas) per PWM, kein Kühlen
- **Temperatur**: DS18B20 am Glas, optional zweiter in der Kammer
- **ToF-Sensor** VL53L0X im Deckel, misst von oben auf die Oberfläche
- **ESP32** regelt und wertet aus, Anzeige per LED, Werte per WLAN (z. B. Home Assistant)

## Temperaturregelung

Solltemperatur einstellbar (Startwert 26 °C). PID auf die Heizleistung, Sicherheitsgrenze und Abschaltung bei Sensorausfall.

## Höhenmessung

- Rohwert: Abstand Sensor zu Oberfläche in mm
- Nullpunkt: Messung direkt nach dem Füttern (Referenz = 0 % Anstieg)
- Füllhöhe: Anstieg in % = (Referenz − aktueller Abstand) / Füllhöhe
- Glättung: Median über mehrere Messungen, dann Tiefpass; Ausreißer durch Blasen und Schaum verwerfen
- Messung alle 30–60 s reicht

## Auswertelogik

| Phase | Erkennung |
|---|---|
| Ruhe | Anstieg unter ca. 5 % seit der Fütterung |
| Aktiv | Höhe steigt stetig |
| Peak | Anstieg flacht ab, Höhe erreicht das Maximum |
| Fallend | Höhe sinkt nach dem Peak um mehr als eine Schwelle |
| Überreif | lange nach dem Peak, Höhe deutlich unter dem Maximum |

- Peak gilt erst als bestätigt, wenn die Höhe über mehrere Messungen unter dem Maximum bleibt
- Ausgabe: aktuelle Phase, Anstieg in %, Zeit seit der Fütterung, Zeit bis zum Peak (Schätzung aus der Steigung)
- Jede Fütterung wird als Charge mit Zeitverlauf gespeichert, damit Läufe vergleichbar sind

## Offene Punkte

- [ ] Heizprinzip festlegen (Matte, Folie, Kammer) und Leistung
- [ ] ToF auf Schaum und Glasdeckel testen (Reflexion, Mindestabstand)
- [ ] Schwellen für die Phasen am echten Anstellgut kalibrieren
- [ ] Entscheiden, ob zusätzlich gewogen wird (Gewicht trennt Anstieg von Verdunstung)
- [ ] Firmware-Repo erst anlegen, wenn die Umsetzung startet
