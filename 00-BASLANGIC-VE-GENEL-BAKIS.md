# MatrahDesk — Ön Muhasebe & E-Dönüşüm Masaüstü Platformu

> **Proje Adı:** **Matrah** *(Klasör/Masaüstü Sürümü: **MatrahDesk**)*  
> **Hedef Sektör:** Türkiye ERP, Ön Muhasebe ve E-Dönüşüm firmaları (Logo Yazılım, Uyumsoft, Mikro, Sovos/Foriba, QNB eFinans, EDM, Paraşüt vb.)  
> **Mimari:** 3 Ayrı Repository — **.NET 10 Web API (MSSQL)** + **Angular 22 + Electron Masaüstü Uygulaması** + **Flutter Mobil Uygulama**  
> **Plan Tarihi:** Aralık 2026

---

## 1. Bu Proje Neden CV'de Çok Güçlü Durur?

Türkiye'de kurumsal `.NET + Angular + MSSQL` ilanlarının çok büyük bir kısmı ERP, ön muhasebe, faturalama, finans ve GİB e-dönüşüm ekosistemindedir. İşe alım yapan teknik ekiplerin karşısına her gün aynı "To-Do", "E-Ticaret Sepeti" veya "Kütüphane CRUD" projeleri gelir.

**MatrahDesk** ise seni doğrudan sektörün gerçek problemlerini çözmüş bir aday konumuna taşır:

1. **Gerçek Türkiye E-Dönüşüm Standartları:** GİB **UBL-TR 1.2.1** XML üretimi, **XSD şema doğrulama**, **XSLT 1.0 → HTML/PDF fatura görselleştirme**, **GİB Karekod (QR JSON)**, 16 haneli ardışık fatura numarası, 36 karakterli **ETTN (UUID)**, VKN/TCKN doğrulama algoritması, **Temel / Ticari / e-Arşiv** senaryoları ve `ApplicationResponse` (Kabul/Red) akışı.
2. **Gerçek Muhasebe & MSSQL Disiplini:** Satır + KDV + Tevkifat + İskonto hesaplaması (`decimal(18,2)` ve `MidpointRounding.AwayFromZero` kuruş dengeleme), `WITH (UPDLOCK, HOLDLOCK)` ile yarış durumu (race condition) olmadan ardışık fatura numarası üretimi, tek transaction içinde fatura + cari hareket + stok düşümü.
3. **Kurumsal Mimari & Klasik Design Pattern'ler:** Zorlama değil, e-dönüşümün doğasından gelen **Repository + Unit of Work, Factory, Builder, Strategy, Chain of Responsibility, State, Adapter, Decorator** desenleri.
4. **Masaüstü Mühendisliği (Angular + Electron):** Hem Yalçın'ın önerdiği `.NET + Angular` yığınını bozmadan uygular hem de gerçek bir Windows `.exe` masaüstü uygulaması (native dosya kaydetme/açma, gizli `BrowserWindow` ile A4 PDF üretimi, dışarıdan `.xml` sürükle-bırak fatura görüntüleme, özel `matrah://` protokolü) geliştirmeni sağlar.
5. **Profesyonel Mühendislik Süreci:** Ayrı repolar (`matrah-api`, `matrah-desktop`, `matrah-mobile`), baştan sona **Git Flow** branch/PR/tag geçmişi, birim ve entegrasyon testleri, temiz mimari dokümantasyon.

---

## 2. Sıfırdan Başlayanlar İçin Zihinsel Model

SQL ve Git biliyorsun; `.NET`, `Angular` ve `Masaüstü (Electron)` tarafı yeni. Kod yazmadan önce her parçanın tam olarak ne yaptığını tek bakışta oturtalım:

