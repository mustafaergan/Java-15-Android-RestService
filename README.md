# Android REST Servis Örneği

Bir REST servisine HTTP GET isteği atıp dönen JSON'ı ekranda gösteren küçük bir Android uygulaması. Vektörel Java 15 sınıfındaki derslerde örnek olarak yazıldı.

> **Not:** Bu depo 2017 yılında eğitim/örnek amaçlı yazıldı ve artık güncellenmiyor. Bağımlılıkları eskidir ve bilinen güvenlik açıkları içerir; üretimde kullanmayın.

## İçerik

- `app/src/main/java/com/vektorel/java15/restservice/MainActivity.java` — tek ekran. "Servise Git" düğmesine basınca `AsyncTask` ile `HttpURLConnection` üzerinden servise GET isteği atar, gelen JSON'dan `"1"` alanını okuyup `TextView`'a yazar.
- `app/src/main/res/layout/activity_main.xml` — bir `TextView` ve bir `Button`'dan oluşan arayüz.
- `AndroidManifest.xml` — `INTERNET` izni.

Uygulama, Java tarafında yazılmış bir `Person` REST servisinin `/Person/rest/person/{id}` adresini çağıracak şekilde hazırlanmıştır; servis bu depoda yoktur.

## Teknolojiler

- Java, Android SDK 24 (minSdk 18, targetSdk 24)
- Android Gradle Plugin 2.1.2, Gradle 2.10 (wrapper)
- `com.android.support:appcompat-v7:24.1.1`

## Çalıştırma

1. Projeyi Android Studio ile açın (bu Gradle sürümleri çok eski olduğundan Android Studio sürümü yükseltme önerebilir).
2. `MainActivity.java` içindeki servis adresini kendi REST servisinizin adresiyle değiştirin.
3. Bir emülatörde ya da cihazda çalıştırın ve "Servise Git" düğmesine basın.
