# Audio-Aufnahme- und Wiedergabesystem mit ESP32

Dieses Projekt zeigt dir Schritt für Schritt, wie du ein Audio-Aufnahme- und Wiedergabesystem mit einem ESP32 Mikrocontroller aufbaust. Das System ermöglicht es, Audioaufnahmen auf einer SD-Karte zu speichern, hochzuladen, von einem Server herunterzuladen und wiederzugeben.

## Inhaltsverzeichnis
1. [Benötigte Komponenten](#benötigte-komponenten)
2. [Hardware-Aufbau](#hardware-aufbau)
3. [Software-Installation](#software-installation)
4. [Server-Setup](#server-setup)
5. [Inbetriebnahme](#inbetriebnahme)
6. [Integration in die Bibliothek der Nähe (VREUNDE-Projekt)](#integration-in-die-bibliothek-der-nähe-vreunde-projekt)
7. [Dokumentation und Weiterentwicklung](#dokumentation-und-weiterentwicklung)

## 1. Benötigte Komponenten

- ESP32 Mikrocontroller
- Grove LED Button (Rot)
- Grove LED Button (Blau)
- Lautsprecher
- Mikrofon
- SD Karten Modul
- Verbindungskabel (Jumper Wires)
- SD Karte

## 2. Hardware-Aufbau

Verkabele die Komponenten wie folgt:

### Grove LED Button (Rot)
- LED Pin: IO33
- Button Pin: IO32
- GND und VCC entsprechend verbinden

### Grove LED Button (Blau)
- LED Pin: IO22
- Button Pin: IO21
- GND und VCC entsprechend verbinden

### Lautsprecher
- Data Output (P) Pin: IO16
- Bit Clock Pin: IO17
- GND und VCC entsprechend verbinden

### Mikrofon
- Data Input Pin: IO34
- GND: GND
- 3V3: VDD (Mikrofon-Stromversorgung)

### SD Karten Modul
- VCC: 5V
- GND: GND
- MOSI: Pin 23
- MISO: Pin 19
- SCK: Pin 18
- CS: Pin 5

## 3. Software-Installation

### Arduino IDE einrichten

1. Installiere die Arduino IDE (falls noch nicht installiert).
2. Füge das ESP32 Board in der Arduino IDE hinzu:
   - Gehe zu Datei > Voreinstellungen und füge in das Feld "Zusätzliche Boardverwalter-URLs" folgende URL ein:

     ```plaintext
     https://dl.espressif.com/dl/package_esp32_index.json
     ```

3. Installiere das ESP32-Board über den Boardverwalter.

### Notwendige Bibliotheken installieren

Installiere folgende Bibliotheken über den Bibliotheksverwalter:

- #include <Arduino.h>
- #include <WiFi.h>
- #include <HTTPClient.h>
- #include <WiFiClientSecure.h>
- #include <SD.h>
- #include <FS.h>
- #include <driver/i2s.h>
- #include <driver/adc.h>

### Sketch hochladen

Lade den Sketch auf den ESP32 hoch.

## 4. Server-Setup

Der Server ermöglicht das Hochladen und Herunterladen von Audio-Dateien. Der Server läuft auf einem Express.js-Backend.

### Express.js einrichten

1. Installiere Node.js auf deinem Computer.
2. Erstelle ein neues Verzeichnis für das Projekt und initialisiere ein Node.js-Projekt:

    ```bash
    mkdir AudioServer
    cd AudioServer
    npm init -y
    ```

3. Installiere Express.js:

    ```bash
    npm install express
    ```

### Server-Code erstellen

Kopiere den Server-Code in eine Datei namens `server.js` im `AudioServer` Verzeichnis.

### Server starten

Starte den Server mit folgendem Befehl:

   ```bash
   node server.js
   ```

Verwende einen Dienst wie Serveo, um den Server öffentlich zugänglich zu machen:

   ```bash
   ssh -R 80:localhost:80 serveo.net
   ```

Notiere dir die URL, die von Serveo/ngrok bereitgestellt wird. Diese URL wird in den ESP32 Sketch eingefügt.

## 5. Inbetriebnahme

### Verbindung zum Wi-Fi

Stelle sicher, dass der ESP32 mit einem WLAN verbunden ist. Die WLAN-SSID und das Passwort werden im Sketch eingegeben.

### Audio aufnehmen

Drücke den roten Knopf, um eine 3-sekündige Aufnahme zu starten. Die Aufnahme wird auf der SD-Karte gespeichert und automatisch auf den Server hochgeladen.

### Audio abspielen

Der blaue Knopf blinkt, wenn eine neue Audiodatei vom Server heruntergeladen wurde. Drücke den blauen Knopf, um die Datei abzuspielen.

### Automatische Überprüfung

Der ESP32 überprüft regelmäßig, ob neue Audiodateien auf dem Server verfügbar sind.

## 6. Integration in die Bibliothek der Nähe (VREUNDE-Projekt)

Das System kann als Teil des VREUNDE-Projekts in die "Bibliothek der Nähe" aufgenommen werden. Dies ermöglicht den Austausch von Audioaufnahmen innerhalb der Community.

## 7. Dokumentation und Weiterentwicklung

Für eine vollständige Dokumentation des Projekts oder zum Herunterladen der aktuellen Version als ZIP-Datei, besuche die folgende URL: (https://github.com/ricardotimmr/iot-brushtalkdevice/blob/main/Team4_Dokumentation_Zink_Henrichsmeyer_Timm.pdf)

Stelle sicher, dass du die Dokumentation regelmäßig überprüfst, um Updates und Verbesserungen zu erhalten.
