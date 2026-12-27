# 04 — GİB UBL-TR 1.2.1 XML ve XSLT 1.0 Mühendislik Rehberi

> Yalçın’ın mesajındaki en kritik teknik not: **"Bir de XSLT kullanımına da bak, XML için elzemdir."**  
> Türkiye'deki e-dönüşüm ve ERP firmalarında (Logo, Uyumsoft, Sovos, QNB eFinans, EDM) bu bölümü bilen bir junior aday diğerlerinin çok önüne geçer.

---

## 1. XML + XSLT + XSD + Schematron İlişkisi (Büyük Resim)

Bir e-Fatura aslında PDF değildir; resmi ve yasal belge **XML dosyasıdır**. Dört temel katman birlikte çalışır:

| Katman | Dosya Uzantısı | Görevi |
|---|---|---|
| **UBL-TR XML** | `.xml` | Faturanın makine tarafından okunabilen ham verisi (satıcı, alıcı, satırlar, KDV, toplamlar, ETTN). |
| **XSD Şeması** | `.xsd` | XML'in *yapısal gramerini* denetler (etiket adları, sırası, veri tipi, zorunlu alanlar). |
| **Schematron** | `.sch` / C# Kuralları | XSD'nin yakalayamadığı *mantıksal iş kurallarını* denetler (matrah = satır toplamları, KDV %0 ise istisna kodu zorunlu, TCKN ise `cac:Person` zorunlu vb.). |
| **XSLT 1.0** | `.xslt` / `.xsl` | Ham XML'i insanın okuyabileceği ve yazdırabileceği **HTML** fatura tasarımına dönüştürür; Base64 olarak XML'in içine gömülür. |

```mermaid
flowchart LR
    DB["Fatura Verisi<br/>(MSSQL)"] --> BLDR["UblInvoiceBuilder<br/>(UBL-TR 1.2.1 XML)"]
    XSLT["Şirket XSLT Şablonu<br/>(Base64 Gömülür)"] --> BLDR
    BLDR --> VAL["XSD (XmlSchemaSet)<br/>+ İş Kuralı Doğrulama"]
    VAL --> TR["XslCompiledTransform<br/>+ ExtensionObject (QR SVG, Yazıyla)"]
    TR --> HTML["HTML Fatura Görünümü<br/>(Angular iframe Önizleme)"]
    HTML --> PDF["Electron Gizli Window<br/>printToPDF() → A4 PDF"]
```

---

## 2. Doğru GİB UBL-TR 1.2.1 XML Yapısı

