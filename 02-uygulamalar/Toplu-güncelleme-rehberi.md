# 
## Tanım
Bilgisayarımda kurulu olan programların güncel kalması güvenlik ve performans açısından çok önemli ama hepsini tek tek açıp güncellemek ciddi zaman alıyor. Bu rehberde [[Winget]] aracını kullanarak sistemdeki tüm yazılımları tek bir komutla nasıl tarayıp güncelleyebileceğimi anlatıyorum. Yeni bir güncelleme çıktığında ekstra indirme sitesi aramadan her şeyi saniyeler içinde son sürüme yükseltebiliyorum.

## İlgili notlar
- Güncelleme işlemini yapan ana aracım [[Winget]]
- Tekil güncelleme komutunun detayları için [[Winget-Upgrade]]
- Komutları çalıştırdığım terminal ekranı [[PowerShell]]

## Kısa örnek
Önce güncellenebilecek programları görmek, ardından hepsini tek seferde güncellemek için şu iki komutu sırayla kullanıyorum:
```powershell
winget upgrade
winget upgrade --all
```

Etiketler: #uygulama #otomasyon
