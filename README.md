# Hurra Lingo — Ücretsiz Tanışma Dersi Formu (Tasarım Önerisi)

**Hurra Lingo** için **İnfomedya** tarafından hazırlanmış yeni **ücretsiz tanışma dersi başvuru formu** önerisidir. Proje, yeni form akışının nasıl görüneceğini ve nasıl çalışacağını göstermek için hazırlanmış statik bir web sayfasıdır. Yayını **GitHub Pages** üzerinden yapılır.

> ⚠️ **Önemli:** Bu proje bir **tasarım önerisidir**. Form **gerçek başvuru almaz**. Girilen bilgiler hiçbir sunucuya, e-posta adresine ya da veritabanına gönderilmez. Sayfa yalnızca tasarımı ve kullanıcı akışını göstermek için yapılmıştır.

---

## 📌 Bağlantılar

| Sayfa | Açıklama | Bağlantı |
|---|---|---|
| **Form** | Yeni tanışma dersi formunun çalışan önizlemesi | https://polat.github.io/hurralingo-deneme-formu/ |
| **Sunum notları** | Önerinin gerekçelerini ve ayrıntılarını anlatan sunum sayfası | https://polat.github.io/hurralingo-deneme-formu/notlar.html |

---

## 🎯 Projenin Amacı

Hurra Lingo'nun mevcut tanışma dersi formunu daha anlaşılır, daha kısa ve dönüşüm odaklı bir yapıya taşımak için hazırlanmış bir öneridir. Proje şu sorulara yanıt arar:

- Ziyaretçi formu **daha az adımda ve daha az zahmetle** nasıl doldurabilir?
- Ana sayfada ya da bir dil sayfasında **zaten seçim yapmış** bir ziyaretçiye aynı sorular neden yeniden sorulsun?
- Formun her adımı **reklam ve analitik araçlarında** (Meta, Google Analytics) nasıl ölçülebilir?
- Yeni tasarım, **eski mobil formla** karşılaştırıldığında neyi iyileştiriyor?

---

## ✨ Başlıca Özellikler

- **Adım adım form akışı:** Başvuru tek bir uzun form yerine kısa adımlara bölünmüştür. Mobil ve masaüstü için ayrı adım tasarımları vardır.
- **Maskot ile görsel geri bildirim:** Formun farklı aşamalarında farklı ifadeli maskot çizimleri kullanılır (meraklı, mutlu, sevinçli).
- **URL parametreleriyle akıllı ön doldurma:** Yaş ve dil bilgisi bağlantıyla gelirse ilgili sorular atlanır.
- **Ölçüm (analitik) önizleme modu:** Meta ve Google Analytics'e gönderilecek olaylar ekranın köşesinde gösterilir. Böylece takip kurgusu canlı olarak incelenebilir.
- **Sunum notları sayfası:** Önerinin gerekçeleri, eski ve yeni form karşılaştırması ve adım görselleri `notlar.html` içinde toplanmıştır.
- **Arama motorlarına kapalı:** `robots.txt` ile tüm botlar engellenmiştir. Öneri sayfası Google gibi arama motorlarında görünmez.
- **Kurulum gerektirmez:** Derleme, paket yöneticisi ya da sunucu tarafı kod yoktur. Saf HTML, CSS ve JavaScript ile çalışır.

---

## 🔗 Deneme Bağlantıları (URL Parametreleri)

Form, farklı ziyaretçi senaryolarını canlandırmak için URL parametrelerini destekler:

| Parametre | Örnek | Ne yapar? |
|---|---|---|
| `yas` + `dil` | `?yas=7-12&dil=en` | Ana sayfada yaş ve dil seçerek gelen ziyaretçiyi canlandırır. **Yaş ve dil soruları atlanır.** |
| `dil` | `?dil=de` | Belirli bir dilin sayfasından (ör. Almanca) gelen ziyaretçiyi canlandırır. Dil önceden seçili gelir. |
| `olcum` | `?olcum=1` | Meta ve Google Analytics'e gidecek olayları **ekranın köşesinde** gösterir. Ölçüm kurgusunu test etmek için kullanılır. |

**Örnek kullanımlar:**

- https://polat.github.io/hurralingo-deneme-formu/?yas=7-12&dil=en
- https://polat.github.io/hurralingo-deneme-formu/?dil=de
- https://polat.github.io/hurralingo-deneme-formu/?olcum=1

> 💡 Parametreler birlikte kullanılabilir. Örneğin `?dil=de&olcum=1` ile Almanca sayfasından gelen bir ziyaretçinin akışı, ölçüm olaylarıyla birlikte izlenebilir.

---

## 📁 Dizin ve Dosya Yapısı

```
hurralingo-deneme-formu/
├── index.html               # Yeni tanışma dersi formu (ana sayfa)
├── notlar.html              # Sunum notları: önerinin gerekçeleri ve karşılaştırmalar
├── README.md                # Bu dosya
├── robots.txt               # Tüm arama motoru botlarını engeller
├── .nojekyll                # GitHub Pages'in Jekyll işlemesini kapatır
├── .gitignore               # Git'e dahil edilmeyecek dosyalar
└── img/
    ├── logo.png             # Hurra Lingo logosu
    ├── qr.svg               # Form sayfasına yönlendiren QR kod
    ├── maskot-merakli.svg   # Maskot: meraklı ifade
    ├── maskot-mutlu.svg     # Maskot: mutlu ifade
    ├── maskot-sevinc.svg    # Maskot: sevinçli ifade (ör. başarı ekranı)
    ├── eski-form-mobil.jpg  # Mevcut (eski) formun mobil ekran görüntüsü
    └── adimlar/             # Form adımlarının ekran görüntüleri
        ├── m1.jpg … m5.jpg  # Mobil görünüm: 1–5. adımlar
        └── d1.jpg … d5.jpg  # Masaüstü görünüm: 1–5. adımlar
```

