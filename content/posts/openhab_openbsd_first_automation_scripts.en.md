---
title: "OpenHAB on OpenBSD: New Zigbee Devices, Enhanced mqtt_discovery_bridge and First Automation Scripts"
subtitle: "From Initial Things Prototypes to Dynamic .items Files, Semantic Model and Parameterizable Window-Heating Rules"
description: "Update on the smart home setup with OpenHAB on OpenBSD, Zigbee2MQTT and mqtt_discovery_bridge, including new Sonoff hardware and a reusable JRuby script for window setpoint overrides."

date: 2026-12-15T11:22:43+01:00
lastmod: 2026-12-15T11:22:43+01:00
draft: false
license: "MIT"
images: [ "/images/openhab_first_automation_steps.jpg", "/images/sonoff-zigbee-devices.jpg", "/images/thermostat_window_sensor.png", "/images/presense_sensor_offce_lights.png", "/images/power_outlet_humidity_temp_sensor.png" ]

tags: ["OpenBSD", "OpenHAB", "Zigbee", "Zigbee2MQTT", "JRuby", "Automation", "Sonoff"]
categories: ["SmartHome", "OpenBSD"]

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

## From First Sparks to Budding Home Automation

My first experiments with the Sonoff dongle and OpenHAB on OpenBSD started with [this post](/en/sonoff-dongle-m-with-openhab-on-openbsd/). Shortly after came my initial steps with Zigbee devices, Zigbee2MQTT and the first version of my [mqtt_discovery_bridge](https://github.com/buzzdeee/mqtt_discovery_bridge) as part of the [OpenBSD Home Automation Gateway](/en/openbsd-home-automation-gateway-with-zigbee2mqtt-and-openhab/) article. Back then, the whole thing was pretty rudimentary and mostly just integrated `Things`.

It is finally time for another update – because plenty has been moving under the hood:

* New Zigbee devices like sensors and a radiator thermostat have made their way into the setup.
* The first, still simple automation scripts have landed in everyday use.
* The expanded `mqtt_discovery_bridge` now manages more than just `Things` – it also maintains matching `.items` files and hooks them directly into OpenHAB's semantic model.

{{< admonition type="info" title="Setup Status on OpenBSD" open=true >}}
The core remains OpenHAB and Zigbee2MQTT on OpenBSD. With the expanded `mqtt_discovery_bridge`, a lot of manual rebuild work disappears whenever a new Zigbee device shows up on the network.
{{< /admonition >}}

---

## Hardware, Bridge Building and the End of Copy-Paste Scripts

### Freshly Arrived Zigbee Hardware and Holiday Discounts

For room climate, presence, switching tasks and window contacts, a few new devices have joined the setup:

* [Sonoff TRVZB Thermostat](https://ebay.us/wrB39p#affiliate): Zigbee radiator thermostat for setpoint control and setback or frost protection right at the radiator.
* [Sonoff SNZB-06P Zigbee Presence Sensor](https://ebay.us/wzeZ26#affiliate): Presence sensor for more reliable occupancy detection than classic motion-only sensors when you sit still for a while.
* [Sonoff Zigbee Smart Steckdose](https://ebay.us/ERnM6s#affiliate): Handy switching actuator and at the same time another router node in the Zigbee mesh.
* [Sonoff SNZB-04PR2 Zigbee Smart Tür-Fenstersensor](https://ebay.us/cHIkZT#affiliate): Contact sensor for windows and doors – ideal for not heating against cold air while airing out a room.
* [Sonoff SNZB-02P Smart ZIGBEE Temperatur Feuchtigkeitssensor](https://ebay.us/o14jwC#affiliate): Small sensor that monitors temperature and humidity.

{{< admonition type="tip" title="Discount Tip Until Christmas" open=true >}}
If you also want to add or upgrade hardware: eBay currently has multi-buy discounts until Christmas as well as a general 20% discount on eligible Sonoff listings with promo code `NEUMIX` – a nice opportunity to grab sensors and actuators in bundles. If you want to support me, feel free to use the links above.
{{< /admonition >}}

{{< figure src="/images/sonoff-zigbee-devices.jpg" alt="New Sonoff Zigbee devices in a test setup" caption="New Zigbee hardware for radiators, presence, switching tasks, window contacts and climate monitoring." class="ma0 w-75" >}}

### Before the First Script: Saved Setpoint and Why Internal Window-Open Detection Gets Dropped

Even during the initial thoughts before writing the actual script, two key ideas went into the design:

1. **Dedicated Custom Item for Target Temperature (`Saved_Setpoint`):** Every thermostat group now gets an extra custom item like `Living_Room_Thermostat_Saved_Setpoint` to cleanly stash the previous setpoint – and `mqtt_discovery_bridge` takes care of that automatically.
2. **Internal "Window Open" Detection Disabled:** The thermostat's built-in detection is turned off. For it to trigger, the temperature has to drop by roughly 4 degrees within a few minutes. When airing out a room, that simply takes too long – and if the radiator sits a bit away from the window, it is far from reliable either. With a dedicated window contact, the system reacts immediately and precisely.

{{< admonition type="note" title="Why Dedicated Window Contacts Instead of a Temperature Drop?" open=true >}}
A temperature drop of around 4 °C over a few minutes is sluggish and heavily depends on room size as well as the distance between radiator and window. Door/window sensors report the state immediately with zero lag.
{{< /admonition >}}

### First Testing: From 1-to-1 Living Room to 2-by-2 Bedroom in Rules DSL

When getting started with automation, you usually begin small. In the living room, it was still straightforward: **1 window -> 1 thermostat**, implemented directly in Rules DSL:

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

For the kitchen, the pattern was quickly copied over. Then it was off to the bedroom – where it immediately doubled: **2 windows -> 2 thermostats**, still directly in Rules DSL:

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

You can already see it: once every room with multiple windows or radiators has a block like that, it gets clunky – and error-prone whenever you want to tweak the logic later on.

{{< figure src="/images/thermostat_window_sensor.png" alt="Thermostat and window sensor" caption="Thermostat and window sensor" class="ma0 w-75" >}}

### How to Proceed? JS vs. Nashorn vs. Python vs. JRuby

That got the wheels turning: how can I pack the logic into a central script that I just feed with parameters, instead of dragging separate script copies around per room?

* **Rules DSL:** Doesn't seem to offer clean parameter passing on invocation the way I want.
* **JavaScript / Python (GraalVM):** Modern JS and Python approaches rely on GraalVM – which won't be available on OpenBSD for a while yet.
* **Nashorn vs. JRuby:** That leaves legacy JavaScript with Nashorn or JRuby. Since JavaScript isn't really my cup of tea anyway and I get along well with Ruby, **JRuby** was the easy pick.

{{< admonition type="warning" title="No GraalVM on OpenBSD" open=false >}}
On OpenBSD, the GraalVM route is off the table for now. JRuby offers a pragmatic way to bundle logic cleanly in one place and drive it via a JSON payload.
{{< /admonition >}}

### The ONE Script for All Scenarios

After a few iterations, here is the single central script (`window_setpoint_override_multi`) that takes its room configuration as JSON via `config_json`, checks whether any window is `OPEN`, saves the previous setpoint (unless already near the frost protection / setback value) to `savedItem`, lowers it to `frostItem`, and restores it when all windows are closed:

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

Calling it for the kitchen looks like this:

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

And here is how the bedroom – with two windows and two radiators – calls the exact same script:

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

### One More Quick DSL Script: Office Presence Light with the Astro Binding

Alongside the window and thermostat rules, there is a compact DSL rule in the office that reacts to the presence sensor (`Presence_Sensor_Office_Occupancy`) and checks the sun's position (`Elevation < 0.0`) from the Astro binding:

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

{{< figure src="/images/presense_sensor_offce_lights.png" alt="Presence sensor and office lights" caption="Presence sensor and office lights" class="ma0 w-75" >}}

---

## Automated Zigbee Items Generation

Just like you don't want to manually manage dozens of automation scripts, you also don't want to manually maintain or update items whenever something changes on a Thing. That's why [https://github.com/buzzdeee/mqtt_discovery_bridge](https://github.com/buzzdeee/mqtt_discovery_bridge) received a massive upgrade. It now also supports automatic generation of categorized `.items` files including **semantic tags**, **icons**, **group hierarchies**, and **MQTT channel links** for the following Thing types:

* **Lights (`lights.items`):** Maps switches, dimmers, color temperature, color controls, dynamic effect lists, and related metrics under a `<lightbulb>` group (`[Lightbulb]`).
* **Sensors (`sensors.items`):** Maps contact/opening sensors, presence/occupancy/motion sensors (with `OPEN=Occupied,CLOSED=Empty` state options), temperature, humidity, battery, voltage, tamper, and link quality under a `[Sensor]` group with dynamic group icons.
* **Switches & Smart Plugs (`switches.items`):** Maps relays, protection switches, power/energy/voltage/current thresholds and measurements, inching timers, and link quality under a `<poweroutlet>` group (`[PowerOutlet]`).
* **Thermostats (`thermostats.items`):** Maps heating setpoints, temperatures, humidity, battery, link quality, and controls under a `<heating>` group (`[HVAC]`), and adds a `<DeviceName>_Saved_Setpoint` item (`Number:Temperature` with `unit="°C"` and `[Setpoint, Temperature]`) per thermostat.

More details are available at [https://github.com/buzzdeee/mqtt_discovery_bridge#key-features](https://github.com/buzzdeee/mqtt_discovery_bridge#key-features) – which also nudged me to tag [Release v0.1](https://github.com/buzzdeee/mqtt_discovery_bridge/releases/tag/v0.1).

{{< figure src="/images/power_outlet_humidity_temp_sensor.png" alt="Power outlet and temperature and humidity sensor" caption="Power outlet and temperature and humidity sensor" class="ma0 w-75" >}}

## What's Brewing Next: More Rooms, Presence and Clean Building Blocks

With the expanded `mqtt_discovery_bridge`, the parameterizable JRuby script and the first pragmatic DSL rules, the OpenBSD setup already feels much more grown-up than that initial `Things`-only prototype.

And the next steps aren't far off: a sack full of presence sensors, lights and additional window contacts are on the way – wiring those up with the revamped MQTT bridge will be a breeze. The thermostat script is already prepared for it, too.

On the automation side, this is only the beginning: global night temperature setbacks, weekends vs. workdays and more – driven by whether anyone is home at all. Plus presence detection as well as window-open or tamper detection tied to "Is anyone home?" – and if not: ALARM!

