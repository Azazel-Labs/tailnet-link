<div align="center">

# <img src="../../assets/icons/tailnet-link.png" alt="" height="32" align="absmiddle"> Tailnet Link

[![CI](https://github.com/Azazel-Labs/tailnet-link/actions/workflows/ci.yml/badge.svg)](https://github.com/Azazel-Labs/tailnet-link/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/Azazel-Labs/tailnet-link)](https://github.com/Azazel-Labs/tailnet-link/releases/latest)
[![Rust 1.95+](https://img.shields.io/badge/rust-1.95%2B-orange?logo=rust)](https://www.rust-lang.org)
[![License: MIT-0](https://img.shields.io/badge/license-MIT--0-blue)](../../LICENSE)
[![Discord](https://img.shields.io/badge/discord-join-5865F2?logo=discord&logoColor=white)](https://discord.gg/bdwPUNwJv7)
[![Platforms](https://img.shields.io/badge/platforms-Windows%20%7C%20macOS%20%7C%20Linux-lightgrey)](../../README.md#download)

[English](../../README.md)&nbsp;· [Afrikaans](README.af.md)&nbsp;· [Català](README.ca.md)&nbsp;· [Čeština](README.cs.md)&nbsp;· [Dansk](README.da.md)&nbsp;· [Deutsch](README.de.md)&nbsp;· [Ελληνικά](README.el.md)&nbsp;· [Español&nbsp;(Latinoamérica)](README.es-419.md)&nbsp;· [Español&nbsp;(España)](README.es-ES.md)&nbsp;· [Suomi](README.fi.md)&nbsp;· [Français](README.fr.md)&nbsp;· [Magyar](README.hu.md)&nbsp;· [Bahasa&nbsp;Indonesia](README.id.md)&nbsp;· [Italiano](README.it.md)&nbsp;· [日本語](README.ja.md)&nbsp;· [한국어](README.ko.md)&nbsp;· [Norsk&nbsp;bokmål](README.nb.md)&nbsp;· [Nederlands](README.nl.md)&nbsp;· [Polski](README.pl.md)&nbsp;· Português&nbsp;(Brasil)&nbsp;· [Português&nbsp;(Portugal)](README.pt-PT.md)&nbsp;· [Română](README.ro.md)&nbsp;· [Русский](README.ru.md)&nbsp;· [Српски](README.sr-Cyrl.md)&nbsp;· [Svenska](README.sv.md)&nbsp;· [ไทย](README.th.md)&nbsp;· [Türkçe](README.tr.md)&nbsp;· [Українська](README.uk.md)&nbsp;· [Tiếng&nbsp;Việt](README.vi.md)&nbsp;· [简体中文](README.zh-Hans.md)&nbsp;· [繁體中文](README.zh-Hant.md)

</div>

![Tailnet Link](../images/hero.svg)

**Fique na sua tailnet. Acesse máquinas em todas as outras, ao mesmo tempo.**

O Tailscale só deixa você ficar conectado a uma tailnet por vez. Se o seu home lab, a sua empresa e um cliente têm cada um a sua, você vive trocando de conta, e tudo o que estava conectado cai. O Tailnet Link acaba com isso. Seu aplicativo do Tailscale continua exatamente onde está, e o Tailnet Link adiciona discretamente as outras tailnets ao lado dele: `https://wiki.comet-bebop.ts.net/` e `build-pc.capybara-iguana.ts.net` simplesmente abrem.

**[Baixe a versão mais recente](https://github.com/Azazel-Labs/tailnet-link/releases/latest)** para Windows, macOS ou Linux. É gratuito e de código aberto.

![Tailnet Link](../images/tailnets.png)

*As capturas de tela usam tailnets fictícias; todos os nomes e endereços nelas são inventados.*

## Por que o Tailnet Link

- **Chega de trocar de conta.** Adicione quantas tailnets precisar e use todas ao mesmo tempo. Sua própria tailnet nunca desconecta.
- **Nada para configurar.** Faça login e o domínio da tailnet é encontrado para você. Abra as máquinas dela pelo nome em qualquer navegador.
- **Encontra os sites nas suas máquinas.** Máquinas que servem uma página HTTPS aparecem em uma lista com o nome e o ícone da página, a um clique. Marque com estrela as que você usa e elas viram blocos com uma imagem da página. Cada máquina é verificada no máximo uma vez por dia.
- **Não briga com o Tailscale.** Sem adaptador de VPN, sem rotas, sem mudanças de DNS. Cada tailnet extra roda como um nó separado dentro do aplicativo, sem conflito com o aplicativo do Tailscale nem entre si.
- **Protegido por padrão.** Cada nó extra entra com os escudos levantados: você acessa essas tailnets, e nada nelas consegue acessar o seu computador.
- **Só o tráfego delas passa por ele.** Endereços das suas outras tailnets passam pelo Tailnet Link. Todo o resto vai direto, exatamente como antes.
- **Funciona com aplicativos que ignoram proxies.** Área de Trabalho Remota, SSH e clientes de banco de dados ganham, com um clique, uma porta local que leva à máquina.
- **Funciona no terminal também.** Coloque `tl` antes de curl, git, ssh ou ping, ou rode `tl` sozinho para abrir um shell em que os nomes das suas tailnets funcionam.
- **Arruma tudo ao sair.** A configuração de proxy do sistema só fica ativa enquanto algo está roteando, e é restaurada ao sair, pausar, travar ou faltar energia.
- **Fala o seu idioma.** A interface está traduzida para 31 idiomas.

## Como funciona

1. **Adicione uma tailnet.** A própria página de login do Tailscale abre no seu navegador, como no aplicativo do Tailscale.
2. **O domínio é detectado automaticamente.** Depois do login, o Tailnet Link lê o nome MagicDNS da tailnet (por exemplo `capybara-iguana.ts.net`) e roteia `*.capybara-iguana.ts.net` por ela.
3. **Abra as máquinas dela.** Digite um nome no navegador ou escolha uma máquina na lista para abri-la, copiar o endereço ou encaminhar uma porta para ela.

## Aplicativos que ignoram proxies

Navegadores e a maioria das ferramentas seguem a configuração de proxy do sistema. A Área de Trabalho Remota, os clientes de banco de dados e aplicativos parecidos, não. Para esses, clique no botão de plugue ao lado de uma máquina e escolha uma porta: uma porta local livre é escolhida e mantida, e você se conecta a `127.0.0.1:<port>`. No Windows, os encaminhamentos da Área de Trabalho Remota ganham um botão próprio **Abrir Área de Trabalho Remota**.

![Tailnet Link](../images/forward.png)

## Em um terminal

Ferramentas de linha de comando não leem a configuração de proxy do sistema. Coloque `tl`, instalado junto com o aplicativo, antes de um comando, ou rode `tl` sozinho para abrir um shell em que os nomes das suas tailnets funcionam. O botão de terminal na aba **Tailnets** abre um.

```sh
tl curl http://wiki.capybara-iguana.ts.net/
tl ssh admin@build-pc.capybara-iguana.ts.net
tl ping build-pc.capybara-iguana.ts.net
```

curl, git, npm, pip e a maioria das outras ferramentas funcionam assim, e ssh, scp e sftp também. `tl ping` usa o ping do próprio Tailscale. Os detalhes estão no [README em inglês](../../README.md#in-a-terminal-tl).

## Plataformas e download

O Tailnet Link funciona no Windows, no macOS (na barra de menus) e no Linux (GNOME com a extensão AppIndicator, ou KDE). No Windows, execute **`tailnet-link-windows-setup.exe`**; no Mac, abra **`tailnet-link-macos-universal.dmg`** (Apple Silicon e Intel); no Ubuntu ou Debian, execute `sudo apt install ./tailnet-link-linux-amd64.deb`. Também há versões sem instalador, e o `SHA256SUMS.txt` lista as somas de verificação.

**Sem assinatura de código.** No Windows, no aviso do SmartScreen, escolha **Mais informações → Executar assim mesmo**. No macOS, clique com o botão direito no aplicativo e escolha **Abrir** na primeira vez.

## Saiba mais

Os detalhes (funcionamento interno, proxy do sistema, instalador do Windows, arquivos, contribuições) estão no [README em inglês](../../README.md). Para melhorar uma tradução, consulte [docs/translations.md](../../docs/translations.md).

Copyright © 2026 Azazel Labs LLC. Publicado sob [MIT-0](../../LICENSE). O Tailnet Link não é desenvolvido pela Tailscale Inc. nem afiliado a ela. Tailscale é uma marca comercial da Tailscale Inc.
