<html>
<body>
<!--StartFragment--><html><head></head><body><h1><span>Serula Nesting Pro — Wiki</span></h1><p><strong><span>Web tabanlı DXF nesting ve üretim hazırlık sistemi</span></strong></p><p><span>Serula Nesting Pro; ayakkabı, suni deri, tekstil, lazer kesim ve CNC üretim süreçlerinde parçaları rulo veya plaka malzemeler üzerine verimli biçimde yerleştirmek için geliştirilmiş bir uygulamadır.</span></p><ul><li><p><strong><span>Canlı uygulama:</span></strong><span> </span><a href="https://serula.site/"><span>https://serula.site/</span></a></p></li><li><p><strong><span>GitHub deposu:</span></strong><span> </span><a href="https://github.com/M93hasan/nesting"><span>https://github.com/M93hasan/nesting</span></a></p></li><li><p><strong><span>Yönetim paneli:</span></strong><span> </span><a href="https://serula.site/admin"><span>https://serula.site/admin</span></a></p></li><li><p><strong><span>Lisans:</span></strong><span> MIT — ayrıntılar için depodaki </span><code><span>LICENSE</span></code><span> dosyasına bakın.</span></p></li></ul><div><hr></div><h2><span>1. Projenin Amacı</span></h2><p><span>Serula'nın amacı, üretim parçalarını gerçek geometrilerini ve ölçülerini koruyarak malzeme üzerine yerleştirmek ve üretime uygun DXF çıktısı oluşturmaktır.</span></p><p><span>Sistem; parçaların dış konturlarını, iç boşluklarını, dönüş izinlerini, malzeme sınırlarını ve parça aralıklarını dikkate alır.</span></p><p><span>Serula yalnızca görsel bir yerleşim aracı değildir. Üretimde kullanılacak geometrinin ve ölçülerin korunmasını hedefler.</span></p><h2><span>2. Temel Özellikler</span></h2><ul><li><p><span>DXF, SVG ve PLT/HP-GL dosyalarını içe aktarma.</span></p></li><li><p><span>Parça seçme, çoğaltma, silme ve adet değiştirme.</span></p></li><li><p><span>Rulo ve plaka malzeme modları.</span></p></li><li><p><span>Otomatik nesting ve yerleşim görüntüleme.</span></p></li><li><p><span>Parça dönüş kurallarını belirleme.</span></p></li><li><p><span>Malzeme genişliği, plaka uzunluğu ve parça aralığı ayarları.</span></p></li><li><p><span>Birden fazla plaka için yerleşim koordinasyonunu yönetme.</span></p></li><li><p><span>Üretim geometrisini DXF olarak dışa aktarma.</span></p></li><li><p><span>Tarayıcıda proje kurtarma ve hesapla ilişkili bulut kayıtları.</span></p></li><li><p><span>DXF dışa aktarma geçmişi.</span></p></li><li><p><span>Açık ve koyu görünüm.</span></p></li><li><p><span>Milimetre ve inç görüntüleme.</span></p></li><li><p><span>Kullanıcı hesabı, lisans ve yönetim özellikleri.</span></p></li></ul><p><span>Mevcut özelliklerin kapsamı uygulamanın güncel sürümüne göre doğrulanmalıdır.</span></p><h2><span>3. Kurulum ve İlk Kullanım</span></h2><p><span>Serula'nın canlı sürümünü kullanmak için:</span></p><ol start="1"><li><p><a href="https://serula.site/"><span>https://serula.site/</span></a><span> adresini açın.</span></p></li><li><p><span>Gerekiyorsa hesabınıza giriş yapın.</span></p></li><li><p><span>DXF, SVG veya desteklenen bir çizim dosyasını içe aktarın.</span></p></li><li><p><span>Parça adetlerini ve yerleşim seçeneklerini kontrol edin.</span></p></li><li><p><span>Rulo veya plaka modunu seçin.</span></p></li><li><p><span>Malzeme ölçülerini ve parça aralığını belirleyin.</span></p></li><li><p><span>Nesting işlemini başlatın.</span></p></li><li><p><span>Yerleşimi ve geometri doğrulamasını kontrol edin.</span></p></li><li><p><span>Sonucu DXF olarak dışa aktarın.</span></p></li></ol><p><span>Üretimde kullanmadan önce çıktıyı kullandığınız CAD veya kesim yazılımında kontrol edin.</span></p><h2><span>4. DXF İçe Aktarma</span></h2><p><span>Serula, desteklenen DXF geometrilerini içe aktararak üretim parçalarını oluşturur.</span></p><p><span>README'de belirtilen başlıca DXF varlıkları:</span></p><ul><li><p><span>LINE</span></p></li><li><p><span>ARC</span></p></li><li><p><span>CIRCLE</span></p></li><li><p><span>ELLIPSE</span></p></li><li><p><span>LWPOLYLINE</span></p></li><li><p><span>POLYLINE</span></p></li><li><p><span>SPLINE</span></p></li><li><p><span>INSERT</span></p></li></ul><p><span>Ek olarak katman seçimi, iç boşlukların korunması ve geçersiz konturların raporlanması gibi davranışlar belgelenmiştir.</span></p><p><strong><span>Önemli:</span></strong><span> Dosyada açık veya geçersiz konturlar varsa üretime geçmeden önce bunları kontrol edin. Her DXF dosyasının sorunsuz içe aktarılacağı varsayılmamalıdır.</span></p><h2><span>5. Rulo Modu</span></h2><p><span>Rulo modunda malzeme genişliği sabittir; kullanılan uzunluk yerleşim sonucuna göre değişir.</span></p><p><span>Örnek:</span></p><ul><li><p><span>Malzeme genişliği: 1400 mm</span></p></li><li><p><span>Kullanılan uzunluk: Nesting sonucuna bağlıdır.</span></p></li></ul><p><span>Rulo modu, sabit uzunluklu plakalardan farklı bir üretim akışı kullanır.</span></p><h2><span>6. Plaka Modu</span></h2><p><span>Plaka modunda hem genişlik hem uzunluk sabittir.</span></p><p><span>Örnek:</span></p><ul><li><p><span>Genişlik: 1400 mm</span></p></li><li><p><span>Uzunluk: 2000 mm</span></p></li></ul><p><span>Parçalar bir plakaya sığmadığında kalan parçalar sonraki plakalara yerleştirilebilir.</span></p><p><span>Serula'nın README belgesine göre çoklu plaka koordinasyonu Sparrow/Jagua yerleşim motoruyla yürütülür. Plakaların DXF çıktısında yan yana aktarılması sırasında plakalar arasında 50 mm boşluk kullanılır.</span></p><p><span>Çoklu plaka DXF çıktısının üretim öncesinde kontrol edilmesi önerilir.</span></p><h2><span>7. Rotasyon ve Başlangıç Yönü</span></h2><p><span>Belgelenen dönüş seçenekleri:</span></p><ul><li><p><span>0°</span></p></li><li><p><span>0° / 180°</span></p></li><li><p><span>Her yöne</span></p></li></ul><p><span>Başlangıç yönü seçenekleri:</span></p><ul><li><p><span>Sağ alt</span></p></li><li><p><span>Sağ üst</span></p></li></ul><p><span>Üretim sırasında parçaların yönü ve ölçüsü seçilen kurallarla uyumlu olmalıdır.</span></p><h2><span>8. DXF Dışa Aktarma</span></h2><p><span>Serula'nın amacı yerleşimi üretime uygun DXF biçiminde sunmaktır.</span></p><p><span>Çoklu plaka çıktısında:</span></p><ul><li><p><span>Tek DXF dosyası oluşturulabilir.</span></p></li><li><p><span>Plakalar yatay olarak ayrılabilir.</span></p></li><li><p><span>Plakalar arasında 50 mm boşluk bulunur.</span></p></li><li><p><span>Parçaların gerçek geometrisinin ve ölçeğinin korunması hedeflenir.</span></p></li><li><p><span>Gereksiz plaka çerçeveleri veya ek dikdörtgenler eklenmemesi proje ilkesidir.</span></p></li></ul><p><span>DXF dosyasını CorelDRAW veya kullandığınız üretim yazılımında açarak ölçüleri ve geometrileri doğrulayın.</span></p><h2><span>9. Bulut Kayıt ve Geçmiş</span></h2><p><span>README'ye göre giriş yapan kullanıcıların proje durumları buluta kaydedilebilir.</span></p><p><span>Belgelenen kayıt türleri:</span></p><ol start="1"><li><p><strong><span>Serula Nesting En Temiz Hali:</span></strong><span> Güncel proje durumunu saklayan otomatik kayıt.</span></p></li><li><p><strong><span>DXF export geçmişi:</span></strong><span> Önceki dışa aktarma işlemlerine ait kayıtlar.</span></p></li></ol><p><span>Kayıtların kullanıcı hesabına bağlı olması ve farklı kullanıcıların birbirlerinin kayıtlarına erişememesi amaçlanır.</span></p><p><span>README'de DXF dışa aktarma geçmişi için 32 günlük saklama süresi belirtilmiştir. Güncel otomatik proje kaydı bu temizleme işleminden ayrı tutulur.</span></p><h2><span>10. Kullanıcı ve Yönetim Paneli</span></h2><p><span>Yönetim altyapısında belgelenen özellikler şunlardır:</span></p><ul><li><p><span>E-posta ve parola ile giriş.</span></p></li><li><p><span>Google ile giriş.</span></p></li><li><p><span>Kullanıcı hesaplarının yönetimi.</span></p></li><li><p><span>Lisans başlangıç ve bitiş tarihlerinin yönetimi.</span></p></li><li><p><span>Kullanıcıya özel varsayılanlar ve kota ayarları.</span></p></li><li><p><span>Şifre sıfırlama.</span></p></li><li><p><span>Destek mesajlaşması.</span></p></li><li><p><span>Sistem ve denetim kayıtları.</span></p></li><li><p><span>Kullanıcı hesabının silinmesi.</span></p></li></ul><p><span>Yönetim paneli: </span><a href="https://serula.site/admin"><span>https://serula.site/admin</span></a></p><p><span>Lisans, kota ve erişim davranışları canlı sistemde test edilmeden güvenlik garantisi olarak değerlendirilmemelidir.</span></p><h2><span>11. Teknik Mimari</span></h2><p><span>README'de belirtilen teknoloji yığını:</span></p>
Katman | Teknoloji
-- | --
Kullanıcı arayüzü | React 19, TypeScript, Vite
Nesting motoru | Sparrow
Geometri altyapısı | Jagua
WebAssembly | Rust
Arka plan hesaplamaları | Web Workers
Sunucu | Cloudflare Workers
Veritabanı | Cloudflare D1
Testler | Vitest, Playwright

