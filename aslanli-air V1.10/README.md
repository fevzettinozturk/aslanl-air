# Aslanlı Air ✈️

Android için tek dosya Java ile yazılmış, kendi 3B motoruna sahip uçuş simülatörü. Hiçbir harici kütüphane yok; Canvas ile çiziliyor.

## Özellikler
- 3 havalimanı (Aslanlı, Akçakale, Şanlıurfa) ve SEFERLER ekranı
- OpenStreetMap'ten gerçek yollar, nehirler, kanallar ve binalar
- Sivil uçuş: görev halkaları, iniş, yol üstüne iniş
- Askeri uçuş: Aslanlı Jet, F-16, F-35, S-70; afterburner, yakıt, havada ikmal, gece görüş (NVG)
- Pilot rütbesi + ismi, telsiz mesajları
- Hedef atış alanı ve Aslanlı / Akçakale / Şanlıurfa yardım-kurtarma görevleri
- Kendi sentezlenen motor sesleri (pervane, jet, rotor)

## Kurulum
1. Projeyi Android Studio / CodeAssist ile aç (`app` modülü, paket `com.mmdev.aslanliair`).
2. Gradle senkronize et, cihaza yükle. Yatay (landscape) ekranda çalışır.

Ana kod: `app/src/main/java/com/mmdev/aslanliair/MainActivity.java`
Harita verisi: `app/src/main/assets/` (`harita_yol.txt`, `harita_su.bin`, `harita_bina.txt`)

## Veri ve lisans notu
Harita verisi © OpenStreetMap katkıda bulunanları, [ODbL](https://www.openstreetmap.org/copyright) lisansıyla.
Kod için bir lisans seçip `LICENSE` dosyası ekle (ör. MIT).

## Yapımcı
MM Dev Ekibi • https://dev.meraklimercek.com.tr
