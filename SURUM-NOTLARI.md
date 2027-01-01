# Sürüm Notları

## Dort Lab 1.6.3 (1 Ocak 2027)

Yazdırma sürümü: yalnız seçtiğiniz yer yazdırılır, Yazdır penceresi yenilendi.

> 1.6.3 en yeni sürümdür.

**Yalnız seçtiğinizi yazdırın**
- Yazıyı, hücreleri, şekli, slaydı, görevi ya da sayfanın bir alanını seçin, sağ tık > Seçimi Yazdır… On uygulamada da çalışır. Daha önce
  WLab'da seçim yerine sayfanın tamamı basılıyordu.

**Yeni Yazdır penceresi**
- Üstte sık kullanılanlar, altta üç başlık. Düzen: kitapçık, kâğıt başına 16'ya kadar sayfa, yüzdeyle ölçek, tek / çift, sondan başa sıra.
  Kâğıt: yön, boyut, kenar, kalite, tepsi. Ekle: filigran ve sayfa numarası.
- Ön ayarlar, yazıcının ayarları ve kuyruğu, iki yüze kendisi basamayan yazıcıda elle iki yüz.
- Kâğıda dizilen sayfalar PDF'e kaydedilince yazı aranabilir kalır.

**Uygulamalara özel**
- WLab: açıklamaları, değişiklikleri ve sayfa rengini basma. ExLab: işaretlenen sayfaları birlikte basma. SunLab: slayt numarası, tarih, çerçeve.
- ProjectLab: seçili görevler, sütunları kâğıda sığdırma. WebLab: ölçek, arka planı basmama, üst ve alt bilgi.
- FotoLab: klasördeki bütün resimleri tek seferde basma. FaturaLab: birkaç faturayı birlikte basma. NotLab: LaTeX formülleri kâğıda doğru çıkar.

**Düzeltmeler**
- PDF olarak kaydederken disk dolarsa eski dosya bozulmaz, hata söylenir. Yarıda kalan baskı "gönderildi" diye bildirilmez.
- Parolalı PDF'in parolasız geçici kopyası diskte kalmaz.

**Denenmeyenler**
- Gerçek yazıcıda denenmedi, çıktılar PDF dosyasında ölçüldü. Önemli bir işten önce bir iki sayfayla deneyin.

## Dort Lab 1.6.2 (30 Aralık 2026)

Klasör sırtlığı ve 31 yeni şablon, tabloları birleştirme ve kesme sürümü; on uygulama yeniden tarandı, bulunan hatalar düzeltildi.

**Klasör sırtlığı ve şablonlar**
- Klasör sırtlığı (WLab ve ExLab): 61, 38 ve 34 × 192 mm ile 61 ve 38 × 285 mm; düz A4'e gerçek boyutunda basılır, kesilir. ExLab'da
  kırk dosyanın bilgisi bir sayfaya yazılır, etiketler dolar. Dosya içindekiler listesi de vardır.
- WLab: fiyat teklifi, teslim tutanağı, izin formu, ödev kapağı, hizmet sözleşmesi taslağı, haber bülteni. ExLab: puantaj, stok takibi,
  kasa defteri, kredi planı, not çizelgesi, KDV'li teklif. SunLab: ders sunumu, tez savunması, iş planı, şirket tanıtımı.
- NotLab'da üç Markdown şablonu; VisLab'da balık kılçığı, SWOT, zaman çizelgesi ve BPMN.

**Tablolar (WLab ve ExLab)**
- Tabloları Birleştir, Araya Tablo Al ve istenen satırdan ya da sütundan Tabloyu Böl. ExLab'da formüller yeni yerlerine göre yenilenir.

**Güncelleme**
- Yeni sürüm günde bir yerine saatte bir denetlenir. Hakkında penceresinden kapatılır.

**Eklenenler**
- WLab: Kapak Sayfası, Dosyadan Metin. PdfLab: Tablo Olarak Kopyala, Resmi Farklı Kaydet, bölümlerine göre bölme. SunLab: Fotoğraf Albümü.
- FotoLab: çizgi, elips, numaralı işaret, F2 ile ad değiştirme. ProjectLab: Gantt'ı resim olarak kopyalama. Dosya > Kaydedilmeyenleri Kurtar.

