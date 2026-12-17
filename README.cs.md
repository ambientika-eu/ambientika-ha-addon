🌐 [EN](https://github.com/ambientika-eu/ambientika-ha-addon/blob/main/README.md) · [DE](https://github.com/ambientika-eu/ambientika-ha-addon/blob/main/README.de.md) · [IT](https://github.com/ambientika-eu/ambientika-ha-addon/blob/main/README.it.md) · [FR](https://github.com/ambientika-eu/ambientika-ha-addon/blob/main/README.fr.md) · [ES](https://github.com/ambientika-eu/ambientika-ha-addon/blob/main/README.es.md) · [NL](https://github.com/ambientika-eu/ambientika-ha-addon/blob/main/README.nl.md) · [PL](https://github.com/ambientika-eu/ambientika-ha-addon/blob/main/README.pl.md) · [PT](https://github.com/ambientika-eu/ambientika-ha-addon/blob/main/README.pt.md) · [SV](https://github.com/ambientika-eu/ambientika-ha-addon/blob/main/README.sv.md) · [DA](https://github.com/ambientika-eu/ambientika-ha-addon/blob/main/README.da.md) · **CS** · [SL](https://github.com/ambientika-eu/ambientika-ha-addon/blob/main/README.sl.md)

# Ambientika MQTT Bridge pro Home Assistant (doplněk)

Oficiální repozitář doplňků pro větrací jednotky **Ambientika**. Doplněk **Ambientika MQTT Bridge** přivádí jednotky do Home Assistant přes MQTT; objeví se tam samy. Vyvíjí a spravuje **Südwind GmbH** (SUEDWIND S.R.L.), Eppan, Jižní Tyrolsko, výrobce Ambientika.

Doplněk zveřejňuje jednotky na vašem MQTT brokeru, takže je mohou používat také Node-RED, Loxone nebo Apple Home (Homebridge). Pokud používáte jen Home Assistant, nabízí [integrace](https://github.com/ambientika-eu/HomeAssistant-integration-for-Ambientika) stejné hodnoty bez brokeru.

## Co získáte

- **Ovládání:** provozní režim, stupeň ventilátoru, práh vlhkosti, soumrakový senzor a tlačítko pro reset filtru
- **Senzory:** teplota a vlhkost (také průměr za 30 minut), kvalita vzduchu, stav filtrů
- **NeuraCell-X®:** ochrana proti radonu a řízení podle rosného bodu s měřičem radonu Ambientika a řízením podle rosného bodu Ambientika

## Předpoklady

- Jednotky jsou **nastavené v aplikaci Ambientika** a fungují v ní.
- **MQTT broker**, například doplněk Mosquitto, s uživatelským jménem a heslem
- Váš **účet Ambientika**: e-mailová adresa a heslo aplikace Ambientika

## Instalace

1. V Home Assistant otevřete obchod s aplikacemi: **Nastavení → Apps** (před Home Assistant 2026.2: **Nastavení → Doplňky → Obchod s doplňky**).
2. V nabídce se třemi tečkami vpravo nahoře zvolte **Repositories** a přidejte tuto adresu:

   ```
   https://github.com/ambientika-eu/ambientika-ha-addon
   ```

3. Vyhledejte **Ambientika MQTT Bridge** a doplněk nainstalujte.
4. V konfiguraci zadejte e-mailovou adresu a heslo aplikace Ambientika a uživatelské jméno a heslo MQTT brokeru (`mqtt_username`, `mqtt_password`). Poté doplněk spusťte.

`MQTT connection failed (rc=5)` v protokolu znamená, že uživatelské jméno nebo heslo brokeru chybí nebo je chybné.

## S cloudem nebo bez něj

Ambientika MQTT Bridge čte a ovládá jednotky přes cloud Ambientika, proto potřebuje internet.

Pro pokročilé uživatele, kteří chtějí být nezávislí na našich serverech, je tu [Ambientika Local App](https://github.com/ambientika-eu/ambientika-local-app): v lokálním režimu komunikují jednotky přímo s vaším domácím serverem, zcela bez cloudu. V Home Assistant se pak jednotky objeví přes MQTT, se stejnými entitami jako s doplňkem Ambientika MQTT Bridge (`HA_DISCOVERY_PROFILE=addon`).

## Další

- Toto je stručný návod. Všechna nastavení, hodnoty a úplné řešení potíží najdete v [anglickém návodu](https://github.com/ambientika-eu/ambientika-ha-addon/blob/main/README.md).
- Home Assistant zobrazuje úplnou dokumentaci na kartě **Dokumentace** doplňku.
- **Půdorys s prouděním vzduchu:** bezplatná [webová aplikace Ambientika](https://app.ambientika.it) ukazuje jednotky na vašem vlastním půdorysu a vzduch, který mezi nimi proudí. Přihlašuje se stejným účtem Ambientika.
- Podpora: info@ambientika.eu · [www.ambientika.eu](https://www.ambientika.eu)

*NeuraCell-X&reg; je registrovaná ochranná známka společnosti S&uuml;dwind / Ambientika. Podána patentová přihláška.*
