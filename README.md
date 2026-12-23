<div align="center">
  <img src="assets/promo-1400x560.png" alt="YouTube Liste Klasörleri — Listelerin. Senin düzenin." width="100%" />

  <br />

  <h1>
    <img src="assets/icon-128.png" alt="YouTube Liste Klasörleri ikonu" width="32" align="absmiddle" />
    &nbsp;YouTube Liste Klasörleri
  </h1>

  <p>
    <strong>YouTube oynatma listelerinizi hesabınıza yazmadan, tamamen cihazınızda klasörleyin, sıralayın ve takip edin.</strong><br />
    <em>A privacy-first Manifest V3 browser extension for organizing YouTube playlists locally into folders &amp; profiles.</em>
  </p>

  <p>
    <a href="https://chromewebstore.google.com/detail/pmelcgpeljgofjbpbalighhaoldindcj"><img src="https://img.shields.io/badge/Chrome%20Web%20Store-Yay%C4%B1nda-4f63ff?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Chrome Web Store" /></a>
    <img src="https://img.shields.io/badge/S%C3%BCr%C3%BCm-v1.9.3-1f2937?style=for-the-badge" alt="Sürüm v1.9.3" />
    <img src="https://img.shields.io/badge/Manifest-V3-2563eb?style=for-the-badge" alt="Manifest V3" />
    <img src="https://img.shields.io/badge/Testler-120%2F120%20PASS-16a34a?style=for-the-badge" alt="Otomatik testler" />
    <img src="https://img.shields.io/badge/Telemetri-Yok-0f766e?style=for-the-badge" alt="Telemetri yok" />
  </p>

  <p>
    <img src="https://img.shields.io/badge/TypeScript-5.7-3178c6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" />
    <img src="https://img.shields.io/badge/Runtime%20Ba%C4%9F%C4%B1ml%C4%B1l%C4%B1k-0-success?style=flat-square" alt="Sıfır çalışma zamanı bağımlılığı" />
    <img src="https://img.shields.io/badge/Dil-TR%20%7C%20EN%20%7C%20JA-6366f1?style=flat-square" alt="Türkçe, İngilizce, Japonca" />
    <img src="https://img.shields.io/badge/Kaynak-Kapal%C4%B1%20%2F%20Vitrin-334155?style=flat-square" alt="Kapalı kaynak vitrini" />
  </p>

  <p>
    <a href="#genel-bakış">Genel Bakış</a> •
    <a href="#öne-çıkan-özellikler">Özellikler</a> •
    <a href="#görsel-galeri">Galeri</a> •
    <a href="#mimari-ve-mühendislik-kararları">Mimari</a> •
    <a href="#güvenlik-gizlilik-ve-etik-ilkeler">Güvenlik &amp; Gizlilik</a> •
    <a href="#kalite-metrikleri-ve-sürüm-geçmişi">Kalite &amp; Sürümler</a> •
    <a href="#english-summary">English Summary</a>
  </p>
</div>

---

