# ESP32_Camera26 – Kamerabild im Browser

Dieses PlatformIO-Projekt stellt das Bild einer **AI-Thinker ESP32-CAM** über
einen kleinen Webserver bereit. Die ESP32-CAM erzeugt dafür ein eigenes WLAN.
Im Browser kann entweder ein Einzelbild oder ein MJPEG-Livestream angezeigt
werden.

Das Projekt ist als überschaubares Unterrichts- und Demonstrationsbeispiel
gedacht. Es speichert selbst keine Bilder und überträgt sie nicht ins Internet.

## Datenschutz – vor dem Einsatz unbedingt beachten

Eine Kamera kann personenbezogene Daten erfassen, sobald Personen erkennbar
sind. Das gilt auch für einen reinen Livestream ohne Speicherung. Lehrkräfte
sind dafür verantwortlich, die schulischen Datenschutzvorgaben und die jeweils
geltenden rechtlichen Bestimmungen einzuhalten.

Vor einem Einsatz im Unterricht sind insbesondere folgende Punkte zu beachten:

- Die Kamera möglichst nur auf den technischen Versuchsaufbau richten.
- Schülerinnen, Schüler und andere Personen nicht ohne geeignete Information
  und erforderliche Zustimmung aufnehmen.
- Keine Umkleiden, Sanitärbereiche, Pausenflächen oder andere sensible Bereiche
  erfassen.
- Den Aufbau nur so lange einschalten, wie er für den Versuch benötigt wird.
- Zugangsdaten nicht unnötig weitergeben und das voreingestellte Passwort vor
  einem echten Einsatz ändern.
- Beachten, dass jede verbundene Person den Livestream im Browser ansehen kann.
- Bei Unsicherheit die Datenschutzverantwortlichen der Schule einbeziehen.

Das im Quellcode eingetragene Passwort bietet nur einen einfachen Schutz vor
versehentlichem Zugriff. Da dieses Repository weitergegeben wird, ist das
Passwort öffentlich bekannt und stellt **keinen verlässlichen Zugriffsschutz**
dar.

## WLAN-Zugang

Nach dem Start erstellt das Board folgenden Access Point:

| Einstellung | Wert |
|---|---|
| WLAN-Name (SSID) | `ESP32-CAM` |
| Passwort | `76543210` |
| Webadresse | `http://192.168.4.1` |


SSID und Passwort stehen in `src/main.cpp` und sollten vor dem praktischen
Einsatz geändert werden. Bei mehreren Boards im selben Raum sollte außerdem
für jedes Board eine eindeutige SSID gewählt werden.

## Benötigte Komponenten

- AI-Thinker ESP32-CAM mit OV2640-Kameramodul
- USB-Seriell-Adapter mit 3,3-V-Logikpegel
- stabile 5-V-Spannungsversorgung
- geeignete Leitungen
- Visual Studio Code mit PlatformIO oder PlatformIO Core

> **Achtung:** Vor dem Verdrahten die Pinbelegung und die Spannungspegel des
> verwendeten USB-Seriell-Adapters prüfen. Eine falsche Versorgung oder ein
> 5-V-Logikpegel am seriellen Eingang kann Hardware beschädigen.

## Typische Verbindung zum Programmieren

| USB-Seriell-Adapter | ESP32-CAM |
|---|---|
| 5 V | 5 V |
| GND | GND |
| TX | U0R / GPIO 3 |
| RX | U0T / GPIO 1 |

Zum Start des Bootloaders wird **GPIO 0 mit GND verbunden**. Danach das Board
zurücksetzen beziehungsweise neu mit Spannung versorgen. Nach dem Hochladen
GPIO 0 wieder von GND trennen und das Board erneut starten.

## Projekt bauen und übertragen

Im Projektverzeichnis:

```bash
pio run
pio run --target upload
pio run --target uploadfs
```

Neben der Firmware muss auch das LittleFS-Dateisystem übertragen werden. Es
enthält `data/index.html` und `data/style.css`. Ohne `uploadfs` ist die
Weboberfläche nicht verfügbar.

Falls PlatformIO den seriellen Port nicht automatisch erkennt:

```bash
pio run --target upload --upload-port /dev/ttyUSB0
pio run --target uploadfs --upload-port /dev/ttyUSB0
```

Der Portname muss gegebenenfalls an das verwendete Betriebssystem angepasst
werden.

## Verwendung

1. GPIO 0 nach dem Programmieren wieder von GND trennen.
2. ESP32-CAM neu starten.
3. Computer, Tablet oder Smartphone mit `ESP32-CAM` verbinden.
4. Als Passwort `76543210` eingeben.
5. Im Browser `http://192.168.4.1` öffnen.
6. Mit der Schaltfläche zwischen Einzelbild und Livestream wechseln.

Während der Verbindung mit dem ESP32-CAM-WLAN besitzt das Endgerät über dieses
WLAN üblicherweise keinen Internetzugang.

## Serielle Diagnose

Der serielle Monitor arbeitet mit 115200 Baud:

```bash
pio device monitor
```

Nach erfolgreichem Start werden unter anderem die AP-IP-Adresse, der Status der
Kamera und der Start des Webservers ausgegeben.

## Bekannte Einschränkungen

- Der Webserver verarbeitet den Stream synchron und ist für einen einzelnen
  betrachtenden Client ausgelegt.
- Bildrate und Stabilität hängen von Versorgung, Funkverbindung und Kameramodul
  ab.
- Das voreingestellte Passwort ist im veröffentlichten Quellcode sichtbar.
- Das Beispiel bietet keine Benutzerverwaltung, Verschlüsselung auf HTTP-Ebene
  oder Protokollierung von Zugriffen.
- Das Projekt wurde für die AI-Thinker ESP32-CAM-Pinbelegung erstellt. Andere
  ESP32-Kameraboards können eine andere Pinbelegung benötigen.

## Projektstruktur

```text
data/           Webseite und Stylesheet für LittleFS
src/main.cpp    Kamera-, WLAN- und Webserverprogramm
platformio.ini  PlatformIO-Konfiguration
```
