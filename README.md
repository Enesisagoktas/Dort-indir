# Dort Lab

**Tek uygulama. Bütün belgeler.**

Dort Lab (kısaca Dort), Windows için **ücretsiz**, **internet olmadan çalışan**, yerli bir ofis programıdır. Yazı
belgeleri, hesap tabloları, sunular, PDF'ler, proje planları, diyagramlar, LaTeX ve daha fazlası tek pencerede açılır.
Microsoft Office gerekmez.
Lisans anahtarı, hesap, abonelik ve reklam yoktur.

Her iş için bir uygulaması vardır: **WLab** (belge), **ExLab** (hesap tablosu), **SunLab** (sunu), **PdfLab** (PDF),
**NotLab** (metin, Markdown, kod, LaTeX), **FotoLab** (görsel), **WebLab** (web sayfası), **FaturaLab** (e-Fatura),
**ProjectLab** (proje planı) ve **VisLab** (diyagram). Hepsi aynı pencerede, sekmelerde açılır. 1.2.0'a kadar programın adı "Dort" idi.

Geliştiren: **Enes İsa Göktaş ve Muhammed Emin Oğuz**.

---

## İndir

| | |
|---|---|
| **Kurulum dosyası** | [**Dort-Kurulum-1.6.1.exe**](https://github.com/Enesisagoktas/Dort-indir/releases/latest/download/Dort-Kurulum-1.6.1.exe) (yaklaşık 142 MB) |
| Sürüm | 1.6.1 (28 Aralık 2026) |
| Sistem | Windows 10 ya da 11, 64 bit. Yaklaşık 600 MB boş disk alanı |
| Ücret | Ücretsiz |

Bütün sürümler: [Sürümler (Releases)](https://github.com/Enesisagoktas/Dort-indir/releases)

> Dort Lab'ın resmî indirme adresi yalnız bu sayfadır. Başka bir yerden gelen kurulum dosyasını kullanmayın.

## Kurulum (adım adım)

1. Yukarıdaki bağlantıdan **Dort-Kurulum-1.6.1.exe** dosyasını indirin.
2. İndirilen dosyaya çift tıklayın.
3. Windows mavi bir pencereyle **"Windows kişisel bilgisayarınızı korudu"** diyebilir. Bu, dosyanın zararlı olduğu
   anlamına gelmez: Dort'un henüz ücretli bir kod imzalama sertifikası yoktur, bu yüzden Windows yayımcıyı tanımaz.
   **Ek bilgi**'ye, sonra **Yine de çalıştır**'a tıklayın. (İsterseniz önce aşağıdaki "İndirdiğiniz dosyayı doğrulama"
   adımını uygulayın.)
4. Kurulum dilini seçin (Türkçe ya da İngilizce) ve **Tamam** deyin.
5. Kurulum kipini seçin:
   - **Yalnızca geçerli kullanıcı için kurulsun** (önerilir): yönetici izni istemez; Dort Lab yalnız sizin kullanıcı
     hesabınıza kurulur.
   - **Tüm kullanıcılar için kurulsun**: bilgisayardaki herkes kullanabilir; Windows yönetici izni ister.

   Bilgisayarda Dort zaten kuruluysa bu soru çıkmaz, önceki kurulumun kipi kullanılır.
6. Kurulum klasörü sorulursa olduğu gibi bırakıp **Sonraki** deyin.
7. Hangi dosya türlerinin Dort Lab ile açılacağını işaretleyin; işaretlemedikleriniz değişmez. Kurulumun bu sayfasında
   iki kutu daha vardır (ilk kurulumda ikisi de işaretli gelir): masaüstü simgesi ve Gezgin'in sağ tık > **Yeni**
   menüsüne Dort Lab girdilerinin eklenmesi (ExLab Çalışma Sayfası, WLab Belgesi, SunLab Sunusu, NotLab Metin Belgesi).
   Dosya türlerini ve Yeni menüsü girdilerini sonradan Dort Lab'da **Dosya > Seçenekler > Dosya türleri** sayfasından
   değiştirebilirsiniz. Sonra **Sonraki** deyin.
8. **Kur**'a basın. Bilgisayarda eski bir Dort sürümü varsa kurulum önce onu kaldırır (bkz. aşağıdaki "Güncelleme").
9. **Bitti**'ye basın. "Dort Lab uygulamasını çalıştır" kutusu işaretliyse Dort Lab açılır.

**Güncelleme:** yeni sürümün kurulum dosyasını indirip aynı şekilde çalıştırın. Kurulum, bilgisayardaki eski Dort
sürümünü önce kaldırır, sonra yenisini kurar. Ayarlarınız, belgeleriniz ve kişisel sözlüğünüz korunur; Dort ile
açılmasını seçtiğiniz dosya türleri yine Dort ile açılır. Dort açıksa kurulum, kapatılsın mı diye sorar; kaydedilmemiş
belgeleriniz için Dort ayrıca sorar. Dort kapanmazsa kurulum hiçbir şeyi değiştirmeden durur. Eski sürüm tüm
kullanıcılar için kuruluysa Windows bir kez yönetici izni ister.

**Kaldırma:** Ayarlar > Uygulamalar > Yüklü uygulamalar > Dort Lab > Kaldır. Dort'un değiştirdiği dosya türleri eski
hâline döner, Gezgin'in Yeni menüsündeki Dort Lab girdileri silinir. Kurulumu başka bir yönetici hesabının
parolasıyla yaptıysanız bu girdiler menüde kalabilir; tıklanınca dosya oluşmaz. Ayarlarınız ve kişisel sözlüğünüz silinmez.

> Sürüm numarası hakkında: 1.6.1 **en yeni** sürümdür. Daha önce elden dağıtılmış 2.0.0 ve 2.1.0 numaralı deneme
> kurulumları eskidir; numaralandırma yeniden başlatılmıştır. Bunlardan biri kuruluysa 1.6.1'in kurulumu önce onu
> kaldırır.

### İndirdiğiniz dosyayı doğrulama (isteğe bağlı)

Her sürümün yanında bir `.sha256` dosyası bulunur. İndirdiğiniz dosyanın özgün olduğunu şöyle denetlersiniz:

1. Başlat menüsüne **PowerShell** yazıp açın.
2. Şu komutu, dosyayı indirdiğiniz klasörde çalıştırın:

   ```powershell
   Get-FileHash .\Dort-Kurulum-1.6.1.exe -Algorithm SHA256
   ```

3. Çıkan değer aşağıdakiyle aynı olmalıdır (büyük küçük harf fark etmez):

   ```
   2b733445f94ff999564d7a011f8bd2cbdf55d60790dbaad7ddb0072bdd966da5
   ```

Değer farklıysa dosyayı çalıştırmayın ve yeniden bu sayfadan indirin.

---

## Neler yapabilir?

| Dosya | Ne yapabilirsiniz |
|---|---|
| **WLab**: Word belgeleri (`.docx`, `.doc`, `.rtf`, `.odt`) | Yazma, düzenleme, kaydetme; tablo ve tablo stilleri, resim, üst ve alt bilgi, içindekiler, açıklamalar (yorumlar), değişiklik izleme, dipnot ve sonnot, filigran; PDF'e aktarma |
| **ExLab**: Excel tabloları (`.xlsx`, `.xlsm`, `.csv`) | Düzenleme ve kaydetme; 400'den fazla işlev (Türkçe adlarıyla), grafik, özet tablo, sıralama, süzme, koşullu biçimlendirme, veri doğrulama, notlar ve köprüler, sayfa ve kitap koruma. `.xls` açılır, `.xlsx` olarak kaydedilir |
| **SunLab**: PowerPoint sunuları (`.pptx`, `.ppsx`) | Açma, metinleri ve notları düzenleme, metin kutusu ekleme, şekil, çizgi ve ok çizme, şekilleri taşıma ve boyutlandırma, grafik, köprü, slayt ekleme ve sıralama; slayt gösterisi ve sunucu görünümü |
| **PdfLab**: PDF | Okuma, arama; metni sayfanın üstünde yerinde düzenleme, metin kutusu, resim ve şekil ekleme; açıklama ve vurgu, form doldurma; bütün sayfaları tek ızgarada taşıma, döndürme, silme; PDF birleştirme ve bölme; karartma, filigran, küçültme; Word, Excel, PowerPoint, resim, EPUB ve PDF/A'ya dönüştürme |
| **ProjectLab**: Proje planları (`.plab`, Microsoft Project `.xml`) | Görev tablosu ve Gantt şeması; görevleri bağlama, kaynak atama; başlangıç ve bitiş tarihlerini, kritik yolu ve maliyeti hesaplama; Excel, CSV ve PDF'e aktarma |
| **VisLab**: Diyagramlar (`.vislab`, Visio `.vsdx`, draw.io `.drawio`) | Akış şeması, organizasyon şeması, BPMN, UML ve ağ çizimi; bağlayıcılar, katmanlar, çizim ölçeği; PDF, PNG, SVG ve draw.io olarak kaydetme |
| **NotLab**: LaTeX (`.tex`) | Yazarken yanda sayfa önizlemesi (Dort'un kendi dönüştürücüsü), hata listesi, PDF'e aktarma |
| **NotLab**: Markdown, düz metin, kod dosyaları | Düzenleme; Markdown için canlı önizleme, HTML ya da Word olarak dışa aktarma |
| **WebLab**: Web sayfaları (`.html`) | Görüntüleme ve kaynak kodunu düzenleme; internet varsayılan olarak kapalıdır |
| **WLab**: UYAP belgeleri (`.udf`) | Açma; Word ya da PDF olarak kaydetme |
| **FaturaLab**: e-Fatura, e-Arşiv, e-İrsaliye (UBL-TR `.xml`) | Okunur görünüm, toplam denetimi, PDF olarak kaydetme; ZIP içindeki faturayı ve faturaya gömülü ekleri açma |
| **FotoLab**: Görseller (`.png`, `.jpg`, `.webp`, iPhone `.heic`, `.avif`, RAW ...) | Görüntüleme ve slayt gösterisi; kırpma, boyutlandırma, döndürme, renk ayarı, üstüne işaretleme; başka resim biçimine ve PDF'e aktarma |

Ayrıca: Türkçe ve İngilizce arayüz, açık ve koyu tema, Türkçe yazım denetimi, resmî yazı ve dilekçe şablonları,
"tutarı yazıyla" ekleme, belge karşılaştırma, otomatik kurtarma, parolalı Word, Excel ve PowerPoint dosyalarını açma
ve parolayla kaydetme, önceki oturumun sekmelerini geri açma, değiştirilebilir klavye kısayolları.

### Bilmeniz gereken sınırlar

Dort dürüst olmayı tercih eder; şunlar **yoktur** ya da sınırlıdır:

- Makrolar çalıştırılmaz (dosyada saklanır).
- Hesap tablosunda başka programın çizdiği grafiklerin içeriği değiştirilemez; gösterilir ve korunur. Dort'ta kurulan özet tablo,
  dosya kapatılıp yeniden açılınca yenilenemez.
- Sunularda animasyon, ses ve video yoktur; dosyada varsa korunur.
- PDF'te metin tanıma (OCR) ve e-imza yoktur.
- PDF'te metin düzenleme sınırlıdır: dönmüş metinde yalnız tek satır düzenlenir. **Beyaz Kutu** yalnız örter, altındakini
  silmez; gizli bilgiyi silmek için **Karart**'ı kullanın. Düzenlemeden önceki metin, ilk kayıttaki yedekte ve eski
  kurtarma kopyasında kalır.
- PDF'te taranmış sayfa düzenlenemez; Word'e ve PowerPoint'e resim olarak gelir.
- PDF'i Word'e çevirince çıktı akışlı bir belgedir: paragraflar ve tablolar kurulur, sayfa düzeni olduğu gibi
  korunmayabilir. "Sayfa düzenini koru" kipi yoktur.
- PDF'te düzenlenen metin, PDF'in gömülü yazı tipiyle değil bilgisayardaki eşlenen yazı tipiyle yazılır; özgün yazı
  tipi bilgisayarda yoksa yedek yazı tipi bildirilir.
- ProjectLab `.mpp` dosyasını açmaz ve kaydetmez; değişim biçimi Microsoft Project XML'dir. Görev bölme, birden çok
  temel çizgi, proje şablonları ve çoklu proje yoktur; Excel ve CSV yalnız dışa aktarılır.
- VisLab eski ikili Visio biçimini (`.vsd`) açmaz. Veri grafikleri, dış veri bağlantıları, makrolar ve yorumlar yoktur.
- Dort'un yazdığı dosyalar (Office, PDF/A, Visio, Microsoft Project) gerçek Word, Excel,
  PowerPoint, Acrobat, Visio ya da Microsoft Project ile henüz denenmedi. Önemli bir dosyayı başkasına göndermeden önce,
  olanağınız varsa o programda bir kez açıp deneyin.
- Yalnız Windows için yayımlanır; macOS sürümü yoktur.
- LaTeX önizlemesi tam bir TeX motoru değildir; TikZ çizimleri gösterilmez.
- Eski PowerPoint (`.ppt`) ve OpenDocument tablo (`.ods`) dosyaları açılmaz. Parolalı `.doc`, `.xls` (eski Word ve
  Excel biçimleri) ve `.odt` dosyaları da açılmaz.
- iPhone (HEIC), AVIF ve RAW fotoğrafların bir bölümü Windows'un kendi bileşenlerini ister; eksikse Dort adını söyler.

---

## Çevrimdışı ve gizli

- Dort kendiliğinden yalnız yeni sürüm var mı diye bakar (1.6.1'den başlayarak, günde bir kez, bu sayfaya). Belgeniz ya da kişisel
  bilginiz gönderilmez; Hakkında penceresinden kapatılır. Kullanım istatistiği ve hata raporu gönderimi yoktur.
- Belgeleriniz bilgisayarınızda kalır. Hesap açmanız gerekmez.
- Ayrıntılar: [Gizlilik ve KVKK bilgilendirmesi](GIZLILIK-KVKK.md)

## Yapay zekâ asistanı (isteğe bağlı)

- Dort'un içinde belgenizi okuyup düzenleyebilen bir asistan paneli vardır. **Siz bir yapay zekâ bağlamadıkça kapalıdır
  ve hiçbir veri gönderilmez.**
- 34 internet sağlayıcısından birini kendi API anahtarınızla ya da bilgisayarınızda çalışan 9 yerel programdan birini
  (ör. Ollama, LM Studio) bağlayabilirsiniz. Hiçbir sağlayıcı öncelikli değildir; model listesi bağladığınız
  sağlayıcıdan gelir.
- Dort bir yapay zekâ hizmeti, anahtar ya da kota **sağlamaz**. İnternetteki bir sağlayıcıyı kullanırsanız
  yazdıklarınız ve belge içeriği o sağlayıcıya gider.

## Güvenlik

- Dort her açılışta kendi program dosyalarının yayımlanan özgün dosyalar olduğunu denetler; değiştirilmiş bir kopya
  uyarı verir.
- Her sürüm yayımlanmadan önce Microsoft Defender ile taranır.
- Program paketlenmiş ya da gizlenmiş değildir, yönetici yetkisi istemez, Windows ile birlikte başlamaz. Kurulum yalnız
  tüm kullanıcılar için yapılırken yönetici izni ister: "Tüm kullanıcılar için" seçildiğinde ya da Dort daha önce
  tüm kullanıcılar için kurulduysa.
- Sınır: kod imzalama sertifikası olmadığı için Windows yayımcıyı "bilinmiyor" gösterir. Bu yüzden dosyayı yalnız bu
  sayfadan indirin ve isterseniz SHA-256 değerini karşılaştırın.

---

## Belgeler

- [Gizlilik ve KVKK bilgilendirmesi](GIZLILIK-KVKK.md)
- [Kullanım koşulları ve telif](KULLANIM-KOSULLARI.md)
- [Üçüncü taraf bileşenler ve lisansları](UCUNCU-TARAF-LISANSLARI.md)
- [Sürüm notları](SURUM-NOTLARI.md)

## İletişim

Telif hakkı, izin, iş birliği ve basın için: **enesisagoktas@gmail.com**

Hata bildirimi ve öneri için bu sayfadaki [Issues](https://github.com/Enesisagoktas/Dort-indir/issues) bölümünü ya da
aynı e-posta adresini kullanabilirsiniz.

---

© 2026 Enes İsa Göktaş. Tüm hakları saklıdır. Dort'un kaynak kodu yayımlanmamaktadır; bu sayfada yalnız kurulum dosyası
ve belgeler bulunur.
