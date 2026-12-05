# KIVON — Website & Admin Control Center

KIVON'ın Türkçe/İngilizce kurumsal web sitesi, Astro derleme altyapısı ve Node.js tabanlı yerel CMS yönetim paneli.

## Gereksinimler
- Node.js 20.3 veya üzeri (Node 22 LTS önerilir)
- npm

## Windows'ta ilk kurulum
1. ZIP'i yeni ve boş bir klasöre çıkarın.
2. Klasörün içinde PowerShell veya Komut İstemi açın.
3. `npm install`
4. `npm run setup-admin` — yönetici e-postası ve en az 14 karakterli şifre belirleyin.
5. `npm run build`
6. `npm start`
7. Site: `http://127.0.0.1:4321` · Yönetim paneli: `http://127.0.0.1:4321/admin/`

Panel girişi e-posta ve şifre ile yapılır. Her yeni terminal oturumunda proje klasöründe `npm start` komutunu çalıştırın. `npm run dev` yalnızca Astro tasarım geliştirme sunucusudur; Node API ve yönetim paneli için `npm start` kullanılır.

## v4.7.0 — Yayın hazırlığı
- Türkçe/İngilizce SSS ve yasal bilgilendirme sayfaları eklendi.
- Çerez tercih arayüzü eklendi; zorunlu oturum çerezi ve tarayıcı yerel depolamasında tercih kaydı açıklanır. Analitik/reklam etiketi eklenmedi.
- İletişim formunda KVKK aydınlatma metninin okunduğuna dair zorunlu bildirim ve sunucu tarafı kontrolü eklendi.
- İletişim kayıtlarına aydınlatma sürümü ve bildirim zamanı eklenir.
- Sitemap ve footer yasal/SSS bağlantıları güncellendi.

## Yönetim paneli
- **Genel Bakış:** içerik ve iletişim talepleri özeti.
- **Sayfalar:** kayıt oluşturma/düzenleme, taslak/yayın/zamanlanmış yayın durumu, URL yolu ve SEO alanları. Yayınlanan kayıtlar mevcut sayfa metinlerini günceller; mevcut olmayan URL yolları için KIVON görsel dilinde temel bir sayfa sunulur.
- **Hizmetler:** hizmet kayıtlarının içerik yönetimi.
- **Blog & İçerik:** yazı oluşturma, taslak/yayın/zamanlanmış yayın durumu. Türkçe yazılar `/blog`, İngilizce yazılar `/en/blog` sayfasında listelenir; detay adresleri dil yolunu korur.
- **Medya Merkezi:** PNG/JPG/WEBP yükleme (dosya başına 8 MB), dosya imzası doğrulama, sunucuda saklama, URL kopyalama ve medya silme.
- **SEO Merkezi:** sayfa SEO başlığı/açıklaması, sunucu tarafında üretilen canonical meta verisi ve Open Graph etiketleri; `robots.txt` ve sunucudan üretilen dinamik `sitemap.xml`. CMS ile oluşturulan yayın sayfaları ve Türkçe/İngilizce blog yazıları doğru dil URL'leriyle sitemap içine eklenir.
- **Sürüm Geçmişi:** düzenlenen sayfaların/hizmetlerin/yazıların önceki kayıt görüntüleri; Administrator ve Editor rolleri eski sürümü geri yükleyebilir. Geri yükleme öncesinde mevcut sürüm de güvenlik amacıyla geçmişe eklenir.
- **Dil Yönetimi:** kayıtların `translationGroupId` alanıyla Türkçe/İngilizce eşleştirilmesi ve eksik dil sürümlerinin izlenmesi. Her dil sürümü ayrı içerik kaydı olarak düzenlenir.
- **Kullanıcılar & Yetkiler:** Administrator, Editor, Translator ve Author rolleri; kullanıcı oluşturma, rol değiştirme, etkinleştirme/devre dışı bırakma. Author rolü yayın yapamaz; içerikleri taslak olarak kaydedilir.
- **İletişim Talepleri:** web formundan gelen talepleri görüntüleme ve kapatma.
- **Sistem Ayarları:** içerik JSON yedeği indirme ve geri yükleme. Yedek; kullanıcı hesaplarını, şifre özetlerini ve sürüm geçmişini içermez; yüklenen görsel dosyalarının kendisi ayrıca yedeklenmelidir.

