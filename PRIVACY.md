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

Kanal listesinin otomatik güncellenmesi ve lisanslı program rehberi akışı için uygulama, herkese açık `msdemir79/tvcube-releases` GitHub deposundaki `channels.json` ve `epg.json` dosyalarını HTTPS ile alır. Bu isteklerde GitHub; IP adresiniz ve kullanıcı aracısı gibi standart bağlantı verilerini GitHub'ın gizlilik politikası kapsamında işleyebilir. Program rehberi akışı 0.5.1'de boştur; lisanslı veri kaynağı sağlandığında aynı adresten alınır. Bu isteklerde kişisel veri gönderilmez.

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

## Privacy Policy (English summary)

**Effective date:** 31 December 2026
**Product:** TvCube for Windows (Microsoft Store version)  
**Contact:** msdemir@outlook.com

TvCube is a Windows desktop application that plays official live TV streams. We do not collect your name, email address, phone number, precise location, contacts, camera or microphone data, and we do not provide accounts, analytics, advertising or crash reporting. Your favorites, last channel, recently watched channels, volume and mute preferences, language, quality/buffer settings, tray preference, phone remote setting, channel list backups, TV guide cache and reminders are stored only on your device in the application data folder and are not sent to the developer. The phone remote pairing key is kept in memory only while the remote is enabled and is renewed whenever it is enabled.

To play a live stream, TvCube connects to the selected broadcaster's official HLS servers, official token services or official YouTube channel. Those providers may process technical data such as your IP address, device/browser information (user agent), approximate region and playback requests under their own privacy policies. For channels using the official YouTube IFrame Player, Google/YouTube may process data including IP address, device/browser information, cookies and playback interactions under the Google Privacy Policy (https://policies.google.com/privacy). The "Open official site" button opens the relevant broadcaster website in your default browser; that site's privacy policy applies.

For automatic channel list updates and the licensed TV guide feed, the app downloads `channels.json` and `epg.json` over HTTPS from the public `msdemir79/tvcube-releases` GitHub repository. GitHub may process standard connection data such as your IP address and user agent under its privacy policy. No personal information is sent with those requests. The TV guide feed is empty in 0.5.1 until a licensed source is supplied.

The user may select a licensed TV guide JSON file from the local computer using the "Import licensed file" action. Its content is stored only in the device's `epg-cache.json` file and is not sent to the developer.

Phone remote control is disabled by default. When enabled from Settings, the app starts a random-port HTTP server that is reachable from devices on the same local Wi-Fi network. A phone browser loads the remote page from that server and sends commands over the same local network. The feature does not use a cloud service or send data to the developer. Other devices on the local network may be able to reach the phone page and command traffic, so the feature should only be used on a trusted Wi-Fi network. The server listens only while the app is running and the user has enabled the feature.

The Microsoft Store version receives updates through Microsoft Store and does not use the GitHub-based update check. It still retrieves the channel and TV guide data feeds described above. We do not sell or rent personal information. The app has no account system or user-to-user communication features and does not knowingly collect personal information from children under 13. Questions about this policy may be sent to msdemir@outlook.com.
