# Surat Kuasa Khusus - MVP

Aplikasi web lokal untuk menyimpan data advokat, klien, menyusun uraian perkara dan objek/permasalahan, memilih hak dan wewenang, membuat preview, menyimpan arsip, dan mencetak/menyimpan PDF melalui dialog cetak browser.

## Menjalankan di localhost

Persyaratan: Python 3 atau Node.js, serta browser modern.

Dengan Python:

```bash
cd surat-kuasa-mvp
python -m http.server 8000
```

Buka `http://localhost:8000`.

Dengan Node.js (opsional):

```bash
npx serve .
```

## Penyimpanan

Data disimpan menggunakan IndexedDB di browser, bukan di server. Gunakan browser dan alamat localhost yang sama agar database yang sama terbaca. Menghapus data situs/browser dapat menghapus data aplikasi.

## Cetak / PDF

Klik **Cetak / Simpan PDF**, lalu pilih **Save as PDF** pada dialog cetak browser.

## Catatan MVP

- Belum ada login, enkripsi database, backup/restore, sinkronisasi, ekspor DOCX, tanda tangan digital, atau migrasi data ke SQLite.
- Klausul hak dan wewenang adalah contoh awal, bukan opini hukum atau template final untuk semua jenis perkara. Tinjau dan sesuaikan dengan perkara serta instruksi pemberi kuasa.
- Hak substitusi ditampilkan sebagai placeholder yang harus diputuskan secara eksplisit.
- Untuk produksi dan distribusi APK, perlu adapter database SQLite melalui Capacitor serta proses migrasi data IndexedDB.
