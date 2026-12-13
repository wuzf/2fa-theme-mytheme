# 2FA topluluk temaları

**[Temaları çevrimiçi dene](https://2fa-themes.pages.dev/)**

Bu herkese açık depoda [2FA](https://github.com/wuzf/2fa) topluluğunun temaları yer alır. Tema geliştiricileri eksiksiz tema paketlerini bir çekme isteği (PR) ile gönderir. Proje ekibi isteği inceleyip birleştirdikten sonra kullanıcılar temayı topluluk kataloğunu destekleyen 2FA sürümlerinde doğrudan seçebilir.

<!-- README_LANGUAGE_NAV_START -->

[English](../../README.md) · [简体中文](../zh-CN/README.md) · [繁體中文](../zh-TW/README.md) · [日本語](../ja/README.md) · [한국어](../ko/README.md) ·
[Deutsch](../de/README.md) · [Français](../fr/README.md) · [Español](../es/README.md) · [Português (Brasil)](../pt-BR/README.md) · [Italiano](../it/README.md) ·
[Русский](../ru/README.md) · **[Türkçe](README.md)** · [Bahasa Indonesia](../id/README.md) · [Tiếng Việt](../vi/README.md) · [ไทย](../th/README.md)

<!-- README_LANGUAGE_NAV_END -->

Tema paketleri bu depoda saklanır. Geliştiriciler isterlerse kaynak olarak kendi depolarının adresini ekleyebilir. Geliştirici kendi deposunu silse, yeniden adlandırsa, gizli hâle getirse veya bakımını bıraksa bile kabul edilen temalar burada kalır. Kullanıcıların önceden yüklediği temalar da bundan etkilenmez.

## Tema kullanımı

2FA içinde **Ayarlar → Görünüm ve temalar → Temalar → Topluluk temaları** yolunu izleyin. Bir tema seçin, önizlemesini inceleyin ve uygulayın. Tema desteği 2FA 2.0.0 ile sunulmuştur. Daha eski bir sürüm kullanıyorsanız önce güncelleyin. Kataloğa geçici olarak erişilemiyorsa `themes/<manifest.id>/2fa-theme.zip` dosyasını indirip **Görünüm ve temalar** bölümünden içe aktarın.

Kişisel temalarınızı katalogda yayımlamadan bir dosyadan veya kendi deponuzun adresinden içe aktarabilirsiniz.

Kendi temanızı oluşturmak için [wuzf/2fa-theme-template](https://github.com/wuzf/2fa-theme-template) şablonuyla başlayın. Biçimler ve arayüzler için ana projenin Çince [Özel temalar](https://github.com/wuzf/2fa/blob/main/docs/THEMES.md) ve [Tüm ön yüzü kapsayan temalar ve SDK](https://github.com/wuzf/2fa/blob/main/docs/THEME_APP_SDK.md) belgelerine bakın.

## Tema gönderme ve güncelleme

Tüm adımlar için [katkı kılavuzuna](../../CONTRIBUTING.md) (Çince) bakın. Her temanın dizininde yalnızca güncel sürümün dosyalarını tutun.

```text
themes/<manifest.id>/
├── 2fa-theme.zip   Kuruluma hazır eksiksiz tema paketi
├── theme.json      Lisans kimliği ve isteğe bağlı olarak geliştiricinin depo adresi
└── LICENSE         Özgün lisansın tam metni
```

Güncelleme için aynı dizindeki ZIP dosyasını değiştirin ve `catalog.json` dosyasını yeniden oluşturun. Sürüm numarasıyla adlandırılmış dizinler, eski ZIP dosyaları, alt modüller veya Git LFS işaretçileri eklemeyin. Ekip değişiklikleri Git geçmişinden inceler. Uygulamadaki katalogda yalnızca güncel sürüm görünür.

`catalog.json` içindeki ad, geliştirici, açıklama, sürüm, paket kimliği, boyut ve SHA-256 özeti doğrudan ZIP dosyasından elde edilir. Uygulama paketleri bu depodan indirir. Üst verilerde belirtilen geliştirici deposuna erişmez ve geliştiricinin derleme betiklerini sunucuda çalıştırmaz.

## Depo denetimleri

Aşağıdaki komutları Node.js 22 veya daha yeni bir sürümle çalıştırın.

```sh
npm ci --ignore-scripts
npm run catalog
npm run check
npm test
```

CI, `pull_request_target` aracılığıyla hedef dalın iş akışını çalıştırır. Doğrulayıcı ve bağımlılıkları PR’ın temel aldığı hedef dal kaydından alınır. Gönderilen dal yalnızca veri olarak okunur. Doğrulayıcı her dosyayı güvenilir temel dizin ağacıyla karşılaştırır. Standart bir tema PR’ında yalnızca `themes/**` ve `catalog.json` değiştirilebilir. İş akışları, doğrulayıcı, testler, bağımlılık listeleri, belgeler veya diğer dosyalar eklenir, değiştirilir ya da silinirse denetim başarısız olur. Gönderideki bağlantılar ve `node_modules` dizinleri de reddedilir. Gönderilen dalın `.gitignore` dosyası denetimin kapsamını etkilemez.

Doğrulayıcı ayrıca dosya biçimlerini, kaynak listelerini, özet değerlerini, dizin adıyla tema kimliğinin eşleşmesini, lisansları ve katalog tutarlılığını denetler. İş akışının yalnızca `contents: read` izni vardır. Gizli değerleri okumaz, gönderilen daldaki JavaScript kodunu veya kurulum betiklerini çalıştırmaz, geliştiricinin deposundaki bağımlılıkları kurmaz ve PR’ları otomatik olarak birleştirmez. Proje ekibi temanın işlevlerini, görünümünü, üçüncü taraf içeriklerin kullanım haklarını ve çalışma sırasındaki davranışını inceler.

Bu depodaki araçların kodu [MIT](../../LICENSE) lisansına tabidir. Her tema için kendi dizininde ve paketinde bulunan lisans geçerlidir. Üçüncü taraf yazı tipleri, görseller ve diğer içerikler özgün lisanslarını korur.
