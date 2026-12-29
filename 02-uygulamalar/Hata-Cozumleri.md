

## 1. Lisans Sözleşmesi Onayı Nedeniyle Kurulumun Durması
- **Sorun:** Toplu kurulum scripti çalışırken bazı programlarda kurulum duruyor ve benden "Y/N" (Evet/Hayır) onayı bekliyordu.
- **Nedeni:** [[Sessiz-Kurulum-Silent]] parametresi tek başına kullanıldığında paket veya kaynak lisans anlaşmalarını otomatik onaylamıyor.
- **Çözüm:** Komutun sonuna `--accept-package-agreements --accept-source-agreements` parametrelerini ekledim ve süreç tamamen otomatik hale geldi.

## 2. Paket Bulunamadı (No package found) Hatası
- **Sorun:** Programın sadece adını yazarak kurulum yapmaya çalıştığımda birden fazla eşleşme çıktığı için kurulum başlamadı.
- **Nedeni:** İsim bazlı aramada benzer adlı paketlerin çakışması.
- **Çözüm:** Önce [[Winget-Search-ve-ID]] ile programın tam kimlik bilgisini buldum ve `-e` (exact) parametresiyle kesin eşleşme sağladım.

Etiketler: #uygulama #hata-cozumu
