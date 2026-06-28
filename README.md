# BY Invest · B2B Entegre Takvim ve Görev Yönetim Modülü

Bu proje, Gayrimenkul Yatırım Danışmanlığı (GYD) ofislerinin B2B sistemlerine entegre edilmek üzere tasarlanmış, **Monday.com** esintili, çok amaçlı ve akıllı bir takvim modülüdür. 

Sıradan yapılacaklar (To-Do) listelerinden farklı olarak, doğrudan gayrimenkul brokerlarının ve ofis yöneticilerinin günlük saha ve ofis operasyonlarını yönetebilecekleri şekilde özelleştirilmiştir.

---

## 🚀 Öne Çıkan Özellikler

### 1. 👥 Çift Rol Yönetimi (Broker & Yönetici)
Sol menüdeki geçiş butonu yardımıyla sistem iki farklı arayüz ve yetki modeline bürünür:
*   **Broker Modu:** Danışmanlar sadece kendi randevularını ve görevlerini görür, yeni etkinlik ekleyebilir, mevcut işlerini güncelleyebilir veya silebilir.
*   **Yönetici (Manager) Modu:** Ofis sahibi veya yöneticisi, hangi brokerın ne durumda olduğunu izleyebilir. Sol tarafta aktif olan brokerların listesini görür ve çoklu seçim kutularıyla (checkbox) kimlerin takvimini genel takvimde bir arada görmek istediğini filtreler. Güvenlik gereği yönetici, brokerların takvimlerini düzenleyemez, sadece izleyebilir.

### 2. 📊 Yönetici için İş Yükü Analizi (Workload Analysis)
*   Yönetici modunda sağ panelde aktif olan **"İş Yükü Analizi"** bölümü bulunur.
*   Bu bölümde her brokerın o ayki toplam etkinlik sayısı hesaplanır ve en yoğun broker referans alınarak renkli ilerleme çubukları çizilir:
    *   🟢 **Düşük Yoğunluk (%0 - %40):** Müsait durumda olan veya daha az saha faaliyeti yürüten brokerlar.
    *   🟡 **Normal Yoğunluk (%41 - %70):** Dengeli iş yüküne sahip brokerlar.
    *   🔴 **Yüksek Yoğunluk (%71 - %100):** Çok fazla saha faaliyeti veya tapu işlemi yürüten yoğun brokerlar.

### 3. ✅ Göreve Özel Dinamik Kontrol Listesi (Checklist)
*   Etkinliklerin detayına tıklandığında açılan panelde, **etkinliğin türüne göre otomatik hazırlık listesi** yüklenir.
*   Örnek görev kontrol listeleri:
    *   **Yer Gösterimi (Showing):** Anahtar alma, evrakları hazırlama, portföy broşürünü basma, konumu müşteriye gönderme, teyit araması yapma.
    *   **Tapu Randevusu:** DASK poliçesi teyidi, belediye rayiç bedeli kontrolü, vekaletname ve değerleme raporu durum kontrolü.
    *   **Sözleşme:** Taslak hazırlığı, hukuk onayı, imza randevusu teyidi.
*   Broker checklist maddelerini tamamladıkça tepedeki **yüzdelik bar** dinamik olarak ilerler ve tüm maddeler bittiğinde yeşile döner.

### 4. 👤 Müşteri Takibi ve Yolculuk Zaman Çizelgesi (Client Journey Timeline)
*   Takvim arayüzünün sağ üst köşesinde yer alan **"Tüm Müşteriler"** seçeneğinden bir müşteri (Örn: *Ahmet Yılmaz*) seçildiğinde:
    *   Takvim otomatik olarak filtrelenerek sadece o müşteriye ait geçmiş ve gelecek aktiviteleri gösterir.
    *   Sayfa üstünde o müşterinin **Gayrimenkul Yolculuğu** (`İlk Arama` ➔ `Yer Gösterimi` ➔ `Teklif` ➔ `Pazarlık` ➔ `Tapu`) aşama aşama tarihleriyle birlikte görsel bir akış şeridi (Timeline) olarak çizilir.

### 5. 🌤️ Akıllı Hava Durumu Entegrasyonu (Weather-Aware Scheduling)
*   Dış mekan faaliyetlerinin (Yer Gösterimi, Portföy Fotoğraf Çekimi gibi) aksamaması için takvim günlerine ait simüle edilmiş hava durumu verileri entegre edilmiştir.
*   **Aylık Görünüm:** Dış mekan görevi olan günlerin hücre köşesinde küçük bir hava durumu badge'i (☀️ 34° veya 🌧️ 22°) görünür.
*   **Detay Paneli:** Görev detaylarında detaylı hava kartı ve broker için pratik öneriler yer alır (Örn: *"Şemsiye alın! Dış gösterim zor olabilir"* veya *"Sıcak hava! Su bulundurun"*).

---

## 🛠️ Teknik Altyapı ve UI Tasarımı

*   **HTML5 & Vanilla Javascript:** Herhangi bir dış framework (React, Vue vb.) bağımlılığı olmadan, doğrudan B2B projenizin iframe veya modül yapısına gömülebilir durumdadır.
*   **Vanilla CSS (Monday.com Palette):** Monday.com'un canlı renk paleti, yuvarlatılmış köşeleri (`--r: 8px`), gölge derinlikleri ve geçiş efektleri baz alınmıştır.
*   **Tabler Icons:** Modern web tasarımlarında sıklıkla tercih edilen temiz vektörel ikon seti kullanılmıştır.
*   **Keyboard Shortcuts:** Modaller ve detay panelleri `ESC` tuşuyla pratik şekilde kapatılabilir.

---

## 📂 Dosya Yapısı

Proje tek bir taşınabilir dosyadan oluşmaktadır:
*   `index.html`: Tüm HTML yapısı, modern CSS tasarımları ve interaktif Javascript fonksiyonları tek bir dosyada optimize edilmiştir.