<p><span>Sparrow kaynak projesi: </span><a href="https://github.com/JeroenGar/sparrow"><span>https://github.com/JeroenGar/sparrow</span></a></p><p><span>Serula, nesting hesaplamalarını tarayıcıda çalıştırmayı ve sunucu tarafında hesap, yönetim ve veri işlemlerini yürütmeyi hedefler.</span></p><h2><span>12. Proje Dosya Yapısı</span></h2><p><span>README'de açıklanan ana dizinler:</span></p><pre><code><span>nesting/
├── README.md
├── LICENSE
└── web/
    ├── public/
    ├── scripts/
    ├── src/
    │   ├── components/
    │   ├── export/
    │   ├── geometry/
    │   ├── import/
    │   ├── storage/
    │   ├── workers/
    │   ├── App.tsx
    │   └── Admin.tsx
    ├── wasm/
    ├── worker/
    ├── tests/
    ├── package.json
    └── wrangler.jsonc</span></code></pre><p><span>Dosyaların kesin içeriği için GitHub deposundaki güncel kaynak kodunu inceleyin.</span></p><h2><span>13. Geliştirme Ortamının Kurulması</span></h2><p><span>Gereksinimler:</span></p><ul><li><p><span>Node.js</span></p></li><li><p><span>npm</span></p></li><li><p><span>Rust araç zinciri (WebAssembly yeniden derlenecekse)</span></p></li><li><p><span>wasm-pack (WebAssembly yeniden derlenecekse)</span></p></li></ul><p><span>Depoyu klonlayın:</span></p><pre><code><span>git clone https://github.com/M93hasan/nesting.git
