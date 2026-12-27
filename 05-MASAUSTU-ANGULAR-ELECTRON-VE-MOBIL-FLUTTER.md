# 05 — Masaüstü Uygulaması (Angular 22 + Electron) ve Mobil (Flutter) Mimarisi

Bu doküman, hem Yalçın’ın **`.NET + Angular + ayrı repo (+ Flutter)`** yönlendirmesini hem de senin **masaüstü uygulaması öğrenme** hedefini en temiz biçimde birleştirir.

---

## 1. Masaüstü Teknolojisi Kararı: Neden Angular 22 + Electron?

| Seçenek | Artıları | Eksileri | Karar |
|---|---|---|---|
| **Angular 22 + Electron** | Yalçın'ın istediği Angular'ı birebir öğrenirsin; tek dil (TypeScript); gizli `BrowserWindow.printToPDF()` ile XSLT → A4 PDF anında çalışır; `electron-builder` ile tek tık Windows `.exe` (NSIS); aynı kod web'de de açılır. | Kurulum paketi ~90–120 MB (gömülü Chromium). | **SEÇİLDİ** (Hem CV hem öğrenme için en yüksek verim) |
| **Angular 22 + Tauri** | Küçük `.exe` (~15 MB), düşük RAM. | Sıfırdan **Rust** öğrenmen gerekir; HTML → PDF için harici araç gerekir; yeni başlayan için odak dağıtır. | Önerilmez (ilk proje için gereksiz yük) |
| **WPF / Avalonia / MAUI** | Saf .NET masaüstü. | Yalçın'ın özellikle vurguladığı **Angular** yetkinliğini kazandırmaz; Logo/kurumsal web+Angular ilanlarına hazırlamaz. | Önerilmez |

---

## 2. Angular 22'ye Sıfırdan Başlayanlar İçin 5 Temel Kavram

Eski YouTube videolarında göreceğin `NgModule`, `*ngIf`, `*ngFor` artık **eski (legacy)** yöntemdir. 2026'da modern **Angular 22** çok daha sadedir:

1. **Standalone Components (Modülsüz Yapı):** Her ekran/bileşen tek başına yaşar (`standalone: true` varsayılandır).
2. **Signals (`signal`, `computed`, `input`, `output`):** Veriyi reaktif tutmanın en basit yolu. Bir `signal` değiştiğinde ekranda sadece o kısım güncellenir (Zoneless performans!).
3. **Modern Şablon Kontrol Akışı (`@if`, `@for`, `@empty`):** HTML içinde doğrudan okunabilir bloklar yazarsın.
4. **Services & `HttpClient` (with Fetch) + Functional Interceptor:** `.NET API`'ye giden tüm HTTP isteklerini tek merkezden yönetir, her isteğe JWT `Bearer` token'ı otomatik eklersin.
5. **Reactive Forms (`FormGroup`, `FormArray`):** Fatura oluşturma ekranındaki dinamik satır ekleme/silme, anlık toplam ve KDV hesaplama için idealdir.

