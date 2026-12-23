---
title: "Controlling VELUX Roller Shutters with openHAB and HomeKit – A Field Report"
subtitle: "KIG 300, KLI 313, mDNS/Avahi Debugging on OpenBSD, and a Look at 868.95 MHz"
date: 2026-12-22T19:46:32+01:00
lastmod: 2026-12-22T19:46:32+01:00
draft: false
description: "Detailed field report on integrating VELUX App Control (KIG 300) into openHAB via the HomeKit binding, including reset pitfalls, JSONDB cleanup, slider workarounds, and an RTL-SDR capture."
license: "MIT"
images: [ "/images/velux_kig300_on_openhab.jpeg", "/images/VELUX_App_Control.jpeg", "/images/KIG_300.jpeg", "/images/KIG_300_back.jpeg", "/images/VELUX_Remote_Control_KLI_313.jpeg", "/images/Velux_Bridge_Thing.png", "/images/Roller_Shutter_Equipment.png" ]

tags: ["velux", "openhab", "homekit", "smarthome", "avahi", "rtl-sdr", "io-homecontrol"]
categories: ["SmartHome", "OpenBSD"]

featuredImage: "/images/velux_kig300_on_openhab.jpeg"
featuredImagePreview: "/images/velux_kig300_on_openhab.jpeg"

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
  images: [ "/images/velux_kig300_on_openhab.jpeg", "/images/VELUX_App_Control.jpeg", "/images/KIG_300.jpeg", "/images/KIG_300_back.jpeg", "/images/VELUX_Remote_Control_KLI_313.jpeg", "/images/Velux_Bridge_Thing.png", "/images/Roller_Shutter_Equipment.png" ]
  # ...
---

## Kickoff: Free Gateway and High Hopes

This is another article about smart home automation with openHAB – you can find earlier posts [here](/en/categories/smarthome/)

