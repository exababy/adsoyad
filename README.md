# adsoyad

Türkçe ad ve soyad listeleri. Kod içermez; yalnızca düz metin veri dosyalarıdır.

## Dosyalar

| Dosya | İçerik |
| --- | --- |
| `isim.txt` | Her satırda bir ad; iki adlılar aynı satırda boşlukla yazılır. 2446 satır, 1143 farklı ad |
| `soyisim.txt` | Her satırda bir soyad. 2446 satır, 1604 farklı soyad |
| `a.txt` | Boş dosya |

## Biçim

- Kodlama UTF-8 (BOM yok), satır sonları CRLF (`\r\n`), son satırın sonunda satır sonu yok.
- Tüm değerler BÜYÜK HARF yazılmıştır (Türkçe karakterler dahil: `İ`, `Ş`, `Ğ`, `Ü`, `Ö`, `Ç`).
- Listeler tekilleştirilmemiştir; sık kullanılan adlar ve soyadlar birden çok kez geçer.
- Birkaç satırın başında ya da sonunda fazladan boşluk vardır; kullanmadan önce kırpın.

## Örnek kullanım

```bash
# Tekil adlar (CRLF ve kenar boşlukları temizlenmiş)
tr -d '\r' < isim.txt | sed 's/^ *//; s/ *$//' | sort -u

# Rastgele bir soyad
tr -d '\r' < soyisim.txt | shuf -n 1
```
