# MotorTR

Kod yazmadan, satır satır Türkçe komutlarla 2D ve 3D oyun yapmayı sağlayan tarayıcı tabanlı oyun stüdyosu.

## Özellikler

- Türkçe satır komutları ve canlı oyun alanı
- 2D oyun motoru, klasik 3D görünüm ve Three.js tabanlı gerçek 3D
- Hazır oyun kütüphanesi ve adım adım Dil Okulu dersleri
- Model Atölyesi ile 3D sahne ve model oluşturma
- Glassly ve Gemini destekli AI Asistan paneli
- Klavye ve dokunmatik kontroller
- Tarayıcı hafızasına üç kayıt yuvası ve dosya olarak dışa aktarma

## AI Asistan

AI Asistan sekmesinde sağlayıcı ve API anahtarı panelde istenir. Anahtar kodda veya depoda tutulmaz; yalnızca o sekmenin tarayıcı belleğinde kalır. Glassly OpenAI uyumlu `https://ai.glassly.biz/v1/chat/completions` uç noktasını ve `glassly` modelini kullanır.

## Çalıştırma

Depoyu klonlayıp `index.html` dosyasını tarayıcıda açabilirsiniz. Three.js yerel olarak `vendor/three.min.js` içinde gelir; internet bağlantısı gerekmez.

## GitHub Pages

Bu proje GitHub Pages üzerinden yayınlanır.
