---
title: "OpenHAB unter OpenBSD: Neue Zigbee-Geräte, erweiterte mqtt_discovery_bridge und erste Automation Scripte"
subtitle: "Vom ersten Things-Prototypen zu dynamischen .items-Dateien, semantischem Modell und parametrisierbaren Fenster-Heizungs-Regeln"
description: "Update zum Smart-Home-Setup mit OpenHAB unter OpenBSD, Zigbee2MQTT und mqtt_discovery_bridge inklusive neuer Sonoff-Hardware und einem wiederverwendbaren JRuby-Skript für Fenster-Sollwert-Overrides."

date: 2026-12-15T11:22:43+01:00
lastmod: 2026-12-15T11:22:43+01:00
draft: false
license: "MIT"
images: [ "/images/openhab_first_automation_steps.jpg", "/images/sonoff-zigbee-devices.jpg", "/images/thermostat_window_sensor.png", "/images/presense_sensor_offce_lights.png", "/images/power_outlet_humidity_temp_sensor.png" ]

tags: ["OpenBSD", "OpenHAB", "Zigbee", "Zigbee2MQTT", "JRuby", "Automation", "Sonoff"]
categories: ["Smart Home", "OpenBSD"]

featuredImage: "/images/openhab_first_automation_steps.jpg"
featuredImagePreview: "/images/openhab_first_automation_steps.jpg"

hiddenFromHomePage: false
hiddenFromSearch: false
twemoji: false
lightgallery: true
ruby: true
fraction: true
fontawesome: true
linkToMarkdown: true
rssFullText: false

toc:
  enable: true
  auto: true
  keepStatic: false
code:
  copy: true
  maxShownLines: 50
math:
  enable: false
  # ...
mapbox:
  # ...
share:
  enable: true
  # ...
comment:
  enable: true
  # ...
library:
  css:
    # someCSS = "some.css"
    # located in "assets/"
    # Or
    # someCSS = "https://cdn.example.com/some.css"
  js:
    # someJS = "some.js"
    # located in "assets/"
    # Or
    # someJS = "https://cdn.example.com/some.js"
seo:
  images: [ "/images/openhab_first_automation_steps.jpg", "/images/sonoff-zigbee-devices.jpg", "/images/thermostat_window_sensor.png", "/images/presense_sensor_offce_lights.png", "/images/power_outlet_humidity_temp_sensor.png" ]
  # ...
---

## Von ersten Funken zur beginnenden Heimautomatisierung

