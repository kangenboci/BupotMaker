# 📊 Generator & Dashboard Pajak Coretax DJP (BP21 & BPMP)

Alat bantu otomatis berbasis Google Sheets untuk mengolah data pemotongan pajak **BP21** dan **BPMP** ke format **XML Coretax DJP**, lengkap dengan validasi **Master Pegawai**, pemetaan **PTKP otomatis**, dan **Dashboard Tahunan**.

---

## ✨ Fitur Utama
- Upload & mapping kolom file Excel mentah (penghasilan bruto & pajak).
- Pemetaan otomatis status PTKP (`TK/0` – `TK/3`, `K/0` – `K/3`).
- Validasi & perapihan Master Pegawai (NPWP, ID TKU, deteksi duplikat).
- Log unggahan dengan catatan error (NIP, NPWP, tarif).
- Ekspor file **XML BP21Bulk & BPMPBulk** sesuai skema Coretax.

---

## 🛠️ Tutorial Pemasangan Versi Gratis (Google Sheets Sidebar)

1. **Salin Template Spreadsheet**
   - Buka link Template Google Sheets Gratis *https://docs.google.com/spreadsheets/d/1LmxbyO3A9HSYg1_HLXtNo18onRf3JHkvgXHWZUH3KD8/edit?usp=sharing*.
   - Klik menu **File → Make a copy (Buat salinan)** lalu simpan ke Google Drive kamu.

2. **Buka & Beri Izin Akses (Pertama Kali)**
   - Refresh halaman spreadsheet salinan kamu.
   - Klik menu **Pajak Coretax → Buka Sidebar** di bagian atas.
   - Saat muncul jendela *Authorization Required*:
     1. Klik **OK / Continue** → pilih akun Google kamu.
     2. Klik **Advanced (Lanjutan)** → klik **Go to ... (unsafe)**.
     3. Klik **Allow (Izinkan)**.

3. **Lengkapi Master Pegawai**
   - Masukkan data pegawai pada sheet `Master_Pegawai`.
   - Buka Sidebar lalu klik tombol **Rapikan Master Pegawai** untuk melengkapi NPWP, ID TKU, PTKP default, dan menandai data duplikat.

4. **Upload Data & Export XML**
   - Unggah file Excel bulanan melalui Sidebar, lalu cek **Log Upload** jika ada peringatan data.
   - Jalankan **Generate Laporan** dan unduh file **XML** untuk diunggah ke portal Coretax DJP.

*(Catatan: Untuk update fitur terbaru, cukup perbarui nomor versi pada menu **Extensions → Apps Script → Libraries → PajakLib → Save**.)*

---

## 💎 Versi PRO (Web UI Standalone)

Ingin pengalaman yang lebih cepat dan nyaman tanpa perlu membuka Google Sheets?  
**Versi PRO** hadir sebagai **Web UI Dashboard modern** yang terhubung langsung ke spreadsheet Anda.

- **Fleksibel soal Spreadsheet:** Anda bisa menggunakan **spreadsheet Anda sendiri**, atau **kami buatkan spreadsheet siap pakai** dari nol.
- **Semua dikelola dari browser:** Upload Excel, edit/tambah/hapus Master Pegawai, atur skema XML, hingga filter tanggal & download XML instan dalam satu tampilan web.

> 📩 **Ingin mencoba atau mendapatkan akses Versi PRO?**  
> Hubungi developer melalui *(Email / WhatsApp / Link kamu)*.

---

## ⚠️ Disclaimer
Alat ini dibuat untuk membantu administrasi perpajakan. Selalu periksa kembali hasil file XML sebelum diunggah ke portal resmi Coretax DJP.