Aşağıdaki XML, resmi OASIS UBL 2.1 / GİB UBL-TR namespace'leri ve matematiksel olarak tutarlı alanlarıyla **referans şablondur**:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<Invoice xmlns="urn:oasis:names:specification:ubl:schema:xsd:Invoice-2"
         xmlns:cac="urn:oasis:names:specification:ubl:schema:xsd:CommonAggregateComponents-2"
         xmlns:cbc="urn:oasis:names:specification:ubl:schema:xsd:CommonBasicComponents-2"
         xmlns:ext="urn:oasis:names:specification:ubl:schema:xsd:CommonExtensionComponents-2">

  <!-- Mali Mühür (XAdES) imzasının geleceği uzantı alanı -->
  <ext:UBLExtensions>
    <ext:UBLExtension>
      <ext:ExtensionContent />
    </ext:UBLExtension>
  </ext:UBLExtensions>

  <cbc:UBLVersionID>2.1</cbc:UBLVersionID>
  <cbc:CustomizationID>TR1.2</cbc:CustomizationID>
  <cbc:ProfileID>TICARIFATURA</cbc:ProfileID> <!-- TEMELFATURA | TICARIFATURA | EARSIVFATURA -->
  <cbc:ID>MTR2026000000001</cbc:ID>           <!-- 16 hane: 3 seri + 4 yıl + 9 sıra -->
  <cbc:CopyIndicator>false</cbc:CopyIndicator>
  <cbc:UUID>04e26a62-7c00-46d0-878c-6f7c60834525</cbc:UUID> <!-- 36 karakter ETTN -->
  <cbc:IssueDate>2026-12-27</cbc:IssueDate>
  <cbc:IssueTime>14:30:00</cbc:IssueTime>
  <cbc:InvoiceTypeCode>SATIS</cbc:InvoiceTypeCode> <!-- SATIS | IADE | TEVKIFAT | ISTISNA -->
  <cbc:Note>Yalnız Bin İki Yüz Türk Lirasıdır.</cbc:Note>
  <cbc:DocumentCurrencyCode>TRY</cbc:DocumentCurrencyCode>
  <cbc:LineCountNumeric>1</cbc:LineCountNumeric>

  <!-- Sadece e-Arşiv (ProfileID=EARSIVFATURA) ise Gönderim Tipi -->
  <!--
  <cac:AdditionalDocumentReference>
    <cbc:ID>9d3f6a21-4c8b-4e17-b2a9-61e0c5d47f83</cbc:ID>
    <cbc:IssueDate>2026-12-27</cbc:IssueDate>
    <cbc:DocumentTypeCode>SendingType</cbc:DocumentTypeCode>
    <cbc:DocumentType>ELEKTRONIK</cbc:DocumentType>
  </cac:AdditionalDocumentReference>
  -->

  <!-- XML İçine Gömülü XSLT Şablonu (Base64) -->
  <cac:AdditionalDocumentReference>
    <cbc:ID>04e26a62-7c00-46d0-878c-6f7c60834525</cbc:ID>
    <cbc:IssueDate>2026-12-27</cbc:IssueDate>
    <cbc:DocumentType>XSLT</cbc:DocumentType>
    <cac:Attachment>
      <cbc:EmbeddedDocumentBinaryObject characterSetCode="UTF-8"
                                          encodingCode="Base64"
                                          filename="MTR2026000000001.xslt"
                                          mimeCode="application/xml">
        <!-- UTF-8 XSLT içeriğinin Base64 hali buraya yazılır -->
      </cbc:EmbeddedDocumentBinaryObject>
    </cac:Attachment>
  </cac:AdditionalDocumentReference>

  <!-- SATICI (Tüzel Kişi - VKN) -->
  <cac:AccountingSupplierParty>
    <cac:Party>
      <cac:PartyIdentification>
        <cbc:ID schemeID="VKN">1111111111</cbc:ID>
      </cac:PartyIdentification>
      <cac:PartyName>
        <cbc:Name>Matrah Teknoloji A.Ş.</cbc:Name>
      </cac:PartyName>
      <cac:PostalAddress>
        <cbc:StreetName>Atatürk Bulvarı No:10</cbc:StreetName>
        <cbc:CitySubdivisionName>Seyhan</cbc:CitySubdivisionName>
        <cbc:CityName>Adana</cbc:CityName>
        <cac:Country><cbc:Name>Türkiye</cbc:Name></cac:Country>
      </cac:PostalAddress>
      <cac:PartyTaxScheme>
        <cac:TaxScheme><cbc:Name>Seyhan Vergi Dairesi</cbc:Name></cac:TaxScheme>
      </cac:PartyTaxScheme>
    </cac:Party>
  </cac:AccountingSupplierParty>

  <!-- ALICI (Gerçek Kişi / Şahıs - TCKN ise cac:Person ZORUNLUDUR!) -->
  <cac:AccountingCustomerParty>
    <cac:Party>
      <cac:PartyIdentification>
        <cbc:ID schemeID="TCKN">22222222222</cbc:ID>
      </cac:PartyIdentification>
      <cac:PostalAddress>
        <cbc:CitySubdivisionName>Çankaya</cbc:CitySubdivisionName>
        <cbc:CityName>Ankara</cbc:CityName>
        <cac:Country><cbc:Name>Türkiye</cbc:Name></cac:Country>
      </cac:PostalAddress>
      <cac:Person>
        <cbc:FirstName>Ahmet</cbc:FirstName>
        <cbc:FamilyName>Yılmaz</cbc:FamilyName>
      </cac:Person>
    </cac:Party>
  </cac:AccountingCustomerParty>

  <!-- GENEL VERGİ ÖZETİ -->
  <cac:TaxTotal>
    <cbc:TaxAmount currencyID="TRY">200.00</cbc:TaxAmount>
    <cac:TaxSubtotal>
      <cbc:TaxableAmount currencyID="TRY">1000.00</cbc:TaxableAmount>
      <cbc:TaxAmount currencyID="TRY">200.00</cbc:TaxAmount>
      <cbc:Percent>20</cbc:Percent>
      <cac:TaxCategory>
        <cac:TaxScheme>
          <cbc:Name>KDV</cbc:Name>
          <cbc:TaxTypeCode>0015</cbc:TaxTypeCode>
        </cac:TaxScheme>
      </cac:TaxCategory>
    </cac:TaxSubtotal>
  </cac:TaxTotal>

  <!-- FİNANSAL TOPLAMLAR -->
  <cac:LegalMonetaryTotal>
    <cbc:LineExtensionAmount currencyID="TRY">1000.00</cbc:LineExtensionAmount>
    <cbc:TaxExclusiveAmount currencyID="TRY">1000.00</cbc:TaxExclusiveAmount>
    <cbc:TaxInclusiveAmount currencyID="TRY">1200.00</cbc:TaxInclusiveAmount>
    <cbc:AllowanceTotalAmount currencyID="TRY">0.00</cbc:AllowanceTotalAmount>
    <cbc:PayableAmount currencyID="TRY">1200.00</cbc:PayableAmount>
  </cac:LegalMonetaryTotal>

  <!-- FATURA SATIRI -->
  <cac:InvoiceLine>
    <cbc:ID>1</cbc:ID>
    <cbc:InvoicedQuantity unitCode="C62">1</cbc:InvoicedQuantity>
    <cbc:LineExtensionAmount currencyID="TRY">1000.00</cbc:LineExtensionAmount>
    <cac:TaxTotal>
      <cbc:TaxAmount currencyID="TRY">200.00</cbc:TaxAmount>
      <cac:TaxSubtotal>
        <cbc:TaxableAmount currencyID="TRY">1000.00</cbc:TaxableAmount>
        <cbc:TaxAmount currencyID="TRY">200.00</cbc:TaxAmount>
        <cbc:Percent>20</cbc:Percent>
        <cac:TaxCategory>
          <cac:TaxScheme>
            <cbc:Name>KDV</cbc:Name>
            <cbc:TaxTypeCode>0015</cbc:TaxTypeCode>
          </cac:TaxScheme>
        </cac:TaxCategory>
      </cac:TaxSubtotal>
    </cac:TaxTotal>
    <cac:Item><cbc:Name>Yazılım Danışmanlık Hizmeti</cbc:Name></cac:Item>
    <cac:Price><cbc:PriceAmount currencyID="TRY">1000.00</cbc:PriceAmount></cac:Price>
  </cac:InvoiceLine>
