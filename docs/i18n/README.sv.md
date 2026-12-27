<div align="center">

# <img src="../../assets/icons/tailnet-link.png" alt="" height="32" align="absmiddle"> Tailnet Link

[![CI](https://github.com/Azazel-Labs/tailnet-link/actions/workflows/ci.yml/badge.svg)](https://github.com/Azazel-Labs/tailnet-link/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/Azazel-Labs/tailnet-link)](https://github.com/Azazel-Labs/tailnet-link/releases/latest)
[![Rust 1.95+](https://img.shields.io/badge/rust-1.95%2B-orange?logo=rust)](https://www.rust-lang.org)
[![License: MIT-0](https://img.shields.io/badge/license-MIT--0-blue)](../../LICENSE)
[![Discord](https://img.shields.io/badge/discord-join-5865F2?logo=discord&logoColor=white)](https://discord.gg/bdwPUNwJv7)
[![Platforms](https://img.shields.io/badge/platforms-Windows%20%7C%20macOS%20%7C%20Linux-lightgrey)](../../README.md#download)

[English](../../README.md)&nbsp;· [Afrikaans](README.af.md)&nbsp;· [Català](README.ca.md)&nbsp;· [Čeština](README.cs.md)&nbsp;· [Dansk](README.da.md)&nbsp;· [Deutsch](README.de.md)&nbsp;· [Ελληνικά](README.el.md)&nbsp;· [Español&nbsp;(Latinoamérica)](README.es-419.md)&nbsp;· [Español&nbsp;(España)](README.es-ES.md)&nbsp;· [Suomi](README.fi.md)&nbsp;· [Français](README.fr.md)&nbsp;· [Magyar](README.hu.md)&nbsp;· [Bahasa&nbsp;Indonesia](README.id.md)&nbsp;· [Italiano](README.it.md)&nbsp;· [日本語](README.ja.md)&nbsp;· [한국어](README.ko.md)&nbsp;· [Norsk&nbsp;bokmål](README.nb.md)&nbsp;· [Nederlands](README.nl.md)&nbsp;· [Polski](README.pl.md)&nbsp;· [Português&nbsp;(Brasil)](README.pt-BR.md)&nbsp;· [Português&nbsp;(Portugal)](README.pt-PT.md)&nbsp;· [Română](README.ro.md)&nbsp;· [Русский](README.ru.md)&nbsp;· [Српски](README.sr-Cyrl.md)&nbsp;· Svenska&nbsp;· [ไทย](README.th.md)&nbsp;· [Türkçe](README.tr.md)&nbsp;· [Українська](README.uk.md)&nbsp;· [Tiếng&nbsp;Việt](README.vi.md)&nbsp;· [简体中文](README.zh-Hans.md)&nbsp;· [繁體中文](README.zh-Hant.md)

</div>

![Tailnet Link](../images/hero.svg)

**Stanna i ditt eget tailnet. Nå datorer i alla andra, samtidigt.**

Med Tailscale kan du bara vara inloggad i ett tailnet åt gången. Har ditt hemlabb, ditt företag och en kund var sitt, får du byta konto hela tiden, och det du var ansluten till kopplas ner. Tailnet Link gör slut på det. Tailscale-appen stannar precis där den är, och Tailnet Link lägger diskret till de andra tailneten bredvid, så att både `https://wiki.comet-bebop.ts.net/` och `build-pc.capybara-iguana.ts.net` bara öppnas.

**[Hämta den senaste utgåvan](https://github.com/Azazel-Labs/tailnet-link/releases/latest)** för Windows, macOS eller Linux. Gratis och öppen källkod.

![Fliken Tailnet med två tailnet som dirigerar och deras datorer i listan](../images/tailnets.png)

*Skärmbilderna visar påhittade tailnet; alla namn och adresser i dem är uppdiktade.*

## Varför Tailnet Link

- **Inga fler kontobyten.** Lägg till så många tailnet du behöver och använd alla på en gång. Ditt eget tailnet kopplas aldrig ner.
- **Inget att konfigurera.** Logga in, så hittas tailnetets domän åt dig. Öppna dess datorer med namn i valfri webbläsare.
- **Hittar webbplatserna på dina datorer.** Datorer som serverar en HTTPS-sida visas i en lista med sidans namn och ikon, bara ett klick bort. Stjärnmarkera dem du använder så blir de rutor med en bild av sidan. Varje dator kontrolleras högst en gång om dagen.
- **Krockar inte med Tailscale.** Ingen VPN-adapter, inga rutter, inga DNS-ändringar. Varje extra tailnet körs som en separat nod inuti appen.
- **Låst som standard.** Varje extra nod ansluter med sköldarna uppe: du når de tailneten, men inget i dem når din dator.
- **Bara deras trafik går igenom.** Adresser i dina andra tailnet går via Tailnet Link. Allt annat går direkt, precis som förut.
- **Fungerar med appar som ignorerar proxyn.** Fjärrskrivbord, SSH och databasklienter får med ett klick en lokal port som leder till datorn.
- **Fungerar även i terminalen.** Sätt `tl` framför curl, git, ssh eller ping, eller kör bara `tl` för ett skal där namnen i dina tailnet fungerar.
- **Städar efter sig.** Systemets proxyinställning är bara på medan något dirigeras, och återställs vid avslut, paus, krasch eller strömavbrott.
- **Talar ditt språk.** Gränssnittet finns på 31 språk.

## Så fungerar det

1. **Lägg till ett tailnet.** Tailscales egen inloggningssida öppnas i webbläsaren, precis som med Tailscale-appen.
2. **Domänen hämtas automatiskt.** När du har loggat in läser Tailnet Link tailnetets MagicDNS-namn (till exempel `capybara-iguana.ts.net`) och dirigerar `*.capybara-iguana.ts.net` via det.
3. **Öppna dess datorer.** Skriv ett namn i webbläsaren, eller välj en dator i listan för att öppna den, kopiera dess adress eller vidarebefordra en port till den.

## Appar som ignorerar proxyn

Webbläsare och de flesta verktyg följer systemets proxyinställning. Fjärrskrivbord, databasklienter och liknande appar gör det inte. Klicka då på kontaktknappen vid en dator och välj en port: en ledig lokal port väljs och behålls, och du ansluter till `127.0.0.1:<port>`. På Windows får vidarebefordringar för Fjärrskrivbord en egen knapp, **Öppna Fjärrskrivbord**.

![Dialogen efter vidarebefordring av Fjärrskrivbord: en lokal adress att kopiera och en knapp som öppnar Fjärrskrivbord](../images/forward.png)

## I en terminal

Kommandoradsverktyg läser inte systemets proxyinställning. Sätt `tl`, som installeras med appen, framför ett kommando, eller kör bara `tl` för ett skal där namnen i dina tailnet fungerar. Terminalknappen på fliken **Tailnet** öppnar ett sådant skal.

```sh
tl curl http://wiki.capybara-iguana.ts.net/
tl ssh admin@build-pc.capybara-iguana.ts.net
tl ping build-pc.capybara-iguana.ts.net
```

curl, git, npm, pip och de flesta andra verktyg fungerar så, och det gör även ssh, scp och sftp. `tl ping` använder Tailscales egen ping. Detaljerna finns i [den engelska README-filen](../../README.md#in-a-terminal-tl).

## Plattformar och nedladdning

Tailnet Link körs på Windows (fönster och meddelandefält), macOS (menyraden) och Linux (GNOME och KDE). Hämta **`tailnet-link-windows-setup.exe`** för Windows, **`tailnet-link-macos-universal.dmg`** för Mac eller **`tailnet-link-linux-amd64.deb`** för Ubuntu och Debian (`sudo apt install ./tailnet-link-linux-amd64.deb`) från [den senaste utgåvan](https://github.com/Azazel-Labs/tailnet-link/releases/latest).

Apparna är **inte kodsignerade**. På Windows väljer du **Mer information → Kör ändå** vid SmartScreen-varningen. På macOS högerklickar du på appen och väljer **Öppna** första gången.

## Mer information

Alla detaljer, som proxyinställningens beteende, filplatser och vad Windows-installationsprogrammet gör, finns i [den engelska README-filen](../../README.md). Förbättringar av översättningen är välkomna: se [docs/translations.md](../../docs/translations.md).

Copyright © 2026 Azazel Labs LLC. Släppt under [MIT-0](../../LICENSE). Tailnet Link är inte gjort av eller knutet till Tailscale Inc. Tailscale är ett varumärke som tillhör Tailscale Inc.
