---
title: Gizlilik Politikası
permalink: /privacy-tr/
---
# Offpose — Gizlilik Politikası ve KVKK Aydınlatma Metni

**Yürürlük Tarihi:** 29 Kasım 2026  
**Son Güncelleme:** 10 Aralık 2026  
**Veri Sorumlusu / Geliştirici:** Ramazan Tutar (bireysel geliştirici, Türkiye)  
**İletişim:** `hi@offpose.app`  
**Web Sitesi:** `https://offpose.app/`

> **Kısa ve açık özet:** Offpose, Mac'te yakın arkadaşlarınla günde tek bir gerçek ön kamera fotoğrafı paylaştığın sakin bir uygulamadır. Yalnızca hesabını çalıştırmak, günlük bildirimini göndermek ve fotoğraflarını 24 saatliğine kabul edilmiş arkadaşlarına göstermek için gereken verileri işleriz. **Reklam yok**, **uygulamalar arası takip yok**, **veri satışı kesinlikle yok**. Fotoğraflar 24 saat sonra kaybolur; hesabını istediğin zaman uygulama içinden kalıcı olarak silebilirsin.

---

## 1. Veri Sorumlusu

Offpose, Türkiye'de yerleşik bireysel yazılım geliştiricisi **Ramazan Tutar** ("biz") tarafından işletilmektedir. 6698 sayılı Kişisel Verilerin Korunması Kanunu (**KVKK**) ve Avrupa Birliği Genel Veri Koruma Tüzüğü (**GDPR**) kapsamında veri sorumlusu Ramazan Tutar'dır.

---

## 2. Hangi Verileri Neden Topluyoruz?

Yalnızca Offpose'un çalışması için zorunlu olan verileri toplarız:

