# Sürüm Notları — YouTube Liste Klasörleri

> Bu dosya, özel geliştirme deposundaki sürüm kayıtlarından otomatik olarak oluşturulur.

## v1.9.3 — 2026-11-23

- Dört kollu kalite incelemesi: veri/kuyruk/yedek, yaşam döngüsü/DOM/gezinme, UI/erişilebilirlik/paket ve ana entegrasyon/güvenlik kontrolü.
- Manuel toplamın eski ölçüm yerine görünümde öncelikli olması düzeltildi; elle girilen alan boşaltılınca saklı ölçüm görünür.
- Süre veya tamamlanma sayısı güncellemesinin aktif pointer/native sürükleme kaynağını DOM'dan kaldırması önlendi. Görünüm hareket boyunca ertelenir; bitiş, iptal, capture kaybı veya pencere odağı kaybında güncel state ile yenilenir. Gezinme ve cleanup hareketi sonlandırır.
- Değişen süre tooltip'i nedeniyle odağın başka karta/araç çubuğuna atlaması sabit kontrol anahtarıyla düzeltildi. Klasör kaydından sonra modal, yeniden oluşturulan açıcı kontrole preventScroll ile döner.
- Sembol/sayı düğmelerine açıklayıcı erişilebilir ad eklendi; görünür metinli süre/breadcrumb adları korunur.
- Gerçek tarayıcı/fare/ekran okuyucu kabulü bu tur yapılmadı.

---

## v1.9.2 — 2026-11-23

- Kullanıcının ekran görüntüsündeki aşırı dar popup için viewport bağımlı `width: min(380px, 100vw)` kaldırıldı. html/body bağımsız 380 px genişlik ve alt sınır kullanır; popup otomatik boyutlandırması geçici viewport genişliğine bağlı değildir.
- Header logosunun flex ile ezilmesi engellendi. Veri/iş akışları değişmedi.
- Popup boyutlandırma CSS sözleşmesi için önce başarısız, düzeltmeden sonra başarılı regresyon testi eklendi. Gerçek Brave görsel kabulü yapılmadı

---

## v1.9.1 — 2026-11-23

- Kayıtlı toplam için “YouTube’dan süreyi oku” düğmesinin sonucu sessizce atması düzeltildi. Açık yenileme isteği, okuma sırasında değişmemiş kaydı günceller; otomatik okuma yalnız eksik değerler içindir.
- Geciken süre sonucu ile başka sekmede manuel/ölçülen süre yazılması arasındaki yarış giderildi: duration komutundaki isteğe bağlı ifCurrent karşılaştırması background kuyruğunun güncel verisinde yapılır. Aynı koruma DOM ölçümünde de kullanılır. Şema ve mevcut yedekler değişmez.
- Başarısız açık okuma kayıtlı değeri koruyup durum mesajı gösterir. Manuel süre kaynağı tooltip'te yeniden belirtilir; runtime tanısı güncel sürümü gösterir.
- Tarayıcı/masaüstü kullanılmadı; belirtilmeyen kullanıcı hatasıyla aynı hata olduğu iddia edilmez.

---

## v1.9.0 — 2026-11-22

- Özel kapak üzerinde klasör adı koyu alt gradyan, beyaz metin ve klasör rengi vurgusuyla yeniden görünür. Klasör içi başlık/kontrol grupları uyumlu gradyanlar kullanır.
- Kullanıcının açık onayıyla çerezsiz, salt okunur YouTube liste sayfasından otomatik kesin toplam süre okuması eklendi. İstek/süre/boyut sınırları, iptal, eksik veri kontrolü ve manuel süreyi koruma eklendi. Gizli veya kısmi listeler için toplam uydurulmaz.
- Asenkron kart yenilemesinde klavye odağı korunur. Ayrıştırıcı, anonim istek sözleşmesi, sıra/eksik veri, eşzamanlılık, geç sonuç ve iptal regresyonları test edildi.
- Tarayıcı/masaüstü kullanılmadı; canlı anonim HTTP doğrulaması görsel kabul sayılmaz.

---

## v1.8.2 — 2026-11-22