</Invoice>
```

> **Çok Sık Yapılan 5 Hata (Senin Projen Bunlara Düşmeyecek):**
> 1. Namespace'i `ubl:common:...` yazmak yanlıştır; doğrusu `urn:oasis:names:specification:ubl:schema:xsd:CommonAggregateComponents-2` biçimindedir.
> 2. `TaxExclusiveAmount` vergi tutarı değil, **vergiler hariç matrahtır** (`LineExtensionAmount - AllowanceTotalAmount`).
> 3. Alıcı `TCKN` (11 hane) ise `cac:Party/cac:Person` (doğrudan `cac:Party` altında `FirstName` + `FamilyName`) zorunludur; `VKN` (10 hane) ise `cac:PartyName/cbc:Name` kullanılır.
> 4. C#'ta `Math.Round(val, 2)` varsayılan olarak Bankacı Yuvarlaması (`ToEven`) yapar; GİB için her zaman **`Math.Round(val, 2, MidpointRounding.AwayFromZero)`** kullanılır!
> 5. UBL-TR XSD şemaları katı **`<xs:sequence>` sırası** uygular (örneğin `TaxSubtotal` içinde `cbc:Percent`, daima `cac:TaxCategory` öncesinde gelmelidir). Doğrulama otoritesi her zaman resmi GİB `xsdrt/` dosyalarıdır.

---

## 2.1. Özel Senaryo XML Blokları (Tevkifat, İstisna, İade, Döviz, Kabul/Red)

### A. Tevkifat (`InvoiceTypeCode = TEVKIFAT` — Örn. `601` Yapım İşleri 4/10)
```xml
<!-- Hesaplanan KDV (TaxTotal) bloğundan hemen sonra eklenir -->
<cac:WithholdingTaxTotal>
  <cbc:TaxAmount currencyID="TRY">1600.00</cbc:TaxAmount> <!-- 4000 TL KDV'nin %40'ı -->
  <cac:TaxSubtotal>
    <cbc:TaxableAmount currencyID="TRY">4000.00</cbc:TaxableAmount> <!-- Hesaplanan KDV -->
    <cbc:TaxAmount currencyID="TRY">1600.00</cbc:TaxAmount>
    <cbc:Percent>40</cbc:Percent> <!-- 4/10 oranı -->
    <cac:TaxCategory>
      <cac:TaxScheme>
        <cbc:Name>Yapım İşleri</cbc:Name>
        <cbc:TaxTypeCode>601</cbc:TaxTypeCode>
      </cac:TaxScheme>
    </cac:TaxCategory>
  </cac:TaxSubtotal>
