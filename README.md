# Domates Seraları İçin Yapay Zekâ Tabanlı Hasat Dönemi Takip Sistemi

Sera içi ve dışı çevresel verileri kablosuz sensör modülleriyle toplayan, üretim kayıtlarıyla birleştirip makine öğrenmesiyle **hasat dönemini tahmin eden** uçtan uca bir sistem. Proje, **TÜBİTAK 1812 BiGG Yatırım** programı kapsamında Kalyos Yapay Zeka Sistemleri A.Ş. bünyesinde geliştirilmiştir (proje yürütücüsü: Hazal Kara).

<p align="center">
  <img src="docs/img/sera_sensor_mobil.jpg" width="32%" alt="Sera içi sensör modülü ve mobil uygulama">
  <img src="docs/img/ec_metre.jpg" width="32%" alt="EC/TDS ölçüm modülü">
  <img src="docs/img/anemometre.jpg" width="32%" alt="Anemometre modülü">
</p>
<p align="center"><sub>Sahada çalışan prototipler: sera içi sensör modülü ve mobil uygulama · EC/TDS metre · anemometre</sub></p>

| | |
|---|---|
| **Tahmin doğruluğu** | Hasat dönemi ±3 gün |
| **Sensör modülleri** | Sera içi iklim · anemometre (dış ortam) · EC/TDS metre |
| **Haberleşme** | ESP-NOW, açık alanda 500–700 m kapsama |
| **Güç tüketimi** | Aktif ~160 mA → derin uykuda ~10 µA |
| **Veri akışı** | Sensör → sunucu 5 s, sunucu → mobil uygulama 1 s |
| **Yazılım** | ESP32 (C/C++), Python (scikit-learn, PyQt), Firebase, mobil uygulama |

## Sistem mimarisi

<p align="center">
  <img src="docs/img/sistem_akisi.png" width="100%" alt="Genel sistem akışı">
</p>

Sahadaki sensör modülleri ölçümlerini ESP-NOW ile ana alıcıya iletir; alıcı verileri sıralayıp JSON paketleri hâlinde Firebase bulut veritabanına gönderir. Üretici, mobil uygulama üzerinden sensör verilerini anlık izler ve üretim kayıtlarını (gübreleme, sulama, ilaçlama vb.) girer. Bu kayıtlar hava durumu verileriyle birleştirilerek hasat tahmin modelinin eğitiminde kullanılır; modelin tahmini yine mobil uygulamada gösterilir.

## Sensör modülleri ve gömülü sistem

| Modül | Sensörler | Öne çıkanlar |
|---|---|---|
| **Sera içi sensör modülü** | DHT21 (sıcaklık, nem), LDR (ışık) | Ölçümü bozmayacak, direkt rüzgâr almayacak yerleşim |
| **Anemometre** | Optik enkoder (rüzgâr hızı), DHT21, LDR | 4 kanatlı yapı, düşük rüzgârda da dönen doğrudan enkoder bağlantısı; dış ortam iklimi |
| **EC/TDS metre** | EC probu (JST-XH), sıcaklık sensörü | Sıcaklık kompanzasyonlu dinamik ölçüm, yerel OLED ekran, suya dayanıklı gövde |

- **Platform:** Başlangıçta Arduino + ESP8266 olarak planlanan tüm modüller; performans, entegrasyon ve maliyet nedeniyle **ESP32**'ye taşındı. Çift çekirdek ve dahili Wi-Fi/Bluetooth sayesinde ölçüm ve haberleşme tek mikrodenetleyicide çözüldü.
- **Filtreleme ve kalibrasyon:** Ham verilere **Gaussian alçak geçiren filtre** (yüksek frekanslı gürültü) ve **medyan filtre** (anlık sıçramalar) uygulanır; sensörler saha koşullarına göre kalibre edilir.
- **Kesme tabanlı yazılım:** UART üzerinden sensör okuma ve Wi-Fi ile sunucuya gönderim ayrı kesmelerle yürütülür; görevler birbirini bloklamaz.
- **Enerji:** Ölçüm sonrası **derin uyku**, RTC ile periyodik uyanma: tüketim ~160 mA'den ~10 µA'e iner.

<p align="center">
  <img src="docs/img/prototip_montaj.jpg" width="40%" alt="Anemometre ve sensör kutularının montajı">
</p>

## Haberleşme

- **Protokol seçimi:** ESP-NOW, LoRa, XBee ve klasik Wi-Fi karşılaştırıldı. LoRa ve XBee ek donanım ve maliyet gerektirdiği için, ESP-NOW ise mikrodenetleyici ile haberleşmeyi aynı ESP32'de çözdüğü ve sürekli bağlantı gerektirmediği için seçildi.
- **Topoloji:** Birden çok bağımsız gönderici → tek ana alıcı. Alıcı gelen paketleri **FIFO** sırasıyla işler; aynı anda gelen paketler doğru çözümlenir. Bir cihaz kapanıp açılsa bile yeniden eşleşme gerekmeden iletim sürer; modül eklemek/çıkarmak kolaydır.
- **Veri bütünlüğü:** UART üzerinde **harf tabanlı özel kontrol yöntemi** ile paket sırası ve bütünlüğü korunur.
- **Menzil:** u.FL → SMA adaptör ve 3 dBi dipol antenle açık alanda **500–700 m**.
- İlk prototipte kullanılan ThingSpeak IoT platformu, özel sunucu altyapısına geçilince devreden çıkarıldı.

