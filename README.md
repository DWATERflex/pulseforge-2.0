# Flex Studio (v2.2)

**Created by [Dwaterflex](https://github.com/DWATERflex)** — Açık kaynaklı (MIT Lisanslı) Web, Android ve Windows beat yapım & ses remix stüdyosu.

- **Canlı Web Uygulaması:** https://dwaterflex.github.io/pulseforge-2.0/
- **Android APK İndir (Releases):** https://github.com/DWATERflex/pulseforge-2.0/releases

## Özellikler (v2.2)
- **Pantone 267 C Mor Stüdyo Teması** (`#5F259F` / `#A66CFF`)
- **24 Web Audio Enstrümanı**, 16-Bar Playlist (Mute/Solo & Sample Kanalları A/B), Mixer & Master Limiter & 8D
- **Slicer (4/8/16)**, Reverse, Choke ve 26 Telifsiz Hazır Sample
- **Audio FX & Remix Studio** — 12 popüler remix stili (Slowed+Reverb, Ultra Slowed/Doomer, Sped Up/Nightcore, Daycore, 8D Konser, UK Drill, Phonk/Drift, Vaporwave/VHS, Lo-Fi Yağmur & Plak, Su Altı, Chipmunk, Normal)
- **Android AudioFocus Köprüsü** (Beat başlayınca arka plan müziğini duraklatır, elle devam ettirilince birlikte miksler)

## Açık Kaynak Kod Yapısı
Tüm uygulama ve Android kaynak kodları `src/` klasörü altında doğrudan okunabilir ve incelenebilir:
- `src/flex_studio.html` — Tüm arayüz, Web Audio sentezleyici, Slicer ve Remix motoru
- `src/android/` — Android WebView, `MainActivity.java` (AudioFocus & İndirme köprüsü), `build.gradle` ve kaynaklar

## Lisans
Bu proje [MIT Lisansı](LICENSE) ile açık kaynak olarak sunulmaktadır. Herkes kodu inceleyebilir, öğrenebilir, değiştirebilir ve paylaşabilir.