</cac:WithholdingTaxTotal>
<!-- LegalMonetaryTotal.PayableAmount = TaxInclusiveAmount - 1600.00 -->
```
*(2026 kuralı: KDV dahil **12.000 TL** altındaki faturalarda kısmi tevkifat uygulanmaz; `TaxRulesValidationHandler` bunu denetler.)*

### B. KDV İstisnası (`InvoiceTypeCode = ISTISNA` — Örn. `301` Mal İhracatı, %0 KDV)
```xml
<cac:TaxSubtotal>
  <cbc:TaxableAmount currencyID="TRY">10000.00</cbc:TaxableAmount>
  <cbc:TaxAmount currencyID="TRY">0.00</cbc:TaxAmount>
  <cbc:Percent>0</cbc:Percent>
  <cac:TaxCategory>
    <cbc:TaxExemptionReasonCode>301</cbc:TaxExemptionReasonCode>
    <cbc:TaxExemptionReason>KDVK 11/1-a Mal İhracatı</cbc:TaxExemptionReason>
    <cac:TaxScheme>
      <cbc:Name>KDV</cbc:Name>
      <cbc:TaxTypeCode>0015</cbc:TaxTypeCode>
    </cac:TaxScheme>
  </cac:TaxCategory>
</cac:TaxSubtotal>
```

### C. İade Faturası (`InvoiceTypeCode = IADE`) & Dövizli Fatura (`USD`/`EUR`)
```xml
<!-- İade edilen orijinal faturaya referans -->
<cac:BillingReference>
  <cac:InvoiceDocumentReference>
    <cbc:ID>MTR2026000000001</cbc:ID>
    <cbc:IssueDate>2026-12-20</cbc:IssueDate>
    <cbc:DocumentType>IADE</cbc:DocumentType>
  </cac:InvoiceDocumentReference>
</cac:BillingReference>

