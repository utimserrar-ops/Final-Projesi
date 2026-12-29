Sessiz-Kurulum-Silent
Winget ile otomatik yazılım kurulumu
Tanım
Sessiz kurulum (Silent Install), bir programın yüklenmesi sırasında ekrana "İleri (Next)", "Kabul Et" veya kurulum dizini seçimi gibi pencereler çıkarmadan arka planda otomatik olarak kurulması işlemidir. Özellikle birden fazla programın art arda kurulduğu otomasyon senaryolarında kullanıcı müdahalesini sıfıra indirerek büyük zaman kazandırır.
İlgili notlar

- [[CLI-Komut-Satiri]]
- [[Ornek-Scriptler]]
- [[Kisisel-Kurulum-Listem]]

Kısa örnek
VLC Media Player uygulamasını hiçbir onay penceresi açmadan arka planda sessizce kurmak için `--silent` parametresi eklenir:
powershell

```
winget install VideoLAN.VLC --silent
```

Kodu dikkatli kullanın.

Etiketler: #temel #otomasyon


