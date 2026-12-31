# TvCube Sürümleri

Bu depo TvCube Windows kurulum dosyalarını, SHA-256 doğrulama değerlerini, otomatik güncelleme için `latest.yml` / blockmap dosyalarını ve uygulamanın kullandığı veri akışlarını içerir. Kaynak kod ayrı, özel `msdemir79/tvcube` deposundadır.

## Son sürüm

- [TvCube 0.5.2 kurulum dosyası](https://github.com/msdemir79/tvcube-releases/releases/download/v0.5.2/TvCube-Kurulum-0.5.2.exe)
- [TvCube 0.5.2 SHA-256 doğrulama dosyası](https://github.com/msdemir79/tvcube-releases/releases/download/v0.5.2/SHA256SUMS.txt)
- [Tüm sürümler](https://github.com/msdemir79/tvcube-releases/releases)

0.5.2, Microsoft Store için İngilizce listeleme hazırlığını tamamlar: İngilizce mağaza metinleri, tam İngilizce gizlilik politikası ve yeni ekran görüntüleri eklendi. Store AppX paketi artık **tr-TR** ve **en-US** dil kaynaklarıyla gelir; uygulama ilk açılışta Windows görünen diline göre Türkçe veya İngilizce açılır. Kullanıcının Ayarlar'dan seçtiği dil korunur. 0.5.1'in tüm özellikleri (lisanslı yerel EPG JSON dosyası içe aktarma dahil) korunuyor. 41 kanalı kapsayan resmî/lisanslı program verisi henüz yayınlanmadı; rehber veri yok durumunu gösterir.

## Veri akışları

- `channels.json`: Uygulamanın güvenli kanal listesi akışı. Uygulama bu dosyayı HTTPS ile alır, tüm alanları doğrular ve yalnızca `catalogVersion` yükseldiğinde uygular. Kullanıcıların kendi düzenlediği veya içe aktardığı listeler korunur.
- `epg.json`: Lisanslı program rehberi akışı için ayrılmış adres. Lisanslı veri bulunmadığı için boştur; lisanslı sağlayıcıdan normalize program verisi sağlandığında buraya yayımlanacaktır. Lisanslı bir dosya uygulamadaki **Program rehberi → Lisanslı dosya içe aktar** düğmesiyle yerelden de yüklenebilir.
- [Gizlilik Politikası](PRIVACY.md)

Kurulum dosyaları dijital imzalı değildir; Windows SmartScreen uyarı gösterebilir. Dosyayı yalnızca güvendiğiniz bu sürüm akışından indirin.