<!-- DocumentCurrencyCode != TRY ise kur bilgisi -->
<cac:PricingExchangeRate>
  <cbc:SourceCurrencyCode>USD</cbc:SourceCurrencyCode>
  <cbc:TargetCurrencyCode>TRY</cbc:TargetCurrencyCode>
  <cbc:CalculationRate>35.5000</cbc:CalculationRate>
  <cbc:Date>2026-12-27</cbc:Date>
</cac:PricingExchangeRate>
```

### D. Ticari Fatura Uygulama Yanıtı (`ApplicationResponse` — `KABUL` / `RED`)
Alıcı, gelen `TICARIFATURA` için 8 gün içinde bu XML'i üretip Mock GİB'e gönderir:
```xml
<?xml version="1.0" encoding="UTF-8"?>
<ApplicationResponse xmlns="urn:oasis:names:specification:ubl:schema:xsd:ApplicationResponse-2"
    xmlns:cac="urn:oasis:names:specification:ubl:schema:xsd:CommonAggregateComponents-2"
    xmlns:cbc="urn:oasis:names:specification:ubl:schema:xsd:CommonBasicComponents-2">
  <cbc:UBLVersionID>2.1</cbc:UBLVersionID>
  <cbc:CustomizationID>TR1.2</cbc:CustomizationID>
  <cbc:ProfileID>TICARIFATURA</cbc:ProfileID>
  <cbc:ID>YAN2026000000001</cbc:ID>
  <cbc:UUID>77a1b2c3-4444-5555-6666-777788889999</cbc:UUID>
  <cbc:IssueDate>2026-12-28</cbc:IssueDate>
  <cbc:IssueTime>10:15:00</cbc:IssueTime>
  <cac:SenderParty>
    <cac:PartyIdentification><cbc:ID schemeID="VKN">2222222222</cbc:ID></cac:PartyIdentification>
    <cac:PartyName><cbc:Name>Alıcı Firma A.Ş.</cbc:Name></cac:PartyName>
  </cac:SenderParty>
  <cac:ReceiverParty>
    <cac:PartyIdentification><cbc:ID schemeID="VKN">1111111111</cbc:ID></cac:PartyIdentification>
    <cac:PartyName><cbc:Name>Matrah Teknoloji A.Ş.</cbc:Name></cac:PartyName>
  </cac:ReceiverParty>
  <cac:DocumentResponse>
    <cac:Response>
      <cbc:ResponseCode>RED</cbc:ResponseCode> <!-- KABUL veya RED -->
      <cbc:Description>Birim fiyat sözleşme mutabakatı ile uyuşmamaktadır.</cbc:Description>
    </cac:Response>
    <cac:DocumentReference>
      <cbc:ID>MTR2026000000001</cbc:ID>
      <cbc:IssueDate>2026-12-27</cbc:IssueDate>
      <cbc:DocumentTypeCode>INVOICE</cbc:DocumentTypeCode>
      <cbc:UUID>04e26a62-7c00-46d0-878c-6f7c60834525</cbc:UUID>
    </cac:DocumentReference>
  </cac:DocumentResponse>
