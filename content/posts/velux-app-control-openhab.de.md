---
title: "VELUX Rollläden mit openHAB und HomeKit steuern – ein Erfahrungsbericht"
subtitle: "KIG 300, KLI 313, mDNS/Avahi-Debugging auf OpenBSD und ein Blick auf 868,95 MHz"
date: 2026-12-22T19:46:32+01:00
lastmod: 2026-12-22T19:46:32+01:00
draft: false
description: "Ausführlicher Erfahrungsbericht zur Integration von VELUX App Control (KIG 300) über das HomeKit Binding in openHAB, inklusive Reset-Fallstricken, JSONDB-Aufräumarbeiten und RTL-SDR-Mitschnitt."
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

## Startschuss: Gratis-Gateway und große Hoffnungen

Dies ist ein weiterer Artikel zum Thema Smart Home mit openHAB – ältere Beiträge findest du [hier](/categories/smarthome/)

Im Sommer fiel mir auf der Fernbedienung ein Hinweis auf Home Automation auf, der mich direkt zu [https://www.velux.de/produkte/automatische-produkte/intelligente-steuerungen/kostenfreie-app-control](https://www.velux.de/produkte/automatische-produkte/intelligente-steuerungen/kostenfreie-app-control) führte. Normalerweise schlägt das Gateway mit 129 € zu Buche – für Velux Fenstertechnik Bestellungen nach dem 1.1.2025 bekommt man das Teil aber kostenlos \o/. Nach der Registrierung dauerte es ein wenig, bis es dann tatsächlich geliefert wurde. Anschließend lag das Gatway erst einmal eine Weile in Wartestellung, bis ich Zeit fand, es mir mal genauer anzuschauen.

Zur Bestandsaufnahme der Hardware, die hier auf dem Tisch lag:

* **Gateway:** VELUX App Control (a.k.a. VELUX KIG 300), Dokumentation unter [https://www.velux.co.uk/professionals/technical-library/smart-home-systems/operation-and-remote-controls/kig-300](https://www.velux.co.uk/professionals/technical-library/smart-home-systems/operation-and-remote-controls/kig-300) (nicht sonderlich hilfreich).

{{< figure src="/images/VELUX_App_Control.jpeg" alt="VELUX App Control a.k.a. KIG 300" caption="VELUX App Control a.k.a. KIG 300" class="ma0 w-75" >}}
{{< figure src="/images/KIG_300.jpeg" alt="VELUX App Control a.k.a. KIG 300" caption="VELUX App Control a.k.a. KIG 300" class="ma0 w-75" >}}
{{< figure src="/images/KIG_300_back.jpeg" alt="VELUX App Control Rückseite" caption="VELUX App Control Rückseite" class="ma0 w-75" >}}

* **Rollladen:** SSL Rolladen mit `BI-0A005-02` Motoren
* **Fernbedienung:** VELUX Basic Wall Switch (a.k.a. KLI 313), Modell `BG-RC011-02`, Bezeichnung auf der Fernbedienung `3LI D13 WW`. Ergänzend halfen die Einbauanleitung unter [https://contenthub.velux.com/api/public/content/product-guide_454745](https://contenthub.velux.com/api/public/content/product-guide_454745), der Thread auf [https://www.reddit.com/r/HomeKit/comments/16zdz6r/velux_skylight_gateway_and_remote_pairing_to/?tl=de](https://www.reddit.com/r/HomeKit/comments/16zdz6r/velux_skylight_gateway_and_remote_pairing_to/?tl=de) sowie der Erfahrungsbericht unter [https://community.simon42.com/t/velux-kig-300-app-control-mit-homekit-mdns-und-avahi-installationsbericht/2223/11?page=2](https://community.simon42.com/t/velux-kig-300-app-control-mit-homekit-mdns-und-avahi-installationsbericht/2223/11?page=2).

{{< figure src="/images/VELUX_Remote_Control_KLI_313.jpeg" alt="VELUX Basic Wall Switch a.k.a. KLI 313" caption="VELUX Basic Wall Switch a.k.a. KLI 313" class="ma0 w-75" >}}

Google verriet mir dann, das HomeKit Binding in openHAB ist die richtige Wahl ([https://www.openhab.org/addons/bindings/homekit/](https://www.openhab.org/addons/bindings/homekit/)).

{{< admonition type="info" title="Voraussetzungen und Hinweise" open=true >}}
* HomeKit-Bridges können immer nur mit einem Controller gekoppelt sein; falls es bereits irgendwo verknüpft ist, z.B. Apple Home, muss die Bridge dort zuerst entfernt werden, bevor sie in openHAB integriert werden kann.
* Bridge erst im `VELUX Active von Netatmo` App anlegen, und im Apple Home einrichten, und auch alle steuerbaren Geräte wie meine Rollos einbinden
* Bridge Auto-Discovery über MQTT sollte alles ganz einfach machen.
{{< /admonition >}}

Der ursprüngliche Plan sah angenehm geradlinig aus: 
1. VELUX Active von Netatmo und Apple Home installieren
2. Bridge erkennen und einrichten
3. Rollläden anlernen
4. Bridge aus Apple Home entfernen und in openHAB integrieren.
5. Rolläden in openHAB integrieren.

Leider war das nicht ganz so einfach – unterwegs warteten mehrere Stolpersteine.
Hier beschrieben, ein Weg, wie er funktionieren sollte.

## Integration über Apple Home, Reset und openHAB

### Vorbereitung und Ersteinrichtung

Vor dem Start sollte sichergestellt sein, dass die Fernbedienungen (`KLI 313`) mit den Rollläden funktionieren. Die nächsten Schritte am besten mit Bridge und Notebook in der Nähe der Rolläden und Fernbedienungen durchführen. (Ich dachte, mir die Bridge zu Anfang in Ruhe an meinem Schreibtisch anzuschauen, und in den Apps vorbereiten etc. wäre eine gute Idee, aber das hat sich als falsche Annahme herausgestellt. ;) 

Also alles beisammen, in der Nähe der Rollos:
Beim Einschalten der Bridge zeigt die LED Auf der Rückseite erst langsames grünes Blinken (Bootvorgang) und danach langsames weiß Blinken (Verbindungsmodus).


1. Installieren von **VELUX Active von Netatmo** und **Apple Home** Apps
2. Smartphone ins richtige WiFi verbinden (z. B. IoT-WiFi statt restlichem vertrauenswürdigem Netzwerk).
3. **VELUX Active von Netatmo** starten („Ich habe noch keine Bridge“) und den Anweisungen folgen.
4. Bridge aktivieren, warten bis die LED auf der Rückseite langsam weiß blinkt, dann via App ins WLAN einbinden und den HomeKit-QR-Code für Apple Home scannen, um sie dort dann auch einzubinden.
3. Schalter-Abfrage im **VELUX Active von Netatmo** ggf. überspringen, dann *register other VELUX windows* wählen: erste Auswahl an Fernbedienungen überspringen (*I have other remotes*), aus der zweiten Auswahl *VELUX Basic (Wall switch)* auswählen.
4. Mit einem dünnen Schraubendreher oder einer Büroklammer die Zahnradtaste drücken, bis sich der Rollladen bewegt, *It's done* bestätigen und auf die Erkennung warten. Das für jede weitere Fernbedienung und jeden Rollladen wiederholen.
5. Die Rolläden sind dann im **VELUX Active von Netatmo** und sowohl auch im **Apple Home** eingebunden und können von dort gesteuert werden.

### Bridge aus Apple Home entfernen und zurücksetzen

Die Bridge aus Apple Home entfernen (in der VELUX-Active-App darf sie drin bleiben) und anschließend zurücksetzen, damit sie die Verbindung zu Apple Home vergisst:

1. Bridge aus **Apple Home** entfernen
2. Zahnradtaste auf der Rückseite der Bridge ca. 10–15 Sekunden gedrückt halten.
   * Die LED blinkt erst schnell blau, dann grün und final rot.
   * Bei schnellem Rot loslassen und kurz zur Bestätigung nochmal kurz drücken (LED bleibt dauerhaft rot).
3. Gerät neu starten
   * LED blinkt erst langsam grün (Bootmodus) und geht dann in langsames weißes blinken über (Verbindungsmodus)

### HomeKit Binding und manuelle mDNS/Avahi-Ermittlung

Nach der Installation des HomeKit Bindings tauchte leider nichts automatisch in der Inbox auf – Bridge Detection funktionierte also nicht, weshalb Handarbeit angesagt war. Auf dem OpenBSD-Host auf dem openHAB läuft, halfen `dbus` und `avahi`:

{{< highlight shell "linenos=table" >}}
pkg_add -i dbus avahi
/etc/rc.d/messagebus start
/etc/rc.d/avahi_daemon start

avahi-browse -rt _hap._tcp
{{< /highlight >}}

Die Ausgabe liefert die Parameter für die manuelle Konfiguration:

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

Da finden wir alle Werte um ein `HomeKit`-Bridge Thing manuell via *Advanced Options* zu konfigurieren:

* **IP:** `10.66.0.14:5001`
* **Unique ID:** `23:11:9D:DE:33:CF`
* **HTTP Host Header:** `VELUX\032Gateway.local:5001` (`\032` ist wichtig)

{{< admonition type="info" title="Unique ID egal" open=true >}}
Mir ist aufgefallen, dass sich nach einem Reset der Bridge deren id (MAC-Adresse) – und damit auch die Unique ID – geändert hat. Kurioserweise hat die openHAB-Bridge mit der alten Unique ID trotzdem problemlos eine Verbindung zur Bridge aufgebaut, die inzwischen eine neue Unique ID hatte. Hätte ich das früher bemerkt und statt der vermeintlich unveränderlichen alten ID direkt die neue eingetragen, wäre mir der „Already paired“-Ärger (siehe Problemlösungen unten) vermutlich erspart geblieben.
{{< /admonition >}}

Nach dem Speichern startest du die Authentifizierung und gibst den Pairing-Code im Format aaa-bb-ccc ein – du findest ihn auf der Rückseite der Bridge direkt über dem HomeKit-QR-Code. Wenn alles klappt, schließt das Pairing mit „OK“ ab. Anschließend tauchen die bereits bekannten Geräte (bei mir die beiden Rollläden) in der openHAB-Inbox auf, sodass du sie dort als Things und danach als Equipment anlegen kannst.

{{< figure src="/images/Velux_Bridge_Thing.png" alt="Velux Bridge Thing" caption="Velux Bridge Thing" class="ma0 w-75" >}}
{{< figure src="/images/Roller_Shutter_Equipment.png" alt="Roller Shutter Equipment" caption="Roller Shutter Equipment" class="ma0 w-75" >}}


### Praxistest & Slider-Workaround in openHAB

Kaum war das Roller-Shutter-Equipment angelegt, ging es ans Testen: Hoch und runter klappt sofort \o/ – nur das Anhalten irgendwo dazwischen hakte gewaltig. In der VELUX-Active-App gibt es schlicht einen Slider von Offen nach Geschlossen, also habe ich das Verhalten in openHAB mit einem eigenen Position-Target-Item samt Slider nachgebaut:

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

{{< admonition type="tip" title="Verhalten bei Zwischenpositionen" open=true >}}
Hätte ich nicht gedacht, aber in der Praxis funktioniert der Workaround tatsächlich brauchbar gut, zeigt aber eine Eigenheit: Setzt man das Slider-Target auf einen Wert ungleich 0 % oder 100 %, fährt der Rollladen los, stoppt aber manchmal vorzeitig, meldet den aktuellen Status vom Motor zurück und setzt die Fahrt fort, bis er nah genug am Zielwert liegt, um dann dort zu stoppen.
{{< /admonition >}}

## Fehlerbehebung

### Rollo-Reset

Ein großer Stolperstein, an dem ich lange hing: Nachdem die Bridge in VELUX Active von Netatmo eingebunden war, hat sie die Rollläden nicht mehr erkannt oder hinzugefügt – und selbst der Identify-Button in der App blieb ohne Reaktion. Geholfen hat ein Reset der Rollladenmotoren gefolgt von einem Wiederanlernen der Fernbedienungen. Für mein SSL-Rollo mit Multifunktionsknopf gilt laut https://www.youtube.com/watch?v=FEzcAbHDXJw: Knopf 1× kurz drücken (Motor an), 2× kurz drücken (Motor aus), bei eingeschaltetem Motor ca. 10 Sekunden gedrückt halten, bis der Reset startet und der Rollladen sich bewegt. Anschließend an der Fernbedienung Pairing, Stop (Mitte) und Abwärts drücken.
Danach nochmal ein Reset der Bridge und alles sauber von vorn führte dann zum Ziel.

{{< admonition type="warning" title="Arbeiten am Dach" open=true >}}
Vorsicht beim Arbeiten am offenem Fenster. Im Video ist der Rollo Motor einfach erreichbar am Demo-Dachfenster. In der Realität sind die Rollo-Motoren am eingebauten Dachfenster leider nicht ganz so einfach erreichbar.
{{< /admonition >}}

### Pairing Error: `Already Paired`

Falls das erste Erstellen der Bridge in openHAB scheitert und beim Neuversuch „Already paired“ erscheint – ohne sichtbaren Netzwerkverkehr mit `tcpdump` zwischen openHAB und Bridge –, hat das Entfernen des alten Bridge Things im openHAB UI nicht ausgereicht.

Thing eventuell via openHAB Karaf Console löschen:

{{< highlight shell "linenos=table" >}}
ssh -p 8101 openhab@127.0.0.1
openhab:things list | grep homekit:bridge
openhab:things remove <thingID>
{{< /highlight >}}

Dann  /var/db/openhab/ nach der Bridge ID durchsuchen:

{{< highlight shell "linenos=table" >}}
grep -r '23:11:9D:DE:33:CF' /var/db/openhab/
{{< /highlight >}}

{{< admonition type="warning" title="JSONDB und Backups bereinigen" open=true >}}
openHAB stoppen, das JSON-Objekt aus `org.openhab.binding.homekit.internal.persistence.HomekitKeyStore.json` entfernen und alle Backups unter `/var/db/openhab/jsondb/backup/` aus dem Weg räumen (warum auch immer openHAB in Backups schaut – das hat einige graue Haare gekostet). Danach kann openHAB wieder gestartet und die Bridge erneut angelegt werden. Das finale Pairing sollte dann mit *OK* erfolgreich enden.
{{< /admonition >}}


{{< admonition type="info" title="Neue Unique ID ausprobieren" open=true >}}
Wie oben erwähnt, vielleicht hilft auch einfach, eine neue andere Unique ID auszuprobieren. Ich habs nicht getestet, könnte möglicherweise aber der einfachere Weg um das Problem herum sein ;)
{{< /admonition >}}

## Funkmitschnitt auf 868,95 MHz mit RTL-SDR

Wer einen [RTL-SDR-Stick](https://ebay.us/cUhJMW#affiliate) herumliegen hat, kann die Kommunikation zwischen Fernbedienung und Rollladen live beobachten. Die Rollläden funken auf der Standardfrequenz `868.95 MHz` mit dem Somfy io-homecontrol-Protokoll (`-R 189`):

{{< highlight shell "linenos=false" >}}
sudo rtl_433 -s 1024k -f 868.95M -M hires -M level -F kv -F json:868_packets.jsonl -R 189
{{< /highlight >}}

Ein Blick in `868_packets.jsonl` zeigt:

{{< highlight json "linenos=false" >}}
{"time" : "2026-12-22 09:55:32.144234", "model" : "Somfy-IOHC", "id" : 9242463, "dst_id" : 63, "msg_type" : 0, "msg" : "0161c8000000", "mode" : "One-way", "version" : 0, "counter" : 2115, "mac" : "7c1440f05fbe", "flag_end" : 1, "flag_start" : 1, "flag_mode" : 1, "flag_beacon" : 0, "flag_routed" : 0, "flag_lpm" : 1, "mic" : "CRC", "mod" : "FSK", "freq1" : 868.937, "freq2" : 868.989, "rssi" : 1.079, "snr" : 31.352, "noise" : -31.352}
{"time" : "2026-12-22 09:55:37.998047", "model" : "Somfy-IOHC", "id" : 9242463, "dst_id" : 63, "msg_type" : 0, "msg" : "0161d2000000", "mode" : "One-way", "version" : 0, "counter" : 2116, "mac" : "be52041d0d1d", "flag_end" : 1, "flag_start" : 1, "flag_mode" : 1, "flag_beacon" : 0, "flag_routed" : 0, "flag_lpm" : 0, "mic" : "CRC", "mod" : "FSK", "freq1" : 868.921, "freq2" : 868.980, "rssi" : 1.481, "snr" : 32.602, "noise" : -32.602}
{{< /highlight >}}

Man kann zwar im Klartext mitlesen, aber `counter` und `mac` sollen gegen Replay-Angriffe schützen. Spannend ist auch die Rollenverteilung auf dem Funkkanal: Die Fernbedienung scheint im Mitschnitt primär *one-way* zu senden, während die Bridge im Zusammenspiel mit Motoren und Statusmeldungen eher *two-way* unterwegs zu sein scheint. Wer tiefer in die Protokoll-Details von io-homecontrol einsteigen möchte, findet unter [https://github.com/Velocet/iown-homecontrol](https://github.com/Velocet/iown-homecontrol) einen guten Startpunkt.


## Läuft erstmal – und jetzt?

Unterm Strich funktioniert das Setup jetzt zuverlässig in openHAB, auch wenn die offizielle VELUX-Dokumentation bei mDNS-Details, Reset-Reihenfolgen und verbliebenen KeyStore-Einträgen nicht wirklich sonderlich hilfreich war ;) Für die Zukunft bieten sich spannendere Automatisierungen rund um Sonnenstand, Raumtemperaturen und Szenen an – und die 868-MHz-Mitschnitte bleiben als kleines Nebenprojekt für weitere Beobachtungen im Lab.

