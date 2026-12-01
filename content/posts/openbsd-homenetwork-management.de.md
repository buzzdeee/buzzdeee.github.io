---
license: "MIT"
title: "Automatisierte OpenBSD-Updates und Neuinstallationen im Homelab"
subtitle: "Von 2013 bis heute: Mit Jenkins, bsd.rd, Autoinstall und OpenVox durchs pur-OpenBSD-Setup"
description: "Wie ein reines OpenBSD-Homelab Hosts und VMs über Jenkins, bsd.rd, Autoinstall und OpenVox automatisiert aktualisiert und neu aufsetzt – gewachsen seit etwa 2013."
date: 2026-12-01T13:09:25+01:00
lastmod: 2026-12-01T13:09:25+01:00
draft: false
images:
  - "/images/openbsd_home_network_jenkins_openvox.jpg"
  - "/images/Host_update_procedure.png"
  - "/images/trigger_installation.png"
  - "/images/puppetboard.png"

tags: ["OpenBSD", "Automation", "Jenkins", "OpenVox", "Autoinstall", "Puppet", "Homelab"]
categories: ["Homelab", "OpenBSD"]

featuredImage: "/images/openbsd_home_network_jenkins_openvox.jpg"
featuredImagePreview: "/images/openbsd_home_network_jenkins_openvox.jpg"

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
  images:
    - "/images/openbsd_home_network_jenkins_openvox.jpg"
    - "/images/Host_update_procedure.png"
    - "/images/trigger_installation.png"
    - "/images/puppetboard.png"
---

## Vor langer langer Zeit

Manchmal schreibt das Leben die besten Automatisierungsgeschichten: Der eigentliche Auslöser für dieses Setup war die Geburt meines ersten Kindes – und damit die absehbare Erkenntnis, dass die Zeit für lange Bastelnächte im Homelab knapper werden würde. Gleichzeitig war der Zeitpunkt erstaunlich günstig: Kurz zuvor war `autoinstall` in OpenBSD aufgeschlagen, und im Ports-Tree tummelte sich damals schon ein ziemlich frühes Puppet – während Salt und Ansible auf mich keinen besonders guten Eindruck machten. Das dürfte so um 2013 herum gewesen sein.

Über die Jahre ist dieses „System“ gewachsen, hat sich im Alltag bewährt und steuert heute mein gesamtes Homelab: Hosts und VMs, alles pur OpenBSD. Bevor wir uns den eigentlichen Ablauf der Installation im Detail ansehen, lohnt sich ein Blick darauf, wie das Ganze über die Jahre entstanden ist.

### Historie: Wie das Setup gewachsen ist

Am Anfang stand **Jenkins**, das neben ein paar anderen Jobs vor allem Backup und Restore verwaltete. Vor einer manuellen Installation wurde ein Backup gezogen und danach wieder eingespielt. Für Clients war das ganz okay, für Server aber ziemlich hakelig.

Als Nächstes kam **Autoinstall** von OpenBSD dazu. Dafür musste zunächst einiges an Infrastruktur aufgesetzt werden:

* HTTP-Server sowie DHCP, TFTP, NFS, `bootparamd` und `mopd` (damals noch für meine VAXStation)
* Skripte, um `siteXX.tgz` zu erstellen
* Einbindung von Backup und Restore
* Anfänglich ohne Support für Disk-Partitionierung, weshalb es nicht für alle Hosts praktikabel war – als das rund ein Jahr später kam, war es dann aber für alle Hosts praktisch

Mit reinen Shell-Skripten, um Services zu restaurieren und Ähnliches zu erledigen, stößt man aber auch schnell an seine Grenzen. Also habe ich mich umgeschaut und Salt, Puppet und Ansible verglichen. Puppet machte damals den robustesten Eindruck – und das habe ich bis heute nicht bereut. Gerade die zentrale Steuerung, bei der die Policy vom Server forciert wird, ist klasse.

Die ersten Schritte mit Puppet waren chaotisch: ohne Hiera und ohne PuppetDB. Meine `site.pp` war ziemlich groß und chaotisch ;) Bis ich dann auf das **Roles-&-Profiles-Pattern** gestoßen bin und in Hiera ordentliche Vererbung und Überschreiben hinbekommen habe – mit Roles in Hiera definiert und Profiles in einem Modul. Das hat über ein gutes Jahr gedauert, bis ich an dem Punkt war, aber dann war es eine saubere Architektur: modular wiederverwendbar, keine Redundanzen und so weiter.

{{< admonition type="info" title="Aktueller Stand im Überblick" open=true >}}
Heute greifen Jenkins, `autoinstall` mit `bsd.rd`, `siteXX.tgz` und OpenVox nahtlos ineinander. Das folgende Diagramm zeigt den vollständigen Ablauf des aktuellen Setups.
{{< /admonition >}}

{{< figure src="/images/Host_update_procedure.png" alt="Ablaufdiagramm der automatisierten OpenBSD-Host- und VM-Installation über Jenkins, bsd.rd und OpenVox" caption="Vollständiger Ablauf der automatisierten Installation und Aktualisierung von OpenBSD-Hosts und VMs." class="ma0 w-75" >}}

---

## Der Ablauf der Installation im Detail

Der aktuelle Ablauf startet zentral über Jenkins und reicht die Steuerung dann über den Installserver und den Zielhost beziehungsweise die VM an OpenVox weiter.

### 1. `trigger_installation` und `prepare_netboot`

