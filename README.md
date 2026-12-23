<div align="center">
  <img src="assets/hero-3d-billboard.jpg" alt="YouTube Liste Klasörleri — 3B izometrik cam klasör mimarisi görseli" width="100%" />

  <h1>
    <img src="assets/icon-128.png" alt="YouTube Liste Klasörleri ikonu" width="30" align="absmiddle" />
    &nbsp;YouTube Liste Klasörleri
  </h1>

  <p>
    <strong>YouTube oynatma listelerini hesabınıza yazmadan, cihazınızda yerel klasör ve profillerle düzenleyen Manifest V3 eklentisi.</strong><br />
    <sub>Privacy-first Manifest V3 Chrome &amp; Brave extension · Local-only storage · Zero telemetry · Zero runtime frameworks</sub>
  </p>

  <p>
    <a href="https://chromewebstore.google.com/detail/pmelcgpeljgofjbpbalighhaoldindcj"><img src="https://img.shields.io/badge/Chrome%20Web%20Store-Yay%C4%B1nda-4f63ff?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Chrome Web Store" /></a>
    <img src="https://img.shields.io/badge/S%C3%BCr%C3%BCm-v1.9.3-111827?style=for-the-badge" alt="Sürüm v1.9.3" />
    <img src="https://img.shields.io/badge/Manifest-V3-2563eb?style=for-the-badge" alt="Manifest V3" />
    <img src="https://img.shields.io/badge/Testler-120%2F120%20PASS-059669?style=for-the-badge" alt="Otomatik testler" />
    <img src="https://img.shields.io/badge/Telemetri-Yok-0f766e?style=for-the-badge" alt="Telemetri yok" />
  </p>

  <p>
    <img src="https://img.shields.io/badge/TypeScript-5.7-3178c6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" />
    <img src="https://img.shields.io/badge/Mod%C3%BCl-10%20%2F%202.069%20sat%C4%B1r-1e293b?style=flat-square" alt="TypeScript modül ve satır sayısı" />
    <img src="https://img.shields.io/badge/Paket-72.1%20KB%20ZIP-334155?style=flat-square" alt="ZIP boyutu" />
    <img src="https://img.shields.io/badge/Runtime%20Deps-0-16a34a?style=flat-square" alt="Sıfır çalışma zamanı bağımlılığı" />
    <img src="https://img.shields.io/badge/Dil-TR%20%7C%20EN%20%7C%20JA-6366f1?style=flat-square" alt="TR EN JA" />
  </p>

  <p>
    <a href="#teknik-özet">Teknik Özet</a> •
    <a href="#3b-mimari-model">3B Mimari Model</a> •
    <a href="#güvenlik-ve-gizlilik-mimarisi">Güvenlik &amp; Gizlilik</a> •
    <a href="#gerçek-sayısal-sınırlar-ve-şema">Şema &amp; Sınırlar</a> •
    <a href="#arayüz-galerisi">Arayüz</a> •
    <a href="#kalite-metrikleri-ve-sürüm-geçmişi">Kalite &amp; Sürümler</a> •
    <a href="#english-overview">English</a>
  </p>
</div>

---

