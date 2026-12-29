

## Tanım
Winget (Windows Package Manager), Windows 10 ve 11 işletim sistemlerinde program aramayı, kurmayı, güncellemeyi ve kaldırmayı sağlayan resmi paket yöneticisidir. Eskiden her programı tarayıcıdan tek tek indirip kurulum sihirbazıyla uğraşırken, Winget sayesinde tüm bu işlemleri [[CLI-Komut-Satiri]] üzerinden tek bir komutla otomatik hale getirebiliyorum.

## İlgili notlar
- Çalışma mantığı için [[paket-yoneticisi]]
- Komutları çalıştırdığım ekran [[powershell]]
- Arka planda onay istemeden kurulum için [[Sessiz-Kurulum-Silent]]
- Sistemdeki programları topluca güncellemek için [[Winget-Upgrade]]

## Kısa örnek
```powershell
winget install --id Google.Chrome -e --silent
```

Etiketler: #temel #winget