cd nesting/web
npm ci
npm run dev</span></code></pre><p><span>Üretim derlemesi:</span></p><pre><code><span>npm run build</span></code></pre><p><span>Testler:</span></p><pre><code><span>npm test
npm run test:e2e</span></code></pre><p><span>Komutların çalışması, kullanılan Node.js sürümüne, bağımlılıklara ve proje yapılandırmasına bağlıdır.</span></p><h2><span>14. Yayınlama ve Sürümleme</span></h2><p><span>README'de üretim dalı </span><code><span>main</span></code><span> olarak belirtilmiştir. Sürüm kaynağı </span><code><span>web/package.json</span></code><span> dosyasıdır.</span></p><p><span>Önerilen yayın kontrol listesi:</span></p><ol start="1"><li><p><span>Değişiklikleri inceleyin.</span></p></li><li><p><span>Testleri çalıştırın.</span></p></li><li><p><span>Üretim derlemesini doğrulayın.</span></p></li><li><p><span>Sürüm numarasını ve kilit dosyalarını kontrol edin.</span></p></li><li><p><span>GitHub Actions sonuçlarını inceleyin.</span></p></li><li><p><span>Dağıtım tamamlandıktan sonra canlı siteyi test edin.</span></p></li></ol><p><span>Başarılı bir GitHub commit'i tek başına canlı dağıtımın başarılı olduğu anlamına gelmez.</span></p><h2><span>15. Sorun Giderme</span></h2><p><strong><span>DXF içe aktarılamıyor</span></strong></p><ul><li><p><span>Dosyanın geçerli bir DXF olduğundan emin olun.</span></p></li><li><p><span>Açık konturları ve geçersiz geometrileri kontrol edin.</span></p></li><li><p><span>Dosyayı kullandığınız CAD yazılımında açarak doğrulayın.</span></p></li></ul><p><strong><span>Parçalar plakaya sığmıyor</span></strong></p><ul><li><p><span>Malzeme genişliği ve uzunluğunu kontrol edin.</span></p></li><li><p><span>Parça adetlerini ve dönüş kurallarını inceleyin.</span></p></li><li><p><span>Parça aralığının gereğinden fazla olmadığından emin olun.</span></p></li><li><p><span>Çoklu plaka kullanımını değerlendirin.</span></p></li></ul><p><strong><span>DXF ölçüleri beklenenden farklı</span></strong></p><ul><li><p><span>Kaynak dosyanın birimlerini kontrol edin.</span></p></li><li><p><span>Dışa aktarılan dosyayı CAD yazılımında ölçün.</span></p></li><li><p><span>Ölçek ve koordinatların korunup korunmadığını doğrulayın.</span></p></li></ul><p><strong><span>Canlı site güncellenmiyor</span></strong></p><ul><li><p><span>GitHub Actions sonuçlarını kontrol edin.</span></p></li><li><p><span>Doğru dalın dağıtıldığını doğrulayın.</span></p></li><li><p><span>Dağıtım günlüklerini inceleyin.</span></p></li><li><p><span>Tarayıcı önbelleğini temizleyerek tekrar deneyin.</span></p></li></ul><h2><span>16. Geliştirme İlkeleri</span></h2><p><span>Serula geliştirilirken şu ilkeler korunmalıdır:</span></p><ul><li><p><span>Gerçek üretim ölçüleri değiştirilmemelidir.</span></p></li><li><p><span>İç boşluklar ve gerçek konturlar korunmalıdır.</span></p></li><li><p><span>Rulo ve plaka davranışları birbirine karıştırılmamalıdır.</span></p></li><li><p><span>Geçersiz geometri kullanıcıdan gizlenmemelidir.</span></p></li><li><p><span>DXF çıktısı doğrulanmış yerleşimi temsil etmelidir.</span></p></li><li><p><span>Değişiklikler test edilmeden üretime alınmamalıdır.</span></p></li><li><p><span>Sürümleme ve yayın kontrolleri yapılmalıdır.</span></p></li></ul><h2><span>17. Lisans ve Üçüncü Taraf Bileşenler</span></h2><p><span>Depoda MIT lisansı belirtilmiştir. Üçüncü taraf bileşenler ve lisans bildirimleri için şu dosyaları inceleyin:</span></p><ul><li><p><code><span>LICENSE</span></code></p></li><li><p><code><span>web/public/THIRD_PARTY_NOTICES.txt</span></code></p></li><li><p><span>İlgili </span><code><span>Cargo.toml</span></code><span> ve kilit dosyaları</span></p></li></ul><p><span>Üçüncü taraf bağımlılıkların lisansları kendi koşullarına tabi olabilir.</span></p><h2><span>18. İletişim</span></h2><ul><li><p><strong><span>Geliştirici:</span></strong><span> Muhammet Hasanoğlu</span></p></li><li><p><strong><span>E-posta:</span></strong><span> </span><a href="mailto:m93hasan@gmail.com"><span>m93hasan@gmail.com</span></a></p></li><li><p><strong><span>GitHub:</span></strong><span> </span><a href="https://github.com/M93hasan"><span>https://github.com/M93hasan</span></a></p></li><li><p><strong><span>Uygulama:</span></strong><span> </span><a href="https://serula.site/"><span>https://serula.site/</span></a></p></li></ul><div><hr></div><p><strong><span>Serula Nesting Pro — DXF Nesting, Rulo ve Plaka Yerleşimi, Üretime Hazır Çıktı.</span></strong></p></body></html><!--EndFragment-->
</body>
</html># Serula Nesting Pro — Wiki

