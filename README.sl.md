🌐 [EN](https://github.com/ambientika-eu/ambientika-ha-addon/blob/main/README.md) · [DE](https://github.com/ambientika-eu/ambientika-ha-addon/blob/main/README.de.md) · [IT](https://github.com/ambientika-eu/ambientika-ha-addon/blob/main/README.it.md) · [FR](https://github.com/ambientika-eu/ambientika-ha-addon/blob/main/README.fr.md) · [ES](https://github.com/ambientika-eu/ambientika-ha-addon/blob/main/README.es.md) · [NL](https://github.com/ambientika-eu/ambientika-ha-addon/blob/main/README.nl.md) · [PL](https://github.com/ambientika-eu/ambientika-ha-addon/blob/main/README.pl.md) · [PT](https://github.com/ambientika-eu/ambientika-ha-addon/blob/main/README.pt.md) · [SV](https://github.com/ambientika-eu/ambientika-ha-addon/blob/main/README.sv.md) · [DA](https://github.com/ambientika-eu/ambientika-ha-addon/blob/main/README.da.md) · [CS](https://github.com/ambientika-eu/ambientika-ha-addon/blob/main/README.cs.md) · **SL**

# Ambientika MQTT Bridge za Home Assistant (dodatek)

Uradni repozitorij dodatkov za prezračevalne naprave **Ambientika**. Dodatek **Ambientika MQTT Bridge** pripelje naprave v Home Assistant prek MQTT; tam se prikažejo same. Razvija in vzdržuje **Südwind GmbH** (SUEDWIND S.R.L.), Eppan, Južna Tirolska, proizvajalec naprav Ambientika.

Dodatek objavi naprave na vašem posredniku MQTT, tako da jih lahko uporabljajo tudi Node-RED, Loxone ali Apple Home (Homebridge). Če uporabljate samo Home Assistant, ponuja [integracija](https://github.com/ambientika-eu/HomeAssistant-integration-for-Ambientika) enake vrednosti brez posrednika.

## Kaj dobite

- **Upravljanje:** način delovanja, stopnja ventilatorja, prag vlažnosti, senzor mraka in gumb za ponastavitev filtra
- **Senzorji:** temperatura in vlažnost zraka (tudi povprečje 30 minut), kakovost zraka, stanje filtrov
- **NeuraCell-X®:** zaščita pred radonom in krmiljenje glede na rosišče z merilnikom radona Ambientika in krmilnikom rosišča Ambientika

## Pogoji

- Naprave so **nastavljene v aplikaciji Ambientika** in tam delujejo.
- **Posrednik MQTT**, na primer dodatek Mosquitto, z uporabniškim imenom in geslom
- Vaš **račun Ambientika**: e-poštni naslov in geslo aplikacije Ambientika

## Namestitev

1. V Home Assistantu odprite trgovino z aplikacijami: **Nastavitve → Apps** (pred Home Assistant 2026.2: **Nastavitve → Add-ons → Add-on Store**).
2. V meniju s tremi pikami zgoraj desno izberite **Repositories** in dodajte ta naslov:

   ```
   https://github.com/ambientika-eu/ambientika-ha-addon
   ```

3. Poiščite **Ambientika MQTT Bridge** in namestite dodatek.
4. V konfiguracijo vnesite e-poštni naslov in geslo aplikacije Ambientika ter uporabniško ime in geslo posrednika MQTT (`mqtt_username`, `mqtt_password`). Nato zaženite dodatek.

`MQTT connection failed (rc=5)` v dnevniku pomeni, da uporabniško ime ali geslo posrednika manjka ali je napačno.

## Z oblakom ali brez njega

Ambientika MQTT Bridge bere in upravlja naprave prek oblaka Ambientika, zato potrebuje internet.

Za napredne uporabnike, ki želijo biti neodvisni od naših strežnikov, je na voljo [Ambientika Local App](https://github.com/ambientika-eu/ambientika-local-app): v lokalnem načinu naprave komunicirajo neposredno z vašim domačim strežnikom, povsem brez oblaka. V Home Assistantu se naprave nato prikažejo prek MQTT, z enakimi entitetami kot z dodatkom Ambientika MQTT Bridge (`HA_DISCOVERY_PROFILE=addon`).

## Več

- To so kratka navodila. Vse nastavitve, vrednosti in celotno odpravljanje težav so v [angleških navodilih](https://github.com/ambientika-eu/ambientika-ha-addon/blob/main/README.md).
- Home Assistant prikaže celotno dokumentacijo na zavihku **Dokumentacija** dodatka.
- **Tloris s tokom zraka:** brezplačna [spletna aplikacija Ambientika](https://app.ambientika.it) prikazuje naprave na vašem tlorisu in zrak, ki se giblje med njimi. Prijavite se z istim računom Ambientika.
- Podpora: info@ambientika.eu · [www.ambientika.eu](https://www.ambientika.eu)

*NeuraCell-X&reg; je registrirana blagovna znamka podjetja S&uuml;dwind / Ambientika. V postopku patentiranja.*