> [!NOTE]
> **Şeffaflık ve kaynak politikası:** *YouTube Liste Klasörleri* Chrome Web Store'da yayında olan kapalı kaynaklı bir yazılımdır. Bu depo; ürünün **gerçek teknik mimarisini, doğrulanmış metriklerini, güvenlik sınırlarını ve bilinen kısıtlarını** abartmadan sergileyen resmî ürün vitrinidir. Kaynak kod, özel QA kayıtları ve kullanıcı verileri burada bulunmaz.
>
> **Bağlantılar:** [Chrome Web Store](https://chromewebstore.google.com/detail/pmelcgpeljgofjbpbalighhaoldindcj) · [Gizlilik Politikası](https://sites.google.com/view/ali3450-coder-gizlilik) · [Güvenlik Modeli](SECURITY.md)

---

## Teknik Özet

| Gösterge | Doğrulanmış Değer (`v1.9.3`) |
| --- | --- |
| Hedef platform | Chromium Manifest V3 (`chrome109+` derleme hedefi) |
| Kaynak ölçeği | **10 TypeScript modülü · 2.069 satır** (sıfır UI framework'ü) |
| Çalışma zamanı bağımlılığı | **0** (yalnızca derleme/test geliştirme araçları) |
| Dağıtım paketi | **11 dosya · 72,1 KB** (`73816` bayt ZIP, gizleme/obfuscation yok) |
| İstenen izinler | Yalnız `storage` · host kapsamı `https://www.youtube.com/*` |
| CSP | `script-src 'self'; object-src 'none'` |
| Otomatik doğrulama | **120/120 otomatik test PASS** (20 test dosyası) + `tsc --noEmit` + ZIP bütünlük kontrolü |
| Veri şeması | `version: 1` (uygulama sürümünden bağımsız, geriye uyumlu migration) |
| Arayüz dilleri | Türkçe (varsayılan), English, 日本語 |

### Ürün kapsamı (abartısız özet)
- **Yerel klasörleme (`/feed/playlists`):** Profil başına tek listeyi tek klasöre bağlar; klasörler arası taşıma **açık onay** ister. Varsayılan kapaklarda renk geçişli büyük tipografi, isteğe bağlı yerel **PNG / JPEG / WebP** kapakta **Sığdır / Doldur** önizlemesi sunulur.
- **Sıralama ve ilerleme:** Numaraya tıklayarak, yön düğmeleriyle veya sürükle-bırakla yerel sıralama; *Başlamadı / Devam ediyor / Tamamlandı* durumu (tamamlananlar görünümde altta gruplanır, kaydedilmiş manuel sıra korunur).
- **Gezinme ve izolasyon:** Kişisel klasör arayüzü yabancı kanal listelerine eklenmez. `/playlist?list=…` ve liste parametreli `/watch` sayfalarında yalnızca salt okunur klasör rozeti gösterilir. Tarayıcı **Geri/İleri** geçmişi `#ypf-folder` yerel fragment'i ile yönetilir.
- **Toplam süre:** Yalnızca tüm video sayısı, sıra indisleri ve süreler tam doğrulanabilirse anonim salt okunur GET ile veya liste DOM'undan okunup kaydedilir; eksik/gizli/canlı listelerde tahmini değer **üretilmez**.
- **Profiller ve yedek:** 30'a kadar yerel profil (20 simge, 16 ortak adlandırılmış renk), eklemeli JSON içe/dışa aktarma (mevcut profilleri ezmez, yeni profil olarak ekler).

---

## 3B Mimari Model

Aşağıdaki 3B patlatılmış görünüm, eklentinin gerçek **4 katmanlı çalışma sınırlarını** temsil eder: üstte minimal rota kapısı, ortada kullanıcı arayüzü ve anonim okuyucu, altında seri yazma kuyruğu, en altta ise cihaz dışına çıkmayan yerel depolama.

<div align="center">
  <img src="assets/arch-3d-layers.jpg" alt="Dört katmanlı 3B patlatılmış yazılım mimarisi modeli" width="100%" />
</div>

<br />

| Katman | Sorumluluk | Gerçek Teknik Uygulama |
| --- | --- | --- |
| **01 · Lazy Route Gate** | Sayfa dışı yükü sıfırlamak | Liste dışı YouTube sayfalarında UI, model ve çeviri modülleri başlatılmaz. SPA geçişlerinde (`watch → /feed/playlists`) `AbortController` ile tek seferlik devir yapılır. |
| **02 · İzole UI &amp; Okuyucu** | Sayfa arayüzü, DOM adaptörü, popup | `textContent` tabanlı DOM üretimi, güvenilir olay kapısı, `tr / en / ja` ortak sözlük ve isteğe bağlı çerezsiz `GET /playlist?list=…` süre ayrıştırıcısı. |
| **03 · Service Worker Kuyruğu** | Çoklu sekme veri tutarlılığı | **18 tip-güvenli komut** tek bir seri FIFO Promise kuyruğundan geçer. Content script ve popup depolamaya doğrudan yazmaz. |
| **04 · Yerel Depolama (Şema v1)** | Tek doğruluk kaynağı | `chrome.storage.local` üzerinde klon→doğrula→yaz modeli. Geçersiz işlem atomik olarak reddedilir, mevcut veri korunur. |

### Teknik şema (izometrik vektör diyagram)

<div align="center">
  <img src="assets/architecture-3d.svg" alt="YouTube Liste Klasörleri izometrik 3B teknik mimari diyagramı ve gerçek sayısal sınırlar" width="100%" />
</div>

---

## Güvenlik ve Gizlilik Mimarisi

<div align="center">
  <img src="assets/security-3d-vault.jpg" alt="İzole yerel depolama ve salt okunur sınır konseptinin 3B görseli" width="100%" />
</div>

<br />

| Kontrol Katmanı | Uygulanan Gerçek Mekanizma |
| --- | --- |
| **Yetki minimizasyonu** | Manifest V3'te yalnız `storage` izni. `tabs`, `cookies`, `history`, `scripting`, `webRequest` veya `activeTab` izinleri **istenmez**. |
| **Trusted User-Event Gate** | Sayfa bağlamından gelebilecek sentetik `click`, `change`, `drop` veya programatik `requestSubmit` olayları yerel silme/atama tetikleyemez; gerçek kullanıcı etkileşimi tek kullanımlık yetki üretir. |
| **Prototype Pollution koruması** | Klonlanan liste sözlükleri `null`-prototype olarak geri kurulur; tüm kimlik kontrolleri sıkı regex + `Object.hasOwn` ile yapılır (`__proto__`, `constructor`, `prototype` reddedilir). |
| **Yarış koşulu koruması** | Süre güncellemeleri isteğe bağlı `ifCurrent` snapshot'ını Service Worker kuyruğundaki en güncel kayıtla karşılaştırır; başka sekmede elle girilen yeni süreyi ezmez. |
| **URL ve medya doğrulaması** | Kapak URL'leri yalnız `https://` ve `i.ytimg.com`, `i9.ytimg.com`, `img.youtube.com` host'larına sınırlıdır. Yerel özel kapaklarda SVG ve uzak bağlantılar reddedilir. |
| **Anonim okuma izolasyonu** | Süre okuması yalnız `credentials: 'omit'`, `referrerPolicy: 'no-referrer'`, `redirect: 'error'`, `cache: 'no-store'` ile yapılır; dönen HTML çalıştırılmadan ayrıştırılır. |
| **Otomatik sızıntı kalkanı** | Derleme ve vitrin senkronizasyonu dosya beyaz listesi, SHA-256 doğrulama ve e-posta/anahtar/dahili yol taramasıyla korunur. |

<sub>*Önemli teknik not: Chrome Web Store paketi derlenmiş ama gizlenmemiş (non-obfuscated) JavaScript içerir; kullanıcılar ve inceleme ekipleri paketi standart tarayıcı araçlarıyla denetleyebilir.*</sub>

---

## Gerçek Sayısal Sınırlar ve Şema

Tüm sınırlar çalışma zamanında şema doğrulayıcı ve istek kontrolcüsü tarafından uygulanır:

| Parametre | Değer | Kaynak Kuralı |
| --- | --- | --- |
| Toplam depolama / JSON yedek sınırı | **2.000.000 bayt (2 MB)** | Normalizasyon çıktısı da sınırda doğrulanır; aşım atomik reddedilir |
| Profil / klasör / liste sınırı | **30 profil · 500 klasör · 10.000 liste** | Profil başına tavan değerler; JSON içe aktarmada da uygulanır |
| Yerel özel kapak görseli | **5 MB girdi → 480×270 JPEG (≤ 180.000 karakter)** | Sadece `png / jpeg / webp` base64; şeffaflıkta nötr arka plan |
| Anonim süre okuma limiti | **Max 2 eşzamanlı GET · 8 sn timeout · 4 MB HTML** | Klasör başına oturumda ilk **12** eksik liste; max **50.000** JSON düğümü |
| Başlangıç okuma zaman aşımı | **10 sn** | Mutasyonlarda kör retry / timeout uygulanmaz (geç commit riskini önlemek için) |
| Kart alanı uyarı süresi | **12 sn** | Uyarı keşfi durdurmaz; yalnızca kullanıcıyı bilgilendirir |
| Süre alan üst sınırları | **600.000 dk / 36.000.000 sn** | `totalMinutes` / `minutes` ve `duration.seconds` doğrulaması |
| Revizyon sayacı | **`Number.MAX_SAFE_INTEGER` doyumu** | Sıfıra dönmez; geciken cevaplara karşı `storage.onChanged` üstün tutulur |

### Modüler paket dağılımı (açılmış derleme boyutları)

| Paket Dosyası | Boyut (bayt) | KB |
| --- | ---: | ---: |
| `content.js` | `135.391` bayt | 132,2 KB |
| `popup.js` | `61.536` bayt | 60,1 KB |
| `content.css` | `28.190` bayt | 27,5 KB |
| `background.js` | `16.920` bayt | 16,5 KB |
| `popup.html` | `5.245` bayt | 5,1 KB |
| `popup.css` | `5.134` bayt | 5,0 KB |
| `manifest.json` | `955` bayt | 0,9 KB |

<sub>Sıkıştırılmış mağaza paketi: **11 dosya / 72,1 KB** (`73816` bayt, 4 PNG ikon dahil).</sub>

---

## Arayüz Galerisi (`v1.9.3`)

<div align="center">
  <img src="assets/ui-01-folders.png" alt="Güncel v1.9.3 klasör çalışma alanı — tipografik ve özel kapaklı klasörler" width="100%" />
  <p><sub><strong>Klasör Çalışma Alanı (`/feed/playlists`)</strong> — renk geçişli büyük tipografili varsayılan kapaklar, alt gradyanlı özel kapak örneği, klasör ve ilerleme filtreleri</sub></p>
</div>

<br />

<table>
  <tr>
    <td width="50%">
      <img src="assets/ui-02-inside-folder.png" alt="Güncel v1.9.3 klasör içi görünüm — ilerleme, toplam saat ve sıralama" width="100%" />
      <p align="center"><sub><strong>Klasör İçi Görünüm</strong> — 3 durumlu ilerleme, tamamlananların altta gruplanması, toplam saat göstergesi ve güvenli sıralama kontrolleri</sub></p>
    </td>
    <td width="50%">
      <img src="assets/ui-03-popup.png" alt="Güncel v1.9.3 popup — dil seçimi, profiller ve eklemeli yedek" width="100%" />
      <p align="center"><sub><strong>Popup (380 px sabit genişlik)</strong> — Türkçe / English / 日本語 dil seçici, yerel profiller ve eklemeli JSON yedekleme</sub></p>
    </td>
  </tr>
</table>

<sub><em>Şeffaflık notu: Görseller doğrudan güncel `v1.9.3` stil dosyalarıyla sentetik örnek veriler üzerinden oluşturulmuştur; gerçek YouTube hesabı, kişisel liste veya kullanıcı verisi içermez.</em></sub>

---

## Kalite Metrikleri ve Sürüm Geçmişi

| Kalite Kapısı | Sonuç (`v1.9.3` / 2026-12-23) |
| --- | --- |
| TypeScript derleme kontrolü | `tsc --noEmit` **PASS** |
| Otomatik test paketi | **120/120 otomatik test PASS** (20 test dosyası) |
| Paket bütünlüğü &amp; manifest | **11 dosya / 73816 bayt** SHA-256 doğrulandı |
| Bağımlılık güvenlik denetimi | `npm audit`: **0 bilinen açık** (son yayın kontrolünde) |
| Otomatik CI | Private geliştirme reposunda GitHub Actions ile her `main` push/PR'da |

### Son sürümler

| Sürüm | Tarih | Özet |
| --- | --- | --- |
| `v1.9.3` | 2026-11-23 | Dört kollu kalite incelemesi: veri/kuyruk/yedek, yaşam döngüsü/DOM/gezinme, UI/erişilebilirlik/paket ve ana entegrasyon/güvenlik kontrolü. |
| `v1.9.2` | 2026-11-23 | Kullanıcının ekran görüntüsündeki aşırı dar popup için viewport bağımlı `width: min(380px, 100vw)` kaldırıldı. html/body bağımsız 380 px genişlik ve alt sınır kullanır; popup otomatik boyutlandırması geçici viewport genişliğine bağlı değildir. |
| `v1.9.1` | 2026-11-23 | Kayıtlı toplam için “YouTube’dan süreyi oku” düğmesinin sonucu sessizce atması düzeltildi. Açık yenileme isteği, okuma sırasında değişmemiş kaydı günceller; otomatik okuma yalnız eksik değerler içindir. |
| `v1.9.0` | 2026-11-22 | Özel kapak üzerinde klasör adı koyu alt gradyan, beyaz metin ve klasör rengi vurgusuyla yeniden görünür. Klasör içi başlık/kontrol grupları uyumlu gradyanlar kullanır. |
| `v1.8.2` | 2026-11-22 | Özel kapak görselinin üstündeki yinelenen başlık kaldırıldı. Varsayılan ve özel kapak aynı 16:9 grid alanını kullanır; tam ad ve liste sayısı kapak altında, menü ayrı rezerv alanda kalır. |
| `v1.8.1` | 2026-11-22 | Varsayılan klasör kapakları referans görsele göre ikon yerine renk geçişi ve ortalanmış büyük beyaz başlık kullanır. Başlık görünümde büyük harftir; kayıtlı ad değişmez. |

Tüm sürüm kayıtları: [CHANGELOG.md](CHANGELOG.md)

### Bilinen sınırlar ve açık yol haritası
- **Gerçek tarayıcı kabul matrisi:** Son yamalar otomatik test ve paket doğrulamasından geçmiştir; geniş gerçek Chrome/Brave ekran, dil, dokunmatik/native pointer ve ekran okuyucu kabul matrisi ayrı takip edilmektedir.
- **Süre okuması kapsamı:** Özel, gizli, canlı veya devam sayfası gerektiren listelerde toplam süre garanti edilmez ve uydurulmaz.
- **Tarihsel gözlem:** Önceki sürümlerde aralıklı gözlenen YouTube medya yeniden kurulma döngüsünün kesin kök nedeni hâlâ açık not olarak izlenmektedir.
- **Sıradaki geliştirme:** `/feed/playlists` sayfası aşağı kaydırılmadan klasör içindeki eksik kapak görsellerinin bağımsız yüklenmesi ve kırık kapak `<img>` fallback iyileştirmesi.

---

## English Overview

**YouTube Playlist Folders** (`v1.9.3`) is a live, privacy-first **Manifest V3** browser extension published on the [Chrome Web Store](https://chromewebstore.google.com/detail/pmelcgpeljgofjbpbalighhaoldindcj). It organizes saved YouTube playlists into local folders and isolated profiles **without touching the user's YouTube account, order, or privacy settings**.

- **Real Scale:** 10 vanilla TypeScript modules (2,069 lines), **0 runtime dependencies**, non-obfuscated production bundle (11 files / 72.1 KB ZIP, targeting `chrome109+`).
- **Architecture:** 4-tier design — *Lazy Route Gate* (zero observers/state reads on non-playlist pages), *Isolated UI &amp; Anonymous Read-Only Duration Parser*, *Serialized Service Worker FIFO Queue* (18 typed commands with `ifCurrent` snapshot protection), and *Schema v1 `chrome.storage.local`* (2 MB hard cap, 30 profiles, 500 folders/profile, 10,000 playlists/profile).
- **Security &amp; Privacy:** Requests only `storage`, CSP `script-src 'self'; object-src 'none'`, trusted user-event gating against synthetic DOM events, `null`-prototype dictionaries, strict YouTube thumbnail host allowlist, and anonymous `credentials: 'omit'` / `no-referrer` / `redirect: 'error'` playlist fetches. Zero OAuth, cookies, telemetry, or remote servers.
- **Quality &amp; Transparency:** 120/120 automated tests PASS across 20 test files, `tsc --noEmit`, SHA-256 package verification, and **TR / EN / JA** localization. Source code remains proprietary; this repository is a factual engineering showcase synchronized from the private repo.

---

<div align="center">
  <p>
    Geliştirici &amp; Yayıncı: <strong>ali3450-coder</strong><br />
    <a href="https://chromewebstore.google.com/detail/pmelcgpeljgofjbpbalighhaoldindcj">Chrome Web Store</a> ·
    <a href="https://sites.google.com/view/ali3450-coder-gizlilik">Gizlilik Politikası</a> ·
    <a href="SECURITY.md">Güvenlik</a> ·
    <a href="LICENSE">Lisans</a>
  </p>
  <sub>© 2026 ali3450-coder. Tüm hakları saklıdır. YouTube, Google LLC'nin ticari markasıdır; bu proje resmî YouTube ürünü değildir.</sub>
</div>
