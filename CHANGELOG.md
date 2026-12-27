# Sürüm Notları — YouTube Liste Klasörleri

> Bu dosya, özel geliştirme deposundaki sürüm kayıtlarından otomatik olarak oluşturulur.

## v1.9.3 — 2026-11-23

- Elle girilen toplam süre artık eski ölçümün önünde gösterilir; alan boşaltılınca kayıtlı ölçüm yeniden görünür.
- Süre veya tamamlanma sayısı güncellenirken devam eden sürükleme bozulmaz; görünüm sürükleme bitince ya da iptal edilince güncellenir.
- Süre ipucu değiştiğinde klavye odağı başka karta veya araç çubuğuna atlamaz. Klasör kaydedildikten sonra odak, sayfayı kaydırmadan açan düğmeye döner.
- Simge ve sayı düğmelerine ekran okuyucular için açıklayıcı adlar eklendi.

---

## v1.9.2 — 2026-11-23

- Popup'ın bazı durumlarda aşırı dar açılması düzeltildi; popup artık sabit 380 px genişlikle açılır.
- Başlıktaki logonun sıkışması engellendi. Veriler ve iş akışları değişmedi.

---

## v1.9.1 — 2026-11-23

- “YouTube’dan süreyi oku” düğmesi, kayıtlı bir toplam varken sonucu yok saymıyor; açıkça istenen okuma kaydı günceller. Otomatik okuma yalnız eksik değerler için çalışır.
- Geç gelen süre sonucunun başka sekmede elle girilen veya ölçülen süreyi ezmesi engellendi. Veri şeması ve mevcut yedekler değişmedi.
- Okuma başarısız olursa kayıtlı değer korunur ve durum mesajı gösterilir. Sürenin elle girildiği ipucunda belirtilir.

---

## v1.9.0 — 2026-11-22

- Özel kapaklı klasörlerde klasör adı koyu alt gradyan, beyaz metin ve klasör rengi vurgusuyla yeniden okunur hale geldi; klasör içi başlık ve kontroller uyumlu gradyanlar kullanır.
- Açık onayla, herkese açık YouTube liste sayfasından çerezsiz ve salt okunur otomatik toplam süre okuma eklendi. Elle girilen süre korunur; gizli veya kısmi listeler için toplam tahmin edilmez.
- Kartlar arka planda yenilenirken klavye odağı korunur.

---

## v1.8.2 — 2026-11-22

- Özel kapak üstündeki yinelenen başlık kaldırıldı. Varsayılan ve özel kapaklar aynı 16:9 alanı kullanır; tam ad ve liste sayısı kapağın altında gösterilir.
- Yeni kapaklar varsayılan olarak sığdırılır; isteğe bağlı Doldur/ortadan kırp seçeneği eklendi. Saydam görseller nötr arka planla kaydedilir. Daha önce kırpılarak kaydedilmiş kapakların kesilen kısmı geri gelmez; görseli yeniden seçmek gerekir.
- Görsel işlenirken kaydetme engellendi; bozuk görsellerde veri kaybı olmadan varsayılan kapağa dönülür.
- Uzun klasör adlarında başlık alanı esner; liste kartlarında başlık, bilgi, rozet ve ilerleme/süre/sıralama kontrolleri ayrı alanlara yerleşti. Popup uzun metin, dar ekran ve azaltılmış hareket tercihini daha iyi destekler.

---

## v1.8.1 — 2026-11-22

- Varsayılan klasör kapakları ikon yerine renk geçişi ve ortalanmış büyük beyaz başlık kullanır. Başlık büyük harfle gösterilir; kayıtlı ad değişmez.
- Kart altındaki ad, liste sayısı, menü ve özel kapaklar korunur. Yüklenemeyen özel kapak varsayılan yazılı kapağa döner.

---

## v1.8.0 — 2026-11-22

