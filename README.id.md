<div align="center">

<a href="https://onischolar.com/desktop"><img src="assets/icon.png" width="112" alt="OniScholar"></a>

# OniScholar

**Manajemen referensi, dirancang ulang untuk agen AI**

Kumpulkan, baca, sitasi, tulis, dan tata letak dalam satu aplikasi.<br>
Agen AI seperti Codex dan Claude Code mengelola pustaka Anda secara langsung.

<a href="https://onischolar.com/desktop"><img src="https://img.shields.io/badge/dynamic/yaml?url=https%3A%2F%2Fdl.onischolar.com%2Fdesktop%2Flatest-mac.yml&query=%24.version&prefix=v&label=version&style=flat-square&color=2F4BF5" alt="Versi terbaru"></a>
<a href="https://onischolar.com/desktop"><img src="https://img.shields.io/badge/macOS-13%2B-0E1220?style=flat-square&logo=apple&logoColor=white" alt="macOS 13+"></a>
<a href="https://onischolar.com/desktop"><img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0E1220?style=flat-square&logo=windows&logoColor=white" alt="Windows 10 dan 11"></a>
<a href="https://github.com/onischolar/onischolar/discussions"><img src="https://img.shields.io/badge/community-Discussions-39E3B4?style=flat-square" alt="Diskusi komunitas"></a>

