<div align="center">

# <img src="../../assets/icons/tailnet-link.png" alt="" height="32" align="absmiddle"> Tailnet Link

[![CI](https://github.com/Azazel-Labs/tailnet-link/actions/workflows/ci.yml/badge.svg)](https://github.com/Azazel-Labs/tailnet-link/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/Azazel-Labs/tailnet-link)](https://github.com/Azazel-Labs/tailnet-link/releases/latest)
[![Rust 1.95+](https://img.shields.io/badge/rust-1.95%2B-orange?logo=rust)](https://www.rust-lang.org)
[![License: MIT-0](https://img.shields.io/badge/license-MIT--0-blue)](../../LICENSE)
[![Discord](https://img.shields.io/badge/discord-join-5865F2?logo=discord&logoColor=white)](https://discord.gg/bdwPUNwJv7)
[![Platforms](https://img.shields.io/badge/platforms-Windows%20%7C%20macOS%20%7C%20Linux-lightgrey)](../../README.md#download)

[English](../../README.md)&nbsp;· [Afrikaans](README.af.md)&nbsp;· [Català](README.ca.md)&nbsp;· [Čeština](README.cs.md)&nbsp;· [Dansk](README.da.md)&nbsp;· [Deutsch](README.de.md)&nbsp;· [Ελληνικά](README.el.md)&nbsp;· Español&nbsp;(Latinoamérica)&nbsp;· [Español&nbsp;(España)](README.es-ES.md)&nbsp;· [Suomi](README.fi.md)&nbsp;· [Français](README.fr.md)&nbsp;· [Magyar](README.hu.md)&nbsp;· [Bahasa&nbsp;Indonesia](README.id.md)&nbsp;· [Italiano](README.it.md)&nbsp;· [日本語](README.ja.md)&nbsp;· [한국어](README.ko.md)&nbsp;· [Norsk&nbsp;bokmål](README.nb.md)&nbsp;· [Nederlands](README.nl.md)&nbsp;· [Polski](README.pl.md)&nbsp;· [Português&nbsp;(Brasil)](README.pt-BR.md)&nbsp;· [Português&nbsp;(Portugal)](README.pt-PT.md)&nbsp;· [Română](README.ro.md)&nbsp;· [Русский](README.ru.md)&nbsp;· [Српски](README.sr-Cyrl.md)&nbsp;· [Svenska](README.sv.md)&nbsp;· [ไทย](README.th.md)&nbsp;· [Türkçe](README.tr.md)&nbsp;· [Українська](README.uk.md)&nbsp;· [Tiếng&nbsp;Việt](README.vi.md)&nbsp;· [简体中文](README.zh-Hans.md)&nbsp;· [繁體中文](README.zh-Hant.md)

</div>

![Tailnet Link](../images/hero.svg)

**Quédate en tu propio tailnet. Accede a los equipos de todos los demás, al mismo tiempo.**

Tailscale solo te permite tener la sesión iniciada en un tailnet a la vez. Si tu laboratorio en casa, tu empresa y un cliente tienen cada uno el suyo, vives cambiando de cuenta, y todo lo que tenías conectado se corta. Tailnet Link termina con eso. Tu aplicación de Tailscale se queda exactamente como está y Tailnet Link agrega discretamente los demás tailnets a su lado, así que `https://wiki.comet-bebop.ts.net/` y `build-pc.capybara-iguana.ts.net` simplemente se abren.

**[Descarga la versión más reciente](https://github.com/Azazel-Labs/tailnet-link/releases/latest)** para Windows, macOS o Linux. Es gratuita y de código abierto.

![Tailnet Link](../images/tailnets.png)

*Las capturas de pantalla usan tailnets ficticios; todos los nombres y direcciones son inventados.*

## Por qué Tailnet Link

- **Olvídate de cambiar de cuenta.** Agrega todos los tailnets que necesites y úsalos al mismo tiempo. Tu propio tailnet nunca se desconecta.
- **Nada que configurar.** Inicia sesión y el dominio del tailnet se detecta solo. Abre sus equipos por nombre en cualquier navegador.
- **Encuentra los sitios web de tus equipos.** Los equipos que sirven una página HTTPS aparecen en una lista con el nombre y el ícono de la página, a un clic. Marca con una estrella los que usas y se convierten en mosaicos con una imagen de la página. Cada equipo se revisa como máximo una vez al día.
- **No interfiere con Tailscale.** Sin adaptador VPN, sin rutas, sin cambios de DNS. Cada tailnet adicional se ejecuta como un nodo independiente dentro de la aplicación, sin conflictos con la aplicación de Tailscale ni entre ellos.
- **Protegido de forma predeterminada.** Cada nodo adicional se une con los escudos activados: tú llegas a esos tailnets, pero nada en ellos puede llegar a tu computadora.
- **Solo su tráfico pasa por él.** Las direcciones de tus otros tailnets pasan por Tailnet Link; todo lo demás va directo, como siempre.
- **Funciona con apps que ignoran el proxy.** Escritorio remoto, SSH y los clientes de bases de datos obtienen con un clic un puerto local que lleva al equipo.
- **También funciona en la terminal.** Pon `tl` delante de curl, git, ssh o ping, o ejecuta `tl` solo para abrir un shell donde funcionan los nombres de tus tailnets.
- **Deja todo como estaba.** El proxy del sistema solo está activado mientras algo se enruta, y se restablece al salir, al pausar, si la aplicación falla o si se corta la luz.
- **Habla tu idioma.** La interfaz está traducida a 31 idiomas.

## Cómo funciona

1. **Agrega un tailnet.** La página de inicio de sesión de Tailscale se abre en tu navegador, igual que con la aplicación de Tailscale.
2. **Su dominio se detecta automáticamente.** Después de iniciar sesión, Tailnet Link lee el nombre MagicDNS del tailnet (por ejemplo, `capybara-iguana.ts.net`) y enruta `*.capybara-iguana.ts.net` a través de él.
3. **Abre sus equipos.** Escribe un nombre en el navegador, o elige un equipo de la lista para abrirlo, copiar su dirección o redirigirle un puerto.

## Apps que ignoran el proxy

Los navegadores y la mayoría de las herramientas siguen el proxy del sistema. Escritorio remoto, los clientes de bases de datos y apps similares, no. Para ellas, haz clic en el botón del enchufe junto a un equipo y elige un puerto: se asigna y se conserva un puerto local libre, y te conectas a `127.0.0.1:<puerto>`. En Windows, las redirecciones de Escritorio remoto tienen su propio botón **Abrir Escritorio remoto**.

![Tailnet Link](../images/forward.png)

## En una terminal

Las herramientas de línea de comandos no leen el proxy del sistema. Pon `tl`, que se instala con la aplicación, delante de un comando, o ejecuta `tl` solo para abrir un shell donde funcionan los nombres de tus tailnets. El botón de terminal de la pestaña **Tailnets** abre uno.

```sh
tl curl http://wiki.capybara-iguana.ts.net/
tl ssh admin@build-pc.capybara-iguana.ts.net
tl ping build-pc.capybara-iguana.ts.net
```

curl, git, npm, pip y la mayoría de las demás herramientas funcionan así, y también ssh, scp y sftp. `tl ping` usa el ping propio de Tailscale. Los detalles están en el [README en inglés](../../README.md#in-a-terminal-tl).

## Plataformas y descarga

Tailnet Link funciona en Windows, macOS (en la barra de menús) y Linux (GNOME con la extensión AppIndicator, o KDE). En Windows, ejecuta **`tailnet-link-windows-setup.exe`**; en Mac, abre **`tailnet-link-macos-universal.dmg`** (Apple Silicon e Intel); en Ubuntu o Debian, ejecuta `sudo apt install ./tailnet-link-linux-amd64.deb`. También hay versiones sin instalador, y `SHA256SUMS.txt` incluye las sumas de verificación.

**Sin firma de código.** En Windows, ante la advertencia de SmartScreen, elige **Más información → Ejecutar de todas formas**. En macOS, haz clic derecho en la aplicación y elige **Abrir** la primera vez.

## Más información

Todos los detalles (funcionamiento interno, proxy del sistema, instalador de Windows, archivos, cómo contribuir) están en el [README en inglés](../../README.md). Para mejorar una traducción, consulta [docs/translations.md](../../docs/translations.md).

Copyright © 2026 Azazel Labs LLC. Publicado bajo [MIT-0](../../LICENSE). Tailnet Link no está hecho por Tailscale Inc. ni afiliado a ella. Tailscale es una marca comercial de Tailscale Inc.