- Klasördeyken ilk Geri tuşunun sayfada kalıp ikincisinin sayfadan çıkması düzeltildi. İleri, yenileme ve üst klasör bağlantısı korunur; hızlı çift geri dönüş engellenir.
- Toplam süre ölçümü eklendi: sayfadaki tüm numaralı videolar ve süreleri okunabiliyorsa toplam saniye hassasiyetinde kaydedilir ve klasörde saat olarak gösterilir. Eksik, canlı veya gizli videolar varsa toplam hesaplanmaz; otomatik kaydırma, ağ taraması veya yeni izin yoktur.
- Ölçülen süreler yedekleme ve içe aktarmada korunur; ilerleme seçicisine tıklarken yanlışlıkla sürükleme başlaması engellendi.

---

## v1.7.0 — 2026-11-22

- Kişisel klasörler yalnız `/feed/playlists` sayfasında gösterilir; kanal listelerinde görünmez.
- Başlangıçta veriler 10 saniye içinde okunamazsa görünür bir yeniden deneme seçeneği sunulur. Değişiklikler otomatik olarak tekrarlanmaz.
- Başlamadı / Devam ediyor / Tamamlandı durumları ve tamamlananları alta gruplama eklendi. Eski kayıtlar ve elle verilen sıra korunur.
- Toplam süre dakika olarak elle girilebilir ve saat olarak gösterilir.
- Açılan oynatma listesi ve izleme sayfasında etkin profilin klasör bilgisi salt okunur gösterilir.
- Yerel klasör kapağı görseli eklendi: en fazla 5 MB girdi, 480×270 boyut ve 180 KB kayıt sınırı.
- Sürükleme animasyonları ve azaltılmış hareket tercihi desteği eklendi.

---

## v1.6.5 — 2026-10-13

- Liste sırası doğrulaması hızlandı; eksik, yinelenen veya başka klasöre ait kayıt içeren sıralama istekleri bütünüyle reddedilir.
- YouTube kart başlıkları değiştiğinde ya da sayfa yapısı yeniden düzenlendiğinde klasör görünümü güncel kalır.
- Silinmiş bir klasöre atama yapılmaya çalışılırsa güvenli bir hata ve yeniden seçim sunulur; diyalog, profil veya sayfa kapanınca bekleyen atama iptal edilir.
- İptal edilen sürükleme sonraki tıklamayı yutmaz.
- Popup düzenleme formunun erişilebilirlik durumu tutarlı hale geldi; gecikmeli başarı mesajları seçili dilde gösterilir. Veri şeması ve izinler değişmedi.

---

## v1.6.4 — 2026-10-12

- “Oluştur ve ekle”, birden çok sekme aynı anda güncellense de listeyi doğru klasöre ekler.
- Sayfadan kaldırılan kartların rozet ve görünürlük etkileri temizlenir; kayıtlar korunur. Liste seçicideki klasör filtreleri klasör oluşturma, yeniden adlandırma ve silme işlemlerini anında yansıtır.
- Eski verilerde sıra bilgisi eksikse mevcut sıra korunur; 2 MB sınırına yakın eski veriler gereksiz yere büyütülmez. Çok sayıda sıralamadan sonra göreli sıra korunarak sıra numaraları sıkıştırılır.
- Popup ilk yükleme ve işlemler sırasında kontrolleri kilitler, başarısız başlangıçta yeniden deneme sunar. İptal edilen dosya okuması önizleme açmaz; seçilen dosya adı gösterilir. Profil düğmelerinde klavye odağı korunur. Veri şeması ve izinler değişmedi.

---

## v1.6.3 — 2026-10-11

- Eklenti arayüzü yalnız oynatma listeleri sayfasına gelindiğinde başlatılır; diğer YouTube sayfalarında depolama okunmaz ve dinleyici çalışmaz. İzleme sayfasından listelere geçiş yenilemesiz çalışır.
- Sayfa değiştikten sonra geç gelen yanıtlar eski arayüzü yeni sayfada açamaz; sayfa izleme yükü azaltıldı.
- Kapak görseli olmayan kartlar için video kapağı üretilmez; bilinen özel kapaklar geçici video görselleriyle ezilmez.
- Popup açıkken başka yerden yapılan değişiklikler korunur; 2 MB veri sınırı normalleştirmeden sonra da denetlenir. Veri şeması ve izinler değişmedi.

---

## v1.6.2 — 2026-10-10