- Özel kapak görselinin üstündeki yinelenen başlık kaldırıldı. Varsayılan ve özel kapak aynı 16:9 grid alanını kullanır; tam ad ve liste sayısı kapak altında, menü ayrı rezerv alanda kalır.
- Yeni kapaklar varsayılan olarak sığdırılır; Doldur/ortadan kırp seçeneği eklendi. Saydam görseller nötr arka planla JPEG'e dönüşür. Önceki kaydedilmiş kırpılmış görselin kayıp kısmı geri getirilemez; yeniden seçmek gerekir.
- Bekleyen decode sırasında submit engellendi; kaldırma/eski sonuç yarışları ve bozuk görsel fallback'i veri silmeden korunur.
- Klasör içi başlık alanı uzun adlarda esner; liste kartlarının başlık/metadata/rozet ve ilerleme/süre/sıralama kontrolleri ayrı alanlarda düzenlendi. Popup uzun metin/dar ekran/azaltılmış hareket desteği iyileştirildi.
- Kullanıcı sınırı gereği tarayıcı veya masaüstü kullanılmadı; piksel/görsel kabul yapılmadı.

---

## v1.8.1 — 2026-11-22

- Varsayılan klasör kapakları referans görsele göre ikon yerine renk geçişi ve ortalanmış büyük beyaz başlık kullanır. Başlık görünümde büyük harftir; kayıtlı ad değişmez.
- Kart altındaki ad/liste sayısı/menü ve özel kapaklar korunur. Yüklenemeyen özel kapak varsayılan yazılı kapağa döner.
- Kullanıcı yalnız kod düzenlemeye izin verdiğinden tarayıcı/masaüstü ve görsel kabul yapılmadı

---

## v1.8.0 — 2026-11-22

- İlk Back'te klasörde kalıp ikinci Back'te sayfadan çıkma: eksik native history state geri yüklemesi düzeltildi. Yerel fragment ile Forward/yenileme, popstate snapshot ile breadcrumb parent korunur; hızlı çift dönüş engellenir.
- Toplam süre ölçümü eklendi: gerçek YouTube yeni/legacy DOM'unda bütün numaralı videolar ve süreleri okunabiliyorsa saniye hassasiyetinde kaydedilir, klasörde saat olarak gösterilir. Eksik/canlı/gizli veri toplam sayılmaz; otomatik scroll, ağ taraması veya yeni izin yok.
- measured duration migration/keşif/yedek/import koruması; progress select kaynaklı kazara drag engeli.
- Gerçek Brave gezinme, süre, rozet, kalıcılık ve kanal izolasyonu kabul örnekleri; sentetik çalışma alanında gerçek raster kapak ve fare sürüklemesi.
- Sınırlama: eski aralıklı medya döngüsü bu örneklerde görülmedi; tüm oynatma koşullarının çözümü iddia edilmez. Yayın yapılmadı.

---

## v1.7.0 — 2026-11-22

- Kişisel klasör UI kapsamı `/feed/playlists` ile sınırlandı; kanal listeleri artık kişisel klasörleri göstermez.
- Başlangıç okumalarına 10 saniye sınırı ve görünür yeniden deneme eklendi. Mutasyonlar otomatik tekrar edilmez; hata logları işlem türünü belirtir.
- Başlamadı / Devam ediyor / Tamamlandı ve tamamlananları alta gruplama eklendi. Eski `done` kayıtları ve manual sıra korunur.
- Elle toplam dakika girişi ve saat gösterimi eklendi; otomatik süre hesabı değildir.
- Açılan playlist/watch listesinde etkin profilin klasör durumu salt okunur gösterilir; kanal sayfasında kişisel UI yoktur.
- Yerel raster klasör kapağı: 5 MB girdi, 480×270 sıkıştırma, 180 KB kayıt sınırı; veri koruyan doğrulama/import.
- Sürükleme kaynağı/hedef animasyonu ve azaltılmış hareket tercihi desteği eklendi.
- Mağaza yayını yapılmadı.

---

## v1.6.5 — 2026-10-13

Derin incelemedeki D01–D08 düzeltildi. Liste sırası doğrulaması Set üyeliğiyle doğrusal çalışır; eksik, tekrar veya başka klasöre ait kimlikler atomik reddedilir. Native kart title değişimleri izlenir; aynı grid başka ata zincirine taşınırsa lifecycle gözlemcileri yeniden bağlanır. Silinen atama hedefi güvenli hata ve tekrar seçim sunar; kapanan diyalog/profil/sayfa sonrası bekleyen atama iptal edilir. İptal edilen sürükleme sonraki aktivasyonu yutmaz.
Popup düzenleme formunun aria-expanded durumu tutarlıdır; geciken başarı mesajı güncel dilde çevrilir. Güvenlik smoke gerekli hedef yoksa PASS yerine NOT RUN gösterir. Yeni regresyonlar standart release kapısına eklendi. Şema, izinler ve native bağlantılar değişmedi. Mağazaya gönderilmedi; gerçek yeni sürüm kabulü ayrıca kaydedilir.