**Web tabanlı DXF nesting ve üretim hazırlık sistemi**

Serula Nesting Pro; ayakkabı, suni deri, tekstil, lazer kesim ve CNC üretim süreçlerinde parçaları rulo veya plaka malzemeler üzerine verimli biçimde yerleştirmek için geliştirilmiş bir uygulamadır.

- **Canlı uygulama:** https://serula.site/
- **GitHub deposu:** https://github.com/M93hasan/nesting
- **Yönetim paneli:** https://serula.site/admin
- **Lisans:** MIT — ayrıntılar için depodaki `LICENSE` dosyasına bakın.

---

## 1. Projenin Amacı

Serula'nın amacı, üretim parçalarını gerçek geometrilerini ve ölçülerini koruyarak malzeme üzerine yerleştirmek ve üretime uygun DXF çıktısı oluşturmaktır.

Sistem; parçaların dış konturlarını, iç boşluklarını, dönüş izinlerini, malzeme sınırlarını ve parça aralıklarını dikkate alır.

Serula yalnızca görsel bir yerleşim aracı değildir. Üretimde kullanılacak geometrinin ve ölçülerin korunmasını hedefler.

## 2. Temel Özellikler

- DXF, SVG ve PLT/HP-GL dosyalarını içe aktarma.
- Parça seçme, çoğaltma, silme ve adet değiştirme.
- Rulo ve plaka malzeme modları.
- Otomatik nesting ve yerleşim görüntüleme.
- Parça dönüş kurallarını belirleme.
- Malzeme genişliği, plaka uzunluğu ve parça aralığı ayarları.
- Birden fazla plaka için yerleşim koordinasyonunu yönetme.
- Üretim geometrisini DXF olarak dışa aktarma.
- Tarayıcıda proje kurtarma ve hesapla ilişkili bulut kayıtları.
- DXF dışa aktarma geçmişi.
- Açık ve koyu görünüm.
- Milimetre ve inç görüntüleme.
- Kullanıcı hesabı, lisans ve yönetim özellikleri.

