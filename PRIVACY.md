# TvCube Gizlilik Politikası

**Yürürlük tarihi:** 31 Aralık 2026
**Geçerli olduğu ürün:** TvCube — Windows uygulaması (Microsoft Store sürümü)  
**İletişim:** msdemir@outlook.com

TvCube, Türkiye'deki kanalların resmî canlı yayınlarını tek bir pencerede izlemeye yarayan bir Windows masaüstü uygulamasıdır. Bu politika, TvCube'ün hangi bilgileri işlediğini ve tercihlerinizin nasıl saklandığını açıklar.

## Topladığımız bilgiler

TvCube geliştiricisi olarak sizden ad, e-posta adresi, telefon numarası, hesap bilgisi, kesin konum, kişi listesi, kamera veya mikrofon verisi toplamıyoruz. Uygulamada hesap açma, üyelik, reklam, analitik, kullanım takibi veya çökme raporlama sistemi yoktur. Uygulama, kullanıcı içeriği yüklemenize veya diğer kullanıcılarla iletişim kurmanıza izin vermez.

Sigara, alkol, kumar gibi yaş sınırlı ürünlerin satışını yapmıyor; uygulama içi satın alma, abonelik, hediye kartı veya dijital ödül sunmuyoruz.

## Cihazınızda saklanan bilgiler

Favori kanallarınız, son izlediğiniz kanal, son izlenenler, ses düzeyi ve sessizlik tercihiniz, dil seçiminiz, kalite/tampon ayarlarınız, sistem tepsisi tercihiniz ve telefon kumandası ayarı cihazınızın uygulama veri klasöründe (örneğin `%APPDATA%\TvCube`) yerel JSON dosyalarında saklanır. Kanal listeniz, kanal listesi yedekleri, program rehberi önbelleği ve kurduğunuz program hatırlatıcıları da cihazınızda saklanır. Telefon kumandası için eşleştirme anahtarı yalnızca uygulama açıkken ve kumanda açıkken bellekte tutulur; her açılışta yenilenir. Bu bilgiler geliştiriciye gönderilmez; tarafımızca erişilemez ve satılmaz. Yerel verileri silmek için uygulama veri klasörünüzdeki dosyaları silebilir veya uygulamayı kaldırabilirsiniz. Windows, kaldırma sonrasında bazı uygulama verilerini geride bırakabilir.

## Ağ bağlantıları ve üçüncü taraflar

Canlı yayını oynatmak için TvCube, seçtiğiniz kanalın resmî yayın sunucularına, resmî token servislerine veya resmî YouTube kanalına bağlanır. Bu bağlantılar sırasında ilgili yayıncı veya CDN sağlayıcısı; IP adresiniz, cihaz ve tarayıcı bilgileri, kabaca bölgeniz ve oynatma istekleriniz gibi teknik verileri kendi gizlilik politikalarına göre işleyebilir. Bu üçüncü taraf sitelerin ve hizmetlerin veri uygulamalarından TvCube sorumlu değildir.

Kanal listesinin otomatik güncellenmesi ve lisanslı program rehberi akışı için uygulama, herkese açık `msdemir79/tvcube-releases` GitHub deposundaki `channels.json` ve `epg.json` dosyalarını HTTPS ile alır. Bu isteklerde GitHub; IP adresiniz ve kullanıcı aracısı gibi standart bağlantı verilerini GitHub'ın gizlilik politikası kapsamında işleyebilir. Program rehberi akışı 0.5.2'de boştur; lisanslı veri kaynağı sağlandığında aynı adresten alınır. Bu isteklerde kişisel veri gönderilmez.

Kullanıcı, lisanslı bir program rehberi JSON dosyasını uygulamadaki **Lisanslı dosya içe aktar** düğmesiyle yerel bilgisayardan seçebilir. Bu dosyanın içeriği yalnızca cihazdaki `epg-cache.json` dosyasında saklanır ve geliştiriciye gönderilmez.

Telefonla uzaktan kumanda özelliği varsayılan olarak kapalıdır. Kullanıcı Ayarlar'dan açtığında uygulama, aynı yerel Wi-Fi ağındaki cihazların erişebileceği rastgele portlu bir HTTP sunucusu çalıştırır. Telefon tarayıcısı kumanda sayfasını bu sunucudan alır; komutlar aynı yerel ağda iletilir. Bu özellik bir bulut hizmeti kullanmaz ve tarafımıza veri göndermez. Yerel ağdaki başka cihazlar telefon sayfasına ve komut trafiğine erişebilir; bu nedenle özellik yalnızca güvenilir Wi-Fi ağlarında kullanılmalıdır. Sunucu yalnızca uygulama açıkken ve kullanıcı tarafından etkinleştirildiğinde dinler.

