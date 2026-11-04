# Muhammad Muflih Nasaruddin — Portfolio Website (2026)

## Isi paket
- `index.html` — kode website lengkap (HTML, CSS, JavaScript).
- `assets/` — foto formal terbaru, 32 foto/dokumentasi kegiatan, pratinjau evidence yang disamarkan, ilustrasi proyek berbasis sumber, bukti penghargaan institusional, dan file musik ambient orisinal.
- Website statis tanpa build step, database, atau npm.

## Cara membuka di VS Code
1. Ekstrak seluruh isi ZIP ke SATU folder proyek.
2. Pastikan `index.html` dan `assets/` berada di tingkat folder yang sama.
3. Buka folder proyek tersebut di VS Code (File > Open Folder).
4. Jalankan `index.html` melalui ekstensi Live Server (Open with Live Server).
5. Periksa bahwa foto utama, gallery, modal, filter, EN/ID, audio, dan menu mobile berfungsi.
6. Setelah pengujian lokal selesai, deploy folder proyek ke Vercel/GitHub sebagai static site.

JANGAN memindahkan `index.html` sendirian. Gambar dan musik harus tetap berada di subfolder `assets/`.

## Struktur menu
About > Education > Experience > Impact > Projects > Awards > Tools > Certifications > Committee > Gallery > Contact

## Bukti dan interpretasi
- 25 experience entries dengan bullet points dan tautan silang evidence.
- 32 galeri dokumentasi foto; bukan 32 sertifikat atau 32 posisi kerja.
- 8 projects, termasuk IEEE, PKM-GFT, PPKO, Talentiv Excel, YEC, Digital Marketing dan kewirausahaan.
- 5 professional learning credentials; 16 pratinjau dokumen kegiatan, asisten lab, atau pengalaman.
- Dalam Impact KBMS, sumber empat spreadsheet tahunan diperiksa: 238 (2022), 79 (2023), 171 (2024), 220 (2025) baris, total 708 **record rows**.
  Data tersebut mempunyai pengulangan nama, sehingga 708 BUKAN jumlah individu unik tervalidasi.
- Publikasi IEEE merupakan paper prosiding konferensi, bukan publikasi journal GIQ.
- Usulan PKM-GFT dan PPKO diberi label proposal, bukan produk siap pakai atau dampak lapangan.
- Angka administrasi DJP dan data CariKosKu tidak disamakan dengan keputusan pajak, hasil bisnis, atau transaksi.

## Perlindungan data
Pratinjau PDF/sertifikat dibuat dari dokumen sumber dengan isi detail diburamkan/ditutup.
Paket tidak menyertakan ijazah/transkrip asli, laporan internal DJP, database mahasiswa/mitra, buku kerja
yang memuat data pihak ketiga, atau salinan lengkap proposal proyek. Pratinjau bertanda
'redacted preview' bukan pengganti dokumen aslinya.

Jika nantinya ingin mempublikasikan PDF lengkap, buat salinan tersanitasi dan tinjau identitas,
nomor dokumen, email, tanda tangan, stempel, metadata, dan izin publikasi sebelum menambah link.

## Musik
`assets/ambient-original.mp3` adalah audio ambient pendek yang dibuat secara orisinal
untuk portofolio ini. Klik tombol ♫ untuk memutarnya. Browser tidak mengizinkan autoplay
bersuara sebelum interaksi pengguna; karena itu audio baru diputar setelah tombol diklik.

## Logo tools
Logo memakai Simple Icons CDN dan fallback Google favicon. Jika layanan logo tidak tersedia,
website menampilkan monogram alat, sehingga kartu tetap berfungsi. Koneksi Internet diperlukan
untuk memuat logo pihak ketiga dan Google Fonts, bukan untuk foto/evidence lokal.

## Pemeriksaan teknis yang sudah dilakukan
- Node.js `--check` untuk dua skrip: lolos.
- Chromium/Playwright viewport 390, 768, 1440 px: tidak ada JavaScript page errors.
- Tiap viewport: 25 Experience, 8 Projects, 5 Awards, 32 Gallery photos, 5 professional credentials,
  16 committee/evidence cards terbentuk.
- Foto utama muncul, pin lokasi muncul, tidak ada horizontal overflow, `DJP` ditemukan oleh pencarian.
- Quick Contact memunculkan 6 tautan; slider akademik, project modal, gallery modal, EN/ID,
  dan tombol audio sudah diuji.
- Aset lokal yang dirujuk diperiksa ada di paket.

## Batas pemeriksaan
Pengujian dilakukan dengan Chromium headless memakai penyajian aset lokal (browser sandbox).
Tidak menggantikan QA akhir di perangkat dan koneksi pengguna. Tautan eksternal dan ketersediaan
logo pihak ketiga bisa berubah, sehingga tetap cek setelah deploy di Vercel.

## Saran sebelum publikasi
- Tinjau ulang tiap foto kelompok untuk memastikan izin/kenyamanan pihak terkait.
- Tinjau semua klaim angka dalam Experience/Impact terhadap CV final.
- Uji tombol eksternal dan tampilan pada perangkatmu sendiri.


## Update November 2026
- Header navigation: scrollable pill-style buttons and active state.
- Upbeat original instrumental audio: `assets/upbeat-original.wav`; click the music button to start playback. Browser autoplay restrictions still apply.
- Impact: four extra visual panels, including KBMS 2022–2025 (238/79/171/220 spreadsheet rows), DJP, CariKosKu, and Big Data Lab.
- Hero: the major button, three academic evidence thumbnails and rotating academic slide are now in one card.
- Use the complete folder, not just `index.html`. Keep the `assets` folder next to it.
- Original records are not included in this public website package; document images are redacted previews.
