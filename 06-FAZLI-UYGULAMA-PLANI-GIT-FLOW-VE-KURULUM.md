# 06 — Fazlı Uygulama Planı, Git Flow, Kurulum ve Mülakat Rehberi

Bu doküman, sıfırdan adım adım kurulum, **3 repo için Git Flow çalışma düzeni**, **Faz 0 → Faz 5** görev listesi ve **Logo / Uyumsoft / Mikro** başvuruları için CV & mülakat hazırlık planını içerir.

---

## 1. Windows Geliştirme Ortamı Kurulum Kontrol Listesi (2026)

Kodlamaya başlamadan önce aşağıdaki araçları sırayla kur ve doğrulama komutlarını çalıştır:

| # | Araç | Sürüm / Tercih | Doğrulama Komutu |
|---|---|---|---|
| 1 | **.NET 10 SDK (LTS)** | `.NET 10.x` | `dotnet --version` |
| 2 | **Backend IDE** | **Visual Studio 2026 Community** *(ASP.NET workload)* veya **VS Code + C# Dev Kit** | Visual Studio / VS Code açılışı |
| 3 | **EF Core CLI** | Global tool | `dotnet tool install --global dotnet-ef` → `dotnet ef --version` |
| 4 | **SQL Server (MSSQL)** | **SQL Server 2025 Express** (veya VS ile gelen **LocalDB**) | `sqlcmd -S .\SQLEXPRESS -Q "SELECT @@VERSION"` |
| 5 | **Veritabanı Aracı** | **SSMS 21 veya 22** (64-bit) | SSMS ile `.\SQLEXPRESS` veya `(localdb)\mssqllocaldb` bağlantısı |
| 6 | **Node.js (LTS)** | **Node.js 26 LTS** (veya min `22.22.3+`) | `node -v` ve `npm -v` |
| 7 | **Angular CLI** | **Angular CLI 22** (`npm i -g @angular/cli@22`) | `ng version` |
| 8 | **Git & GitHub CLI** | Güncel sürüm | `git --version` ve `gh --version` |
| 9 | **GİB UBL-TR Paketi** | `ebelge.gib.gov.tr` → UBL-TR Paketi (XSD & örnek XSLT/XML) | Klasöre çıkarılmış `xsdrt/` |
| 10 | *(Faz 4'te)* **Flutter SDK** | **Flutter 3.50+** + Android Studio / Emülatör | `flutter doctor` |

---

## 2. İlk Hafta Isınma (Mini Sandbox — Boğulmadan Öğrenme)

`.NET` ve `Angular` yeni olduğu için doğrudan ana projeye dalmadan önce **3–5 günlük küçük bir ısınma** yap (bu denemeleri ayrı geçici bir klasörde yapıp sonra ana repolara temiz başla):
- **Gün 1–2 (.NET 10 + MSSQL):** `dotnet new webapi` ile tek tabloluk (`Account`) küçük bir API yaz, EF Core migration ile MSSQL'e tablo bas, `/scalar/v1` ekranından `GET/POST` test et.
- **Gün 3–4 (Angular 22):** `ng new` ile basit bir uygulama aç; `signal()`, `@for`, `HttpClient` ile dünkü `.NET API`'den listeyi ekrana basıp formdan yeni kayıt ekle.
- **Gün 5 (Electron):** Aynı küçük Angular çıktısını bir Electron `BrowserWindow` içinde aç ve tek bir IPC butonuyla Windows "Kaydet" penceresi açtır.

Bu 5 gün bittiğinde tüm büyük resim kafanda tamamen oturmuş olacak!

---

## 3. Git Flow Uygulama Disiplini (3 Repo İçin)

Her repo (`matrah-api`, `matrah-desktop`, `matrah-mobile`) için aynı profesyonel Git Flow akışı uygulanır:

```text
main        ────●───────────────────●────────────────────●──── (Sadece tag'li sürümler: v0.1.0, v0.2.0, v1.0.0)
               /                   /                    /
release/*     /             ●─────●              ●─────●
             /             /                    /
develop     ●───●───●───●───●───●───●───●───●───●───●───●──── (Aktif entegrasyon dalı)
                 \     /         \     /
feature/*         ●───●           ●───●                        (Her görev kendi dalında + PR ile merge!)
```

### Günlük Çalışma Komutları
```powershell
# 1. Yeni görev başlarken her zaman güncel develop'tan dal aç
git checkout develop
git pull origin develop
git checkout -b feature/vkn-tckn-validation

# 2. Anlamlı Conventional Commits ile küçük parçalar halinde commit at
git commit -m "feat(domain): add VKN 10-digit and TCKN 11-digit checksum validators"
git commit -m "test(domain): cover valid and edge-case VKN/TCKN inputs"

# 3. GitHub'a gönder ve kendine Pull Request aç (develop hedefli!)
git push -u origin feature/vkn-tckn-validation
gh pr create --base develop --title "feat: VKN/TCKN doğrulama algoritması" --body "Mod-10/Mod-9 kuralları ve unit testler eklendi."

# 4. Faz sonunda Release dalı aç → test et → main & develop'a birleştir → Tag bas
git checkout -b release/v0.2.0 develop
# (son kontroller ve sürüm notları)
git checkout main
git merge --no-ff release/v0.2.0
git tag -a v0.2.0 -m "Faz 2: UBL-TR XML ve XSLT Motoru"
git checkout develop
git merge --no-ff release/v0.2.0
git branch -d release/v0.2.0
git push origin main develop --tags
```

**Altın Kural:** `main` ve `develop` dallarına doğrudan `git push` atma (GitHub Branch Protection aç). Her işi GitHub Issue olarak açıp PR açıklamasında `Closes #12` diye bağla.

### GitHub Actions CI (Her Pull Request'te Otomatik Kontrol)
Her iki ana repoya küçük bir `.github/workflows/ci.yml` dosyası ekle. `develop` ve `main` dallarına açılan her PR'da otomatik yeşil tik almak mülakatta çok güçlü görünür:
- **`matrah-api` CI:** `dotnet restore` → `dotnet build --no-restore` → `dotnet test --no-build`
- **`matrah-desktop` CI:** `npm ci` → `npx ng build --configuration production --base-href "./"` → `node electron/build.mjs`

---

## 4. 6 Fazlı Yol Haritası (Faz 0 → Faz 5)

### FAZ 0 — Kurulum, İskelet, Auth & Masaüstü Kabuğu (`release/v0.1.0`)
- **Odak:** Temiz proje mimarisi, veritabanı bağlantısı, JWT kimlik doğrulama ve çalışan boş Electron+Angular penceresi.
- **Branch'ler:** `feature/solution-setup`, `feature/mssql-initial-schema`, `feature/jwt-auth`, `feature/electron-angular-shell`
- **Backend (`matrah-api`):**
  - 4+1 Solution oluştur (`Domain`, `Application`, `Infrastructure`, `Api`, `UnitTests`).
  - `MatrahDbContext` + `Companies` & `Users` migration (`Turkish_CI_AS`).
  - JWT Access + Refresh Token, `GlobalExceptionHandler` (`ProblemDetails`), OpenAPI + Scalar (`/scalar/v1`), CORS (`http://localhost:4200`, `matrah://app`).
- **Masaüstü (`matrah-desktop`):**
  - Angular 22 standalone + zoneless + `withHashLocation()` + Angular Material 22 & Tailwind kurulumu.
  - Electron `main.ts` + `preload.ts` (`contextIsolation: true`, `sandbox: true`, `esbuild` bundle) + `matrah://` özel protokolü + `safeStorage` (DPAPI) token saklama.
  - Login / Register ekranı, API Sunucu URL ayarı ("Bağlantıyı Test Et") ve ana Sidebar Layout.
- **Bitti Kriteri (DoD):** Masaüstü penceresi açılıyor, şirket+kullanıcı kaydı yapılıp giriş sağlanıyor, API `/scalar/v1` çalışıyor, iki repoda `v0.1.0` tag'i atıldı.

---

### FAZ 1 — Ön Muhasebe Çekirdeği / MVP (`release/v0.2.0`)
- **Odak:** Gerçek çalışan bir ön muhasebe sistemi (Cari, Ürün, Fatura, Tahsilat, Cari Ekstre).
- **Öğreneceğin Pattern'ler:** `Repository + Unit of Work`, `Strategy` (KDV/İskonto hesabı), `State` (Draft → Finalized), `Result<T>`.
- **Backend:**
  - `Accounts`, `Products`, `Invoices`, `InvoiceLines`, `InvoiceSequences`, `AccountTransactions`, `Payments`, `StockMovements` tabloları + Seed GİB kod listeleri.
  - VKN (10 hane) & TCKN (11 hane) `ValueObject` doğrulaması + unit testler.
  - Satır/KDV hesaplama motoru (`MidpointRounding.AwayFromZero` + kuruş farkı dengeleme) + unit testler.
  - Atomic kesinleştirme (`WITH (UPDLOCK, HOLDLOCK)` ile 16 haneli seri/sıra no + ETTN + cari borç + stok düşümü tek transaction).
  - T-SQL Window Function (`SUM() OVER`) ile yürüyen bakiyeli Cari Ekstre endpoint'i.
- **Masaüstü:**
  - Cari & Ürün CRUD ekranları (canlı VKN/TCKN doğrulama).
  - Dinamik satırlı Fatura Oluşturma formu (`FormArray`, anlık KDV/toplam).
  - Cari Detay & Ekstre + Tahsilat/Ödeme girişi.
- **Bitti Kriteri (DoD):** Fatura kesilip kesinleştirildiğinde 16 haneli ardışık numara atanıyor, cari bakiye artıyor, tahsilat girilince düşüyor, stok hareketi işleniyor.

---

### FAZ 2 — E-Dönüşüm Çekirdeği: UBL-TR XML, XSD & XSLT (`release/v0.3.0`) *(Projenin Yıldız Fazı!)*
- **Odak:** Türkiye e-dönüşüm mühendisliğinin kalbi.
- **Öğreneceğin Pattern'ler:** `Builder` (`UblInvoiceBuilder`), `Factory` (`EInvoiceGeneratorFactory`), `Chain of Responsibility` (Doğrulama zinciri), `Decorator` (`CachedXsltTransformDecorator`).
- **Backend:**
  - `UblInvoiceBuilder` ile tam UBL-TR 1.2.1 XML üretimi (`TEMELFATURA`, `TICARIFATURA`, `EARSIVFATURA`, `SATIS`, `TEVKIFAT`, `ISTISNA`, `IADE`, TCKN `cac:Person` vs VKN `PartyName`, Base64 gömülü XSLT).
  - GİB resmi `.xsd` dosyalarıyla `XmlSchemaSet` doğrulama + Tevkifat 12.000 TL alt sınır & tutar tutarlılık zinciri (`Chain of Responsibility`).
  - `XslCompiledTransform` (`XsltSettings.Default`, `DtdProcessing.Prohibit`, `XmlResolver = null`) + `QRCoder` (`SvgQRCode`) ile GİB Karekod JSON + "Yalnız ... TL" uzantısı.
  - `XsltTemplates` yönetimi + yerel ham XML'den Base64 XSLT çıkarıp HTML'e çeviren endpoint.
- **Masaüstü:**
  - Fatura Önizleme ekranı (Sekme 1: XSLT HTML `<iframe [srcdoc]>`, Sekme 2: Ham XML görüntüleyici, Sekme 3: XSD Doğrulama raporu).
  - Electron `printToPDF()` (gizli `BrowserWindow`) ile tek tık A4 PDF kaydetme + native XML kaydetme.
  - **XSLT Stüdyo & Yerel XML Görüntüleyici** (bilgisayardan `.xml` seçip anında fatura olarak görme, şirket logosu/IBAN ekleme).
- **Bitti Kriteri (DoD):** Üretilen tüm fatura tipleri GİB XSD doğrulamasından `%100` geçiyor, Karekodlu XSLT HTML önizleniyor ve Windows'ta A4 PDF olarak kaydediliyor.

---

### FAZ 3 — Mock GİB Entegratörü, Gelen Kutusu & Masaüstü Paketleme (`release/v0.4.0`)
- **Odak:** Gerçek GİB zarf yaşam döngüsü, Ticari `ApplicationResponse`, Dashboard ve Windows `.exe` kurulum paketi.
- **Öğreneceğin Pattern'ler:** `Adapter` (`IGibIntegratorAdapter` → `MockGibIntegratorAdapter`), `LoggingDecorator`, Background Worker (`IHostedService`).
- **Backend:**
  - `MockGibTaxpayers` sorgusu (cari eklerken otomatik e-Fatura/e-Arşiv tespiti).
  - Zarf kuyruğu ve arka plan çalışanı (`1000 → 1100 → 1200 → 1220 → 1300`) + `EDocumentLogs` zaman çizelgesi.
  - Gelen Kutusu simülasyonu: örnek gelen e-Fatura XML üretme, parse etme, Ticari fatura için **`ApplicationResponse` (`KABUL` / `RED`) XML** oluşturma ve red/iptal durumunda otomatik ters cari/stok kaydı.
  - Dashboard KPI endpoint'leri (aylık ciro, KDV özeti, vadesi geçmiş alacaklar).
- **Masaüstü:**
  - Dashboard (Grafikler & KPI kartları).
  - Gelen Kutusu ekranı (8 gün kalan süre göstergesi, Kabul/Red modalı, muhasebeleştirme).
  - Toplu aylık XML+PDF klasör dışa aktarımı + Windows masaüstü bildirimi.
  - **`esbuild` + `electron-builder` ile `MatrahDesk Setup.exe` (NSIS x64)** üretimi ve temiz kurulum testi.
- **Bitti Kriteri (DoD):** Uçtan uca giden + gelen fatura döngüsü çalışıyor, `.exe` kurulum dosyası Windows'ta kurulup sorunsuz açılıyor.

---

### FAZ 4 — Flutter Mobil Uygulama (`matrah-mobile` — `release/v1.0.0`)
- **Odak:** Ayrı repoda, mevcut `.NET 10 API`'yi tüketen yönetici & onay uygulaması.
- **Görevler:**
  - `matrah-mobile` reposu + Git Flow kurulumu.
  - Dio + JWT `AuthInterceptor` + `flutter_secure_storage` + Riverpod/Cubit.
  - Dashboard, Cari bakiye/ekstre, Fatura listesi + XSLT HTML WebView önizleme, Gelen Ticari Fatura **Kabul/Red** ekranı.
- **Bitti Kriteri (DoD):** Android emülatör/cihazdan giriş yapılıp aynı MSSQL verisindeki fatura görüntüleniyor ve mobilden verilen **Kabul/Red** kararı anında masaüstü uygulamasına yansıyor.

---

### FAZ 5 — Testler, Docker, Dokümantasyon ve CV Vitrinleme (`v1.0.0`)
- **Backend Testleri:** xUnit ile VKN/TCKN, `AwayFromZero` kuruş dengeleme, `State` geçişleri, `Chain of Responsibility`, `UblInvoiceBuilder` + XSD doğrulama ve `WebApplicationFactory` entegrasyon testleri.
- **Altyapı:** Backend + MSSQL için `docker-compose.yml` (projeyi inceleyen teknik lider tek komutla ayağa kaldırabilsin!).
- **Vitrin README'ler:** Her 3 repoda mimari diyagramlar, ekran görüntüleri/GIF'ler, kurulum komutları ve uygulanan Design Pattern tablosu.

---

## 5. CV ve Mülakat Hazırlığı (Logo / Uyumsoft / Mikro Hedefi)

### CV'ye Yazabileceğin Güçlü Proje Özeti
> **MatrahDesk — Ön Muhasebe & GİB E-Dönüşüm Masaüstü Platformu** *(C# / .NET 10, Angular 22, Electron, MSSQL, Flutter)*
> - GİB **UBL-TR 1.2.1** standardına uygun e-Fatura (`TEMEL`/`TICARI`) ve e-Arşiv XML üretim motoru, **XSD şema doğrulama**, **XSLT 1.0 → HTML/A4 PDF** görselleştirme ve **GİB Karekod (JSON/SVG)** desteği geliştirildi.
> - **.NET 10 Clean Architecture** üzerinde Repository, Unit of Work, Builder, Factory, Strategy, Chain of Responsibility, State, Adapter ve Decorator desenleri; **MSSQL** tarafında `WITH (UPDLOCK, HOLDLOCK)` ile yarış durumsuz ardışık fatura numarası ve Window Function cari ekstre sorguları uygulandı.
> - Backend (`matrah-api`), **Angular 22 + Electron** masaüstü istemcisi (`matrah-desktop`, Windows NSIS `.exe`, güvenli IPC & `printToPDF`) ve **Flutter** mobil uygulaması (`matrah-mobile`) ayrı repolarda **Git Flow** disipliniyle geliştirildi.

### Mülakatta Kesin Sorulacak 8 Teknik Soru (Cevapları Projenin İçinde!)
1. **XSLT nedir, `.NET Core / .NET 10`'da neden `<msxsl:script>` kullanmadın ve XXE'den nasıl korundun?** → *`XslCompiledTransform`, `XsltSettings.Default`, `DtdProcessing.Prohibit`, `XmlResolver = null` ve `AddExtensionObject` ile güvenli QR/yardımcı metotlar.*
2. **Aynı anda 10 kullanıcı fatura keserse 16 haneli GİB fatura numarası nasıl çakışmaz ve boşluk oluşmaz?** → *`InvoiceSequences` tablosu + SQL Transaction içinde `WITH (UPDLOCK, HOLDLOCK)` (pessimistic locking).*
3. **C#'ta KDV hesaplarken neden `double` değil `decimal` ve `MidpointRounding.AwayFromZero` kullandın?** → *Binary kayan nokta hatası ve varsayılan `ToEven` bankacı yuvarlamasının GİB kuruş farkı üretmesi.*
4. **TCKN ve VKN'li alıcılar UBL-TR XML'de nasıl ayrılır?** → *10 hane `VKN` → `cac:PartyName`; 11 hane `TCKN` → `cac:Person` (`FirstName`, `FamilyName`) zorunluluğu + checksum doğrulaması.*
5. **GİB Zarf Kodu `1220` geldiğinde faturayı tekrar gönderir misin?** → *Hayır! `1220` hata değildir, hedeften sistem yanıtı bekleniyordur; aynı ETTN ile tekrar göndermek mükerrer (`1163`) hatasına yol açar.*
6. **Bugün Mock GİB kullandın, yarın Logo veya Uyumsoft entegratörüne nasıl geçersin?** → *`IGibIntegratorAdapter` (Adapter Pattern) sayesinde sadece yeni adapter sınıfını ekleyip DI kaydını değiştiririm.*
7. **Electron'da Angular uygulamasını neden `nodeIntegration: false` + `contextIsolation: true` ve özel protokol (`matrah://`) ile kurdun?** → *XSS güvenliği (`preload` + `contextBridge`) ve `file://` kaynaklı `Origin: null` CORS sorununu çözmek için.*
8. **MSSQL'de `TaxNumber` kolonunu neden `NVARCHAR` değil `VARCHAR(11)` yaptın?** → *`Turkish_CI_AS` ortamında gereksiz Unicode maliyeti ve EF Core `.IsUnicode(false)` ile Implicit Conversion → Index Scan tuzağını önlemek için.*
