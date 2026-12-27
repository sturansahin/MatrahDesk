# MatrahDesk — Mimari Planlama ve E-Dönüşüm Dokümantasyonu

**Matrah** *(Masaüstü Sürümü: **MatrahDesk**)*; **.NET 10 Web API (MSSQL)**, **Angular 22 + Electron** masaüstü uygulaması ve **Flutter** mobil istemcisinden oluşan, Türkiye **GİB e-Fatura / e-Arşiv (UBL-TR 1.2.1 & XSLT 1.0)** standartlarına uyumlu Ön Muhasebe & E-Dönüşüm platformunun tam mimari planlama dokümantasyonudur.

## Plan Dosyaları (Okuma Sırası)

| # | Dosya | İçerik |
|---|---|---|
| 00 | [Başlangıç ve Genel Bakış](./00-BASLANGIC-VE-GENEL-BAKIS.md) | Zihinsel model, 3 ayrı repo mimarisi, 2026 güncel teknoloji yığını |
| 01 | [İş Senaryosu ve Kullanıcı Akışları](./01-IS-SENARYOSU-VE-KULLANICI-AKISLARI.md) | 2026 GİB mevzuatı, fatura yaşam döngüsü, masaüstü özellikleri ve ekran listesi |
| 02 | [Veritabanı Tasarımı (MSSQL)](./02-VERITABANI-TASARIMI-MSSQL.md) | ERD şeması, tablo/index kuralları, `UPDLOCK/HOLDLOCK` ardışık fatura no ve cari ekstre |
| 03 | [Backend Mimarisi (.NET 10) ve Design Pattern'ler](./03-BACKEND-MIMARISI-DOTNET-VE-PATTERN.md) | 4+1 Clean-Layered yapı, 9 klasik Design Pattern ve REST API sözleşmesi |
| 04 | [GİB UBL-TR 1.2.1 XML ve XSLT 1.0 Rehberi](./04-UBL-TR-XML-VE-XSLT-REHBERI.md) | XML şablonları (`SATIS`, `TEVKIFAT`, `ISTISNA`, `IADE`, `ApplicationResponse`), Karekod JSON/SVG ve güvenli XSLT motoru |
| 05 | [Masaüstü (Angular 22 + Electron) ve Mobil (Flutter)](./05-MASAUSTU-ANGULAR-ELECTRON-VE-MOBIL-FLUTTER.md) | Güvenli IPC, `matrah://` protokolü, `safeStorage`, gizli `printToPDF()`, `.exe` paketleme ve Flutter mimarisi |
| 06 | [Fazlı Uygulama Planı, Git Flow ve Kurulum](./06-FAZLI-UYGULAMA-PLANI-GIT-FLOW-VE-KURULUM.md) | Windows kurulum listesi, 5 günlük ısınma, Git Flow + CI, Faz 0–5 yol haritası ve mülakat hazırlığı |

## Planlanan Uygulama Repoları
- `matrah-api` — .NET 10 LTS Web API + EF Core 10 + MSSQL + UBL-TR/XSLT Motoru
- `matrah-desktop` — Angular 22 + Electron Windows Masaüstü Uygulaması (`.exe`)
- `matrah-mobile` — Flutter Mobil Yönetici & Onay Uygulaması
