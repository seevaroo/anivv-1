# Pages of Us — Anniversary Scrapbook

Buku kenangan (*scrapbook*) interaktif 20 halaman bertema romantis klasik (*maroon & cream*), lengkap dengan gembok sandi, efek membalik halaman 3D, pemutar musik vinyl, lightbox foto, serta fitur interaktif meniup lilin melalui mikrofon.

---

## Struktur Proyek

```text
├── index.html          # Struktur HTML utama
├── style.css           # Styling kustom, tema kertas, animasi buku 3D & lilin
├── script.js           # Konfigurasi (CONFIG), 20 halaman scrapbook & logika interaksi
├── assets/
│   ├── photos.js       # Daftar path, posisi fokus (pos), dan zoom foto per slide
│   ├── images/         # Folder foto per slide (kosong di repo template)
│   └── slide20/        # Folder 11 foto kolase hati Slide 20 (kosong di repo template)
└── music/              # Folder file lagu .mp3 untuk Slide 17 (kosong di repo template)
```

---

## Cara Menggunakan Template Ini

### 1. Menjalankan Secara Lokal
Karena proyek ini menggunakan Web Audio API (`getUserMedia` untuk fitur tiup lilin) dan aset lokal, jalankan melalui *local server*:

- **VS Code**: Klik kanan `index.html` → **Open with Live Server**
- **Python**:
  ```bash
  python -m http.server 8000
  ```
  Lalu buka `http://localhost:8000` di browser.

### 2. Mengubah Data Pasangan, Sandi & Tanggal
Buka `script.js` pada bagian `CONFIG`:
- `SECRET_PASSWORD`: Kata sandi pembuka gembok buku (default: `"1809"`).
- `PARTNER_1` & `PARTNER_2`: Nama, tanggal lahir, zodiak, hobi, hal favorit, dan kutipan.
- `SPECIAL_DATE`, `CALENDAR_MONTH`, `CALENDAR_DAY`: Tanggal spesial dan kalender di Slide 4 & Slide 14.

### 3. Mengisi Foto Sendiri
1. Masukkan foto ke folder masing-masing slide di `assets/images/` dan `assets/slide20/`.
2. Sesuaikan nama file pada `assets/photos.js`.
3. Untuk mengatur posisi fokus dan zoom foto agar tidak terpotong, gunakan format objek:
   ```js
   slide9: {
     strip1: { src: "./assets/images/slide9/moment2.png", pos: "50% 35%", zoom: 1.1 }
   }
   ```

### 4. Mengisi Lagu MP3 (Slide 17)
1. Masukkan file `.mp3` ke dalam folder `music/`.
2. Sesuaikan judul, artis, dan path `mp3` pada `CONFIG.SONGS` di `script.js`. Jika `mp3` dikosongkan (`""`) atau file belum ada, pemutar otomatis memakai melodi kotak musik bawaan.

---

## Alur Aplikasi (Flowchart)

```mermaid
flowchart TD
    A["Buka index.html"] --> B["Layar Gembok (Welcome Screen)"]
    B --> C{"Masukkan Sandi (Numpad / Keyboard)"}
    C -- "Salah" --> D["Animasi Goyang & Coba Lagi"]
    D --> C
    C -- "Benar" --> E["Gembok Terbuka + Kelopak & Sparkle"]
    E --> F["Scrapbook 20 Halaman (3D Page Curl)"]
    F --> G["Slide 1-16: Cerita, Foto, Kalender & Stiker"]
    F --> H["Slide 17: Vinyl Player (MP3 / Kotak Musik)"]
    F --> I["Slide 18: Surat & Doodle Kelinci"]
    F --> J["Slide 19: Tiup Lilin (Mikrofon / Klik Api)"]
    J --> K["Asap Putih + Konfeti + Pesan Harapan"]
    F --> L["Slide 20: Kolase Hati & Tombol Tutup Buku"]
    L --> M["Sampul Belakang (Year One)"]
    M -- "Buka Lagi" --> B
```

---

## Catatan Privasi & Hak Cipta
Foto pribadi di `assets/images/`, `assets/slide20/`, serta file audio di `music/` diabaikan oleh `.gitignore` sehingga tidak ikut ter-upload ke GitHub—tampilan di GitHub akan otomatis menampilkan *placeholder* kosong sebagai template.

© 2026 **Alvaro Raka Pratama (`seevaroo`)**. 
Dibuat untuk keperluan pribadi dan jika ingin menggunakan template ini harus izin terlebih dahulu melalui profil github saya.