---

## v1.6.4 — 2026-10-12

Kod taramasındaki A01–A11 düzeltildi. Oluştur ve ekle, kendi işlem sonucundaki klasör kimliğini kullanır; eşzamanlı sekme güncellemeleri yanlış hedefe atama yapmaz. Grid dışına taşınan kartın yerel görünürlük/rozet etkileri temizlenir; kayıtları korunur. Açık liste seçicinin klasör filtreleri güncel oluşturma/ad değiştirme/silme işlemlerini izler.
Eski veride eksik sıra alanı JSON'a eklenmez; örtük sıra eski global kayıt indeksinden hesaplanır. 2 MB sınırına yakın eski veri yalnız eksik varsayılanlarla şişirilmez; açık kullanıcı alanları ve sınır korunur. Keşif kayıt sayısını bir kez hesaplar. Sıra taşmasında mevcut göreli sıra korunarak kompaktlaştırılır; revision tamsayı sınırında taşmaz ve yeni storage olayları geciken cevaplara üstün tutulur.
Popup ilk okuma/işlem sırasında kontrolleri kapatır, başarısız başlangıca tekrar deneme sunar. Eski veya iptal edilmiş dosya okuması önizleme açamaz; seçilen dosya adı gösterilir. Profil düğmeleri kimlikle güncellenir ve klavye odağı korunur. Audit PoC'leri doğru davranış regresyonlarına çevrilip standart release test kapsamına alındı. Şema ve izinler değişmedi. Oynatıcıya müdahale eklenmedi; gerçek Brave oynatma kabulü ayrıca doğrulanır. Mağazaya gönderilmedi.

---

## v1.6.3 — 2026-10-11

Bundle için ortak lazy route kapısı eklendi: ilk liste sayfasına kadar UI/model/çeviri başlangıcı çalıştırılmaz; watch→listeler SPA korunur. Üretim, test ve localhost önizleme aynı kapıyı kullanır; ek izin veya paket dosyası yoktur.
Liste dışı sayfalarda başlangıç storage okuması ve storage dinleyicisi kaldırıldı; geç gelen cevaplar ve dispose edilmiş oturumlar yeni sayfada UI açamaz. Tam sayfa keşif observerı session bağlanınca kapanır; gridin yalnızca ataları izlenir. Popstate native dinleyicilere ulaşır. Görüntüsüz karttan video kapağı üretilmez; bilinen özel kapak geçici video görseliyle ezilmez. Seçici geç keşfi/güncel kapağı gösterir, geçersizleşen native kartın yalnız yerel rozeti temizlenir. Kapak aramaları id indexi kullanır; owned DOM değişiklikleri keşif döngüsü başlatmaz. Keşif devam eden yazmayı bekler; popup busy sırasında yeni revisionu korur. Normalizasyon çıktısı da 2 MB sınırında doğrulanır; eksik sıfır süre alanı veriyi şişirmez. Şema/izinler değişmedi; 15 yeni regresyon standart test kapısında. Gerçek Brave kabulü ve oynatma sonucu ayrıca kaydedilir; mağazaya gönderilmedi.

---

## v1.6.2 — 2026-10-10

İkon ve mağaza görselleri yenilendi. Kullanıcı bu sürümü mağaza incelemesine gönderdiğini bildirdi; yayınlandığı doğrulanmadı. Oynatma/kapak/canlı inceleme kanıtları dahili belge ve dahili belge içinde korunuyor.

---

## v1.6.1 — 2026-10-10

S-01: content arayüzü kullanıcı etkileşimleri ortak güven kapısından geçer; sentetik tıklama/change/drag/submit kayıt yapamaz. Programatik requestSubmit ve checkbox'ın üretebildiği trusted olaylar ayrıca tek kullanımlık gerçek fare/klavye etkileşimiyle sınırlandırılır. S-02: klon sonrası null-prototype sözlük korunur; liste komutları own-property ve identifier kontrolüyle geçersiz kimlikleri atomik reddeder. S-03: bozuk kart bağlantıları bağımsız atlanır; kapak fallback protokol/port/credentials sınırları korunur. Saldırı PoC'leri düzeltme regresyonlarına çevrilip standart release kapısına alındı. jsdom akış testlerinin adaptörü yalnızca ayrı test çıktısında bulunur; üretim güvenlik testleri orijinal bundle kullanır. Şema/izinler değişmedi.

---

## v1.6.0 — 2026-10-10