| Veri | İşleme amacı | Saklama süresi |
|---|---|---|
| **E-posta adresi** (ve giriş sağlayıcı kimliği) | Hesap oluşturma ve kimlik doğrulama (e-posta + şifre ve 6 haneli doğrulama kodu, Google ile giriş veya Apple ile giriş), şifre sıfırlama kodu gönderimi ve aynı doğrulanmış e-postanın farklı giriş yöntemlerinde birleştirilmesi. | Hesabını silene kadar. |
| **Kullanıcı adı ve görünen ad** | Arkadaşlarının seni kullanıcı adınla bulabilmesi ve fotoğraflarını tanıyabilmesi. Oturum açmış diğer Offpose kullanıcılarına görünür. | Değiştirene veya hesabını silene kadar. |
| **İsteğe bağlı profil fotoğrafı (avatar)** | Adının ve paylaşımlarının yanında profil fotoğrafını göstermek. Oturum açmış kullanıcılar kısa süreli imzalı bağlantılarla görüntüleyebilir. | Değiştirene veya hesabını silene kadar. |
| **IANA saat dilimi** (ör. `Europe/Istanbul`) | Uygulama açılışında ve macOS saat dilimi değiştiğinde sistem ayarından okunur; günde tek bir Offpose bildiriminin **yerel saatle 09:00–21:00** arasında gönderilmesi (seyahat ederken bile yerel günde tek hak) için kullanılır. **GPS veya konum izni asla istemeyiz.** | Hesabın aktifken güncellenir; hesabını sildiğinde silinir. |
| **Arkadaş listesi ve arkadaşlık istekleri** | İstek gönderme/kabul etme/reddetme ve fotoğraflarını yalnızca kabul edilmiş arkadaşlarınla paylaşma. | Arkadaşı çıkarana, isteği iptal/reddedene veya hesabını silene kadar. |
| **Günlük an (prompt) deneme kayıtları** | Günün bildiriminin gönderilme, 60 sn içinde açılma, 30 sn içinde paylaşılma veya kaçırılma durumunu sunucu saatine göre doğrulama (günde tek hak ve paylaşmadan görememe kuralı). | Hesabın aktifken; hesabını sildiğinde silinir. |
| **APNs cihaz belirteci (token)** | Günlük acil (time-sensitive) Offpose bildirimini Apple Push Notification service üzerinden Mac'ine iletme. | Çıkış yaptığında kaydı silinir; hesabını sildiğinde veya Apple geçersiz bildirdiğinde silinir. |
| **Günde tek ön kamera fotoğrafı** | Bugünkü bildirimi 60 saniye içinde açtığında 3·2·1 geri sayımı sonrası otomatik çekilir. Yüklenmeden önce Mac'inde yeniden boyutlandırılır (≤ 1600 px) ve **EXIF/GPS konum üst verileri temizlenir**. | **Paylaşımdan 24 saat sonra erişime kapanır** ve izleyen **1 saat içinde otomatik saatlik temizlik göreviyle depolamadan fiziksel olarak silinir**. |
| **İsteğe bağlı fotoğraf açıklaması** (en fazla 100 karakter) | Fotoğrafını görebilen aynı arkadaşlara fotoğrafla birlikte gösterilir. Fotoğraf yayındayken ekleyebilir, değiştirebilir veya kaldırabilirsin. | Fotoğrafla birlikte silinir. |
| **Şikayetler ve engellemeler** | Bir kullanıcıyı veya fotoğrafı şikayet ettiğinde sebebi, isteğe bağlı notunu ve kimin/neyin şikayet edildiğini saklarız; incelemek için şikayeti (varsa fotoğraf açıklamasıyla birlikte) `hi@offpose.app` adresine e-postayla iletiriz. Engelleme, o kullanıcının seni bulmasını ve istek göndermesini durdurur. | Şikayet incelenene veya hesaplardan biri silinene kadar; engellemeler, engeli kaldırana veya hesabını silene kadar. |
| **Çökme ve hata raporları** | Offpose çöktüğünde, donduğunda veya beklenmedik bir hata aldığında, sorunu düzeltebilmemiz için teknik bir rapor (uygulama sürümü, macOS sürümü, Mac modeli, hata izi ve son uygulama olaylarının kısa bir listesi) Sentry'ye gönderilir. Raporlar **e-posta, kullanıcı adı, fotoğraf, açıklama veya IP adresi içermez**; e-posta adresleri ve oturum belirteçleri gönderilmeden önce temizlenir, IP saklama kapalıdır. | En fazla 90 gün; ardından Sentry tarafından silinir. |
| **Toplu kullanım sayıları** | Hizmetin nasıl gittiğini görmek ve kapasiteyi planlamak için saat dilimine göre günlük toplamlar (ör. yeni kayıt sayısı, kaç kişinin paylaştığı, kaç bildirimin kaçırıldığı). Yalnızca sayılardır; ad, e-posta veya fotoğraf içermez ve seni tanımlamaz. | Anonim istatistik olarak saklanır. |

### Mac'inde Yerel Olarak Saklananlar

