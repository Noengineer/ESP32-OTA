# ESP32-OTA – Firmware-Updates über WLAN

## Funktion

Zwei Arduino-Vorlagen für WLAN-Updates, basierend auf
[SensorsIot/ESP32-OTA](https://github.com/SensorsIot/ESP32-OTA).
Die eigene Anwendungslogik kann in setup() und loop() ergänzt werden.

| Beispiel | Funktion |
|---|---|
| `sketches/ota_basic/ota_basic.ino` | WLAN-Anmeldung und ArduinoOTA |
| `sketches/ota_telnet/ota_telnet.ino` | Zusätzlich optionale Telnet-Ausgabe von Loop-Status und Laufzeit |

## Hardware

- ESP32-Entwicklungsboard, USB-Datenkabel und WLAN-Zugang.
- Display, Taster und Sensoren sind für die Beispiele nicht erforderlich.
- `OTA.h` enthält zusätzlich einen ESP8266-Zweig. Der dokumentierte
  ESP32-Build verwendet Arduino-Core **2.0.17**.

## Einrichtung

1. Eines der Beispiele öffnen und den zum Board passenden Arduino-Core wählen.
   WiFi, mDNS und ArduinoOTA bringt der Core mit. Für `ota_telnet` zusätzlich
   **TelnetStream** einschließlich seiner Bibliotheksabhängigkeiten installieren.
2. Im gewählten Sketchordner `credentials.example.h` nach `credentials.h`
   kopieren. `mySSID`, `myPASSWORD` und ein separates `myOTAPASSWORD` mit
   mindestens zwölf Zeichen setzen. Ohne SSID oder ausreichendes OTA-Passwort
   startet der Update-Dienst nicht.
3. Zuerst über USB aufspielen und den seriellen Monitor auf **115200 Baud**
   stellen. Nach der WLAN-Anmeldung werden Initialisierung und Netzwerkadresse
   ausgegeben.
4. Für spätere Updates im selben Netz den Arduino-Netzwerkport
   `TemplateSketch-<Suffix>` wählen und das OTA-Passwort eingeben.
5. Im ESP32-Beispiel ist `ESP32_RTOS` aktiviert: Ein eigener Task bedient OTA.
   Bei deaktiviertem Makro sowie auf ESP8266 muss `ArduinoOTA.handle()` regelmäßig
   in loop() aufgerufen werden; der Beispielcode berücksichtigt beide Fälle.
6. Nur beim Telnet-Beispiel: Für Debugausgaben `myTELNET_ENABLED = true` setzen.
   Telnet ist standardmäßig ausgeschaltet und überträgt unverschlüsselt;
   entsprechend nur in einem vertrauenswürdigen Netz verwenden.

## Datenschutz und Änderungen

Persönliche Geräteadressen, alte Zugangsdaten und Fotohintergründe gehören nicht ins Repository. Der TFT-Sender verwendet neutrale Statusanzeigen. Lokale Konfiguration wird durch `.gitignore` ausgeschlossen. Vor einem Commit `python tools/check_privacy.py` ausführen. Die Prüfung deckt häufige Muster ab und ersetzt keine vollständige Sicherheitsprüfung.

Neue Commits trennen Konfigurationsschutz (`fix`), Ordnerstruktur (`refactor`) und Dokumentation (`docs`). Historische Bereinigung ändert Commit-IDs; vorhandene Arbeitskopien erst nach Abstimmung neu klonen oder gezielt umstellen. Private Sicherungen gehören niemals auf GitHub.
