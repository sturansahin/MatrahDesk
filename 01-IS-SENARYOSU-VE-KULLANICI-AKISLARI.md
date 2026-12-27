# 01 — İş Senaryosu, E-Dönüşüm Kuralları ve Kullanıcı Akışları

Bu doküman, **MatrahDesk** uygulamasının ne yapacağını, hangi gerçek Türkiye muhasebe/e-dönüşüm kurallarına uyacağını ve kullanıcının hangi ekranlardan geçeceğini tanımlar.

---

## 1. Ana Kurgu (Proje Hikâyesi)

**Matrah**, Türkiye'deki KOBİ'lerin ve mali işler ekiplerinin **ön muhasebe** (cari hesaplar, ürün/hizmet, satış-alış faturaları, tahsilat/ödeme) ile **GİB e-Dönüşüm** (e-Fatura, e-Arşiv Fatura, UBL-TR XML üretimi, XSLT fatura tasarımı/görüntüleme ve zarf durum takibi) süreçlerini tek bir **Windows masaüstü uygulamasından** yönetmesini sağlayan modüler bir yazılımdır.

Gerçek GİB test ortamı mali mühür/özel entegratör sözleşmesi gerektirdiği için, projede **gerçek GİB kurallarını (UBL-TR 1.2.1 XML, XSD doğrulama, Zarf Durum Kodları 1200/1220/1300, ApplicationResponse KABUL/RED, Mükellef VKN sorgulama) birebir simüle eden bir `Mock GİB / Entegratör Motoru`** bulunur. `Adapter` deseni sayesinde yarın gerçek bir entegratör (Logo, Uyumsoft, İzibiz vb.) eklendiğinde iş katmanında tek satır değişmez.

---

## 2. Kullanıcı Rolleri (Yetkilendirme)

| Rol | Yetkileri |
|---|---|
| **Admin (Şirket Yöneticisi)** | Şirket bilgileri, kullanıcı yönetimi, fatura seri/sıra tanımları, XSLT şablon yönetimi, tüm muhasebe ve e-belge işlemleri. |
| **Accountant (Muhasebe Uzmanı)** | Cari/ürün yönetimi, fatura oluşturma/kesinleştirme, e-belge gönderimi, gelen ticari fatura Kabul/Red, tahsilat/ödeme girişi, raporlar. |
| **Viewer (Denetçi / Yönetici)** | Sadece okuma: Dashboard, cari ekstreler, fatura önizleme/PDF indirme, rapor dışa aktarım. |

---

## 3. Güncel Türkiye E-Dönüşüm Mevzuat & İş Kuralları (2026)

Projende bu gerçek kuralları uygulaman mülakatlarda "sadece kod yazmıyor, domain'i de biliyor" izlenimi verir:

1. **Belge Türü Otomatik Tespiti (Mükellef Sorgusu):**
   - Alıcının VKN/TCKN'si sistemdeki **Mock GİB e-Fatura Mükellef Listesi**'nde kayıtlıysa → Belge otomatik olarak **e-Fatura** (`TEMELFATURA` veya `TICARIFATURA`) olarak açılır.
   - Kayıtlı değilse (nihai tüketici veya e-Fatura mükellefi olmayan işletme) → Belge otomatik olarak **e-Arşiv Fatura** (`EARSIVFATURA`) olarak açılır ve `SendingType` (`ELEKTRONIK` veya `KAGIT`) seçilir.
   - *Mevzuat Notu (589 No.lu VUK Tebliği):* Bilanço esasına tabi mükellefler için kağıt fatura dönemi kapanmıştır; basit usul / işletme hesabı için 3.000 TL sınırı 31 Aralık 2026'ya kadar geçerli olup 1 Ocak 2027 itibarıyla tutara bakılmaksızın tüm faturalar e-Arşiv kapsamına girer.
2. **Fatura Numarası ve ETTN Ayrımı:**
   - **Fatura No (16 Karakter):** `3 Harf Seri + 4 Hane Yıl + 9 Hane Sıra No` (Örn: `MTR2026000000001`). Aynı seri ve yıl içinde **ardışık ve kesintisiz** olmalıdır; taslak faturalara resmi fatura numarası **atanmaz**, numara yalnızca kesinleştirme (onay) anında atomik olarak üretilir!
   - **ETTN (36 Karakter UUID):** Evrensel Tekil Tanımlama Numarası (`Guid.NewGuid()`). GİB'de tekillik denetimi fatura numarasından değil ETTN üzerinden yürür.