Resmî YouTube kanalları, YouTube'un resmî IFrame oynatıcısı içinde oynatılır. Bu durumda Google ve YouTube; IP adresi, cihaz/tarayıcı bilgileri, çerezler ve oynatma etkileşimleri gibi verileri Google'ın gizlilik politikası kapsamında işleyebilir (https://policies.google.com/privacy).

Arayüzdeki "Resmî siteyi aç" seçeneği, ilgili kanalın resmî web sitesini varsayılan tarayıcınızda açar. Bu harici sitelerin veri uygulamaları o sitelerin gizlilik politikalarına tabidir.

Microsoft Store sürümünde uygulama güncellemelerini Microsoft Store yönetir. Bu sürümde GitHub tabanlı güncelleme denetimi kullanılmaz.

## Verilerin paylaşılması

Geliştirici olarak topladığımız veya sakladığımız kişisel veri bulunmadığından bu verileri satmıyor, kiralamıyor veya pazarlama amacıyla paylaşmıyoruz. Yukarıda açıklanan üçüncü taraf ağ bağlantıları, yalnızca seçtiğiniz yayını oynatmak için yapılır.

## Çocukların gizliliği

TvCube her yaştan kullanıcıya yönelik bir TV oynatıcısıdır; 13 yaşın altındaki çocuklardan bilerek kişisel bilgi toplamıyoruz. Uygulamanın bir hesap sistemi veya kullanıcılar arası iletişim özelliği bulunmaz.

## Güvenlik ve değişiklikler

Yerel tercihleriniz yalnızca cihazınızda tutulur. Bu politikayı, uygulamadaki değişikliklere veya yasal gerekliliklere bağlı olarak güncelleyebiliriz; güncel sürüm bu sayfada yeni yürürlük tarihiyle yayımlanır.

Bu politikayla ilgili sorularınız için: **msdemir@outlook.com**

---

## Privacy Policy (English)

**Effective date:** 31 December 2026
**Product:** TvCube for Windows (Microsoft Store version)  
**Contact:** msdemir@outlook.com

TvCube is a Windows desktop application for watching official live TV streams from Turkish channels in one window. This policy explains what information TvCube processes and how your preferences are stored.

### Information we collect

As the developer of TvCube, we do not collect your name, email address, phone number, account information, precise location, contacts, camera or microphone data. The app has no account registration, membership, advertising, analytics, usage tracking or crash reporting system. It does not allow you to upload user content or communicate with other users.

We do not sell age-restricted products such as tobacco, alcohol or gambling, and we do not offer in-app purchases, subscriptions, gift cards or digital rewards.

### Information stored on your device

Your favorite channels, last watched channel, recently watched channels, volume and mute preferences, language choice, quality and buffer settings, system tray preference and phone remote setting are stored in local JSON files in your application data folder (for example, `%APPDATA%\TvCube`). Your channel list, channel list backups, TV guide cache and programme reminders are also stored on your device. The phone remote pairing key is kept in memory only while the app is running and the remote control is enabled, and it is renewed on each launch. This information is not sent to the developer, is not accessible to us and is not sold. To delete local data, you can remove the files in your application data folder or uninstall the app. Windows may leave some application data behind after uninstalling.

### Network connections and third parties

To play a live stream, TvCube connects to the official broadcast servers, official token services or official YouTube channel of the channel you select. During these connections, the relevant broadcaster or CDN provider may process technical data such as your IP address, device and browser information, approximate region and playback requests under its own privacy policy. TvCube is not responsible for the data practices of these third-party sites and services.

To update the channel list automatically and retrieve the licensed TV guide feed, the app downloads `channels.json` and `epg.json` over HTTPS from the public `msdemir79/tvcube-releases` GitHub repository. GitHub may process standard connection data such as your IP address and user agent under its privacy policy. The TV guide feed is empty in 0.5.2 until a licensed source is supplied; once supplied, it is retrieved from the same address. No personal information is sent with these requests.

You may select a licensed TV guide JSON file from your local computer with the **Import licensed file** button in the app. The file contents are stored only in the device's `epg-cache.json` file and are not sent to the developer.

Phone remote control is disabled by default. When you enable it in Settings, the app starts an HTTP server on a random port that is reachable from devices on the same local Wi-Fi network. A phone browser loads the remote page from that server, and commands are sent over the same local network. This feature does not use a cloud service or send data to us. Other devices on the local network may be able to access the phone page and command traffic, so the feature should only be used on trusted Wi-Fi networks. The server listens only while the app is running and you have enabled the feature.

Official YouTube channels play inside the official YouTube IFrame Player. In that case, Google and YouTube may process data such as your IP address, device and browser information, cookies and playback interactions under the Google Privacy Policy (https://policies.google.com/privacy).

The "Open official site" option in the interface opens the relevant channel's official website in your default browser. The data practices of these external sites are subject to their own privacy policies.

In the Microsoft Store version, updates are managed by Microsoft Store. This version does not use the GitHub-based update check.

### Data sharing

Because we do not collect or store personal data, we do not sell, rent or share such data for marketing purposes. The third-party network connections described above are made only to play the stream you selected.

### Children's privacy

TvCube is a TV player intended for users of all ages; we do not knowingly collect personal information from children under 13. The app has no account system or user-to-user communication features.

### Security and changes

Your local preferences are kept only on your device. We may update this policy to reflect changes to the app or legal requirements; the current version will be published on this page with a new effective date.

For questions about this policy: **msdemir@outlook.com**