> [!NOTE]
> **Bu depo ne içerir?**
> *YouTube Liste Klasörleri* kapalı kaynaklı, aktif olarak yayında olan bir tarayıcı eklentisidir. Bu herkese açık depo; ürünün mimarisini, güvenlik/gizlilik ilkelerini, mühendislik kararlarını ve güncel sürüm metriklerini şeffaf biçimde sunan **resmî ürün ve portföy vitrinidir**. Kaynak kod, özel testler ve kullanıcı verileri bu depoda yer almaz.
>
> **Resmî kurulum:** [Chrome Web Store üzerinden yükle](https://chromewebstore.google.com/detail/pmelcgpeljgofjbpbalighhaoldindcj) · [Gizlilik Politikası](https://sites.google.com/view/ali3450-coder-gizlilik)

---

## Genel Bakış

Çok sayıda teknik eğitim, müzik veya araştırma listesi biriktiğinde YouTube'un tek boyutlu **Oynatma Listeleri** ekranında aranan içeriği bulmak zorlaşır. **YouTube Liste Klasörleri**, kullanıcının Google/YouTube hesabına hiçbir yazma işlemi yapmadan tarayıcı içinde **yerel klasörler, bağımsız profiller, ilerleme takibi ve toplam süre görünümü** sunar.

| İhtiyaç | Eklentisiz YouTube Deneyimi | YouTube Liste Klasörleri (`v1.9.3`) |
| --- | --- | --- |
| Konu bazlı gruplama | Tek düz liste | Renkli, özel kapaklı, sıralanabilir yerel klasörler |
| Bağlam ayrımı (iş / eğitim / kişisel) | Aynı hesapta karışık | 30'a kadar bağımsız yerel profil, 20 simge ve 16 ortak renk |
| İlerleme takibi | Manuel hatırlama | **Başlamadı / Devam ediyor / Tamamlandı** (tamamlananlar altta) |
| Toplam süre bilgisi | Tek tek video açıp hesaplama | Doğrulanmış tam sayfalarda anonim salt okunur süre okuma veya elle giriş |
| Yedekleme ve taşınabilirlik | Yok | 2 MB sınır doğrulamalı, mevcut düzeni ezmeyen eklemeli JSON yedek |
| Hesap güvenliği | — | YouTube'a yazma API'si, OAuth, çerez/token okuma ve telemetri **yok** |

---

## Öne Çıkan Özellikler

- **Yerel Klasör Çalışma Alanı (`/feed/playlists`):**
  - Renk geçişli, büyük tipografili varsayılan kapaklar ve isteğe bağlı yerel **PNG / JPEG / WebP** kapak desteği (en fazla 5 MB girdi → 480×270 JPEG olarak küçültülür, **Sığdır / Doldur** önizlemeli).
  - Her oynatma listesi profil başına tek klasöre bağlanır; başka klasöre taşıma **açık kullanıcı onayı** ister.
  - Sürükle-bırak, numaralı konuma taşıma ve yön düğmeleriyle sıralama; YouTube'un kendi sırası asla bozulmaz.
  - İlk tarayıcı **Geri** hareketi klasörden *Listelerim*'e döner; **İleri** ve yenileme açık klasörü yerel URL fragment'i (`#ypf-folder`) ile korur.
- **Bağlam Farkındalığı ve İzolasyon:**
  - Kişisel klasör arayüzü yalnızca `/feed/playlists` sayfasında çalışır; başka kanalların listelerine karışmaz.
  - `/playlist?list=…` ve liste parametreli `/watch` sayfalarında etkin yerel profilin klasör durumu **salt okunur rozet** olarak gösterilir.
- **İlerleme Takibi, Filtreleme ve Görünüm Sıralaması:**
  - *Tüm durumlar / Başlamadı / Devam ediyor / Tamamlandı* filtreleri ve klasör içi *Mevcut sıra / A–Z / Z–A* görünümü.
  - Tamamlananlar görünümde altta gruplanır; kaydedilmiş manuel sıra geri alınabilir şekilde korunur.
- **Doğrulanabilir Toplam Süre Okuması:**
  - Eksik listelerde açık kullanıcı onayıyla çerezsiz, kimlik doğrulamasız (`credentials: 'omit'`, `no-referrer`, `redirect: 'error'`) salt okunur YouTube liste sayfası isteğiyle kesin toplam süre çıkarılır.
  - Video sayısı, sıra indisleri veya süreler tam eşleşmezse tahmini toplam **üretilmez**; kullanıcı isterse oynatma listesini açıp DOM'dan ölçebilir veya süreyi elle girebilir.
- **Çoklu Profil ve Eklemeli Yedekleme:**
  - 20 simge, 16 adlandırılmış renk, canlı önizleme, onaylı silme (son profil koruması).
  - JSON içe aktarma mevcut profilleri değiştirmez; yedeği **yeni profiller** olarak ekler.
- **Üç Arayüz Dili:** Varsayılan **Türkçe**, ek olarak **English** ve **日本語**. Kullanıcı adları ve YouTube başlıkları çevrilmez.

---

## Görsel Galeri

<table>
  <tr>
    <td width="50%">
      <img src="assets/01-klasorler.png" alt="Klasör görünümü sentetik arayüz önizlemesi" width="100%" />
      <p align="center"><sub><strong>Klasör Çalışma Alanı</strong> — renkli klasörler, arama/filtreleme ve yerel düzen</sub></p>
    </td>
    <td width="50%">
      <img src="assets/02-profiller.png" alt="Profil ve yedekleme popup sentetik arayüz önizlemesi" width="100%" />
      <p align="center"><sub><strong>Profil &amp; Yedekleme Popup</strong> — profiller, özelleştirme ve eklemeli JSON yedek</sub></p>
    </td>
  </tr>
</table>

<sub><em>Şeffaflık notu: Yukarıdaki ekran görüntüleri kişisel veri içermeyen sentetik örnek verilerle hazırlanmış mağaza önizlemeleridir (1.6.x arayüz tasarımı). Güncel `v1.9.3` sürümünde varsayılan kapaklar tipografik renk geçişine geçirilmiş ve isteğe bağlı yerel kapak, 3 durumlu ilerleme ile toplam süre kontrolleri eklenmiştir.</em></sub>

---

## Mimari ve Mühendislik Kararları

Eklenti; **sıfır çalışma zamanı framework'ü**, katı **TypeScript** şema doğrulaması ve **minimal izin** prensibiyle tasarlanmıştır. Tüm kalıcı yazmalar tek bir seri kuyruktan geçer; içerik betiği (content script) ve popup doğrudan depolamaya yazmaz.

```mermaid
flowchart LR
  subgraph Page["YouTube Sayfası (İzole Content Script)"]
    Gate["Lazy Route Gate<br/>(diğer sayfalarda sıfır UI/observer)"]
    UI["Klasör UI &amp; Salt Okunur Rozet<br/>(trusted user-event kapısı)"]
    Parser["Anonim Süre Ayrıştırıcı<br/>(credentials: omit, max 2 eşzamanlı)"]
  end

  subgraph Extension["Manifest V3 Service Worker"]
    Queue["Seri Yazma Kuyruğu<br/>(read-modify-write yarışı yok)"]
    Model["Saf Şema &amp; Doğrulama<br/>(v1 migration, 2 MB sınır, null-proto)"]
  end

  Store[("chrome.storage.local<br/>(cihaz içi tek kaynak)")]
  Popup["Action Popup<br/>(Profil, Dil, JSON Yedek)"]

  Gate --> UI
  UI -->|"Komut mesajı"| Queue
  Parser -->|"ifCurrent snapshot"| Queue
  Popup -->|"Komut mesajı"| Queue
  Queue --> Model --> Store
  Store -->|"storage.onChanged"| UI
  Store -->|"storage.onChanged"| Popup
```

### Öne çıkan teknik desenler
- **Lazy Route Gate:** Liste dışı YouTube sayfalarında UI, model ve çeviri modülleri yüklenmez; yalnızca hafif gezinme kapısı bekler. SPA geçişleri (`watch → /feed/playlists`) kesintisiz yakalanır.
- **Seri Yazma Kuyruğu + Snapshot Koruması:** Çoklu sekmelerde yarış koşullarını önlemek için tüm mutasyonlar Service Worker kuyruğunda sıraya alınır. Geciken süre ölçümleri `ifCurrent` snapshot'ı uyuşmazsa daha yeni kullanıcı girişini **asla ezmez**.
- **Güvenilir Kullanıcı Olayı Kapısı:** Sayfa betiklerinden gelebilecek sentetik `click`, `change` veya `requestSubmit` olayları yerel silme/atama tetikleyemez; gerçek kullanıcı girişi doğrulanır.
- **Prototype-Pollution ve URL Sertleştirmesi:** Klonlanan sözlükler `null`-prototype olarak korunur; liste kimlikleri `Object.hasOwn` ve sıkı regex ile doğrulanır; kapak URL'leri yalnız resmi YouTube görsel host'larına (`i.ytimg.com`, `i9.ytimg.com`, `img.youtube.com`, `https://`) izin verir.
- **Performans &amp; Erişilebilirlik:** Tam sayfa gözlemcisi hedef grid bulunduğunda kapanır; polling veya otomatik sayfa kaydırma yapılmaz. Sürükleme sırasında asenkron yenilemeler ertelenir; odak dönüşleri `preventScroll: true` ile korunur.

---

## Güvenlik, Gizlilik ve Etik İlkeler

| İlke | Uygulama |
| --- | --- |
| **En az yetki (Least Privilege)** | Yalnızca `storage` izni; host kapsamı `https://www.youtube.com/*` ile sınırlı |
| **İçerik Güvenlik Politikası (CSP)** | `script-src 'self'; object-src 'none'` — uzaktan kod yürütme yok |
| **Sıfır takip &amp; sıfır sunucu** | Geliştirici sunucusu, telemetri, analitik, reklam kimliği veya veri satışı yok |
| **Hesap dokunulmazlığı** | OAuth, çerez, token, şifre okuma ve YouTube yazma API'si yok |
| **Güvenli yerel kapak** | Sadece `data:image/png\|jpeg\|webp;base64` (SVG ve uzak takip görselleri reddedilir) |
| **Bağımsızlık beyanı** | Bu proje bağımsız bir geliştirici çalışmasıdır; YouTube veya Google LLC ile resmî bağlantısı yoktur |
| **Kaynak politikası** | Kaynak kod özel tutulur; Chrome Web Store paketi gizleme/obfuscation olmadan derlenmiş JavaScript içerir |

Ayrıntılı gizlilik metni: [store gizlilik sayfası](https://sites.google.com/view/ali3450-coder-gizlilik) · Güvenlik bildirimleri: [SECURITY.md](SECURITY.md)

---

## Kalite Metrikleri ve Sürüm Geçmişi

| Metrik | Değer (`v1.9.3` / 2026-12-23) |
| --- | --- |
| Otomatik test kapısı | **120/120 otomatik test PASS** |
| Tip kontrolü | TypeScript `strict` (`tsc --noEmit`) |
| Dağıtım paketi | **11 dosya / 72,1 KB** (`73816` bayt) |
| Çalışma zamanı bağımlılıkları | **0** (yalnızca geliştirme/derleme araçları) |
| Bağımlılık güvenlik taraması | `npm audit`: **0 bilinen açık** (son yayın doğrulamasında) |
| Desteklenen diller | Türkçe, English, 日本語 |

### Son sürümler

| Sürüm | Tarih | Özet |
| --- | --- | --- |
| `v1.9.3` | 2026-11-23 | Dört kollu kalite incelemesi: veri/kuyruk/yedek, yaşam döngüsü/DOM/gezinme, UI/erişilebilirlik/paket ve ana entegrasyon/güvenlik kontrolü. |
| `v1.9.2` | 2026-11-23 | Kullanıcının ekran görüntüsündeki aşırı dar popup için viewport bağımlı `width: min(380px, 100vw)` kaldırıldı. html/body bağımsız 380 px genişlik ve alt sınır kullanır; popup otomatik boyutlandırması geçici viewport genişliğine bağlı değildir. |
| `v1.9.1` | 2026-11-23 | Kayıtlı toplam için “YouTube’dan süreyi oku” düğmesinin sonucu sessizce atması düzeltildi. Açık yenileme isteği, okuma sırasında değişmemiş kaydı günceller; otomatik okuma yalnız eksik değerler içindir. |
| `v1.9.0` | 2026-11-22 | Özel kapak üzerinde klasör adı koyu alt gradyan, beyaz metin ve klasör rengi vurgusuyla yeniden görünür. Klasör içi başlık/kontrol grupları uyumlu gradyanlar kullanır. |
| `v1.8.2` | 2026-11-22 | Özel kapak görselinin üstündeki yinelenen başlık kaldırıldı. Varsayılan ve özel kapak aynı 16:9 grid alanını kullanır; tam ad ve liste sayısı kapak altında, menü ayrı rezerv alanda kalır. |
| `v1.8.1` | 2026-11-22 | Varsayılan klasör kapakları referans görsele göre ikon yerine renk geçişi ve ortalanmış büyük beyaz başlık kullanır. Başlık görünümde büyük harftir; kayıtlı ad değişmez. |

Tüm yayın özeti için: [CHANGELOG.md](CHANGELOG.md)

### Bilinen sınırlar ve yol haritası (dürüst durum)
- **Otomatik süre garantisi yok:** Gizli, eksik yüklenen, canlı veya devam sayfası gerektiren listelerde tahmini süre gösterilmez.
- **Gerçek tarayıcı kabul matrisi:** Son yamalar otomatik test ve paket doğrulamasından geçmiş olsa da geniş gerçek Chrome/Brave ekran, dil ve ekran okuyucu kabul matrisi ayrı takip edilir.
- **Tarihsel gözlem:** Önceki sürümlerde aralıklı olarak gözlenen YouTube medya yeniden kurulma döngüsünün kesin kök nedeni hâlâ açık not olarak izlenir.
- **Planlanan geliştirme:** `/feed/playlists` sayfasını aşağı kaydırmadan klasör içi eksik kapak görsellerinin bağımsız yüklenmesi ve kırık kapak fallback iyileştirmesi.

---

## English Summary

**YouTube Playlist Folders** (`v1.9.3`) is a live, privacy-first **Manifest V3** browser extension published on the [Chrome Web Store](https://chromewebstore.google.com/detail/pmelcgpeljgofjbpbalighhaoldindcj). It helps users organize saved YouTube playlists into color-coded local folders across multiple isolated profiles — **without modifying the user's YouTube account, order, or privacy settings**.

- **Architecture:** Vanilla TypeScript (zero runtime frameworks), strict schema validation (`version: 1`, 2 MB cap, null-prototype maps), lazy route activation gate, trusted user-event gating, and a serialized background service worker write queue with `ifCurrent` snapshot protection.
- **Privacy & Security:** Only the `storage` permission is requested, host access is restricted to `www.youtube.com`, CSP is `script-src 'self'; object-src 'none'`, and there is **no OAuth, cookie reading, telemetry, or remote server**. Optional playlist duration lookups use strictly anonymous read-only `GET` requests (`credentials: 'omit'`, `no-referrer`, `redirect: 'error'`).
- **Quality:** 120/120 automated tests PASS, TypeScript type-checking, automated bundle integrity checks (11 files / 72.1 KB), and **tr / en / ja** localization.
- **Transparency:** This repository is a **public product & engineering showcase** maintained in sync with the private development repository. Source code remains proprietary. Screenshots shown above are synthetic previews.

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
