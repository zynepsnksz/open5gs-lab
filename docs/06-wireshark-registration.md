# Wireshark — Registration Analizi (captures/01-registration.pcapng)

## Katman yığını (encapsulation)
Ethernet > IPv4 (gNB 172.22.0.23 -> AMF 172.22.0.10) > SCTP (port 38412) > NGAP
- NGAP = N2 arayüzü; SCTP port 38412 bunu doğruluyor.
- InitialUEMessage, içinde NAS "Registration request" taşıyor (zarf içinde mektup).

## NAS: Registration request
- Registration type: initial registration
- NAS key set identifier (KSI): 7
- 5GS mobile identity: SUCI
  - Protection scheme: NULL scheme (0)
  - MSIN: 1234567895 -> ACIKTA okunuyor (zafiyet)
  - Bulgu: null scheme'de SUCI, IMSI'yi gizlemiyor; abone kimligi havada gorunur.
- UE security capability: 128-5G-EA1/EA2/EA3 destekli
  - Cekirdek sonra EA2 (NEA2) secti (log: ciphering[2]).
