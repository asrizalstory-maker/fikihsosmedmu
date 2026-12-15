[README.md](https://github.com/user-attachments/files/36399411/README.md)
# Bahan Ajar Interaktif: Media Sosial dan Fikih Informasi Muhammadiyah

Bahan ajar perkuliahan **Islam dan IPTEKS** (Bab XI) berbentuk satu halaman web interaktif. Mahasiswa dapat menjelajahi materi, membalik kartu, menjalankan simulasi tabayyun, dan mengerjakan kuis tanpa perlu instalasi apa pun.

## Fitur

- **9 tab materi**: tujuan, media sosial, kerangka fikih informasi, akhlak medsosiyah, maqasid syariah, dalil, simulasi, kuis, ringkasan.
- **Kartu balik** untuk lima larangan dalam Akhlak Medsosiyah.
- **Simulasi tabayyun** berupa studi kasus pesan berantai dengan umpan balik per langkah.
- **Kuis 5 soal** dengan penjelasan jawaban dan skor akhir.
- **Mode terang dan gelap**, responsif untuk ponsel, dan mendukung navigasi keyboard.
- Satu berkas HTML tanpa framework dan tanpa proses build.

## Struktur repositori

```
.
├── index.html   # seluruh halaman (HTML, CSS, JavaScript)
└── README.md
```

## Cara menjalankan

**Lokal:** unduh atau clone repositori ini, lalu buka `index.html` di peramban.

```bash
git clone https://github.com/<username>/<nama-repo>.git
cd <nama-repo>
# buka index.html di peramban
```

**GitHub Pages:**

1. Unggah `index.html` dan `README.md` ke cabang `main`.
2. Buka **Settings → Pages**.
3. Pada *Build and deployment*, pilih **Deploy from a branch**, cabang `main`, folder `/ (root)`, lalu **Save**.
4. Tunggu beberapa menit. Situs akan tersedia di `https://<username>.github.io/<nama-repo>/`.

## Kustomisasi

Semua konten berada di bagian `<script>` pada `index.html`:

| Bagian | Variabel |
|---|---|
| Dampak media sosial | `dm` |
| Kerangka fikih informasi | `fk` |
| Kartu akhlak medsosiyah | `fl` |
| Maqasid syariah | `mq` |
| Dalil tambahan | `dl` |
| Simulasi | `sim` |
| Soal kuis | `qz` |

Warna dan tema diatur lewat variabel CSS pada `:root`.

## Catatan

- Halaman memuat font dari Google Fonts. Tanpa internet, tampilan memakai font bawaan sistem.
- Penjelasan tiap asas universal dan contoh pada kartu akhlak merupakan rumusan penyusun. Silakan verifikasi dengan buku *Fikih Informasi* resmi Majelis Pustaka dan Informasi PP Muhammadiyah sebelum dipakai sebagai rujukan.
- Teks Arab hanya disertakan untuk QS. Al-Hujurat [49]:6. Periksa kembali sebelum dipakai di kelas.

## Sumber materi

- *Islam dan IPTEKS*, Bab XI: Media Sosial dan Fikih Informasi Muhammadiyah, hlm. 213–224.
- Setyawan, H. A. (2017). *Fikih Informasi di Era Media Sosial dalam Membangun Komunikasi Beretika.* Seminar Nasional FISIP Universitas Lampung, 18 Oktober 2017.
- Fatwa MUI No. 24 Tahun 2017 tentang Hukum dan Pedoman Bermuamalah melalui Media Sosial.

## Lisensi

Tentukan lisensi sesuai kebutuhan (misalnya CC BY-NC-SA 4.0 untuk materi ajar). Pastikan Anda memiliki hak atas materi sumber yang dirujuk.