- Eklenti simgesi tüm boyutlarda yenilendi; klasör/oynatma işareti ve ortak görsel dil kullanılır.
- Yeni mağaza ekran görüntüleri ile küçük ve büyük tanıtım görselleri hazırlandı.

---

## v1.6.1 — 2026-10-10

- Güvenlik iyileştirmesi: eklenti arayüzündeki işlemler yalnız gerçek fare veya klavye etkileşimiyle yapılabilir; sayfa betiklerinin ürettiği sahte tıklama, sürükleme veya form olayları kayıt yapamaz.
- Geçersiz liste kimlikleri içeren komutlar bütünüyle reddedilir.
- Bozuk kart bağlantıları diğer kartları etkilemeden atlanır; kapak adresleri için güvenli sınırlar korunur. Veri şeması ve izinler değişmedi.

---

## v1.6.0 — 2026-10-10

- İngilizce çevirilerde tekil/çoğul düzeltmeleri yapıldı.
- Profil simgeleri 5'ten 20'ye, profil/klasör renkleri 16'ya çıkarıldı; adlandırılmış renkler ve canlı profil önizlemesi eklendi.
- Ana listeler, klasörler ve liste seçicide ilerleme filtresi; klasör içinde mevcut sıra / A–Z / Z–A görünümü eklendi. Filtreler kayıtlı sırayı değiştirmez; alfabetik veya filtreli görünümde sürükleme kapalıdır.
- Yeni etiketler üç dilde sunulur; renk ve simge paletleri klavyeyle kullanılabilir. Eski özel renk ve simgeler korunur.

---

## v1.5.0 — 2026-10-10

- Türkçeye ek olarak İngilizce ve Japonca arayüz desteği eklendi. Dil popup'tan seçilir ve açık YouTube sekmelerine hemen uygulanır.
- Ekran metinleri, onaylar, hata mesajları ve erişilebilirlik etiketleri çevrilir; kullanıcı adları ve YouTube bilgileri olduğu gibi kalır.
- Eski kayıtlar Türkçe varsayılanla açılır; yedekten profil eklemek dil tercihini değiştirmez. Dil değişince klasör görünümü ve filtreler korunur.

---

## v1.4.12 — 2026-10-04

- Büyük JSON yedeklerinin 2 MB içe aktarma sınırını aşması düzeltildi; yedekler dışa aktarılmadan önce doğrulanır ve kompakt kaydedilir.
- Gizlilik ve yayın bilgileri güncellendi. Veri şeması ve izinler değişmedi.

---

## v1.4.11 — 2026-10-03

- YouTube sayfa geçişlerinden sonra klasörlerin gizli bir kart alanına bağlanması düzeltildi; görünür oynatma listeleri alanına yeniden bağlanılır.

---

## v1.4.10 — 2026-10-03

- Yeni sekmede geç yüklenen veya YouTube açılışında değişen kart alanına sayfa yenilemeden bağlanılır.

---

## v1.4.9 — 2026-10-03

- Yayın hazırlığı: kullanım, gizlilik ve mağaza bilgileri güncellendi; paket bütünlüğü SHA-256 ile doğrulanır. Veri şeması değişmedi.

---

## v1.4.8

- Değişmeyen sayfa bölgeleri korunur; odak dönüşü otomatik kaydırma yapmaz.

---

## v1.4.7

- Ana YouTube listeleri için YouTube sırasını koruyan klasör filtresi.

---

## v1.4.6

- Renkli simgeli özel filtre menüsü ve klavye desteği.

---

## v1.4.5

- Liste seçicide klasör filtresi ve gizli seçim sayacı.

---

## v1.4.4

- Klasör içi başlık, klasör rozetleri ve taşıma onayı; güncel YouTube kart kapakları.

---

## v1.4.3

- Klasör görünümleri için tarayıcı geri/ileri geçmişi.

---

## v1.4.2

- Profil düzenleme, onaylı silme ve son profil koruması.

---

## v1.4.1

- Canlı klasör önizlemesi ve renk paleti.

---

## v1.4.0

- Modern popup, profil simgeleri ve mevcut veriyi koruyan yedek içe aktarma.
