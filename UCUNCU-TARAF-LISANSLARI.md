# Üçüncü Taraf Bileşenler ve Lisansları

Dort Lab 1.6.0'ın kurulum dosyası, aşağıdaki açık kaynak bileşenleri içerir. Her bileşen kendi lisansına tabidir; lisans
metinlerine ve kaynak kodlarına verilen bağlantılardan ulaşabilirsiniz. Dort'un kendi kodu bu lisansların kapsamında
değildir (bkz. [Kullanım koşulları](KULLANIM-KOSULLARI.md)).

| Bileşen | Sürüm | Lisans | Kaynak ve lisans metni |
|---|---|---|---|
| Qt 6 (Qt Core, Gui, Widgets, Svg, PrintSupport, Network, Pdf, PdfWidgets, TextToSpeech, Multimedia; Qt WebEngine için OpenGL, Qml, QmlModels, QmlMeta, QmlWorkerScript, Quick, QuickWidgets, Positioning, WebChannel) | 6.12 | LGPL v3; içindeki FreeType, HarfBuzz, libpng, libjpeg-turbo, libtiff, PCRE2 gibi parçalar kendi lisanslarıyla | https://www.qt.io/download-open-source · https://www.gnu.org/licenses/lgpl-3.0.html · https://doc.qt.io/qt-6/licenses-used-in-qt.html |
| Qt for Python (PySide6, Shiboken6) | 6.12 | LGPL v3 | https://code.qt.io/cgit/pyside/pyside-setup.git/ |
| Qt WebEngine (Chromium 140 tabanlı) | 6.12 | LGPL v3; Chromium ve alt bileşenleri BSD, MIT, Apache 2.0 ve benzeri lisanslar | https://doc.qt.io/qt-6/qtwebengine-licensing.html · https://chromium.googlesource.com/chromium/src/+/main/LICENSE |
| Python çalışma zamanı | 3.12 | PSF License | https://docs.python.org/3/license.html |
| OpenSSL | 3.0 | Apache 2.0 | https://www.openssl.org/source/license.html |
| PDFium | 159 | BSD 3 Maddeli / Apache 2.0; içindeki FreeType, ICU, libjpeg-turbo, OpenJPEG gibi parçalar kendi lisanslarıyla | https://pdfium.googlesource.com/pdfium/ · https://github.com/pypdfium2-team/pypdfium2/tree/5.15.2/BUILD_LICENSES |
| pypdfium2 | 5.15 | BSD 3 Maddeli / Apache 2.0 | https://github.com/pypdfium2-team/pypdfium2 |
| lxml (libxml2, libxslt, libexslt, GNU libiconv ve zlib ile) | 6.1 | BSD 3 Maddeli; libxml2, libxslt ve libexslt MIT; libiconv LGPL 2.1; zlib, zlib lisansı | https://lxml.de/ · https://github.com/lxml/lxml/blob/lxml-6.1.3/LICENSES.txt |
| Pillow (FreeType, HarfBuzz, Raqm, libjpeg-turbo, OpenJPEG, libtiff, libpng, zlib-ng, liblzma ve Brotli ile) | 13.0 | MIT-CMU; FreeType, FreeType Lisansı (FTL); HarfBuzz ve Raqm, MIT benzeri; libjpeg-turbo, IJG ve BSD 3 Maddeli; OpenJPEG, BSD 2 Maddeli; libtiff, libtiff lisansı; libpng, PNG lisansı; zlib-ng, zlib lisansı; liblzma, 0BSD; Brotli, MIT | https://github.com/python-pillow/Pillow/blob/13.0.0/LICENSE |
| libwebp (WebP resimleri; Pillow ve Qt ile gelir) | 1.6 (Pillow'daki) | BSD 3 Maddeli; Copyright (c) 2010, Google Inc. | https://chromium.googlesource.com/webm/libwebp/+/refs/tags/v1.6.0/COPYING |
| olefile | 0.47 | BSD 2 Maddeli | https://github.com/decalage2/olefile |
| spylls (yazım denetimi) | 0.1.7 | MPL 2.0 | https://github.com/zverok/spylls |
| Türkçe sözlük (hunspell-tr, tdd-ai) | 1.1.1 | MPL 2.0 | https://github.com/tdd-ai/hunspell-tr |
| İngilizce sözlük (SCOWL, en_US) | 2020.12.07 | SCOWL lisansı (BSD benzeri) | http://wordlist.aspell.net/ |
| Fluent UI System Icons | | MIT (Microsoft) | https://github.com/microsoft/fluentui-system-icons |
| libffi, Expat, bzip2, XZ/liblzma, zlib, libmpdec (Python ile gelen) | | MIT ve benzeri izin verici lisanslar | https://docs.python.org/3/license.html#licenses-and-acknowledgements-for-incorporated-software |
| Nuitka çalışma zamanı | 4.3 | AGPL v3 ve Nuitka Runtime Library Exception 1.0 (derlenen programın kendi koşullarıyla dağıtılmasına izin veren ek izin) | https://nuitka.net/ · https://github.com/Nuitka/Nuitka/blob/4.3.5/LICENSE-RUNTIME.txt · https://www.gnu.org/licenses/agpl-3.0.html |
| Microsoft Visual C++ çalışma zamanı | | Microsoft yeniden dağıtım koşulları | https://learn.microsoft.com/cpp/windows/latest-supported-vc-redist |

JPEG desteği için: Bu yazılım kısmen Independent JPEG Group'un çalışmasına dayanır (this software is based in part on the work of
the Independent JPEG Group).

## LGPL bileşenleri hakkında

Qt ve Qt for Python kitaplıkları GNU Kısıtlı Genel Kamu Lisansı (LGPL) sürüm 3 ile dağıtılır.

- Bu kitaplıklar kurulum klasöründe **ayrı dosyalar** olarak durur (`qt6*.dll`, `PySide6` ve `shiboken6` klasörleri).
  Dort bunları değiştirmeden kullanır.
- LGPL'nin tanıdığı hak gereği, bu kitaplıkları kendi derlediğiniz uyumlu sürümleriyle değiştirebilirsiniz. Bu durumda
  Dort'un bütünlük denetimi dosyaların değiştiğini bildirir; program çalışmaya devam eder.
- Kitaplıkların kaynak kodu yukarıdaki bağlantılardan indirilebilir. Erişemezseniz, ilgili sürümün kaynak kodunu
  edinmenize yardımcı olmam için **enesisagoktas@gmail.com** adresine yazabilirsiniz.
- LGPL v3 metni: https://www.gnu.org/licenses/lgpl-3.0.html · GPL v3 metni: https://www.gnu.org/licenses/gpl-3.0.html
- GNU libiconv LGPL 2.1 ile dağıtılır ve lxml'nin ayrı dosyasının (`lxml\etree.pyd`) içindedir; değiştirilmeden kullanılır.
  Kaynak kodu: https://ftp.gnu.org/gnu/libiconv/ · LGPL 2.1 metni: https://www.gnu.org/licenses/old-licenses/lgpl-2.1.html

## MPL bileşenleri hakkında

spylls ve Türkçe sözlük Mozilla Kamu Lisansı (MPL) 2.0 ile dağıtılır; değiştirilmeden kullanılır. Lisans metni:
https://www.mozilla.org/MPL/2.0/


---

Bu listede bir eksik ya da yanlış görürseniz lütfen bildirin: **enesisagoktas@gmail.com**
