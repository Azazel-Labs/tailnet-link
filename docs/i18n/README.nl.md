<div align="center">

# <img src="../../assets/icons/tailnet-link.png" alt="" height="32" align="absmiddle"> Tailnet Link

[![CI](https://github.com/Azazel-Labs/tailnet-link/actions/workflows/ci.yml/badge.svg)](https://github.com/Azazel-Labs/tailnet-link/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/Azazel-Labs/tailnet-link)](https://github.com/Azazel-Labs/tailnet-link/releases/latest)
[![Rust 1.95+](https://img.shields.io/badge/rust-1.95%2B-orange?logo=rust)](https://www.rust-lang.org)
[![License: MIT-0](https://img.shields.io/badge/license-MIT--0-blue)](../../LICENSE)
[![Discord](https://img.shields.io/badge/discord-join-5865F2?logo=discord&logoColor=white)](https://discord.gg/bdwPUNwJv7)
[![Platforms](https://img.shields.io/badge/platforms-Windows%20%7C%20macOS%20%7C%20Linux-lightgrey)](../../README.md#download)

[English](../../README.md)&nbsp;· [Afrikaans](README.af.md)&nbsp;· [Català](README.ca.md)&nbsp;· [Čeština](README.cs.md)&nbsp;· [Dansk](README.da.md)&nbsp;· [Deutsch](README.de.md)&nbsp;· [Ελληνικά](README.el.md)&nbsp;· [Español&nbsp;(Latinoamérica)](README.es-419.md)&nbsp;· [Español&nbsp;(España)](README.es-ES.md)&nbsp;· [Suomi](README.fi.md)&nbsp;· [Français](README.fr.md)&nbsp;· [Magyar](README.hu.md)&nbsp;· [Bahasa&nbsp;Indonesia](README.id.md)&nbsp;· [Italiano](README.it.md)&nbsp;· [日本語](README.ja.md)&nbsp;· [한국어](README.ko.md)&nbsp;· [Norsk&nbsp;bokmål](README.nb.md)&nbsp;· Nederlands&nbsp;· [Polski](README.pl.md)&nbsp;· [Português&nbsp;(Brasil)](README.pt-BR.md)&nbsp;· [Português&nbsp;(Portugal)](README.pt-PT.md)&nbsp;· [Română](README.ro.md)&nbsp;· [Русский](README.ru.md)&nbsp;· [Српски](README.sr-Cyrl.md)&nbsp;· [Svenska](README.sv.md)&nbsp;· [ไทย](README.th.md)&nbsp;· [Türkçe](README.tr.md)&nbsp;· [Українська](README.uk.md)&nbsp;· [Tiếng&nbsp;Việt](README.vi.md)&nbsp;· [简体中文](README.zh-Hans.md)&nbsp;· [繁體中文](README.zh-Hant.md)

</div>

![Tailnet Link](../images/hero.svg)

**Blijf op je eigen tailnet. Bereik tegelijk de machines in alle andere.**

Met Tailscale ben je bij één tailnet tegelijk ingelogd. Hebben je homelab, je werkgever en een klant elk hun eigen tailnet, dan wissel je steeds van account en valt weg waarmee je verbonden was. Tailnet Link maakt daar een eind aan. Je Tailscale-app blijft precies waar hij is, en Tailnet Link zet de andere tailnets er ongemerkt naast. Zo openen `https://wiki.comet-bebop.ts.net/` en `build-pc.capybara-iguana.ts.net` allebei gewoon.

**[Download de nieuwste versie](https://github.com/Azazel-Labs/tailnet-link/releases/latest)** voor Windows, macOS of Linux. Gratis en open source.

![Tailnet Link](../images/tailnets.png)

*De schermafbeeldingen gebruiken verzonnen tailnets; alle namen en adressen erin zijn fictief.*

## Waarom Tailnet Link

- **Nooit meer van account wisselen.** Voeg zoveel tailnets toe als je nodig hebt en gebruik ze allemaal tegelijk. Je eigen tailnet verbreekt nooit de verbinding.
- **Niets in te stellen.** Log in en het domein van het tailnet wordt voor je gevonden. Open de machines op naam in elke browser.
- **Vindt de websites op je machines.** Machines die een HTTPS-pagina aanbieden, verschijnen in een lijst met de naam en het pictogram van de pagina, op één klik afstand. Geef de websites die je gebruikt een ster, dan worden ze tegels met een afbeelding van de pagina. Elke machine wordt hooguit één keer per dag gecontroleerd.
- **Zit Tailscale niet in de weg.** Geen VPN-adapter, geen routes, geen DNS-wijzigingen. Elk extra tailnet draait als een aparte node in de app, dus niets botst met de Tailscale-app of met elkaar.
- **Standaard afgeschermd.** Elke extra node doet mee met shields up: jij bereikt die tailnets, maar niets daarin kan jouw computer bereiken.
- **Alleen hun verkeer gaat erdoor.** Adressen in je andere tailnets lopen via Tailnet Link. Al het andere gaat rechtstreeks, precies zoals voorheen.
- **Werkt met apps die proxy's negeren.** Extern bureaublad, SSH en databaseclients krijgen met één klik een lokale poort die naar de machine leidt.
- **Werkt ook in de terminal.** Zet `tl` voor curl, git, ssh of ping, of start `tl` los voor een shell waarin de namen uit je tailnets werken.
- **Ruimt zelf op.** De proxyinstelling van het systeem staat alleen aan zolang er iets gerouteerd wordt, en wordt teruggezet bij afsluiten, pauzeren, een crash of stroomuitval.
- **Spreekt jouw taal.** De interface is vertaald in 31 talen.

## Zo werkt het

1. **Voeg een tailnet toe.** De eigen inlogpagina van Tailscale opent in je browser, net als bij de Tailscale-app.
2. **Het domein wordt automatisch gevonden.** Na het inloggen leest Tailnet Link de MagicDNS-naam van het tailnet (bijvoorbeeld `capybara-iguana.ts.net`) en routeert `*.capybara-iguana.ts.net` daarlangs.
3. **Open de machines.** Typ een naam in je browser, of kies een machine uit de lijst om hem te openen, het adres te kopiëren of er een poort naar door te sturen.

## Apps die proxy's negeren

Browsers en de meeste tools volgen de proxyinstelling van het systeem. Extern bureaublad, databaseclients en vergelijkbare apps doen dat niet. Klik daarvoor op de stekkerknop naast een machine en kies een poort: er wordt een vrije lokale poort gekozen en vastgehouden, en je maakt verbinding met `127.0.0.1:<port>`. Op Windows krijgen doorsturingen voor Extern bureaublad een eigen knop **Extern bureaublad openen**.

![Tailnet Link](../images/forward.png)

## In een terminal

Opdrachtregeltools lezen de proxyinstelling van het systeem niet. Zet `tl`, dat met de app wordt geïnstalleerd, voor een opdracht, of start `tl` los voor een shell waarin de namen uit je tailnets werken. De terminalknop in het tabblad **Tailnets** opent er een.

```sh
tl curl http://wiki.capybara-iguana.ts.net/
tl ssh admin@build-pc.capybara-iguana.ts.net
tl ping build-pc.capybara-iguana.ts.net
```

curl, git, npm, pip en de meeste andere tools werken zo, net als ssh, scp en sftp. `tl ping` gebruikt de eigen ping van Tailscale. De details staan in de [Engelse README](../../README.md#in-a-terminal-tl).

## Platforms en download

Tailnet Link werkt op Windows, macOS (in de menubalk) en Linux (GNOME met de AppIndicator-extensie, of KDE). Start op Windows **`tailnet-link-windows-setup.exe`**, open op een Mac **`tailnet-link-macos-universal.dmg`** (Apple Silicon en Intel) en voer op Ubuntu of Debian `sudo apt install ./tailnet-link-linux-amd64.deb` uit. Er zijn ook versies zonder installatieprogramma, en `SHA256SUMS.txt` bevat de controlesommen.

**Niet digitaal ondertekend.** Kies op Windows bij de SmartScreen-waarschuwing **Meer informatie → Toch uitvoeren**. Klik op macOS de eerste keer met de rechtermuisknop op de app en kies **Open**.

## Meer weten

Alle details (de techniek eronder, de systeemproxy, het Windows-installatieprogramma, bestanden, bijdragen) staan in de [Engelse README](../../README.md). Wil je een vertaling verbeteren? Zie [docs/translations.md](../../docs/translations.md).

Copyright © 2026 Azazel Labs LLC. Uitgebracht onder [MIT-0](../../LICENSE). Tailnet Link is niet gemaakt door of gelieerd aan Tailscale Inc. Tailscale is een handelsmerk van Tailscale Inc.
