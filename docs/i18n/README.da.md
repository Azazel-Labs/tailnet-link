<div align="center">

# <img src="../../assets/icons/tailnet-link.png" alt="" height="32" align="absmiddle"> Tailnet Link

[![CI](https://github.com/Azazel-Labs/tailnet-link/actions/workflows/ci.yml/badge.svg)](https://github.com/Azazel-Labs/tailnet-link/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/Azazel-Labs/tailnet-link)](https://github.com/Azazel-Labs/tailnet-link/releases/latest)
[![Rust 1.95+](https://img.shields.io/badge/rust-1.95%2B-orange?logo=rust)](https://www.rust-lang.org)
[![License: MIT-0](https://img.shields.io/badge/license-MIT--0-blue)](../../LICENSE)
[![Discord](https://img.shields.io/badge/discord-join-5865F2?logo=discord&logoColor=white)](https://discord.gg/bdwPUNwJv7)
[![Platforms](https://img.shields.io/badge/platforms-Windows%20%7C%20macOS%20%7C%20Linux-lightgrey)](../../README.md#download)

[English](../../README.md)&nbsp;· [Afrikaans](README.af.md)&nbsp;· [Català](README.ca.md)&nbsp;· [Čeština](README.cs.md)&nbsp;· Dansk&nbsp;· [Deutsch](README.de.md)&nbsp;· [Ελληνικά](README.el.md)&nbsp;· [Español&nbsp;(Latinoamérica)](README.es-419.md)&nbsp;· [Español&nbsp;(España)](README.es-ES.md)&nbsp;· [Suomi](README.fi.md)&nbsp;· [Français](README.fr.md)&nbsp;· [Magyar](README.hu.md)&nbsp;· [Bahasa&nbsp;Indonesia](README.id.md)&nbsp;· [Italiano](README.it.md)&nbsp;· [日本語](README.ja.md)&nbsp;· [한국어](README.ko.md)&nbsp;· [Norsk&nbsp;bokmål](README.nb.md)&nbsp;· [Nederlands](README.nl.md)&nbsp;· [Polski](README.pl.md)&nbsp;· [Português&nbsp;(Brasil)](README.pt-BR.md)&nbsp;· [Português&nbsp;(Portugal)](README.pt-PT.md)&nbsp;· [Română](README.ro.md)&nbsp;· [Русский](README.ru.md)&nbsp;· [Српски](README.sr-Cyrl.md)&nbsp;· [Svenska](README.sv.md)&nbsp;· [ไทย](README.th.md)&nbsp;· [Türkçe](README.tr.md)&nbsp;· [Українська](README.uk.md)&nbsp;· [Tiếng&nbsp;Việt](README.vi.md)&nbsp;· [简体中文](README.zh-Hans.md)&nbsp;· [繁體中文](README.zh-Hant.md)

</div>

![Tailnet Link](../images/hero.svg)

**Bliv på dit eget tailnet. Nå maskiner på alle de andre, på samme tid.**

Med Tailscale kan du kun være logget ind på ét tailnet ad gangen. Har dit hjemmelab, din arbejdsplads og en kunde hver deres, skifter du konto igen og igen, og det, du var forbundet til, ryger. Det gør Tailnet Link en ende på. Din Tailscale-app bliver lige, hvor den er, og Tailnet Link tilføjer stille og roligt de andre tailnets ved siden af, så både `https://wiki.comet-bebop.ts.net/` og `build-pc.capybara-iguana.ts.net` bare åbner.

**[Hent den nyeste udgivelse](https://github.com/Azazel-Labs/tailnet-link/releases/latest)** til Windows, macOS eller Linux. Gratis og open source.

![Fanen Tailnets med to tailnets, der dirigerer, og deres maskiner på listen](../images/tailnets.png)

*Skærmbillederne viser opdigtede tailnets; alle navne og adresser i dem er opfundet.*

## Hvorfor Tailnet Link

- **Slut med at skifte konto.** Tilføj så mange tailnets, du har brug for, og brug dem alle på én gang. Dit eget tailnet afbrydes aldrig.
- **Intet at konfigurere.** Log ind, så findes tailnettets domæne for dig. Åbn dets maskiner ved navn i en hvilken som helst browser.
- **Finder websites på dine maskiner.** Maskiner, der leverer en HTTPS-side, vises på en liste med sidens navn og ikon, kun et klik væk. Giv dem, du bruger, en stjerne, så bliver de til felter med et billede af siden. Hver maskine tjekkes højst én gang om dagen.
- **Kommer ikke i vejen for Tailscale.** Ingen VPN-adapter, ingen ruter, ingen DNS-ændringer. Hvert ekstra tailnet kører som en separat node inde i appen.
- **Låst ned som standard.** Hver ekstra node tilslutter sig med skjoldene oppe: du kan nå de tailnets, men intet i dem kan nå din computer.
- **Kun deres trafik går igennem.** Adresser i dine andre tailnets går gennem Tailnet Link. Alt andet går direkte, præcis som før.
- **Virker med apps, der ignorerer proxyer.** Fjernskrivebord, SSH og databaseklienter får med ét klik en lokal port, der fører til maskinen.
- **Virker også i terminalen.** Sæt `tl` foran curl, git, ssh eller ping, eller kør `tl` alene for at få en shell, hvor navnene i dine tailnets virker.
- **Rydder op efter sig.** Systemets proxyindstilling er kun slået til, mens noget dirigeres, og sættes tilbage ved afslutning, pause, nedbrud eller strømsvigt.
- **Taler dit sprog.** Brugerfladen findes på 31 sprog.

## Sådan virker det

1. **Tilføj et tailnet.** Tailscales egen login-side åbner i din browser, præcis som med Tailscale-appen.
2. **Domænet findes automatisk.** Når du har logget ind, læser Tailnet Link tailnettets MagicDNS-navn (f.eks. `capybara-iguana.ts.net`) og dirigerer `*.capybara-iguana.ts.net` gennem det.
3. **Åbn dets maskiner.** Skriv et navn i din browser, eller vælg en maskine på listen for at åbne den, kopiere dens adresse eller videresende en port til den.

## Apps, der ignorerer proxyer

Browsere og de fleste værktøjer følger systemets proxyindstilling. Fjernskrivebord, databaseklienter og lignende apps gør ikke. Klik så på stikknappen ved en maskine, og vælg en port: en ledig lokal port vælges og beholdes, og du forbinder til `127.0.0.1:<port>`. På Windows får videresendelser til Fjernskrivebord deres egen knap, **Åbn Fjernskrivebord**.

![Dialogen efter videresendelse af Fjernskrivebord: en lokal adresse at kopiere og en knap, der åbner Fjernskrivebord](../images/forward.png)

## I en terminal

Kommandolinjeværktøjer læser ikke systemets proxyindstilling. Sæt `tl`, som installeres sammen med appen, foran en kommando, eller kør `tl` alene for at få en shell, hvor navnene i dine tailnets virker. Terminalknappen på fanen **Tailnets** åbner en.

```sh
tl curl http://wiki.capybara-iguana.ts.net/
tl ssh admin@build-pc.capybara-iguana.ts.net
tl ping build-pc.capybara-iguana.ts.net
```

curl, git, npm, pip og de fleste andre værktøjer virker på den måde, og det gør ssh, scp og sftp også. `tl ping` bruger Tailscales egen ping. Detaljerne står i [den engelske README](../../README.md#in-a-terminal-tl).

## Platforme og download

Tailnet Link kører på Windows (vindue og meddelelsesområde), macOS (menulinjen) og Linux (GNOME og KDE). Hent **`tailnet-link-windows-setup.exe`** til Windows, **`tailnet-link-macos-universal.dmg`** til Mac eller **`tailnet-link-linux-amd64.deb`** til Ubuntu og Debian (`sudo apt install ./tailnet-link-linux-amd64.deb`) fra [den nyeste udgivelse](https://github.com/Azazel-Labs/tailnet-link/releases/latest).

Appen er **ikke kodesigneret**. På Windows vælger du **Flere oplysninger → Kør alligevel** ved SmartScreen-advarslen. På macOS højreklikker du på appen og vælger **Åbn** første gang.

## Mere information

Alle detaljer, bl.a. hvordan proxyindstillingen håndteres, hvor filerne ligger, og hvad Windows-installationsprogrammet gør, står i [den engelske README](../../README.md). Forbedringer af oversættelsen er meget velkomne: se [docs/translations.md](../../docs/translations.md).

Copyright © 2026 Azazel Labs LLC. Udgivet under [MIT-0](../../LICENSE). Tailnet Link er ikke lavet af eller tilknyttet Tailscale Inc. Tailscale er et varemærke tilhørende Tailscale Inc.