**Düzeltmeler**
- ExLab: binlerce satırlık listede tek hücre yazınca pencere donmaz; birleşik hücreler kopyalanır; tabloya eklenen satırın formülü dolar.
- WLab: düzenlenen denklem Word dosyasına eski hâliyle yazılmaz; tablo ve liste biçimi kaydedip açınca bozulmaz.
- PdfLab: arama ve karartma bazı PDF'lerde sözcük atlamaz; çift aralıklı PDF Word'e düzgün paragraflarla çevrilir.
- SunLab: Geri Al açıklamaları silmez. WebLab: Belge Olarak Aç metin kaybetmez. FaturaLab: iadeler tabloda ayrılır.
- Kurtarılan eski kopya, sonradan değişen dosyanın üstüne sormadan yazılmaz.

## Dort Lab 1.6.1 (28 Aralık 2026)

IEEE makale ve tez şablonları, denklem ve uzaktan güncelleme sürümü; on uygulama bir kez daha tarandı, bulunan hatalar düzeltildi.

**Uzaktan güncelleme**
- Dort günde bir kez bu sayfaya bakar; yeni sürüm varsa pencerenin üstünde "Güncelle" çıkar. İndirme, imza denetimi ve kurulum
  programın içinden yapılır. Hakkında penceresinden kapatılır.
- 1.6.0 ve öncesi bunu yapamaz: 1.6.1'i bir kez elle kurun, sonrakiler programın içinden gelir.

**IEEE ve tez**
- WLab'da sekiz IEEE şablonu: makale, bildiri, dergi makalesi, tez, proje raporu, SRS, SDD ve test planı. NotLab'da beş LaTeX şablonu.
- Başlık, tablo, şekil, denklem ve kaynak numaraları IEEE biçiminde kendiliğinden verilir. BibTeX'ten kaynak alınır, birden çok
  kaynak birlikte anılır.
- Denklem (Ekle > Denklem): LaTeX yazımıyla girilir, Word dosyasına Word'ün kendi denklemi olarak yazılır.
- Büyük Baş Harf (Ekle). Sayfayı ya da seçili metni iki, üç sütuna bölme Düzen > Sütunlar'dadır.

**Düzeltmeler**
- PdfLab: birleştirilen, bölünen PDF'te içindekiler bağlantıları doğru sayfaya gider; kağıda iki yatay sayfa alt alta, büyük basılır.
- ExLab: "Tümünü değiştir" sayının görünmeyen basamaklarını silmez; birleşik hücreli web tablosu yanlış sütuna kaymaz.
- WLab: webden ve Word'den yapıştırılan yazı kaydedilip açılınca değişmez; Türkçe IEEE kaynakçası yazarları "ve" ile bağlar.
- NotLab: algoritma ya da kod listesi içeren LaTeX dosyasının önizlemesi boş kalmaz. FaturaLab: PDF yazılamazsa uyarır.
- Kurulumun ilk sayfası kullanım koşullarıdır; lisans metinleri Hakkında > Lisanslar'dadır.

## Dort Lab 1.6.0 (26 Aralık 2026)

Kullanım kolaylığı ve düzeltme sürümü: PDF düzenleme ve dönüştürme yenilendi, koyu tema ve üst bar baştan yapıldı, on uygulama
tek tek taranıp yüzlerce hata düzeltildi.

**Genel**
- Yeni üst bar: her düğmenin simgesi var, önemliler büyük, ötekiler üst üste. 1366 piksel genişliğe sığar.
- Koyu temada kâğıt siyah, yazı beyazdır; dosya, PDF ve baskı değişmez. Tema Dosya > Seçenekler'de seçilir.
- Sade yazdırma penceresi: solda birkaç ayar, sağda önizleme.
- "PDF'e Dönüştür" düğmesi PdfLab dışında her uygulamada vardır; okundan öbür biçimler seçilir.
- Komut arama (Ctrl+K) yarım sözcükte de aranan komutu bulur.
- Az bellekli bilgisayarda önbellekler kendiliğinden küçülür.

**Uygulamalar**
- PdfLab: 1.5.0'ın reddettiği birçok PDF artık düzenlenir. "Sayfaları Düzenle" bütün sayfaları tek ızgarada gösterir: sürükleyip
  taşıyın, köşesinden döndürün, araya PDF ekleyin. "PDF Birleştir" PDF, JPG ve PNG dosyalarını tek PDF yapar.
