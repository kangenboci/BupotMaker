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

Kamu bisa memilih salah satu dari **2 cara** di bawah ini:

### Opsi A: Salin Template Spreadsheet *(Direkomendasikan — Paling Cepat)*
1. Buka link Template Google Sheets Gratis *https://docs.google.com/spreadsheets/d/1LmxbyO3A9HSYg1_HLXtNo18onRf3JHkvgXHWZUH3KD8/edit?usp=sharing*.
2. Klik menu **File → Make a copy (Buat salinan)** lalu simpan ke Google Drive kamu.
3. Lanjut ke langkah **Beri Izin Akses** di bawah.

### Opsi B: Pasang Manual (Jika Tidak Ingin Copy Template)
1. Buat **Google Sheets kosong baru** (atau buka spreadsheet kamu sendiri).
2. Klik menu **Extensions (Ekstensi) → Apps Script**.
3. **Tambahkan Library `PajakLib`:**
   - Di panel sebelah kiri, klik ikon **`+`** di samping menu **Libraries**.
   - Masukkan **Script ID** `PajakLib` berikut:
     ```text
     1MVi2aEkv_WNU6iByu2pDTBDoxSA03VskH_p9fVij63RH5srQPM3NF_WF
     ```
   - Klik **Look up**, pilih versi terbaru, pastikan **Identifier** tertulis **`PajakLib`**, lalu klik **Add**.
4. **Salin Kode `Code.gs`:**
   - Hapus isi default di file `Code.gs` pada editor Apps Script.
   - *Copy-paste* isi file `Code.gs` dari repository ini ke dalamnya, lalu tekan **`Ctrl + S`** (Save).
5. Tutup tab Apps Script dan **refresh** halaman Google Sheets kamu.

---

### Langkah Penggunaan (Setelah Opsi A atau B)

1. **Beri Izin Akses (Pertama Kali)**
   - Klik menu **Pajak Coretax → Buka Sidebar** di bagian atas spreadsheet.
   - Saat muncul jendela *Authorization Required*:
     1. Klik **OK / Continue** → pilih akun Google kamu.
     2. Klik **Advanced (Lanjutan)** → klik **Go to ... (unsafe)**.
     3. Klik **Allow (Izinkan)**.

2. **Lengkapi Master Pegawai**
   - Masukkan data pegawai pada sheet `Master_Pegawai`.
   - Buka Sidebar lalu klik tombol **Rapikan Master Pegawai** untuk melengkapi NPWP, ID TKU, PTKP default, dan menandai data duplikat.

3. **Upload Data & Export XML**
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
