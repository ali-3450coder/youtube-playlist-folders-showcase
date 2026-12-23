# Güvenlik ve Gizlilik Politikası

## Gizlilik modeli
- **Yalnızca yerel depolama:** Profiller, klasörler, atamalar, sıralama ve ilerleme kayıtları cihazınızda `chrome.storage.local` içinde saklanır.
- **Minimum izinler:** Eklenti yalnızca `storage` iznini ister; içerik betiği yalnızca `https://www.youtube.com/*` adresinde çalışır.
- **Sıfır takip:** Geliştiriciye ait sunucu, analitik, reklam kimliği, telemetri, çerez/token okuma veya YouTube yazma API'si yoktur.
- **Anonim süre okuma:** Toplam süre doğrulaması için yalnızca herkese açık oynatma listesi sayfalarına çerezsiz ve kimlik doğrulamasız (`credentials: 'omit'`, `no-referrer`, `redirect: 'error'`, 8 sn zaman aşımı, 4 MB sınır) salt okunur `GET` isteği gönderilir.
- **İçerik güvenlik politikası:** `script-src 'self'; object-src 'none'` — uzaktan kod yürütülmez.

Resmî gizlilik politikası: https://sites.google.com/view/ali3450-coder-gizlilik

## Güvenlik bildirimi
Bir güvenlik açığı veya gizlilik sorunu fark ederseniz:
1. Hassas kişisel verilerinizi veya özel oynatma listesi bağlantılarınızı herkese açık bir Issue içinde **paylaşmayın**.
2. Bu vitrin deposunda kısa bir başlıkla bildirim açabilir veya [Chrome Web Store destek bağlantısını](https://chromewebstore.google.com/detail/pmelcgpeljgofjbpbalighhaoldindcj) kullanarak **ali3450-coder** ile iletişime geçebilirsiniz.

Mağazada yayımlanan paket gizleme/obfuscation içermez ve standart tarayıcı araçlarıyla incelenebilir.