- PDF'ten Word'e, Excel'e ve PowerPoint'e dönüştürme yenilendi; sonuç geri okunur, eksik metin varsa söylenir.
- WLab: değişiklik izleme metin kutularında da çalışır; hücre içinde dokuz hizalama; web'den ve Excel'den tablo yapıştırma.
- ExLab: 100 yeni işlev; dosyadaki grafik ve resimler taşınır, boyutlanır; formüllü koşullu biçim.
- SunLab: grafik verisi pencereden düzenlenir; bölümler, sürekli döngü, prova süreleri.
- ProjectLab: başlangıç ve bitişi yazınca süre hesaplanır. VisLab: kutu yazısıyla büyür, komşular yer açar.
- FotoLab: iPhone fotoğrafı (HEIC), AVIF ve RAW açılır; ok, kutu, yazı ve bulanıklaştırmayla işaretleme.
- NotLab: klasörde arama. WebLab: koyu sayfa, tek dosya kaydetme. FaturaLab: klasördeki faturaların listesi.

**Düzeltmeler**
- PDF'ten dönüşen belge açılırken, hücre birleştirirken, belge karşılaştırırken ve tema değişirken görülen kapanmalar.
- Resmi silip geri alınca resmin dosyadan kaybolması; birleştirilmiş mektuplarda dipnotların karışması; metin kutusunda Tümünü
  Seç ve Kes'in bütün belgeyi silmesi.
- Zip'ten açılan dosyanın geçici klasöre kaydedilip silinmesi.
- ExLab'da yanlış hesaplayan işlevler; süzülmüş listede satır silerken donma.

**Bilinen sınırlar**
- Yalnız Windows için yayımlanır; macOS sürümü yoktur.
- Dort'un yazdığı dosyalar gerçek Word, Excel, PowerPoint, Acrobat, Visio ya da Microsoft Project ile henüz denenmedi; önemli bir
  dosyayı göndermeden önce, olanağınız varsa o programda bir kez açın.
