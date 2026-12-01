# National Problem Map (NPM) - GovTech v6.0 Command Center Edition
### Kamu, Belediye ve Akıllı Şehir Saha Komuta Merkezi Platformu

Belediyeler, valilikler, bakanlıklar ve akıllı şehir koordinasyon merkezleri (AKOM, UKOME, Çevre & Fen İşleri) için geliştirilmiş yeni nesil **Kentsel Risk Analizi, Gerçek Zamanlı Saha Filo Takibi, AI Önceliklendirme ve Şeffaf Problem Yönetim Platformu**.

---

## 🌟 GovTech v6.0 ile Eklenen Yeni Komuta Merkezi Özellikleri

### 1. 🛰️ Sorunsuz Doğrudan Harita Altlıkları (Direct Tile URLs)
* **Karanlık Mod (CartoDB Dark Matter):** Herhangi bir API anahtarı veya kısıtlama gerektirmeden doğrudan `https://{s}.basemaps.cartocdn.com/dark_all/{z}/{x}/{y}.png` altlığı üzerinden yüksek performansla yüklenir.
* **Sokak / Kadastro (OSM Standard):** Doğrudan `https://tile.openstreetmap.org/{z}/{x}/{y}.png` üzerinden kararlı ve hızlı çalışır.
* **Yüksek Çözünürlüklü Uydu (Esri World Imagery):** Saha ve zemin analizi için yüksek çözünürlüklü uydu görüntüsü.

### 2. 🚛 Canlı Saha Ekipleri & Araç Filosu Takibi (Live Fleet Tracking)
* Harita HUD panelindeki **"Saha Ekipleri (Filo)"** butonu ile aktif/deaktif edilebilir.
* Harita üzerinde hareketli ve neon darbeli animasyona (`fleetPulse`) sahip belediye araçları:
  * **35 FEN 102** - Fen İşleri Asfalt Timi *(Müdahalede)*
  * **35 IZS 405** - İZSU Kanal & Vidanjör Ekibi *(Görevde)*
  * **35 TED 88** - TEDAŞ Yüksek Gerilim & Arıza *(Müsait)*
  * **35 ZBT 12** - Zabıta Motorize Denetim Timi *(Devriyede)*
  * **35 AFD 99** - AFAD Kriz Müdahale & Arama-Kurtarma *(Acil Sevk Edildi)*
  * **34 IBB 201** - İBB Yol Bakım Aracı *(Müdahalede - İstanbul)*
  * **06 ABB 505** - ABB Fen İşleri Mobil Ekip *(Görevde - Ankara)*
  * **35 CEV 08** - Çevre Koruma Sıfır Atık Mobil *(Görevde)*
* Her araca tıklandığında personel sayısı, canlı hız, telsiz kanalı ve görev detaylarını içeren telemetri popup'ı açılır.

### 3. 📍 Canlı GPS Konum Bulucu & Yakınlık Radar Çemberi
* Tek tıkla kullanıcının anlık konumunu alma (`navigator.geolocation`).
* **1 km, 3 km ve 5 km** yarıçaplı dinamik neon radar çemberi çizimi.
* Haritadaki tüm vakaları sadece seçili yarıçap içindekilerle otomatik filtreleme.

### 4. ⚡ Hızlı Bölge Atlama Menüsü (Region Quick Jump)
* Üst bardaki hızlı bölge seçicisi ile tek tıkla hedef kente/ilçeye akıcı animasyonla uçma (`flyTo`):
  * **Tümü (Türkiye)**, **İzmir Geneli**, **Konak / Alsancak**, **Bornova**, **Karşıyaka**, **İstanbul**, **Ankara**.

### 5. 🤖 Yapay Zeka Kentsel Risk & Acil Müdahale Önerisi (AI Priority Engine)
* Her vaka için aciliyet derecesi, SLA süresi ve topluluk destek oylarını harmanlayarak 100 üzerinden dinamik bir **"AI Öncelik Skoru"** hesaplar.
* Sol akış panelinin en üstünde en kritik 3 vakayı içeren **"AI Acil Müdahale Önerisi"** şeridi yer alır. Tıklandığında doğrudan ilgili vakaya odaklanır.