## Roller
- **Administrator:** tüm yönetim işlevleri ve kullanıcı yönetimi.
- **Editor:** içerik, medya, SEO, revizyon ve iletişim talepleri.
- **Translator:** yalnızca İngilizce sayfa/hizmet/yazı kayıtlarını görme ve çevirme yetkisi.
- **Author:** yalnızca kendi blog yazılarını oluşturma, düzenleme ve silme; tüm kayıtlar sunucu tarafından taslakta tutulur.

Yeni kullanıcı şifreleri en az 14 karakter olmalıdır; Translator yalnızca İngilizce kayıtları düzenleyebilir, Author yalnızca kendi yazılarını taslak olarak yönetebilir; şifreler scrypt özeti olarak saklanır. Yönetici hesabı ilk kurulumda `.env` dosyasında oluşturulur. `.env` dosyasını paylaşmayın veya sürüm kontrolüne eklemeyin.

## Veri ve güvenlik
- Varsayılan yerel depolama `data/content.json` içinde atomik dosya değişimiyle saklanır.
- `DATABASE_URL` tanımlandığında PostgreSQL kullanılır. İlk bağlantıda `kivon_state` tablosu oluşturulur; tablo boşsa mevcut `data/content.json` içeriği otomatik olarak ilk veri olarak aktarılır. PostgreSQL modunda sağlık kontrolü `storage: "postgres"` döndürür.
- Bu ilk PostgreSQL adaptörü uygulama durumunu tek bir JSONB kaydında tutar; bu, tek uygulama sunuculu başlangıç için geçiş katmanıdır, normalize edilmiş çok tablolı CRM/veri modeli değildir. Eşzamanlı güncelleme çakışmaları sessizce ezilmez; istek 409 ile reddedilir.
- Oturumlar HttpOnly + SameSite=Strict cookie kullanır; oturum süresi 8 saattir.
- Yazma istekleri oturum CSRF belirteci ve aynı-kaynak kontrolüyle korunur.
- Giriş denemeleri ve iletişim formu için IP tabanlı hız sınırları vardır.
- Yüklenen PNG/JPG/WEBP görseller `public/uploads/` altında benzersiz dosya adlarıyla saklanır; uzantı/MIME kontrolüne ek olarak dosya imzası doğrulanır.
- Admin sayfası arama motoru indekslemesine kapalıdır.

## PostgreSQL kurulumu
1. Yönetilen bir PostgreSQL veritabanı oluşturun (ör. Neon, Supabase veya hosting sağlayıcınız).
2. Sağlayıcının SSL zorunlu bağlantı adresini alın.
3. `.env` dosyasına `DATABASE_URL=...` ekleyin. Bağlantı adresini gizli tutun; repoya veya sohbete koymayın.
4. Mevcut `data/content.json` dosyasını silmeyin. İlk `npm start` sırasında tablo boşsa içerik, kullanıcılar, ayarlar ve talepler otomatik aktarılır.
5. `/api/health` yanıtında `storage: "postgres"` görünce geçişin etkin olduğunu doğrulayın. İlk geçişten sonra ayrıca veritabanı yedeği alın.

## E-posta bildirimleri
İletişim formu talepleri her durumda yönetim paneline kaydedilir. E-posta bildirimi isteğe bağlı olarak Resend üzerinden gönderilir. Resend hesabında `kivontr.com` gönderici alan adını doğrulayın; ardından `.env` içine `RESEND_API_KEY`, `EMAIL_FROM` (ör. `KIVON <bildirim@kivontr.com>`) ve `CONTACT_TO=kivoniletisim@gmail.com` değerlerini ekleyin. `GET /api/health` yanıtındaki `emailConfigured` alanı yapılandırmanın mevcut olup olmadığını gösterir; gerçek teslimat için deneme e-postası gönderip gelen kutusu/spam klasörünü kontrol edin.

