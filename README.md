# MAT v3.0 — Multi-Agent Talk (Zero-Trust & Firewall Studio)

> Dağıtık çoklu ajan iletişimi için **Ed25519 kimlik doğrulamalı**, **Default-Deny politika motorlu** ve **SHA-256 hash-zincirli denetim günlüklerine** sahip çapraz platform Zero-Trust güvenlik stüdyosu.

🔒 **Kaynak Kod:** Kapalı kaynak (Private repository). Bu depo yalnızca proje vitrini ve sürüm notları içindir.

---

## Öne Çıkan Özellikler

- **Zero-Trust Kimlik & Politika Motoru:** Her düğüm ilk açılışta kendi Ed25519 anahtar çiftini üretir; varsayılan `Default-Deny` politikası ile yalnızca açıkça yetkilendirilmiş eylemlere izin verilir.
- **Kurcalanamaz Denetim Günlüğü (Tamper-Evident Audit Log):** Tüm kararlar SHA-256 hash zinciriyle `audit-log.jsonl` dosyasına kaydedilir.
- **Bağımsız Politika CLI (`mat-policy`):** Linux ve Windows üzerinde politika doğrulama, simülasyon ve güvenlik denetimi.
- **Çapraz Platform Masaüstü Stüdyosu:** Go + Wails ile hafif native arayüz; Ubuntu/Debian (`.deb`), dağıtım bağımsız Linux kurucu (`.run`) ve Windows dağıtım paketleri + `SHA256SUMS.txt` doğrulaması.

## Teknoloji Yığını

- **Çekirdek & Güvenlik:** Go, Ed25519, SHA-256 Hash Chain, YAML Politika Motoru
- **Masaüstü Arayüz:** Wails + Modern Web UI
- **Paketleme:** Linux `.deb` / `.run` + Windows çapraz derleme + SHA-256 bütünlük doğrulaması
