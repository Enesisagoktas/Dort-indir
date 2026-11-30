# Sürüm Notları

## Dort Lab 1.3.0 (30 Kasım 2026)

Kullanım kolaylığı sürümü: Word, Excel, PowerPoint ya da bir PDF okuyucudan gelen birinin aradığı kısayollar, sağ tık
menüleri, sorular ve kayıp önleyici korumalar eklendi.

> 1.3.0 en yeni sürümdür.

**Genel**
- Programın adı **Dort Lab** oldu. Her dosya türünün kendi uygulaması vardır: WLab (belge), ExLab (hesap tablosu),
  SunLab (sunu), PdfLab, NotLab (metin, Markdown, kod, LaTeX), FotoLab (görsel), WebLab ve FaturaLab (e-Fatura).
  Pencere başlığı hangi uygulamada olduğunuzu gösterir: "Belge1 - WLab - Dort Lab".
- Açılış ekranı yenilendi: üstte uygulamalar, altta bütün son dosyalar.
- Ctrl+P ve Dosya > Yazdır, ayarları ve canlı önizlemeyi birlikte gösteren bir Yazdır sayfası açar.
- Parola korumalı Word, Excel ve PowerPoint dosyaları açılır; Dosya > Bilgi > Belgeyi Koru ile parola konur.
- Açılışta önceki oturumun sekmeleri geri açılabilir; kapatılan sekme geri açılır.
- Klavye kısayolları Seçenekler > Klavye Kısayolları sayfasından değiştirilir. F1 Kullanım Kılavuzu'nu, Ctrl+Shift+F1
  kısayol listesini açar.
- Dar pencerede şerit düğmelerinin yazısı kırpılmaz; gruplar açılır düğmelere toplanır.
- Hata iletileri Türkçe açıklama ve "Ayrıntılar" gösterir. Açık dosya başka programda değişirse sekmede uyarı çıkar.
- Sekme açarken ya da değiştirirken pencerenin donabildiği bir hata düzeltildi.
- Bazı kısayollar değişti: hesap tablosunda Ctrl+- / Ctrl++ hücre, satır ve sütun siler ve ekler (yakınlaştırma
  Ctrl+tekerlek ile), Ctrl+R Sağa Doldur'dur; metin dosyasında F5 tarih ve saat ekler (Git için Ctrl+G).

**Uygulamalar**
- WLab: yazarken otomatik düzeltme (eğri tırnak, cümle başı büyük harf), açıklamalar (yorumlar), resim kırpma ve metin
  kaydırma, bölüm sonu, Türkçe heceleme; tablo kenarları sürüklenerek boyutlanır. İlk kayıtta özgün dosyanın yedeği
  alınır; seçilen biçim bazı öğeleri taşıyamayacaksa kaydetmeden önce sorulur.