Mevcut özelliklerin kapsamı uygulamanın güncel sürümüne göre doğrulanmalıdır.

## 3. Kurulum ve İlk Kullanım

Serula'nın canlı sürümünü kullanmak için:

1. https://serula.site/ adresini açın.
2. Gerekiyorsa hesabınıza giriş yapın.
3. DXF, SVG veya desteklenen bir çizim dosyasını içe aktarın.
4. Parça adetlerini ve yerleşim seçeneklerini kontrol edin.
5. Rulo veya plaka modunu seçin.
6. Malzeme ölçülerini ve parça aralığını belirleyin.
7. Nesting işlemini başlatın.
8. Yerleşimi ve geometri doğrulamasını kontrol edin.
9. Sonucu DXF olarak dışa aktarın.

Üretimde kullanmadan önce çıktıyı kullandığınız CAD veya kesim yazılımında kontrol edin.

## 4. DXF İçe Aktarma

Serula, desteklenen DXF geometrilerini içe aktararak üretim parçalarını oluşturur.

README'de belirtilen başlıca DXF varlıkları:

- LINE
- ARC
- CIRCLE
- ELLIPSE
- LWPOLYLINE
- POLYLINE
- SPLINE
- INSERT

Ek olarak katman seçimi, iç boşlukların korunması ve geçersiz konturların raporlanması gibi davranışlar belgelenmiştir.

**Önemli:** Dosyada açık veya geçersiz konturlar varsa üretime geçmeden önce bunları kontrol edin. Her DXF dosyasının sorunsuz içe aktarılacağı varsayılmamalıdır.

## 5. Rulo Modu

Rulo modunda malzeme genişliği sabittir; kullanılan uzunluk yerleşim sonucuna göre değişir.