Çeviri kalite kapısı ve İngilizce tekil/çoğul düzeltmeleri. Profil simgeleri 5'ten 20'ye, ortak profil/klasör renkleri 16'ya genişletildi; adlandırılmış renkler kullanım önerileriyle ve canlı profil önizlemesiyle sunulur. Ana listeler, klasör ve liste seçiminde ilerleme filtresi; klasör içinde mevcut sıra/A–Z/Z–A görünümü eklendi. Filtre ve görünüm sıralaması depolamayı veya native kart sırasını değiştirmez. Alfabetik/filtreli görünümde sürükleme ve sıra işlemleri devre dışıdır; mevcut sıra ve tüm durumlara dönünce etkinleşir. Yeni etiketler üç dilde, paletler klavyeyle erişilebilir. Eski/özel renk ve simgeler korunur; şema ve izinler değişmedi. 30 otomatik test, sentetik tarayıcı QA ve güncelleme rehberi.

---

## v1.5.0 — 2026-10-10

Varsayılan Türkçeye ek olarak İngilizce ve Japonca arayüz desteği eklendi. Popup dil seçimi background yazma kuyruğuyla kaydedilir ve açık YouTube sekmelerine uygulanır. Ekran metinleri, onaylar, hata mesajları ve erişilebilirlik etiketleri çevrilir; kullanıcı adları ve YouTube metadata korunur. Eski şema 1 kayıtları Türkçe varsayılanla geriye uyumlu okunur; yedekten profil eklemek mevcut dil tercihini değiştirmez. Dil geçişinde klasör görünümü, filtre ve native kartlar korunur. Migration, veri koruma, popup yeniden açılış/başarısız yazma ve açık sekme dil geçişi testleri eklendi.

---

## v1.4.12 — 2026-10-04

Büyük JSON yedeklerinde girintinin 2 MB içe aktarma sınırını aşması düzeltildi. Yedek dışa aktarılmadan doğrulanır ve kompakt JSON üretilir. Büyük yedek geri okuma ve yetkisiz eklenti mesajı kontrolleri eklendi. Gizlilik ve yayın rehberi güncellendi. Şema ve izinler değişmedi.

---

## v1.4.11 — 2026-10-03

YouTube SPA geçişinde DOM içinde tutulan gizli ana sayfa kart alanı elenir. hidden değişiklikleri izlenerek görünür oynatma listeleri alanına yeniden bağlanılır. Gerçek Brave’de önceki hata yeniden oluşturuldu; otomatik regresyon testi eklendi.

---

## v1.4.10 — 2026-10-03

Yeni sekmede geç yüklenen veya YouTube başlangıcında değiştirilen kart alanına yenilemesiz bağlanma. Bekleme uyarısı keşfi durdurmaz; bağlı alan değişmediğinde yeniden tarama yapılmaz. Başlangıç regresyon testi eklendi.

---

## v1.4.9 — 2026-10-03

Yayın hazırlığı: güncel kullanım/gizlilik/mağaza belgeleri, AI bakım sözleşmesi, sürüm eşleme, release kapısı, paket varlık doğrulaması ve SHA-256 kanıtı. Kullanıcı verisi şeması değişmedi.

---

## v1.4.8

Keşifte değişmeyen DOM bölgeleri korunur; odak dönüşü otomatik kaydırmaz.

---

## v1.4.7

Ana YouTube listeleri için klasör filtresi, native sıra korunarak.

---

## v1.4.6

Renkli simgeli özel filtre menüsü ve klavye desteği.

---

## v1.4.5

Liste seçicide klasör filtresi ve gizli seçim sayacı.

---

## v1.4.4

Klasör içi başlık, klasör rozetleri ve taşıma onayı; güncel YouTube kart kapakları.

---

## v1.4.3

Klasör görünümleri için tarayıcı geri/ileri geçmişi.

---

## v1.4.2

Profil düzenleme, onaylı silme ve son profil koruması.

---

## v1.4.1

Canlı klasör önizlemesi ve renk paleti.

---

## v1.4.0

Modern popup, profil simgeleri ve mevcut veriyi koruyan yedek import.
# 1.6.2
- Eklenti simgesi tüm boyutlarda yenilendi; klasör/oynatma işareti ve ortak mağaza görsel dili.
- İki 1280×800 mağaza görseli, 440×280 küçük tanıtım ve 1400×560 büyük tanıtım hazırlandı. Mevcut sentetik UI görüntüleri kullanıldı.
- Kullanıcıya yönelik açıklama ile gizlilik paneli geliştirici notları ayrı dosyalara alındı.
