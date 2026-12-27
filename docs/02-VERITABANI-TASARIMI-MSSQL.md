# 02 — Veritabanı Tasarımı (Microsoft SQL Server / MSSQL)

SQL bilgin olduğu için projenin en sağlam temeli veritabanı olacak. Bu tasarım **SQL Server 2025 Express / LocalDB** ve **EF Core 10** ile tam uyumlu, kurumsal muhasebe veri bütünlüğü kurallarına göre kurgulanmıştır.

---

## 1. Varlık-İlişki Diyagramı (ERD)

```mermaid
erDiagram
    Companies ||--o{ Users : "employs"
    Companies ||--o{ Accounts : "owns"
    Companies ||--o{ Products : "owns"
    Companies ||--o{ InvoiceSequences : "defines"
    Companies ||--o{ XsltTemplates : "configures"
    Companies ||--o{ Invoices : "issues_or_receives"
    Companies ||--o{ Payments : "records"

    Accounts ||--o{ Invoices : "billed_to"
    Accounts ||--o{ AccountTransactions : "has_ledger"
    Accounts ||--o{ Payments : "pays_or_receives"

    Invoices ||--|{ InvoiceLines : "contains"
    Invoices ||--o{ EDocumentLogs : "tracks_gib_events"
    Invoices ||--o{ AccountTransactions : "posts_to"
    Invoices ||--o{ Payments : "settled_by"
    Invoices }o--o| XsltTemplates : "rendered_with"

    Products ||--o{ InvoiceLines : "referenced_in"
    Products ||--o{ StockMovements : "tracks"
    Invoices ||--o{ StockMovements : "triggers"
```

---

## 2. Tablo Detayları ve MSSQL Veri Tipleri

### 2.1. Kimlik ve Şirket Yönetimi

#### `Companies` (Şirketler — Multi-Tenant Temeli)
| Kolon | MSSQL Tipi | Kısıt / Açıklama |
|---|---|---|
| `Id` | `UNIQUEIDENTIFIER` | PK (`DEFAULT NEWSEQUENTIALID()`) — *Clustered index parçalanmasını önler!* |
| `TaxNumber` | `VARCHAR(11)` | `NOT NULL`, `UNIQUE` (10 hane VKN veya 11 hane TCKN; `VARCHAR` seçilir!) |
| `TaxIdType` | `TINYINT` | `1 = VKN (Tüzel)`, `2 = TCKN (Şahıs)` |
| `Title` | `NVARCHAR(250)` | `NOT NULL` (Resmi ticari unvan) |
| `FirstName` | `NVARCHAR(100)` | `NULL` (Şahıs firmasıysa zorunlu — UBL-TR `cac:Person`) |
| `LastName` | `NVARCHAR(100)` | `NULL` (Şahıs firmasıysa zorunlu — UBL-TR `cac:Person`) |
| `TaxOffice` | `NVARCHAR(150)` | `NOT NULL` (Vergi Dairesi) |
| `MersisNo` | `VARCHAR(16)` | `NULL` |
| `TradeRegistryNo` | `VARCHAR(50)` | `NULL` (Ticaret Sicil No) |
| `Address` | `NVARCHAR(500)` | `NOT NULL` |
| `District` | `NVARCHAR(100)` | `NOT NULL` (İlçe — `CitySubdivisionName`) |
| `City` | `NVARCHAR(100)` | `NOT NULL` (İl — `CityName`) |
| `Country` | `NVARCHAR(100)` | `NOT NULL DEFAULT N'Türkiye'` |
| `Email` | `NVARCHAR(150)` | `NULL` |
| `Phone` | `VARCHAR(30)` | `NULL` |
| `Website` | `NVARCHAR(200)` | `NULL` |
| `Iban` | `VARCHAR(34)` | `NULL` (Fatura alt bilgisinde gösterilir) |
| `LogoBase64` | `NVARCHAR(MAX)` | `NULL` (XSLT şablonunda logo olarak basılır) |
| `GibAlias` | `NVARCHAR(150)` | `NULL` (Örn: `urn:mail:defaultpk@sirket.com.tr`) |
| `CreatedAtUtc` | `DATETIME2(3)` | `NOT NULL DEFAULT SYSUTCDATETIME()` |

