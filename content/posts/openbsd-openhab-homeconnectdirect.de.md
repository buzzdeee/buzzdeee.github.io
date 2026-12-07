---
title: "Homeconnect Direct openHAB Binding – unter OpenBSD"
subtitle: "Von der Home-Connect-App bis zum lokalen Binding in einem Wochenende"
date: 2026-12-07T18:50:33+01:00
lastmod: 2026-12-07T18:50:33+01:00
draft: false
description: "Glücklicherweise kurze Odyssee das Home Connect Direct Binding – inklusive Rust-Port und BoringSSL-Fixes unter OpenBSD ans laufen zu bringen."
license: "MIT"
images: [ "/images/home-connect-direct-openbsd.jpg", "/images/hcpd-in-action.png", "/images/bosch-dishwasher-thing-green.png", "/images/openhab-bosch-dishwasher.png" ]

tags: ["OpenBSD", "openHAB", "HomeConnect", "Rust", "SmartHome", "Porting"]
categories: ["OpenBSD", "SmartHome"]

featuredImage: "/images/home-connect-direct-openbsd.jpg"
featuredImagePreview: "/images/home-connect-direct-openbsd.jpg"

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
  images: [ "/images/home-connect-direct-openbsd.jpg", "/images/hcpd-in-action.png", "/images/bosch-dishwasher-thing-green.png", "/images/openhab-bosch-dishwasher.png" ]
  # ...
---

## Einmal Cloud und zurück: Der Plan für den lokalen Geschirrspüler