## Güvenlik ve üretim yapılandırması
Üretim ortamında `NODE_ENV=production`, `HOST=0.0.0.0`, `COOKIE_SECURE=true` ve HTTPS kullanan `SITE_URL=https://kivontr.com` ayarlayın. Sunucu üretim modunda Secure cookie, HTTPS SITE_URL ve yönetici kimlik bilgileri yoksa başlamayı reddeder. Reverse proxy arkasında HTTPS zorunludur. İletişim formunda honeypot alanı, kaynak doğrulaması ve hız sınırı bulunur. API yanıtları no-store ve güvenlik başlıklarıyla gönderilir. `GET /api/health` servis sürümünü ve e-posta yapılandırma durumunu döndürür; gizli değerleri döndürmez.

## Önemli üretim sınırları
Bu paket yerel kullanım ve tek sunuculu küçük ölçekli yayın için hazırlanmıştır; bağımsız bir güvenlik denetimi veya yüksek erişilebilirlik garantisi değildir. Astro üretim derlemesi kurulum ortamında `npm run build` ile doğrulanmalıdır. PostgreSQL bağlantısı `DATABASE_URL` ile etkinleştirilebilir. JSONB durum kaydı tek sunucu başlangıç aşaması içindir; birden fazla uygulama sunucusu, yüksek eşzamanlılık veya gelişmiş raporlama için normalize edilmiş tablolara geçiş ve kapsamlı yük testi gerekir. MFA, e-posta ile parola sıfırlama, CRM entegrasyonu, harici depolama/CDN ve otomatik şifreli bulut yedeklemesi bu sürümde yoktur. E-posta bildirimi yalnızca Resend yapılandırıldığında aktiftir. Zamanlanmış yayın sunucu içi 30 saniyelik kontrol döngüsüyle tetiklenir; süreç durursa yayın kontrolü de durur. Üretim ölçeğinde kalıcı bir iş kuyruğu tercih edilmelidir.

İnternete açmadan önce HTTPS reverse proxy, `HOST=0.0.0.0`, `COOKIE_SECURE=true`, güvenlik testleri, düzenli ve şifreli yedekleme, erişim kayıtları ve KVKK/çerez metinlerinin hukuki kontrolü gerekir. `.env` ve `data/` klasörlerini web üzerinden erişilebilir hale getirmeyin.

## Canlı sunucuya alma
Node.js destekli hosting/VPS ve alan adı gerekir. Bunlar sağlanmadan bu paket yerel olarak çalıştırılabilir ancak internete canlı alınmış sayılmaz. HTTPS'i Nginx/Caddy gibi reverse proxy ile sonlandırın ve `.env` ayarlarını sunucu ortamına göre yapılandırın.


## v4.7.0 yayın öncesi engeller
Bu sürümde yasal sayfalar teknik taslak olarak eklenmiştir. Veri sorumlusunun resmi unvanı ve tebligat adresi, saklama süreleri, sağlayıcıların veri işleme/ülke bilgileri ve uluslararası aktarım koşulları doğrulanmadan KVKK/gizlilik metinleri hukuken tamamlanmış sayılmaz. Canlı alan adında gerçek çerez/üçüncü taraf istek taraması yapılmalıdır. Üretim için HTTPS hosting, `HOST=0.0.0.0`, `NODE_ENV=production`, `COOKIE_SECURE=true`, `SITE_URL=https://kivontr.com`, yönetici kimlik bilgileri ve Resend gönderici alan adı doğrulaması gerekir. Bu arşiv `.env`, veritabanı verisi veya kullanıcı yüklemelerini içermez; mevcut `.env` dosyanızı asla üzerine yazmayın.