#### `Users` (Kullanıcılar)
| Kolon | MSSQL Tipi | Kısıt / Açıklama |
|---|---|---|
| `Id` | `UNIQUEIDENTIFIER` | PK |
| `CompanyId` | `UNIQUEIDENTIFIER` | FK → `Companies(Id)` |
| `FullName` | `NVARCHAR(150)` | `NOT NULL` |
| `Email` | `NVARCHAR(150)` | `NOT NULL`, `UNIQUE` |
| `PasswordHash` | `NVARCHAR(500)` | `NOT NULL` (ASP.NET Core `PasswordHasher` / BCrypt) |
| `Role` | `VARCHAR(30)` | `NOT NULL` (`Admin`, `Accountant`, `Viewer`) |
| `RefreshTokenHash` | `NVARCHAR(500)` | `NULL` (Oturum yenileme) |
| `RefreshTokenExpiresAtUtc` | `DATETIME2(3)` | `NULL` |
| `IsActive` | `BIT` | `NOT NULL DEFAULT 1` |
| `CreatedAtUtc` | `DATETIME2(3)` | `NOT NULL` |

---

### 2.2. Ön Muhasebe Çekirdek Tabloları

#### `Accounts` (Cari Hesaplar — Müşteri / Tedarikçi)
| Kolon | MSSQL Tipi | Kısıt / Açıklama |
|---|---|---|
| `Id` | `UNIQUEIDENTIFIER` | PK |
| `CompanyId` | `UNIQUEIDENTIFIER` | FK → `Companies(Id)` |
| `Code` | `VARCHAR(30)` | `NOT NULL` (Örn: `120.01.001`), `UNIQUE(CompanyId, Code)` |
| `AccountType` | `TINYINT` | `1 = Müşteri`, `2 = Tedarikçi`, `3 = Her İkisi` |
| `TaxNumber` | `VARCHAR(11)` | `NOT NULL`, `UNIQUE(CompanyId, TaxNumber)` |
| `TaxIdType` | `TINYINT` | `1 = VKN`, `2 = TCKN` |
| `Title` | `NVARCHAR(250)` | `NOT NULL` |
| `FirstName` | `NVARCHAR(100)` | `NULL` (TCKN ise zorunlu) |
| `LastName` | `NVARCHAR(100)` | `NULL` (TCKN ise zorunlu) |
| `TaxOffice` | `NVARCHAR(150)` | `NULL` |
| `Address` | `NVARCHAR(500)` | `NOT NULL` |
| `District` | `NVARCHAR(100)` | `NOT NULL` |
| `City` | `NVARCHAR(100)` | `NOT NULL` |
| `Country` | `NVARCHAR(100)` | `NOT NULL DEFAULT N'Türkiye'` |
| `Email` | `NVARCHAR(150)` | `NULL` |
| `Phone` | `VARCHAR(30)` | `NULL` |
| `IsEInvoiceTaxpayer` | `BIT` | `NOT NULL DEFAULT 0` (Mock GİB mükellef sorgu sonucu) |
| `EInvoiceAlias` | `NVARCHAR(150)` | `NULL` (Alıcı PK etiketi) |
| `IsActive` | `BIT` | `NOT NULL DEFAULT 1` |
| `RowVersion` | `ROWVERSION` | Optimistic concurrency kontrolü |

#### `Products` (Ürün ve Hizmet Kartları)
| Kolon | MSSQL Tipi | Kısıt / Açıklama |
|---|---|---|
| `Id` | `UNIQUEIDENTIFIER` | PK |
| `CompanyId` | `UNIQUEIDENTIFIER` | FK → `Companies(Id)` |
| `Sku` | `VARCHAR(50)` | `NOT NULL`, `UNIQUE(CompanyId, Sku)` |
| `Name` | `NVARCHAR(250)` | `NOT NULL` |
| `ProductType` | `TINYINT` | `1 = Stoklu Ürün`, `2 = Hizmet` |
| `UnitCode` | `VARCHAR(10)` | `NOT NULL DEFAULT 'C62'` (UN/ECE Rec 20: `C62`, `KGM`, `MTR`, `HUR`...) |
| `UnitPrice` | `DECIMAL(18,4)` | `NOT NULL CHECK (UnitPrice >= 0)` |
| `CurrencyCode` | `CHAR(3)` | `NOT NULL DEFAULT 'TRY'` |
| `VatRate` | `DECIMAL(5,2)` | `NOT NULL DEFAULT 20.00` (`0`, `1`, `10`, `20`) |
| `DefaultWithholdingCode` | `VARCHAR(10)` | `NULL` (Örn: `601`, `604`) |
| `DefaultExemptionCode` | `VARCHAR(10)` | `NULL` (Örn: `301`, `351`) |
| `StockQuantity` | `DECIMAL(18,4)` | `NOT NULL DEFAULT 0` |
| `IsActive` | `BIT` | `NOT NULL DEFAULT 1` |
| `RowVersion` | `ROWVERSION` | Optimistic concurrency |

