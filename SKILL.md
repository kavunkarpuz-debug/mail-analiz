# /mail-analiz Skill

Outlook Gelen Kutusu altindaki belirtilen klasorden firma iletisim bilgilerini cikarip Excel'e yazar.

## Kullanim
```
/mail-analiz <KlasörAdı>
/mail-analiz <KlasörAdı> --categorize
/mail-analiz <KlasörAdı> --output dosya.xlsx
```

## Ornekler
```
/mail-analiz Serkan-Safa
/mail-analiz "Yurtdışı Talep" --categorize
/mail-analiz Serkan-Safa --output rapor.xlsx --categorize
```

## Talimatlar

Kullanici bu skill'i calistirdiginda asagidaki adimlari takip et:

1. `$ARGUMENTS` degerini parse et:
   - Ilk kelime/tirnak icindeki ifade = klasor adi (zorunlu)
   - `--categorize` flag'i varsa ekle
   - `--output` degeri varsa ekle

2. Asagidaki komutu calistir:
```
python "C:\Users\tugrademirors\OneDrive\Masaüstü\Satın Alma\mail_analyzer\outlook_mail_analyzer.py" --folder "<KlasörAdı>" [--categorize] [--output "<dosya_yolu>"]
```

3. Script ciktisini kullaniciya goster ve ozetle.

## OUTLOOK GUVENLIK KURALLARI
- Bu script SADECE OKUMA yapar
- Outlook'ta HICBIR degisiklik yapilmaz (mail silme, tasima, guncelleme YASAK)
- Sadece mail iceriklerini okur ve firma bilgilerini cikarir

## Cikti
- Excel dosyasi varsayilan olarak CWD'ye (current working directory) kaydedilir
- Dosya adi: `<KlasörAdı>_Firma_Iletisim.xlsx`
- `--categorize` ile ek "Tedarikci Kategorileri" sheet'i eklenir
