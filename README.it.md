🌐 [EN](https://github.com/ambientika-eu/ambientika-ha-addon/blob/main/README.md) · [DE](https://github.com/ambientika-eu/ambientika-ha-addon/blob/main/README.de.md) · **IT** · [FR](https://github.com/ambientika-eu/ambientika-ha-addon/blob/main/README.fr.md) · [ES](https://github.com/ambientika-eu/ambientika-ha-addon/blob/main/README.es.md) · [NL](https://github.com/ambientika-eu/ambientika-ha-addon/blob/main/README.nl.md) · [PL](https://github.com/ambientika-eu/ambientika-ha-addon/blob/main/README.pl.md) · [PT](https://github.com/ambientika-eu/ambientika-ha-addon/blob/main/README.pt.md) · [SV](https://github.com/ambientika-eu/ambientika-ha-addon/blob/main/README.sv.md) · [DA](https://github.com/ambientika-eu/ambientika-ha-addon/blob/main/README.da.md) · [CS](https://github.com/ambientika-eu/ambientika-ha-addon/blob/main/README.cs.md) · [SL](https://github.com/ambientika-eu/ambientika-ha-addon/blob/main/README.sl.md)

# Ambientika MQTT Bridge per Home Assistant (componente aggiuntivo)

Repository ufficiale dei componenti aggiuntivi per le unità di ventilazione **Ambientika**. Il componente aggiuntivo **Ambientika MQTT Bridge** porta le unità in Home Assistant tramite MQTT; vi compaiono da sole. Sviluppato e mantenuto da **Südwind GmbH** (SUEDWIND S.R.L.), Appiano, Alto Adige, il produttore di Ambientika.

Il componente aggiuntivo pubblica le unità sul vostro broker MQTT, così anche Node-RED, Loxone o Apple Home (Homebridge) possono usarle. Chi usa solo Home Assistant ottiene gli stessi valori senza broker con l'[integrazione](https://github.com/ambientika-eu/HomeAssistant-integration-for-Ambientika).

## Cosa si ottiene

- **Comandi:** modalità di funzionamento, velocità del ventilatore, soglia di umidità, sensore crepuscolare e un pulsante per il reset filtro
- **Sensori:** temperatura e umidità (anche come media su 30 minuti), qualità dell'aria, stato dei filtri
- **NeuraCell-X®:** protezione dal radon e controllo del punto di rugiada con il misuratore di radon Ambientika e il controllo del punto di rugiada Ambientika

## Requisiti

- Le unità sono **configurate nell'app Ambientika** e lì funzionano.
- Un **broker MQTT**, ad esempio il componente aggiuntivo Mosquitto, con nome utente e password
- Il vostro **account Ambientika**: indirizzo e-mail e password dell'app Ambientika

## Installazione

1. In Home Assistant aprite lo store delle app: **Impostazioni → Apps** (prima di Home Assistant 2026.2: **Impostazioni → Componenti aggiuntivi → Raccolta di componenti aggiuntivi**).
2. Nel menu con i tre puntini in alto a destra scegliete **Repositories** e aggiungete questo indirizzo:

   ```
   https://github.com/ambientika-eu/ambientika-ha-addon
   ```

3. Cercate **Ambientika MQTT Bridge** e installatelo.
4. Nella configurazione inserite indirizzo e-mail e password dell'app Ambientika e nome utente e password del broker MQTT (`mqtt_username`, `mqtt_password`). Poi avviate il componente aggiuntivo.

`MQTT connection failed (rc=5)` nel registro significa che nome utente o password del broker mancano o sono errati.

## Con o senza cloud

La Ambientika MQTT Bridge legge e comanda le unità tramite il cloud Ambientika e ha quindi bisogno di internet.

Per gli utenti esperti che vogliono essere indipendenti dai nostri server c'è la [Ambientika Local App](https://github.com/ambientika-eu/ambientika-local-app): nella sua modalità locale le unità comunicano direttamente con il vostro server di casa, completamente senza cloud. In Home Assistant le unità compaiono allora tramite MQTT, con le stesse entità del componente aggiuntivo Ambientika MQTT Bridge (`HA_DISCOVERY_PROFILE=addon`).

## Altro

- Questa è la guida breve. Tutte le impostazioni, i valori e la risoluzione dei problemi completa si trovano nella [guida in inglese](https://github.com/ambientika-eu/ambientika-ha-addon/blob/main/README.md).
- Home Assistant mostra la documentazione completa nella scheda **Documentazione** del componente aggiuntivo.
- **Planimetria con il flusso d'aria:** la [web app Ambientika](https://app.ambientika.it), gratuita, mostra le unità sulla vostra planimetria e l'aria che si muove tra di esse. Si accede con lo stesso account Ambientika.
- Assistenza: info@ambientika.eu · [www.ambientika.eu](https://www.ambientika.eu)

*NeuraCell-X&reg; è un marchio registrato di S&uuml;dwind / Ambientika. In attesa di brevetto.*
