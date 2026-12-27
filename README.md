# MatrahDesk

MatrahDesk, Türkiye odaklı bir ön muhasebe masaüstü uygulamasının portföy projesidir. Bu repo sistemin mimarisini, veri modelini ve geliştirme yol haritasını bir araya getirir.

## Projeler

| Repo | İçerik |
| --- | --- |
| [MatrahDesk](https://github.com/sturansahin/MatrahDesk) | Mimari kararlar, kullanıcı akışları ve yol haritası |
| [matrah-api](https://github.com/sturansahin/matrah-api) | .NET 10, EF Core ve SQL Server ile REST API |
| [matrah-desktop](https://github.com/sturansahin/matrah-desktop) | Angular, Angular Material ve Electron ile Windows istemcisi |

## Yerel demo

1. API reposundaki kurulum adımlarıyla SQL Server ve API'yi başlat.
2. Masaüstü reposundaki kurulum adımlarıyla Electron uygulamasını aç.
3. Giriş ekranında `http://localhost:5080` adresini test et ve sentetik bilgilerle bir demo şirketi oluştur.

| Adım | Kılavuz |
| --- | --- |
| API ve veritabanı kurulumu | [matrah-api](https://github.com/sturansahin/matrah-api#yerel-kurulum) |
| Windows istemcisini çalıştırma | [matrah-desktop](https://github.com/sturansahin/matrah-desktop#yerel-kurulum) |

## Mimari

| Belge | Kapsam |
| --- | --- |
| [Genel bakış](docs/00-BASLANGIC-VE-GENEL-BAKIS.md) | Proje yapısı ve teknoloji seçimi |
| [Kullanıcı akışları](docs/01-IS-SENARYOSU-VE-KULLANICI-AKISLARI.md) | İş senaryoları, fatura yaşam döngüsü ve ekranlar |
| [SQL Server veri modeli](docs/02-VERITABANI-TASARIMI-MSSQL.md) | Şirket ayrımı, fatura numaralandırma ve cari ekstre |
| [API mimarisi](docs/03-BACKEND-MIMARISI-DOTNET-VE-PATTERN.md) | Katmanlar, tasarım kararları ve planlanan API sözleşmesi |
| [UBL-TR ve XSLT tasarımı](docs/04-UBL-TR-XML-VE-XSLT-REHBERI.md) | Planlanan e-belge üretimi, doğrulama ve önizleme |
| [Masaüstü ve mobil tasarım](docs/05-MASAUSTU-ANGULAR-ELECTRON-VE-MOBIL-FLUTTER.md) | Electron süreçleri, yerel depolama ve mobil istemci planı |
| [Yol haritası ve Git akışı](docs/06-FAZLI-UYGULAMA-PLANI-GIT-FLOW-VE-KURULUM.md) | Fazların kapsamı, bitiş ölçütleri ve dal düzeni |

## Geliştirme durumu

- **Faz 0 · v0.1.0** — Şirket kaydı, oturum açma, profil yönetimi, API sağlık kontrolü ve masaüstü kabuğu.
- **Faz 1** — Cari ve ürün kartları, satış faturası, stok hareketi, tahsilat ve cari ekstre.
- **Sonraki fazlar** — UBL-TR, XSLT, GİB entegrasyonu simülasyonu ve mobil istemci.

Yerel geliştirmede sentetik şirket ve müşteri bilgileri kullan.
