🌐 [EN](https://github.com/ambientika-eu/ambientika-ha-addon/blob/main/README.md) · [DE](https://github.com/ambientika-eu/ambientika-ha-addon/blob/main/README.de.md) · [IT](https://github.com/ambientika-eu/ambientika-ha-addon/blob/main/README.it.md) · [FR](https://github.com/ambientika-eu/ambientika-ha-addon/blob/main/README.fr.md) · [ES](https://github.com/ambientika-eu/ambientika-ha-addon/blob/main/README.es.md) · **NL** · [PL](https://github.com/ambientika-eu/ambientika-ha-addon/blob/main/README.pl.md) · [PT](https://github.com/ambientika-eu/ambientika-ha-addon/blob/main/README.pt.md) · [SV](https://github.com/ambientika-eu/ambientika-ha-addon/blob/main/README.sv.md) · [DA](https://github.com/ambientika-eu/ambientika-ha-addon/blob/main/README.da.md) · [CS](https://github.com/ambientika-eu/ambientika-ha-addon/blob/main/README.cs.md) · [SL](https://github.com/ambientika-eu/ambientika-ha-addon/blob/main/README.sl.md)

# Ambientika MQTT Bridge voor Home Assistant (add-on)

Officiële add-on-repository voor de ventilatie-units van **Ambientika**. De add-on **Ambientika MQTT Bridge** brengt de units via MQTT in Home Assistant; ze verschijnen daar vanzelf. Ontwikkeld en onderhouden door **Südwind GmbH** (SUEDWIND S.R.L.), Eppan, Zuid-Tirol, de fabrikant van Ambientika.

De add-on publiceert de units op uw MQTT-broker, zodat ook Node-RED, Loxone of Apple Home (Homebridge) ze kunnen gebruiken. Gebruikt u alleen Home Assistant, dan biedt de [integratie](https://github.com/ambientika-eu/HomeAssistant-integration-for-Ambientika) dezelfde waarden zonder broker.

## Wat u krijgt

- **Bediening:** bedrijfsmodus, ventilatorstand, vochtdrempel, schemersensor en een knop voor de filterreset
- **Sensoren:** temperatuur en luchtvochtigheid (ook gemiddeld over 30 minuten), luchtkwaliteit, filterstatus
- **NeuraCell-X®:** radonbescherming en dauwpuntregeling met de Ambientika-radonmeter en de Ambientika-dauwpuntregeling

## Voorwaarden

- De units zijn **ingesteld in de Ambientika-app** en werken daar.
- Een **MQTT-broker**, bijvoorbeeld de add-on Mosquitto, met gebruikersnaam en wachtwoord
- Uw **Ambientika-account**: e-mailadres en wachtwoord van de Ambientika-app

## Installatie

1. Open in Home Assistant de winkel voor apps: **Instellingen → Apps** (vóór Home Assistant 2026.2: **Instellingen → Add-ons → Add-on winkel**).
2. Kies in het menu met de drie puntjes rechtsboven **Repositories** en voeg dit adres toe:

   ```
   https://github.com/ambientika-eu/ambientika-ha-addon
   ```

3. Zoek naar **Ambientika MQTT Bridge** en installeer de add-on.
4. Vul in de configuratie het e-mailadres en wachtwoord van de Ambientika-app in en de gebruikersnaam en het wachtwoord van de MQTT-broker (`mqtt_username`, `mqtt_password`). Start daarna de add-on.

`MQTT connection failed (rc=5)` in het logboek betekent dat de gebruikersnaam of het wachtwoord van de broker ontbreekt of onjuist is.

## Met of zonder cloud

De Ambientika MQTT Bridge leest en bestuurt de units via de Ambientika-cloud en heeft daarom internet nodig.

Voor gevorderde gebruikers die onafhankelijk van onze servers willen zijn, is er de [Ambientika Local App](https://github.com/ambientika-eu/ambientika-local-app): in de lokale modus communiceren de units rechtstreeks met uw thuisserver, volledig zonder cloud. In Home Assistant verschijnen de units dan via MQTT, met dezelfde entiteiten als met de add-on Ambientika MQTT Bridge (`HA_DISCOVERY_PROFILE=addon`).

## Meer

- Dit is de korte handleiding. Alle instellingen, waarden en de volledige probleemoplossing staan in de [Engelse handleiding](https://github.com/ambientika-eu/ambientika-ha-addon/blob/main/README.md).
- Home Assistant toont de volledige documentatie op het tabblad **Documentatie** van de add-on.
- **Plattegrond met luchtstroom:** de gratis [Ambientika-webapp](https://app.ambientika.it) toont de units op uw eigen plattegrond en de lucht die ertussen stroomt. U meldt zich aan met hetzelfde Ambientika-account.
- Ondersteuning: info@ambientika.eu · [www.ambientika.eu](https://www.ambientika.eu)

*NeuraCell-X&reg; is een geregistreerd handelsmerk van S&uuml;dwind / Ambientika. Patent aangevraagd.*