- ExLab: Ctrl+D / Ctrl+R ile doldurma, Özel Yapıştır, Biçim Boyacısı, koşullu biçimlendirme, veri doğrulama, notlar ve
  köprüler, Sayfa Yapısı ve yazdırma alanı; yeni işlevler (ALTTOPLAM, DOLAYLI, KAYDIR, ADRES, YAZIYLA). `=BUGÜN()` artık
  tarih olarak görünür; hata değerleri Türkçe adlarıyla görünür (#AD?, #SAYI/0!).
- SunLab: şekiller fareyle taşınır ve boyutlandırılır, yeni metin kutusu eklenir, slayt yerleşimi değiştirilir;
  gösteride lazer ve kalem; not sayfaları ve el notları yazdırılır.
- PdfLab: metin gerçekten düzenlenir; metin kutusu, resim, şekil ve boş sayfa eklenir; iki sayfa yan yana görünüm;
  kalınan sayfa hatırlanır; bir kâğıda birden çok sayfa ve kitapçık yazdırılır.
- NotLab: çok satır birden girintilenir, parantez ve tırnak kendiliğinden kapanır, sütun seçimi yapılır; Markdown HTML
  ya da Word olarak dışa aktarılır.
- FotoLab: tam ekran ve slayt gösterisi; panodaki resim yeni resim olarak açılır; görsel PDF'e aktarılır.
- WebLab ve FaturaLab: bulma ve gezinme kısayolları; ZIP içindeki fatura ve faturaya gömülü ekler açılır.
- Ayrıntılı tablo: [README](README.md#neler-yapabilir).

**Kurulum ve güncelleme**
- Kurulum, bilgisayardaki eski Dort sürümünü önce kaldırır, sonra Dort Lab'ı kurar. Ayarlar, kişisel sözlük, kurtarma
  dosyaları ve belgeler korunur; Dort ile açılmasını seçtiğiniz dosya türleri yine Dort ile açılır.
- Dort açıksa kurulum, kapatılsın mı diye sorar; kaydedilmemiş belgeler için Dort ayrıca sorar. Dort kapanmazsa kurulum
  hiçbir şeyi değiştirmeden durur.
- Gezgin'in sağ tık > Yeni menüsüne ExLab Çalışma Sayfası, WLab Belgesi, SunLab Sunusu ve NotLab Metin Belgesi
  eklenebilir: kurulumda ya da Seçenekler > Dosya türleri sayfasında. Yönetici izni gerekmez.
- Başlat menüsünde ve Ayarlar > Uygulamalar'da ad "Dort Lab"dır. Kurulum klasörü ve ayar klasörleri değişmedi.
- Kurulum yaptıklarını `%TEMP%` klasöründeki bir günlüğe yazar.

**Güvenlik**
- Parola yalnız bellekte durur; parolalı dosyanın kurtarma kopyası alınmaz.
- İmzalı PDF'te metin düzenlemeden önce imzanın dosyadan kalkacağı sorulur. PDF'teki dış bağlantılar onayınızla açılır.
- Karartma işaretleri kaybolmaz; uygulanmamış karartma kaydederken sorulur.
- Program dosyaları her açılışta imzalı bir özet listesiyle denetlenir. Kurulum dosyasının yanında SHA-256 özeti
  yayımlanır; sürüm Microsoft Defender ile taranır.

**Bilinen sınırlar**
- Kod imzalama sertifikası yoktur; Windows yayımcıyı "bilinmiyor" gösterebilir.
- Makrolar çalıştırılmaz. Hesap tablosunda grafik oluşturulamaz, sunuda yeni şekil çizilemez. PDF'te metin tanıma (OCR)
  ve e-imza yoktur.
- PDF'te dönmüş metinde yalnız tek satır düzenlenir. Beyaz Kutu altındakini silmez; silmek için Karart'ı kullanın.
- Parolalı `.doc`, `.xls` (eski Word ve Excel biçimleri) ve `.odt` dosyaları açılmaz. Parolalı dosyalar gerçek
  Office ile henüz denenmedi (Dort Lab'ın kaydettiği Office'te, Office'in kaydettiği Dort Lab'da); böyle bir dosyayı
  başkasına göndermeden önce, olanağınız varsa Office'te bir kez açıp deneyin.
- Gezgin'in Yeni menüsünde Dort Lab girdileri görünmezse Dort Lab'ı bir kez açın ya da Seçenekler > Dosya türleri'ndeki
  kutuyu işaretleyin; gerekirse Gezgin'i yeniden başlatın.
- Kurulum başka bir yönetici hesabının parolasıyla yapıldıysa, kaldırınca Gezgin'in Yeni menüsündeki Dort Lab
  girdileri kalabilir (tıklanınca dosya oluşmaz).
- Diğer sınırlar: [README](README.md#bilmeniz-gereken-sınırlar).

## Dort 1.2.0 (23 Kasım 2026)

İlk herkese açık sürüm.

**Genel**
- Lisans anahtarı ve etkinleştirme yoktur; kuran herkes kullanır.
- Bütün pencereler küçük ekranlara uyar: bir pencere ekranın en çok yarısını kaplar, uzun içerik sayfalara bölünür.
- Türkçe ve İngilizce arayüz, açık ve koyu tema.

**Dosya türleri**
- Word, Excel, PowerPoint, PDF, LaTeX, Markdown, düz metin ve kod, web sayfaları, UYAP `.udf`, e-Fatura ve görseller
  tek programda açılır. Ayrıntılı tablo: [README](README.md#neler-yapabilir).
- LaTeX dosyaları Dort'un kendi dönüştürücüsüyle yanda sayfa görünümünde önizlenir.
- "Belgeleri Dort ile açın" penceresiyle bütün dosya türleri tek adımda Dort'a bağlanır.

**Yapay zekâ asistanı (isteğe bağlı)**
- Bağlantı ekleme üç adımdır: sağlayıcı, anahtar, o sağlayıcının kendi listesinden model.
- 34 internet sağlayıcısı ve bilgisayarda çalışan 9 yerel program desteklenir; hiçbiri öncelikli değildir.
- Bağlantı eklenmedikçe hiçbir veri gönderilmez.

**Güvenlik**
- Program dosyaları her açılışta imzalı bir özet listesiyle denetlenir; değiştirilmiş kopya uyarı verir.
- Kurulum dosyasının yanında SHA-256 özeti yayımlanır.
- Her sürüm Microsoft Defender ile taranır.

**Bilinen sınırlar**
- Kod imzalama sertifikası yoktur; Windows yayımcıyı "bilinmiyor" gösterebilir.
- Makrolar çalıştırılmaz. Hesap tablosunda grafik oluşturulamaz. PDF'te metin tanıma (OCR) ve e-imza yoktur.
- Diğer sınırlar: [README](README.md#bilmeniz-gereken-sınırlar).

Sorun ve önerileriniz için: enesisagoktas@gmail.com