3. **VKN ve TCKN Kuralları:**
   - Tüzel kişiler için **10 haneli VKN** (mod-10/mod-9 checksum algoritması doğrulanır).
   - Gerçek kişiler ve şahıs işletmeleri için **11 haneli TCKN** (10. ve 11. hane checksum doğrulanır; şahıs/gerçek kişi XML'inde `cac:Person` altında `FirstName` ve `FamilyName` zorunludur).
4. **Fatura Senaryoları ve Tipleri:**
   - **Senaryolar (`ProfileID`):** `TEMELFATURA`, `TICARIFATURA`, `EARSIVFATURA`.
   - **Tipler (`InvoiceTypeCode`):** `SATIS`, `IADE`, `TEVKIFAT`, `ISTISNA`.
   - **Temel vs Ticari Farkı:**
     - `TEMELFATURA`: Alıcıya ulaştığı an (1300) kesinleşir; sistem üzerinden Kabul/Red yapılamaz.
     - `TICARIFATURA`: Alıcıya ulaştıktan sonra alıcının **8 gün içinde** `ApplicationResponse` ile **KABUL** veya **RED** dönme hakkı vardır; 8 gün içinde yanıt gelmezse otomatik kabul edilmiş sayılır.
5. **KDV, Tevkifat ve İstisna Kuralları (2026):**
   - Standart KDV oranları: `%0`, `%1`, `%10`, `%20`.
   - **KDV İstisnası:** Satırda KDV `%0` ise GİB İstisna Kodu zorunludur (örn. `301` Mal İhracatı, `351` KDV – İstisna Olmayan Diğer).
   - **Kısmi Tevkifat:** 2026 yılı itibarıyla kısmi tevkifat uygulama alt sınırı KDV dahil **12.000 TL**'dir. Bu tutarın altındaki faturada tevkifat seçilirse doğrulama zinciri uyarı/hata verir! (Örnek kodlar: `601` Yapım İşleri 4/10, `604` Yemek Servisi 5/10, `616` Diğer Hizmetler 5/10).
6. **GİB Zarf Durum Kodları (Sistem Yanıtı) vs Ticari Yanıt:**
   - `1000`: Zarf kuyruğa eklendi
   - `1100`: Zarf işleniyor
   - `1200`: Zarf başarıyla işlendi (GİB şema/schematron kontrollerini geçti)
   - `1220`: Hedeften sistem yanıtı bekleniyor *(Hata değildir; aynı ETTN ile tekrar gönderilmemelidir!)*
   - `1300`: Başarıyla tamamlandı (alıcı posta kutusuna teslim edildi)
   - `1140 / 1163 / 1195` (Hata kodları simülasyonu): Şema hatası, mükerrer ETTN hatası, geçersiz imza/mühür simülasyonu.
7. **Resmi Belge Değişmezliği (Immutability):**
   - Kesinleşmiş ve GİB'e gönderilmiş bir fatura **asla silinemez ve satırları düzenlenemez**. Düzeltme gerekiyorsa `TICARIFATURA` reddedilir, `EARSIVFATURA` iptal edilir veya yeni bir **`IADE` faturası** kesilir.

---

## 4. Uçtan Uca İş Akışları

### Akış A: Satış Faturası Kesme, E-Belge Üretme ve Gönderme

```mermaid
flowchart TD
    A["1. Yeni Fatura Oluştur (Taslak)"] --> B["2. Cari Seç (VKN/TCKN Doğrula)"]
    B --> C{"Alıcı e-Fatura<br/>Mükellefi mi?"}
    C -- "Evet" --> D["e-Fatura (TEMEL / TICARI)"]
    C -- "Hayır" --> E["e-Arşiv (EARSIVFATURA + ELEKTRONIK/KAGIT)"]
    D --> F["3. Kalemleri Ekle (Miktar, Birim, Fiyat, İskonto, KDV/Tevkifat)"]
    E --> F
    F --> G["4. Taslak Kaydet (Henüz Fatura No Yok, Cariye İşlenmez)"]
    G --> H["5. Kesinleştir (Atomic Transaction)"]
    H --> I["Sıra No Al (UPDLOCK) + ETTN Üret<br/>+ Cari Hareket İşle + Stok Düş"]
    I --> J["6. UBL-TR 1.2.1 XML Üret + XSLT Base64 Göm"]
    J --> K["7. Doğrulama Zinciri<br/>(VKN + Tutar + Tevkifat Sınırı + XSD)"]
    K -- "Hata Var" --> L["Hata Raporunu Göster (Düzeltilebilir Taslak/Hatalı Durum)"]
    K -- "Geçti" --> M["8. XSLT → HTML Önizleme / A4 PDF / Karekod"]
    M --> N["9. Mock GİB Kuyruğuna Gönder (Zarf: 1000 → 1200 → 1300)"]
    N --> O{"Senaryo = TICARI?"}
    O -- "Evet" --> P["Alıcı Yanıtı Bekleniyor (8 Gün)<br/>Mock Simülasyonla KABUL / RED"]
    O -- "Hayır" --> Q["Tamamlandı (1300)"]
```

### Akış B: Fatura Durum Makinesi (State Pattern)

```mermaid
stateDiagram-v2
    [*] --> Draft : Taslak Oluştur
    Draft --> Finalized : Kesinleştir (No + ETTN + Cari Hareket)
    Draft --> [*] : Taslağı Sil (Sadece Draft silinebilir)
    Finalized --> Queued : GİB'e Gönder
    Queued --> SentToGib : Zarf İşlendi (1200 / 1220)
    Queued --> Failed : Şema / İş Kuralı Hatası (1140)
    Failed --> Queued : Düzelt & Yeniden Kuyruğa Al
    SentToGib --> Delivered : Alıcıya Ulaştı (1300)
    Delivered --> Accepted : Ticari Kabul (ApplicationResponse) veya Temel/e-Arşiv Onay
    Delivered --> Rejected : Ticari Red (ApplicationResponse) → Ters Cari Kayıt
    Delivered --> Cancelled : e-Arşiv İptal → Ters Cari Kayıt
```

### Akış C: Gelen e-Fatura & Ticari Kabul/Red (Gelen Kutusu)

1. Kullanıcı (veya Mock GİB Simülatörü) "Gelen Kutusu Senkronize Et" butonuna basar.
2. Mock GİB servisi, dış bir tedarikçiden gelmiş gerçekçi bir **UBL-TR 1.2.1 XML** faturası indirir (veya kullanıcı bilgisayardaki yerel bir `.xml` dosyasını Electron üzerinden içeri aktarır).
3. Sistem XML'i parse eder, içine gömülü (veya varsayılan) **XSLT** ile faturayı ekranda görsel olarak açar.
4. Fatura `TICARIFATURA` ise kullanıcı **Kabul Et** veya **Reddet (sebep girerek)** aksiyonunu seçer:
   - Backend bir **UBL-TR `ApplicationResponse` XML** belgesi üretir ve Mock GİB'e iletir.
   - Kabul edilen fatura tek tıkla "Alış Faturası Olarak Muhasebeleştir" akışıyla tedarikçi carisine alacak işler ve stoğu artırır.

### Akış D: Cari Tahsilat / Ödeme ve Ekstre Mutabakatı

1. Müşteriye `12.000 TL` fatura kesildiğinde `AccountTransactions` tablosuna **Borç (Debit) = 12.000 TL** kaydı atılır.
2. Müşteri banka havalesi ile `7.000 TL` ödediğinde kullanıcı **Tahsilat Ekle** ekranından ödeme kaydı girer → **Alacak (Credit) = 7.000 TL** işlenir.
3. Cari bakiye anlık olarak `5.000 TL Borçlu` görünür; ilgili faturanın ödeme durumu `PartiallyPaid` olur.
4. Kullanıcı **Cari Ekstre** ekranında tarih aralığı seçip yürüyen bakiye (running balance) listesini inceler ve Electron üzerinden tek tıkla A4 PDF/Excel olarak kaydeder.

---

## 5. Masaüstü Uygulamasına Özel Gerçekçi Özellikler (Electron Değer Katmanı)

Sadece "web sitesini pencereye sarmak" yerine masaüstü uygulaması olmasının gerçek nedenleri:

1. **Tek Tıkla Sessiz A4 PDF Çıktısı & Doğrudan Yazdırma:** XSLT ile üretilmiş HTML fatura, Electron'un gizli `BrowserWindow`'unda açılıp `printToPDF()` ile kusursuz A4 PDF olarak kullanıcının seçtiği Windows klasörüne kaydedilir.
2. **Yerel XML/XSLT Görüntüleyici (Sürükle-Bırak Aracı):** Muhasebecilerin en çok ihtiyaç duyduğu araç! Bilgisayardaki herhangi bir GİB `.xml` e-fatura dosyasını pencereye sürükleyip bırakınca (veya "Dosya Aç" diyerek seçince) içindeki Base64 gömülü XSLT çıkarılır ve anında fatura önizlemesi gösterilir.
3. **Canlı XSLT Tasarım Editörü (Logo / Unvan / IBAN Özelleştirme):** Kullanıcı şirket logosunu (PNG/SVG), banka IBAN bilgisini veya özel XSLT dosyasını seçer; örnek bir fatura XML'i üzerinde anlık HTML önizlemesini görerek kaydeder.
4. **Toplu Arşiv Dışa Aktarım (ZIP / Yerel Klasör):** Seçilen ayın tüm faturalarının `.xml` + `.pdf` kopyalarını doğrudan kullanıcının seçtiği yerel Windows klasörüne düzenli klasör yapısıyla (`2026/12/MTR2026000000001.xml` + `.pdf`) kaydeder.
5. **Masaüstü Bildirimleri:** Arka plandaki kuyruk çalışanı (Background Worker) bir zarfın durumunu `1300` veya `KABUL/RED` yaptığında Windows native bildirimi gösterilir.

---

## 6. Ekran Envanteri

### A. Masaüstü Uygulaması (Angular 22 + Electron — `matrah-desktop`)

| # | Ekran | Ana Bileşenler ve İşlev |
|---|---|---|
| 1 | **Giriş & Şirket Seçimi** | JWT login, "Beni Hatırla" (Electron `safeStorage` şifreli token), çoklu şirket seçici, API bağlantı durumu göstergesi. |
| 2 | **Dashboard (Özet Panel)** | Aylık satış/alış cirosu, ödenecek/alınacak KDV özeti, vadesi geçmiş faturalar, bekleyen GİB zarfları, 6 aylık grafik. |
| 3 | **Cari Hesaplar** | Filtrelenebilir veri tablosu (Müşteri/Tedarikçi/Bakiye), Yeni Cari modal/sayfası (canlı VKN/TCKN checksum doğrulama + Mock GİB mükellef etiketi). |
| 4 | **Cari Detay & Ekstre** | Tarih aralıklı borç/alacak/yürüyen bakiye ekstresi, hızlı tahsilat/ödeme, PDF/Excel dışa aktarım. |
| 5 | **Ürün & Hizmet Kartları** | Stok kodu, UN/ECE birim kodu (`C62`, `KGM`...), varsayılan KDV oranı, satış/alış fiyatı, stok miktarı ve stok hareket geçmişi. |
| 6 | **Fatura Listesi (Giden)** | Durum rozetleri (Taslak, 1200, 1300, Kabul, Red, İptal), senaryo filtresi, toplu GİB gönderimi, toplu XML/PDF dışa aktarım. |
| 7 | **Fatura Oluştur / Düzenle** | Dinamik satır ekleme (Reactive Forms), satır bazlı iskonto/KDV/tevkifat/istisna seçimi, anlık matrah/KDV/ödenecek tutar özeti, taslak kaydet / kesinleştir. |
| 8 | **Fatura Önizleme & E-Belge Detay** | Sekmeli yapı: (1) **XSLT Fatura Görünümü** (Karekodlu A4 önizleme + PDF Kaydet + Yazdır), (2) **Ham UBL-TR XML** (syntax highlighted + XML İndir + XSD Doğrula), (3) **Zarf & Durum Geçmişi** (Log zaman çizelgesi + Mock GİB Durum İlerletme). |
| 9 | **Gelen e-Faturalar (Gelen Kutusu)** | Mock GİB'den gelen faturalar, XSLT önizleme, 8 gün kalan süre sayacı, Ticari **Kabul / Red** (`ApplicationResponse`), alış faturasına dönüştürme. |
| 10 | **Kasa / Banka & Tahsilatlar** | Gelen tahsilatlar, yapılan ödemeler, faturaya eşleştirme. |
| 11 | **XSLT Şablon & Yerel XML Aracı** | Şirket XSLT şablonları, logo/IBAN ekleme, bilgisayardan yerel `.xml` dosyası açıp anında görüntüleme. |
| 12 | **Ayarlar** | Şirket profili (VKN, vergi dairesi, MERSİS), fatura seri/sıra tanımları (`MTR`, `EAR`), kullanıcı rolleri, Mock GİB simülasyon ayarları. |

### B. Mobil Uygulama (Flutter — `matrah-mobile` — Faz 4)

Mobil uygulama bilerek **odaklı ve yönetici/saha dostu** tutulur (kimse telefondan XSLT düzenlemez):
1. **Giriş Ekranı** (JWT + secure storage)
2. **Özet Dashboard** (Aylık ciro, tahsilat bekleyenler, bekleyen onaylar)
3. **Cari Listesi & Bakiye / Ekstre** (Hızlı arama, telefon/adres, son hareketler)
4. **Fatura Listesi & Görsel Önizleme** (XSLT HTML WebView veya PDF paylaşma)
5. **Gelen Ticari Fatura Onay Merkezi** (Tek dokunuşla **Kabul / Red** + sebep girişi)