---

### 2.3. Fatura ve E-Dönüşüm Tabloları

#### `InvoiceSequences` (Ardışık GİB Fatura Numarası Sayacı)
| Kolon | MSSQL Tipi | Kısıt / Açıklama |
|---|---|---|
| `Id` | `INT IDENTITY(1,1)` | PK |
| `CompanyId` | `UNIQUEIDENTIFIER` | FK → `Companies(Id)` |
| `DocumentType` | `TINYINT` | `1 = e-Fatura`, `2 = e-Arşiv` |
| `Prefix` | `CHAR(3)` | `NOT NULL` (Örn: `MTR`, `EAR` — tam 3 büyük harf/rakam) |
| `Year` | `SMALLINT` | `NOT NULL` (Örn: `2026`) |
| `LastNumber` | `BIGINT` | `NOT NULL DEFAULT 0` (Artırılarak 9 haneli `D9` formatlanır) |
| `IsDefault` | `BIT` | `NOT NULL DEFAULT 0` |
| **Unique Kısıtı** | `UQ_InvoiceSequences` | `UNIQUE(CompanyId, Prefix, Year)` |

#### `XsltTemplates` (XSLT Görselleştirme Şablonları)
| Kolon | MSSQL Tipi | Kısıt / Açıklama |
|---|---|---|
| `Id` | `UNIQUEIDENTIFIER` | PK |
| `CompanyId` | `UNIQUEIDENTIFIER` | FK → `Companies(Id)` |
| `Name` | `NVARCHAR(120)` | `NOT NULL` (Örn: "Varsayılan Kurumsal e-Fatura") |
| `DocumentType` | `TINYINT` | `1 = e-Fatura`, `2 = e-Arşiv` |
| `XsltContent` | `NVARCHAR(MAX)` | `NOT NULL` (UTF-8 XSLT 1.0 kaynak kodu) |
| `IsDefault` | `BIT` | `NOT NULL DEFAULT 0` |
| `UpdatedAtUtc` | `DATETIME2(3)` | `NOT NULL` |

