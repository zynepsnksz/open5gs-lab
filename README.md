cat > README.md << 'EOF'
# Open5GS 5G Core Laboratuvarı

## Ne kurduk?
Açık kaynaklı Open5GS'i kurduk. Amacım kendi 5G mobil ağımı kurup denemek. Radyo tarafı (baz istasyonu ve telefon) gerçek değil, UERANSIM ile simüle ediliyor.

Kurulumda hazır Docker projesi olarak [herlesupreeth/docker_open5gs](https://github.com/herlesupreeth/docker_open5gs) kullanıldı.

## Servisler ne yapıyor?

AMF: Baz istasyonlarından gelecek NGAP bağlantılarını 172.22.0.10 adresinin 38412 portunda bekler. Bu bağlantı SCTP üzerinden taşınır ve N2 (AMF ile radyo erişim ağı NG-RAN arasındaki kontrol düzlemi) arayüzüdür. 38412, NGAP için ayrılmış standart porttur.

SMF: Basitçe internet oturumunun sorumlusudur. Oturumu kurar, değiştirir ve kapatır. Cihaza IP adresi verir ve trafiği taşıyacak UPF'i seçer.

UPF: Kullanıcının verisini taşır: mesaj, web sayfası, fotoğraf, video. Paketler N3 (kullanıcı düzlemi) arayüzünden baz istasyonundan gelir, UPF bunları internete gönderir.

## NRF'te neden 9 kayıt var?
15 container çalışıyor ama 6'sı listede yok: 15 - 6 = 9

- NRF: rehberin kendisi
- MongoDB ve WebUI: 5G servisi değil, veritabanı ve yönetim sayfası
- UPF: NRF'e kaydolmuyor, SMF onunla doğrudan N4 üzerinden konuşuyor
- Grafana ve Metrics: 5G servisi değil, izleme araçları

## Neler denedim?
- Bağlantı: UE kaydoldu, PDU oturumu kuruldu, internete ping attı (logs/05, logs/06)
- Sahte SIM: yanlış anahtarlı UE'nin kaydı reddedildi (logs/07, logs/08)
- Aynı IMSI ile DoS: saldırgan giremedi ama gerçek abonenin bağlantısı koptu, ping kaybı %0'dan %100'e çıktı (logs/09)
- NAS şifrelemesi: NEA2 açılınca mesaj içeriği okunamaz oldu (docs/07)

## Sırada ne var?
- GTP-U analizi
- DoS saldırısına karşı önlem denemesi
EOF