Meine ersten Gehversuche mit dem Sonoff-Dongle und OpenHAB unter OpenBSD starteten mit [diesem Beitrag](https://buzzdeee.reitenba.ch/sonoff-dongle-m-with-openhab-on-openbsd/). Kurz darauf folgten die ersten Schritte mit Zigbee-Geräten, Zigbee2MQTT und der ersten Version meiner [mqtt_discovery_bridge](https://github.com/buzzdeee/mqtt_discovery_bridge) im Rahmen des [OpenBSD Home Automation Gateways](https://buzzdeee.reitenba.ch/openbsd-home-automation-gateway-with-zigbee2mqtt-and-openhab/) Artikels. Damals war das Ganze noch sehr rudimentär und integrierte im Wesentlichen nur `Things`.

Endlich ist mal wieder Zeit für ein Update – denn unter der Haube hat sich einiges getan:

* Neue Zigbee-Geräte wie Sensoren und ein Heizkörperthermostat sind dazugekommen.
* Die ersten, noch einfachen Automations-Skripte sind im Alltag gelandet.
* Die erweiterte `mqtt_discovery_bridge` verwaltet jetzt nicht mehr nur `Things`, sondern pflegt auch passende `.items`-Dateien und bindet sie direkt in das semantische Modell von OpenHAB ein.

{{< admonition type="info" title="Setup-Status unter OpenBSD" open=true >}}
Das Herzstück bleibt OpenHAB und Zigbee2MQTT auf OpenBSD. Durch die Erweiterung der `mqtt_discovery_bridge` entfällt viel manueller Nachbau, sobald ein neues Zigbee-Gerät im Netz auftaucht.
{{< /admonition >}}

---

## Hardware, Brückenbau und das Ende der Copy-Paste-Skripte

### Frisch eingetroffene Zigbee-Hardware und Weihnachts-Rabatte

Für Raumklima, Präsenz, Schaltaufgaben und Fensterkontakte sind vier neue Geräte dazugekommen:

* [Sonoff TRVZB Thermostat](https://ebay.us/wrB39p#affiliate): Zigbee-Heizkörperthermostat zur Sollwertregelung und Absenkung bzw. Frostschutz direkt am Heizkörper.
* [Sonoff SNZB-06P Zigbee Presence Sensor](https://ebay.us/wzeZ26#affiliate): Präsenzsensor für zuverlässigere Anwesenheitserkennung als klassische reine Bewegungsmelder, wenn man länger still sitzt.
* [Sonoff Zigbee Smart Steckdose](https://ebay.us/ERnM6s#affiliate): Praktischer Schaltaktor und gleichzeitig ein weiterer Router-Knoten im Zigbee-Mesh.
* [Sonoff SNZB-04PR2 Zigbee Smart Tür-Fenstersensor](https://ebay.us/cHIkZT#affiliate): Kontaktmelder für Fenster und Türen – ideal, um beim Lüften nicht gegen die kalte Luft anzuheizen.
* [Sonoff SNZB-02P Smart ZIGBEE Temperatur Feuchtigkeitssensor](https://ebay.us/o14jwC#affiliate): Kleiner Sensort der Temperatur und Luftfeuchtigkeit überwacht.

{{< admonition type="tip" title="Rabatt-Hinweis bis Weihnachten" open=true >}}
Wer ebenfalls nach- oder aufrüsten möchte: Bei eBay gibt es aktuell bis Weihnachten Multi-Rabatte sowie generell 20 % Rabatt auf passende Sonoff Angebote mit Rabatt Code `NEUMIX` – eine gute Gelegenheit, um Sensoren und Aktoren gesammelt einzukaufen. Wenn Ihr mich unterstützen wollt, nutzt obige Links.
{{< /admonition >}}

{{< figure src="/images/sonoff-zigbee-devices.jpg" alt="Neue Sonoff Zigbee-Geräte im Testaufbau" caption="Neue Zigbee-Hardware für Heizkörper, Präsenz, Schaltaufgaben und Fensterkontakte und Klimaüberwachung." class="ma0 w-75" >}}

### Vor dem ersten Skript: Saved Setpoint und warum die interne Window-Open-Erkennung rausfliegt

Schon bei den ersten Überlegungen vor dem eigentlichen Skript sind zwei zentrale Ideen eingeflossen:

1. **Eigenes Custom Item für die Zieltemperatur (`Saved_Setpoint`):** In jeder Thermostat-Gruppe gibt es nun ein zusätzliches Custom Item wie `Living_Room_Thermostat_Saved_Setpoint`, um den vorherigen Sollwert sauber zwischenzuspeichern – und das erledigt die `mqtt_discovery_bridge` gleich automatisch.
2. **Interne „Window Open“-Erkennung deaktiviert:** Die eingebaute Erkennung des Thermostats ist abgeschaltet. Damit sie auslöst, muss die Temperatur innerhalb weniger Minuten um rund 4 Grad fallen. Das dauert beim Lüften schlicht zu lange – und wenn der Heizkörper ein Stück weit vom Fenster entfernt steht, ist das Ganze auch alles andere als zuverlässig. Mit einem echten Fensterkontakt reagiert das System sofort und gezielt.

{{< admonition type="note" title="Warum eigene Fensterkontakte statt Temperatursturz?" open=true >}}
Ein Temperatursturz um ca. 4 °C in wenigen Minuten ist träge und stark von der Raumgröße sowie dem Abstand zwischen Heizkörper und Fenster abhängig. Tür-/Fenstersensoren liefern den Zustand direkt ohne Verzögerung.
{{< /admonition >}}

### Erstes Testen: Vom 1-zu-1-Wohnzimmer zum 2-mal-2-Schlafzimmer in der Rules DSL

Beim Einstieg in die Automation fängt man meist erst einmal klein an. Im Wohnzimmer war es noch überschaubar: **1 Fenster -> 1 Thermostat**, direkt in der Rules DSL umgesetzt:

{{< highlight shell >}}
rule "Living Room Window Setpoint Override" uid="Living Room Window Setpoint Override"
when
	Item Window_Sensor_Living_Room_Contact changed
then
	if (Window_Sensor_Living_Room_Contact.state == OPEN) {
	    val hasCurrentSp = Living_Room_Thermostat_Occupied_Heating_Setpoint.state instanceof Number
	    val hasFrostTemp = Living_Room_Thermostat_Frost_Protection_Temperature.state !== NULL &&
	        Living_Room_Thermostat_Frost_Protection_Temperature.state !== UNDEF

	    if (hasCurrentSp) {
	        val currentSp = (Living_Room_Thermostat_Occupied_Heating_Setpoint.state as Number).doubleValue
	        var boolean matchesFrost = false

	        if (hasFrostTemp) {
	            val frostCheck = Double.parseDouble(Living_Room_Thermostat_Frost_Protection_Temperature.state.toString)
	            matchesFrost = (Math::abs(currentSp - frostCheck) < 0.01)
	        }

	        if (!matchesFrost) {
	            Living_Room_Thermostat_Saved_Setpoint.sendCommand(Living_Room_Thermostat_Occupied_Heating_Setpoint.state as Number)
	        }
	    }

	    if (hasFrostTemp) {
	        val frostTemp = Double.parseDouble(Living_Room_Thermostat_Frost_Protection_Temperature.state.toString)
	        Living_Room_Thermostat_Occupied_Heating_Setpoint.sendCommand(frostTemp)
	    }
	} else if (Window_Sensor_Living_Room_Contact.state == CLOSED) {
	    if (Living_Room_Thermostat_Saved_Setpoint.state instanceof Number) {
	        Living_Room_Thermostat_Occupied_Heating_Setpoint.sendCommand(Living_Room_Thermostat_Saved_Setpoint.state as Number)
	    }
	}
end
{{< /highlight >}}

Für die Küche ließ sich das Muster schnell übernehmen. Dann ging es ins Schlafzimmer – und dort wurde es prompt doppelt so viel: **2 Fenster -> 2 Thermostate**, immer noch direkt in der Rules DSL:

{{< highlight shell >}}
rule "Sleeping Room Window Setpoint Override" uid="41d8dfacd9"
when
	Item Window_Sensor_Sleeping_Room_Left_Contact changed or
	Item Window_Sensor_Sleeping_Room_Right_Contact changed
then
	val boolean anyWindowOpen =
	  (Window_Sensor_Sleeping_Room_Left_Contact.state == OPEN) ||
	  (Window_Sensor_Sleeping_Room_Right_Contact.state == OPEN)

	if (anyWindowOpen) {
	    // Left thermostat
	    if (Sleeping_Room_Left_Thermostat_Occupied_Heating_Setpoint.state instanceof Number) {
	        val currentLeftSp = Sleeping_Room_Left_Thermostat_Occupied_Heating_Setpoint.state as Number
	        val frostLeftRaw = Sleeping_Room_Left_Thermostat_Frost_Protection_Temperature.state
	        val boolean alreadyAtFrostLeft = (frostLeftRaw !== NULL && frostLeftRaw !== UNDEF) &&
	            (Math::abs(currentLeftSp.doubleValue - Double.parseDouble(frostLeftRaw.toString)) < 0.01)

	        if (!alreadyAtFrostLeft) {
	            Sleeping_Room_Left_Thermostat_Saved_Setpoint.sendCommand(currentLeftSp)
	        }
	        if (frostLeftRaw !== NULL && frostLeftRaw !== UNDEF) {
	            val frostLeft = Double.parseDouble(frostLeftRaw.toString)
	            Sleeping_Room_Left_Thermostat_Occupied_Heating_Setpoint.sendCommand(frostLeft)
	        }
	    }

	    // Right thermostat
	    if (Sleeping_Room_Right_Thermostat_Occupied_Heating_Setpoint.state instanceof Number) {
	        val currentRightSp = Sleeping_Room_Right_Thermostat_Occupied_Heating_Setpoint.state as Number
	        val frostRightRaw = Sleeping_Room_Right_Thermostat_Frost_Protection_Temperature.state
	        val boolean alreadyAtFrostRight = (frostRightRaw !== NULL && frostRightRaw !== UNDEF) &&
	            (Math::abs(currentRightSp.doubleValue - Double.parseDouble(frostRightRaw.toString)) < 0.01)

	        if (!alreadyAtFrostRight) {
	            Sleeping_Room_Right_Thermostat_Saved_Setpoint.sendCommand(currentRightSp)
	        }
	        if (frostRightRaw !== NULL && frostRightRaw !== UNDEF) {
	            val frostRight = Double.parseDouble(frostRightRaw.toString)
	            Sleeping_Room_Right_Thermostat_Occupied_Heating_Setpoint.sendCommand(frostRight)
	        }
	    }
	} else {
	    // Both windows are CLOSED: restore saved setpoints
	    if (Sleeping_Room_Left_Thermostat_Saved_Setpoint.state instanceof Number) {
	        Sleeping_Room_Left_Thermostat_Occupied_Heating_Setpoint.sendCommand(
	            Sleeping_Room_Left_Thermostat_Saved_Setpoint.state as Number
	        )
	    }
	    if (Sleeping_Room_Right_Thermostat_Saved_Setpoint.state instanceof Number) {
	        Sleeping_Room_Right_Thermostat_Occupied_Heating_Setpoint.sendCommand(
	            Sleeping_Room_Right_Thermostat_Saved_Setpoint.state as Number
	        )
	    }
	}
end
{{< /highlight >}}

Man sieht schon: Wenn für jeden Raum mit mehreren Fenstern oder Heizkörpern so ein Block entsteht, wird es zäh – und fehleranfällig, sobald man später irgendwann mal an der Logik etwas feilen möchte.

{{< figure src="/images/thermostat_window_sensor.png" alt="Thermostat und Fenster Sensor" caption="Termostat und Fenstersensor" class="ma0 w-75" >}}

### Wie weitermachen? JS vs. Nashorn vs. Python vs. JRuby

Da ging das Grübeln los: Wie lässt sich die Logik in ein zentrales Skript packen, das ich einfach mit Parametern füttere, statt pro Raum eigene Skript-Kopien durchzuschleppen?

* **Rules DSL:** Scheint in dieser Form keine saubere Parameterübergabe beim Aufruf wie gewünscht anzubieten.
* **JavaScript / Python (GraalVM):** Moderne JS- und Python-Ansätze setzen auf GraalVM – und die steht zumindest noch für eine Weile nicht unter OpenBSD zur Verfügung.
* **Nashorn vs. JRuby:** Bleiben Legacy-JavaScript mit Nashorn oder JRuby. Da JavaScript ohnehin nicht so mein Ding ist und ich mit Ruby ganz gut klarkomme, fiel die Wahl auf **JRuby**.

{{< admonition type="warning" title="Kein GraalVM auf OpenBSD" open=false >}}
Unter OpenBSD fällt die GraalVM-Schiene erst einmal weg. JRuby bietet hier einen pragmatischen Weg, um Logik sauber zu bündeln und per JSON-Payload zu steuern.
{{< /admonition >}}

### Das EINE Skript für alle Szenarien

Nach einigen Versuchen steht nun das eine zentrale Skript (`window_setpoint_override_multi`), das seine Raumkonfiguration als JSON über `config_json` entgegennimmt, prüft, ob mindestens ein Fenster offen ist (`OPEN`), den vorherigen Sollwert (sofern nicht bereits nahe dem Frostschutz-/Absenkwert) in `savedItem` speichert, auf `frostItem` absenkt und beim Schließen aller Fenster wiederherstellt:

{{< highlight ruby >}}
require "json"

raw_json = defined?(config_json) ? config_json : (ctx && (ctx[:config_json] || ctx["config_json"]))

if raw_json.nil? || raw_json.to_s.strip.empty?
  logger.error("window_setpoint_override_multi: missing config_json")
  return
end

data     = JSON.parse(raw_json.to_s)
contacts = Array(data["contactItems"]).compact
heaters  = Array(data["heaters"]).compact

if contacts.empty?
  logger.warn("window_setpoint_override_multi: no contactItems in config_json")
  return
end

any_window_open = contacts.any? do |name|
  item = items[name.to_s]
  if item.nil?
    logger.error("window_setpoint_override_multi: contact item not found: #{name.inspect}")
    false
  else
    item.state == OPEN
  end
end

heaters.each do |cfg|
  sp_name    = cfg["setpointItem"]
  frost_name = cfg["frostItem"]
  saved_name = cfg["savedItem"]

  setpoint = sp_name    ? items[sp_name.to_s]    : nil
  frost    = frost_name ? items[frost_name.to_s] : nil
  saved    = saved_name ? items[saved_name.to_s] : nil

  if setpoint.nil? || frost.nil? || saved.nil?
    logger.error(
      "window_setpoint_override_multi: missing item(s) — " \
      "setpoint=#{sp_name.inspect} (#{setpoint.nil? ? 'NIL' : 'OK'}), " \
      "frost=#{frost_name.inspect} (#{frost.nil? ? 'NIL' : 'OK'}), " \
      "saved=#{saved_name.inspect} (#{saved.nil? ? 'NIL' : 'OK'})"
    )
    next
  end

  if any_window_open
    current_num = setpoint.state.respond_to?(:to_f) && !setpoint.state.is_a?(UnDefType) ? setpoint.state.to_f : nil
    frost_num   = frost.state.respond_to?(:to_f) && !frost.state.is_a?(UnDefType) ? frost.state.to_f : nil

    if current_num
      already_at_frost = frost_num && (current_num - frost_num).abs < 0.01
      saved.command(current_num) unless already_at_frost
    end

    setpoint.command(frost_num) if frost_num
  else
    saved_num = saved.state.respond_to?(:to_f) && !saved.state.is_a?(UnDefType) ? saved.state.to_f : nil
    setpoint.command(saved_num) if saved_num
  end
end
{{< /highlight >}}

Der Aufruf für die Küche sieht dann so aus:

{{< highlight yaml >}}
version: 1
rules:
  c2c800f723:
    label: Kitchen Room Window Setpoint Override
    triggers:
      - id: "1"
        label: Window Sensor Changed
        config:
          itemName: Window_Sensor_Kitchen_Contact
        type: ItemChanged
    actions:
      - id: "2"
        label: Call Shared Window Setpoint Script
        config:
          type: Ruby
          script: |-
            require "json"

            payload = {
              "contactItems" => [
                "Window_Sensor_Kitchen_Contact"
              ],
              "heaters" => [
                {
                  "setpointItem" => "Kitchen_Thermostat_Occupied_Heating_Setpoint",
                  "frostItem"    => "Kitchen_Thermostat_Frost_Protection_Temperature",
                  "savedItem"    => "Kitchen_Thermostat_Saved_Setpoint"
                }
              ]
            }

            rules["window_setpoint_override_multi"].trigger(config_json: JSON.generate(payload))
        type: Script
{{< /highlight >}}

Und so ruft das Schlafzimmer mit zwei Fenstern und zwei Heizkörpern dasselbe Skript auf:

{{< highlight yaml >}}
version: 1
rules:
  Sleeping Room Window Setpoint Override:
    label: Sleeping Room Window Setpoint Override
    triggers:
      - id: "1"
        label: Left Window Sensor Changed
        config:
          itemName: Window_Sensor_Sleeping_Room_Left_Contact
        type: ItemChanged
      - id: "2"
        label: Right Window Sensor Changed
        config:
          itemName: Window_Sensor_Sleeping_Room_Right_Contact
        type: ItemChanged
    actions:
      - id: "3"
        label: Call Shared Window Setpoint Script
        config:
          type: Ruby
          script: |-
            require "json"

            payload = {
              "contactItems" => [
                "Window_Sensor_Sleeping_Room_Left_Contact",
                "Window_Sensor_Sleeping_Room_Right_Contact"
              ],
              "heaters" => [
                {
                  "setpointItem" => "Sleeping_Room_Left_Thermostat_Occupied_Heating_Setpoint",
                  "frostItem"    => "Sleeping_Room_Left_Thermostat_Frost_Protection_Temperature",
                  "savedItem"    => "Sleeping_Room_Left_Thermostat_Saved_Setpoint"
                },
                {
                  "setpointItem" => "Sleeping_Room_Right_Thermostat_Occupied_Heating_Setpoint",
                  "frostItem"    => "Sleeping_Room_Right_Thermostat_Frost_Protection_Temperature",
                  "savedItem"    => "Sleeping_Room_Right_Thermostat_Saved_Setpoint"
                }
              ]
            }

            rules["window_setpoint_override_multi"].trigger(config_json: JSON.generate(payload))
        type: Script
{{< /highlight >}}

### Noch ein schnelles DSL-Skript: Präsenzlicht im Büro mit dem Astro-Binding

Neben den Fenster- und Thermostat-Regeln gibt es im Büro noch eine kompakte DSL-Lösung, die auf den Präsenzsensor (`Presence_Sensor_Office_Occupancy`) reagiert und dafür den Sonnenstand (`Elevation < 0.0`) aus dem Astro-Binding heranzieht:

{{< highlight yaml >}}
version: 1
rules:
  "6bb0aab7c7":
    label: Office Presence Light When Dark
    description: Turn office ceiling light on immediately when presence starts if dark outside; turn off immediately when presence ends.
    triggers:
      - id: "1"
        config:
          itemName: Presence_Sensor_Office_Occupancy
        type: ItemChanged
    actions:
      - id: "2"
        config:
          type: DSL
          script: |-
            val currentState = Presence_Sensor_Office_Occupancy.state
            val isDark = (Astro_Sun_Data_Position_Elevation.state instanceof QuantityType) &&
              ((Astro_Sun_Data_Position_Elevation.state as QuantityType<Angle>).doubleValue < 0.0)


            if (currentState == OPEN) {
              if (isDark && Ceiling_Light_Light.state != ON) {
                Ceiling_Light_Light.sendCommand(ON)
              }
            } else if (currentState == CLOSED) {
              if (Ceiling_Light_Light.state != OFF) {
                Ceiling_Light_Light.sendCommand(OFF)
              }
            }
        type: Script
{{< /highlight >}}

{{< figure src="/images/presense_sensor_offce_lights.png" alt="Presence Sensor und Office Lights" caption="Presence Sensor und Office Lights" class="ma0 w-75" >}}

---

## Automatische Zigbee Items Erstellung

So wie man nicht manuell viele Automations-Skripte managen möchte, will man auch nicht manuell Items einpflegen beziehungsweise updaten, wenn sich am Thing mal was ändert. Darum hat das Skript [https://github.com/buzzdeee/mqtt_discovery_bridge](https://github.com/buzzdeee/mqtt_discovery_bridge) ein massives Upgrade erhalten. Es unterstützt jetzt auch die automatische Erstellung von Kategorisierten `.items`-Dateien incl. **semantischen Tags**, **Icons**, **Gruppenhierarchien** und **MQTT-Channel-Links** für folgende Thing Typen:

* **Lights (`lights.items`):** Mappt Switches, Dimmer, Farbtemperatur, Farbsteuerung, dynamische Effektlisten sowie zugehörige Metriken unter einer `<lightbulb>`-Gruppe (`[Lightbulb]`).
* **Sensors (`sensors.items`):** Mappt Kontakt-/Öffnungssensoren, Präsenz-/Belegungs-/Bewegungssensoren (inklusive `OPEN=Occupied,CLOSED=Empty`-State-Optionen), Temperatur, Luftfeuchtigkeit, Batterie, Spannung, Sabotage/Tamper sowie Link-Qualität unter einer `[Sensor]`-Gruppe mit dynamischen Gruppen-Icons.
* **Switches & Smart Plugs (`switches.items`):** Mappt Relais, Schutzschalter, Leistungs-/Energie-/Spannungs-/Strom-Schwellwerte und -Messwerte, Inching-Timer sowie Link-Qualität unter einer `<poweroutlet>`-Gruppe (`[PowerOutlet]`).
* **Thermostats (`thermostats.items`):** Mappt Heiz-Sollwerte, Temperaturen, Luftfeuchtigkeit, Batterie, Link-Qualität und Steuerungen unter einer `<heating>`-Gruppe (`[HVAC]`) und legt pro Thermostat zusätzlich ein `<DeviceName>_Saved_Setpoint`-Item (`Number:Temperature` mit `unit="°C"` und `[Setpoint, Temperature]`) an.

Mehr Details dazu gibt es unter [https://github.com/buzzdeee/mqtt_discovery_bridge#key-features](https://github.com/buzzdeee/mqtt_discovery_bridge#key-features) – Das hat mich dann auch dazu verleitet, eine [Release v0.1](https://github.com/buzzdeee/mqtt_discovery_bridge/releases/tag/v0.1) zu taggen.

{{< figure src="/images/power_outlet_humidity_temp_sensor.png" alt="Power Outlet und Temperatur- und Feuchtigkeitssensor" caption="Power Outlet und Temperatur- und Feuchtigkeitssensor" class="ma0 w-75" >}}

## Was als Nächstes blüht: Mehr Räume, Präsenz und saubere Bausteine

Mit der erweiterten `mqtt_discovery_bridge`, dem parametrisierbaren JRuby-Skript und den ersten pragmatischen DSL-Regeln fühlt sich das Setup auf OpenBSD deutlich erwachsener an als beim ersten reinen `Things`-Wurf.

Und die nächsten Schritte lassen nicht lange auf sich warten: Ein Sack voll Präsenzsensoren, Lampen und weitere Fensterkontakte sind im Anmarsch – diese mit der überarbeiteten MQTT-Bridge einzubinden, wird ein Kinderspiel. Auch das Thermostat-Skript ist bereits vorbereitet.

Auf der Automationsseite ist das erst der Anfang: Globale Temperatur-Nachtabsenkung, Wochenende vs. Arbeitstag und Co. – abhängig von der Frage, ob überhaupt jemand zu Hause ist. Dazu Präsenzdetektion sowie Fenster-Offen- oder Tamper-Detection gekoppelt an „Ist jemand zu Hause?“ – und wenn nicht: ALARM!

