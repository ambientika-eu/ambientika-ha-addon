🌐 [EN](https://github.com/ambientika-eu/ambientika-ha-addon/blob/main/README.md) · [DE](https://github.com/ambientika-eu/ambientika-ha-addon/blob/main/README.de.md) · [IT](https://github.com/ambientika-eu/ambientika-ha-addon/blob/main/README.it.md) · [FR](https://github.com/ambientika-eu/ambientika-ha-addon/blob/main/README.fr.md) · **ES** · [NL](https://github.com/ambientika-eu/ambientika-ha-addon/blob/main/README.nl.md) · [PL](https://github.com/ambientika-eu/ambientika-ha-addon/blob/main/README.pl.md) · [PT](https://github.com/ambientika-eu/ambientika-ha-addon/blob/main/README.pt.md) · [SV](https://github.com/ambientika-eu/ambientika-ha-addon/blob/main/README.sv.md) · [DA](https://github.com/ambientika-eu/ambientika-ha-addon/blob/main/README.da.md) · [CS](https://github.com/ambientika-eu/ambientika-ha-addon/blob/main/README.cs.md) · [SL](https://github.com/ambientika-eu/ambientika-ha-addon/blob/main/README.sl.md)

# Ambientika MQTT Bridge para Home Assistant (complemento)

Repositorio oficial de complementos para los equipos de ventilación **Ambientika**. El complemento **Ambientika MQTT Bridge** lleva los equipos a Home Assistant por MQTT; aparecen allí por sí solos. Desarrollado y mantenido por **Südwind GmbH** (SUEDWIND S.R.L.), Appiano, Tirol del Sur, el fabricante de Ambientika.

El complemento publica los equipos en su broker MQTT, de modo que también Node-RED, Loxone o Apple Home (Homebridge) pueden usarlos. Si solo usa Home Assistant, la [integración](https://github.com/ambientika-eu/HomeAssistant-integration-for-Ambientika) ofrece los mismos valores sin broker.

## Qué obtiene

- **Control:** modo de funcionamiento, velocidad del ventilador, umbral de humedad, sensor crepuscular y un botón para el reinicio del filtro
- **Sensores:** temperatura y humedad (también como media de 30 minutos), calidad del aire, estado de los filtros
- **NeuraCell-X®:** protección contra el radón y control del punto de rocío con el medidor de radón Ambientika y el control de punto de rocío Ambientika

## Requisitos

- Los equipos están **configurados en la app Ambientika** y funcionan allí.
- Un **broker MQTT**, por ejemplo el complemento Mosquitto, con nombre de usuario y contraseña
- Su **cuenta de Ambientika**: correo electrónico y contraseña de la app Ambientika

## Instalación

1. En Home Assistant abra la tienda de aplicaciones: **Ajustes → Apps** (antes de Home Assistant 2026.2: **Ajustes → Complementos → Tienda de complementos**).
2. En el menú de tres puntos de arriba a la derecha elija **Repositories** y añada esta dirección:

   ```
   https://github.com/ambientika-eu/ambientika-ha-addon
   ```

3. Busque **Ambientika MQTT Bridge** e instálelo.
4. En la configuración introduzca el correo electrónico y la contraseña de la app Ambientika y el nombre de usuario y la contraseña del broker MQTT (`mqtt_username`, `mqtt_password`). Después inicie el complemento.

`MQTT connection failed (rc=5)` en el registro significa que falta el nombre de usuario o la contraseña del broker, o que son incorrectos.

## Con o sin nube

La Ambientika MQTT Bridge lee y controla los equipos a través de la nube de Ambientika, por lo que necesita internet.

Para los usuarios avanzados que quieren ser independientes de nuestros servidores existe la [Ambientika Local App](https://github.com/ambientika-eu/ambientika-local-app): en su modo local los equipos se comunican directamente con su servidor doméstico, completamente sin la nube. En Home Assistant los equipos aparecen entonces por MQTT, con las mismas entidades que con el complemento Ambientika MQTT Bridge (`HA_DISCOVERY_PROFILE=addon`).

## Más

- Esta es la guía breve. Todos los ajustes, los valores y la solución de problemas completa están en la [guía en inglés](https://github.com/ambientika-eu/ambientika-ha-addon/blob/main/README.md).
- Home Assistant muestra la documentación completa en la pestaña **Documentación** del complemento.
- **Plano con el flujo de aire:** la [aplicación web Ambientika](https://app.ambientika.it), gratuita, muestra los equipos en su propio plano y el aire que se mueve entre ellos. Se accede con la misma cuenta de Ambientika.
- Soporte: info@ambientika.eu · [www.ambientika.eu](https://www.ambientika.eu)

*NeuraCell-X&reg; es una marca registrada de S&uuml;dwind / Ambientika. Patente en trámite.*
