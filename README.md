# TvCube Sürümleri

Bu depo TvCube Windows kurulum dosyalarını, SHA-256 doğrulama değerlerini, otomatik güncelleme için `latest.yml` / blockmap dosyalarını ve uygulamanın kullandığı veri akışlarını içerir. Kaynak kod ayrı, özel `msdemir79/tvcube` deposundadır.

## Son sürüm

- [TvCube 0.5.1 kurulum dosyası](https://github.com/msdemir79/tvcube-releases/releases/download/v0.5.1/TvCube-Kurulum-0.5.1.exe)
- [TvCube 0.5.1 SHA-256 doğrulama dosyası](https://github.com/msdemir79/tvcube-releases/releases/download/v0.5.1/SHA256SUMS.txt)
- [Tüm sürümler](https://github.com/msdemir79/tvcube-releases/releases)

0.5.1, lisanslı yerel EPG JSON dosyası içe aktarmayı ekler. 0.5.0'ın tüm özellikleri ve yeni tvcube logosu korunur. 41 kanalı kapsayan resmî/lisanslı program verisi henüz yayınlanmadı; rehber veri yok durumunu gösterir.

## Veri akışları

- `channels.json`: Uygulamanın güvenli kanal listesi akışı. Uygulama bu dosyayı HTTPS ile alır, tüm alanları doğrular ve yalnızca `catalogVersion` yükseldiğinde uygular. Kullanıcıların kendi düzenlediği veya içe aktardığı listeler korunur.
- `epg.json`: Lisanslı program rehberi akışı için ayrılmış adres. Lisanslı veri bulunmadığı için boştur; lisanslı sağlayıcıdan normalize program verisi sağlandığında buraya yayımlanacaktır. Lisanslı bir dosya uygulamadaki **Program rehberi → Lisanslı dosya içe aktar** düğmesiyle yerelden de yüklenebilir.
- [Gizlilik Politikası](PRIVACY.md)

Kurulum dosyaları dijital imzalı değildir; Windows SmartScreen uyarı gösterebilir. Dosyayı yalnızca güvendiğiniz bu sürüm akışından indirin.