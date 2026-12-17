🌐 [EN](https://github.com/ambientika-eu/ambientika-ha-addon/blob/main/README.md) · [DE](https://github.com/ambientika-eu/ambientika-ha-addon/blob/main/README.de.md) · [IT](https://github.com/ambientika-eu/ambientika-ha-addon/blob/main/README.it.md) · [FR](https://github.com/ambientika-eu/ambientika-ha-addon/blob/main/README.fr.md) · [ES](https://github.com/ambientika-eu/ambientika-ha-addon/blob/main/README.es.md) · [NL](https://github.com/ambientika-eu/ambientika-ha-addon/blob/main/README.nl.md) · [PL](https://github.com/ambientika-eu/ambientika-ha-addon/blob/main/README.pl.md) · [PT](https://github.com/ambientika-eu/ambientika-ha-addon/blob/main/README.pt.md) · **SV** · [DA](https://github.com/ambientika-eu/ambientika-ha-addon/blob/main/README.da.md) · [CS](https://github.com/ambientika-eu/ambientika-ha-addon/blob/main/README.cs.md) · [SL](https://github.com/ambientika-eu/ambientika-ha-addon/blob/main/README.sl.md)

# Ambientika MQTT Bridge för Home Assistant (tillägg)

Officiellt tilläggsrepository för **Ambientikas** ventilationsaggregat. Tillägget **Ambientika MQTT Bridge** tar aggregaten till Home Assistant via MQTT; de dyker upp där av sig själva. Utvecklad och underhållen av **Südwind GmbH** (SUEDWIND S.R.L.), Eppan, Sydtyrolen, tillverkaren av Ambientika.

Tillägget publicerar aggregaten på din MQTT-broker, så att även Node-RED, Loxone eller Apple Home (Homebridge) kan använda dem. Om du bara använder Home Assistant ger [integrationen](https://github.com/ambientika-eu/HomeAssistant-integration-for-Ambientika) samma värden utan broker.

## Det här får du

- **Styrning:** driftläge, fläktsteg, fukttröskel, skymningssensor och en knapp för filteråterställning
- **Sensorer:** temperatur och luftfuktighet (även som medelvärde över 30 minuter), luftkvalitet, filterstatus
- **NeuraCell-X®:** radonskydd och daggpunktsstyrning med Ambientikas radonmätare och Ambientikas daggpunktsstyrning

## Förutsättningar

- Aggregaten är **konfigurerade i Ambientika-appen** och fungerar där.
- En **MQTT-broker**, till exempel tillägget Mosquitto, med användarnamn och lösenord
- Ditt **Ambientika-konto**: e-postadress och lösenord för Ambientika-appen

## Installation

1. Öppna butiken för appar i Home Assistant: **Inställningar → Apps** (före Home Assistant 2026.2: **Inställningar → Tillägg → Tilläggsbutik**).
2. Välj **Repositories** i menyn med tre punkter uppe till höger och lägg till den här adressen:

   ```
   https://github.com/ambientika-eu/ambientika-ha-addon
   ```

3. Sök efter **Ambientika MQTT Bridge** och installera tillägget.
4. Ange e-postadress och lösenord för Ambientika-appen samt MQTT-brokerns användarnamn och lösenord (`mqtt_username`, `mqtt_password`) i konfigurationen. Starta sedan tillägget.

`MQTT connection failed (rc=5)` i loggen betyder att brokerns användarnamn eller lösenord saknas eller är fel.

## Med eller utan moln

Ambientika MQTT Bridge läser och styr aggregaten via Ambientikas moln och behöver därför internet.

För avancerade användare som vill vara oberoende av våra servrar finns [Ambientika Local App](https://github.com/ambientika-eu/ambientika-local-app): i lokalt läge kommunicerar aggregaten direkt med din hemserver, helt utan moln. I Home Assistant visas aggregaten då via MQTT, med samma entiteter som med tillägget Ambientika MQTT Bridge (`HA_DISCOVERY_PROFILE=addon`).

## Mer

- Det här är den korta guiden. Alla inställningar, värden och den fullständiga felsökningen finns i den [engelska guiden](https://github.com/ambientika-eu/ambientika-ha-addon/blob/main/README.md).
- Home Assistant visar den fullständiga dokumentationen på fliken **Dokumentation** för tillägget.
- **Planritning med luftflöde:** den kostnadsfria [Ambientika-webbappen](https://app.ambientika.it) visar aggregaten på din egen planritning och luften som rör sig mellan dem. Du loggar in med samma Ambientika-konto.
- Support: info@ambientika.eu · [www.ambientika.eu](https://www.ambientika.eu)

*NeuraCell-X&reg; är ett registrerat varumärke som tillhör S&uuml;dwind / Ambientika. Patentsökt.*