## Mobil uygulama

Üretici, sahadaki sensörleri anlık izler, üretim kayıtlarını girer ve sezon bazında hasat tahminlerini görür. Uygulama beş sekmeden oluşur: **Sensör · Üretici · Hava · Analiz · Grafik**.

<p align="center">
  <img src="docs/img/app_sensor.jpg" width="24%" alt="Sensör verileri ekranı">
  <img src="docs/img/app_uretici.jpg" width="24%" alt="Üretici verileri ekranı">
  <img src="docs/img/app_analiz_sezonlar.jpg" width="24%" alt="Analiz - sezon listesi">
</p>
<p align="center"><sub>Sensör verileri (EC/TDS metre, anemometre, sera içi modüller; filtrelenmiş rüzgâr hızı) · Üretici verileri (N-P-K, gübre, ilaç, dönemsel faaliyet, sulama ve hasat kaydı) · Sezon listesi</sub></p>

<p align="center">
  <img src="docs/img/app_sezon_detay.jpg" width="24%" alt="Sezon detayı ve çiçeklenme tarihleri">
  <img src="docs/img/app_hasat_tahmin.jpg" width="24%" alt="Hasat tahmin tabloları">
  <img src="docs/img/app_grafik.jpg" width="24%" alt="Sezon grafikleri">
</p>
<p align="center"><sub>Sezon detayı ve çiçeklenme tarihleri · Hasat tahmin tablosu (hasat no, tarih, gün, toplam) · Sezon grafiği ve hasat tarihleri</sub></p>

<p align="center">
  <img src="docs/img/app_grafik_yatay.jpg" width="90%" alt="Sezon grafiği ve hasat tarihleri">
</p>
<p align="center"><sub>Sezon grafiği (yatay görünüm); kırmızı kesikli çizgiler hasat tarihlerini gösterir</sub></p>

- **Sensör:** Tüm modüllerin canlı verileri ve son güncelleme zamanı; her modülün aktif/pasif durumu.
- **Üretici:** N-P-K değerleri, gübre, ilaç–hastalık ve dönemsel faaliyet seçimi, sulama ve hasat kaydı, kaçıncı çiçek olduğu ve tarih–saat girişi. Bu kayıtlar modelin eğitim verisine eklenir.
- **Analiz:** Sezon bazında kayıtlar (ör. 2020–21'den 2025–26'ya), sezon başlangıç–bitiş tarihleri, çiçeklenme tarihleri ve hasat tahmin tabloları.
- **Grafik:** Sezon boyunca veriler ve işaretlenmiş hasat tarihleri; yakınlaştırılabilir zaman ekseni.

## Sunucu ve masaüstü uygulama

- **Firebase (Cloud Firestore):** JSON tabanlı hiyerarşik veri yapısı; her sensör modülü kendi düğümünde (ör. `sera_ic_sensor_1 → sıcaklık, nem, ışık`, `ec_tds_metre → ec, ppm, sıcaklık`) tutulur. Firebase Authentication ile kullanıcı bazlı erişim ve okuma/yazma kuralları uygulanır.
- **Olay güdümlü (event-driven) mimari:** Veritabanındaki her değişiklik tüm istemcilere anında iletilir. Sensör verisi 5 s, mobil uygulama senkronizasyonu 1 s periyotla çalışır; her paket zaman damgalıdır.
- **Masaüstü uygulama (PyQt):** Serada bir bilgisayar bulunduğunda ESP verilerini UART'tan okur, zaman damgalı JSON paketlerine çevirir ve `QTimer` ile 5 s'de bir sunucuya iletir.
- Geçmiş veriler **CSV** olarak dışa aktarılıp model eğitimine eklenir.

## Veri hazırlama ve analiz

**Veri kaynakları:** Hava durumu (sıcaklık, nem, rüzgâr hızı, toprak sıcaklığı, güneşlenme süresi) ve sera içi üretim kayıtları (gübreleme, sulama, ilaçlama, gölge tozu kullanımı, arı salımı vb.).

