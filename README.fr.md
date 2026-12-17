🌐 [EN](https://github.com/ambientika-eu/ambientika-ha-addon/blob/main/README.md) · [DE](https://github.com/ambientika-eu/ambientika-ha-addon/blob/main/README.de.md) · [IT](https://github.com/ambientika-eu/ambientika-ha-addon/blob/main/README.it.md) · **FR** · [ES](https://github.com/ambientika-eu/ambientika-ha-addon/blob/main/README.es.md) · [NL](https://github.com/ambientika-eu/ambientika-ha-addon/blob/main/README.nl.md) · [PL](https://github.com/ambientika-eu/ambientika-ha-addon/blob/main/README.pl.md) · [PT](https://github.com/ambientika-eu/ambientika-ha-addon/blob/main/README.pt.md) · [SV](https://github.com/ambientika-eu/ambientika-ha-addon/blob/main/README.sv.md) · [DA](https://github.com/ambientika-eu/ambientika-ha-addon/blob/main/README.da.md) · [CS](https://github.com/ambientika-eu/ambientika-ha-addon/blob/main/README.cs.md) · [SL](https://github.com/ambientika-eu/ambientika-ha-addon/blob/main/README.sl.md)

# Ambientika MQTT Bridge pour Home Assistant (module complémentaire)

Dépôt officiel de modules complémentaires pour les unités de ventilation **Ambientika**. Le module complémentaire **Ambientika MQTT Bridge** amène les unités dans Home Assistant via MQTT ; elles y apparaissent d'elles-mêmes. Développé et maintenu par **Südwind GmbH** (SUEDWIND S.R.L.), Appiano, Tyrol du Sud, le fabricant d'Ambientika.

Le module complémentaire publie les unités sur votre broker MQTT, de sorte que Node-RED, Loxone ou Apple Home (Homebridge) peuvent aussi les utiliser. Si vous n'utilisez que Home Assistant, l'[intégration](https://github.com/ambientika-eu/HomeAssistant-integration-for-Ambientika) offre les mêmes valeurs sans broker.

## Ce que vous obtenez

- **Commandes :** mode de fonctionnement, vitesse du ventilateur, seuil d'humidité, capteur crépusculaire et un bouton pour la réinitialisation du filtre
- **Capteurs :** température et humidité (aussi en moyenne sur 30 minutes), qualité de l'air, état des filtres
- **NeuraCell-X® :** protection radon et gestion du point de rosée avec le détecteur de radon Ambientika et la commande de point de rosée Ambientika

## Prérequis

- Les unités sont **configurées dans l'application Ambientika** et y fonctionnent.
- Un **broker MQTT**, par exemple le module complémentaire Mosquitto, avec un nom d'utilisateur et un mot de passe
- Votre **compte Ambientika** : adresse e-mail et mot de passe de l'application Ambientika

## Installation

1. Dans Home Assistant, ouvrez la boutique des applications : **Paramètres → Apps** (avant Home Assistant 2026.2 : **Paramètres → Modules complémentaires → Boutique des modules complémentaires**).
2. Dans le menu à trois points en haut à droite, choisissez **Repositories** et ajoutez cette adresse :

   ```
   https://github.com/ambientika-eu/ambientika-ha-addon
   ```

3. Recherchez **Ambientika MQTT Bridge** et installez-le.
4. Dans la configuration, saisissez l'adresse e-mail et le mot de passe de l'application Ambientika ainsi que le nom d'utilisateur et le mot de passe du broker MQTT (`mqtt_username`, `mqtt_password`). Démarrez ensuite le module complémentaire.

`MQTT connection failed (rc=5)` dans le journal signifie que le nom d'utilisateur ou le mot de passe du broker manque ou est incorrect.

## Avec ou sans cloud

L'Ambientika MQTT Bridge lit et pilote les unités via le cloud Ambientika et a donc besoin d'Internet.

Pour les utilisateurs avancés qui veulent être indépendants de nos serveurs, il y a l'[Ambientika Local App](https://github.com/ambientika-eu/ambientika-local-app) : dans son mode local, les unités communiquent directement avec votre serveur domestique, entièrement sans cloud. Dans Home Assistant, les unités apparaissent alors via MQTT, avec les mêmes entités qu'avec le module complémentaire Ambientika MQTT Bridge (`HA_DISCOVERY_PROFILE=addon`).

## En savoir plus

- Ceci est le guide abrégé. Tous les réglages, toutes les valeurs et le dépannage complet se trouvent dans le [guide en anglais](https://github.com/ambientika-eu/ambientika-ha-addon/blob/main/README.md).
- Home Assistant affiche la documentation complète dans l'onglet **Documentation** du module complémentaire.
- **Plan avec le flux d'air :** l'[application web Ambientika](https://app.ambientika.it), gratuite, montre les unités sur votre propre plan et l'air qui circule entre elles. On s'y connecte avec le même compte Ambientika.
- Assistance : info@ambientika.eu · [www.ambientika.eu](https://www.ambientika.eu)

*NeuraCell-X&reg; est une marque déposée de S&uuml;dwind / Ambientika. Brevet en instance.*
