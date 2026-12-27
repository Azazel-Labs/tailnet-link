<div align="center">

# <img src="../../assets/icons/tailnet-link.png" alt="" height="32" align="absmiddle"> Tailnet Link

[![CI](https://github.com/Azazel-Labs/tailnet-link/actions/workflows/ci.yml/badge.svg)](https://github.com/Azazel-Labs/tailnet-link/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/Azazel-Labs/tailnet-link)](https://github.com/Azazel-Labs/tailnet-link/releases/latest)
[![Rust 1.95+](https://img.shields.io/badge/rust-1.95%2B-orange?logo=rust)](https://www.rust-lang.org)
[![License: MIT-0](https://img.shields.io/badge/license-MIT--0-blue)](../../LICENSE)
[![Discord](https://img.shields.io/badge/discord-join-5865F2?logo=discord&logoColor=white)](https://discord.gg/bdwPUNwJv7)
[![Platforms](https://img.shields.io/badge/platforms-Windows%20%7C%20macOS%20%7C%20Linux-lightgrey)](../../README.md#download)

[English](../../README.md)&nbsp;· [Afrikaans](README.af.md)&nbsp;· [Català](README.ca.md)&nbsp;· [Čeština](README.cs.md)&nbsp;· [Dansk](README.da.md)&nbsp;· [Deutsch](README.de.md)&nbsp;· [Ελληνικά](README.el.md)&nbsp;· [Español&nbsp;(Latinoamérica)](README.es-419.md)&nbsp;· [Español&nbsp;(España)](README.es-ES.md)&nbsp;· [Suomi](README.fi.md)&nbsp;· [Français](README.fr.md)&nbsp;· [Magyar](README.hu.md)&nbsp;· [Bahasa&nbsp;Indonesia](README.id.md)&nbsp;· Italiano&nbsp;· [日本語](README.ja.md)&nbsp;· [한국어](README.ko.md)&nbsp;· [Norsk&nbsp;bokmål](README.nb.md)&nbsp;· [Nederlands](README.nl.md)&nbsp;· [Polski](README.pl.md)&nbsp;· [Português&nbsp;(Brasil)](README.pt-BR.md)&nbsp;· [Português&nbsp;(Portugal)](README.pt-PT.md)&nbsp;· [Română](README.ro.md)&nbsp;· [Русский](README.ru.md)&nbsp;· [Српски](README.sr-Cyrl.md)&nbsp;· [Svenska](README.sv.md)&nbsp;· [ไทย](README.th.md)&nbsp;· [Türkçe](README.tr.md)&nbsp;· [Українська](README.uk.md)&nbsp;· [Tiếng&nbsp;Việt](README.vi.md)&nbsp;· [简体中文](README.zh-Hans.md)&nbsp;· [繁體中文](README.zh-Hant.md)

</div>

![Tailnet Link](../images/hero.svg)

**Resta sul tuo tailnet. Raggiungi i dispositivi di tutti gli altri, contemporaneamente.**

Con Tailscale puoi essere connesso a un solo tailnet alla volta. Se il tuo home lab, la tua azienda e un cliente hanno ciascuno il proprio, continui a cambiare account e tutto ciò a cui eri connesso cade. Tailnet Link mette fine a tutto questo. L'app Tailscale resta esattamente dov'è e Tailnet Link aggiunge discretamente gli altri tailnet al suo fianco: `https://wiki.comet-bebop.ts.net/` e `build-pc.capybara-iguana.ts.net` si aprono e basta.

**[Scarica l'ultima versione](https://github.com/Azazel-Labs/tailnet-link/releases/latest)** per Windows, macOS o Linux. È gratuita e open source.

![Tailnet Link](../images/tailnets.png)

*Gli screenshot usano tailnet di fantasia; tutti i nomi e gli indirizzi sono inventati.*

## Perché Tailnet Link

- **Basta cambiare account.** Aggiungi tutti i tailnet che ti servono e usali tutti insieme. Il tuo tailnet non si disconnette mai.
- **Niente da configurare.** Accedi e il dominio del tailnet viene trovato per te. Apri i suoi dispositivi per nome in qualsiasi browser.
- **Trova i siti web sui tuoi dispositivi.** I dispositivi che servono una pagina HTTPS compaiono in un elenco con il nome e l'icona della pagina, a portata di clic. Aggiungi una stella a quelli che usi e diventano riquadri con un'immagine della pagina. Ogni dispositivo viene controllato al massimo una volta al giorno.
- **Non entra in conflitto con Tailscale.** Nessun adattatore VPN, nessuna route, nessuna modifica al DNS. Ogni tailnet aggiuntivo gira come nodo separato all'interno dell'app, senza conflitti con l'app Tailscale né tra loro.
- **Protetto per impostazione predefinita.** Ogni nodo aggiuntivo entra con gli scudi alzati: tu raggiungi quei tailnet, ma nulla al loro interno può raggiungere il tuo computer.
- **Ci passa solo il loro traffico.** Gli indirizzi degli altri tailnet passano da Tailnet Link; tutto il resto va diretto, esattamente come prima.
- **Funziona con le app che ignorano il proxy.** Desktop remoto, SSH e i client di database ricevono con un clic una porta locale che conduce al dispositivo.
- **Funziona anche nel terminale.** Metti `tl` davanti a curl, git, ssh o ping, oppure avvia `tl` da solo per una shell in cui funzionano i nomi dei tuoi tailnet.
- **Rimette tutto a posto.** Il proxy di sistema è attivo solo mentre qualcosa viene instradato e viene ripristinato all'uscita, in pausa, in caso di crash o di blackout.
- **Parla la tua lingua.** L'interfaccia è tradotta in 31 lingue.

## Come funziona

1. **Aggiungi un tailnet.** La pagina di accesso di Tailscale si apre nel browser, proprio come con l'app Tailscale.
2. **Il dominio viene rilevato automaticamente.** Dopo l'accesso, Tailnet Link legge il nome MagicDNS del tailnet (ad esempio `capybara-iguana.ts.net`) e instrada `*.capybara-iguana.ts.net` attraverso di esso.
3. **Apri i suoi dispositivi.** Digita un nome nel browser, oppure scegli un dispositivo dall'elenco per aprirlo, copiarne l'indirizzo o inoltrargli una porta.

## App che ignorano il proxy

I browser e la maggior parte degli strumenti seguono il proxy di sistema. Desktop remoto, i client di database e app simili no. Per queste, fai clic sul pulsante a forma di spina accanto a un dispositivo e scegli una porta: viene assegnata e mantenuta una porta locale libera, e ti connetti a `127.0.0.1:<porta>`. Su Windows, gli inoltri di Desktop remoto hanno il loro pulsante **Apri Desktop remoto**.

![Tailnet Link](../images/forward.png)

## In un terminale

Gli strumenti da riga di comando non leggono il proxy di sistema. Metti `tl`, installato insieme all'app, davanti a un comando, oppure avvia `tl` da solo per una shell in cui funzionano i nomi dei tuoi tailnet. Il pulsante del terminale nella scheda **Tailnet** ne apre una.

```sh
tl curl http://wiki.capybara-iguana.ts.net/
tl ssh admin@build-pc.capybara-iguana.ts.net
tl ping build-pc.capybara-iguana.ts.net
```

curl, git, npm, pip e la maggior parte degli altri strumenti funzionano così, come anche ssh, scp e sftp. `tl ping` usa il ping di Tailscale stesso. I dettagli sono nel [README in inglese](../../README.md#in-a-terminal-tl).

## Piattaforme e download

Tailnet Link funziona su Windows, macOS (nella barra dei menu) e Linux (GNOME con l'estensione AppIndicator, oppure KDE). Su Windows avvia **`tailnet-link-windows-setup.exe`**; su Mac apri **`tailnet-link-macos-universal.dmg`** (Apple Silicon e Intel); su Ubuntu o Debian esegui `sudo apt install ./tailnet-link-linux-amd64.deb`. Sono disponibili anche versioni senza programma di installazione, e `SHA256SUMS.txt` elenca i checksum.

**Senza firma del codice.** Su Windows, all'avviso di SmartScreen scegli **Ulteriori informazioni → Esegui comunque**. Su macOS, la prima volta fai clic destro sull'app e scegli **Apri**.

## Per saperne di più

Tutti i dettagli (funzionamento interno, proxy di sistema, programma di installazione per Windows, file, come contribuire) sono nel [README in inglese](../../README.md). Per migliorare una traduzione, consulta [docs/translations.md](../../docs/translations.md).

Copyright © 2026 Azazel Labs LLC. Rilasciato con licenza [MIT-0](../../LICENSE). Tailnet Link non è realizzato da Tailscale Inc. né affiliato a essa. Tailscale è un marchio di Tailscale Inc.
