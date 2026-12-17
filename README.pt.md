🌐 [EN](https://github.com/ambientika-eu/ambientika-ha-addon/blob/main/README.md) · [DE](https://github.com/ambientika-eu/ambientika-ha-addon/blob/main/README.de.md) · [IT](https://github.com/ambientika-eu/ambientika-ha-addon/blob/main/README.it.md) · [FR](https://github.com/ambientika-eu/ambientika-ha-addon/blob/main/README.fr.md) · [ES](https://github.com/ambientika-eu/ambientika-ha-addon/blob/main/README.es.md) · [NL](https://github.com/ambientika-eu/ambientika-ha-addon/blob/main/README.nl.md) · [PL](https://github.com/ambientika-eu/ambientika-ha-addon/blob/main/README.pl.md) · **PT** · [SV](https://github.com/ambientika-eu/ambientika-ha-addon/blob/main/README.sv.md) · [DA](https://github.com/ambientika-eu/ambientika-ha-addon/blob/main/README.da.md) · [CS](https://github.com/ambientika-eu/ambientika-ha-addon/blob/main/README.cs.md) · [SL](https://github.com/ambientika-eu/ambientika-ha-addon/blob/main/README.sl.md)

# Ambientika MQTT Bridge para Home Assistant (add-on)

Repositório oficial de add-ons para as unidades de ventilação **Ambientika**. O add-on **Ambientika MQTT Bridge** leva as unidades para o Home Assistant por MQTT; aparecem lá por si mesmas. Desenvolvido e mantido pela **Südwind GmbH** (SUEDWIND S.R.L.), Appiano, Tirol do Sul, o fabricante da Ambientika.

O add-on publica as unidades no seu broker MQTT, para que também o Node-RED, o Loxone ou o Apple Home (Homebridge) as possam usar. Se usa apenas o Home Assistant, a [integração](https://github.com/ambientika-eu/HomeAssistant-integration-for-Ambientika) oferece os mesmos valores sem broker.

## O que obtém

- **Controlo:** modo de funcionamento, velocidade do ventilador, limiar de humidade, sensor crepuscular e um botão para a reposição do filtro
- **Sensores:** temperatura e humidade (também em média de 30 minutos), qualidade do ar, estado dos filtros
- **NeuraCell-X®:** proteção contra o radão e controlo do ponto de orvalho com o medidor de radão Ambientika e o controlo do ponto de orvalho Ambientika

## Requisitos

- As unidades estão **configuradas na app Ambientika** e funcionam nela.
- Um **broker MQTT**, por exemplo o add-on Mosquitto, com nome de utilizador e palavra-passe
- A sua **conta Ambientika**: endereço de e-mail e palavra-passe da app Ambientika

## Instalação

1. No Home Assistant abra a loja de aplicações: **Definições → Apps** (antes do Home Assistant 2026.2: **Definições → Add-ons → Add-on Store**).
2. No menu dos três pontos em cima à direita escolha **Repositories** e adicione este endereço:

   ```
   https://github.com/ambientika-eu/ambientika-ha-addon
   ```

3. Procure **Ambientika MQTT Bridge** e instale-o.
4. Na configuração introduza o endereço de e-mail e a palavra-passe da app Ambientika e o nome de utilizador e a palavra-passe do broker MQTT (`mqtt_username`, `mqtt_password`). Depois inicie o add-on.

`MQTT connection failed (rc=5)` no registo significa que o nome de utilizador ou a palavra-passe do broker faltam ou estão errados.

## Com ou sem cloud

A Ambientika MQTT Bridge lê e comanda as unidades através da cloud da Ambientika e precisa, por isso, de Internet.

Para os utilizadores avançados que querem ser independentes dos nossos servidores existe a [Ambientika Local App](https://github.com/ambientika-eu/ambientika-local-app): no seu modo local as unidades comunicam diretamente com o seu servidor doméstico, totalmente sem cloud. No Home Assistant as unidades aparecem então por MQTT, com as mesmas entidades do add-on Ambientika MQTT Bridge (`HA_DISCOVERY_PROFILE=addon`).

## Mais

- Este é o guia resumido. Todas as definições, os valores e a resolução de problemas completa estão no [guia em inglês](https://github.com/ambientika-eu/ambientika-ha-addon/blob/main/README.md).
- O Home Assistant mostra a documentação completa no separador **Documentação** do add-on.
- **Planta com o fluxo de ar:** a [aplicação web Ambientika](https://app.ambientika.it), gratuita, mostra as unidades na sua própria planta e o ar a circular entre elas. O acesso faz-se com a mesma conta Ambientika.
- Suporte: info@ambientika.eu · [www.ambientika.eu](https://www.ambientika.eu)

*NeuraCell-X&reg; é uma marca registada da S&uuml;dwind / Ambientika. Patente pendente.*
