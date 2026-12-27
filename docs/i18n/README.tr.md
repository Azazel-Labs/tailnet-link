<div align="center">

# <img src="../../assets/icons/tailnet-link.png" alt="" height="32" align="absmiddle"> Tailnet Link

[![CI](https://github.com/Azazel-Labs/tailnet-link/actions/workflows/ci.yml/badge.svg)](https://github.com/Azazel-Labs/tailnet-link/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/Azazel-Labs/tailnet-link)](https://github.com/Azazel-Labs/tailnet-link/releases/latest)
[![Rust 1.95+](https://img.shields.io/badge/rust-1.95%2B-orange?logo=rust)](https://www.rust-lang.org)
[![License: MIT-0](https://img.shields.io/badge/license-MIT--0-blue)](../../LICENSE)
[![Discord](https://img.shields.io/badge/discord-join-5865F2?logo=discord&logoColor=white)](https://discord.gg/bdwPUNwJv7)
[![Platforms](https://img.shields.io/badge/platforms-Windows%20%7C%20macOS%20%7C%20Linux-lightgrey)](../../README.md#download)

[English](../../README.md)&nbsp;· [Afrikaans](README.af.md)&nbsp;· [Català](README.ca.md)&nbsp;· [Čeština](README.cs.md)&nbsp;· [Dansk](README.da.md)&nbsp;· [Deutsch](README.de.md)&nbsp;· [Ελληνικά](README.el.md)&nbsp;· [Español&nbsp;(Latinoamérica)](README.es-419.md)&nbsp;· [Español&nbsp;(España)](README.es-ES.md)&nbsp;· [Suomi](README.fi.md)&nbsp;· [Français](README.fr.md)&nbsp;· [Magyar](README.hu.md)&nbsp;· [Bahasa&nbsp;Indonesia](README.id.md)&nbsp;· [Italiano](README.it.md)&nbsp;· [日本語](README.ja.md)&nbsp;· [한국어](README.ko.md)&nbsp;· [Norsk&nbsp;bokmål](README.nb.md)&nbsp;· [Nederlands](README.nl.md)&nbsp;· [Polski](README.pl.md)&nbsp;· [Português&nbsp;(Brasil)](README.pt-BR.md)&nbsp;· [Português&nbsp;(Portugal)](README.pt-PT.md)&nbsp;· [Română](README.ro.md)&nbsp;· [Русский](README.ru.md)&nbsp;· [Српски](README.sr-Cyrl.md)&nbsp;· [Svenska](README.sv.md)&nbsp;· [ไทย](README.th.md)&nbsp;· Türkçe&nbsp;· [Українська](README.uk.md)&nbsp;· [Tiếng&nbsp;Việt](README.vi.md)&nbsp;· [简体中文](README.zh-Hans.md)&nbsp;· [繁體中文](README.zh-Hant.md)

</div>

![Tailnet Link](../images/hero.svg)

**Kendi tailnet'inizde kalın. Diğer tüm tailnet'lerdeki makinelere aynı anda erişin.**

Tailscale'de aynı anda yalnızca bir tailnet'te oturum açabilirsiniz. Ev laboratuvarınızın, şirketinizin ve bir müşterinizin ayrı tailnet'leri varsa sürekli hesap değiştirirsiniz ve bağlı olduğunuz her şey kopar. Tailnet Link buna son verir. Tailscale uygulamanız olduğu yerde kalır; Tailnet Link diğer tailnet'leri sessizce yanına ekler. Böylece hem `https://wiki.comet-bebop.ts.net/` hem de `build-pc.capybara-iguana.ts.net` doğrudan açılır.

Windows, macOS veya Linux için **[en son sürümü indirin](https://github.com/Azazel-Labs/tailnet-link/releases/latest)**. Ücretsiz ve açık kaynaklıdır.

![Yönlendirme yapan iki tailnet ve makinelerinin listelendiği Tailnet'ler sekmesi](../images/tailnets.png)

*Ekran görüntülerinde uydurma tailnet'ler kullanılmıştır; içlerindeki tüm adlar ve adresler hayalîdir.*

## Neden Tailnet Link

- **Hesap değiştirmeye son.** İhtiyacınız kadar tailnet ekleyin ve hepsini aynı anda kullanın. Kendi tailnet'inizin bağlantısı hiç kesilmez.
- **Yapılandıracak bir şey yok.** Oturum açın, tailnet'in alan adı sizin için bulunur. Makinelerini herhangi bir tarayıcıda adlarıyla açın.
- **Makinelerinizdeki web sitelerini bulur.** HTTPS sayfası sunan makineler, sayfanın adı ve simgesiyle bir listede görünür ve tek tıkla açılır. Kullandıklarınıza yıldız ekleyin; sayfanın resmiyle kutucuklara dönüşürler. Her makine günde en fazla bir kez denetlenir.
- **Tailscale ile çatışmaz.** VPN bağdaştırıcısı yok, rota yok, DNS değişikliği yok. Her ek tailnet uygulamanın içinde ayrı bir düğüm olarak çalışır; bu yüzden ne Tailscale uygulamasıyla ne de birbiriyle çakışır.
- **Varsayılan olarak kilitli.** Her ek düğüm "shields up" ile katılır: o tailnet'lere siz erişebilirsiniz, ama onlardaki hiçbir şey bilgisayarınıza erişemez.
- **Yalnızca onların trafiği geçer.** Diğer tailnet'lerinizdeki adresler Tailnet Link üzerinden gider. Geri kalan her şey eskisi gibi doğrudan gider.
- **Proxy'yi yok sayan uygulamalarla da çalışır.** Uzak Masaüstü, SSH ve veritabanı istemcileri tek tıklamayla makineye giden yerel bir port alır.
- **Terminalde de çalışır.** curl, git, ssh veya ping komutlarının başına `tl` ekleyin ya da tailnet'lerinizdeki adların çalıştığı bir kabuk için yalnızca `tl` komutunu çalıştırın.
- **Arkasını toplar.** Sistem proxy ayarı yalnızca bir şey yönlendirilirken açıktır; çıkışta, duraklatmada, çökmede veya elektrik kesintisinde eski haline getirilir.
- **Sizin dilinizi konuşur.** Arayüz 31 dile çevrilmiştir.

## Nasıl çalışır

1. **Bir tailnet ekleyin.** Tailscale'in kendi oturum açma sayfası, tıpkı Tailscale uygulamasında olduğu gibi tarayıcınızda açılır.
2. **Alan adı otomatik olarak algılanır.** Oturum açtıktan sonra Tailnet Link, tailnet'in MagicDNS adını (örneğin `capybara-iguana.ts.net`) okur ve `*.capybara-iguana.ts.net` adreslerini onun üzerinden yönlendirir.
3. **Makinelerini açın.** Tarayıcınıza bir ad yazın ya da listeden bir makine seçerek açın, adresini kopyalayın veya ona bir port yönlendirin.

## Proxy'yi yok sayan uygulamalar

Tarayıcılar ve çoğu araç sistem proxy ayarına uyar; Uzak Masaüstü, veritabanı istemcileri ve benzeri uygulamalar uymaz. Bunlar için bir makinenin yanındaki fiş düğmesine tıklayın ve bir port seçin: boş bir yerel port seçilip saklanır, siz de `127.0.0.1:<port>` adresine bağlanırsınız. Windows'ta Uzak Masaüstü yönlendirmelerinin kendi **Uzak Masaüstü'nü aç** düğmesi vardır.

![Uzak Masaüstü yönlendirildikten sonraki iletişim kutusu: kopyalanacak yerel adres ve Uzak Masaüstü'nü açan düğme](../images/forward.png)

## Terminalde

Komut satırı araçları sistem proxy ayarını okumaz. Uygulamayla birlikte yüklenen `tl` komutunu bir komutun başına ekleyin ya da tailnet'lerinizdeki adların çalıştığı bir kabuk için yalnızca `tl` komutunu çalıştırın. **Tailnet'ler** sekmesindeki terminal düğmesi de böyle bir kabuk açar.

```sh
tl curl http://wiki.capybara-iguana.ts.net/
tl ssh admin@build-pc.capybara-iguana.ts.net
tl ping build-pc.capybara-iguana.ts.net
```

curl, git, npm, pip ve diğer araçların çoğu bu şekilde çalışır; ssh, scp ve sftp de öyle. `tl ping`, Tailscale'in kendi ping'ini kullanır. Ayrıntılar [İngilizce README](../../README.md#in-a-terminal-tl) dosyasındadır.

## İndirme ve platformlar

Tailnet Link; Windows, macOS ve Linux'ta (GNOME ve KDE) çalışır. [En son sürümde](https://github.com/Azazel-Labs/tailnet-link/releases/latest) Windows yükleyicisi `tailnet-link-windows-setup.exe`, Mac (Apple Silicon ve Intel) için `tailnet-link-macos-universal.dmg` ve Ubuntu / Debian için `tailnet-link-linux-amd64.deb` (`sudo apt install ./tailnet-link-linux-amd64.deb`) bulunur.

**Kod imzalı değildir.** Windows'ta SmartScreen uyarısında **Daha fazla bilgi → Yine de çalıştır** seçeneğini seçin. macOS'te ilk seferde uygulamaya sağ tıklayıp **Aç** komutunu seçin.

## Daha fazlası

Tüm ayrıntılar (ayarlar, tepsi menüsü, proxy ayarının geri yüklenmesi, Windows yükleyicisi, dosya konumları) [İngilizce README](../../README.md) dosyasındadır. Çeviriyi iyileştirmek için [docs/translations.md](../../docs/translations.md) belgesine bakın.

Telif hakkı © 2026 Azazel Labs LLC. [MIT-0](../../LICENSE) lisansıyla yayımlanmıştır. Tailnet Link, Tailscale Inc. tarafından yapılmamıştır ve Tailscale Inc. ile bağlantılı değildir. Tailscale, Tailscale Inc.'in ticari markasıdır.
