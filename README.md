# MEB Okul Bilgileri Çekme Scripti

MEB okul listeleme sayfasından (il, ilçe, okul adı, bilgi linki ve harita linki) veri toplayıp JSON olarak kaydeden Selenium tabanlı Python scripti. Headless Chrome örneklerini çoklu thread ile paralel çalıştırır.

## Özellikler

- MEB okul listeleme tablolarında otomatik sayfalama
- Çoklu headless Chrome iş parçacığı (`MAX_WORKERS`)
- Periyodik kısmi kayıt (`okullar_partial.json`) ve tam çıktı (`okullar.json`)
- Başarısız sayfa isteklerinin kuyruğa alınarak yeniden denenmesi

## Gereksinimler

- Python 3.6+
- Google Chrome
- Kurulu Chrome sürümüyle uyumlu ChromeDriver (script dizininde veya `PATH` içinde)

## Kurulum

```bash
git clone https://github.com/duhanguler/mebokulbot.git
cd mebokulbot
pip install selenium
```

## Kullanım

```bash
python app.py
```

`app.py` başındaki temel ayarlar:

- `BASE_URL`: Hedef sayfa adresi (varsayılan: `https://www.meb.gov.tr/baglantilar/okullar/index.php`)
- `MAX_WORKERS`: Eşzamanlı headless Chrome sayısı (varsayılan: `3`)
- `SAVE_INTERVAL`: `okullar_partial.json` kayıt aralığı, saniye cinsinden (varsayılan: `30`)

## Çıktı Formatı

Script çalışırken ara verileri `okullar_partial.json`, tamamlandığında tüm listeyi `okullar.json` dosyasına yazar:

```json
[
  {
    "il": "İL ADI",
    "ilce": "İLÇE ADI",
    "okul_adi": "OKUL ADI",
    "bilgi_link": "https://...",
    "harita_link": "https://..."
  }
]
```

## Notlar

- Seçiciler MEB web sayfasının mevcut HTML yapısına bağlıdır; sayfa yapısındaki değişiklikler scriptin güncellenmesini gerektirebilir.
- Hedef sunucuya aşırı yük bindirmemek için `MAX_WORKERS` değerini düşük tutun.

## Lisans

[GNU GPL v3](LICENSE)
