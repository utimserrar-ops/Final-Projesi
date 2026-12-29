

## Tanım
JSON, verileri hem insanların okuyabileceği hem de bilgisayarların kolayca anlayabileceği şekilde saklayan hafif bir metin dosyası formatıdır. Winget ile bilgisayardaki program listesini dışarı aktardığımızda bilgiler bu dosya türünün içinde düzenli olarak tutulur. Başka bir bilgisayara kurulum yaparken Winget bu dosyayı okuyarak hangi programları yükleyeceğini anlar.

## İlgili notlar
- Bu dosyayı oluşturan işlem [[Export-ve-Import]]
- Kendi oluşturduğum dosya örneği [[Kisisel-Kurulum-Listem]]

## Kısa örnek
```json
{
  "Packages": [
    { "PackageIdentifier": "Google.Chrome" }
  ]
}
```

Etiketler: #temel #veri
