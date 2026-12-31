# 📊 Generator & Dashboard Pajak Coretax DJP (BP21 & BPMP)

Alat bantu otomatis untuk mengolah data pemotongan pajak **BP21** dan **BPMP** ke format **XML Coretax DJP** lengkap dengan validasi **Master Pegawai**, pemetaan **PTKP otomatis**, dan **Dashboard Tahunan** berbasis Google Sheets.

---

## ✨ Fitur Versi Gratis (Google Sheets Sidebar)
- Upload & mapping kolom file Excel mentah (penghasilan bruto & pajak).
- Pemetaan otomatis status PTKP (`TK/0` – `TK/3`, `K/0` – `K/3`).
- Validasi & perapihan Master Pegawai (NPWP, ID TKU, deteksi duplikat).
- Log unggahan dengan catatan error (NIP, NPWP, tarif).
- Ekspor file **XML BP21Bulk & BPMPBulk** sesuai skema Coretax.

## 🚀 Cara Menggunakan Versi Gratis
1. **Salin Template:** Buka link Template Google Sheets Gratis *(ganti dengan link template kamu)* → klik **File → Make a copy (Buat salinan)**.
2. **Beri Izin Akses:** Klik menu **Pajak Coretax → Buka Sidebar** di bagian atas spreadsheet. Saat muncul peringatan izin Google, klik *Lanjutkan → Pilih Akun → Advanced → Go to ... (unsafe) → Allow*.
3. **Siapkan Master Pegawai:** Lengkapi data pegawai di sheet `Master_Pegawai` lalu klik tombol **Rapikan Master Pegawai** di sidebar.
4. **Upload Data & Generate:** Unggah file Excel bulanan, periksa log validasi, lalu jalankan **Generate Laporan & Download XML**.

---

## 💎 Ingin Lebih Cepat & Fleksibel? Kenalan dengan Versi PRO!
Bagi bendahara atau instansi yang mengelola ratusan hingga ribuan pegawai setiap bulan, **Versi PRO** hadir sebagai **Web App Mandiri (Standalone Dashboard)** tanpa perlu repot membuka Google Sheets:

| Fitur | Versi Gratis (Sidebar) | Versi PRO (Web App) |
| :--- | :---: | :---: |
| Akses via Google Sheets Sidebar | ✅ | ✅ |
| **Web App Dashboard Mandiri (Modern & Cepat)** | ❌ | ✅ |
| **Edit, Tambah & Hapus Master Pegawai dari Web** | ❌ | ✅ |
| **Editor Skema XML Dinamis Langsung dari Web** | ❌ | ✅ |
| **Filter Tanggal Pemotongan & Download XML Instan** | Terbatas | ✅ |
| **Spreadsheet Terpisah Khusus + License Key** | ❌ | ✅ |
| **Tanpa Perlu Setup Kode / Library Manual** | ❌ | ✅ |

> 📩 **Tertarik menggunakan Versi PRO?**  
> Hubungi developer melalui *(Email / WhatsApp / Link katalog kamu)* untuk mendapatkan **License Key PRO** beserta Spreadsheet siap pakai.

---

## ⚠️ Disclaimer
Alat ini dibuat untuk membantu administrasi perpajakan. Selalu periksa kembali hasil file XML sebelum diunggah ke portal resmi Coretax DJP.
