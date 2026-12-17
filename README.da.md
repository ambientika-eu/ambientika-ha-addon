🌐 [EN](https://github.com/ambientika-eu/ambientika-ha-addon/blob/main/README.md) · [DE](https://github.com/ambientika-eu/ambientika-ha-addon/blob/main/README.de.md) · [IT](https://github.com/ambientika-eu/ambientika-ha-addon/blob/main/README.it.md) · [FR](https://github.com/ambientika-eu/ambientika-ha-addon/blob/main/README.fr.md) · [ES](https://github.com/ambientika-eu/ambientika-ha-addon/blob/main/README.es.md) · [NL](https://github.com/ambientika-eu/ambientika-ha-addon/blob/main/README.nl.md) · [PL](https://github.com/ambientika-eu/ambientika-ha-addon/blob/main/README.pl.md) · [PT](https://github.com/ambientika-eu/ambientika-ha-addon/blob/main/README.pt.md) · [SV](https://github.com/ambientika-eu/ambientika-ha-addon/blob/main/README.sv.md) · **DA** · [CS](https://github.com/ambientika-eu/ambientika-ha-addon/blob/main/README.cs.md) · [SL](https://github.com/ambientika-eu/ambientika-ha-addon/blob/main/README.sl.md)

# Ambientika MQTT Bridge til Home Assistant (tilføjelse)

Officielt repository med tilføjelser til **Ambientikas** ventilationsenheder. Tilføjelsen **Ambientika MQTT Bridge** bringer enhederne ind i Home Assistant via MQTT; de dukker op dér af sig selv. Udviklet og vedligeholdt af **Südwind GmbH** (SUEDWIND S.R.L.), Eppan, Sydtyrol, producenten af Ambientika.

Tilføjelsen offentliggør enhederne på din MQTT-broker, så også Node-RED, Loxone eller Apple Home (Homebridge) kan bruge dem. Bruger du kun Home Assistant, giver [integrationen](https://github.com/ambientika-eu/HomeAssistant-integration-for-Ambientika) de samme værdier uden broker.

## Det får du

- **Betjening:** driftstilstand, ventilatortrin, fugttærskel, skumringssensor og en knap til filternulstilling
- **Sensorer:** temperatur og luftfugtighed (også som gennemsnit over 30 minutter), luftkvalitet, filterstatus
- **NeuraCell-X®:** radonbeskyttelse og dugpunktsstyring med Ambientikas radonmåler og Ambientikas dugpunktsstyring

## Forudsætninger

- Enhederne er **sat op i Ambientika-appen** og virker der.
- En **MQTT-broker**, for eksempel tilføjelsen Mosquitto, med brugernavn og adgangskode
- Din **Ambientika-konto**: e-mailadresse og adgangskode til Ambientika-appen

## Installation

1. Åbn butikken med apps i Home Assistant: **Indstillinger → Apps** (før Home Assistant 2026.2: **Indstillinger → Add-ons → Add-on Store**).
2. Vælg **Repositories** i menuen med de tre prikker øverst til højre, og tilføj denne adresse:

   ```
   https://github.com/ambientika-eu/ambientika-ha-addon
   ```

3. Søg efter **Ambientika MQTT Bridge**, og installer tilføjelsen.
4. Angiv e-mailadresse og adgangskode til Ambientika-appen samt MQTT-brokerens brugernavn og adgangskode (`mqtt_username`, `mqtt_password`) i konfigurationen. Start derefter tilføjelsen.

`MQTT connection failed (rc=5)` i loggen betyder, at brokerens brugernavn eller adgangskode mangler eller er forkert.

## Med eller uden cloud

Ambientika MQTT Bridge læser og styrer enhederne via Ambientika-clouden og kræver derfor internet.

Til avancerede brugere, der vil være uafhængige af vores servere, findes [Ambientika Local App](https://github.com/ambientika-eu/ambientika-local-app): i lokal tilstand kommunikerer enhederne direkte med din hjemmeserver, helt uden cloud. I Home Assistant vises enhederne så via MQTT, med de samme entiteter som med tilføjelsen Ambientika MQTT Bridge (`HA_DISCOVERY_PROFILE=addon`).

## Mere

- Dette er den korte vejledning. Alle indstillinger, værdier og den fulde fejlfinding står i den [engelske vejledning](https://github.com/ambientika-eu/ambientika-ha-addon/blob/main/README.md).
- Home Assistant viser den fulde dokumentation på fanen **Dokumentation** for tilføjelsen.
- **Plantegning med luftstrøm:** den gratis [Ambientika-webapp](https://app.ambientika.it) viser enhederne på din egen plantegning og luften, der bevæger sig mellem dem. Du logger ind med den samme Ambientika-konto.
- Support: info@ambientika.eu · [www.ambientika.eu](https://www.ambientika.eu)

*NeuraCell-X&reg; er et registreret varemærke tilhørende S&uuml;dwind / Ambientika. Patentanmeldt.*
