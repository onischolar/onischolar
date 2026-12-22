<div align="center">

<a href="https://onischolar.com/desktop"><img src="assets/icon.png" width="112" alt="OniScholar"></a>

# OniScholar

**Yapay zekâ ajanları için yeniden tasarlanan kaynak yönetimi**

Toplama, okuma, atıf, yazım ve dizgi tek uygulamada.<br>
Codex ve Claude Code gibi yapay zekâ ajanları kütüphanenizi doğrudan yönetir.

<a href="https://onischolar.com/desktop"><img src="https://img.shields.io/badge/dynamic/yaml?url=https%3A%2F%2Fdl.onischolar.com%2Fdesktop%2Flatest-mac.yml&query=%24.version&prefix=v&label=version&style=flat-square&color=2F4BF5" alt="Son sürüm"></a>
<a href="https://onischolar.com/desktop"><img src="https://img.shields.io/badge/macOS-13%2B-0E1220?style=flat-square&logo=apple&logoColor=white" alt="macOS 13+"></a>
<a href="https://onischolar.com/desktop"><img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0E1220?style=flat-square&logo=windows&logoColor=white" alt="Windows 10 ve 11"></a>
<a href="https://github.com/onischolar/onischolar/discussions"><img src="https://img.shields.io/badge/community-Discussions-39E3B4?style=flat-square" alt="Topluluk tartışmaları"></a>