- Oturum belirteçlerin güvenli biçimde **macOS Anahtar Zinciri (Keychain)** içinde saklanır.
- Basit arayüz tercihleri (ör. karşılama ekranının tamamlanması, ayna ve ekran ışığı gibi kamera seçenekleri, Offpose'un girişte açılıp açılmayacağı) yalnızca Mac'inde tutulur ve bize gönderilmez.
- Arkadaşlarının fotoğrafları `Cache-Control: no-store, private` başlığıyla yalnızca ekranda görünürken bellekte tutulur; akış kilitlendiğinde veya çıkış yapıldığında bellekten temizlenir.

### Neleri TOPLAMIYORUZ?

- **Reklam ve reklam ağları yok.**
- **Üçüncü taraf davranışsal analitik veya uygulamalar arası takip yok.** Yalnızca yukarıda anlatılan, kendi sunucularımızda hesaplanan anonim günlük sayıları tutarız.
- **GPS / konum izni yok.** Yalnızca sistem saat dilimi adı okunur.
- **Arka planda kamera veya mikrofon erişimi yok.** Ön kamera yalnızca bugünkü bildirimi açtığında veya kamera kontrolünü kendin açtığında devreye girer; kamera kontrolü önizlemesi kaydedilmez ve yüklenmez. Mikrofon hiçbir zaman kullanılmaz.
- **Kişisel verilerin satılması, kiralanması veya aracılarla paylaşılması söz konusu değildir.**

Offpose, güncellemeleri Sparkle ile `offpose.app` (GitHub Pages üzerinde barındırılır) adresinden indirilen imzalı bir güncelleme dosyasıyla kontrol eder. Bu istek yalnızca standart HTTP başlıklarını (uygulama adı ve sürümü, macOS sürümü) içerir; Sparkle'ın isteğe bağlı sistem profili raporlaması **kapalıdır**.

---

## 3. Fotoğraflarını Kimler Görebilir?

- **Paylaşım yapan kabul edilmiş arkadaşlar:** Günlük fotoğrafın yalnızca sana ve kabul edilmiş arkadaşlarına — ve ancak onlar da en son Offpose anında paylaşım yaptılarsa ("paylaşmayan göremez") — görünür.
- **Kilitli akış gizliliği:** Bir arkadaşın son anı kaçırdıysa sunucularımız fotoğrafına erişimi tamamen engeller. Yalnızca sayısal bir özet görür (ör. "3 arkadaşın paylaştı") — fotoğrafın, kullanıcı adın veya kimliğin gösterilmez.
- **Kendin silebilirsin:** Yayındaki fotoğrafını menüsünden istediğin an silebilirsin. Arkadaşlarından hemen kaybolur, dosya bir sonraki temizlikte depolamadan kaldırılır; o gün yeni fotoğraf çekemezsin.
- **24 saat sonra kaybolma:** Paylaşımdan tam 24 saat sonra sunucu erişim kuralları fotoğrafı herkese kapatır; otomatik temizlik görevi takip eden 1 saat içinde dosyayı depolamadan kalıcı olarak siler.
- **Kullanıcı arama dizini:** Arkadaşlarının seni bulabilmesi için kullanıcı adın, görünen adın ve isteğe bağlı profil fotoğrafın oturum açmış kullanıcılara görünür. E-posta adresin, saat dilimin, cihaz belirtecin ve kaçırma/paylaşım geçmişin hiçbir zaman herkese açık değildir.

---

## 4. Veri İşleyenler ve Üçüncü Taraf Altyapı Sağlayıcıları

Offpose'u çalıştırmak için yalnızca aşağıdaki sınırlı altyapı sağlayıcılarından yararlanırız. Bu sağlayıcılar verilerini reklam amacıyla kullanamaz veya satamaz:

| Sağlayıcı | Görev | Bölge / Konum | Gizlilik Politikası |
|---|---|---|---|
| **Supabase** | Veritabanı, kimlik doğrulama, özel dosya depolama, Edge Functions, zamanlanmış görevler ve temizlik | AB (Frankfurt, Almanya) | [supabase.com/privacy](https://supabase.com/privacy) |
| **Brevo** | Yalnızca işlemsel e-posta gönderimi (doğrulama ve şifre sıfırlama kodları ile hesap güvenliği bildirimleri; pazarlama e-postası yok) | AB (Fransa) | [brevo.com/legal/privacypolicy](https://www.brevo.com/legal/privacypolicy/) |
| **Resend** | Bir gönderi şikâyet edildiğinde bize giden dahili e-posta uyarıları (sana Resend üzerinden e-posta gönderilmez) | AB (İrlanda) | [resend.com/legal/privacy-policy](https://resend.com/legal/privacy-policy) |
| **Sentry** (Functional Software, Inc.) | Çökme ve hata raporları (e-posta, kullanıcı adı, fotoğraf veya IP adresi içermez) | AB (Frankfurt, Almanya) | [sentry.io/privacy](https://sentry.io/privacy/) |
| **Apple (APNs ve Apple ile Giriş)** | macOS'a günlük bildirim iletimi; tercih edersen Apple ile giriş | Küresel (Apple altyapısı) | [apple.com/privacy](https://www.apple.com/privacy/) |
| **Google (Google ile Giriş)** | Yalnızca "Google ile devam et" seçeneğini kullandığında kimlik doğrulama | Küresel (Google altyapısı) | [policies.google.com/privacy](https://policies.google.com/privacy) |

Yürürlükteki mevzuat, bağlayıcı yargı/idari karar gereği veya kullanıcıların ya da geliştiricinin güvenliğini ve haklarını korumak amacıyla zorunlu hallerde yetkili makamlara bilgi paylaşımı yapılabilir.

---

## 5. Veri Güvenliği

Hesabını ve fotoğraflarını korumak için makul teknik ve idari tedbirler uygularız:

- Tüm ağ iletişimi aktarım sırasında HTTPS/TLS ile şifrelenir.
- Veritabanında her tabloda satır düzeyi güvenlik (Row-Level Security) uygulanır.
- Gönderi fotoğrafları istemcilerin doğrudan okuyamadığı özel depolama alanında tutulur; her fotoğraf isteğinde arkadaşlık, 24 saatlik süre ve akış kilidi sunucuda yeniden doğrulanır.
- Fotoğraflardaki EXIF/GPS üst verileri yüklenmeden önce Mac'inde temizlenir.
- Oturum bilgileri macOS Anahtar Zinciri'nde saklanır.

İnternet üzerinden hiçbir aktarım veya depolama yöntemi %100 güvenlik garanti edemez. Yetkisiz erişimden şüphelenirsen lütfen derhal `hi@offpose.app` adresinden bize ulaş.

---

## 6. Hesabını ve Verilerini Silme

Hesabını istediğin zaman doğrudan uygulama içinden silebilirsin:

1. **Offpose → Ayarlar** bölümünü aç.
2. **Hesabı sil** butonuna tıkla ve onayla.

Hesabını sildiğinde:
- Hesabın anında kilitlenir; yeni işlem, yükleme veya bildirim engellenir.
- APNs cihaz belirteçlerin silinir.
- Depolamadaki tüm fotoğraf ve profil görsellerin kalıcı olarak kaldırılır.
- Kimlik doğrulama kaydın, profilin, arkadaşlıkların, deneme kayıtların ve paylaşımların kalıcı olarak silinir.

Ayrıca `hi@offpose.app` adresine e-posta göndererek de veri erişim veya silme talebinde bulunabilirsin.

---

## 7. Çocukların Gizliliği ve Yaş Sınırı

Offpose çocuklara yönelik değildir. Offpose'u kullanmak için, nerede yaşarsan yaşa, en az **16 yaşında** olmalısın.

Geçerli yaş sınırının altındaki kişilerden bilerek kişisel veri toplamayız. Bir çocuğun hesap oluşturduğunu fark edersen lütfen `hi@offpose.app` adresine yaz; hesabı ve ilişkili verileri hızla silelim.

---

## 8. Hakların (KVKK ve GDPR)

### Türkiye'deki Kullanıcılar İçin (6698 Sayılı KVKK)

KVKK'nın 10. maddesi kapsamında aydınlatma ve 11. maddesi kapsamındaki hakların:

- **Toplama yöntemi ve hukuki sebepler:** Kişisel verilerin, Offpose macOS uygulaması aracılığıyla elektronik ortamda; KVKK m. 5/2-c (hizmet sözleşmesinin kurulması ve ifası), m. 5/2-f (hesap güvenliği ve kötüye kullanımın önlenmesi için meşru menfaat) ve gerekli hallerde m. 5/1 (açık rıza) hukuki sebeplerine dayanılarak işlenir.
- **KVKK m. 11 hakların:** Kişisel verilerinin işlenip işlenmediğini öğrenme; işlenmişse bilgi talep etme; işlenme amacını ve amaca uygun kullanılıp kullanılmadığını öğrenme; yurt içinde veya yurt dışında aktarıldığı üçüncü kişileri bilme; eksik veya yanlış işlenmişse düzeltilmesini ve bunun üçüncü kişilere bildirilmesini isteme; KVKK m. 7 çerçevesinde silinmesini veya yok edilmesini isteme; münhasıran otomatik sistemlerle analiz sonucu aleyhine bir sonucun ortaya çıkmasına itiraz etme; kanuna aykırı işleme sebebiyle zarara uğrarsan giderilmesini talep etme.
- **Başvuru:** Haklarını kullanmak için `hi@offpose.app` adresine e-posta gönderebilirsin. Başvuruların en kısa sürede ve en geç **30 gün** içinde yanıtlanır.

**Yurt dışına aktarım (KVKK m. 9):** Hizmet sağlayıcılarımız verileri Türkiye dışında işler (Supabase, Brevo ve Resend AB'de; Apple ve Google küresel olarak). Bu aktarımlar, 6698 sayılı Kanun'un 9. maddesinin 4. fıkrası uyarınca sağlayıcılarla yapılan standart sözleşmelere dayanır; standart sözleşmeler kanunun öngördüğü şekilde Kişisel Verileri Koruma Kurumu'na bildirilir.

### Avrupa Birliği / AEA ve Birleşik Krallık Kullanıcıları İçin (GDPR)

AEA veya Birleşik Krallık'ta bulunuyorsan **GDPR** (ve UK GDPR) kapsamında:

- **Veri Sorumlusu:** Ramazan Tutar, Türkiye (`hi@offpose.app`).
- **Hukuki dayanaklar:** Sözleşmenin ifası (Madde 6(1)(b)), meşru menfaat — güvenlik ve kural bütünlüğü (Madde 6(1)(f)) ve isteğe bağlı izinler için açık rıza (Madde 6(1)(a)).
- **Hakların:** Erişim, düzeltme, silme ("unutulma hakkı"), işlemenin kısıtlanması, veri taşınabilirliği, meşru menfaate dayalı işlemeye itiraz, rızayı geri çekme ve yerel veri koruma otoritesine şikayette bulunma hakkı.
- **Uluslararası veri aktarımı:** Ana sunucu ve e-posta altyapısı AB'de (Almanya ve İrlanda) çalışır; APNs ve isteğe bağlı Google/Apple girişleri AEA dışına aktarım içerebilir ve Standart Sözleşme Maddeleri veya ilgili güvencelere tabidir.

**AB temsilcisi (GDPR m. 27):** AB'deki kullanıcıların verilerini yalnızca arızi olarak, özel nitelikli verileri geniş ölçekte işlemeden ve hakları bakımından risk oluşturması beklenmeyecek şekilde işliyoruz; bu nedenle m. 27(2)(a) uyarınca AB temsilcisi atanmamıştır. Bize doğrudan `hi@offpose.app` adresinden ulaşabilirsin.

---

## 9. Politikadaki Değişiklikler

Bu Gizlilik Politikası'nı zaman zaman güncelleyebiliriz. Önemli değişikliklerde "Son Güncelleme" tarihini yeniler ve değişiklik yürürlüğe girmeden önce uygulama içinden veya e-posta yoluyla seni bilgilendiririz.

---

## 10. İletişim

Gizlilikle ilgili her türlü soru veya talebin için doğrudan ulaşabilirsin:

- **Geliştirici / Veri Sorumlusu:** Ramazan Tutar (bireysel geliştirici, Türkiye)
- **E-posta:** `hi@offpose.app`
