# Rapor: CDN Kullanımı ve Performans Karşılaştırması

Tarih: 2025-10-28
Hazırlayan: [Adınız]
Proje: cdn-perf-test

Kısa Özet: Bu çalışma kapsamında iki örnek sayfa oluşturdum—biri aynı kaynağı (jQuery) bir CDN üzerinden yüklerken diğeri aynı dosyanın yerel (sunucudan) kopyasını kullanıyor. Aşağıda Lighthouse ile yaptığım karşılaştırmalı gözlemler yer alıyor. Kodları şu depoda paylaşacağım: [GitHub bağlantısı buraya eklenecek].

## Test Ortamı

- Cihaz / OS: (örn. MacBook Pro, macOS 14.x)
- Tarayıcı: (örn. Chrome 129)
- Ağ: (örn. Ev Wi‑Fi, ~50Mbps down / ~10Mbps up)
- Sunucu: `python3 -m http.server 8080`

## Test Senaryoları

- Sayfa 1: `index-cdn.html` — jQuery, CDN üzerinden (code.jquery.com veya benzeri)
- Sayfa 2: `index-local.html` — jQuery, yerel kopya (`assets/js/jquery-3.7.1.min.js`)
- Diğer tüm varlıklar eşit (aynı HTML, aynı JS mantığı, aynı custom CSS)

## Ölçülen Metrikler (Lighthouse)

Görsellerdeki Lighthouse sonuçlarına göre özet skorlar aşağıdaki gibidir (her iki sayfa da Live Server üstünden test edilmiştir):

- Performance: 100
- Accessibility: 98
- Best Practices: 96
- SEO: 90

Detay metrikler (FCP, LCP, TBT, CLS, Speed Index, TTFB) DevTools/Lighthouse panelinde görülebilir. CLI ile JSON/HTML raporu üretirseniz tabloya sayısal değerleri ekleyebilirim.

| Metrik                         | CDN | Yerel |
| ------------------------------ | --: | ----: |
| Performance Skoru              | 100 |   100 |
| First Contentful Paint (FCP)   |   — |     — |
| Largest Contentful Paint (LCP) |   — |     — |
| Total Blocking Time (TBT)      |   — |     — |
| Cumulative Layout Shift (CLS)  |   — |     — |
| Speed Index                    |   — |     — |
| Time to First Byte (TTFB)      |   — |     — |

## Waterfall / Kaynak Yükleme Gözlemleri

- CDN sayfasında jQuery isteği: İlk yüklemede DNS + TLS ek gecikme olabilir; tekrar yüklemelerde tarayıcı/edge önbelleği avantaj sağlar.
- Yerel sayfada jQuery isteği: `localhost` üzerinden servis edildiği için TTFB çok düşüktür; ağ gecikmesi ihmal edilebilir.
- HTTP/2 bağlantı yeniden kullanımı / önbellek davranışı: Özellikle tekrarlı yüklemelerde CDN avantajı görülebilir (önbellekten ya da yakın PoP’tan servis).

## Gözlemler ve Yorumlar

- Her iki sayfada da Performance skoru 100: JS/DOM içeriği basit ve render engelleyici faktörler az olduğu için ağ farkı ölçüme yansımadı.
- Live Server/localhost ortamında TTFB neredeyse 0 ms olduğundan “CDN vs Yerel” farkı minimaldir; bu nedenle skorlar neredeyse aynı çıktı.
- Gerçek kullanıcı senaryosunda (internet, farklı lokasyonlar): CDN, en yakın PoP sayesinde gecikmeyi düşürür. İlk yüklemede DNS/TLS maliyeti olsa da ikinci yüklemede tarayıcı/edge cache ile avantajlıdır.
- İçerik önbellekleme: CDN, uzun `Cache-Control`/`ETag` stratejileri ile tarayıcı ve edge önbelleğini daha etkin kullanır. Yerel tek sunucuda bu kapasite sınırlıdır.

## Sonuç

- Lokal testte: Yerel sürüm >= CDN (özellikle TTFB/FCP). Fark küçük olabilir.
- İnternet gerçeklerinde: CDN sürümü genelde daha **düşük gecikme**, daha iyi **tutarlılık** ve **ölçeklenebilirlik** sunar; dosya popülerse tarayıcı önbelleğinde ve kurumsal ağlarda önceden bulunma olasılığı yüksektir.

## Ek: İyileştirme Önerileri

- SRI + `crossorigin` ile CDN güvenliği (örn. `<script src="..." integrity="..." crossorigin="anonymous"></script>`).
- Uzun süreli cachingle versiyonlama (örn. `jquery-3.7.1.min.js?v=1`).
- HTTP/2/3 etkinleştirme, preconnect/dns-prefetch ipuçları (örn. `<link rel="preconnect" href="https://code.jquery.com">`).
- Kritik CSS’i küçükse inline etmek; render-blocking azaltımı için JS’yi `defer` ile yüklemek.
