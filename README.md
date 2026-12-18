# NotaLaundry

**Nota digital + papan status cucian untuk usaha laundry kiloan.**
Satu file HTML, jalan tanpa internet, tanpa install, tanpa akun.

[**Coba langsung di browser →**](https://fathurrizqi17072017.github.io/notalaundry/)

![Tampilan NotaLaundry — form transaksi dan preview nota](screenshot.png)

## Masalah yang dipecahkan

Pemilik laundry kiloan biasanya masih pakai buku tulis. Akibatnya:

- Pelanggan telepon/chat **"cucian saya sudah selesai belum?"** → pemilik harus buka buku dan cari satu-satu
- Nota ditulis manual → salah hitung berat × harga, salah total
- Tidak ada rekap: berapa omzet hari ini, berapa cucian yang belum diambil, berapa yang belum dibayar

Aplikasi ini menyelesaikan tiga hal itu dalam satu file yang bisa dikirim lewat WhatsApp.

## Fitur

| Fitur | Keterangan |
|---|---|
| **Nota otomatis** | Pilih layanan, isi berat (kg) / jumlah (pcs), total & diskon terhitung sendiri |
| **Layanan Express** | Centang → tambah persentase (default 50%), estimasi selesai jadi lebih cepat |
| **DP / sisa bayar** | Pelanggan bayar sebagian? Nota menampilkan DP dan sisa yang harus dibayar |
| **Estimasi selesai** | Terhitung otomatis dari lama proses (diatur di Pengaturan) |
| **Nomor nota berurutan** | `LD-YYMMDD-###` per hari, tidak akan bentrok |
| **Papan status 3 tahap** | Diproses → Siap diambil → Sudah diambil |
| **Kirim WA "cucian selesai"** | Satu klik → WhatsApp terbuka dengan pesan siap kirim (nomor 08… otomatis jadi 62…) |
| **Tandai lunas** | Status pembayaran terpisah dari status pengerjaan |
| **Edit transaksi** | Salah input berat? Edit, nomor nota & status tidak berubah |
| **Cetak / simpan PDF** | CSS print khusus — yang tercetak hanya notanya |
| **Riwayat + rekap** | Omzet hari ini, jumlah cucian diproses, siap diambil, total belum lunas |
| **Export CSV** | Buka di Excel / Google Sheets |
| **Cadangan & pulihkan** | Unduh `.json`, pulihkan di perangkat lain |
| **Pengaturan layanan** | Nama layanan, harga, satuan (kg/pcs) bisa diubah pemilik sendiri |
| **Mode gelap** | Toggle di header, tersimpan di perangkat; nota tetap putih (kertas) |
| **Animasi halus** | Indikator tab geser, total count-up, kartu masuk & kedip saat status berubah |
| **Pintasan** | `Ctrl/Cmd + Enter` simpan, `Esc` batal edit; fokus keyboard diberi ring |

![Tampilan Daftar Cucian — papan status dan aksi per kartu](screenshot-daftar.png)

![Mode gelap NotaLaundry](screenshot-gelap.png)

## Cara pakai

1. Buka [`index.html`](index.html) — dobel klik, atau lewat link demo di atas
2. Tab **Pengaturan** → isi nama laundry, alamat, jam buka, daftar layanan & harga → Simpan
3. Tab **Cucian Baru** → isi pelanggan, pilih layanan, simpan & cetak
4. Tab **Daftar Cucian** → tandai selesai → kirim WA → tandai diambil

Panduan untuk pemilik laundry (bahasa non-teknis) ada di file `PANDUAN-PEMBELI.md` di repo produk, bukan di repo ini.

## Keputusan teknis

- **Satu file, tanpa dependensi, tanpa build step.** Pemilik laundry tidak akan menjalankan `npm install`. Semua HTML + CSS + JS dalam satu file.
- **"Kok di GitHub bahasanya cuma HTML?"** GitHub (Linguist) menghitung byte per file berdasarkan ekstensi. Karena `<style>` dan `<script>` ada di dalam `index.html`, semuanya dihitung sebagai HTML — bukan berarti CSS/JS-nya kosong. Memecahnya jadi `style.css` + `app.js` akan mempercantik grafik bahasa tapi menghilangkan inti produknya: satu file yang bisa dikirim lewat WhatsApp.
- **Tanpa framework.** Ini urusan form, tabel, dan state lokal — vanilla JS cukup, dan ukurannya jadi ~59 KB untuk seluruh aplikasi.
- **Progressive enhancement.** Animasi & tema datang dari satu `<script>`/CSS tambahan yang tidak menyentuh logika inti; kalau JS-nya dimatikan, form dan nota tetap jalan. Semua animasi tunduk pada `prefers-reduced-motion`.
- **Data di `localStorage`** dengan kunci ber-namespace (`ld_toko`, `ld_svc`, `ld_trx`), dibungkus `try/catch`. Karena data hanya ada di perangkat pengguna, aplikasi wajib punya **cadangan/pulihkan** — dan itu fitur, bukan pelengkap.
- **Print hanya notanya.** `body * { visibility: hidden }` lalu `#nota, #nota * { visibility: visible }` + `position: absolute` — tidak memakai `display: none` karena merusak layout cetak.
- **Mobile-first untuk layar sempit.** Baris layanan yang tadinya 5 kolom di 390px bikin `<select>` menyusut jadi ikon panah doang (nama layanan hilang). Diperbaiki dengan CSS Grid areas: baris 1 = dropdown selebar penuh + tombol hapus, baris 2 = qty | harga | subtotal. Input juga dipaksa `font-size: 16px` supaya iOS tidak auto-zoom saat mengetik.
- **Target sentuh di mobile ≥ 36–40 px** dan `font-size: 16px` di input — plus header dua baris: tab dapat satu baris penuh, tombol tema di kanan.
- **Status pengerjaan ≠ status pembayaran.** Cucian bisa "sudah diambil" tapi "belum lunas" — dua badge terpisah, dan statistik piutang dihitung dari semua baris yang `sisa > 0`.

## Batasan

- Data tersimpan per perangkat + per browser. Tidak ada sinkronisasi antar HP (butuh server).
- Belum ada login / multi-pengguna.
- Nomor nota dihitung dari jumlah transaksi di tanggal itu — kalau transaksi dihapus, nomor bisa terpakai ulang.

## English summary

NotaLaundry is a single-file, offline laundry receipt and job-status app for small Indonesian laundry businesses. It replaces a paper notebook with an auto-calculating receipt, a three-stage job board, one-click WhatsApp "your laundry is ready" messages, daily revenue stats, and JSON backup/restore — all in one HTML file with no dependencies, no build step, and no server.

## Lisensi

MIT © 2026 Fathur Rizqi
