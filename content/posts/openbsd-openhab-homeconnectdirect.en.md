---
title: "Home Connect Direct openHAB Binding – on OpenBSD"
subtitle: "From the Home Connect App to Local Binding in a Single Weekend"
date: 2026-12-07T18:50:33+01:00
lastmod: 2026-12-07T18:50:33+01:00
draft: false
description: "A thankfully short odyssey getting the Home Connect Direct Binding running on OpenBSD – including a Rust port and BoringSSL fixes."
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

## Cloud Once and Back: The Plan for a Local Dishwasher

It recently caught my eye that our Bosch dishwasher supports Home Connect. (Yeah, yeah, run the dishwasher more often ;) For openHAB, alongside the cloud option, there is also the [openHAB Home Connect Direct Binding](https://www.openhab.org/addons/bindings/homeconnectdirect/), which talks directly to the appliance without going through the cloud. A local integration without the cloud is obviously much nicer – so the goal was set: get the dishwasher into openHAB, without the cloud.

On paper, the plan looked pretty straightforward:

1. First bring the appliance into the cloud using a smartphone and the Home Connect app.
2. Download the dishwasher's device profile with the [Home Connect Profile Downloader](https://github.com/bruestel/homeconnect-profile-downloader).
3. Upload the profile in the Home Connect Direct Binding, configure it, and done.
4. Afterward, remove and delete the cloud access.

{{< admonition type="info" title="Short-Term Cloud Detour" open=true >}}
Even when the goal is local control without the cloud, the initial setup with the app to get the appliance onto Wi-Fi and cloud access for the initial device profile download are needed once and can be removed afterward.
{{< /admonition >}}

---

## Porting, Detours, and a Blazingly Fast Maintainer

### The Profile Downloader: Electron vs. Rust on OpenBSD

In version `1.0.2`, `home-connect-profile-downloader` is a Node-based Electron app with hundreds of dependencies – practically not worth porting to OpenBSD. Fortunately, the `2.0.0-beta` branch is a rewrite in Rust. Since there are plenty of Rust ports on OpenBSD, that looked much more promising.

After a bit of research into how Rust ports are structured on OpenBSD, the project built cleanly in short order. Right after startup, though, came the first roadblock:

{{< highlight text >}}
No wgpu backend feature that is implemented for the target platform was enabled
{{< /highlight >}}

A few patches to dependent crates got around that and the app launched. Once started, you have to authenticate against the cloud – yet the login window stayed blank. After hours of fruitless searching, I opened [Issue #26 in the homeconnect-profile-downloader repository](https://github.com/bruestel/homeconnect-profile-downloader/issues/26).

### The Wine Detour via Windows Binaries

After opening the issue, I tried the Windows release of the `2.0.0` beta. Even though the installer had `x86_64-setup.exe` in its name, it was typically 32-bit-based and could not be launched directly under OpenBSD with Wine. With `7z x`, however, it was easy to unpack and start the binary directly:

{{< highlight bash >}}
7z x hcpd-2.0.0-beta.2-windows-aarch64-setup.exe
WGPU_BACKEND=vulkan wine hcpd.exe
{{< /highlight >}}

The unpacked Windows binary started, but showed no fonts and was unusable. So I tried the same trick again with the `1.0.2` Electron Windows setup – which is just a .zip file, and sure enough, it started and actually worked. That let me download the dishwasher's profile under Wine.

The maintainer reacted super fast and pushed a patch within a day – including the `wgpu` error. Had I known how quick he is, I probably would have skipped the Wine detour with the Windows binaries; still, it was an interesting side trip with a happy ending. That led to the [homeconnect-profile-downloader 2.0.0-beta.3](https://github.com/bruestel/homeconnect-profile-downloader/releases/tag/2.0.0-beta.3) release, which fixed both `*BSD` issues.

{{< figure src="/images/hcpd-in-action.png" alt="Home Connect Profile Downloader on OpenBSD fetching the dishwasher profile" caption="Profile download for the Bosch dishwasher on OpenBSD" class="ma0 w-75" >}}

There are no prebuilt binaries for OpenBSD, but once `2.0.0` comes out, my port is ready and there will be packages. Until then, the port lives in my repository at [buzzdeee/mystuff – misc/hcpd](https://github.com/buzzdeee/mystuff/tree/main/misc/hcpd).

{{< admonition type="tip" title="OpenBSD Port" open=false >}}
As long as `2.0.0` is not finally released yet, you can use the port locally via `misc/hcpd` from `mystuff`; official packages are planned after the release.
{{< /admonition >}}

### openHAB Home Connect Direct Binding and BoringSSL on OpenBSD

Once the profile was uploaded in the Home Connect Direct Binding, the binding initially refused to connect to the dishwasher and reported:

{{< highlight text >}}
COMMUNICATION_ERROR The running system (OpenBSD amd64) does not support secure connections.
{{< /highlight >}}

After a bit of digging on my own, I opened [Issue #22513 on openhab-addons](https://github.com/openhab/openhab-addons/issues/22513). The binding uses a custom version of the `conscrypt` library, which in turn relies on native BoringSSL bindings – and those were naturally not included for OpenBSD.

The same maintainer as on the profile downloader delivered a fix for the `conscrypt` library in no time and provided a test version of the binding just a day later. It included native BoringSSL bindings for `OpenBSD amd64`, though at first it still linked against `libm` and `libpthread` – suboptimal if shared library versions there get bumped. Fortunately, nothing in BoringSSL used `libm` or `libpthread` and `libc` was statically linked, so a fixed version was available just a few hours later.

{{< figure src="/images/bosch-dishwasher-thing-green.png" alt="Bosch dishwasher Thing finally Online" caption="Bosch dishwasher Thing finally Online" class="ma0 w-75" >}}
{{< figure src="/images/openhab-bosch-dishwasher.png" alt="The corresponding Bosch dishwasher Item" caption="The corresponding Bosch dishwasher Item" class="ma0 w-75" >}}

{{< admonition type="note" title="Architectures and Release Outlook" open=false >}}
Alongside `OpenBSD amd64`, the updated version also adds support for `arm64` and is included in the newly published `5.3.0.M6` pre-release. If you want to test it, openHAB and openHAB addon ports for M6 are in my [mystuff/misc](https://github.com/buzzdeee/mystuff/tree/main/misc) repo.
{{< /admonition >}}

---

## Done – And What Comes Next?

Thanks to the incredible support of the [Home Connect Direct Binding maintainer](https://github.com/bruestel), the dishwasher was completely integrated into openHAB from Friday evening to Sunday evening – without a permanent cloud dependency. Once `home-connect-profile-downloader` version `2.0.0` is finally released and `openHAB 5.3.0` lands in the ports tree, maintaining the setup on OpenBSD will be even more relaxed. Next up, I probably need a dynamic electricity tariff so the dishwasher gets started whenever power is cheap ;)