- PDF'te metin tanıma (OCR) yoktur. Kart ve kutularla kurulmuş PDF sayfaları dönüştürünce dağılabilir; sonucu kaynakla karşılaştırın.
- PDF'ten dönüştürme 1.5.0'dan yavaştır, çünkü sonucu denetler.
- Diğer sınırlar: [README](README.md#bilmeniz-gereken-sınırlar).

## Dort Lab 1.5.0 (20 Aralık 2026)

İki yeni uygulama ve PDF sürümü: ProjectLab ile proje planı, VisLab ile diyagram çizilir; PdfLab'da metin sayfanın
üstünde düzenlenir ve PDF başka biçimlere çevrilir. 1.4.0 yayımlanmadı; bu sürüm 1.3.0'dan beri yapılan her şeyi içerir.

**Genel**
- Yeni logo ve uygulama simgeleri: sade, çizgili bir tasarım.
- Başlangıç ekranına ProjectLab ve VisLab kutucukları, Gezgin'in Yeni menüsüne yeni girdiler eklendi.
- WLab durum çubuğunda sayfa sayısı ve sözcük sayacı var.
- Asistanda "Belge içeriğini gönderme" anahtarı: açıkken belgeden türeyen hiçbir şey sağlayıcıya gitmez. Yazdığınız
  iletiler yine sağlayıcıya gider.
- WLab, ExLab, SunLab ve PdfLab dört tur taranıp veri kaybettiren ve yanlış sonuç veren onlarca hata düzeltildi.

**Uygulamalar**
- ProjectLab: solda görev tablosu, sağda Gantt şeması. Görevler bağlanır, kaynak atanır; tarihler, kritik yol ve maliyet
  hesaplanır. Görünümler: Gantt Şeması, Görev Sayfası, Takvim, Ağ Diyagramı, Zaman Çizelgesi, Görev ve Kaynak
  Kullanımı. Kendi biçimi `.plab`; Microsoft Project XML açılır ve kaydedilir; Excel, CSV ve PDF'e aktarılır.
- VisLab: akış şeması, organizasyon şeması, kulvarlı süreç, BPMN, UML, ağ ve basit kat planı kitaplıkları;
  otomatik yönlendirmeli bağlayıcılar, katmanlar, temalar, çizim ölçeği. Kendi biçimi `.vislab`; Visio `.vsdx` açılır ve
  kaydedilir, draw.io `.drawio` açılır; PDF, PNG ve SVG olarak kaydedilir.
- PdfLab: Metni Düzenle kipinde yazılar taranır ve çerçevelenir; kutu açılmadan, yazının kendi boyu ve
  rengiyle sayfanın üstünde yazarsınız. Sağda biçim bölmesi vardır; blok taşınır, resim seçilip taşınır ya da
  değiştirilir, boş yere tıklayınca yeni metin bloğu açılır. Eski "Düzenle" düğmesinin adı "Açıklama ve Sayfa" oldu.
- PDF'ten dönüştürme: Word (`.docx`, `.doc`, `.rtf`, `.odt`, HTML ve başka biçimler), Excel (`.xlsx`, `.csv`), PowerPoint,
  resim (PNG, JPEG, TIFF ve diğerleri), EPUB ve PDF/A. PdfLab'da yeni Dönüştür sekmesi, Toplu Dönüştür ve ExLab'da
  Veri > PDF'ten ile yapılır; uzun işte ilerleme gösterilir ve iptal edilebilir.
- WLab: dipnot ve sonnot, 12 tablo stili, paragraf ve sayfa kenarlığı, filigran, yer işareti.
- ExLab: yüzden fazla yeni işlev (istatistik, finans, tarih, metin, matris, LAMBDA ve MAP dahil), parolalı sayfa ve
  kitap koruma, 3B başvuru, Ad Yöneticisi.
- SunLab: şekil, çizgi ve ok çizme; şekil kopyala, kes, yapıştır; köprü; slayt boyutu, altbilgi, numara ve tarih;
  resim kırpma; slayt geçişleri gösteride oynar.
- FotoLab: parlaklık, karşıtlık, doygunluk, sıcaklık, keskinlik; Gri Tonlama, Sepya, Negatif.
- Ayrıntılı tablo: [README](README.md#neler-yapabilir).

**Düzeltmeler**
- WLab: metin kutusu düzenlenirken Kaydet ya da Kapat yazılan metni kaybediyordu; biçimlendirmeyi temizleme resim,
  köprü ve dipnot başvurularını siliyordu; içerik denetimleri ve eski form alanları kayıtta bozuluyordu.
- ExLab: süzülmüş tabloda Delete, Ctrl+D ve Kopyala gizli satırları da etkiliyordu; tablo kesip yapıştırınca formüller
  bozuluyordu; şeritteki bazı menü düğmeleri devre dışı kalıyordu.
- SunLab: slayt kes-yapıştır SmartArt'ı ve animasyonları siliyordu; grubu döndürmek ekranda bir şey değiştirmiyordu.
- PdfLab: Parola ile Koru bazı PDF'lerde kaydetmiyordu; form doldurmak dosyayı her kayıtta büyütüyordu; PDF'i
  Küçült satır içi resimleri siliyordu.

**Bilinen sınırlar**
- Yalnız Windows için yayımlanır; macOS sürümü yoktur.
- Bu sürümde eklenen özelliklerin yazdığı dosyalar (Office, PDF/A, Visio, Microsoft Project) gerçek Word, Excel,
  PowerPoint, Acrobat, Visio ya da Microsoft Project ile henüz denenmedi; önemli bir dosyayı göndermeden önce, olanağınız
  varsa o programda bir kez açın.
- PDF'te metin tanıma (OCR) yoktur: taranmış sayfa düzenlenemez, Word'e ve PowerPoint'e resim olarak gelir. Word çıktısı
  akışlı bir belgedir; sayfa düzeni olduğu gibi korunmayabilir. Düzenlenen metin PDF'in gömülü yazı tipiyle değil,
  bilgisayardaki eşlenen yazı tipiyle yazılır.
- ProjectLab `.mpp` açmaz; VisLab eski `.vsd` biçimini açmaz.
- Diğer sınırlar: [README](README.md#bilmeniz-gereken-sınırlar).

## Dort Lab 1.3.0 (30 Kasım 2026)

Kullanım kolaylığı sürümü: Word, Excel, PowerPoint ya da bir PDF okuyucudan gelen birinin aradığı kısayollar, sağ tık
menüleri, sorular ve kayıp önleyici korumalar eklendi.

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
