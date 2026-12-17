🌐 [EN](https://github.com/ambientika-eu/ambientika-ha-addon/blob/main/README.md) · [DE](https://github.com/ambientika-eu/ambientika-ha-addon/blob/main/README.de.md) · [IT](https://github.com/ambientika-eu/ambientika-ha-addon/blob/main/README.it.md) · [FR](https://github.com/ambientika-eu/ambientika-ha-addon/blob/main/README.fr.md) · [ES](https://github.com/ambientika-eu/ambientika-ha-addon/blob/main/README.es.md) · [NL](https://github.com/ambientika-eu/ambientika-ha-addon/blob/main/README.nl.md) · **PL** · [PT](https://github.com/ambientika-eu/ambientika-ha-addon/blob/main/README.pt.md) · [SV](https://github.com/ambientika-eu/ambientika-ha-addon/blob/main/README.sv.md) · [DA](https://github.com/ambientika-eu/ambientika-ha-addon/blob/main/README.da.md) · [CS](https://github.com/ambientika-eu/ambientika-ha-addon/blob/main/README.cs.md) · [SL](https://github.com/ambientika-eu/ambientika-ha-addon/blob/main/README.sl.md)

# Ambientika MQTT Bridge dla Home Assistant (dodatek)

Oficjalne repozytorium dodatków dla urządzeń wentylacyjnych **Ambientika**. Dodatek **Ambientika MQTT Bridge** wprowadza urządzenia do Home Assistant przez MQTT; pojawiają się tam same. Opracowane i utrzymywane przez **Südwind GmbH** (SUEDWIND S.R.L.), Eppan, Południowy Tyrol, producenta Ambientika.

Dodatek publikuje urządzenia w Twoim brokerze MQTT, dzięki czemu mogą z nich korzystać także Node-RED, Loxone lub Apple Home (Homebridge). Jeśli używasz tylko Home Assistant, [integracja](https://github.com/ambientika-eu/HomeAssistant-integration-for-Ambientika) daje te same wartości bez brokera.

## Co otrzymujesz

- **Sterowanie:** tryb pracy, bieg wentylatora, próg wilgotności, czujnik zmierzchu oraz przycisk resetu filtra
- **Czujniki:** temperatura i wilgotność (także uśrednione z 30 minut), jakość powietrza, stan filtrów
- **NeuraCell-X®:** ochrona przed radonem i sterowanie punktem rosy z miernikiem radonu Ambientika i sterownikiem punktu rosy Ambientika

## Wymagania

- Urządzenia są **skonfigurowane w aplikacji Ambientika** i tam działają.
- **Broker MQTT**, na przykład dodatek Mosquitto, z nazwą użytkownika i hasłem
- Twoje **konto Ambientika**: adres e-mail i hasło aplikacji Ambientika

## Instalacja

1. W Home Assistant otwórz sklep z aplikacjami: **Ustawienia → Apps** (przed Home Assistant 2026.2: **Ustawienia → Dodatki → Sklep z dodatkami**).
2. W menu z trzema kropkami u góry po prawej wybierz **Repositories** i dodaj ten adres:

   ```
   https://github.com/ambientika-eu/ambientika-ha-addon
   ```

3. Wyszukaj **Ambientika MQTT Bridge** i zainstaluj dodatek.
4. W konfiguracji wpisz adres e-mail i hasło aplikacji Ambientika oraz nazwę użytkownika i hasło brokera MQTT (`mqtt_username`, `mqtt_password`). Następnie uruchom dodatek.

`MQTT connection failed (rc=5)` w dzienniku oznacza, że brakuje nazwy użytkownika lub hasła brokera albo są one błędne.

## Z chmurą lub bez

Ambientika MQTT Bridge odczytuje urządzenia i steruje nimi przez chmurę Ambientika, dlatego potrzebuje internetu.

Dla zaawansowanych użytkowników, którzy chcą być niezależni od naszych serwerów, jest [Ambientika Local App](https://github.com/ambientika-eu/ambientika-local-app): w trybie lokalnym urządzenia komunikują się bezpośrednio z Twoim serwerem domowym, całkowicie bez chmury. W Home Assistant urządzenia pojawiają się wtedy przez MQTT, z tymi samymi encjami co z dodatkiem Ambientika MQTT Bridge (`HA_DISCOVERY_PROFILE=addon`).

## Więcej

- To jest skrócona instrukcja. Wszystkie ustawienia, wartości i pełne rozwiązywanie problemów znajdują się w [instrukcji po angielsku](https://github.com/ambientika-eu/ambientika-ha-addon/blob/main/README.md).
- Home Assistant pokazuje pełną dokumentację na karcie **Dokumentacja** dodatku.
- **Rzut mieszkania z przepływem powietrza:** bezpłatna [aplikacja internetowa Ambientika](https://app.ambientika.it) pokazuje urządzenia na Twoim własnym rzucie i powietrze przepływające między nimi. Logowanie odbywa się tym samym kontem Ambientika.
- Wsparcie: info@ambientika.eu · [www.ambientika.eu](https://www.ambientika.eu)

*NeuraCell-X&reg; jest zastrzeżonym znakiem towarowym S&uuml;dwind / Ambientika. Zgłoszono do opatentowania.*
