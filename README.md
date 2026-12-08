# Makine Nasıl Öğrenir?

Öğretmenler ve öğrenciler için hazırlanmış; makine öğrenmesinin temel mantığını anlatan, etkileşimli mini test içeren ve tarayıcı üzerinde canlı **Teachable Machine** modeli çalıştıran tek sayfalık ders uygulaması.

## Sayfa Bölümleri

1. **Kural mı, örnek mi?** — Geleneksel (kural temelli) programlama ile makine öğrenmesi (örnek temelli) arasındaki farkı atık ayrıştırma örneği üzerinden karşılaştırır.
2. **Dört soru, dört problem türü** — Sınıflandırma (*Hangisi?*), Regresyon (*Kaç?*), Kümeleme (*Kimler benzer?*) ve Boyut azaltma (*Nasıl sadeleşir?*) kavramlarını günlük hayat örnekleriyle açıklar.
3. **Mini Test** — Anında geri bildirim ve puanlama sunan 3 soruluk etkileşimli değerlendirme.
4. **Modelim** — `./model/` klasöründeki Teachable Machine modelini tarayıcıda (TensorFlow.js ile) yükleyerek web kamerası üzerinden anlık tahmin ve olasılık çubukları gösterir.

## Klasör Yapısı

```text
ml-sayfam/
├── index.html            # Ana ders sayfası, stiller ve uygulama betikleri
├── model/
│   ├── metadata.json     # Model meta verileri ve sınıf etiketleri
│   ├── model.json        # TensorFlow.js model mimarisi
│   └── weights.bin       # Eğitilmiş model ağırlıkları
├── .gitignore            # Git tarafından yoksayılacak geçici dosyalar
├── .nojekyll             # GitHub Pages üzerinde Jekyll işlemesini devre dışı bırakır
├── LICENSE               # MIT Lisansı
└── README.md             # Proje dokümantasyonu
```

## Yerel Bilgisayarda Çalıştırma

Tarayıcı güvenlik kuralları nedeniyle `index.html` doğrudan `file://` olarak açıldığında model dosyaları (`fetch`) ve web kamerası çalışmaz. Sayfayı yerel bir HTTP sunucusu üzerinden açın:

```bash
python -m http.server 8000
```

Ardından tarayıcıda `http://localhost:8000` adresini açın (alternatif olarak VS Code **Live Server** eklentisini kullanabilirsiniz).

## GitHub Pages ile Yayınlama

Bu proje tamamen statik dosyalardan oluştuğu için **GitHub Pages** üzerinde doğrudan HTTPS ile yayınlanabilir (kamera erişimi için HTTPS gereklidir):

1. Dosyaları GitHub'da yeni bir depoya (ör. `ml-sayfam`) yükleyin.
2. Depo sayfasında **Settings → Pages** bölümüne gidin.
3. **Build and deployment** altında **Source** olarak **Deploy from a branch** seçin.
4. Dalı `main` ve klasörü `/ (root)` olarak belirleyip **Save** düğmesine tıklayın.
5. Kısa süre içinde `https://<kullanici-adiniz>.github.io/<depo-adiniz>/` adresinden yayına alınacaktır.

## Kendi Modelinizi veya Sınıf Etiketlerini Güncelleme

- Teachable Machine (**Image** veya **Pose** projesi) üzerinden **Tensorflow.js → Download my model** seçeneğiyle dışa aktardığınız `model.json`, `metadata.json` ve `weights.bin` dosyalarını `model/` klasörüne kopyalayın.
- `model/metadata.json` içindeki `"labels"` dizisi arayüzdeki sınıf adlarını belirler. Örneğin mevcut modelde 5 sınıf (`["Class 1", "Class 2", "Class 3", "Class 4", "Class 5"]`) yer almaktadır; bu isimleri modelinizin öğrettiği gerçek sınıf adlarıyla (ör. `["1", "2", "3", "4", "5"]`) eşleşecek şekilde güncelleyebilirsiniz.

## Lisans

Bu proje [MIT Lisansı](LICENSE) altında sunulmaktadır.
