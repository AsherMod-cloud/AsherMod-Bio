# Changelog

> **Catatan:** Changelog ini mulai aktif dipelihara sejak **14 Agustus 2026**. Perubahan sebelum tanggal tersebut tidak tercatat secara rinci.

## [2.0.0] - 25 Desember 2026

Redesign visual total "Midnight Blueprint" dengan Asher-Save sebagai referensi utama arah desain.

### Added

- Menambahkan CTA eksternal **Emulator Games ID** menuju `https://emuzone.my.id` pada halaman utama.
- Menambahkan visual accent ungu khusus untuk CTA Emulator Games ID agar dapat dibedakan dari channel WhatsApp dan Referral Shortlink.

- Section **About Me** (AsherMod sebagai Independent Developer & Digital Creator) dengan chip Areas of Focus dan Technologies.
- Section **Projects** dengan filter kategori: Main Project, Tools & Applications, Side Projects, dan Experiments.
- Project **am-linkgen** di Side Projects (`https://am-linkgen.pages.dev`) — project pertama AsherMod, tools unlock premium Alight Motion via inject ke API resmi.
- Tags pada kartu Asher-Save (Downloader, TikTok, Instagram, Facebook, X, Side Project).
- Design system v2 di `design-system/ashermod-bio-link/MASTER.md` (dan `MASTER-v2.md`).
- Referral **Move2link** (`https://move2link.com/ref?id=f85429ee30566cdc`) menggantikan Snacklink di `referral.html`, termasuk JSON-LD dan `REFERRALS[]`.

### Changed

- Redesign total `index.html` dan `referral.html`: dark-first, aksen biru `#2563EB` + violet `#8B5CF6`, tipografi Inter tunggal, sticky header, hero 2-kolom dengan profile card, showcase project, dan link rows dengan roundel — token diadaptasi dari Asher-Save.
- Referral Snacklink diganti Move2link dengan deskripsi CPM hingga $8 dan payout PayPal/Binance Pay/DANA (min. $5).
- Penyempurnaan ukuran mobile: gutter diperlebar, container dibatasi 920px, padding kartu/link/profile diperkecil, avatar 80px, touch target tetap ≥44px.

### Fixed

- Menambah breathing room pada layout mobile agar konten tidak terasa menempel ke tepi layar.
- Menyamakan gutter halaman utama dan referral dengan spacing v2 serta safe-area padding untuk perangkat bernotch.
- Menambah jarak vertikal hero dan section agar hierarchy visual lebih tenang dan tidak terlalu padat.
- Mempertahankan gutter 20px bahkan pada layar di bawah 400px agar layout tidak kembali terasa mepet.
- Mengurangi density card project: padding, icon roundel, ukuran teks, jarak tag, dan jarak CTA dibuat lebih compact agar informasi lebih nyaman dipindai di layar mobile.
- Merapikan link rows, donation tiles, dan referral cards agar proporsinya tidak terasa terlalu besar dibanding viewport.

- Memperbaiki deteksi `lite-mode` yang sebelumnya menganggap **PWA standalone** sebagai WebView, sehingga background smoke & particle tidak muncul saat aplikasi diinstall dari Chrome.
- Menambahkan deteksi `isStandalone` melalui tiga metode: `matchMedia('(display-mode: standalone)')`, `navigator.standalone`, dan `document.referrer.includes('android-app://')`.
- Menggabungkan deteksi **low-memory** dengan `navigator.hardwareConcurrency` (RAM ≤ 2GB **dan** CPU ≤ 2 core) agar perangkat dengan RAM 2GB namun CPU 4-core tidak lagi masuk `lite-mode` secara keliru.

### Removed

- Background partikel, lapisan smoke, dan noise overlay.
- Animasi ring/glow avatar, efek shine pada link, typing animation bio, tombol FAB scroll-top, dan font Space Grotesk.

## [1.1.1] - 2 Oktober 2026

### Changed

- Mengubah label **Support Me** menjadi **Donate Me**.
- Mengubah link WhatsApp (`https://wa.me/6283872646423`) menjadi (`https://wa.me/Asher_Mod`).
- Mengembalikan link **Feedback & Request** pada halaman utama.
- Menghapus CTA/section **AsherMod Bypass** dari halaman utama.
- Mempertahankan label **Donate Me** dan konfigurasi installable PWA.
- Memperbaiki JSON-LD dan menyelaraskan metadata SEO dengan navigasi yang sedang aktif.

## [1.1.0] - 1 Oktober 2026

Pembaruan navigasi kontak dan konsolidasi paket rilis setelah audit perubahan manual pada halaman 404.

### Changed

- Menghapus menu **Feedback & Request** dari halaman utama.
- Menghapus CTA **AsherMod Bypass** dari halaman utama sesuai struktur navigasi terbaru.
- Menambahkan ikon inline SVG dan accent biru khusus untuk link Contact agar tetap konsisten dengan tema Dark/Blue.
- Memperbarui deskripsi SEO, Open Graph, Twitter Card, JSON-LD, dan Web Manifest agar mencerminkan navigasi referral dan kontak terbaru.
- Mempertahankan `referral.html`, fallback **Segera Hadir**, `404.html`, sitemap, robots, dan verifikasi Google Search Console.

### Fixed

