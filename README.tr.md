# Context Mode

> 🌐 [English](README.md) · **Türkçe**

**11 kodlama ajanı için ücretsiz, yerel bir eklenti. Araç çıktılarını ajanınızın bağlam penceresinin (context window) dışında tutar ve tüm kullanım verilerini kendi makinenizde saklar. Eklenti sonsuza dek ücretsizdir.**

Bu depoyu kuran ajanlar: [install.md](install.md) dosyasını okuyun.

[![npm downloads](https://img.shields.io/npm/dt/context-mode?label=npm%20downloads)](https://www.npmjs.com/package/context-mode) [![GitHub stars](https://img.shields.io/github/stars/mksglu/context-mode?style=flat&color=yellow)](https://github.com/mksglu/context-mode) [![Discord](https://img.shields.io/discord/1478479412700909750?label=Discord&logo=discord&color=5865f2)](https://discord.gg/DCN9jUgN5v) [![License: ELv2](https://img.shields.io/badge/License-ELv2-blue.svg)](LICENSE)

## Neden?

Bir kodlama ajanı dosyaları okur, komutları çalıştırır ve sayfaları getirir; her sonuç bağlam penceresine gider. Context Mode eklentisi bu işi yerel bir sandbox içinde çalıştırır, tam çıktıyı makinenizdeki bir SQLite dizininde saklar ve ajana yalnızca istediği kısmı verir.

- **Eklenti sonsuza dek ücretsizdir.** Evde ve işte ücretsiz olarak kullanın.
- **Makinenizde çalışır.** Kancalar (hooks), sandbox ve arama ajanınızın yanında yerel süreçler olarak çalışır.
- **Verilerinizi makinenizde tutar.** Her dizin `~/.context-mode` içinde yaşar: proje başına bir `context.db`.
- **Sıfır telemetri.** Eklenti tüm kullanım verilerini makinenizde saklar.
- **Kurulumdan sonra çevrimdışı çalışır.** Sandbox çalıştırmaları, dosya dizinleme ve arama yerel SQLite kullanır.
- **Code Mode.** Ajan veriyi okumak yerine kısa bir betik yazar ve yalnızca betiğin yazdırdığı kısım bağlama ulaşır.

## Kurulum

Ayrıntılı kurulum ve desteklenen 11 ajan (Claude Code, Codex, Gemini CLI, OpenCode, Cursor vb.) için [README.md](README.md#install) ve [install.md](install.md) dosyalarına bakın.

## Lisans

Bu proje [ELv2](LICENSE) lisansı altındadır.