[**İndir**](https://onischolar.com/desktop) · [Geçiş rehberi](https://onischolar.com/desktop/migrate) · [Yardım](https://onischolar.com/desktop/help) · [Tartışmalar](https://github.com/onischolar/onischolar/discussions)

[English](README.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-Hant.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt-BR.md) · [Italiano](README.it.md) · [Русский](README.ru.md) · **Türkçe** · [Tiếng Việt](README.vi.md) · [Bahasa Indonesia](README.id.md)

<br>

<img src="assets/library.png" alt="OniScholar kütüphanesi" width="100%">

</div>

<br>

## Öne çıkanlar

<table>
<tr>
<td width="33%" valign="top">

<img src="assets/icons/agents.svg" width="40" alt=""><br>
**Yapay zekâ ajanları için**<br>
Kütüphaneniz, ajanların arayıp okuyabildiği, düzenleyip dizebildiği bir klasör.

</td>
<td width="33%" valign="top">

<img src="assets/icons/migrate.svg" width="40" alt=""><br>
**Zotero'dan taşının**<br>
Öğeler, notlar, vurgular ve PDF'ler birlikte gelir. EndNote, Mendeley ve NoteExpress'ten de.

</td>
<td width="33%" valign="top">

<img src="assets/icons/pdf.svg" width="40" alt=""><br>
**PDF'yi bırakın**<br>
Başlık, yazarlar ve dergi kendiliğinden dolar, açık erişimli PDF'ler eklenir.

</td>
</tr>
<tr>
<td valign="top">

<img src="assets/icons/write.svg" width="40" alt=""><br>
**Okuduğunuz yerde yazın**<br>
Yazdıkça dizilir; <code>[@</code> ile atıf yapın, LaTeX kurmanız gerekmez.

</td>
<td valign="top">

<img src="assets/icons/rankings.svg" width="40" alt=""><br>
**Dergi sıralamaları bir bakışta**<br>
CAS, JCR, etki faktörü, CCF ve CSSCI ayrı sütunda, çevrimdışı.

</td>
<td valign="top">

<img src="assets/icons/cite.svg" width="40" alt=""><br>
**Word ve WPS'te atıf**<br>
GB/T 7714—2025 ve 287 Çin stili dahil 10.000'den fazla stil.

</td>
</tr>
</table>

<br>

## Yapay zekâ ajanları için tasarlandı

OniScholar, insanların ve ajanların ortaklaşa kullandığı bir kütüphane için tasarlandı. Codex, Claude Code, WorkBuddy, Doubao, DeepSeek Harness ve diğer ajanlar kaynak arayabilir, tam metin okuyabilir, not yazabilir, koleksiyonları düzenleyebilir, taslağa atıf ekleyebilir ve taslağı PDF olarak dizebilir.

<img src="assets/architecture.png" alt="OniScholar yapay zekâ ajanlarıyla nasıl çalışır" width="100%">

- **Kütüphane bir klasördür**: her kaynak için bir Markdown dosyası; üstte künye bilgileri, altta notlar ve vurgular. Kök dizindeki `AGENTS.md`, biçimleri ajanlara anlatır. Bir ajan nota sayfa numarasıyla bir alıntı yazdığında, o pasaj PDF'de vurgulanır.
- **`oni` komut satırı**: içe aktarma, tam metni sayfa sayfa okuma, arama, kaynakça oluşturma, taslakları denetleyip dizme; çıktılar yapılandırılmış JSON olarak gelir. Yalnızca aynı bilgisayarda çalışan uygulamaya bağlanır.
- **onischolar Skill**: iş akışını ve kanıt kurallarını açıkça tanımlar. Her iddia kaynağını gösterir, tam metin varsa PDF sayfasına kadar; her kaynakça da kütüphaneden gelir.
- **Her değişiklik geri alınabilir**: kaynaklarda ve taslaklarda her düzenleme sürüm olarak saklanır, silinen öğeler çöp kutusuna gider.

Ajanınıza şu satırı gönderin, Skill'i kendisi kursun:

```text
Install the onischolar Skill from https://onischolar.com/skills/onischolar/install.md
```

Ardından şöyle şeyler isteyin:

> Kütüphanemde Transformer'larla ilgili makaleleri bul, tamamını oku ve her birinin temel yöntemini notlarına yaz.

<br>

## Zotero, EndNote, Mendeley veya NoteExpress'ten taşının

OniScholar, Zotero'nun ücretsiz sürümünün yaptığı her şeyi kapsar; geçiş birkaç dakika sürer.

<img src="assets/migrate.png" alt="Dört kaynak yönetim yazılımından OniScholar'a geçiş" width="100%">

- **Zotero kütüphanenizin tamamını tek adımda getirin**: **Add → Migrate from Zotero** seçeneğini seçin; öğeleriniz, koleksiyonlarınız, etiketleriniz, notlarınız, PDF vurgularınız ve açıklamalarınız, PDF ekleriniz birlikte gelsin. Zotero açık kalabilir, verileri olduğu gibi durur. Daha sonra yeniden çalıştırdığınızda yalnızca yeni öğeler eklenir.
- **Zotero ile başladığınız Word belgeleri**: OniScholar sekmesinde **Import Zotero** seçeneğini seçin; atıfları ve kaynakçayı OniScholar devralsın.
- **EndNote, Mendeley ve NoteExpress**: RIS veya BibTeX olarak dışa aktarıp içe aktarın, yinelenenler atlanır; ardından PDF'lerinizin bulunduğu klasörü içe aktarın.

Her uygulamanın adım adım anlatımı [geçiş rehberinde](https://onischolar.com/desktop/migrate).

<br>

## PDF'yi bırakın, kaynağınız hazır

- **Kayıt kendiliğinden dolar**: OniScholar, PDF'deki DOI, arXiv ID, ISBN veya PMID'yi okur; başlık, yazar ve dergi bilgilerini tamamlar. Tanımlayıcısı olmayan PDF'ler, oturum açtığınızda bulutta tanınır. Özgün dosyanız olduğu gibi kalır.
- **Bütün bir klasörü tek seferde içe aktarın**; DOI, arXiv ID, ISBN, PMID veya ADS bibcode ile ekleyin ya da BibTeX, RIS ve Zotero RDF içe aktarın.
- **Açık erişimli PDF'ler eklenir**; PDF'si olmayan kaynakların tam metni tek tıkla bulunur.
- **Chrome ve Safari'den kaydedin**: okurken tek tık yeter.
- **Koleksiyonlar, etiketler ve yinelenenleri birleştirme**; her alan düzenlenebilir.

<br>

## Kütüphaneniz ve yazınız tek uygulamada

Kaynak yönetim yazılımı, Word ve Overleaf arasında gidip gelmeye son. Markdown ile yazın, dizilmiş PDF'yi siz yazarken yanında görün. Önizleme, dışa aktardığınız dosyanın kendisidir.

<img src="assets/writer.png" alt="Dizilmiş PDF önizlemesiyle yazım görünümü" width="100%">

- **Atıf için `[@` yazın**: **Related to this paragraph**, PDF'lerinizdeki vurguları önerir; sayfa numarasıyla hemen ekleyin
- **Denklemler, tablolar, dipnotlar ve şekiller**, ayrıca teoremler, algoritmalar ve alt şekiller: LaTeX gösterimiyle denklemler, otomatik numaralandırma ve kendiliğinden oluşan içindekiler
- **Hızınıza yetişen önizleme**: yazmaya ara verdiğiniz anda yenilenir; bir atfa veya şekle tıklayınca oraya gider, bir paragrafa çift tıklayınca düzenleyicideki satırına dönersiniz
- **Tek tıkla şablon değiştirin**: Çince tez, IEEE Transactions, kör hakemliğe uygun NeurIPS bildirisi, genel makale, APA 7 ve MLA 9 hazır gelir; kaynak dosyaları ve kendi şablonunuzu hazırlama rehberi [onischolar/templates](https://github.com/onischolar/templates) deposunda
- **Atıf denetimi ve dizgi tanılama**: eksik kaynaklar ve bilinmeyen atıflar tek tek listelenir, her biri tek tıkla ilgili satıra götürür
- **Taslağınız düz bir `.md` dosyasıdır**: istediğiniz düzenleyicide açın veya Git'te tutun

<br>

## Çince literatür, kutudan çıktığı gibi

- **CNKI'den kaydedin**: tarayıcı uzantısı CNKI ile çalışır; tek bir makaleyi ya da seçtiğiniz arama sonuçlarını eksiksiz Çince başlık, yazar, öz ve anahtar sözcüklerle kaydeder
- **GB/T 7714—2025**: 2025 ve 2015 sürümlerinin her biri için üç stil hazır gelir ve çevrimdışı çalışır; yeni taslaklarda varsayılan, 2025 sayısal stilidir
- **Çin dergileri ve tezleri için 287 stil** ile Çince tez şablonu

<br>

## Dergi sıralamaları ve etki faktörleri

Her derginin sıralamasını makale makale aramak yerine doğrudan kaynak listenizde görün.

<img src="assets/rankings.png" alt="Kaynak listesinde dergi sıralamaları" width="100%">

CAS çeyreklikleri ve Top dergiler, JCR çeyreklikleri, etki faktörü, CCF, PKU Core, CSSCI ve CSCD desteklenir. Sıralamaların kendi sütunu ve filtresi vardır; veriler bilgisayarınızda saklandığı için çevrimdışı çalışır.

<br>

## Okuyun ve çevirin

<img src="assets/reader.png" alt="Vurgu ve notlarla okuyucu" width="100%">

- **Vurgular ve notlar sayfalarına bağlı kalır** ve her kaynağın notlarında toplanır
- **Her PDF'ye soru sorun**; yanıtlar sayfa numarası gösterir
- **Çevirin**: seçtiğiniz metni, bir cümleyi veya bir paragrafı
- **Kendi API'nizi kullanın**: OpenAI ve Claude biçimindeki hizmetler ile kodlama planları

<br>

## Word ve WPS'te atıf

Word veya WPS Writer yüklüyse OniScholar açılışta sekmesini kendiliğinden ekler. Kurulum gerekmez.

- **10.000'den fazla atıf stili** ve her türlü CSL stili; dilediğiniz an değiştirin
- **Tek tıkla güncelleyin**: tüm atıflar ve kaynakça yenilenir
- **Geri çekme uyarıları**: geri çekilmiş veya hakkında endişe bildirimi yayımlanmış kaynaklar güncellemeden önce listelenir
- **Keep Text**: atıfları düz metne dönüştürerek belgeyi OniScholar kullanmayanlarla paylaşın

<br>

## Eşitleme ve yedekler

- Kaynaklar, koleksiyonlar, etiketler, notlar ve açıklamalar bilgisayarlarınız arasında eşitlenir
- Günlük yedekleme: son 7 günlük ve 4 haftalık kopya saklanır
- Güncellemeler arka planda kendiliğinden kurulur

<br>

## İndirme

| Sistem | Gereksinimler | İndirme |
|---|---|---|
| <img src="https://img.shields.io/badge/macOS-0E1220?style=flat-square&logo=apple&logoColor=white" alt="macOS" align="center"> | macOS 13 veya üzeri, Apple silicon ve Intel | [onischolar.com](https://onischolar.com/desktop) |
| <img src="https://img.shields.io/badge/Windows-0E1220?style=flat-square&logo=windows&logoColor=white" alt="Windows" align="center"> | Windows 10 veya 11, 64 bit | [onischolar.com](https://onischolar.com/desktop) |

Son sürümü [onischolar.com](https://onischolar.com/desktop) adresinden indirin; uygulama arka planda kendini günceller.

<br>

## Topluluk

- [**Issues**](https://github.com/onischolar/onischolar/issues/new/choose): hata bildirimleri ve özellik istekleri
- [**Discussions**](https://github.com/onischolar/onischolar/discussions): sorular, ipuçları ve çalışmalarınızı paylaşma
- [**templates**](https://github.com/onischolar/templates): tezler, dergiler ve ders ödevleri için dizgi şablonları
- [**skills**](https://github.com/onischolar/skills): yapay zekâ ajanları için Skill'ler ve iş akışları

Topluluk şablonları ve Skill'leri [`community-templates.json`](community-templates.json) ile [`community-skills.json`](community-skills.json) dosyalarında listelenir; kendinizinkini eklemek için [katkı rehberine](CONTRIBUTING.md) bakın. Hesap, plan ve fatura konuları için [support@onischolar.com](mailto:support@onischolar.com) adresine yazın.

<br>

<div align="center">
<sub>© BunnyLabs LLC · OniScholar and the OniScholar logo are trademarks of BunnyLabs LLC</sub>
</div>