[**Unduh**](https://onischolar.com/desktop) · [Panduan migrasi](https://onischolar.com/desktop/migrate) · [Bantuan](https://onischolar.com/desktop/help) · [Diskusi](https://github.com/onischolar/onischolar/discussions)

[English](README.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-Hant.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt-BR.md) · [Italiano](README.it.md) · [Русский](README.ru.md) · [Türkçe](README.tr.md) · [Tiếng Việt](README.vi.md) · **Bahasa Indonesia**

<br>

<img src="assets/library.png" alt="Pustaka OniScholar" width="100%">

</div>

<br>

## Sorotan utama

<table>
<tr>
<td width="33%" valign="top">

<img src="assets/icons/agents.svg" width="40" alt=""><br>
**Dibuat untuk agen AI**<br>
Pustaka Anda adalah folder yang bisa dicari, dibaca, diedit, dan ditata letak oleh agen.

</td>
<td width="33%" valign="top">

<img src="assets/icons/migrate.svg" width="40" alt=""><br>
**Pindah dari Zotero**<br>
Item, catatan, sorotan, dan PDF ikut pindah. Begitu juga dari EndNote, Mendeley, dan NoteExpress.

</td>
<td width="33%" valign="top">

<img src="assets/icons/pdf.svg" width="40" alt=""><br>
**Cukup seret PDF**<br>
Judul, penulis, dan jurnal terisi sendiri, lengkap dengan lampiran PDF akses terbuka.

</td>
</tr>
<tr>
<td valign="top">

<img src="assets/icons/write.svg" width="40" alt=""><br>
**Tulis di tempat Anda membaca**<br>
Tata letak tersusun selagi menulis, ketik <code>[@</code> untuk menyitasi, tanpa memasang LaTeX.

</td>
<td valign="top">

<img src="assets/icons/rankings.svg" width="40" alt=""><br>
**Peringkat jurnal sekilas lihat**<br>
CAS, JCR, impact factor, CCF, dan CSSCI di kolom tersendiri, secara offline.

</td>
<td valign="top">

<img src="assets/icons/cite.svg" width="40" alt=""><br>
**Sitasi di Word dan WPS**<br>
10.000+ gaya, termasuk GB/T 7714—2025 dan 287 gaya Tiongkok.

</td>
</tr>
</table>

<br>

## Dibuat untuk agen AI

OniScholar dirancang untuk pustaka yang dipakai bersama oleh manusia dan agen. Codex, Claude Code, WorkBuddy, Doubao, DeepSeek Harness, dan agen lain bisa mencari referensi, membaca teks lengkap, menulis catatan, menata koleksi, menyisipkan sitasi ke naskah, dan menata letaknya menjadi PDF.

<img src="assets/architecture.png" alt="Cara OniScholar bekerja dengan agen AI" width="100%">

- **Pustaka berupa folder**: satu file Markdown per referensi, dengan metadata di bagian atas serta catatan dan sorotan di bawahnya. File `AGENTS.md` di folder utama menjelaskan formatnya kepada agen. Saat agen menulis kutipan beserta nomor halamannya ke dalam catatan, bagian itu disorot di PDF.
- **Baris perintah `oni`**: impor, baca teks lengkap halaman demi halaman, cari, susun daftar pustaka, serta periksa dan tata letak naskah, dengan keluaran JSON terstruktur. Hanya terhubung ke aplikasi yang berjalan di komputer yang sama.
- **Skill onischolar**: menjabarkan alur kerja dan aturan pembuktian. Setiap klaim menyebutkan sumbernya, sampai ke halaman PDF bila teks lengkap tersedia, dan setiap daftar pustaka berasal dari pustaka Anda.
- **Semua perubahan bisa diurungkan**: setiap suntingan pada referensi atau naskah tersimpan sebagai versi, dan item yang dihapus masuk ke tempat sampah.

Kirim baris ini ke agen Anda, dan agen akan memasang Skill-nya sendiri:

```text
Install the onischolar Skill from https://onischolar.com/skills/onischolar/install.md
```

Lalu minta, misalnya:

> Cari artikel tentang Transformer di pustaka saya, baca sampai tuntas, lalu tulis metode inti tiap artikel di catatannya.

<br>

## Pindah dari Zotero, EndNote, Mendeley, atau NoteExpress

OniScholar mencakup semua kemampuan Zotero versi gratis, dan pindahnya hanya beberapa menit.

<img src="assets/migrate.png" alt="Pindah dari empat aplikasi manajemen referensi ke OniScholar" width="100%">

- **Seluruh pustaka Zotero dalam satu langkah**: pilih **Add → Migrate from Zotero**, dan item, koleksi, tag, catatan, sorotan dan anotasi PDF, serta lampiran PDF ikut pindah. Zotero boleh tetap terbuka dan datanya tidak berubah. Jika dijalankan lagi nanti, hanya item baru yang ditambahkan.
- **Dokumen Word yang dimulai dengan Zotero**: pilih **Import Zotero** di tab OniScholar, lalu OniScholar mengambil alih sitasi dan daftar pustakanya.
- **EndNote, Mendeley, dan NoteExpress**: ekspor ke RIS atau BibTeX lalu impor, duplikat otomatis dilewati, kemudian impor folder berisi PDF Anda.

Petunjuk langkah demi langkah untuk tiap aplikasi ada di [panduan migrasi](https://onischolar.com/desktop/migrate).

<br>

## Seret PDF, referensi pun jadi

- **Data terisi sendiri**: OniScholar membaca DOI, arXiv ID, ISBN, atau PMID di dalam PDF lalu melengkapi judul, penulis, dan jurnal. PDF tanpa pengenal dikenali di cloud saat Anda sudah masuk. File asli tetap utuh.
- **Impor satu folder sekaligus**, tambahkan lewat DOI, arXiv ID, ISBN, PMID, atau ADS bibcode, atau impor BibTeX, RIS, dan Zotero RDF.
- **PDF akses terbuka terlampir**, dan satu klik mencarikan teks lengkap untuk referensi yang belum memilikinya.
- **Simpan dari Chrome dan Safari** dengan satu klik selagi membaca.
- **Koleksi, tag, dan penggabungan duplikat**, dengan semua kolom data bisa diedit.

<br>

## Pustaka dan tulisan Anda dalam satu aplikasi

Tak perlu lagi bolak-balik antara aplikasi referensi, Word, dan Overleaf. Tulis dalam Markdown dan lihat PDF hasil tata letaknya di samping selagi mengetik. Pratinjau itulah file yang Anda ekspor.

<img src="assets/writer.png" alt="Tampilan menulis dengan pratinjau PDF hasil tata letak" width="100%">

- **Ketik `[@` untuk menyitasi**: **Related to this paragraph** menyarankan sorotan yang Anda buat di PDF, siap disisipkan beserta nomor halaman
- **Persamaan, tabel, catatan kaki, dan gambar**, ditambah teorema, algoritma, dan subgambar: persamaan dengan notasi LaTeX, penomoran otomatis, dan daftar isi yang dibuat otomatis
- **Pratinjau yang selalu mengikuti**: diperbarui begitu Anda berhenti mengetik; klik sitasi atau gambar untuk melompat ke sana, dan klik ganda paragraf untuk kembali ke barisnya di editor
- **Ganti template dalam satu klik**: tesis berbahasa Mandarin, IEEE Transactions, makalah NeurIPS dengan blind review, artikel umum, APA 7, dan MLA 9 sudah tersedia; file sumber dan panduan membuat template sendiri ada di [onischolar/templates](https://github.com/onischolar/templates)
- **Pemeriksaan sitasi dan diagnostik tata letak**: referensi yang hilang dan sitasi tak dikenal didaftar satu per satu, masing-masing satu klik ke barisnya
- **Naskah berupa file `.md` biasa** yang bisa dibuka di editor apa pun atau disimpan di Git

<br>

## Literatur Tiongkok, langsung siap pakai

- **Simpan dari CNKI**: ekstensi browser mendukung CNKI, menyimpan satu artikel atau sejumlah hasil pencarian pilihan dengan judul, penulis, abstrak, dan kata kunci lengkap dalam bahasa Mandarin
- **GB/T 7714—2025**: masing-masing tiga gaya untuk edisi 2025 dan 2015 sudah tersedia dan berfungsi offline; naskah baru memakai gaya numerik 2025 secara default
- **287 gaya untuk jurnal dan tesis Tiongkok**, ditambah template tesis berbahasa Mandarin

<br>

## Peringkat jurnal dan impact factor

Lihat peringkat tiap jurnal langsung di daftar referensi, tanpa mencarinya artikel demi artikel.

<img src="assets/rankings.png" alt="Peringkat jurnal di daftar referensi" width="100%">

Mendukung kuartil CAS dan jurnal Top, kuartil JCR, impact factor, CCF, PKU Core, CSSCI, dan CSCD. Peringkat punya kolom dan filter sendiri, dan datanya tersimpan di komputer Anda sehingga berfungsi offline.

<br>

## Baca dan terjemahkan

<img src="assets/reader.png" alt="Pembaca PDF dengan sorotan dan catatan" width="100%">

- **Sorotan dan catatan tetap tertaut ke halamannya** dan terkumpul di catatan tiap referensi
- **Tanya PDF apa pun**: jawabannya mencantumkan halaman
- **Terjemahkan** teks pilihan, kalimat, atau paragraf
- **Pakai API sendiri**: layanan dan paket coding berformat OpenAI dan Claude

<br>

## Sitasi di Word dan WPS

Jika Word atau WPS Writer terpasang, OniScholar otomatis menambahkan tabnya saat dijalankan. Tak ada yang perlu diatur.

- **10.000+ gaya sitasi**, ditambah gaya CSL apa pun, bisa diganti kapan saja
- **Perbarui dalam satu klik** semua sitasi dan daftar pustaka
- **Peringatan retraksi**: referensi yang ditandai ditarik atau mendapat expression of concern didaftar sebelum pembaruan
- **Keep Text**: bagikan ke orang yang tidak memakai OniScholar dengan mengubah sitasi menjadi teks biasa

<br>

## Sinkronisasi dan cadangan

- Referensi, koleksi, tag, catatan, dan anotasi tersinkron di semua komputer Anda
- Pencadangan harian, menyimpan 7 salinan harian dan 4 salinan mingguan terakhir
- Pembaruan terpasang sendiri di latar belakang

<br>

## Unduh

| Sistem | Persyaratan | Unduhan |
|---|---|---|
| <img src="https://img.shields.io/badge/macOS-0E1220?style=flat-square&logo=apple&logoColor=white" alt="macOS" align="center"> | macOS 13 atau lebih baru, Apple silicon dan Intel | [onischolar.com](https://onischolar.com/desktop) |
| <img src="https://img.shields.io/badge/Windows-0E1220?style=flat-square&logo=windows&logoColor=white" alt="Windows" align="center"> | Windows 10 atau 11, 64-bit | [onischolar.com](https://onischolar.com/desktop) |

Unduh versi terbaru dari [onischolar.com](https://onischolar.com/desktop); aplikasi memperbarui dirinya di latar belakang.

<br>

## Komunitas

- [**Issues**](https://github.com/onischolar/onischolar/issues/new/choose): laporan bug dan permintaan fitur
- [**Discussions**](https://github.com/onischolar/onischolar/discussions): tanya jawab, tips, dan pamer karya
- [**templates**](https://github.com/onischolar/templates): template tata letak untuk tesis, jurnal, dan tugas kuliah
- [**skills**](https://github.com/onischolar/skills): skill dan alur kerja untuk agen AI

Template dan skill buatan komunitas terdaftar di [`community-templates.json`](community-templates.json) dan [`community-skills.json`](community-skills.json); lihat [panduan kontribusi](CONTRIBUTING.md) untuk menambahkan milik Anda. Untuk urusan akun, paket, dan faktur, kirim email ke [support@onischolar.com](mailto:support@onischolar.com).

<br>

<div align="center">
<sub>© BunnyLabs LLC · OniScholar and the OniScholar logo are trademarks of BunnyLabs LLC</sub>
</div>
