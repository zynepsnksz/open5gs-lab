# NEA2 ile NAS şifrelemesi

Kayıt: captures/02-nas-ciphering-nea2.pcapng
Ayar değişikliği: configs/amf-nea2.diff

| Mesaj | Security header type | İçerik |
|---|---|---|
| Security Mode Command (AMF → UE) | 3: imzalı | Okunuyor, mesaj türü 0x5d |
| UE'nin cevabı (paket 677) | 4: imzalı + şifreli | Okunmuyor |

Filtre: nas_5gs.security_header_type == 4
## Security Mode Command neden şifresiz?
Mesaj şifreli gelse telefon çözümleyemezdi ama mesaj imzalı geldiğinde yolda
birisi değiştirilirse telefon bunu farkeder.