Over the summer, I spotted a home automation note on my remote control that pointed straight to [https://www.velux.de/produkte/automatische-produkte/intelligente-steuerungen/kostenfreie-app-control](https://www.velux.de/produkte/automatische-produkte/intelligente-steuerungen/kostenfreie-app-control). Normally the gateway sets you back €129, but for VELUX window hardware orders placed after January 1, 2025, you can get it for free \o/. After registering, it took a little while to arrive, and then the gateway sat in standby for a bit until I finally had time to take a closer look.

Here is the hardware inventory sitting on my bench:

* **Gateway:** VELUX App Control (a.k.a. VELUX KIG 300), documentation at [https://www.velux.co.uk/professionals/technical-library/smart-home-systems/operation-and-remote-controls/kig-300](https://www.velux.co.uk/professionals/technical-library/smart-home-systems/operation-and-remote-controls/kig-300) (not particularly helpful).

{{< figure src="/images/VELUX_App_Control.jpeg" alt="VELUX App Control a.k.a. KIG 300" caption="VELUX App Control a.k.a. KIG 300" class="ma0 w-75" >}}
{{< figure src="/images/KIG_300.jpeg" alt="VELUX App Control a.k.a. KIG 300" caption="VELUX App Control a.k.a. KIG 300" class="ma0 w-75" >}}
{{< figure src="/images/KIG_300_back.jpeg" alt="VELUX App Control back" caption="VELUX App Control back" class="ma0 w-75" >}}

* **Roller shutters:** SSL roller shutters with `BI-0A005-02` motors
* **Remote control:** VELUX Basic Wall Switch (a.k.a. KLI 313), model `BG-RC011-02`, marking on the remote `3LI D13 WW`. Additional help came from the installation guide at [https://contenthub.velux.com/api/public/content/product-guide_454745](https://contenthub.velux.com/api/public/content/product-guide_454745), the thread on [https://www.reddit.com/r/HomeKit/comments/16zdz6r/velux_skylight_gateway_and_remote_pairing_to/?tl=de](https://www.reddit.com/r/HomeKit/comments/16zdz6r/velux_skylight_gateway_and_remote_pairing_to/?tl=de), and the write-up at [https://community.simon42.com/t/velux-kig-300-app-control-mit-homekit-mdns-und-avahi-installationsbericht/2223/11?page=2](https://community.simon42.com/t/velux-kig-300-app-control-mit-homekit-mdns-und-avahi-installationsbericht/2223/11?page=2).

{{< figure src="/images/VELUX_Remote_Control_KLI_313.jpeg" alt="VELUX Basic Wall Switch a.k.a. KLI 313" caption="VELUX Basic Wall Switch a.k.a. KLI 313" class="ma0 w-75" >}}

Google quickly pointed me to the openHAB HomeKit binding as the right tool for the job ([https://www.openhab.org/addons/bindings/homekit/](https://www.openhab.org/addons/bindings/homekit/)).

{{< admonition type="info" title="Prerequisites and Notes" open=true >}}
* HomeKit bridges can only be paired with one controller at a time; if it is already linked somewhere else (e.g., Apple Home), you must remove it there before integrating it into openHAB.
* Set up the bridge in the `VELUX Active by Netatmo` app first, configure it in Apple Home, and add controllable devices such as your roller shutters.
* Bridge auto-discovery via MQTT is supposed to make everything straightforward.
{{< /admonition >}}

The initial plan looked pleasantly linear:
1. Install the VELUX Active by Netatmo and Apple Home apps
2. Discover and set up the bridge
3. Pair the roller shutters
4. Remove the bridge from Apple Home and integrate it into openHAB
5. Integrate the roller shutters into openHAB

Unfortunately, it wasn't quite that simple – several gotchas were waiting along the way. What follows is the path that should get you there.

## Integration via Apple Home, Reset, and openHAB

### Preparation and Initial Setup

Before starting, make sure the remotes (`KLI 313`) actually work with the roller shutters. Ideally, do the next steps with the bridge and laptop right next to the shutters and remotes. (I thought inspecting the bridge calmly at my desk and preparing everything in the apps first would be a smart idea – turns out that assumption was wrong. ;)

With everything gathered near the shutters: powering on the bridge makes the LED on the back blink slowly green (booting), then slowly white (pairing mode).

1. Install the **VELUX Active by Netatmo** and **Apple Home** apps.
2. Connect your phone to the right Wi-Fi network (e.g., IoT Wi-Fi rather than the rest of your trusted LAN).
3. Launch **VELUX Active by Netatmo** ("I don't have a bridge yet") and follow the prompts.
4. Power up the bridge, wait for the rear LED to blink slowly white, join Wi-Fi via the app, and scan the HomeKit QR code to add it to Apple Home.
5. Skip the switch prompt in **VELUX Active by Netatmo** if needed, then pick *register other VELUX windows*: skip the first remote list (*I have other remotes*), and choose *VELUX Basic (Wall switch)* from the second list.
6. Press the gear button with a thin screwdriver or paperclip until the shutter moves, confirm *It's done*, and wait for discovery. Repeat for every remote and roller shutter.
7. The shutters are now in **VELUX Active by Netatmo** as well as **Apple Home**, and can be controlled from there.

### Removing the Bridge from Apple Home and Resetting

Remove the bridge from Apple Home (it can stay in the VELUX Active app), then factory-reset it so it forgets the Apple Home pairing:

1. Remove the bridge from **Apple Home**.
2. Hold the gear button on the back of the bridge for about 10–15 seconds.
   * The LED blinks rapidly blue, then green, and finally red.
   * Release when it blinks rapidly red, then press briefly once more to confirm (the LED stays solid red).
3. Reboot the device.
   * The LED blinks slowly green (boot mode) and then transitions to slow white blinking (pairing mode).

### HomeKit Binding and Manual mDNS/Avahi Discovery

After installing the HomeKit binding, nothing showed up automatically in the inbox – bridge detection didn't work, so manual discovery was required. On the OpenBSD host running openHAB, `dbus` and `avahi` did the trick:

{{< highlight shell "linenos=table" >}}
pkg_add -i dbus avahi
/etc/rc.d/messagebus start
/etc/rc.d/avahi_daemon start

avahi-browse -rt _hap._tcp
{{< /highlight >}}

The output gives you the parameters needed for manual configuration:

{{< highlight text "linenos=false" >}}
+ vlan666 IPv6 VELUX Gateway                                 _hap._tcp            local
+ vlan666 IPv4 VELUX Gateway                                 _hap._tcp            local
= vlan666 IPv6 VELUX Gateway                                 _hap._tcp            local
   hostname = [VELUX\032Gateway.local]
   address = [10.66.0.14]
   port = [5001]
   txt = ["c#=22" "s#=1" "ff=1" "sf=0" "pv=1.1" "md=VELUX Gateway\000" "id=23:11:9D:DE:33:CF" "na_tkn=9d8660b462ee" "ci=2" "sh=XEb9bw=="]
= vlan666 IPv4 VELUX Gateway                                 _hap._tcp            local
   hostname = [VELUX\032Gateway.local]
   address = [10.66.0.14]
   port = [5001]
   txt = ["c#=22" "s#=1" "ff=1" "sf=0" "pv=1.1" "md=VELUX Gateway\000" "id=23:11:9D:DE:33:CF" "na_tkn=9d8660b462ee" "ci=2" "sh=XEb9bw=="]
{{< /highlight >}}

From there, you have everything needed to configure a `HomeKit` bridge Thing manually via *Advanced Options*:

* **IP:** `10.66.0.14:5001`
* **Unique ID:** `23:11:9D:DE:33:CF`
* **HTTP Host Header:** `VELUX\032Gateway.local:5001` (`\032` matters)

{{< admonition type="info" title="Unique ID Doesn't Seem to Stick" open=true >}}
I noticed that after resetting the bridge, its `id` (MAC address) – and therefore its Unique ID – changed. Curiously, the openHAB bridge still connected without issues using the old Unique ID even though the bridge now had a new one. Had I caught that earlier and entered the new Unique ID instead of the old one I assumed was immutable, I probably would have spared myself the "Already paired" headache (see Troubleshooting below).
{{< /admonition >}}

After saving, start authentication and enter the pairing code in the `aaa-bb-ccc` format – you'll find it on the back of the bridge right above the HomeKit QR code. If all goes well, pairing finishes with "OK". The devices the bridge already knows (in my case, the two roller shutters) then appear in the openHAB inbox, where you can create them as Things and subsequently as Equipment.

{{< figure src="/images/Velux_Bridge_Thing.png" alt="Velux Bridge Thing" caption="Velux Bridge Thing" class="ma0 w-75" >}}
{{< figure src="/images/Roller_Shutter_Equipment.png" alt="Roller Shutter Equipment" caption="Roller Shutter Equipment" class="ma0 w-75" >}}

### Hands-On Testing & Slider Workaround in openHAB

As soon as the roller shutter Equipment was created, it was time to test: up and down worked right away \o/ – only stopping somewhere in between was noticeably clunky. The VELUX Active app simply uses an open-to-closed slider, so I recreated that behavior in openHAB with a dedicated position-target item and slider:

{{< highlight yaml "linenos=table" >}}
version: 1
items:
  Sleeping_Room_Roller_Shutter_Left_Position_Target
  type: Rollershutter
  label: Sleeping Room Roller Shutter Left Position Target
  icon: rollershutter
  groups:
    - Sleeping_Room_Roller_Shutter_Left
  tags:
    - Control
    - OpenLevel
  metadata:
    listWidget:
      value: oh-slider-item
      config:
        max: 100.0
        min: 0.0
        step: 1.0
        unit: '%'
    stateDescription:
      value: ""
      config:
        min: 0.0
        max: 100.0
        step: 1.0
        pattern: '%d %%'
    widget:
      value: oh-slider-card
      config:
        label: true
        max: 100.0
        min: 0.0
        step: 1.0
        unit: '%'
{{< /highlight >}}

{{< admonition type="tip" title="Behavior at Intermediate Positions" open=true >}}
I wouldn't have guessed it, but in practice the workaround works decently well – with one quirk: if you set the slider target to anything other than 0% or 100%, the shutter starts moving, sometimes stops early, reports back the current motor status, and then resumes until it's close enough to the target to stop.
{{< /admonition >}}

## Troubleshooting

### Shutter Reset

One major stumbling block that kept me stuck for a long time: once the bridge was added to VELUX Active by Netatmo, it stopped discovering or pairing the roller shutters – and even the Identify button in the app didn't trigger any response. Resetting the shutter motors and re-pairing the remotes did the trick. For my SSL shutter with a multifunction button, according to [https://www.youtube.com/watch?v=FEzcAbHDXJw](https://www.youtube.com/watch?v=FEzcAbHDXJw): press the button once briefly (motor on), twice briefly (motor off), then with the motor powered on, hold the button for about 10 seconds until the reset starts and the shutter moves. Afterward, press Pairing, Stop (middle), and Down on the remote. Following that with another bridge reset and a clean run-through finally got me there.

{{< admonition type="warning" title="Working by an Open Roof Window" open=true >}}
Be careful when working by an open window. In the video, the shutter motor is easily accessible on a demo roof window; in real life, motors on installed roof windows are rarely that convenient to reach.
{{< /admonition >}}

### Pairing Error: `Already Paired`

If creating the bridge in openHAB fails on the first try and a retry reports "Already paired" – with no network traffic visible in `tcpdump` between openHAB and the bridge – removing the old bridge Thing in the openHAB UI wasn't enough.

If needed, remove the Thing via the openHAB Karaf console:

{{< highlight shell "linenos=table" >}}
ssh -p 8101 openhab@127.0.0.1
openhab:things list | grep homekit:bridge
openhab:things remove <thingID>
{{< /highlight >}}

Then search `/var/db/openhab/` for the bridge ID:

{{< highlight shell "linenos=table" >}}
grep -r '23:11:9D:DE:33:CF' /var/db/openhab/
{{< /highlight >}}

{{< admonition type="warning" title="Clean Up JSONDB and Backups" open=true >}}
Stop openHAB, remove the JSON object from `org.openhab.binding.homekit.internal.persistence.HomekitKeyStore.json`, and move all backups under `/var/db/openhab/jsondb/backup/` out of the way (for whatever reason openHAB still consults backups – that cost me a few gray hairs). Then start openHAB again and recreate the bridge. The final pairing should complete with *OK*.
{{< /admonition >}}

{{< admonition type="info" title="Try a New Unique ID" open=true >}}
As noted above, simply trying a different, new Unique ID might also help. I haven't tested it, so it could just be an easier detour around the issue ;)
{{< /admonition >}}

## Capturing 868.95 MHz Traffic with RTL-SDR

If you have an [RTL-SDR dongle](https://ebay.us/cUhJMW#affiliate) lying around, you can watch the radio traffic between remote and shutter live. The shutters transmit on the standard `868.95 MHz` frequency using the Somfy io-homecontrol protocol (`-R 189`):

{{< highlight shell "linenos=false" >}}
sudo rtl_433 -s 1024k -f 868.95M -M hires -M level -F kv -F json:868_packets.jsonl -R 189
{{< /highlight >}}

A look into `868_packets.jsonl` shows:

{{< highlight json "linenos=false" >}}
{"time" : "2026-12-22 09:55:32.144234", "model" : "Somfy-IOHC", "id" : 9242463, "dst_id" : 63, "msg_type" : 0, "msg" : "0161c8000000", "mode" : "One-way", "version" : 0, "counter" : 2115, "mac" : "7c1440f05fbe", "flag_end" : 1, "flag_start" : 1, "flag_mode" : 1, "flag_beacon" : 0, "flag_routed" : 0, "flag_lpm" : 1, "mic" : "CRC", "mod" : "FSK", "freq1" : 868.937, "freq2" : 868.989, "rssi" : 1.079, "snr" : 31.352, "noise" : -31.352}
{"time" : "2026-12-22 09:55:37.998047", "model" : "Somfy-IOHC", "id" : 9242463, "dst_id" : 63, "msg_type" : 0, "msg" : "0161d2000000", "mode" : "One-way", "version" : 0, "counter" : 2116, "mac" : "be52041d0d1d", "flag_end" : 1, "flag_start" : 1, "flag_mode" : 1, "flag_beacon" : 0, "flag_routed" : 0, "flag_lpm" : 0, "mic" : "CRC", "mod" : "FSK", "freq1" : 868.921, "freq2" : 868.980, "rssi" : 1.481, "snr" : 32.602, "noise" : -32.602}
{{< /highlight >}}

You can observe frames in the clear around the metadata, while `counter` and `mac` are meant to guard against replay attacks. The roles on the RF side are interesting too: the remote appears primarily *one-way* in my captures, whereas the bridge seems more *two-way* when interacting with motors and status updates. If you want to dig deeper into io-homecontrol protocol details, [https://github.com/Velocet/iown-homecontrol](https://github.com/Velocet/iown-homecontrol) is a good starting point.

## Working for Now – What's Next?

Bottom line, the setup now runs reliably in openHAB, even if VELUX's official documentation wasn't particularly helpful when it came to mDNS details, reset sequences, and leftover KeyStore entries ;) Next up are more interesting automations based on sun position, room temperatures, and scenes – and the 868 MHz captures will likely stick around as a small side project for further lab observations.