### 6. 💬 Saha Denetim Notları & Vatandaş Geri Bildirim Akışı (Audit & Comment Feed)
* Harita pin popup'larında ve vaka detaylarında kronolojik durum güncellemeleri.
* Hem vatandaşlar (*"Ekipler az önce geldi"*, *"Sorun devam ediyor"*) hem de kurum yetkilileri (*"Fen İşleri ekibi sahaya ulaştı"*) anlık not bırakabilir.
* Her vaka kartında toplam geri bildirim sayısı rozeti görüntülenir.

### 7. 📈 Zenginleştirilmiş Executive Dashboard (Yönetici Özeti)
* **3 Farklı Dinamik Grafik:**
  1. Daire Başkanlıkları Açık İş Dağılımı (Bar Chart)
  2. Kategori Bazlı Sorun Oranları (Doughnut Chart)
  3. **Haftalık Vaka & Çözüm Trendi (Line Chart)**
* **En Kritik / Acil Müdahale Bekleyen Top 5 Vaka Tablosu:** Doğrudan tıklanabilir satırlarla haritada vakaya odaklanma.
* **Dinamik Gerçek Ortalama Çözüm Süresi:** `resolvedAt` ve `createdAt` zaman farklarından milisaniye hassasiyetinde hesaplanan canlı süre.

### 8. 📷 Cihazdan Fotoğraf Yükleme (File Input -> Base64) & Önizleme
* Yeni vaka bildiriminde ve yetkili iş emri onayında URL girmenin yanı sıra **cihazdan (kamera/galeri) doğrudan fotoğraf seçebilme**.
* Yüklenen görselin formda anlık küçük önizlemesi (thumbnail preview).

### 9. 📐 Gelişmiş Çoklu Nokta Poligon Analizi (3+ Sınırsız Köşe)
* Kullanıcı harita üzerinde dilediği sayıda köşe noktası tıklayarak mahalle veya sokak sınırını çizebilir.
* **"Alanı Tamamla / Analiz Et"** butonuyla poligon kapatılır ve sadece o alandaki sorunlar filtrelenir.

### 10. 🔄 Demo Verilerini Sıfırla (Fabrika Ayarları)
* Sunum ve testler sonrasında tek tıkla başlangıçtaki 25 zengin veriye geri dönme butonu (CBS & Veri sekmesinde).

---

## 🏛️ Temel GovTech Modülleri

1. **Vatandaş / Yetkili Mod Değiştirici (Role Switcher):** Güvenli mod geçişi, birim sevkleri ve iş emri yönetimi (`WO-2026-XXXX`).
2. **Otomatik Birim Yönlendirmesi (Routing Matrix):** Fen İşleri, UKOME, Çevre Koruma, TEDAŞ, AFAD vb. daire başkanlıklarına otomatik yönlendirme ve dinamik iş yükü sayaçları.
3. **Canlı SLA Sayacı & Gecikme Alarmları:** Kritik sorunlar için 24 saat, orta sorunlar için 72 saat sınırı. Süresi aşan vakalarda kırmızı neon alarm.
4. **Resmi Brifing Raporu (A4 Print / PDF):** T.C. antetli, protokol numaralı, imzalı resmi brifing raporu.
5. **CBS (GIS) Dışa/İçe Aktarım:** ArcGIS, QGIS ve Netcad uyumlu GeoJSON, CSV ve JSON desteği.
6. **Öncesi / Sonrası (Before & After) Karşılaştırma:** Çözülen vakalarda interaktif fotoğraf kaydırıcısı (slider).
7. **Mükerrer Bildirim Önleyici:** 60 metre yarıçapında aynı kategorideki açık vakaları tespit edip mükerrer kaydı engelleyen bildirim motoru.
8. **Duyarlı Komuta Merkezi Arayüzü (Responsive Drawer):** Mobil ve tablet ekranlarda haritayı kapatmayan açılır/kapanır çekmece menüsü.

---

## 🚀 Çalıştırma

Projeyi çalıştırmak için hiçbir bağımlılık kurmanıza, Node.js çalıştırmanıza veya yerel sunucu başlatmanıza gerek yoktur:

1. [`index.html`](file:///C:/Users/PC/.gemini/antigravity/scratch/global-problem-map-govtech/index.html) dosyasına çift tıklayarak herhangi bir modern web tarayıcısında (Chrome, Edge, Firefox, Safari) açabilirsiniz.
2. Tüm harita motorları ve kütüphaneler güvenilir CDN'ler üzerinden anında yüklenir.
