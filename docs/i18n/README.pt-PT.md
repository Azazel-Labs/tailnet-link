<div align="center">

# <img src="../../assets/icons/tailnet-link.png" alt="" height="32" align="absmiddle"> Tailnet Link

[![CI](https://github.com/Azazel-Labs/tailnet-link/actions/workflows/ci.yml/badge.svg)](https://github.com/Azazel-Labs/tailnet-link/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/Azazel-Labs/tailnet-link)](https://github.com/Azazel-Labs/tailnet-link/releases/latest)
[![Rust 1.95+](https://img.shields.io/badge/rust-1.95%2B-orange?logo=rust)](https://www.rust-lang.org)
[![License: MIT-0](https://img.shields.io/badge/license-MIT--0-blue)](../../LICENSE)
[![Discord](https://img.shields.io/badge/discord-join-5865F2?logo=discord&logoColor=white)](https://discord.gg/bdwPUNwJv7)
[![Platforms](https://img.shields.io/badge/platforms-Windows%20%7C%20macOS%20%7C%20Linux-lightgrey)](../../README.md#download)

[English](../../README.md)&nbsp;· [Afrikaans](README.af.md)&nbsp;· [Català](README.ca.md)&nbsp;· [Čeština](README.cs.md)&nbsp;· [Dansk](README.da.md)&nbsp;· [Deutsch](README.de.md)&nbsp;· [Ελληνικά](README.el.md)&nbsp;· [Español&nbsp;(Latinoamérica)](README.es-419.md)&nbsp;· [Español&nbsp;(España)](README.es-ES.md)&nbsp;· [Suomi](README.fi.md)&nbsp;· [Français](README.fr.md)&nbsp;· [Magyar](README.hu.md)&nbsp;· [Bahasa&nbsp;Indonesia](README.id.md)&nbsp;· [Italiano](README.it.md)&nbsp;· [日本語](README.ja.md)&nbsp;· [한국어](README.ko.md)&nbsp;· [Norsk&nbsp;bokmål](README.nb.md)&nbsp;· [Nederlands](README.nl.md)&nbsp;· [Polski](README.pl.md)&nbsp;· [Português&nbsp;(Brasil)](README.pt-BR.md)&nbsp;· Português&nbsp;(Portugal)&nbsp;· [Română](README.ro.md)&nbsp;· [Русский](README.ru.md)&nbsp;· [Српски](README.sr-Cyrl.md)&nbsp;· [Svenska](README.sv.md)&nbsp;· [ไทย](README.th.md)&nbsp;· [Türkçe](README.tr.md)&nbsp;· [Українська](README.uk.md)&nbsp;· [Tiếng&nbsp;Việt](README.vi.md)&nbsp;· [简体中文](README.zh-Hans.md)&nbsp;· [繁體中文](README.zh-Hant.md)

</div>

![Tailnet Link](../images/hero.svg)

**Mantenha-se na sua tailnet. Aceda a máquinas em todas as outras, ao mesmo tempo.**

O Tailscale só permite ter sessão iniciada numa tailnet de cada vez. Se o seu laboratório doméstico, a sua empresa e um cliente têm cada um a sua, está sempre a trocar de conta, e tudo aquilo a que estava ligado cai. O Tailnet Link acaba com isso. A sua aplicação Tailscale fica exatamente onde está, e o Tailnet Link junta discretamente as outras tailnets ao lado dela: `https://wiki.comet-bebop.ts.net/` e `build-pc.capybara-iguana.ts.net` abrem simplesmente.

**[Transfira a versão mais recente](https://github.com/Azazel-Labs/tailnet-link/releases/latest)** para Windows, macOS ou Linux. É gratuito e de código aberto.

![Tailnet Link](../images/tailnets.png)

*As capturas de ecrã usam tailnets fictícias; todos os nomes e endereços nelas são inventados.*

## Porquê o Tailnet Link

- **Acabou a troca de contas.** Adicione as tailnets de que precisar e use-as todas ao mesmo tempo. A sua própria tailnet nunca perde a ligação.
- **Nada para configurar.** Inicie sessão e o domínio da tailnet é encontrado por si. Abra as respetivas máquinas pelo nome em qualquer browser.
- **Encontra os sites nas suas máquinas.** As máquinas que servem uma página HTTPS aparecem numa lista com o nome e o ícone da página, à distância de um clique. Marque com uma estrela as que utiliza e passam a mosaicos com uma imagem da página. Cada máquina é verificada, no máximo, uma vez por dia.
- **Não entra em conflito com o Tailscale.** Sem adaptador VPN, sem rotas, sem alterações de DNS. Cada tailnet adicional funciona como um nó separado dentro da aplicação, sem colidir com a aplicação Tailscale nem entre si.
- **Protegido por predefinição.** Cada nó adicional entra com os escudos levantados: pode aceder a essas tailnets, mas nada nelas consegue chegar ao seu computador.
- **Só o tráfego delas passa por ele.** Os endereços das suas outras tailnets passam pelo Tailnet Link. Tudo o resto segue diretamente, como antes.
- **Funciona com aplicações que ignoram proxies.** O Ambiente de Trabalho Remoto, o SSH e os clientes de bases de dados recebem, com um clique, uma porta local que leva à máquina.
- **Também funciona no terminal.** Coloque `tl` antes de curl, git, ssh ou ping, ou execute `tl` sozinho para abrir uma shell em que os nomes das suas tailnets funcionam.
- **Arruma a casa ao sair.** A definição de proxy do sistema só fica ativa enquanto algo está a ser encaminhado, e é reposta ao sair, ao suspender, numa falha ou num corte de energia.
- **Fala a sua língua.** A interface está traduzida em 31 línguas.

## Como funciona

1. **Adicione uma tailnet.** A própria página de início de sessão do Tailscale abre no seu browser, tal como na aplicação Tailscale.
2. **O domínio é detetado automaticamente.** Depois de iniciar sessão, o Tailnet Link lê o nome MagicDNS da tailnet (por exemplo `capybara-iguana.ts.net`) e encaminha `*.capybara-iguana.ts.net` através dela.
3. **Abra as respetivas máquinas.** Escreva um nome no browser, ou escolha uma máquina na lista para a abrir, copiar o endereço ou reencaminhar-lhe uma porta.

## Aplicações que ignoram proxies

Os browsers e a maioria das ferramentas seguem a definição de proxy do sistema. O Ambiente de Trabalho Remoto, os clientes de bases de dados e aplicações semelhantes, não. Para essas, clique no botão de ficha ao lado de uma máquina e escolha uma porta: é escolhida e mantida uma porta local livre, e liga-se a `127.0.0.1:<port>`. No Windows, os reencaminhamentos do Ambiente de Trabalho Remoto têm um botão próprio **Abrir Ambiente de Trabalho Remoto**.

![Tailnet Link](../images/forward.png)

## Num terminal

As ferramentas de linha de comandos não leem a definição de proxy do sistema. Coloque `tl`, instalado com a aplicação, antes de um comando, ou execute `tl` sozinho para abrir uma shell em que os nomes das suas tailnets funcionam. O botão do terminal no separador **Tailnets** abre uma.

```sh
tl curl http://wiki.capybara-iguana.ts.net/
tl ssh admin@build-pc.capybara-iguana.ts.net
tl ping build-pc.capybara-iguana.ts.net
```

O curl, o git, o npm, o pip e a maioria das outras ferramentas funcionam assim, tal como o ssh, o scp e o sftp. O `tl ping` usa o ping do próprio Tailscale. Os detalhes estão no [README em inglês](../../README.md#in-a-terminal-tl).

## Plataformas e transferência

O Tailnet Link funciona em Windows, macOS (na barra de menus) e Linux (GNOME com a extensão AppIndicator, ou KDE). Em Windows, execute **`tailnet-link-windows-setup.exe`**; no Mac, abra **`tailnet-link-macos-universal.dmg`** (Apple Silicon e Intel); em Ubuntu ou Debian, execute `sudo apt install ./tailnet-link-linux-amd64.deb`. Também existem versões sem instalador, e o `SHA256SUMS.txt` lista as somas de verificação.

**Sem assinatura de código.** No Windows, no aviso do SmartScreen, escolha **Mais informações → Executar mesmo assim**. No macOS, clique com o botão direito do rato na aplicação e escolha **Abrir** da primeira vez.

## Saiba mais

Os detalhes (funcionamento interno, proxy do sistema, instalador para Windows, ficheiros, contribuições) estão no [README em inglês](../../README.md). Para melhorar uma tradução, consulte [docs/translations.md](../../docs/translations.md).

Copyright © 2026 Azazel Labs LLC. Publicado sob [MIT-0](../../LICENSE). O Tailnet Link não é desenvolvido pela Tailscale Inc. nem afiliado a ela. Tailscale é uma marca comercial da Tailscale Inc.
