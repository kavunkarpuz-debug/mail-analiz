---
name: mail-analiz
description: Outlook Gelen Kutusu altındaki bir klasörün maillerinden firma iletişim bilgilerini çıkarıp Excel'e yazar; istenirse tedarikçi kategorileri sheet'i ekler. Kullanıcı /mail-analiz <klasör> yazdığında veya bir Outlook klasöründeki firmaların iletişim listesini Excel'e almak istediğinde kullan. Sadece okur, Outlook'ta hiçbir şeyi değiştirmez.
---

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
python "C:\Projeler\Satın Alma uygulamaları\mail_analyzer\outlook_mail_analyzer.py" --folder "<KlasörAdı>" [--categorize] [--output "<dosya_yolu>"] [--max 3000]
```

Script Outlook'u ortak kilit (`outlook_helper.outlook_lock`) içinde okur ve en fazla `--max` mail tarar (varsayılan 3000). Sınıra ulaşılırsa çıktıda uyarı verir; kullanıcıya bildir.

3. Script ciktisini kullaniciya goster ve ozetle.

## OUTLOOK KURALI (istisnasız)
- Outlook'ta yalnızca mail okumak (ekleri kaydetmek dahil) ve Taslaklar'a yeni taslak kaydetmek serbest.
- Gönderme, klasörler arası taşıma, silme, klasör oluşturma, kategori/bayrak/okundu değişikliği yapılmaz.
- Bu skill sadece mail içeriklerini okur ve firma bilgilerini çıkarır.

## Cikti
- Excel dosyasi varsayilan olarak CWD'ye (current working directory) kaydedilir
- Dosya adi: `<KlasörAdı>_Firma_Iletisim.xlsx`
- `--categorize` ile ek "Tedarikci Kategorileri" sheet'i eklenir