**UI Kütüphanesi Seçimi:** **Angular Material 22 + Tailwind CSS** (100% MIT açık kaynak, resmi Angular ekibi desteği, sıfır lisans kısıtı). *(Not: Türkiye'deki bazı kurumsal ekipler **PrimeNG** de kullanır; ancak PrimeNG v22 ile PrimeUI ticari/topluluk lisans modeline geçtiği için açık portföy projesinde Angular Material 22 + Tailwind en pürüzsüz tercihtir.)*

---

## 3. `matrah-desktop` Repo Klasör Yapısı

```text
matrah-desktop/
├── electron/                         # Masaüstü (Node.js Main Process + Güvenli Preload)
│   ├── main.ts                       # BrowserWindow, matrah:// protokolü, IPC handler'ları, printToPDF
│   ├── preload.ts                    # contextBridge.exposeInMainWorld('matrahDesktop', ...)
│   ├── ipc/
│   │   ├── pdf.handler.ts            # Gizli BrowserWindow ile HTML → A4 PDF üretimi
│   │   ├── files.handler.ts          # Native Save/Open Dialog (XML/PDF/XSLT dosya işlemleri)
│   │   └── storage.handler.ts        # Electron safeStorage ile şifreli token saklama
│   └── tsconfig.electron.json
├── src/                              # Angular 22 Uygulaması (Renderer Process)
│   ├── app/
│   │   ├── core/                     # AuthService, ApiService, DesktopBridgeService, Interceptors, Guards
│   │   ├── shared/                   # Tekrar kullanılan bileşenler (VKN doğrulayıcı, Para pipe, Durum rozeti)
│   │   └── features/
│   │       ├── auth/                 # Giriş & Şirket kaydı
│   │       ├── dashboard/            # Özet KPI & grafikler
│   │       ├── accounts/             # Cari listesi, form, ekstre
│   │       ├── products/             # Ürün & hizmet kartları
│   │       ├── invoices/             # Fatura listesi, dinamik oluşturma formu, XSLT önizleme
│   │       ├── inbox/                # Gelen e-Faturalar & Kabul/Red
│   │       ├── payments/             # Tahsilat & ödeme
│   │       ├── xslt-studio/          # XSLT şablon yönetimi & yerel XML sürükle-bırak aracı
│   │       └── settings/             # Şirket, seri/sıra, kullanıcı ayarları
│   ├── types/electron.d.ts           # window.matrahDesktop TypeScript tip tanımı
│   └── index.html                    # <base href="./">
├── build/                            # Windows icon.ico vb. paketleme kaynakları
├── angular.json
└── package.json                      # electron-builder NSIS x64 yapılandırması
```

---

## 4. Electron Masaüstü Mimarisi ve Altın Güvenlik Kuralları

Electron iki ayrı süreçte çalışır:
- **Main Process (`electron/main.ts`):** Node.js ortamıdır; Windows dosya sistemi, yazdırma, pencere kontrolü ve şifreli depolama buradadır.
- **Renderer Process (`src/` — Angular):** Chromium içinde çalışan arayüzdür; **asla doğrudan dosya sistemine veya Node.js'e erişemez!**

### 4.1. Güvenlik Standartları ve `safeStorage` (Windows DPAPI)
- `contextIsolation: true`
- `nodeIntegration: false`
- `sandbox: true`
- İletişim yalnızca **`preload.ts`** içindeki `contextBridge.exposeInMainWorld` üzerinden tanımlanan dar, tip güvenli metotlarla (`ipcRenderer.invoke`) yapılır.
- **Preload Derleme Tuzağı (`esbuild`):** `sandbox: true` aktifken Electron preload dosyası ham ESM veya keyfi Node modüllerini desteklemez. Bu yüzden `electron/main.ts` ve `electron/preload.ts` dosyaları **`esbuild`** ile tek parça CommonJS (`dist-electron/main.js`, `dist-electron/preload.js`, `external: ['electron']`) olarak derlenir.
- **Şifreli Token Saklama (`safeStorage`):** JWT Refresh Token asla `localStorage`'a düz metin olarak yazılmaz! Main Process içindeki `safeStorage.encryptString()` Windows **DPAPI** kullanarak token'ı aktif Windows kullanıcısına özel şifreler ve kullanıcı veri dizinine (`app.getPath('userData')`) binary olarak kaydeder. Access Token yalnızca Angular belleğinde (signal/service) tutulur.

### 4.2. Masaüstü ↔ Backend Bağlantı Modları (Client-Server & Demo)
Gerçek kurumsal muhasebe masaüstü uygulamalarında (Logo/Mikro gibi) olduğu gibi iki kullanım modu desteklenir:
1. **Kurumsal İstemci-Sunucu Modu (Varsayılan):** `MatrahDesk.exe` açıldığında giriş ekranında yapılandırılabilir **"Sunucu Adresi (API URL)"** alanı (varsayılan `https://localhost:7001`) ve **"Bağlantıyı Test Et"** (`GET /health`) butonu bulunur. Böylece aynı `.NET API` + `MSSQL` sunucusuna şirketteki birden fazla masaüstü bilgisayardan ve Flutter mobilden bağlanılabilir.
2. **Tek Makine Demo Modu:** Geliştirme veya mülakat demosu sırasında `matrah-api` içindeki `docker-compose.yml` (veya `dotnet run`) tek komutla ayağa kaldırılır, `MatrahDesk` doğrudan `localhost` üzerinden bağlanır.

### 4.3. Özel Protokol (`matrah://`) ve `HashLocationStrategy`
Üretim `.exe` paketinde Angular dosyalarını `file://` ile açarsan tarayıcı `Origin: null` gönderir ve `.NET API` ile CORS sorunları çıkar. Bunun modern ve güvenli çözümü:
1. Electron `app.whenReady()` öncesinde `protocol.registerSchemesAsPrivileged([{ scheme: 'matrah', privileges: { standard: true, secure: true, supportFetchAPI: true, corsEnabled: true } }])` kaydedilir.
2. `protocol.handle('matrah', ...)` ile derlenmiş Angular `dist/.../browser` klasörü sunulur (`matrah://app/index.html`).
3. Angular tarafında `provideRouter(routes, withHashLocation())` ve `<base href="./">` kullanılır.
4. `.NET API` CORS listesinde `http://localhost:4200` (geliştirme) ve `matrah://app` (üretim) açıkça izinli olur.

### 4.4. XSLT Fatura Önizleme ve Gizli Pencere ile A4 PDF Üretimi

1. **Ekranda Önizleme (Angular):** Backend'den gelen XSLT → HTML string'i `DomSanitizer` ile güvenli biçimde bir `<iframe [srcdoc]="safeHtml" sandbox="allow-same-origin">` içine basılır (fatura CSS'i uygulamanın CSS'ini bozmaz!).
2. **A4 PDF Kaydetme (Electron Main Process):**
   - Angular `window.matrahDesktop.exportInvoicePdf(htmlContent, 'MTR2026000000001.pdf')` çağırır.
   - Main Process `dialog.showSaveDialog` ile kullanıcıya Windows kaydetme penceresini açar.
   - Görünmez bir pencere (`new BrowserWindow({ show: false })`) oluşturur, HTML'i yükler, `await win.webContents.printToPDF({ pageSize: 'A4', printBackground: true })` ile PDF buffer üretir, seçilen yola yazar ve gizli pencereyi `destroy()` ile temizler!
   - Bu yöntemde harici Puppeteer/wkhtmltopdf kurulumuna gerek kalmaz ve çıktı piksel kusursuzluğunda A4 PDF olur.

### 4.5. Masaüstünden Yerel XML Açma ve Arşivleme IPC Sözleşmesi

```typescript
// src/types/electron.d.ts
export interface MatrahDesktopApi {
  exportInvoicePdf(html: string, defaultFileName: string): Promise<{ saved: boolean; path?: string }>;
  saveTextFile(content: string, defaultFileName: string, extension: 'xml' | 'xslt'): Promise<{ saved: boolean; path?: string }>;
  openLocalXmlFile(): Promise<{ canceled: boolean; fileName?: string; content?: string }>;
  exportMonthlyArchive(files: Array<{ name: string; contentBase64: string }>): Promise<{ savedCount: number; folder?: string }>;
  saveSecureToken(key: string, value: string): Promise<void>;
  getSecureToken(key: string): Promise<string | null>;
  clearSecureToken(key: string): Promise<void>;
}

declare global {
  interface Window {
    matrahDesktop?: MatrahDesktopApi; // Opsiyonel: Tarayıcı modunda da gracefully fallback yapabilmek için!
  }
}
```
> *İpucu:* `window.matrahDesktop` kontrolünü tek bir Angular `DesktopBridgeService` sınıfında topla. Böylece geliştirme sırasında tarayıcıda (`ng serve`) açtığında bile uygulama patlamadan tarayıcı indirme (Blob download) fallback'i ile çalışmaya devam eder!

### 4.6. Windows `.exe` Paketleme (`esbuild` + `electron-builder` NSIS x64)
- `ng build --configuration production --base-href "./"`
- `node electron/build.mjs` (`esbuild` ile `main.ts` ve `preload.ts` paketleme)
- `electron-builder --win nsis --x64`
- Çıktı: `release/MatrahDesk Setup 1.0.0.exe` (masaüstü kısayolu oluşturan gerçek Windows kurulum dosyası!).

---

## 5. Faz 4 — Flutter Mobil Uygulama Mimarisi (Ayrı Repo: `matrah-mobile`)

Yalçın'ın belirttiği gibi mobil taraf **Flutter** ve **ayrı repo** olarak geliştirilir. Backend (`.NET 10 API`) zaten hazır olduğu için mobil uygulama sadece REST API'yi tüketir.

### Teknoloji ve Desen Seçimi (Flutter 3.50+ / Dart 3.14+)
- **State Management:** **Riverpod** (veya `flutter_bloc` / `Cubit`) — tek bir paradigmayı seç ve tüm projede tutarlı kullan.
- **HTTP İstemcisi:** **Dio** + `AuthInterceptor` (otomatik JWT `Bearer` ekleme + `401` geldiğinde refresh token ile yenileyip isteği tekrarlama).
- **Güvenli Depolama:** `flutter_secure_storage` (token'ları Android Keystore / iOS Keychain'de tutma).
- **Modelleme:** Dart 3 `sealed class ApiResult<T>` (`Success`, `Failure`) + exhaustive `switch` desen eşleme.
- **Fatura Görünümü:** `webview_flutter` (API'den dönen XSLT HTML önizlemesini mobilde birebir gösterme) + `share_plus` ile paylaşma.

### Klasör Yapısı (`matrah-mobile`)
```text
matrah-mobile/
└── lib/
    ├── core/           # dio_client.dart, auth_interceptor.dart, secure_storage.dart, api_result.dart
    ├── features/
    │   ├── auth/       # Login ekranı
    │   ├── dashboard/  # Ciro, KDV, vadesi geçmiş alacak kartları
    │   ├── accounts/   # Cari arama, bakiye, ekstre hareketleri
    │   ├── invoices/   # Fatura listesi, XSLT WebView önizleme
    │   └── inbox/      # Gelen Ticari Faturalar → Tek tıkla KABUL / RED (ApplicationResponse)
    └── main.dart
```
