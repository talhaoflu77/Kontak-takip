# Kontak & Şube Takibi — Online ücretsiz APK

Bu proje yüklediğiniz HTML uygulamasını Android WebView içine alır. Şube ziyareti, kontak/mesai takibi, planlama, rapor ve CSV dışa aktarma özellikleri orijinal HTML içeriğiyle birlikte gelir. Veriler cihazın uygulama alanında saklanır.

## APK'yı PC'ye program kurmadan, GitHub üzerinden üretme

1. https://github.com adresinde ücretsiz hesap açın / giriş yapın.
2. Sağ üstte **+ > New repository** seçin. Repository adı `kontak-sube-takibi` olsun. Private veya Public seçebilirsiniz, ardından **Create repository**.
3. Bu ZIP'i açın. İçindeki `KontakAndroid` klasörüne girin. İçindeki dosya ve klasörleri GitHub repository ana sayfasına **Add file > Upload files** ile yükleyin. `app`, `.github`, `build.gradle`, `settings.gradle`, `gradle.properties` ve `README.md` repository ana dizininde görünmeli.
4. **Commit changes** düğmesine basın.
5. Repository'de **Actions** sekmesine girin. `Ücretsiz APK oluştur` workflow'u görünür. Gerekirse ilk seferde **I understand my workflows, go ahead and enable them** onayını verin.
6. Workflow'u açın, **Run workflow > Run workflow** basın.
7. Çalışma bitince yeşil tikli işlem sayfasına girin. **Artifacts** altından `Kontak-Sube-Takibi-APK` dosyasını indirin.
8. İndirilen ZIP'i açın; `app-debug.apk` dosyasını telefonunuza indirip açın ve kurun. Android isterse APK indirdiğiniz uygulama için “Bilinmeyen uygulamaları yükle” iznini verin.

## Bilgi

- GitHub Actions ücretsiz kullanım kotası içinde derleme yapılır; genel repository'lerde standart runner kullanımı ücretsizdir.
- Üretilen APK debug sürümüdür; Play Store'a yüklemek için değil, telefona manuel kurmak içindir.
- APK'yı yeniden üretmek için repository'de **Actions** üzerinden workflow'u tekrar çalıştırmanız yeterlidir.
