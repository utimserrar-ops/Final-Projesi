# 

## Tanım
Birden fazla programı tek bir dosya çalıştırarak sırayla kurmak için hazırladığım otomasyon betiğidir. Hazırladığım bu kodu `.ps1` uzantısıyla kaydedip [[PowerShell]] üzerinden çalıştırdığımda hiçbir tuşa basmama gerek kalmadan tüm kurulumlar arka planda tamamlanır.

## İlgili notlar
- Kurulacak programların listesi [[Kisisel-Kurulum-Listem]]
- Onay istemeden kurulum parametresi [[Sessiz-Kurulum-Silent]]
- Kod yazarken karşılaştığım hatalar [[Hata-Cozumleri]]

## Kısa örnek
```powershell
\$uygulamalar = @("Google.Chrome", "7zip.7zip", "Obsidian.Obsidian")

foreach (app in uygulamalar) {
    winget install --id \$app -e --silent --accept-package-agreements
}
```

Etiketler: #uygulama #otomasyon