- Menghilangkan referensi CSS dan markup yang tidak lagi dipakai untuk menu Bypass.
- Menambahkan `SEO-GUIDE.md` ke paket rilis agar prosedur verifikasi URL Prefix dan sitemap terdokumentasi bersama proyek.

## [1.0.0] - 11 September 2026

Rilis stabil pertama project bio link AsherMod setelah penambahan fitur referral, CTA AsherMod Bypass, dan optimasi SEO.

### Added 

- Menambahkan CTA eksternal **AsherMod Bypass** menuju `https://ashermod-bypass.pages.dev` pada halaman utama.
- Menambahkan halaman `referral.html` dengan tiga referral shortlink: Safelinku, Adsafelink, dan Snacklink.
- Menambahkan fallback otomatis **Segera Hadir** ketika URL referral dikosongkan.
- Menambahkan theme toggle pada referral page yang mengikuti nilai `asher-theme` dari halaman utama.
- Menambahkan halaman **`404.html`** dengan tema visual yang konsisten dengan halaman utama (Space Grotesk + Inter, gradient background, noise overlay, animated glow).
- Menambahkan theme toggle pada halaman 404 yang sinkron dengan `asher-theme` di `localStorage`.
- Menambahkan dua tombol navigasi pada halaman 404: **Kembali ke Beranda** dan **Lihat Referral**.
- Menambahkan dukungan `lite-mode` pada halaman 404 untuk WebView/1DM/low-end device.
- Menambahkan dukungan `prefers-reduced-motion` pada halaman 404.
- Menambahkan script anti long-press (`contextmenu` blocker) pada avatar container di halaman utama.

### Changed

- Menambahkan visual accent khusus untuk CTA Bypass dan Referral Shortlink agar dapat dibedakan dari link komunitas biasa.
- Menambahkan link internal `/referral.html` pada daftar link utama.
- Mengubah halaman `referral.html` dari daftar shortlink sederhana menjadi halaman promosi platform penghasil uang yang direkomendasikan AsherMod.
- Menambahkan tagline, deskripsi, dan daftar benefit pada setiap platform referral agar manfaat masing-masing layanan lebih jelas sebelum pengguna membuka link.
- Mengubah CTA referral menjadi tombol khusus **Coba [Platform] →** agar lebih sesuai dengan fungsi halaman promosi.
- Menambahkan blok informasi di bagian bawah yang menjelaskan bahwa link pada halaman merupakan **Referral Link** dan penggunaannya membantu mendukung pengembangan project AsherMod.
- Menambahkan atribut `rel="sponsored noopener noreferrer"` pada link referral.
- Mengubah title halaman utama menjadi **AsherMod — Bio Link** agar identitas halaman lebih ringkas dan fokus.
- Mengganti favicon halaman utama menggunakan **profile image AsherMod**.
- Memperbarui Apple Touch Icon agar menggunakan profile image yang sama.
- Menggunakan `profile.jpg` sebagai profile image untuk favicon dan metadata Open Graph/Twitter pada halaman terkait.
- Menyempurnakan theme toggle pada `referral.html` agar identik dengan `index.html` (ikon SVG sun/moon, animasi rotasi, dan transisi bounce).
- Mengganti hero section `referral.html` menjadi **AsherMod Referral** dengan deskripsi promosi platform penghasilan tambahan.
- Menambahkan anti long-press (`-webkit-touch-callout`, `-webkit-user-drag`, `draggable="false"`, `oncontextmenu`) pada avatar dan gambar profil di halaman utama untuk mencegah munculnya menu "Simpan Gambar" saat ditekan lama.
- Menambahkan `user-select: none` secara global pada `index.html` dengan pengecualian untuk elemen yang perlu tetap bisa disalin (`.dana-number`, `.profile-bio`, `.footer-url`).
- Menonaktifkan tap highlight biru (`-webkit-tap-highlight-color: transparent`) pada seluruh elemen interaktif di `index.html` dan `referral.html`.

### SEO

- Menambahkan meta description, robots directive, canonical URL, locale, Open Graph image metadata, Twitter Card image metadata, favicon JPEG, dan Apple touch icon pada halaman utama.
- Menambahkan meta description, robots directive, canonical URL, Open Graph/Twitter metadata, dan JSON-LD WebPage + ItemList pada `referral.html`.
- Menambahkan JSON-LD ProfilePage + Person dengan `sameAs` untuk channel resmi pada `index.html`.
- Menambahkan `sitemap.xml` untuk halaman publik utama dan referral.
- Menambahkan `robots.txt` dengan referensi sitemap serta pengecualian untuk halaman AsherGo dan file dokumentasi.
- Menetapkan `AsherGo.html` sebagai `noindex, nofollow` karena merupakan secret mini game, bukan landing page SEO.
- Menetapkan `404.html` sebagai `noindex, follow` agar tidak terindeks namun tetap mengikuti link di dalamnya.
- Memperbarui meta title dan description pada `referral.html` menjadi **AsherMod Referral** dengan deskripsi yang berfokus pada penghasilan tambahan dari aktivitas online.
- Menambahkan meta tag `google-site-verification` untuk property URL Prefix `https://asher-mod-bio.pages.dev/`.
- Memperbarui `SEO-GUIDE.md` dengan alur verifikasi URL Prefix dan troubleshooting error pengambilan sitemap pada Search Console.