Vor Kurzem war mir aufgefallen, dass unser Bosch Geschirrspüler Home Connect unterstützt. (Ja Ja, öfters mal den Geschirrspüler benutzen ;) Für openHAB gibt es neben der Cloud-Variante auch das [openHAB Home Connect Direct Binding](https://www.openhab.org/addons/bindings/homeconnectdirect/), das direkt und ohne Cloud mit dem Gerät kommuniziert. Eine lokale Anbindung ohne Cloud ist natürlich deutlich angenehmer – also war das Ziel gesetzt: Geschirrspüler ins openHAB, und zwar ohne Cloud.

Der geplante Ablauf sah in der Theorie recht simpel aus:

1. Das Gerät zunächst mit dem Smartphone und der Home-Connect-App in die Cloud bringen.
2. Mit dem [Home Connect Profile Downloader](https://github.com/bruestel/homeconnect-profile-downloader) das Geräteprofil des Geschirrspülers herunterladen.
3. Das Profil im Home Connect Direct Binding hochladen, konfigurieren und fertig.
4. Danach den Cloud-Zugang wieder entfernen und löschen.

{{< admonition type="info" title="Kurzzeitiger Cloud-Umweg" open=true >}}
Auch wenn das Ziel eine lokale Steuerung ohne Cloud ist, wird die initiale Einrichtung mit der App, um das Gerät ins WLAN zu bekommen, und der Cloud-Zugang für den initialen Download des Geräteprofils einmalig benötigt und kann anschließend wieder entfernt werden.
{{< /admonition >}}

---

## Portieren, Umwege und ein rasend schneller Maintainer

### Der Profile Downloader: Electron vs. Rust unter OpenBSD

In Version `1.0.2` ist der `home-connect-profile-downloader` eine Electron-App auf Node-Basis mit Hunderten Abhängigkeiten – unter OpenBSD praktisch nicht sinnvoll portierbar. Glücklicherweise gibt es im `2.0.0-beta`-Zweig bereits eine Neuimplementierung in Rust. Da es unter OpenBSD einige Rust-Ports gibt, sah das deutlich vielversprechender aus.

Nach etwas Recherche, wie Rust-Ports unter OpenBSD aufgebaut sind, ließ sich das Projekt auch recht schnell sauber bauen. Direkt nach dem Start folgte jedoch der erste Roadblock:

{{< highlight text >}}
No wgpu backend feature that is implemented for the target platform was enabled
{{< /highlight >}}

Mit ein paar Patches an den abhängigen Crates ließ sich das umgehen und die Anwendung startete. Nach dem Start muss man sich gegen die Cloud authentifizieren – doch das Login-Fenster blieb leer. Nach stundenlanger, vergeblicher Suche eröffnete ich [Issue #26 im homeconnect-profile-downloader Repository](https://github.com/bruestel/homeconnect-profile-downloader/issues/26).

### Der Wine-Umweg über Windows-Binaries

Nach dem Eröffnen des Issues probierte ich das Windows-Release der `2.0.0`-Beta aus. Obwohl der Installer `x86_64-setup.exe` im Namen trug, war er typischerweise 32-Bit-basiert und ließ sich unter OpenBSD mit Wine nicht direkt starten. Mit `7z x` ließ sich das Ganze aber einfach auspacken und das Binary direkt anstarten:

{{< highlight bash >}}
7z x hcpd-2.0.0-beta.2-windows-aarch64-setup.exe
WGPU_BACKEND=vulkan wine hcpd.exe
{{< /highlight >}}

Das ausgepackte Windows-Binary startete zwar, zeigte aber keine Fonts an und war damit unbenutzbar. Also versuchte ich denselben Trick noch einmal mit dem `1.0.2`-Electron-Windows-Setup - das einfach nur eine .zip Datei war – und siehe da: Es startete und funktionierte tatsächlich. Damit konnte ich unter Wine das Profil des Geschirrspülers herunterladen.

Der Maintainer reagierte extrem schnell und schob innerhalb eines Tages einen Patch nach – inklusive des `wgpu`-Fehlers. Hätte ich gewusst, wie fix er ist, hätte ich mir den Wine-Umweg mit den Windows-Binaries vermutlich gespart; trotzdem war es ein interessanter Abstecher mit Happy End. Daraus entstand schließlich das Release [homeconnect-profile-downloader 2.0.0-beta.3](https://github.com/bruestel/homeconnect-profile-downloader/releases/tag/2.0.0-beta.3), das beide `*BSD`-Probleme behoben hat.

{{< figure src="/images/hcpd-in-action.png" alt="Home Connect Profile Downloader unter OpenBSD beim Abruf des Geschirrspüler-Profils" caption="Profil-Download für den Bosch Geschirrspüler unter OpenBSD" class="ma0 w-75" >}}

Für OpenBSD gibt es zwar keine fertigen Binaries zum Download, aber sobald `2.0.0` erscheint, ist mein Port vorbereitet und es wird Packages geben. Bis dahin liegt der Port in meinem Repository unter [buzzdeee/mystuff – misc/hcpd](https://github.com/buzzdeee/mystuff/tree/main/misc/hcpd).

{{< admonition type="tip" title="Port für OpenBSD" open=false >}}
Solange `2.0.0` noch nicht final released ist, lässt sich der Port lokal über `misc/hcpd` aus `mystuff` nutzen; nach dem Release sind offizielle Packages geplant.
{{< /admonition >}}

### openHAB Home Connect Direct Binding und BoringSSL unter OpenBSD

Nachdem das Profil im Home Connect Direct Binding hochgeladen war, wollte sich das Binding zunächst nicht mit dem Geschirrspüler verbinden und meldete:

{{< highlight text >}}
COMMUNICATION_ERROR The running system (OpenBSD amd64) does not support secure connections.
{{< /highlight >}}

Nach etwas eigener Recherche eröffnete ich [Issue #22513 bei openhab-addons](https://github.com/openhab/openhab-addons/issues/22513). Das Binding nutzt eine angepasste Version der `conscrypt`-Library, die wiederum auf nativen Bindings von BoringSSL aufsetzt – und diese waren natürlich nicht für OpenBSD enthalten.

Derselbe Maintainer wie schon beim Profile Downloader lieferte in Windeseile einen Fix für die `conscrypt`-Library und stellte schon einen Tag später eine Testversion des Bindings bereit. Diese enthielt native BoringSSL-Bindings für `OpenBSD amd64`, linkte zunächst aber noch gegen `libm` und `libpthread` – suboptimal, falls dort Shared-Library-Versionen gebumpt werden. Zum Glück nutzte nichts in BoringSSL `libm` oder `libpthread` und `libc` war statisch gelinkt, sodass nur wenige Stunden später eine korrigierte Version bereitstand.

{{< figure src="/images/bosch-dishwasher-thing-green.png" alt="Bosch Geschirrspüler Thing endlich Online" caption="Bosch Geschirrspüler Thing endlich Online" class="ma0 w-75" >}}
{{< figure src="/images/openhab-bosch-dishwasher.png" alt="Das dazugehörige Bosch Geschirrspüler Item" caption="Das dazugehörige Bosch Geschirrspüler Item" class="ma0 w-75" >}}

{{< admonition type="note" title="Architekturen und Release-Ausblick" open=false >}}
Die aktualisierte Version bringt neben `OpenBSD amd64` auch Unterstützung für `arm64` mit und ist in der gerade veröffentlichten `5.3.0.M6`-Pre-Release enthalten. Wer's testen möchte, openHAB und openHAB addon Ports für die M6 gibt's in meinem [mystuff/misc](https://github.com/buzzdeee/mystuff/tree/main/misc) Repo.
{{< /admonition >}}

---

## Geschafft – und was kommt jetzt?

Dank der unglaublichen Unterstützung des [Maintainers vom Home Connect Direct Binding](https://github.com/bruestel) war der Geschirrspüler von Freitagabend bis Sonntagabend komplett in openHAB integriert – ohne dauerhafte Cloud-Abhängigkeit. Sobald der `home-connect-profile-downloader` in Version `2.0.0` final erscheint und `openHAB 5.3.0` im Ports Tree gelandet ist, wird das Setup unter OpenBSD noch entspannter wartbar. Als nächstes brauche ich dann wohl einen dynamischen Stromtarif, damit ich der Geschirrspüler dann gestartet wird, wenns grad preiswert ist ;)

