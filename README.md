# Open5GS 5G Core Laboratuvarı

## Ne kurduk?
Açık kaynaklı Open5GS'i kurduk. Amacım kendi 5G mobil ağımı kurup denemek. Radyo tarafı (baz istasyonu ve telefon) gerçek değil, UERANSIM ile simüle edilecek.

Kurulumda hazır Docker projesi olarak [herlesupreeth/docker_open5gs](https://github.com/herlesupreeth/docker_open5gs) kullanıldı.

## Servisler ne yapıyor?

AMF:Baz istasyonlarından gelecek NGAP bağlantılarını 172.22.0.10 adresinin 38412 portunda bekler. Bu bağlantı SCTP üzerinden taşınır ve N2 (AMF ile radyo erişim ağı NG-RAN arasındaki kontrol düzlemi) arayüzüdür. 38412, NGAP için ayrılmış standart porttur.

SMF: Basitçe internet oturumunun sorumlusudur. Oturumu kurar, değiştirir ve kapatır. Cihaza IP adresi verir ve trafiği taşıyacak UPF'i seçer.

UPF Kullanıcının verisini taşır: mesaj, web sayfası, fotoğraf, video. Paketler N3 (kullanıcı düzlemi) arayüzünden baz istasyonundan gelir, UPF bunları internete gönderir.

## NRF'te neden 9 kayıt var?
13 container çalışıyor ama 4'ü listede yok: 13 - 4 = 9

- NRF:rehberin kendisi
- MongoDB ve WebUI: 5G servisi değil, veritabanı ve yönetim sayfası
- UPF: NRF'e kaydolmuyor, SMF onunla doğrudan N4 üzerinden konuşuyor
