# TvCube Sürümleri

Bu depo TvCube Windows kurulum dosyalarını, SHA-256 doğrulama değerlerini, otomatik güncelleme için `latest.yml` / blockmap dosyalarını ve uygulamanın kullandığı veri akışlarını içerir. Kaynak kod ayrı, özel `msdemir79/tvcube` deposundadır.

## Son sürüm

- [TvCube 0.5.0 kurulum dosyası](https://github.com/msdemir79/tvcube-releases/releases/download/v0.5.0/TvCube-Kurulum-0.5.0.exe)
- [TvCube 0.5.0 SHA-256 doğrulama dosyası](https://github.com/msdemir79/tvcube-releases/releases/download/v0.5.0/SHA256SUMS.txt)
- [Tüm sürümler](https://github.com/msdemir79/tvcube-releases/releases)

0.5.0 yeni tvcube küp logosuyla gelir. Program rehberi altyapısı hazırdır; lisanslı program verisi yayınlanana kadar rehber veri göstermez.

## Veri akışları

- `channels.json`: Uygulamanın güvenli kanal listesi akışı. Uygulama bu dosyayı HTTPS ile alır, tüm alanları doğrular ve yalnızca `catalogVersion` yükseldiğinde uygular. Kullanıcıların kendi düzenlediği veya içe aktardığı listeler korunur.
- `epg.json`: Lisanslı program rehberi akışı için ayrılmış adres. 0.5.0'da lisanslı veri bulunmadığı için boştur; açıkça izin verilen bir kaynaktan normalize program verisi sağlandığında buraya yayımlanacaktır.
- [Gizlilik Politikası](PRIVACY.md)

Kurulum dosyaları dijital imzalı değildir; Windows SmartScreen uyarı gösterebilir. Dosyayı yalnızca güvendiğiniz bu sürüm akışından indirin.