| Parça | Ne İşe Yarar? | Gerçek Hayattan Benzetme |
|---|---|---|
| **MSSQL (SQL Server)** | Tüm şirket, cari, stok, fatura, cari hareket ve XML/XSLT kayıtlarını saklayan veritabanı. | Şirketin kilitli ana arşivi ve kasası. |
| **.NET 10 Web API (C#)** | Veritabanıyla konuşan, KDV/Tevkifat hesaplayan, UBL-TR XML üreten, XSLT'yi HTML'e çeviren ve dış dünyaya JSON REST servisleri açan arka plan motoru. | Muhasebe departmanının beyni ve kural denetçisi. |
| **EF Core 10 (ORM)** | C# sınıflarını SQL tablolarına, LINQ sorgularını T-SQL'e çeviren köprü. SQL bildiğin için EF Core'un ürettiği sorguları denetlemek senin için büyük avantaj olacak. | C# ile SQL Server arasındaki tercüman. |
| **Angular 22 (TypeScript)** | Kullanıcının gördüğü ekranlar (tablolar, fatura kesme formu, cari ekstre, grafikler). Kendi başına veritabanına bağlanmaz; sadece `.NET API`'ye HTTP istek atar. | Kullanıcının önündeki çalışma masası ve ekranlar. |
| **Electron (Masaüstü Kabuğu)** | Angular arayüzünü Chrome benzeri yerleşik bir pencerede çalıştırıp Windows `.exe` masaüstü uygulamasına dönüştürür. Dosya sistemi, PDF yazdırma, sistem tepsisi gibi masaüstü yetkilerini güvenli köprüyle (`preload`) Angular'a verir. | Ekranı saran Windows uygulaması kasası ve işletim sistemi bağlantısı. |
| **Flutter (Mobil — Faz 4)** | Aynı `.NET API`'ye bağlanan cep telefonu uygulaması. Yeni bir backend yazmazsın; hazır API'yi mobilde tüketirsin. | Patronun/saha ekibinin cebindeki özet kumanda. |

---

## 3. Sistem Mimarisi ve 3 Ayrı Repo Yapısı

```mermaid
flowchart LR
    subgraph DesktopRepo["Repo 2: matrah-desktop (Windows .exe)"]
        ANG["Angular 22 UI<br/>(Signals, Standalone, Material)"]
        PRE["Electron Preload Bridge<br/>(contextBridge - Güvenli IPC)"]
        MAIN["Electron Main Process<br/>(printToPDF, File Dialog, matrah://)"]
        ANG <--> PRE <--> MAIN
    end

    subgraph MobileRepo["Repo 3: matrah-mobile (Faz 4)"]
        FLU["Flutter 3.50+ / Dart 3<br/>(Riverpod/Cubit + Dio)"]
    end

    subgraph BackendRepo["Repo 1: matrah-api (.NET 10 LTS)"]
        API["Matrah.Api<br/>(Controllers, JWT, Scalar OpenAPI)"]
        APP["Matrah.Application<br/>(Servisler, Validation, Pattern'ler)"]
        DOM["Matrah.Domain<br/>(Entities, ValueObjects, State)"]
        INF["Matrah.Infrastructure<br/>(EF Core 10, UBL-TR XML, XSLT, Mock GİB)"]
        API --> APP --> DOM
        INF --> APP
        INF --> DOM
    end

    DB[("Microsoft SQL Server<br/>(MatrahDb - Turkish_CI_AS)")]

    ANG -- "HTTPS / JSON (JWT)" --> API
    FLU -- "HTTPS / JSON (JWT)" --> API
    INF -- "EF Core 10 + Raw SQL (UPDLOCK)" --> DB
```

### Neden 3 Ayrı Repository?
- `matrah-api` → Backend (.NET 10 Web API + xUnit Testleri + GİB XSD/XSLT şablonları)
- `matrah-desktop` → Masaüstü İstemcisi (Angular 22 + Electron + `electron-builder` NSIS `.exe` kurulumu)
- `matrah-mobile` → Mobil İstemci (Flutter — Faz 4'te eklenir)

Her reponun bağımsız **Git Flow** geçmişi, kendi `README.md` dosyası, kendi sürüm etiketleri (`v0.1.0`, `v1.0.0`) ve kendi sorumluluğu olur. Bu yapı kurumsal takımlardaki gerçek geliştirme düzeniyle birebir aynıdır.

---

## 4. 2026 Güncel Teknoloji Yığını (Doğrulanmış Sürümler)

| Katman | Teknoloji | Önerilen Sürüm (Aralık 2026) | Neden Bu Seçim? |
|---|---|---|---|
| **Backend Runtime** | .NET SDK | **.NET 10 LTS** (Destek: Kasım 2028) | En güncel uzun süreli destekli (LTS) kurumsal .NET sürümü. |
| **ORM & Veri Erişimi** | Entity Framework Core | **EF Core 10** (`Microsoft.EntityFrameworkCore.SqlServer`) | .NET 10 ile uyumlu; gerektiğinde ham T-SQL (`UPDLOCK`) ile hibrit kullanım. |
| **Veritabanı** | Microsoft SQL Server | **SQL Server 2025 Express** (veya LocalDB) + **SSMS 21/22** | Türkiye'de Logo, Mikro ve kurumsal .NET projelerinin bir numaralı standardı. |
| **API Dokümantasyonu** | OpenAPI + Scalar | `Microsoft.AspNetCore.OpenApi` + `Scalar.AspNetCore` | .NET 9/10'da varsayılan Swashbuckle kaldırıldı; modern standart OpenAPI + Scalar'dır. |
| **XML / XSLT / QR** | .NET BCL + QRCoder | `System.Xml`, `XslCompiledTransform`, `XmlSchemaSet`, `QRCoder` (`SvgQRCode`) | Platform bağımsız, güvenli (`XsltSettings.Default`) GİB XML/XSLT/Karekod işleme. |
| **Frontend Framework** | Angular | **Angular 22** (Standalone, Signals, Zoneless, `@if`/`@for`) | Güncel aktif destekli Angular sürümü; modern Signals mimarisi. |
| **UI Bileşen Kütüphanesi** | Angular Material 22 + Tailwind *(veya PrimeNG)* | **Angular Material 22** (MIT) | Resmi Angular ekibi kütüphanesi, sıfır lisans kısıtı. *(Not: PrimeNG kurumsal ERP'lerde yaygındır ancak v22 ile PrimeUI lisans modeline geçtiği için portföyde Angular Material 22 daha sorunsuzdur.)* |
| **Masaüstü Kabuğu** | Electron + esbuild + electron-builder | **Electron (Latest Stable)** + **Node.js 26 LTS** (min 22.22.3+) | Gizli `BrowserWindow.printToPDF()` ile XSLT HTML → A4 PDF dönüşümü, `safeStorage` (Windows DPAPI) ve Windows NSIS `.exe` paketlemede rakipsiz. |
| **Mobil (Faz 4)** | Flutter | **Flutter 3.50+ / Dart 3.14+** (Riverpod veya Cubit + Dio) | Yalçın'ın belirttiği mobil teknoloji; tek kod tabanıyla Android/iOS. |

---

## 5. Bu Klasördeki Plan Dosyaları (Okuma Sırası)

Planları tek bir devasa dosyada boğmamak için 7 modüler dokümana böldük. Sırasıyla ilerle:

1. **`00-BASLANGIC-VE-GENEL-BAKIS.md`** *(Şu an okuduğun dosya)* — Büyük resim, zihinsel model, teknoloji kararları.
2. **`01-IS-SENARYOSU-VE-KULLANICI-AKISLARI.md`** — Tüm iş kuralları, muhasebe/e-dönüşüm senaryoları, 2026 GİB mevzuatı ve ekran listesi.
3. **`02-VERITABANI-TASARIMI-MSSQL.md`** — Tam MSSQL ERD şeması, tablo/kolon/index tasarımları, ardışık fatura numarası kilitleme (`UPDLOCK`), kuruş yuvarlama ve seed kod listeleri.
4. **`03-BACKEND-MIMARISI-DOTNET-VE-PATTERN.md`** — .NET 10 başlangıç rehberi, 4+1 katmanlı proje yapısı, 9 klasik Design Pattern uygulaması ve REST API sözleşmesi.
5. **`04-UBL-TR-XML-VE-XSLT-REHBERI.md`** — GİB UBL-TR 1.2.1 XML şeması, XSLT 1.0 → HTML dönüşümü, GİB Karekod JSON, XXE güvenliği, XSD doğrulama ve C# kod iskeletleri.
6. **`05-MASAUSTU-ANGULAR-ELECTRON-VE-MOBIL-FLUTTER.md`** — Angular 22 temelleri, Electron güvenli IPC & `matrah://` protokolü, XSLT önizleme/PDF çıktısı, `.exe` paketleme ve Faz 4 Flutter mimarisi.
7. **`06-FAZLI-UYGULAMA-PLANI-GIT-FLOW-VE-KURULUM.md`** — Windows kurulum adımları, 3 repo için Git Flow komutları, Faz 0–5 görev listesi, ısınma egzersizleri ve Logo/kurumsal mülakat hazırlık rehberi.