</ApplicationResponse>
```

---

## 3. Matematiksel Formüller ve Kuruş Farkı Dengeleme

1. **Satır Net Tutarı:** `LineNet = Round((Quantity * UnitPrice) - DiscountAmount, 2, AwayFromZero)`
2. **Satır Toplamı:** `LineExtensionAmount = Sum(LineNet)`
3. **Matrah:** `TaxExclusiveAmount = LineExtensionAmount - AllowanceTotalAmount`
4. **KDV Hesabı & Kuruş Dengeleme:**
   - Aynı KDV oranındaki satırların tek tek hesaplanan KDV toplamı ile o orandaki toplam matrah üzerinden hesaplanan KDV arasında `±0.01 TL` fark çıkabilir.
   - Fark varsa en yüksek tutarlı satırın `VatAmount` değerine `±0.01 TL` eklenerek satır toplamları ile `TaxTotal` tam eşitlenir.
5. **Vergiler Dahil:** `TaxInclusiveAmount = TaxExclusiveAmount + TotalVatAmount`
6. **Ödenecek Tutar:**
   - Standart satış: `PayableAmount = TaxInclusiveAmount`
   - Tevkifatlı (`TEVKIFAT`): `PayableAmount = TaxInclusiveAmount - WithholdingTaxAmount`

---

## 4. GİB Karekod (QR Code) JSON Standardı

GİB kılavuzuna göre e-Fatura ve e-Arşiv görsellerinin **sağ üst köşesinde** aşağıdaki JSON yapısını içeren Karekod yer alır:

```json
{
  "vkntckn": "1111111111",
  "avkntckn": "22222222222",
  "senaryo": "TICARIFATURA",
  "tip": "SATIS",
  "tarih": "2026-12-27",
  "no": "MTR2026000000001",
  "ettn": "04e26a62-7c00-46d0-878c-6f7c60834525",
  "parabirimi": "TRY",
  "malhizmettoplam": "1000.00",
  "kdvmatrah(20)": "1000.00",
  "hesaplanankdv(20)": "200.00",
  "vergidahil": "1200.00",
  "odenecek": "1200.00"
}
```
*Dinamik KDV kuralı:* Faturada hem `%10` hem `%20` KDV'li satır varsa her oran için ayrı `kdvmatrah(10)`, `hesaplanankdv(10)`, `kdvmatrah(20)`, `hesaplanankdv(20)` anahtarları üretilir.

---

## 5. .NET 10'da Güvenli ve Yüksek Performanslı XSLT 1.0 Motoru

### 5.1. Kritik Güvenlik & Uyumluluk Kuralları
1. **`.NET 10`'da `<msxsl:script>` çalışmaz!** Eski .NET Framework örneklerinde XSLT içine gömülen C#/JScript blokları modern .NET'te güvenlik gerekçesiyle yasaktır.
2. **Güvenli ve Modern Çözüm (`XsltArgumentList.AddExtensionObject`):**
   - `XsltSettings.Default` (`EnableScript = false`, `EnableDocumentFunction = false`) kullanılır!
   - `XmlResolver = null` verilerek SSRF ve yerel dosya okuma saldırıları engellenir.
   - `XmlReaderSettings { DtdProcessing = DtdProcessing.Prohibit, XmlResolver = null }` ile **XXE (XML External Entity)** ve **Billion Laughs DoS** saldırıları engellenir.
   - `AddExtensionObject("urn:matrah-xslt", new MatrahXsltExtensions())` metodu `EnableScript = false` iken de **sorunsuz çalışır!** Böylece:
     - `QRCoder` (`SvgQRCode`) ile tamamen çevrimdışı, Windows GDI+'a bağımlı olmayan saf **SVG Karekod** üretilir.
     - Tutarı Türkçeye çeviren `AmountToTurkishWords(decimal amount, string currency)` metodu ("Yalnız Bin İki Yüz Türk Lirası") XSLT içinden çağrılır.
3. **Performans (Decorator Cache):**
   - `XslCompiledTransform` thread-safe'tir ama her çağrıda `Load()` etmek pahalıdır. Şablonlar `ConcurrentDictionary<string, XslCompiledTransform>` (SHA-256 içerik hash'i anahtarıyla) içinde önbelleklenir.

### 5.2. C# Uygulama İskeleti (.NET 10)

```csharp
using System.Text;
using System.Xml;
using System.Xml.Xsl;
using QRCoder;

public sealed class MatrahXsltExtensions
{
    public string GenerateQrSvg(string qrJson)
    {
        if (string.IsNullOrWhiteSpace(qrJson)) return string.Empty;
        using var gen = new QRCodeGenerator();
        using var data = gen.CreateQrCode(qrJson, QRCodeGenerator.ECCLevel.M);
        using var svg = new SvgQRCode(data);
        return svg.GetGraphic(4);
    }

