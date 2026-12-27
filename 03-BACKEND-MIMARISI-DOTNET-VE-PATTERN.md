# 03 — Backend Mimarisi (.NET 10 Web API) ve Klasik Design Pattern'ler

Bu doküman, daha önce `.NET` projesi yapmamış biri için zihinsel harita ile başlar; ardından Logo/Uyumsoft seviyesinde temiz **4+1 Katmanlı Mimari**, **9 Klasik Design Pattern** ve eksiksiz **REST API sözleşmesini** verir.

---

## 1. .NET'e Sıfırdan Başlayanlar İçin 5 Dakikalık Özet

.NET dünyasında kafanı en çok karıştırabilecek 7 kavramı netleştirelim:

1. **`.sln` (Solution) ve `.csproj` (Project):**
   - Bir Solution (`Matrah.sln`), birbirine bağlı birden fazla projeyi (`.csproj`) tek çatı altında tutan klasör/manifesto gibidir.
   - Her katman (Domain, Application, Infrastructure, Api) ayrı bir `.csproj` olur. Böylece `Domain` katmanı yanlışlıkla SQL Server paketine bağımlı olamaz — derleyici bunu engeller!
2. **NuGet:** Node.js'deki `npm` veya Python'daki `pip` neyse, .NET'te paket yöneticisi **NuGet**'tir (`dotnet add package ...`).
3. **`Program.cs` ve Dependency Injection (DI):**
   - Uygulamanın giriş noktasıdır. Servisleri `builder.Services.AddScoped<IInvoiceService, InvoiceService>()` şeklinde kaydedersin; .NET bir Controller'a `IInvoiceService` gerektiğinde onu otomatik üretip enjekte eder (Constructor Injection).
4. **Middleware Pipeline:**
   - Gelen her HTTP isteği sırayla duraklardan geçer: `ExceptionHandler → CORS → Authentication (JWT) → Authorization (Roller) → Controller`. Global hata yakalama burada tek noktada çözülür.
5. **Entity vs DTO (Data Transfer Object):**
   - **Entity**, veritabanı tablosunu temsil eder (`Invoice`).
   - **DTO / Request / Response** (`CreateInvoiceRequest`, `InvoiceDetailDto`), API'nin dışarıdan aldığı ve dışarıya döndüğü sözleşmedir. Asla doğrudan Entity'yi API'den dönmeyiz (güvenlik + aşırı veri sızıntısı önlenir).
6. **EF Core Code-First Migration:**
   - C# sınıflarını ve `IEntityTypeConfiguration<T>` kurallarını yazarsın → `dotnet ef migrations add InitialCreate` SQL değişim scriptini üretir → `dotnet ef database update` MSSQL'e uygular.
7. **OpenAPI + Scalar (.NET 10 Standardı):**
   - .NET 10'da eski Swashbuckle (Swagger) yerine Microsoft'un yerleşik `Microsoft.AspNetCore.OpenApi` paketi + modern **Scalar UI** (`Scalar.AspNetCore`) kullanılır. Uygulama çalıştığında `/scalar/v1` adresinde tüm endpoint'leri etkileşimli test edebilirsin.

---

## 2. Solution & Klasör Mimarisi (Clean-Layered 4+1 Yapı)

Gereksiz CQRS/MediatR kalabalığına boğmadan, hem yeni başlayanların rahat okuyacağı hem de kurumsal standartları eksiksiz karşılayan 4+1 mimari:

```text
matrah-api/
├── Matrah.sln
├── src/
│   ├── Matrah.Domain/                    # SIFIR harici bağımlılık! Saf C# iş kuralları
│   │   ├── Common/                       # BaseEntity, Result<T>, DomainException
│   │   ├── Entities/                     # Company, Account, Product, Invoice, InvoiceLine, Payment...
│   │   ├── Enums/                        # InvoiceStatus, InvoiceProfile, InvoiceType, AccountType...
│   │   ├── ValueObjects/                 # TaxNumber (VKN/TCKN checksum), Money (MidpointRounding)
│   │   └── States/                       # State Pattern: IInvoiceState ve durum geçiş kuralları
│   │
│   ├── Matrah.Application/               # İş akışları, arayüzler, DTO'lar, validasyon, pattern'ler
│   │   ├── Abstractions/                 # IUnitOfWork, IInvoiceRepository, IGibIntegratorAdapter...
│   │   ├── DTOs/                         # Accounts, Products, Invoices, Dashboard, Auth...
│   │   ├── Services/                     # AccountService, InvoiceService, PaymentService, ReportService
│   │   ├── Calculations/                 # Strategy Pattern: KDV / Tevkifat / İstisna hesaplayıcıları
│   │   ├── Validation/                   # FluentValidation + Chain of Responsibility (GİB ön kontrol)
│   │   └── EDocument/                    # Factory, Builder arayüzleri & UBL dönüşüm koordinasyonu
│   │
│   ├── Matrah.Infrastructure/            # Dış dünya: MSSQL, EF Core 10, XML, XSLT, Mock GİB
│   │   ├── Persistence/                  # MatrahDbContext, Entity Configurations, Migrations, Seed
│   │   ├── Repositories/                 # EfRepository, InvoiceRepository, UnitOfWork, SequenceService
│   │   ├── EDocument/
│   │   │   ├── Ubl/                      # UblInvoiceBuilder (Builder), EInvoiceGeneratorFactory (Factory)
│   │   │   ├── Validation/               # XsdSchemaValidator (XmlSchemaSet)
│   │   │   ├── Xslt/                     # XsltTransformService + CachedXsltDecorator + QrExtension
│   │   │   ├── Schemas/                  # GİB UBL-TR 1.2.1 .xsd dosyaları
│   │   │   └── Templates/                # Varsayılan Matrah .xslt şablonları
│   │   ├── Integrators/                  # MockGibIntegratorAdapter (Adapter) + LoggingDecorator
│   │   ├── BackgroundJobs/               # GibEnvelopePollingWorker (IHostedService / BackgroundService)
│   │   └── Security/                     # JwtTokenService, PasswordHasherService
│   │
│   └── Matrah.Api/                       # İnce HTTP katmanı (Controllers, Middleware, Program.cs)
│       ├── Controllers/                  # AuthController, AccountsController, InvoicesController...
│       ├── Middleware/                   # GlobalExceptionHandler (IExceptionHandler → ProblemDetails)
│       └── Program.cs
│
└── tests/
    ├── Matrah.UnitTests/                 # VKN/TCKN, KDV yuvarlama, State, Chain, Builder, XSLT testleri
    └── Matrah.IntegrationTests/          # WebApplicationFactory + gerçek SQL Server / LocalDB testleri
```

**Bağımlılık Kuralı (Dependency Rule):**
`Api` → `Application` + `Infrastructure` (sadece DI kaydı için)  
`Infrastructure` → `Application` → `Domain`  
`Domain` → **Hiçbir projeye bağımlı değildir.**

---

## 3. Klasik Design Pattern'lerin Projede Kullanımı (9 Gerçek Uygulama)

Mülakatta *"Design pattern kullandın mı?"* diye sorulduğunda her birini "şunu çözmek için şurada kullandım" diye gösterebileceksin:

### 1. Repository & Unit of Work Pattern (`Matrah.Infrastructure.Repositories`)
- **Problem:** Fatura kesinleşirken 4 ayrı veritabanı işlemi aynı anda yapılmalıdır: (1) `InvoiceSequences` kilitle & artır, (2) `Invoices` güncelle, (3) `AccountTransactions` borç kaydı at, (4) `StockMovements` & `Products.StockQuantity` düş. Biri hata verirse hepsi geri alınmalı.
- **Çözüm:** `IUnitOfWork` tüm repository'leri aynı `MatrahDbContext` ve tek `IDbContextTransaction` altında toplar (`BeginTransactionAsync`, `SaveChangesAsync`, `CommitAsync`, `RollbackAsync`).

### 2. Builder Pattern (`UblInvoiceBuilder`)
- **Problem:** UBL-TR 1.2.1 XML belgesi 40'tan fazla iç içe element, namespace, satır, vergi alt toplamı, alıcı/satıcı tipi (`VKN` vs `TCKN`) ve Base64 gömülü XSLT içerir. Tek metotta kurmak spagetti koda yol açar.
- **Çözüm:** Fluent Builder ile okunabilir ve test edilebilir kurulum:
```csharp
var xml = new UblInvoiceBuilder()
    .WithHeader(invoice)
    .WithSupplier(company)
    .WithCustomer(account)
    .WithEmbeddedXslt(xsltTemplate)
    .WithLines(invoice.Lines)
    .WithTaxTotals(invoice)
    .WithMonetaryTotal(invoice)
    .BuildXmlString();
```

### 3. Factory Pattern (`IEInvoiceGeneratorFactory`)
- **Problem:** `TEMELFATURA`, `TICARIFATURA` ve `EARSIVFATURA` belgelerinin XML profil alanları, `SendingType` düğümleri ve zorunlu ek referansları farklıdır. Her yerde `if/switch` yazmak Open/Closed prensibini bozar.
- **Çözüm:** `IEInvoiceGeneratorFactory.Create(InvoiceProfile profile)` doğru üreticiyi (`EInvoiceGenerator` veya `EArchiveGenerator`) döndürür.

