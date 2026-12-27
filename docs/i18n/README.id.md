<div align="center">

# <img src="../../assets/icons/tailnet-link.png" alt="" height="32" align="absmiddle"> Tailnet Link

[![CI](https://github.com/Azazel-Labs/tailnet-link/actions/workflows/ci.yml/badge.svg)](https://github.com/Azazel-Labs/tailnet-link/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/Azazel-Labs/tailnet-link)](https://github.com/Azazel-Labs/tailnet-link/releases/latest)
[![Rust 1.95+](https://img.shields.io/badge/rust-1.95%2B-orange?logo=rust)](https://www.rust-lang.org)
[![License: MIT-0](https://img.shields.io/badge/license-MIT--0-blue)](../../LICENSE)
[![Discord](https://img.shields.io/badge/discord-join-5865F2?logo=discord&logoColor=white)](https://discord.gg/bdwPUNwJv7)
[![Platforms](https://img.shields.io/badge/platforms-Windows%20%7C%20macOS%20%7C%20Linux-lightgrey)](../../README.md#download)

[English](../../README.md)&nbsp;· [Afrikaans](README.af.md)&nbsp;· [Català](README.ca.md)&nbsp;· [Čeština](README.cs.md)&nbsp;· [Dansk](README.da.md)&nbsp;· [Deutsch](README.de.md)&nbsp;· [Ελληνικά](README.el.md)&nbsp;· [Español&nbsp;(Latinoamérica)](README.es-419.md)&nbsp;· [Español&nbsp;(España)](README.es-ES.md)&nbsp;· [Suomi](README.fi.md)&nbsp;· [Français](README.fr.md)&nbsp;· [Magyar](README.hu.md)&nbsp;· Bahasa&nbsp;Indonesia&nbsp;· [Italiano](README.it.md)&nbsp;· [日本語](README.ja.md)&nbsp;· [한국어](README.ko.md)&nbsp;· [Norsk&nbsp;bokmål](README.nb.md)&nbsp;· [Nederlands](README.nl.md)&nbsp;· [Polski](README.pl.md)&nbsp;· [Português&nbsp;(Brasil)](README.pt-BR.md)&nbsp;· [Português&nbsp;(Portugal)](README.pt-PT.md)&nbsp;· [Română](README.ro.md)&nbsp;· [Русский](README.ru.md)&nbsp;· [Српски](README.sr-Cyrl.md)&nbsp;· [Svenska](README.sv.md)&nbsp;· [ไทย](README.th.md)&nbsp;· [Türkçe](README.tr.md)&nbsp;· [Українська](README.uk.md)&nbsp;· [Tiếng&nbsp;Việt](README.vi.md)&nbsp;· [简体中文](README.zh-Hans.md)&nbsp;· [繁體中文](README.zh-Hant.md)

</div>

![Tailnet Link](../images/hero.svg)

**Tetap di tailnet Anda sendiri. Jangkau mesin di semua tailnet lain, pada saat yang sama.**

Tailscale hanya mengizinkan Anda masuk ke satu tailnet dalam satu waktu. Jika lab rumahan, kantor, dan klien Anda masing-masing punya tailnet sendiri, Anda harus terus berganti akun, dan apa pun yang sedang terhubung akan terputus. Tailnet Link mengakhiri itu. Aplikasi Tailscale Anda tetap seperti apa adanya, sementara Tailnet Link diam-diam menambahkan tailnet lain di sampingnya, sehingga `https://wiki.comet-bebop.ts.net/` dan `build-pc.capybara-iguana.ts.net` sama-sama langsung terbuka.

**[Unduh rilis terbaru](https://github.com/Azazel-Labs/tailnet-link/releases/latest)** untuk Windows, macOS, atau Linux. Gratis dan sumber terbuka.

![Tab Tailnet dengan dua tailnet yang sedang merutekan beserta daftar mesinnya](../images/tailnets.png)

*Tangkapan layar memakai tailnet rekaan; semua nama dan alamat di dalamnya fiktif.*

## Mengapa Tailnet Link

- **Tak perlu lagi berganti akun.** Tambahkan tailnet sebanyak yang Anda perlukan dan gunakan semuanya sekaligus. Tailnet Anda sendiri tidak pernah terputus.
- **Tanpa konfigurasi.** Cukup masuk, dan domain tailnet ditemukan untuk Anda. Buka mesin-mesinnya berdasarkan nama di browser apa pun.
- **Menemukan situs web di mesin Anda.** Mesin yang menyajikan halaman HTTPS muncul dalam daftar dengan nama dan ikon halamannya, tinggal satu klik. Beri bintang pada yang Anda pakai, dan semuanya menjadi ubin dengan gambar halamannya. Setiap mesin diperiksa paling banyak sekali sehari.
- **Tidak bentrok dengan Tailscale.** Tanpa adaptor VPN, tanpa rute, tanpa perubahan DNS. Setiap tailnet tambahan berjalan sebagai node terpisah di dalam aplikasi, sehingga tidak ada yang bertabrakan dengan aplikasi Tailscale maupun satu sama lain.
- **Terkunci secara bawaan.** Setiap node tambahan bergabung dengan shields up: Anda dapat menjangkau tailnet tersebut, tetapi tidak ada apa pun di sana yang dapat menjangkau komputer Anda.
- **Hanya lalu lintas mereka yang lewat.** Alamat di tailnet Anda yang lain melewati Tailnet Link. Selebihnya berjalan langsung, persis seperti sebelumnya.
- **Bekerja dengan aplikasi yang mengabaikan proksi.** Desktop Jarak Jauh, SSH, dan klien basis data mendapat port lokal yang mengarah ke mesin, dengan sekali klik.
- **Juga bekerja di terminal.** Tambahkan `tl` di depan curl, git, ssh, atau ping, atau jalankan `tl` saja untuk membuka shell tempat nama-nama di tailnet Anda berfungsi.
- **Membereskan jejaknya sendiri.** Pengaturan proksi sistem hanya aktif selama ada yang dirutekan, dan dikembalikan saat keluar, dijeda, mogok, atau listrik padam.
- **Berbicara dalam bahasa Anda.** Antarmukanya diterjemahkan ke 31 bahasa.

## Cara kerjanya

1. **Tambahkan tailnet.** Halaman masuk Tailscale sendiri terbuka di browser Anda, sama seperti dengan aplikasi Tailscale.
2. **Domainnya dideteksi otomatis.** Setelah Anda masuk, Tailnet Link membaca nama MagicDNS tailnet tersebut (misalnya `capybara-iguana.ts.net`) dan merutekan `*.capybara-iguana.ts.net` melaluinya.
3. **Buka mesin-mesinnya.** Ketik nama di browser, atau pilih mesin dari daftar untuk membukanya, menyalin alamatnya, atau meneruskan port ke mesin itu.

## Aplikasi yang mengabaikan proksi

Browser dan sebagian besar alat mengikuti pengaturan proksi sistem, tetapi Desktop Jarak Jauh, klien basis data, dan aplikasi sejenis tidak. Untuk aplikasi tersebut, klik tombol colokan di samping mesin dan pilih port: port lokal yang kosong dipilih dan disimpan, lalu Anda terhubung ke `127.0.0.1:<port>`. Di Windows, penerusan Desktop Jarak Jauh punya tombol **Buka Desktop Jarak Jauh** tersendiri.

![Dialog setelah meneruskan Desktop Jarak Jauh: alamat lokal untuk disalin dan tombol untuk membuka Desktop Jarak Jauh](../images/forward.png)

## Di terminal

Alat baris perintah tidak membaca pengaturan proksi sistem. Tambahkan `tl`, yang terinstal bersama aplikasi, di depan perintah, atau jalankan `tl` saja untuk membuka shell tempat nama-nama di tailnet Anda berfungsi. Tombol terminal di tab **Tailnet** juga membuka shell seperti itu.

```sh
tl curl http://wiki.capybara-iguana.ts.net/
tl ssh admin@build-pc.capybara-iguana.ts.net
tl ping build-pc.capybara-iguana.ts.net
```

curl, git, npm, pip, dan sebagian besar alat lain bekerja dengan cara ini, begitu pula ssh, scp, dan sftp. `tl ping` menggunakan ping milik Tailscale sendiri. Detailnya ada di [README bahasa Inggris](../../README.md#in-a-terminal-tl).

## Unduhan dan platform

Tailnet Link berjalan di Windows, macOS, dan Linux (GNOME dan KDE). Di [rilis terbaru](https://github.com/Azazel-Labs/tailnet-link/releases/latest) tersedia penginstal Windows `tailnet-link-windows-setup.exe`, `tailnet-link-macos-universal.dmg` untuk Mac (Apple Silicon dan Intel), dan `tailnet-link-linux-amd64.deb` untuk Ubuntu dan Debian (`sudo apt install ./tailnet-link-linux-amd64.deb`).

**Tidak ditandatangani secara digital.** Di Windows, pada peringatan SmartScreen pilih **Info selengkapnya → Tetap jalankan** (More info → Run anyway). Di macOS, klik kanan aplikasi dan pilih **Buka** saat pertama kali.

## Selengkapnya

Semua detail (pengaturan, menu baki, pemulihan pengaturan proksi, penginstal Windows, lokasi file) ada di [README bahasa Inggris](../../README.md). Untuk memperbaiki terjemahan, lihat [docs/translations.md](../../docs/translations.md).

Hak cipta © 2026 Azazel Labs LLC. Dirilis di bawah lisensi [MIT-0](../../LICENSE). Tailnet Link tidak dibuat oleh dan tidak berafiliasi dengan Tailscale Inc. Tailscale adalah merek dagang Tailscale Inc.
