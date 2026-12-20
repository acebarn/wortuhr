# Wortuhr

Firmware für eine selbstgebaute Wortuhr (ESP8266, 114 WS2812). Läuft seit
Sommer 2026 im Alltag an der Wand, angebunden an HomeAssistant über MQTT.

- **DESIGN.md** enthält die Entscheidungen samt Begründung, Abschnitt 11 die
  offenen Punkte. Wer eine Regel von dort bricht, hält das dort als Entscheidung
  fest (Beispiel: Ambient-Modus und 7.2).
- **README.md** ist die Bedienungsanleitung: Eckpunkte, Sprache, Simulator,
  HomeAssistant, Flashen, Notzugang.

## Befehle

```
pio test -e native                    # Kern-Tests (Unity), muss grün bleiben
pio run -e wortuhr                    # Firmware bauen
pio run -e wortuhr -t upload          # per USB (CH340, nur 115200 Baud)
WORTUHR_OTA_PASS='…' pio run -e wortuhr-ota -t upload   # über WLAN
pio run -e sim && .pio/build/sim/program --help         # Simulator (braucht mosquitto)
pio run -e preview && .pio/build/preview/program --help # Terminal-Vorschau
```

Clangd meldet in `src/` fehlende Arduino-Header. Das liegt an den fehlenden
ESP-Includepfaden im Editor. Maßgeblich ist `pio run`.

## Architektur

- `lib/wordclock/` ist reines C++ ohne `Arduino.h` und läuft auf dem Rechner.
  Dort liegt die gesamte Fachlogik: Geometrie, Wortlogik, Compositor, Notify,
  Gesundheitsautomat (`Health`), Config-Schema, WebApi, MQTT-Vertrag.
- `src/` enthält nur dünne Geräteadapter (WiFi, OTA, LittleFS, NeoPixelBus) und
  keine Fachlogik. `sim/` stellt dieselben Ports für den Rechner bereit.
- Die Geräteadapter sind **nicht** durch Tests abgedeckt. Auch der Simulator
  verrät ihre Fehler nicht, weil dort der Netzzustand von Hand gesetzt wird. Der
  AP-Fehler (siehe unten) blieb deshalb monatelang unbemerkt. Logik, die man
  testen will, gehört in die Bibliothek.
- Die Panelgeometrie hat **eine** Quelle (`Geometry.h`). Die Minutenpunkte
  sind ein eigenes Konzept und keine elfte Rasterzeile. Genau diese Verwechslung
  war die Hauptfehlerquelle im Vorgängerprojekt.

## Hardware, die sich nicht ändert

- NodeMCU 1.0 (ESP-12E), 4 MB Flash, Daten auf D1 (GPIO5), dort nur Bit-Bang
  (rund 3,4 ms Interrupt-Sperre je Bild).
- 110 Buchstaben (11×10) in Serpentine-Anordnung, die erste LED sitzt oben
  rechts. Die Minutenpunkte haben die Indizes 110–113 und füllen gegen den
  Uhrzeigersinn ab oben rechts auf.
- **Kein Taster, keine Sensoren.** Jeder Weg zur Wiederherstellung muss ohne
  Bedienelement auskommen (Webapp, fünffaches Steckerziehen, AP).
- Der USB-Seriell-Wandler ist ein CH340 (`/dev/cu.usbserial-1420`) und bricht
  bei 921600 Baud ab.

## Wortraster und Sprache

Das Raster ist in die Frontplatte geschnitten, also fest. Es hat keine
Umlaute (FUNF, ZWOLF).

- :45 heißt DREIVIERTEL, :15 aber VIERTEL NACH. Die Mischung ist Absicht und
  darf nicht „aufgeräumt“ werden.
- :20 und :40 beziehen sich auf die volle Stunde (ZWANZIG NACH/VOR). Der
  Stundenbezug springt deshalb bei :25.
- Die Wortsuche läuft sequenziell vorwärts, sonst kollidieren ZEHN (Minute)
  und ZEHN (Stunde). In ZEHNEUN teilen sich beide Wörter das N.

## HomeAssistant

- Die Entitäts-IDs leitet HA aus dem **Label** in `kSchema` (`Config.h`) ab,
  nicht aus `obj_id`. Labels sind damit eine Schnittstelle: Wer eines ändert,
  benennt Entitäten um und bricht `homeassistant/dashboard.yaml`.
- Zur Diagnose am laufenden Gerät eignet sich zuerst die HA-Historie von
  `sensor.wortuhr_status`, `_laufzeit`, `_wlan_signal`, `_freier_speicher` und
  `device_tracker.wortuhr`. Ein Neustart zeigt sich an einer Laufzeit, die
  wieder bei null beginnt.
- Das WLAN-Signal am Standort liegt bei etwa −75 bis −83 dBm. Kurze
  Netzabbrüche sind dort der Normalfall. Wiederverbindung und Selbstheilung
  müssen das aushalten.

## Gerätebetrieb

- Die Uhr ist unter `wortuhr.local` erreichbar. OTA braucht das Kennwort aus
  den Zugangsdaten der Uhr (über die Webapp gesetzt). Es steht **nicht** in
  `include/secrets.h` und liegt nur als `WORTUHR_OTA_PASS` in der Umgebung des
  Nutzers. Ohne Kennwort startet kein OTA.
- Nach etwa 2 Minuten ohne Heimnetz öffnet die Uhr zusätzlich den AP
  „Wortuhr-Setup“ (offen, 192.168.4.1) und zeigt ein blaues Lauflicht. Seit
  `7991f4b` schließt sie ihn wieder, sobald das Heimnetz zurück ist. Seit
  `b022af8` läuft OTA auch über den AP:
  `pio run -e wortuhr-ota -t upload --upload-port 192.168.4.1`
- Der Mac des Nutzers hängt nur am WLAN. Wechselt er ins AP-Netz, hat Claude
  Code kein Internet mehr. Den Upload über den AP startet deshalb der Nutzer
  selbst.
- `firmware-backups/` enthält die Sicherung der alten Firmware vom 26.07.2026, gezogen vor dem Neubau.

## Konventionen

- Sprache: Deutsch, in Code, Kommentaren, Doku und Commits. Code-Kommentare
  schreiben Umlaute als ae/oe/ue, DESIGN.md und README.md verwenden echte
  Umlaute.
- Kommentare erklären das **Warum** (Alternativen, Altlasten, Messwerte), nicht
  das Was. Verweise auf DESIGN-Abschnitte stehen in der Form `(DESIGN 9.1)`.
- Commit-Betreff: ein erzählender deutscher Satz, der das Verhalten beschreibt
  („Der Accesspoint schliesst wieder, wenn das Heimnetz zurueck ist“). Der Body
  erklärt Ursache und Abwägung.
- Es wird nur auf dem Branch `scaffold` gearbeitet. Einen `main`-Branch gibt es
  weder lokal noch auf dem Remote (`github.com:acebarn/wortuhr`).
