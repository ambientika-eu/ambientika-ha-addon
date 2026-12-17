🌐 [EN](https://github.com/ambientika-eu/ambientika-ha-addon/blob/main/README.md) · **DE** · [IT](https://github.com/ambientika-eu/ambientika-ha-addon/blob/main/README.it.md) · [FR](https://github.com/ambientika-eu/ambientika-ha-addon/blob/main/README.fr.md) · [ES](https://github.com/ambientika-eu/ambientika-ha-addon/blob/main/README.es.md) · [NL](https://github.com/ambientika-eu/ambientika-ha-addon/blob/main/README.nl.md) · [PL](https://github.com/ambientika-eu/ambientika-ha-addon/blob/main/README.pl.md) · [PT](https://github.com/ambientika-eu/ambientika-ha-addon/blob/main/README.pt.md) · [SV](https://github.com/ambientika-eu/ambientika-ha-addon/blob/main/README.sv.md) · [DA](https://github.com/ambientika-eu/ambientika-ha-addon/blob/main/README.da.md) · [CS](https://github.com/ambientika-eu/ambientika-ha-addon/blob/main/README.cs.md) · [SL](https://github.com/ambientika-eu/ambientika-ha-addon/blob/main/README.sl.md)

# Ambientika MQTT Bridge für Home Assistant (Add-on)

Offizielles Add-on-Repository für die Lüftungsgeräte von **Ambientika**. Das Add-on **Ambientika MQTT Bridge** bringt die Geräte über MQTT in Home Assistant; sie erscheinen dort von selbst. Entwickelt und gepflegt von der **Südwind GmbH** (SUEDWIND S.R.L.), Eppan, Südtirol, dem Hersteller von Ambientika.

Das Add-on veröffentlicht die Geräte auf Ihrem MQTT-Broker, sodass auch Node-RED, Loxone oder Apple Home (Homebridge) sie nutzen können. Wer nur Home Assistant verwendet, bekommt mit der [Integration](https://github.com/ambientika-eu/HomeAssistant-integration-for-Ambientika) dieselben Werte ohne Broker.

## Was Sie bekommen

- **Bedienung:** Betriebsart, Lüfterstufe, Feuchteschwelle, Dämmerungssensor und eine Taste für den Filter-Reset
- **Sensoren:** Temperatur und Luftfeuchtigkeit (auch gemittelt über 30 Minuten), Luftqualität, Filterstatus
- **NeuraCell-X®:** Radonschutz und Taupunktsteuerung mit dem Ambientika Radon-Messgerät und der Ambientika Taupunktsteuerung

## Voraussetzungen

- Die Geräte sind **in der Ambientika App eingerichtet** und laufen dort.
- Ein **MQTT-Broker**, zum Beispiel das Add-on Mosquitto, mit Benutzername und Passwort
- Ihr **Ambientika-Konto**: E-Mail-Adresse und Passwort der Ambientika App

## Installation

1. In Home Assistant den Store für Apps öffnen: **Einstellungen → Apps** (vor Home Assistant 2026.2: **Einstellungen → Add-ons → Add-on Store**).
2. Im Drei-Punkte-Menü oben rechts **Repositories** wählen und diese Adresse hinzufügen:

   ```
   https://github.com/ambientika-eu/ambientika-ha-addon
   ```

3. Nach **Ambientika MQTT Bridge** suchen und installieren.
4. In der Konfiguration E-Mail-Adresse und Passwort der Ambientika App sowie Benutzername und Passwort des MQTT-Brokers eintragen (`mqtt_username`, `mqtt_password`). Dann das Add-on starten.

`MQTT connection failed (rc=5)` im Protokoll bedeutet: Benutzername oder Passwort des Brokers fehlen oder sind falsch.

## Mit oder ohne Cloud

Die Ambientika MQTT Bridge liest und steuert die Geräte über die Ambientika Cloud und braucht daher Internet.

Für Power-User, die unabhängig von unseren Servern sein wollen, gibt es die [Ambientika Local App](https://github.com/ambientika-eu/ambientika-local-app): In ihrem lokalen Modus sprechen die Geräte direkt mit Ihrem Heimserver, komplett ohne Cloud. In Home Assistant erscheinen die Geräte dann über MQTT, mit denselben Entitäten wie mit dem Add-on Ambientika MQTT Bridge (`HA_DISCOVERY_PROFILE=addon`).

## Mehr

- Dies ist die Kurzanleitung. Alle Einstellungen, Werte und die vollständige Fehlersuche stehen in der [englischen Anleitung](https://github.com/ambientika-eu/ambientika-ha-addon/blob/main/README.md).
- Home Assistant zeigt die vollständige Dokumentation im Reiter **Dokumentation** des Add-ons.
- **Grundriss mit Luftströmung:** Die kostenlose [Ambientika Web-App](https://app.ambientika.it) zeigt die Geräte im eigenen Grundriss und die Luft, die zwischen ihnen strömt. Angemeldet wird mit demselben Ambientika-Konto.
- Support: info@ambientika.eu · [www.ambientika.eu](https://www.ambientika.eu)

*NeuraCell-X&reg; ist eine eingetragene Marke von S&uuml;dwind / Ambientika. Zum Patent angemeldet.*
