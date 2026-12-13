# Görev Listesi Uygulaması

Ders: Programlamaya Giriş  
Hazırlayan: Ahsen Nisanur Aydın - B244400372

## Projenin Amacı

Python ile geliştirilmiş, pencere arayüzlü (tkinter) basit bir görev listesi uygulamasıdır. Kullanıcı görev ekleyebilir, tamamlandı olarak işaretleyebilir, görev adını düzenleyebilir ve görev silebilir. Görevler bir JSON dosyasında saklandığı için program kapatılıp açılsa bile kaybolmaz.

Uygulamanın tamamı tek bir dosyadadır: `gorev_listesi.py`. Renkli butonlu bir pencere açar.

## Özellikler

- Görev ekleme: "+ Ekle" butonu veya Enter tuşu (boş görev eklenemez)
- Görevleri listeleme: tamamlananlar ✔ işaretiyle ve gri, yapılacaklar ○ işaretiyle gösterilir
- Kaç görevin tamamlandığını gösteren sayaç (ör. "2 / 5 görev tamamlandı")
- Bir veya birden fazla görevi aynı anda tamamlandı olarak işaretleme
- Görev adını düzenleme
- Bir veya birden fazla görevi aynı anda silme (silmeden önce onay sorulur)
- Görevlerin `gorevler.json` dosyasına otomatik kaydedilmesi
- Hatalı kullanıma karşı kontrol: boş görev adı, görev seçmeden Tamamla/Sil'e basma, Düzenle için birden fazla görev seçme

Birden fazla görev seçmek için **Ctrl** (tek tek) veya **Shift** (aralık) tuşuna basılı tutarak tıklayın.

## Nasıl Çalıştırılır?

Bilgisayarda Python 3 kurulu olmalıdır. Ek bir kütüphane kurmaya gerek yoktur, sadece Python ile gelen hazır modüller (`json`, `os`, `tkinter`) kullanılmıştır.

1. Bu depoyu indir (**Code > Download ZIP**) ve klasöre çıkar.
2. Klasörde bir terminal aç ve programı çalıştır:

```
python gorev_listesi.py
```

Alternatif olarak dosyayı IDLE veya VS Code ile açıp çalıştırabilirsin.

## Dosya Yapısı

| Dosya | Açıklama |
|---|---|
| `gorev_listesi.py` | Uygulamanın kodu (tkinter pencere arayüzü) |
| `gorevler.json` | Görevlerin saklandığı dosya (ilk görev eklendiğinde, programın çalıştırıldığı klasörde oluşur) |
| `README.md` | Proje açıklaması |

## Program Nasıl Çalışıyor?

- Her görev bir **sözlük** olarak tutulur: `{"baslik": "Süt al", "tamamlandi": False}`
- Tüm görevler bir **liste** içinde saklanır.
- Her değişiklikten sonra (ekleme, düzenleme, tamamlama, silme) liste `json` modülü ile `gorevler.json` dosyasına yazılır ve ekrandaki liste yenilenir.
- Program açılırken bu dosya okunur ve görevler geri yüklenir.
- Kod **fonksiyonlara** bölünmüştür (`gorev_ekle`, `gorev_tamamla`, `gorev_duzenle`, `gorev_sil`, `gorevleri_kaydet`, `gorevleri_yukle`, `listeyi_yenile`). Her buton kendi fonksiyonunu çağırır.

Kullanılan temel konular: listeler, sözlükler, fonksiyonlar, `for` döngüsü, koşullar (`if/else`), dosya okuma/yazma, kullanıcı girişi kontrolü ve tkinter ile pencere arayüzü.

## Yapay Zeka Kullanımı

Bu projeyi geliştirirken yapay zeka aracı olarak **Claude** (Anthropic) kullandım.

Süreç şöyle ilerledi:

1. **Fikir aşaması:** Yapay zekadan basit proje önerileri istedim ve görev listesi uygulamasını seçtim.
2. **Adım adım geliştirme:** Önce görev ekleme ve listeleme ile başladık. Sonra sırayla tamamlandı işaretleme, silme, dosyaya kaydetme, çoklu tamamlama ve görev adı düzenleme özelliklerini ekledik.
3. **Kodu anlama:** Her adımda yapay zekadan yazılan kodun satır satır açıklamasını istedim ve anlamadığım yerleri sordum.
4. **Test:** Kodu kendim çalıştırdım, bilerek hatalı kullanımlar yaparak (boş görev, seçim yapmadan butona basma vb.) denedim.
5. **Arayüz:** Daha görsel olması için yapay zekadan tkinter ile renkli butonlu bir pencere arayüzü istedim ve uygulamanın son hâli bu arayüz oldu.
6. **GitHub ve README:** Depoyu oluşturma ve bu README dosyasını hazırlama konusunda da yapay zekadan destek aldım.

Yapay zekanın ürettiği kodu çalıştırıp test ettim ve temel çalışma mantığını (liste/sözlük yapısı, dosyaya kaydetme, fonksiyonların görevleri) anlayacak şekilde ilerledim.