### 4. Strategy Pattern (`ITaxCalculationStrategy`)
- **Problem:** Satış faturasının tipine göre (`SATIS`, `TEVKIFAT`, `ISTISNA`) vergi ve ödenecek tutar hesabı değişir (Tevkifat'ta KDV'nin belirli oranı ödenecek tutardan düşülür; İstisna'da KDV `0` olur).
- **Çözüm:** Her fatura tipi kendi `ITaxCalculationStrategy` stratejisini uygular (`StandardVatStrategy`, `WithholdingVatStrategy`, `ExemptVatStrategy`). Yeni bir vergi türü (örn. ÖTV) eklendiğinde mevcut sınıflara dokunulmaz.

### 5. Chain of Responsibility Pattern (`IInvoiceValidationHandler`)
- **Problem:** Bir fatura GİB'e gitmeden önce sırayla birçok kontrolden geçmelidir. Tek bir devasa `Validate()` metodu bakımı imkânsız hale getirir.
- **Çözüm:** Zincirlenmiş doğrulama halkaları:
  1. `TaxIdentityValidationHandler` → Satıcı & Alıcı VKN/TCKN checksum + TCKN ise Ad/Soyad zorunluluğu
  2. `MonetaryConsistencyHandler` → Satır toplamları, matrah, KDV ve ödenecek tutar formül tutarlılığı
  3. `TaxRulesValidationHandler` → KDV `%0` ise istisna kodu zorunluluğu; Tevkifat seçiliyse KDV dahil `>= 12.000 TL` (2026 alt sınırı) kontrolü
  4. `UblXsdValidationHandler` → Üretilen XML'in GİB `UBL-Invoice-2.1.xsd` şemasına uygunluğu

### 6. State Pattern (`IInvoiceState`)
- **Problem:** Taslak olmayan fatura silinemez; `TEMELFATURA` reddedilemez; zaten `Accepted` olan fatura tekrar gönderilemez.
- **Çözüm:** Her durum (`DraftState`, `FinalizedState`, `QueuedState`, `DeliveredState`, `AcceptedState`, `RejectedState`, `CancelledState`) yalnızca izin verilen geçişlere onay verir; geçersiz geçişlerde anlamlı domain hatası döner.

### 7. Adapter Pattern (`IGibIntegratorAdapter`)
- **Problem:** Her özel entegratörün (Logo, Uyumsoft, İzibiz, QNB eFinans) API formatı ve SOAP/REST metotları farklıdır. Uygulama çekirdeği entegratör detayını bilmemelidir.
- **Çözüm:** `IGibIntegratorAdapter` ortak sözleşmesi:
```csharp
public interface IGibIntegratorAdapter
{
    Task<TaxpayerCheckResult> CheckTaxpayerAsync(string taxNumber, CancellationToken ct);
    Task<EnvelopeSendResult> SendInvoiceAsync(string ublXml, Guid ettn, CancellationToken ct);
    Task<EnvelopeStatusResult> QueryEnvelopeStatusAsync(Guid envelopeId, CancellationToken ct);
    Task<IReadOnlyList<IncomingInvoiceDto>> FetchIncomingInvoicesAsync(string companyTaxNumber, CancellationToken ct);
    Task<EnvelopeSendResult> SendApplicationResponseAsync(string appResponseXml, CancellationToken ct);
}
```
Projede `MockGibIntegratorAdapter` bu arayüzü uygular; ileride `LogoGibIntegratorAdapter` yazıldığında sadece DI satırı değiştirilir.

### 8. Decorator Pattern (`CachedXsltTransformDecorator` & `LoggingGibAdapterDecorator`)
- **Problem:** (1) `XslCompiledTransform` nesnesini her fatura görüntülemede sıfırdan derlemek CPU ve bellek israfıdır (thread-safe olduğu için cache'lenmelidir). (2) Tüm Mock GİB çağrılarının süresini ve sonucunu `EDocumentLogs` + Serilog'a kaydetmek gerekir.
- **Çözüm:** Ana servisi değiştirmeden üzerine sarılan (wrapping) Decorator sınıfları: `CachedXsltTransformDecorator : IXsltTransformService` (`ConcurrentDictionary<Guid, XslCompiledTransform>` ile önbellekler).

### 9. Result Pattern + RFC 9457 `ProblemDetails`
- **Problem:** İş kuralı hatalarında (örn. "Yetersiz bakiye", "Geçersiz VKN") `throw new Exception()` kullanmak hem performansı düşürür hem API'yi kırılgan yapar.
- **Çözüm:** Servisler `Result<T>` (`IsSuccess`, `Value`, `ErrorCode`, `ErrorMessage`) döner. Controller bu sonucu standart HTTP kodlarına (`200`, `201`, `400`, `404`, `409`, `422`) ve `ProblemDetails` JSON formatına çevirir. Beklenmeyen sistem hataları `IExceptionHandler` middleware'i tarafından yakalanır.

---

## 4. REST API Endpoint Sözleşmesi

Tüm endpoint'ler `/api/v1/...` önekini kullanır ve `/auth/*` dışındakiler `Authorization: Bearer <JWT>` ister.

| Grup | Method & Yol | Açıklama |
|---|---|---|
| **Sistem** | `GET /health` | API ve MSSQL bağlantı durumu (Masaüstü "Bağlantıyı Test Et" butonu için) |
| **Auth** | `POST /api/v1/auth/register` | İlk şirket + Admin kullanıcı kaydı |
| | `POST /api/v1/auth/login` | Access Token + Refresh Token üretimi |
| | `POST /api/v1/auth/refresh` | Token yenileme |
| **Şirket & Ayarlar** | `GET / PUT /api/v1/company` | Aktif şirket profili, logo, IBAN, MERSİS |
| | `GET / POST /api/v1/company/sequences` | Fatura seri/sıra tanımları (`MTR`, `EAR`) |
| **Cariler** | `GET / POST /api/v1/accounts` | Sayfalı/filtreli liste & yeni cari (VKN/TCKN doğrulamalı) |
| | `GET / PUT / DELETE /api/v1/accounts/{id}` | Detay, güncelleme, pasife alma |
| | `GET /api/v1/accounts/{id}/statement` | Tarih aralıklı yürüyen bakiyeli cari ekstre |
| | `GET /api/v1/accounts/check-taxpayer/{taxNo}` | Mock GİB e-Fatura mükellefiyet sorgusu |
| **Ürün/Hizmet** | `GET / POST / PUT / DELETE /api/v1/products` | Ürün/hizmet kartları + birim/KDV/stok |
| **Faturalar** | `GET /api/v1/invoices` | Giden/Gelen fatura listesi (durum, tarih, cari, senaryo filtresi) |
| | `POST /api/v1/invoices` | Taslak fatura oluşturma |
| | `PUT / DELETE /api/v1/invoices/{id}` | Sadece `Draft` fatura düzenleme / silme |
| | `POST /api/v1/invoices/{id}/finalize` | Atomic kesinleştirme (Sıra No + ETTN + Cari + Stok + XML) |
| | `POST /api/v1/invoices/{id}/send-gib` | Doğrulama zinciri + Mock GİB zarf kuyruğuna gönderim |
| | `POST /api/v1/invoices/{id}/cancel` | e-Arşiv iptal + ters cari/stok kaydı |
| | `GET /api/v1/invoices/{id}/xml` | Ham UBL-TR 1.2.1 `.xml` dosyası indir |
| | `GET /api/v1/invoices/{id}/preview-html` | XSLT → Karekodlu HTML fatura çıktısı |
| | `POST /api/v1/invoices/{id}/validate` | XSD + iş kuralı doğrulama raporu |
| **Gelen Kutusu & Mock GİB** | `POST /api/v1/edocument/sync-inbox` | Mock GİB'den gelen e-faturaları çek / örnek üret |
| | `POST /api/v1/edocument/inbox/{id}/respond` | Ticari fatura `KABUL` / `RED` (`ApplicationResponse` XML) |
| | `POST /api/v1/edocument/preview-raw-xml` | Masaüstünden sürüklenen herhangi bir `.xml` dosyasını gömülü XSLT ile HTML'e çevir! |
| | `POST /api/v1/edocument/mock/advance-status/{id}` | Demo için GİB zarf durumunu manuel ilerlet (`1000 → 1200 → 1220 → 1300`) |
| **XSLT Şablonları** | `GET / POST / PUT /api/v1/xslt-templates` | Şirket XSLT şablon yönetimi & canlı test önizleme |
| **Tahsilat/Ödeme** | `GET / POST /api/v1/payments` | Tahsilat/ödeme girişi + fatura bakiye kapatma |
| **Rapor & Dashboard** | `GET /api/v1/dashboard/summary` | Ciro, KDV özeti, vadesi geçmiş alacaklar, zarf istatistikleri |
| | `GET /api/v1/catalogs/gib-codes` | UN/ECE birimler, KDV oranları, Tevkifat & İstisna kodları |

---

## 5. CORS ve Güvenlik Yapılandırması (.NET 10)

Electron masaüstü uygulaması üretimde `matrah://app` özel protokolüyle, geliştirmede `http://localhost:4200` üzerinden istek atar. `Program.cs` içinde:
- Yalnızca izin verilen origin'ler (`http://localhost:4200`, `matrah://app`) kabul edilir; **asla `AllowAnyOrigin()` + `AllowCredentials()` birleştirilmez**.
- JWT Access Token süresi kısa (örn. 30 dk), Refresh Token hash'lenerek MSSQL'de tutulur ve rotation (yenileme) uygulanır.
- Tüm veritabanı sorgularında aktif kullanıcının `CompanyId` değeri EF Core **Global Query Filter** ile otomatik zorlanır (bir şirket asla başka şirketin faturasını göremez).