Örnek:

- Malzeme genişliği: 1400 mm
- Kullanılan uzunluk: Nesting sonucuna bağlıdır.

Rulo modu, sabit uzunluklu plakalardan farklı bir üretim akışı kullanır.

## 6. Plaka Modu

Plaka modunda hem genişlik hem uzunluk sabittir.

Örnek:

- Genişlik: 1400 mm
- Uzunluk: 2000 mm

Parçalar bir plakaya sığmadığında kalan parçalar sonraki plakalara yerleştirilebilir.

Serula'nın README belgesine göre çoklu plaka koordinasyonu Sparrow/Jagua yerleşim motoruyla yürütülür. Plakaların DXF çıktısında yan yana aktarılması sırasında plakalar arasında 50 mm boşluk kullanılır.

Çoklu plaka DXF çıktısının üretim öncesinde kontrol edilmesi önerilir.

## 7. Rotasyon ve Başlangıç Yönü

Belgelenen dönüş seçenekleri:

- 0°
- 0° / 180°
- Her yöne

Başlangıç yönü seçenekleri:

- Sağ alt
- Sağ üst

Üretim sırasında parçaların yönü ve ölçüsü seçilen kurallarla uyumlu olmalıdır.

## 8. DXF Dışa Aktarma

Serula'nın amacı yerleşimi üretime uygun DXF biçiminde sunmaktır.

Çoklu plaka çıktısında:

- Tek DXF dosyası oluşturulabilir.
- Plakalar yatay olarak ayrılabilir.
- Plakalar arasında 50 mm boşluk bulunur.
- Parçaların gerçek geometrisinin ve ölçeğinin korunması hedeflenir.
- Gereksiz plaka çerçeveleri veya ek dikdörtgenler eklenmemesi proje ilkesidir.

DXF dosyasını CorelDRAW veya kullandığınız üretim yazılımında açarak ölçüleri ve geometrileri doğrulayın.

## 9. Bulut Kayıt ve Geçmiş

README'ye göre giriş yapan kullanıcıların proje durumları buluta kaydedilebilir.

Belgelenen kayıt türleri:

1. **Serula Nesting En Temiz Hali:** Güncel proje durumunu saklayan otomatik kayıt.
2. **DXF export geçmişi:** Önceki dışa aktarma işlemlerine ait kayıtlar.

Kayıtların kullanıcı hesabına bağlı olması ve farklı kullanıcıların birbirlerinin kayıtlarına erişememesi amaçlanır.

README'de DXF dışa aktarma geçmişi için 32 günlük saklama süresi belirtilmiştir. Güncel otomatik proje kaydı bu temizleme işleminden ayrı tutulur.

## 10. Kullanıcı ve Yönetim Paneli

Yönetim altyapısında belgelenen özellikler şunlardır:

- E-posta ve parola ile giriş.
- Google ile giriş.
- Kullanıcı hesaplarının yönetimi.
- Lisans başlangıç ve bitiş tarihlerinin yönetimi.
- Kullanıcıya özel varsayılanlar ve kota ayarları.
- Şifre sıfırlama.
- Destek mesajlaşması.
- Sistem ve denetim kayıtları.
- Kullanıcı hesabının silinmesi.

Yönetim paneli: https://serula.site/admin

Lisans, kota ve erişim davranışları canlı sistemde test edilmeden güvenlik garantisi olarak değerlendirilmemelidir.

## 11. Teknik Mimari

README'de belirtilen teknoloji yığını:

| Katman | Teknoloji |
|---|---|
| Kullanıcı arayüzü | React 19, TypeScript, Vite |
| Nesting motoru | Sparrow |
| Geometri altyapısı | Jagua |
| WebAssembly | Rust |
| Arka plan hesaplamaları | Web Workers |
| Sunucu | Cloudflare Workers |
| Veritabanı | Cloudflare D1 |
| Testler | Vitest, Playwright |

Sparrow kaynak projesi: https://github.com/JeroenGar/sparrow

Serula, nesting hesaplamalarını tarayıcıda çalıştırmayı ve sunucu tarafında hesap, yönetim ve veri işlemlerini yürütmeyi hedefler.

## 12. Proje Dosya Yapısı

README'de açıklanan ana dizinler:

