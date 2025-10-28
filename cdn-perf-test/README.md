# CDN Kullanımı ve Performans Testi (Demo)

Bu küçük demo, aynı kaynağı iki farklı şekilde yükleyen iki sayfayı içerir:

- `index-cdn.html`: normalize.css kaynağını CDN (cdnjs) üzerinden yükler.
- `index-local.html`: normalize.css kaynağının yerel kopyasını sunucudan yükler.

Geri kalan her şey aynıdır (stil dosyamız ve JS mantığı), böylece tek fark kaynağın CDN vs yerel olmasıdır.

## Yapı

```
cdn-perf-test/
├─ index-cdn.html          # CDN üzerinden normalize.css
├─ index-local.html        # Yerel normalize.css
├─ assets/
│  ├─ css/
│  │  ├─ normalize.min.css # İndirilen normalize.css (8.0.1)
│  │  └─ style.css         # Basit tema
│  └─ js/
│     └─ (boş)
└─ reports/                # Lighthouse çıktıları için klasör
```

## Çalıştırma (Lokal Sunucu)

Aşağıdaki komut, proje klasörünü 8080 portunda sunar.

```bash
cd /Users/aboubacarelhacen/Postman/files/cdn-perf-test
python3 -m http.server 8080 --directory .
```

Ardından şu URL’leri açın:

- CDN: http://localhost:8080/index-cdn.html
- Yerel: http://localhost:8080/index-local.html

## Lighthouse ile Test (CLI)

Node.js yüklü değilse önce kurun (macOS):

```bash
brew install node
```

Lighthouse CLI’yi her iki sayfa için ayrı ayrı çalıştırın. Çıktıları `reports/` klasörüne yazdıracağız.

```bash
# CDN sürümü için
npx -y lighthouse http://localhost:8080/index-cdn.html \
  --output json --output html \
  --output-path ./reports/cdn

# Yerel sürüm için
npx -y lighthouse http://localhost:8080/index-local.html \
  --output json --output html \
  --output-path ./reports/local
```

Komutlar çalıştığında `reports/` altında `cdn.report.html/json` ve `local.report.html/json` dosyaları oluşur.

## Alternatif: Chrome DevTools Lighthouse

- Chrome’da sayfayı açın.
- DevTools > Lighthouse sekmesi > Performance (ve gerekirse Best Practices, SEO) seçin.
- “Analyze page load” butonuna basın.
- Her iki sayfa için tekrarlayın ve skorları/ölçümleri not alın.

## Notlar

- CDN, küresel kullanıcılar için genellikle daha düşük gecikme ve daha iyi önbellek isabeti sağlar. Ancak tamamen yerel (localhost) senaryosunda, yerel kopya daha hızlı görünebilir (ağ yok / TTFB ~0ms).
- İlk isteklerde TLS el sıkışması ve DNS çözümü CDN için maliyet ekler; tekrar ziyaretlerde tarayıcı önbelleği ve HTTP/2 bağlantı yeniden kullanımı sayesinde avantaj dönebilir.
- Raporlarınızı `report.md` dosyasına işleyin (aşağıda şablon var).