Los geht es mit dem Jenkins-Job `trigger_installation`. Als Erstes ruft dieser den Job `prepare_netboot` auf, der folgende Schritte anstößt:


{{< figure src="/images/trigger_installation.png" alt="trigger_installation Jenkins Job Parameter"
 caption="trigger_installation Jenkins Job Parameter" class="ma0 w-75" >}}

* Timeout auf Icinga2 für den zu installierenden Host für 1 Stunde setzen
* Per SSH zum OpenVox-Server: Autosign-Request im OpenVox ausstellen und – sofern es nicht der OpenVox-Server selbst ist – das alte Zertifikat des Hosts löschen und den Node aufräumen
* Per SSH zu einem der Installserver: ein Skript antriggern, das die Base-Sets herunterlädt (wäre schon blöd wenn mitten während der Installation das Internet ausfällt), `siteXX.tgz` (speziell auch das `/runme`-Skript und das OpenVox-Autosign-Secret) vorbereitet und Netboot für die entsprechende Plattform bereitstellt (entsprechende Dateien auf TFTP, NFS etc., Autoinstall-Dateien im HTTP)
* SSH zum Backupserver, um das Backup-Skript des Hosts anzutriggern, falls eines vorhanden ist (diverse Hosts sind zu 100 % mit OpenVox gemanagt, kein Backup notwendig)

Sobald das alles vorbereitet ist, ist der `prepare_netboot`-Jenkins-Job fertig.

### 2. `bsd.rd` bauen, per HTTP ausrollen und `autoinstall` starten

Dann übernimmt der `trigger_installation`-Jenkins-Job wieder. Er loggt sich per SSH auf dem Installserver ein, baut dort ein bootfähiges `bsd.rd` mit Autoinstall-Informationen und legt es auf dem HTTP-Server bereit. Anschließend wird der Zielhost angetriggert, sich die `bsd.rd` herunterzuladen, nach `/bsd` zu kopieren und den Reboot auszulösen. Dann ist `trigger_installation` fertig.

{{< highlight shell "linenos=table" >}}
# Vereinfachter Ablauf auf dem Zielhost (nach Bereitstellung auf dem HTTP-Server):
# 1. Bootfähiges bsd.rd inkl. Autoinstall-Daten vom HTTP-Server nach /bsd holen
# 2. Zielsystem neu starten, damit bsd.rd den Autoinstall startet
ftp -o /bsd http://installserver/path/to/bsd.rd && reboot
{{< /highlight >}}

Der Host oder die VM rebootet, startet den `autoinstall`-Prozess, installiert die auf dem Installserver vorher heruntergeladenen Install-Sets inklusive `siteXX.tgz`, bereitet am Ende Kleinigkeiten vor und macht dann einen Reboot.


### 3. First Boot, `/runme` und OpenVox

Beim ersten Reboot wird das `/runme`-Skript über `rc.firsttime` ausgeführt. Das `/runme`-Skript prüft dann die Netzwerkverbindung – schlägt der Test fehl, wartet es kurz und versucht es erneut.

{{< admonition type="tip" title="Warum der Netzwerk-Check in /runme wichtig ist" open=true >}}
Gerade nach einem frischen Boot oder bei VMs kann die Netzwerkverbindung im ersten Moment noch nicht stehen. Eine Warteschleife mit Verbindungstest verhindert, dass die folgenden Schritte an einem noch nicht fertigen Netz scheitern – vor allem auch beim Router ist das wichtig.
{{< /admonition >}}

Sobald die Netzwerkverbindung steht, werden OpenVox und einige wenige andere Pakete installiert. Danach wird OpenVox gestartet, über Autosign das neue Zertifikat signiert und der OpenVox-Run gestartet, der das System konfiguriert (bzw. beim OpenVox-Server selbst `puppet apply` für `openvoxdb`, `openvox-server` und `nginx` sowie das Wiederherstellen von Datenbank und `/etc/puppetlabs`). Am Ende wird geprüft, ob ein finales Backup zurückgespielt werden muss, bevor der Lauf bei `Finish` endet. Am Ende gehört dann ein Blick auf Icingaweb2 Interface, und Puppetboard dazu, zum verifizeren das alles OK ging.

{{< figure src="/images/puppetboard.png" alt="Puppetboard" caption="Puppetboard" class="ma0 w-75" >}}

### Leben mit `-snapshot` und Test-VM vor dem Produktiv-Upgrade

Da ich überall `-snapshot` laufen habe, kommt es schon öfters mal vor, dass Base-System und Packages nicht im Sync sind. Dafür habe ich eine Test-VM, auf der ich vor dem Upgrade des „Produktionshosts“ alle entsprechenden Rollen testen kann. Das ist auch deshalb sinnvoll, weil es selbst dann, wenn Base-System und Pakete im Sync sind, durch verschiedenste Updates zu kleineren Problemen und Inkompatibilitäten kommen kann – zum Beispiel durch Version-Bumps bei PHP, Python oder Ruby oder durch Änderungen in Konfigurationsdateien.



---

## Und dann war da noch...

Aus einer Mischung aus weniger Freizeit ab ca. 2013, dem damals frischen `autoinstall` in OpenBSD und einem robusten Puppet-Setup ist über die Jahre ein System gewachsen, das im Homelab zuverlässig seinen Dienst tut.

In einzelnen Folgeartikeln werde ich genauer auf die verschiedenen Setups eingehen – unter anderem auf Jenkins, Autoinstall und den OpenVox-Server.

