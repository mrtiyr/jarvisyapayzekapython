Python Jarvis - Sesli Asistan Projesi
Giriş
Bu proje, Python programlama dili kullanılarak geliştirilmiş, sesli komutlarla çalışan kişisel bir asistandır. Amacı, kullanıcıların sesli komutlarını anlayarak günlük görevleri (saat bilgisi verme, web araması yapma gibi) yerine getirmektir. Projenin kalbinde, konuşmayı metne çevirme ve metni sese dönüştürme gibi temel yapay zeka ve otomasyon süreçleri yer almaktadır.

Özellikler
Sesli Komut Algılama: Mikrofonunuzdan gelen sesli komutları dinler ve bunları metne dönüştürür.
Akıllı Yanıt: "Merhaba," "nasılsın," "görüşürüz" gibi temel sohbet komutlarına yanıt verir.
Zaman ve Tarih Bilgisi: Güncel saat ve tarihi sesli olarak bildirir.
Web Tarayıcı Entegrasyonu: Sesli komutla belirlenen anahtar kelimeyi kullanarak web tarayıcınızda otomatik arama yapar.
Sesli Geri Bildirim: Tüm yanıtlarını metni sese çevirerek (Text-to-Speech) kullanıcıya iletir.

Kullanılan Teknolojiler
Bu proje, aşağıdaki Python kütüphanelerini kullanarak geliştirilmiştir:
speech_recognition: Kullanıcının sesini algılamak ve metne dönüştürmek için kullanılır.
pyttsx3: Metinleri sese dönüştürerek yapay zekanın konuşmasını sağlar.
datetime: Güncel tarih ve saat bilgilerine erişim için kullanılır.
webbrowser: Sesli komutla web tarayıcısını açmak ve arama yapmak için kullanılır.
os: İşletim sistemi fonksiyonlarını kullanarak dosya ve uygulama işlemlerini yönetmek için kullanılır (örneğin, bir uygulamayı başlatmak).

Nasıl Çalışır? (Çalışma Mantığı)
Proje, temelde dört ana adımdan oluşan bir döngü üzerinde çalışır:
Dinleme: Program, speech_recognition kütüphanesi ile mikrofonu kullanarak kullanıcının sesini yakalar ve bu sesi işlenebilir bir metin haline getirir.
Anlama: Metne dönüştürülen komut, programın içinde önceden tanımlanmış anahtar kelimelerle (örneğin, "saat," "hava durumu," "arama yap") eşleştirilir.
Eylem: Anahtar kelime eşleştiğinde, ilgili işlev (örneğin, datetime kütüphanesiyle saati alma veya webbrowser ile web araması yapma) çalıştırılır.
Yanıt: İşlem tamamlandıktan sonra, pyttsx3 kütüphanesi, hazırlanan metin tabanlı yanıtı sesli olarak kullanıcıya iletir. Bu döngü, program sonlandırılana kadar devam eder.