#### `Invoices` (Faturalar — Giden & Gelen)
| Kolon | MSSQL Tipi | Kısıt / Açıklama |
|---|---|---|
| `Id` | `UNIQUEIDENTIFIER` | PK |
| `CompanyId` | `UNIQUEIDENTIFIER` | FK → `Companies(Id)` |
| `AccountId` | `UNIQUEIDENTIFIER` | FK → `Accounts(Id)` |
| `XsltTemplateId` | `UNIQUEIDENTIFIER` | `NULL` FK → `XsltTemplates(Id)` |
| `Direction` | `TINYINT` | `1 = Giden (Satış)`, `2 = Gelen (Alış)` |
| `InvoiceNumber` | `VARCHAR(16)` | `NULL` (Taslakta NULL; kesinleşince `MTR2026000000001`), Filtered Unique Index (`WHERE InvoiceNumber IS NOT NULL`) |
| `Ettn` | `UNIQUEIDENTIFIER` | `NOT NULL`, `UNIQUE` (36 karakterlik GİB UUID) |
| `ProfileId` | `VARCHAR(30)` | `TEMELFATURA`, `TICARIFATURA`, `EARSIVFATURA` |
| `InvoiceTypeCode` | `VARCHAR(20)` | `SATIS`, `IADE`, `TEVKIFAT`, `ISTISNA` |
| `SendingType` | `VARCHAR(20)` | `NULL` (e-Arşiv için `ELEKTRONIK` veya `KAGIT`) |
| `IssueDate` | `DATE` | `NOT NULL` |
| `IssueTime` | `TIME(0)` | `NOT NULL` |
| `DueDate` | `DATE` | `NULL` (Vade tarihi) |
| `CurrencyCode` | `CHAR(3)` | `NOT NULL DEFAULT 'TRY'` |
| `ExchangeRate` | `DECIMAL(18,6)` | `NOT NULL DEFAULT 1.000000` (Dövizli faturalarda kur) |
| `LineExtensionAmount` | `DECIMAL(18,2)` | Satır net toplamı |
| `AllowanceTotalAmount` | `DECIMAL(18,2)` | Toplam iskonto |
| `TaxExclusiveAmount` | `DECIMAL(18,2)` | Vergiler hariç matrah |
| `TotalVatAmount` | `DECIMAL(18,2)` | Toplam hesaplanan KDV |
| `WithholdingTaxAmount` | `DECIMAL(18,2)` | Tevkif edilen KDV tutarı (`0.00` standart) |
| `TaxInclusiveAmount` | `DECIMAL(18,2)` | Vergiler dahil toplam |
| `PayableAmount` | `DECIMAL(18,2)` | Ödenecek net tutar (`TaxInclusive - Withholding`) |
| `PaidAmount` | `DECIMAL(18,2)` | `NOT NULL DEFAULT 0.00` (Tahsilat takibi) |
| `Status` | `TINYINT` | `0=Draft, 1=Finalized, 2=Queued, 3=SentToGib, 4=Delivered, 5=Accepted, 6=Rejected, 7=Cancelled, 8=Failed` |
| `GibEnvelopeId` | `UNIQUEIDENTIFIER` | `NULL` (Gönderim zarf UUID) |
| `GibStatusCode` | `INT` | `NULL` (`1000`, `1200`, `1220`, `1300`, `1140`...) |
| `GibStatusDescription` | `NVARCHAR(500)` | `NULL` |
| `RelatedInvoiceId` | `UNIQUEIDENTIFIER` | `NULL` (İade faturası ise iade edilen orijinal faturaya referans) |
| `Notes` | `NVARCHAR(1000)` | `NULL` |
| `UblXmlContent` | `NVARCHAR(MAX)` | `NULL` (Üretilen/gelen imzalı-mühürlü UBL-TR XML) |
| `ApplicationResponseXml` | `NVARCHAR(MAX)` | `NULL` (Ticari Kabul/Red yanıt XML'i) |
| `CreatedAtUtc` | `DATETIME2(3)` | `NOT NULL` |
| `FinalizedAtUtc` | `DATETIME2(3)` | `NULL` |
| `RowVersion` | `ROWVERSION` | Optimistic concurrency |

#### `InvoiceLines` (Fatura Satırları)
| Kolon | MSSQL Tipi | Kısıt / Açıklama |
|---|---|---|
| `Id` | `UNIQUEIDENTIFIER` | PK |
| `InvoiceId` | `UNIQUEIDENTIFIER` | FK → `Invoices(Id)` (`ON DELETE CASCADE` sadece Draft için uygulama katmanında) |
| `LineNumber` | `INT` | `NOT NULL` (1, 2, 3...) |
| `ProductId` | `UNIQUEIDENTIFIER` | `NULL` FK → `Products(Id)` |
| `ItemName` | `NVARCHAR(250)` | `NOT NULL` (Anlık ürün adı snapshot'ı — ürün sonradan değişse bile fatura bozulmaz!) |
| `Quantity` | `DECIMAL(18,4)` | `NOT NULL CHECK (Quantity > 0)` |
| `UnitCode` | `VARCHAR(10)` | `NOT NULL` (`C62`, `KGM`...) |
| `UnitPrice` | `DECIMAL(18,4)` | `NOT NULL CHECK (UnitPrice >= 0)` |
| `DiscountRate` | `DECIMAL(5,2)` | `NOT NULL DEFAULT 0.00` |
| `DiscountAmount` | `DECIMAL(18,2)` | `NOT NULL DEFAULT 0.00` |
| `LineExtensionAmount` | `DECIMAL(18,2)` | `(Quantity * UnitPrice) - DiscountAmount` (yuvarlanmış) |
| `VatRate` | `DECIMAL(5,2)` | `NOT NULL` (`0`, `1`, `10`, `20`) |
| `VatAmount` | `DECIMAL(18,2)` | Kuruş farkı dengelenmiş satır KDV tutarı |
| `WithholdingCode` | `VARCHAR(10)` | `NULL` (`601`, `604`, `616`...) |
| `WithholdingRate` | `DECIMAL(5,4)` | `NULL` (Örn: `0.4000` = 4/10, `0.5000` = 5/10) |
| `WithholdingAmount` | `DECIMAL(18,2)` | `NOT NULL DEFAULT 0.00` |
| `ExemptionCode` | `VARCHAR(10)` | `NULL` (`301`, `351`...) |
| `ExemptionReason` | `NVARCHAR(250)` | `NULL` |

#### `AccountTransactions` (Cari Hesap Hareketleri — Defter)
| Kolon | MSSQL Tipi | Kısıt / Açıklama |
|---|---|---|
| `Id` | `BIGINT IDENTITY(1,1)` | PK (Kronolojik sıralama ve hızlı ekstre için `BIGINT`) |
| `CompanyId` | `UNIQUEIDENTIFIER` | FK → `Companies(Id)` |
| `AccountId` | `UNIQUEIDENTIFIER` | FK → `Accounts(Id)` |
| `InvoiceId` | `UNIQUEIDENTIFIER` | `NULL` FK → `Invoices(Id)` |
| `PaymentId` | `UNIQUEIDENTIFIER` | `NULL` FK → `Payments(Id)` |
| `TransactionDate` | `DATE` | `NOT NULL` |
| `TransactionType` | `TINYINT` | `1=Satış Faturası, 2=Alış Faturası, 3=Tahsilat, 4=Ödeme, 5=İptal/Red Ters Kayıt` |
| `Debit` | `DECIMAL(18,2)` | `NOT NULL DEFAULT 0.00` (Borç) |
| `Credit` | `DECIMAL(18,2)` | `NOT NULL DEFAULT 0.00` (Alacak) |
| `CurrencyCode` | `CHAR(3)` | `NOT NULL DEFAULT 'TRY'` |
| `Description` | `NVARCHAR(400)` | `NOT NULL` |
| `CreatedAtUtc` | `DATETIME2(3)` | `NOT NULL` |

#### `Payments` (Tahsilat & Ödeme) & `StockMovements` (Stok Hareketleri) & `EDocumentLogs` (E-Belge Olay Günlüğü)
- **`Payments`**: `Id`, `CompanyId`, `AccountId`, `InvoiceId (NULL)`, `PaymentDate`, `Direction (1=Tahsilat, 2=Ödeme)`, `Method (1=Nakit, 2=Havale/EFT, 3=Kredi Kartı)`, `Amount DECIMAL(18,2)`, `CurrencyCode`, `ReferenceNo`, `Description`.
- **`StockMovements`**: `Id BIGINT`, `CompanyId`, `ProductId`, `InvoiceId (NULL)`, `MovementType (1=Giriş, 2=Çıkış, 3=İptal İade)`, `Quantity DECIMAL(18,4)`, `MovementDate`, `Description`.
- **`EDocumentLogs`**: `Id BIGINT`, `InvoiceId`, `Action` (`XmlGenerated`, `XsdValidated`, `EnvelopeQueued`, `GibStatusUpdated`, `AppResponseSent`), `GibStatusCode (NULL)`, `Message NVARCHAR(1000)`, `CreatedAtUtc`.
- **`MockGibTaxpayers`** *(Simülasyon Yardımcı Tablosu)*: `TaxNumber VARCHAR(11) PK`, `Title NVARCHAR(250)`, `Alias NVARCHAR(150)`, `RegisteredAt DATE` — Cari eklerken veya fatura keserken alıcının e-Fatura mükellefi olup olmadığını gerçekçi biçimde sorgulamak için!

---

## 3. Kritik MSSQL Mühendislik Kuralları

### 3.1. `Turkish_CI_AS` ve Veri Tipi Tuzağı
- Veritabanı `COLLATE Turkish_CI_AS` ile oluşturulmalıdır (Türkçe sıralama ve arama uyumu: `Ç, Ğ, İ, Ö, Ş, Ü`).
- **Kritik Performans Kuralı:** `TaxNumber`, `InvoiceNumber`, `CurrencyCode`, `UnitCode`, `Prefix` gibi sadece ASCII karakter taşıyan kolonlar **`VARCHAR` / `CHAR`** tanımlanır. EF Core'da bu kolonlar mutlaka `.IsUnicode(false)` ile işaretlenmelidir! Aksi halde C# sorgusu `NVARCHAR` parametre gönderir, MSSQL **Implicit Conversion** yapar ve index'i kullanamayıp **Index Scan**'e düşer.

### 3.2. Ardışık ve Kesintisiz Fatura Numarası (`UPDLOCK, HOLDLOCK`)
Fatura kesinleştirilirken iki kullanıcı aynı milisaniyede istek atsa bile asla aynı numara üretilmemeli ve işlem hata verirse numara boşluğu (gap) oluşmamalıdır:

```sql
-- Tek bir SQL Transaction içinde çalışır (EF Core UnitOfWork)
SELECT Id, CompanyId, DocumentType, Prefix, [Year], LastNumber, IsDefault
FROM dbo.InvoiceSequences WITH (UPDLOCK, HOLDLOCK)
WHERE CompanyId = @CompanyId AND DocumentType = @DocumentType AND IsDefault = 1 AND [Year] = @Year;

-- Sonrasında LastNumber = LastNumber + 1 güncellenir,
-- Fatura + Satırlar + Cari Hareket + Stok Hareketi kaydedilir
-- ve Transaction COMMIT edilince kilit serbest kalır.
-- Hata olursa ROLLBACK olur → numara hiç atlanmamış olur!
```

### 3.3. Stratejik Index'ler
```sql
-- Kesinleşmiş faturalarda numara tekilliği (Taslaklarda NULL serbest)
CREATE UNIQUE NONCLUSTERED INDEX UX_Invoices_Company_InvoiceNumber
ON dbo.Invoices (CompanyId, InvoiceNumber)
WHERE InvoiceNumber IS NOT NULL;

-- Fatura listesi filtreleme ve sıralama
CREATE NONCLUSTERED INDEX IX_Invoices_Company_Direction_IssueDate
ON dbo.Invoices (CompanyId, Direction, IssueDate DESC)
INCLUDE (AccountId, InvoiceNumber, Status, PayableAmount, CurrencyCode, GibStatusCode);

-- Cari Ekstre sorgusu (Yürüyen bakiye için çok hızlı)
CREATE NONCLUSTERED INDEX IX_AccountTransactions_Account_Date
ON dbo.AccountTransactions (CompanyId, AccountId, TransactionDate, Id)
INCLUDE (Debit, Credit, TransactionType, Description, InvoiceId);
```

### 3.4. Yürüyen Bakiye (Running Balance) Cari Ekstre Sorgusu (T-SQL Window Function)
SQL bilginle parlayacağın yer — Cari ekstreyi belleğe çekmeden doğrudan SQL Server'da `SUM() OVER` ile hesapla:

```sql
SELECT
    t.Id,
    t.TransactionDate,
    t.TransactionType,
    t.Description,
    t.Debit,
    t.Credit,
    SUM(t.Debit - t.Credit) OVER (
        PARTITION BY t.AccountId
        ORDER BY t.TransactionDate, t.Id
        ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
    ) AS RunningBalance
FROM dbo.AccountTransactions t
WHERE t.CompanyId = @CompanyId
  AND t.AccountId = @AccountId
ORDER BY t.TransactionDate, t.Id;
```

---

## 4. Seed (Başlangıç Referans) Kod Listeleri

Migration sonrası otomatik yüklenecek GİB standart kodları (veritabanında lookup tabloları veya domain katalogları):
- **UN/ECE Birim Kodları:** `C62` (Adet), `KGM` (Kilogram), `MTR` (Metre), `MTK` (Metrekare), `LTR` (Litre), `HUR` (Saat), `DAY` (Gün), `MON` (Ay), `SET` (Takım), `BX` (Kutu).
- **KDV Oranları:** `%0`, `%1`, `%10`, `%20`.
- **Kısmi Tevkifat Kodları:** `601` (Yapım İşleri — 4/10), `604` (Yemek Servisi — 5/10), `616` (5018 Sayılı Kanun Diğer Hizmetler — 5/10), `627` (Servis Taşımacılığı — 5/10). *(Alt sınır 2026: KDV dahil 12.000 TL)*.
- **KDV İstisna Kodları:** `301` (11/1-a Mal İhracatı), `302` (11/1-a Hizmet İhracatı), `351` (KDV – İstisna Olmayan Diğer).
- **Mock GİB Mükellefler:** 5–10 adet gerçekçi test şirketi (geçerli checksum'lu örnek VKN'ler + PK alias'ları) ki ilk açılışta hemen e-Fatura ve e-Arşiv senaryoları test edilebilsin.