```text
nesting/
├── README.md
├── LICENSE
└── web/
    ├── public/
    ├── scripts/
    ├── src/
    │   ├── components/
    │   ├── export/
    │   ├── geometry/
    │   ├── import/
    │   ├── storage/
    │   ├── workers/
    │   ├── App.tsx
    │   └── Admin.tsx
    ├── wasm/
    ├── worker/
    ├── tests/
    ├── package.json
    └── wrangler.jsonc
```

Dosyaların kesin içeriği için GitHub deposundaki güncel kaynak kodunu inceleyin.

## 13. Geliştirme Ortamının Kurulması

Gereksinimler:

- Node.js
- npm
- Rust araç zinciri (WebAssembly yeniden derlenecekse)
- wasm-pack (WebAssembly yeniden derlenecekse)

Depoyu klonlayın:

```bash
git clone https://github.com/M93hasan/nesting.git
cd nesting/web
npm ci
npm run dev
```

Üretim derlemesi:

```bash
npm run build
```

Testler:

```bash
npm test
npm run test:e2e
```

Komutların çalışması, kullanılan Node.js sürümüne, bağımlılıklara ve proje yapılandırmasına bağlıdır.

## 14. Yayınlama ve Sürümleme

README'de üretim dalı `main` olarak belirtilmiştir. Sürüm kaynağı `web/package.json` dosyasıdır.

Önerilen yayın kontrol listesi:

1. Değişiklikleri inceleyin.
2. Testleri çalıştırın.
3. Üretim derlemesini doğrulayın.
4. Sürüm numarasını ve kilit dosyalarını kontrol edin.
5. GitHub Actions sonuçlarını inceleyin.
6. Dağıtım tamamlandıktan sonra canlı siteyi test edin.

Başarılı bir GitHub commit'i tek başına canlı dağıtımın başarılı olduğu anlamına gelmez.

## 15. Sorun Giderme

**DXF içe aktarılamıyor**

- Dosyanın geçerli bir DXF olduğundan emin olun.
- Açık konturları ve geçersiz geometrileri kontrol edin.
- Dosyayı kullandığınız CAD yazılımında açarak doğrulayın.

**Parçalar plakaya sığmıyor**

- Malzeme genişliği ve uzunluğunu kontrol edin.
- Parça adetlerini ve dönüş kurallarını inceleyin.
- Parça aralığının gereğinden fazla olmadığından emin olun.
- Çoklu plaka kullanımını değerlendirin.

**DXF ölçüleri beklenenden farklı**

- Kaynak dosyanın birimlerini kontrol edin.
- Dışa aktarılan dosyayı CAD yazılımında ölçün.
- Ölçek ve koordinatların korunup korunmadığını doğrulayın.

**Canlı site güncellenmiyor**

- GitHub Actions sonuçlarını kontrol edin.
- Doğru dalın dağıtıldığını doğrulayın.
- Dağıtım günlüklerini inceleyin.
- Tarayıcı önbelleğini temizleyerek tekrar deneyin.

## 16. Geliştirme İlkeleri

Serula geliştirilirken şu ilkeler korunmalıdır:

- Gerçek üretim ölçüleri değiştirilmemelidir.
- İç boşluklar ve gerçek konturlar korunmalıdır.
- Rulo ve plaka davranışları birbirine karıştırılmamalıdır.
- Geçersiz geometri kullanıcıdan gizlenmemelidir.
- DXF çıktısı doğrulanmış yerleşimi temsil etmelidir.
- Değişiklikler test edilmeden üretime alınmamalıdır.
- Sürümleme ve yayın kontrolleri yapılmalıdır.

## 17. Lisans ve Üçüncü Taraf Bileşenler

Depoda MIT lisansı belirtilmiştir. Üçüncü taraf bileşenler ve lisans bildirimleri için şu dosyaları inceleyin:

- `LICENSE`
- `web/public/THIRD_PARTY_NOTICES.txt`
- İlgili `Cargo.toml` ve kilit dosyaları

Üçüncü taraf bağımlılıkların lisansları kendi koşullarına tabi olabilir.

## 18. İletişim

- **Geliştirici:** Muhammet Hasanoğlu
- **E-posta:** [m93hasan@gmail.com](mailto:m93hasan@gmail.com)
- **GitHub:** https://github.com/M93hasan
- **Uygulama:** https://serula.site/

---

**Serula Nesting Pro — DXF Nesting, Rulo ve Plaka Yerleşimi, Üretime Hazır Çıktı.**