    public string FormatTrDate(string isoDate) =>
        DateOnly.TryParse(isoDate, out var d) ? d.ToString("dd.MM.yyyy") : isoDate;
}

public sealed class XsltTransformService
{
    public string TransformToHtml(string ublXml, string xsltContent, string qrJson, string? logoBase64)
    {
        var readerSettings = new XmlReaderSettings
        {
            DtdProcessing = DtdProcessing.Prohibit,
            XmlResolver = null
        };

        var xslt = new XslCompiledTransform();
        using (var xsltReader = XmlReader.Create(new StringReader(xsltContent), readerSettings))
        {
            // Güvenli mod: script ve document() kapalı, resolver null!
            xslt.Load(xsltReader, XsltSettings.Default, stylesheetResolver: null);
        }

        var args = new XsltArgumentList();
        args.AddExtensionObject("urn:matrah-xslt", new MatrahXsltExtensions());
        args.AddParam("QrJson", "", qrJson);
        args.AddParam("LogoBase64", "", logoBase64 ?? string.Empty);

        var sb = new StringBuilder();
        using var xmlReader = XmlReader.Create(new StringReader(ublXml), readerSettings);
        using var stringWriter = new StringWriter(sb);
        // KRİTİK: xslt.OutputSettings kullanılmalı! Aksi halde method="html" ve
        // disable-output-escaping="yes" yok sayılır ve <svg> karekod &lt;svg&gt; olarak bozulur.
        var writerSettings = xslt.OutputSettings?.Clone() ?? new XmlWriterSettings();
        using var xmlWriter = XmlWriter.Create(stringWriter, writerSettings);
        xslt.Transform(xmlReader, args, xmlWriter);
        return sb.ToString();
    }
}
```

### 5.3. Örnek XSLT 1.0 Şablon İskeleti (GİB Uyumlu)

```xml
<?xml version="1.0" encoding="UTF-8"?>
<xsl:stylesheet version="1.0"
    xmlns:xsl="http://www.w3.org/1999/XSL/Transform"
    xmlns:inv="urn:oasis:names:specification:ubl:schema:xsd:Invoice-2"
    xmlns:cac="urn:oasis:names:specification:ubl:schema:xsd:CommonAggregateComponents-2"
    xmlns:cbc="urn:oasis:names:specification:ubl:schema:xsd:CommonBasicComponents-2"
    xmlns:mx="urn:matrah-xslt"
    exclude-result-prefixes="inv cac cbc mx">

  <xsl:output method="html" encoding="UTF-8" omit-xml-declaration="yes" indent="yes" />
  <xsl:param name="QrJson" />
  <xsl:param name="LogoBase64" />

  <xsl:decimal-format name="tr" decimal-separator="," grouping-separator="." />

  <xsl:template match="/inv:Invoice">
    <html lang="tr">
      <head>
        <meta charset="UTF-8" />
        <style>
          body { font-family: Arial, sans-serif; font-size: 11px; color: #111; margin: 20px; }
          .header { display: flex; justify-content: space-between; border-bottom: 2px solid #222; padding-bottom: 10px; }
          .qr-box svg { width: 110px; height: 110px; }
          table { width: 100%; border-collapse: collapse; margin-top: 14px; }
          th, td { border: 1px solid #444; padding: 6px; text-align: left; }
          .num { text-align: right; }
          @media print { @page { size: A4; margin: 12mm; } }
        </style>
      </head>
      <body>
        <div class="header">
          <div>
            <h2><xsl:value-of select="cac:AccountingSupplierParty/cac:Party/cac:PartyName/cbc:Name" /></h2>
            <div>VKN: <xsl:value-of select="cac:AccountingSupplierParty/cac:Party/cac:PartyIdentification/cbc:ID" /></div>
          </div>
          <div>
            <h3>e-FATURA (<xsl:value-of select="cbc:ProfileID" />)</h3>
            <div>Fatura No: <b><xsl:value-of select="cbc:ID" /></b></div>
            <div>Tarih: <xsl:value-of select="mx:FormatTrDate(cbc:IssueDate)" /></div>
            <div>ETTN: <xsl:value-of select="cbc:UUID" /></div>
          </div>
          <div class="qr-box">
            <xsl:value-of select="mx:GenerateQrSvg($QrJson)" disable-output-escaping="yes" />
          </div>
        </div>

        <table>
          <thead>
            <tr>
              <th>#</th><th>Mal / Hizmet</th><th class="num">Miktar</th>
              <th class="num">Birim Fiyat</th><th class="num">KDV %</th><th class="num">Tutar</th>
            </tr>
          </thead>
          <tbody>
            <xsl:for-each select="cac:InvoiceLine">
              <tr>
                <td><xsl:value-of select="cbc:ID" /></td>
                <td><xsl:value-of select="cac:Item/cbc:Name" /></td>
                <td class="num"><xsl:value-of select="cbc:InvoicedQuantity" /> (<xsl:value-of select="cbc:InvoicedQuantity/@unitCode" />)</td>
                <td class="num"><xsl:value-of select="format-number(cac:Price/cbc:PriceAmount, '#.##0,00', 'tr')" /></td>
                <td class="num">%<xsl:value-of select="cac:TaxTotal/cac:TaxSubtotal/cbc:Percent" /></td>
                <td class="num"><xsl:value-of select="format-number(cbc:LineExtensionAmount, '#.##0,00', 'tr')" /></td>
              </tr>
            </xsl:for-each>
          </tbody>
        </table>

        <p style="text-align:right; font-size:13px;">
          <b>Ödenecek Tutar: </b>
          <xsl:value-of select="format-number(cac:LegalMonetaryTotal/cbc:PayableAmount, '#.##0,00', 'tr')" />
          <xsl:text> </xsl:text>
          <xsl:value-of select="cbc:DocumentCurrencyCode" />
        </p>
      </body>
    </html>
  </xsl:template>
</xsl:stylesheet>
```

---

## 6. Harici/Yerel XML'den Gömülü XSLT Çıkarma Özelliği

Masaüstü uygulamasındaki **"Yerel XML Görüntüleyici"** şöyle çalışır:
1. Kullanıcı Electron penceresine gerçek bir GİB `.xml` dosyası bırakır.
2. Backend (veya güvenli XPath okuyucu) `//cac:AdditionalDocumentReference[cbc:DocumentType='XSLT']/cac:Attachment/cbc:EmbeddedDocumentBinaryObject` düğümünü okur.
3. Base64 içeriği UTF-8'e decode eder (`Convert.FromBase64String`).
4. Eğer dış XML'deki XSLT içinde `<msxsl:script>` varsa bunu yakalayıp kullanıcıya bilgi verir ve Matrah'ın güvenli varsayılan XSLT'sine (fallback) düşerek faturayı yine de eksiksiz görüntüler!

---

## 7. GİB Resmi XSD Doğrulama (`XmlSchemaSet`)

1. `ebelge.gib.gov.tr` üzerindeki güncel **UBL-TR Paketi**nden `xsdrt/maindoc/UBL-Invoice-2.1.xsd` ve `xsdrt/common/*.xsd` dosyaları `Matrah.Infrastructure/EDocument/Schemas/` klasörüne konur.
2. `XmlSchemaSet` uygulama açılışında **bir kez** `Compile()` edilip Singleton olarak saklanır (her istekte tekrar derlenmez!).
3. Üretilen her XML, `XmlReaderSettings { ValidationType = ValidationType.Schema, Schemas = compiledSet }` üzerinden geçirilerek yapısal olarak `%100` GİB uyumlu olduğu kanıtlanır.
4. `Matrah.UnitTests` içine "üretilen her senaryo (Temel, Ticari, e-Arşiv, Tevkifat, İstisna, TCKN şahıs, VKN tüzel) XSD testinden geçer" birim testleri yazılır!