### Dosyaların Görevleri

| Dosya / Klasör | Açıklama |
|---|---|
| `index.html` | Projenin ana dosyası. Adım adım ilerleyen tanışma dersi formunu, URL parametresi desteğini ve ölçüm önizleme modunu içerir. |
| `notlar.html` | Sunum sırasında kullanılan notlar sayfası. Eski formla yeni öneriyi karşılaştırır, adım görselleriyle akışı anlatır. |
| `img/adimlar/` | Form adımlarının mobil (`m`) ve masaüstü (`d`) ekran görüntüleri. Sunum notlarında kullanılır. |
| `img/eski-form-mobil.jpg` | Karşılaştırma için mevcut formun mobil görünümü. |
| `img/maskot-*.svg` | Formun farklı aşamalarında kullanılan maskot çizimleri. |
| `img/qr.svg` | Sunum sırasında katılımcıların formu kendi telefonlarında açabilmesi için QR kod. |
| `robots.txt` | `Disallow: /` kuralıyla sitenin tamamını arama motorlarına kapatır. |
| `.nojekyll` | GitHub Pages'in dosyaları Jekyll ile işlemesini engeller. Dosyalar olduğu gibi yayınlanır. |

---

## 🚀 Kurulum ve Kullanım

Proje tamamen statiktir. Herhangi bir bağımlılık kurmanız ya da derleme yapmanız gerekmez.

### 1. Depoyu klonlayın

```bash
git clone https://github.com/polat/hurralingo-deneme-formu.git
cd hurralingo-deneme-formu
```

### 2. Sayfayı açın

**Seçenek A: Doğrudan tarayıcıda açma**

`index.html` dosyasını tarayıcıya sürükleyip bırakın ya da çift tıklayarak açın.

**Seçenek B: Yerel sunucu ile açma (önerilir)**

URL parametrelerinin ve göreli yolların tutarlı çalışması için basit bir yerel sunucu kullanmanız önerilir:

```bash
# Python 3 ile
python3 -m http.server 8000

# veya Node.js ile
npx serve .
```

Ardından tarayıcıda şu adresleri açın:

- Form: http://localhost:8000/
- Sunum notları: http://localhost:8000/notlar.html
- Parametreli deneme: http://localhost:8000/?yas=7-12&dil=en&olcum=1

### 3. Yayına alma (GitHub Pages)

1. Değişiklikleri `main` dalına gönderin (push).
2. GitHub deposunda **Settings → Pages** bölümüne gidin.
3. Kaynak (Source) olarak `main` dalını ve kök dizini (`/`) seçin.
4. Birkaç dakika içinde sayfa `https://<kullanıcı-adı>.github.io/hurralingo-deneme-formu/` adresinde yayına girer.

> `.nojekyll` dosyası sayesinde GitHub Pages dosyaları Jekyll ile işlemeden doğrudan yayınlar.

---

## 🧪 Test Senaryoları

Öneriyi incelerken şu senaryoları denemeniz önerilir:

1. **Doğrudan gelen ziyaretçi:** Parametresiz ana bağlantıyı açın ve formun tüm adımlarını baştan sona doldurun.
2. **Ana sayfadan seçim yaparak gelen ziyaretçi:** `?yas=7-12&dil=en` ile açın ve yaş ile dil sorularının atlandığını doğrulayın.
3. **Dil sayfasından gelen ziyaretçi:** `?dil=de` ile açın ve dilin önceden seçili geldiğini kontrol edin.
4. **Ölçüm kontrolü:** `?olcum=1` ile açın ve her adımda Meta ve Google Analytics'e hangi olayların gideceğini ekranın köşesinden takip edin.
5. **Mobil ve masaüstü karşılaştırması:** Sayfayı hem telefonda (QR kod ile) hem masaüstünde açarak iki görünümü karşılaştırın.
6. **Eski ve yeni form karşılaştırması:** `notlar.html` sayfasında eski mobil formla yeni adım görsellerini yan yana inceleyin.

---

## 🔒 Gizlilik ve Kısıtlamalar

- Form **hiçbir veriyi göndermez veya saklamaz**. Girilen bilgiler yalnızca tarayıcıda kalır ve sayfa yenilenince kaybolur.
- Ölçüm modu (`?olcum=1`) yalnızca **gönderilecek olayları ekranda gösterir**. Gerçek bir Meta veya Google Analytics hesabına veri iletilmez.
- Sayfa `robots.txt` ile **arama motorlarına kapalıdır** ve yalnızca bağlantıyı bilen kişilerin incelemesi için hazırlanmıştır.

---

## 🏢 Hazırlayan

**İnfomedya**, Hurra Lingo için tasarım önerisi olarak hazırlamıştır.

Öneriyle ilgili geri bildirimlerinizi sunum notları sayfasını inceledikten sonra proje ekibine iletebilirsiniz.
