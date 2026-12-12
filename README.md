# Görev Listesi Uygulaması

Ders:Programlamaya Giriş  
Hazırlayan: Ahsen Nisanur Aydın - B244400372

## Projenin Amacı

Python ile geliştirilmiş basit bir görev listesi uygulamasıdır. Kullanıcı görev ekleyebilir, tamamlandı olarak işaretleyebilir, görev adını düzenleyebilir ve görev silebilir. Görevler bir JSON dosyasında saklandığı için program kapatılıp açılsa bile kaybolmaz.

Projenin iki sürümü vardır:

- **Konsol sürümü** (`gorev_listesi.py`): Terminalde menü ile çalışır.
- **Arayüz sürümü** (`gorev_listesi_gui.py`): Renkli butonlu pencere arayüzü sunar (tkinter).

## Özellikler

- Görev ekleme (boş görev eklenemez)
- Görevleri listeleme
- Bir veya birden fazla görevi aynı anda tamamlandı olarak işaretleme
- Görev adını düzenleme
- Görev silme (arayüz sürümünde birden fazla görev aynı anda silinebilir)
- Görevlerin `gorevler.json` dosyasına otomatik kaydedilmesi
- Hatalı girişlere karşı kontrol (harf girme, olmayan numara girme vb.)

## Nasıl Çalıştırılır?

Bilgisayarda Python 3 kurulu olmalıdır. Ek bir kütüphane kurmaya gerek yoktur, sadece Python ile gelen hazır modüller kullanılmıştır.

1. Bu depoyu indir (**Code > Download ZIP**) ve klasöre çıkar.
2. Klasörde bir terminal aç ve istediğin sürümü çalıştır:

```
python gorev_listesi.py
```

veya arayüz sürümü için:

```
python gorev_listesi_gui.py
```

Alternatif olarak dosyaları IDLE veya VS Code ile açıp çalıştırabilirsin.

## Dosya Yapısı

| Dosya | Açıklama |
|---|---|
| `gorev_listesi.py` | Konsol (terminal) sürümü |
| `gorev_listesi_gui.py` | Pencere arayüzlü sürüm |
| `gorevler.json` | Görevlerin saklandığı dosya (program ilk çalışınca oluşur) |
| `README.md` | Proje açıklaması |

## Program Nasıl Çalışıyor?

- Her görev bir **sözlük** olarak tutulur: `{"baslik": "Süt al", "tamamlandi": False}`
- Tüm görevler bir **liste** içinde saklanır.
- Her değişiklikten sonra (ekleme, düzenleme, tamamlama, silme) liste `json` modülü ile `gorevler.json` dosyasına yazılır.
- Program açılırken bu dosya okunur ve görevler geri yüklenir.
- Kod **fonksiyonlara** bölünmüştür (`gorev_ekle`, `gorev_sil`, `gorevleri_kaydet` vb.).

Kullanılan temel konular: listeler, sözlükler, fonksiyonlar, döngüler (`while`, `for`), koşullar (`if/elif/else`), dosya okuma/yazma, kullanıcı girişi kontrolü ve tkinter ile arayüz.

## Yapay Zeka Kullanımı

Bu projeyi geliştirirken yapay zeka aracı olarak **Claude** (Anthropic) kullandım.

Süreç şöyle ilerledi:

1. **Fikir aşaması:** Yapay zekadan basit proje önerileri istedim ve görev listesi uygulamasını seçtim.
2. **Adım adım geliştirme:** Önce menü, görev ekleme ve listeleme ile başladık. Sonra sırayla tamamlandı işaretleme, silme, dosyaya kaydetme, çoklu tamamlama ve görev adı düzenleme özelliklerini ekledik.
3. **Kodu anlama:** Her adımda yapay zekadan yazılan kodun satır satır açıklamasını istedim ve anlamadığım yerleri sordum.
4. **Test:** Kodu kendim çalıştırdım, bilerek hatalı girişler yaparak denedim.
5. **Arayüz:** Konsol sürümü çalıştıktan sonra, daha görsel olması için yapay zekadan tkinter ile renkli butonlu bir arayüz sürümü istedim.
6. **GitHub ve README:** Depoyu oluşturma ve bu README dosyasını hazırlama konusunda da yapay zekadan destek aldım.

Yapay zekanın ürettiği kodu çalıştırıp test ettim ve temel çalışma mantığını (liste/sözlük yapısı, dosyaya kaydetme, fonksiyonların görevleri) anlayacak şekilde ilerledim.