1. **Çiçek–hasat döngüleri:** Her sezon için çiçeklenme ve hasat takvimleri çıkarıldı. Sezonlar arasında döngü sayısı ve süreleri farklı olduğundan sabit bir formül yerine sezona göre dinamik hesaplama gerekti.
2. **Otomasyon:** Veri hacmi büyüdükçe Excel'de elle yapılan hesaplamalar yavaşlayıp hataya açık hâle geldi. Bunun için Excel tablolarına doğrudan uygulanabilen formülleri **Python ile otomatik üreten** bir araç geliştirildi.
3. **Eksik veriler:** Dağılımın çarpıklığına (skewness) göre doldurularak; simetrik dağılımlarda ortalama, çarpık dağılımlarda medyan.
4. **Korelasyon analizi (IBM SPSS):** Örneğin sıcaklık ile güneşlenme genel olarak güçlü pozitif korelasyon gösterse de güneşli ama serin günler de bulunduğundan, yüksek korelasyonlu değişkenler atılmadı; doğrusal olmayan ve ters yönlü ilişkileri de yansıtacak biçimde düzenlendi.
5. **Normalizasyon ve büyüme faktörü:** Değişkenler min–maks ile $`[0, 1]`$ aralığına ölçeklendi ve ağırlıklı toplamla bir **büyüme faktörü puanı** hesaplandı:

```math
\hat{x}_{i,t} = \frac{x_{i,t} - \min_t x_i}{\max_t x_i - \min_t x_i}, \qquad\qquad G_t = \sum_i w_i\, \hat{x}_{i,t}
```

<p align="center">
  <img src="docs/img/veri_seti_normalizasyon.png" width="100%" alt="Ham ve normalize edilmiş veri seti örneği">
</p>
<p align="center"><sub>Veri seti hazırlığı: ham hava durumu değişkenleri (solda) ve min–maks normalize edilmiş hâlleri (sağda)</sub></p>

## Hasat tahmin modeli

- **Modeller:** Doğrusal, polinomsal ve lojistik regresyon; farklı hiperparametrelerle (L1/L2 düzenlileştirme, polinom derecesi) aşırı öğrenmeyi önleyecek şekilde karşılaştırıldı.
- **Doğrulama:** **k-katlı çapraz doğrulama** ve eğitim/test ayrımı; R², çoklu R, MSE, MAE ve ANOVA ile değerlendirme.
- **Araçlar:** scikit-learn (`LinearRegression`, `PolynomialFeatures`, `LogisticRegression`, `cross_val_score`, `r2_score` …); eğitim CPU ve GPU'da çalışabilecek şekilde tasarlandı.
- **Dağıtım:** Eğitilen model matematiksel bir fonksiyona dönüştürülerek cihazlarda güncel verilerle anlık tahmin yapılır; yeni verilerle periyodik olarak yeniden eğitilip güncellenir.
- **Sonuç:** Hasat dönemi **±3 gün** doğrulukla tahmin edilmektedir.

## Donanım tasarımı

İki tip özel devre kartı tasarlandı: sera içi modül ve anemometrede ortak kullanılan **sensör kartı** ile **EC/TDS kartı**. Kartlarda güç giriş/çıkış portları, sensör konnektörleri ve ekran yuvaları bulunur; pasif bileşen yerleşimi elektriksel gürültüyü azaltacak ve kartı kompakt tutacak şekilde optimize edildi.

<p align="center">
  <img src="docs/img/sema_sensor_karti.png" width="70%" alt="Sensör kartı şematiği">
</p>
<p align="center">
  <img src="docs/img/pcb_sensor_3b.jpg" width="25%" alt="Sensör kartı 3B görünüm">
  <img src="docs/img/pcb_sensor_yerlesim.png" width="24%" alt="Sensör kartı PCB yerleşimi">
  <img src="docs/img/pcb_ec_metre.png" width="20%" alt="EC/TDS kartı 3B görünüm">
  <img src="docs/img/pcb_ec_metre_yerlesim.png" width="20%" alt="EC/TDS kartı PCB yerleşimi">
</p>
<p align="center"><sub>Sensör kartı şematiği · sensör kartı 3B görünüm ve PCB yerleşimi · EC/TDS kartı 3B görünüm ve PCB yerleşimi</sub></p>

**Muhafazalar:** Sera koşulları (UV, yazın yüzeyde 70 °C'ye varan sıcaklık, ilaçlama ve sulamadan gelen su, toz) için **ASA** filamentten üretildi. EC metre gövdesi suya batırılsa bile çalışacak şekilde sızdırmaz tasarlandı.

<p align="center">
  <img src="docs/img/kutu_sera_ic_cad.jpg" width="34%" alt="Sera içi sensör kutusu CAD">
  <img src="docs/img/kutu_ec_metre_cad.jpg" width="28%" alt="EC metre kutusu CAD">
  <img src="docs/img/anemometre_cad.jpg" width="30%" alt="Anemometre CAD">
</p>
<p align="center"><sub>Sera içi sensör kutusu · EC metre gövdesi · anemometre (CAD)</sub></p>

> Kaynak kodlar ticari proje kapsamında olduğu için bu depoda paylaşılmamaktadır.

---

**[Hazal Kara](https://github.com/hazalkara)**
