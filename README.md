# Domates Seraları İçin Yapay Zekâ Tabanlı Hasat Dönemi Takip Sistemi

Sera içi ve dışı çevresel verileri kablosuz sensör modülleriyle toplayan, üretim kayıtlarıyla birleştirip makine öğrenmesiyle **hasat dönemini tahmin eden** uçtan uca bir sistem. Proje, **TÜBİTAK 1812 BiGG Yatırım** programı kapsamında Kalyos Yapay Zeka Sistemleri A.Ş. bünyesinde geliştirilmiştir (proje yürütücüsü: Hazal Kara).

<p align="center">
  <img src="docs/images/sera_sensor_mobil.jpg" width="32%" alt="Sera içi sensör modülü ve mobil uygulama">
  <img src="docs/images/ec_metre.jpg" width="32%" alt="EC/TDS ölçüm modülü">
  <img src="docs/images/anemometre.jpg" width="32%" alt="Anemometre modülü">
</p>
<p align="center"><sub>Sahada çalışan prototipler: sera içi sensör modülü ve mobil uygulama · EC/TDS metre · anemometre</sub></p>

## Sistem

```
Sensör modülleri (ESP32) ──ESP-NOW──► Ana alıcı (ESP32) ──► Firebase bulut ──► Mobil / masaüstü uygulama
  sıcaklık, nem, ışık,                  FIFO sıralama,         gerçek zamanlı        anlık izleme,
  rüzgâr hızı, EC/TDS                    JSON paketleme         veritabanı            hasat tahmini
```

**Gömülü sistem ve sensörler**
- Üç modül: sera içi sıcaklık–nem–ışık (DHT21, LDR), anemometre (optik enkoder + dış ortam sıcaklık–nem–ışık) ve sıcaklık kompanzasyonlu **EC/TDS metre** (yerel OLED ekranlı).
- Ham ölçümler **Gaussian alçak geçiren** ve **medyan filtrelerle** temizlenir; sensörler saha koşullarına göre kalibre edilir.
- Tüm modüller ESP32'ye taşınmış, kesme (interrupt) tabanlı yazılımla ölçüm ve haberleşme birbirini bloklamadan çalışır.
- **Derin uyku** stratejisiyle tüketim aktif durumdaki ~160 mA'den uykuda ~10 µA'e düşürülmüştür.

**Haberleşme ve sunucu**
- Çoklu göndericiden tek alıcıya **ESP-NOW**; harici antenle açık alanda **500–700 m** kapsama. Alıcı kapansa bile yeniden eşleşme gerektirmeden iletim sürer.
- Paket sırası ve bütünlüğü için UART üzerinde harf tabanlı özel kontrol yöntemi.
- **Firebase** üzerinde JSON tabanlı, olay güdümlü (event-driven) gerçek zamanlı veritabanı; sensör verisi 5 s periyotla iletilir. Kimlik doğrulama ve kullanıcı bazlı erişim kuralları uygulanır. PyQt masaüstü uygulaması ve mobil uygulama ile izleme; model eğitimi için CSV dışa aktarım.

**Veri ve yapay zekâ**
- Hava durumu verileri ile üretim kayıtları (gübreleme, sulama, ilaçlama, gölge tozu, arı salımı vb.) birleştirilerek her sezonun çiçek–hasat döngüleri çıkarılmış; parametrelerin etkisi ağırlıklı bir **büyüme faktörü puanıyla** sayısallaştırılmıştır.
- Eksik veriler dağılımın çarpıklığına göre ortalama veya medyanla doldurulmuş, min–maks normalizasyon uygulanmıştır. Veri hazırlama, Python ile formül üreten bir araçla otomatikleştirilmiştir.
- Doğrusal, polinomsal ve lojistik regresyon (L1/L2 düzenlileştirme) **k-katlı çapraz doğrulama** ile karşılaştırılmış; R², MSE, MAE ve ANOVA ile değerlendirilmiştir.
- **Sonuç:** Hasat dönemini **±3 gün** doğrulukla tahmin eden model; çıktısı cihazlarda anlık çalışan bir fonksiyona dönüştürülmüş ve yeni verilerle düzenli olarak yeniden eğitilmektedir.

## Donanım tasarımı

Modüller için iki özel devre kartı (ortak sensör kartı ve EC/TDS kartı) ile sera koşullarına (UV, 70 °C'ye varan yüzey sıcaklığı, su ve toz) dayanıklı ASA muhafazalar tasarlanmıştır.

<p align="center">
  <img src="docs/images/pcb_sensor_3b.jpg" width="31%" alt="Ortak sensör kartı 3B görünüm">
  <img src="docs/images/pcb_ec_metre.png" width="22%" alt="EC/TDS metre kartı">
  <img src="docs/images/anemometre_cad.jpg" width="31%" alt="Anemometre CAD modeli">
</p>

> Kaynak kodlar ticari proje kapsamında olduğu için bu depoda paylaşılmamaktadır.

---

**[Hazal Kara](https://github.com/hazalkara)**
