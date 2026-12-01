---
license: "MIT"
title: "Automated OpenBSD Updates and Reinstallations in the Homelab"
subtitle: "From Jenkins and bsd.rd to OpenVox – how my pure-OpenBSD setup grew over time"
description: "History, architecture, testing with -snapshot, and the current workflow for automating installations and upgrades of OpenBSD hosts and VMs using Jenkins, Autoinstall, bsd.rd, and OpenVox."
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

## A Long Time Ago

Sometimes life writes the best automation stories: the real catalyst for this setup was the birth of my first child – and with it, the foreseeable realization that time for long late-night tinkering sessions in the homelab would get a lot scarcer. At the same time, the timing was surprisingly good: `autoinstall` had recently landed in OpenBSD, and the ports tree already had a fairly early version of Puppet – while Salt and Ansible didn't leave a great impression on me. That must have been around 2013.

Over the years, this "system" has grown, proven itself in everyday operation, and today manages my entire homelab: hosts and VMs, all pure OpenBSD. Before we dive into the actual installation flow in detail, it's worth looking back at how the whole thing came together.

### History: How the Setup Grew

At the beginning was **Jenkins**, which alongside a few other jobs mainly handled backup and restore. A backup was taken before a manual installation and restored afterward. That was okay-ish for clients, but pretty clunky for servers.

Next came OpenBSD's **Autoinstall**. Setting that up meant putting a fair bit of infrastructure in place first:

* An HTTP server along with DHCP, TFTP, NFS, `bootparamd`, and `mopd` (back then still for my VAXStation)
* Scripts to build `siteXX.tgz`
* Integration of backup and restore
* Initially without support for disk partitioning, which made it impractical for all hosts – once that arrived about a year later, it became practical across the board

With plain shell scripts for restoring services and doing similar tasks, though, you hit limits pretty quickly. So I looked around and compared Salt, Puppet, and Ansible. Puppet made the most robust impression back then – and I haven't regretted it to this day. Central control where policy is enforced from the server is great.

My first steps with Puppet were chaotic: no Hiera and no PuppetDB. My `site.pp` was pretty big and messy ;) That changed when I stumbled across the **Roles & Profiles pattern** and got proper inheritance and overrides working in Hiera – with roles defined in Hiera and profiles in a module. Getting to that point took well over a year, but once there, it was a clean architecture: modular, reusable, no redundancies, and so on.

{{< admonition type="info" title="Current State at a Glance" open=true >}}
Today, Jenkins, `autoinstall` with `bsd.rd`, `siteXX.tgz`, and OpenVox fit together seamlessly. The diagram below shows the full flow of the current setup.
{{< /admonition >}}

{{< figure src="/images/Host_update_procedure.png" alt="Flowchart of automated OpenBSD host and VM installation via Jenkins, bsd.rd, and OpenVox" caption="Complete workflow for automating installations and upgrades of OpenBSD hosts and VMs." class="ma0 w-75" >}}

---

## The Installation Workflow in Detail

The current process starts centrally in Jenkins and then hands control over to the install server, the target host or VM, and finally OpenVox.

### 1. `trigger_installation` and `prepare_netboot`

Things kick off with the `trigger_installation` Jenkins job. First, it calls the `prepare_netboot` job, which triggers the following steps:

{{< figure src="/images/trigger_installation.png" alt="trigger_installation Jenkins job parameters"
 caption="trigger_installation Jenkins job parameters" class="ma0 w-75" >}}

* Set a 1-hour timeout (downtime) in Icinga2 for the host being installed
* SSH to the OpenVox server: issue an autosign request in OpenVox and – unless the target is the OpenVox server itself – delete the host's old certificate and clean up the node
* SSH to one of the install servers: trigger a script that downloads the base sets (it would be pretty annoying if the internet went down mid-installation), prepares `siteXX.tgz` (specifically including the `/runme` script and the OpenVox autosign secret), and sets up netboot for the target platform (relevant files on TFTP, NFS, etc., and autoinstall files over HTTP)
* SSH to the backup server to trigger the host's backup script if one exists (several hosts are 100% managed by OpenVox and don't need a backup)

Once all of that is ready, the `prepare_netboot` Jenkins job finishes.

### 2. Building `bsd.rd`, Rolling It Out via HTTP, and Starting `autoinstall`

Next, the `trigger_installation` Jenkins job takes over again. It logs into the install server via SSH, builds a bootable `bsd.rd` with autoinstall details, and places it on the HTTP server. After that, the target host is triggered to download `bsd.rd`, copy it to `/bsd`, and initiate a reboot. Then `trigger_installation` is done.

{{< highlight shell "linenos=table" >}}
# Simplified flow on the target host (after staging on the HTTP server):
# 1. Fetch bootable bsd.rd incl. autoinstall data from HTTP server into /bsd
# 2. Reboot the target system so bsd.rd runs autoinstall
ftp -o /bsd http://installserver/path/to/bsd.rd && reboot
{{< /highlight >}}

The host or VM reboots, starts the `autoinstall` process, installs the install sets previously downloaded on the install server including `siteXX.tgz`, tidies up a few small things at the end, and performs another reboot.

### 3. First Boot, `/runme`, and OpenVox

On the first reboot, the `/runme` script runs via `rc.firsttime`. The `/runme` script checks the network connection – if the test fails, it waits a bit and tries again.

{{< admonition type="tip" title="Why the network check in /runme matters" open=true >}}
Right after a fresh boot or on VMs, the network connection may not be up immediately. A retry loop with a connectivity check keeps later steps from failing on an unready network – especially on a router, where that's crucial.
{{< /admonition >}}

Once the network connection is up, OpenVox and a small set of other packages are installed. After that, OpenVox is started, the new certificate is signed via autosign, and the OpenVox run starts to configure the system (or, for the OpenVox server itself, `puppet apply` for `openvoxdb`, `openvox-server`, and `nginx`, plus restoring the database and `/etc/puppetlabs`). At the end, the procedure checks whether a final backup needs to be restored before the run reaches `Finish`. Wrapping up also means a look at the Icingaweb2 interface and Puppetboard to verify that everything went smoothly.

{{< figure src="/images/puppetboard.png" alt="Puppetboard" caption="Puppetboard" class="ma0 w-75" >}}

### Living with `-snapshot` and a Test VM Before Upgrading Production

Since I run `-snapshot` everywhere, it happens fairly often that the base system and packages aren't in sync. For that, I have a test VM where I can test all the relevant roles before upgrading the "production host". That's also worth doing because even when base system and packages are in sync, various updates can still cause minor issues and incompatibilities – for example, version bumps in PHP, Python, or Ruby, or changes in configuration files.

---

## And Then There Was Also...

From a mix of less free time starting around 2013, OpenBSD's then-fresh `autoinstall`, and a solid Puppet setup, a system has grown over the years that reliably does its job in the homelab.

In individual follow-up posts, I'll take a closer look at the different pieces of the setup – including Jenkins, Autoinstall, and the OpenVox server.

