# Product Requirements Document (PRD)

## Sistem Informasi Manajemen Stok & Penerimaan BBM SPBU

### 1. Informasi Dokumen

* **Nama Produk:** Sistem Informasi Manajemen Stok & Penerimaan BBM SPBU
* **Versi Rilis:** v1.1 (MVP + Fitur Branch Manager & Operational Business Rules)
* **Status:** Siap Desain UI / Wireframing
* **Tim Penyusun:** I Gede Raditya Ananda Putra, I Ngurah Rai Krisna Pranajaya, Kadek Satya Giri Sardhula, I Made Bagus Abiyoga Prawira (INSTIKI)
* **Tanggal:** Desember 2026
* **Dokumen Acuan:**
  * Flowchart Proses Bisnis A & B (Pembelian, Penerimaan & Mutasi Stok Harian)
  * Document Flow A, B, dan C (9 Dokumen Transaksi & Kontrol)
  * Event List Akhir (9 Modul DFD Level 0 & 24 Sub-Event DFD Level 1)

---

### 2. Ringkasan & Tujuan Produk

#### Latar Belakang Masalah
Pengelolaan operasional di SPBU saat ini menghadapi empat kendala utama:
1. **Stok tidak cocok:** Catatan pembukuan sering berbeda dengan volume BBM fisik di dalam tangki pendam dan penyebab selisih sulit dilacak.
2. **Pemesanan ulang terlambat:** Pemesanan ulang BBM ke supplier sering terlambat karena batas stok minimum tidak terpantau secara *real-time*.
3. **Penerimaan sulit dicocokkan:** Proses pencocokan fisik penerimaan BBM dengan *Purchase Order* (PO) dan faktur supplier rumit, sehingga hutang usaha tidak terpantau.
4. **Laporan manual:** Penyusunan laporan persediaan bulanan masih dilakukan manual sehingga memakan waktu lama dan rawan kesalahan.

#### Tujuan Sistem
Mengintegrasikan pencatatan stok harian, penerimaan BBM dari supplier, dan proses pembelian ulang dalam satu sistem terpusat agar:
* Data stok selalu akurat dan terpantau per tangki.
* Pemesanan ulang dilakukan tepat waktu sebelum stok kritis.
* Selisih stok, status hutang ke supplier, pengelolaan akun staf operasional, serta ringkasan kinerja cabang terkendali penuh oleh **Pemilik SPBU** melalui **Fitur Branch Manager**.

---

### 3. Target Pengguna & Aktor Sistem

| Peran / Aktor | Kategori | Tanggung Jawab & Hak Akses Utama di Sistem |
| :--- | :--- | :--- |
| **Pemilik SPBU** | Pengguna Utama / Manajerial & Approver | Mengakses dan mengelola penuh **Fitur Branch Manager** (membuat, mengubah peran, mereset kata sandi sementara, dan menonaktifkan akun staf operasional: **Operator**, **Pengawas**, dan **Admin**, serta memantau ringkasan kinerja operasional cabang), menerima notifikasi otomatis (stok minimum & selisih melewati batas toleransi), menyetujui atau menolak PP dan BA Penyesuaian Stok (termasuk melalui ponsel), serta memantau laporan dan kartu stok digital. |
| **Operator** | Pengguna Internal | Menginput hasil pengukuran fisik tangki harian (sebelum/sesudah bongkar & harian) serta mencatat angka meter pompa harian. |
| **Pengawas** | Pengguna Internal | Memantau stok minimum, membuat Permintaan Pembelian (PP), mencocokkan DO-PO-hasil ukur, membuat Bukti Penerimaan Barang (BPB), menghitung stok teoritis vs fisik, dan membuat Berita Acara (BA) Penyesuaian Stok. |
| **Admin** | Pengguna Internal | Mengelola data master BBM & supplier, menerbitkan & mencetak PO, mencatat faktur sebagai hutang, mencatat pembayaran hutang (Bukti Kas Keluar/BKK), dan menyusun laporan bulanan. |
| **Supplier** | Pihak Eksternal | Menerima dokumen PO, mengirimkan BBM beserta Surat Jalan (DO) dan Faktur, serta menerima bukti pembayaran (BKK). |

#### Penegasan Konsep Fitur Branch Manager (Khusus Pemilik SPBU)
* **Branch Manager** adalah **modul/fitur manajerial cabang** di dalam sistem (bukan peran pengguna terpisah) yang dirancang khusus untuk **Pemilik SPBU**.
* Melalui fitur ini, Pemilik SPBU memegang kendali penuh atas:
  1. **Manajemen Akun Staf Operasional:** Membuat, mengubah peran, mereset kata sandi sementara, dan mengaktifkan/menonaktifkan akun `Operator`, `Pengawas`, dan `Admin`.
  2. **Pemantauan Kinerja Cabang:** Melihat ringkasan status stok tangki, penerimaan & penjualan harian, status hutang jatuh tempo, antrean persetujuan PP/BA, serta keaktifan akun staf.
  3. **Otoritas Persetujuan Final:** Menyetujui atau menolak Permintaan Pembelian (PP) dan Berita Acara (BA) Penyesuaian Stok.
* Staf operasional (`Operator`, `Pengawas`, `Admin`) tidak memiliki akses ke fitur Branch Manager maupun hak membuat/mengubah akun pengguna lain.

---

### 4. Ruang Lingkup Produk (Scope)

#### In-Scope (Termasuk dalam Sistem v1.1)
* Autentikasi terpadu berbasis peran, manajemen akun & kebijakan kata sandi, serta jejak audit aktivitas pengguna.
* **Fitur Branch Manager (khusus Pemilik SPBU):** Manajemen akun staf operasional cabang (`Operator`, `Pengawas`, `Admin`) serta dashboard pemantauan kinerja cabang (status tangki, ringkasan penerimaan/penjualan, hutang jatuh tempo, status dokumen menunggu persetujuan, dan keaktifan akun staf).
* Manajemen data master (BBM, tangki, tabel/aturan konversi ukur, supplier, dan batas toleransi selisih).
* Notifikasi otomatis saat stok mencapai batas minimum dan proses Permintaan Pembelian (PP) hingga cetak PO (termasuk alur penolakan & revisi).
* Pencatatan penerimaan BBM (BPB), penambahan stok otomatis, serta pencatatan dan pembayaran hutang supplier (penuh maupun bertahap/cicilan).
* Rekap penjualan harian berdasarkan meter pompa, pengurangan stok otomatis, dan perhitungan selisih ukur tangki vs stok teoritis.
* Penanganan selisih di dalam maupun di luar batas toleransi beserta alur persetujuan/penolakan BA Penyesuaian Stok oleh Pemilik.
* Pelaporan bulanan, ekspor multi-format (PDF/Excel/CSV), dan kartu stok digital dengan jejak audit pengguna (*audit trail*).

#### Out-of-Scope (Di Luar Cakupan Sistem)
* Transaksi kasir ritel per pelanggan di pulau pompa (*point of sale*).
* Sistem penggajian karyawan (*payroll*).
* Akuntansi buku besar (*general ledger*) menyeluruh.
* Penjadwalan *shift* kerja operator.

---

### 5. Kebutuhan Fungsional (Berdasarkan Modul Event List & FR)

#### Modul 1: Autentikasi, Kebijakan Kata Sandi & Hak Akses
* **Referensi Proses & Event:** Proses P9 | Event `1.1 Login & verifikasi peran` | `FR-04`
* **User Story:** Sebagai pengguna sistem (Pemilik SPBU, Admin, Pengawas, Operator), saya ingin masuk menggunakan kredensial masing-masing dan mengelola keamanan kata sandi saya agar setiap menu, otorisasi, serta pencatatan aktivitas sesuai dengan identitas dan wewenang saya.
* **Acceptance Criteria:**
  * [ ] **Format Kredensial Seragam:** Seluruh peran (`Pemilik SPBU`, `Admin`, `Pengawas`, `Operator`) masuk menggunakan mekanisme autentikasi yang sama, yakni kombinasi **`username` atau `email` + kata sandi** pada akun berstatus **Aktif**.
  * [ ] **Wajib Ganti Kata Sandi Awal:** Akun staf baru atau akun yang baru di-reset kata sandinya oleh Pemilik SPBU wajib mengganti kata sandi sementara tersebut dengan kata sandi pribadi saat pertama kali berhasil *login*.
  * [ ] **Pemulihan Kata Sandi Pemilik SPBU:** Tersedia alur **Lupa Kata Sandi / Pemulihan Akun Utama** khusus untuk `Pemilik SPBU` melalui verifikasi email/kontak terdaftar (atau prosedur pemulihan administrator sistem saat inisialisasi).
  * [ ] **Pengalihan Layar Kerja Cepat:** Setelah berhasil *login*, sistem mengarahkan setiap peran ke halaman kerja utamanya (misalnya `Operator` langsung diarahkan ke halaman input meter pompa & ukur tangki harian) serta membatasi menu dan hak akses sesuai peran.

#### Modul 2: Fitur Branch Manager (Manajemen Pengguna & Pemantauan Cabang) & Data Master
* **Referensi Proses & Event:** Proses P9 | Event `2.1` – `2.4` (`E09`, `E10`) | `FR-01`, `FR-02`, `FR-03`, `FR-03A`
* **User Story:**
  * Sebagai **Pemilik SPBU**, saya ingin menggunakan **Fitur Branch Manager** untuk membuat dan mengelola akun staf (`Operator`, `Pengawas`, `Admin`) serta memantau ringkasan operasional cabang agar setiap staf bekerja sesuai tugasnya dan kondisi cabang terkendali penuh.
  * Sebagai **Admin**, saya ingin mengelola data BBM, tangki, supplier, serta parameter stok minimum dan batas toleransi susut agar perhitungan sistem akurat.
* **Acceptance Criteria:**
  * [ ] **Pemilik SPBU** (melalui Fitur Branch Manager) dapat mendaftarkan akun staf baru dengan pilihan peran `Operator`, `Pengawas`, dan `Admin` tanpa fitur registrasi mandiri oleh staf (`FR-03A`).
  * [ ] **Pemilik SPBU** dapat mereset kata sandi sementara staf, mengubah peran staf, dan mengubah status akun staf (**Aktif** / **Nonaktif**) dengan rekam jejak waktu (*audit trail*).
  * [ ] **Kebijakan Penonaktifan Akun (Soft Disable):** Ketika akun staf diubah menjadi **Nonaktif**, seluruh sesi login aktif akun tersebut langsung dicabut dan akun tidak dapat digunakan untuk *login*, namun data akun beserta seluruh riwayat transaksi dan *audit trail* masa lalunya tetap tersimpan permanen (tidak dihapus).
  * [ ] **Pemilik SPBU** (melalui dashboard Fitur Branch Manager) dapat memantau metrik kinerja cabang: status stok tangki (aman, mendekati minimum, kritis), ringkasan penerimaan & penjualan harian cabang, ringkasan status hutang jatuh tempo, jumlah pengajuan/BA menunggu persetujuan, serta status keaktifan akun staf cabang.
  * [ ] Staf operasional (`Operator`, `Pengawas`, `Admin`) tidak memiliki akses ke menu manajemen akun pengguna maupun reset kata sandi pengguna lain.
  * [ ] **Admin** dapat menambah, mengubah, dan menonaktifkan data jenis BBM, kapasitas tangki, serta parameter konversi ukur tangki (`FR-01`).
  * [ ] **Admin** dapat mengelola daftar data supplier (`FR-02`) serta menetapkan ambang batas (*threshold*) stok minimum dan batas toleransi selisih per tangki/BBM (`FR-03`).

#### Modul 3: Permintaan Pembelian (PP) & Notifikasi Stok Minimum
* **Referensi Proses & Event:** Proses A, Doc Flow A, Proses P1 & P2 | Event `3.1` – `3.3` (`E01`, `E02`) | `FR-05`, `FR-06`, `FR-07`
* **User Story:** Sebagai Pengawas dan Pemilik SPBU, saya ingin sistem mendeteksi otomatis saat stok menyentuh batas minimum dan memproses persetujuan pembelian (termasuk catatan jika ditolak) agar pemesanan ulang tidak terlambat dan terkontrol.
* **Acceptance Criteria:**
  * [ ] Sistem menampilkan daftar BBM yang stoknya $\le$ stok minimum dan memfasilitasi pembuatan dokumen PP oleh Pengawas (`FR-05`).
  * [ ] Sistem mengirim notifikasi otomatis kepada Pemilik SPBU saat BBM mencapai batas stok minimum (`FR-06`).
  * [ ] Pemilik SPBU dapat meninjau, menyetujui, atau menolak pengajuan PP (`FR-07`). Jika ditolak, status PP berubah menjadi **Ditolak** disertai catatan alasan penolakan yang dapat dilihat Pengawas untuk membuat pengajuan PP baru/revisi.

#### Modul 4: Pesanan Pembelian (Purchase Order / PO)
* **Referensi Proses & Event:** Proses A, Doc Flow A, Proses P2 | Event `4.1` – `4.2` (`E02`) | `FR-08`
* **User Story:** Sebagai Admin, saya ingin membuat dan mencetak PO dari PP yang sudah disetujui Pemilik SPBU agar pesanan resmi dapat segera dikirimkan ke supplier.
* **Acceptance Criteria:**
  * [ ] PO hanya dapat diterbitkan dari PP yang berstatus **Disetujui** oleh Pemilik SPBU (PP berstatus **Ditolak** atau **Menunggu Persetujuan** tidak dapat dibuatkan PO).
  * [ ] Sistem menghasilkan dokumen cetak PO (kebutuhan distribusi 3 rangkap: Supplier, Pengawas, dan Arsip) serta menyediakan fitur pencarian riwayat PO (`FR-08`).

#### Modul 5: Penerimaan BBM & Pencatatan Hutang Awal
* **Referensi Proses & Event:** Proses A, Doc Flow B, Proses P3 | Event `5.1` – `5.3` (`E03`) | `FR-09`, `FR-10`
* **User Story:** Sebagai Pengawas dan Admin, saya ingin mencatat hasil bongkar BBM (dalam satuan Liter) dan faktur supplier agar stok bertambah akurat dan nilai hutang langsung tercatat.
* **Acceptance Criteria:**
  * [ ] Pengawas dapat menginput data pencocokan PO, DO supplier, dan hasil ukur tangki sebelum & sesudah bongkar dalam satuan **Liter** untuk menerbitkan BPB (`FR-09`).
  * [ ] Penyimpanan BPB otomatis menambah saldo stok tangki terkait sesuai aturan pembulatan sistem.
  * [ ] Admin dapat mencocokkan PO–BPB–Faktur dan mencatat tagihan supplier sebagai hutang dengan status awal **Belum Lunas** (atau otomatis menjadi **Jatuh Tempo** apabila melewati tanggal jatuh tempo dan belum lunas) (`FR-10`).

#### Modul 6: Mutasi Stok Harian (Penjualan & Pengukuran Tangki)
* **Referensi Proses & Event:** Proses B, Doc Flow C, Proses P5 & P6 | Event `6.1` – `6.3` (`E04`, `E05`) | `FR-12`, `FR-13`
* **User Story:** Sebagai Operator dan Pengawas, saya ingin menginput angka meter pompa dan pengukuran fisik tangki setiap hari agar selisih antara stok teoritis dan stok fisik langsung terhitung secara konsisten.
* **Acceptance Criteria:**
  * [ ] Sistem menghitung total penjualan harian dari selisih meter pompa dan otomatis mengurangi stok teoritis (`FR-12`).
  * [ ] Sistem mencatat hasil ukur fisik tangki harian dalam satuan **Liter** (baik input langsung volume liter hasil pembacaan tabel kalibrasi dipstick maupun konversi otomatis tinggi cm/mm ke liter sesuai tabel kalibrasi tangki) dan menghitung selisih terhadap stok teoritis (`Stok Awal + Penerimaan - Penjualan`) (`FR-13`).
  * [ ] Apabila selisih $\le$ batas toleransi, sistem mencatatnya sebagai selisih normal/wajar pada riwayat mutasi harian tanpa memicu notifikasi darurat ke Pemilik SPBU, namun tetap tampil di Kartu Stok Digital dan laporan selisih/susut.

#### Modul 7: Penanganan Selisih & Penyesuaian Stok
* **Referensi Proses & Event:** Proses B, Doc Flow C, Proses P6 & P7 | Event `7.1` – `7.2` (`E06`) | `FR-14`, `FR-15`
* **User Story:** Sebagai Pemilik SPBU dan Pengawas, saya ingin mendapat peringatan jika selisih stok melebihi toleransi dan mencatat penyesuaian stok hanya setelah disetujui Pemilik SPBU.
* **Acceptance Criteria:**
  * [ ] Apabila selisih $>$ batas toleransi, sistem mengirim notifikasi otomatis kepada Pemilik SPBU (`FR-14`), menandai status transaksi/hari terkait sebagai **Perlu Peninjauan Selisih**, dan mewajibkan pembuatan Berita Acara (BA) Penyesuaian Stok.
  * [ ] Saldo kartu stok hanya berubah menyesuaikan fisik setelah BA berstatus **Disetujui** secara resmi oleh Pemilik SPBU (`FR-15`).
  * [ ] Jika Pemilik SPBU menolak BA Penyesuaian Stok (status **Ditolak**), saldo stok teoritis/kartu stok tidak diubah, catatan alasan penolakan tersimpan di riwayat dokumen, dan Pengawas wajib melakukan pengecekan ulang fisik/data sebelum mengajukan BA baru.

#### Modul 8: Manajemen Hutang Supplier
* **Referensi Proses & Event:** Proses A, Doc Flow B, Proses P4 | Event `8.1` – `8.2` (`E07`) | `FR-11`
* **User Story:** Sebagai Admin, saya ingin memantau daftar hutang yang mendekati atau melewati jatuh tempo dan mencatat pembayarannya (baik penuh maupun bertahap) agar pembayaran ke supplier terkendali.
* **Acceptance Criteria:**
  * [ ] Sistem menampilkan daftar tagihan/hutang supplier berdasarkan status (**Belum Lunas**, **Sebagian Dibayar**, **Jatuh Tempo**, **Lunas**) dan tanggal jatuh tempo (`FR-11`).
  * [ ] Admin dapat menginput transaksi pembayaran hutang baik secara pelunasan penuh maupun pembayaran bertahap/cicilan (status berubah menjadi **Sebagian Dibayar** dengan sisa nominal terhitung otomatis, lalu menjadi **Lunas** saat sisa tagihan = `0`).
  * [ ] Sistem menolak input nominal pembayaran yang melebihi sisa hutang aktif, dan menerbitkan Bukti Kas Keluar (BKK) untuk setiap transaksi pembayaran yang sah.

#### Modul 9: Pelaporan & Kartu Stok Digital
* **Referensi Proses & Event:** Proses B, Doc Flow C, Proses P8 | Event `9.1` – `9.4` (`E08`, `O3`) | `FR-16`, `FR-17`, `FR-18`, `FR-19`
* **User Story:** Sebagai Pemilik SPBU dan Admin, saya ingin melihat riwayat mutasi stok secara rinci dan mengekspor laporan periodik dalam berbagai format tanpa rekap manual.
* **Acceptance Criteria:**
  * [ ] Sistem menyediakan **Kartu Stok Digital** yang mencatat setiap penambahan/pengurangan stok lengkap dengan waktu transaksi dan identitas pengguna yang menginput (`FR-16`).
  * [ ] Sistem dapat menghasilkan dan mengekspor 4 laporan utama: Kartu Stok Digital (`FR-16`), Laporan Persediaan & Mutasi (`FR-17`), Laporan Penerimaan, Pembelian & Hutang (`FR-18`), serta Laporan Selisih & Susut BBM (`FR-19`).

---

### 6. Aturan Bisnis & Edge Case Operasional

1. **Kebijakan Akun, Kredensial & Siklus Hidup Pengguna (Modul 1 & 2):**
   * **Keseragaman Kredensial:** Seluruh peran menggunakan format login `username`/`email` + kata sandi (tanpa mekanisme PIN terpisah) agar setiap transaksi tercatat dengan identitas pengguna tunggal untuk keperluan audit.
   * **Standar & Reset Kata Sandi:** Kata sandi wajib minimal 8 karakter dengan kombinasi huruf dan angka. Pemilik SPBU berwenang mereset kata sandi sementara staf (`Admin`, `Pengawas`, `Operator`), dan sistem mewajibkan penggantian kata sandi saat *login* pertama kali. Pemilik SPBU memulihkan kata sandi akun utamanya melalui mekanisme Lupa Kata Sandi terverifikasi.
   * **Penonaktifan Tanpa Hapus Riwayat:** Akun staf yang berhenti atau berganti tugas diubah statusnya menjadi **Nonaktif** (akses masuk dan sesi aktif langsung dicabut), sementara data pengguna tetap dipertahankan di basis data agar riwayat Kartu Stok Digital dan dokumen lama tidak kehilangan referensi pembuatnya.

2. **Satuan, Konversi Pengukuran Tangki & Pembulatan (Modul 5, 6, 7):**
   * Seluruh pencatatan stok, penerimaan, penjualan, dan selisih pada sistem menggunakan satuan utama **Liter**.
   * Jika pengukuran fisik tangki menggunakan tongkat ukur (*dipstick* dalam satuan cm/mm), sistem mendukung input langsung volume liter hasil pembacaan tabel kalibrasi tangki oleh Operator/Pengawas atau konversi otomatis dari tinggi ukur (cm/mm) menggunakan tabel kalibrasi tangki yang terdaftar di data master.
   * Sistem menerapkan aturan pembulatan angka desimal secara konsisten (misalnya 2 angka di belakang koma atau pembulatan bilangan bulat liter sesuai konfigurasi master) di seluruh perhitungan stok teoritis, selisih, dan laporan.

3. **Penanganan Selisih Dalam vs. Luar Batas Toleransi (Modul 6 & 7):**
   * **Selisih** $\le$ **Batas Toleransi:** Tercatat sebagai selisih normal/wajar pada riwayat mutasi harian; tidak memicu notifikasi darurat ke Pemilik SPBU, namun tetap tercatat di Kartu Stok Digital dan laporan selisih/susut.
   * **Selisih** $>$ **Batas Toleransi:** Memicu notifikasi otomatis ke Pemilik SPBU, mengunci/menandai status harian terkait sebagai **Perlu Peninjauan Selisih**, dan mewajibkan pembuatan Berita Acara (BA) Penyesuaian Stok sebelum saldo akhir disahkan.

4. **Alur Penolakan (*Rejected*) & Revisi Dokumen (Modul 3, 4, 7):**
   * **PP Ditolak:** Status berubah menjadi **Ditolak** dengan catatan alasan wajib dari Pemilik SPBU. Pengawas dapat melihat alasan tersebut untuk membuat PP baru/revisi. PO tidak dapat diterbitkan dari PP yang berstatus **Ditolak**.
   * **BA Penyesuaian Ditolak:** Saldo kartu stok tidak berubah, catatan penolakan tersimpan pada riwayat dokumen, dan Pengawas wajib melakukan verifikasi ulang fisik/data sebelum mengajukan BA baru.

5. **Pembayaran Hutang Penuh vs. Bertahap (Modul 5 & 8):**
   * Faktur supplier yang dicatat berstatus awal **Belum Lunas** (dan otomatis menjadi **Jatuh Tempo** jika melewati tanggal jatuh tempo dan masih memiliki sisa tagihan $> 0$).
   * Sistem mendukung pelunasan penuh sekali bayar maupun pembayaran bertahap/cicilan (status **Sebagian Dibayar** dengan sisa hutang terhitung otomatis hingga menjadi **Lunas** saat sisa tagihan = `0`).
   * Validasi sistem mencegah nominal pembayaran melebihi sisa hutang aktif.

6. **Koreksi / Pembatalan (*Void/Cancel*) Data Sebelum Disetujui (Modul 2, 5, 6, 8):**
   * Koreksi atau pembatalan atas kesalahan input (seperti salah ketik angka meter pompa, BPB, atau nominal faktur) hanya diperbolehkan **sebelum** dokumen/rekap harian tersebut disetujui Pemilik SPBU atau dikunci (*closed*).
   * Setiap tindakan koreksi maupun pembatalan wajib menyertakan alasan dan terekam permanen di dalam *audit trail*.

---

### 7. Kebutuhan Non-Fungsional (NFR)

* **Kontrol Akses Berbasis Peran (`NFR-01`):** Pemisahan hak akses ketat antar peran (`Pemilik SPBU`, `Admin`, `Pengawas`, `Operator`), termasuk pembatasan akses **Fitur Branch Manager** dan pembuatan/pengelolaan akun staf hanya oleh Pemilik SPBU.
* **Akses Multi-Perangkat / Responsif (`NFR-02`):** Antarmuka berbasis web yang responsif sehingga Pemilik SPBU dapat mengakses Fitur Branch Manager, memantau notifikasi, mengelola staf, serta menyetujui PP maupun BA Penyesuaian langsung melalui peramban (*browser*) ponsel maupun komputer.
* **Keamanan Akun, Kata Sandi & Manajemen Sesi (`NFR-03`):**
  * Kata sandi wajib memenuhi standar minimum keamanan (minimal 8 karakter, kombinasi huruf dan angka) serta tersimpan dalam bentuk terenkripsi (*hashed*).
  * Akun otomatis terkunci sementara (*temporary lockout*) selama 10–15 menit setelah 5 kali percobaan gagal *login* berturut-turut untuk mencegah serangan *brute-force*.
  * Sesi login otomatis berakhir (*session timeout* / *auto-logout*) setelah periode tidak aktif tertentu (misalnya 30–60 menit) untuk menjaga keamanan pada komputer operasional bersama.
* **Keandalan & Pencadangan Data (`NFR-04`):** Sistem memiliki mekanisme pencadangan (*backup*) basis data otomatis secara harian untuk mencegah kehilangan data transaksi.
* **Performa & Responsivitas Sistem (`NFR-05`):** Halaman utama dashboard dan pencarian data dimuat dalam waktu wajar ($\le 3$ detik pada koneksi jaringan normal), serta proses generasi dan ekspor laporan berjalan lancar tanpa *timeout*.
* **Jejak Audit / *Audit Trail* (`NFR-06`):** Setiap perubahan data stok, koreksi/pembatalan transaksi, persetujuan/penolakan dokumen, serta pembuatan, reset kata sandi, dan penonaktifan akun pengguna merekam cap waktu (*timestamp*), alasan perubahan, dan ID pengguna pelaku secara permanen.
* **Format Ekspor & Filter Laporan (`NFR-07`):** Keempat laporan utama mendukung ekspor unduhan dalam format **PDF** (untuk cetak/arsip resmi) dan **Excel / CSV** (untuk pengolahan data lanjutan), serta dilengkapi filter wajib berupa rentang tanggal/bulan, jenis BBM, tangki, dan status dokumen.

---

### 8. Pemetaan Layar Utama untuk Tahap Desain UI (Wireframe Checklist)

#### Standar Status UI & Siklus Dokumen (Wajib di Setiap Layar)
* **Status UI Wajib:** Setiap layar pada tabel di bawah ini harus dirancang untuk mengakomodasi:
  1. **Empty State:** Tampilan informatif saat data kosong (misalnya belum ada hutang jatuh tempo atau belum ada riwayat BA).
  2. **Loading State:** Indikator visual saat memuat data tabel, menyimpan transaksi, atau mengekspor laporan.
  3. **Error & Validation State:** Pesan kesalahan yang jelas dan spesifik saat *field* wajib kosong, input angka tidak valid (negatif/melebihi sisa hutang/kapasitas tangki), atau gangguan koneksi.
* **Siklus Status Dokumen (*Document Lifecycle*):** Seluruh modul transaksi menggunakan penamaan status yang seragam:
  `Draft` $\rightarrow$ `Menunggu Persetujuan` $\rightarrow$ `Disetujui` / `Ditolak` $\rightarrow$ `Selesai` (atau `Dibatalkan`).

| No | Nama Layar / Halaman | Pengguna Utama | Komponen & Informasi Kunci di Layar |
| :--- | :--- | :--- | :--- |
| 1 | **Halaman Login, Ganti Kata Sandi Awal & Pemulihan Akun** | Semua Peran | Form `username`/`email` & kata sandi, tautan **Lupa Kata Sandi** (khusus Pemilik SPBU), layar wajib **Ganti Kata Sandi Awal** saat login pertama/setelah reset, serta pesan validasi akun nonaktif atau terkunci sementara (*lockout*). |
| 2 | **Dashboard Utama & Ringkasan Cabang (Fitur Branch Manager)** | Pemilik SPBU, Pengawas, Admin | Kartu indikator level stok per tangki (aman, mendekati minimum, kritis), ringkasan penerimaan & penjualan harian cabang, widget notifikasi stok minimum & selisih stok, ringkasan hutang jatuh tempo, jumlah pengajuan/BA menunggu persetujuan, dan status keaktifan akun staf (khusus Pemilik SPBU pada panel Fitur Branch Manager). |
| 3 | **Fitur Branch Manager: Manajemen Pengguna & Hak Akses** | Pemilik SPBU | Kartu ringkasan jumlah staf aktif (Operator, Pengawas, Admin), pencarian & filter peran, tabel daftar akun staf, toggle status aktif/nonaktif (*soft disable* tanpa hapus riwayat), tombol **Reset Kata Sandi Sementara**, serta modal form **Tambah Akun Staf Baru** (pilihan peran: Operator, Pengawas, Admin). |
| 4 | **Manajemen Data Master BBM & Supplier** | Admin | Tab/menu CRUD Data BBM & Tangki (termasuk tabel kalibrasi & aturan pembulatan), Data Supplier, serta Pengaturan Batas Stok Minimum & Toleransi Susut. |
| 5 | **Daftar & Form Permintaan Pembelian (PP)** | Pengawas, Pemilik SPBU | Tabel stok $\le$ minimum, form buat PP (jenis BBM, volume liter, supplier), badge status siklus dokumen (`Draft`, `Menunggu Persetujuan`, `Disetujui`, `Ditolak`), halaman detail PP dengan catatan alasan penolakan, serta tombol **Setujui / Tolak** khusus Pemilik SPBU. |
| 6 | **Daftar & Cetak Purchase Order (PO)** | Admin, Pengawas | Daftar PP berstatus `Disetujui`, form penerbitan PO, tombol batalkan (`Void`) sebelum diproses, dan tampilan pratinjau cetak PO (format siap cetak 3 rangkap). |
| 7 | **Penerimaan BBM (BPB) & Input Faktur** | Pengawas, Admin | Form ukur tangki sebelum & sesudah bongkar (satuan Liter), pencocokan nomor PO & DO, tombol simpan BPB, form input nomor & nominal faktur supplier, serta opsi koreksi sebelum dikunci. |
| 8 | **Input Meter Pompa & Ukur Tangki Harian** | Operator, Pengawas | Halaman arahan langsung pasca-login Operator; form pencatatan meter awal & akhir per nozzle/pompa, form input hasil ukur tangki harian (Liter / konversi dipstick), ringkasan otomatis stok teoritis vs fisik, serta indikator status toleransi. |
| 9 | **Selisih Stok & Berita Acara Penyesuaian** | Pengawas, Pemilik SPBU | Peringatan status `Perlu Peninjauan Selisih` (selisih > toleransi), form pembuatan BA Penyesuaian beserta keterangan penyebab, riwayat alasan penolakan jika direvisi, dan tombol **Setujui / Tolak BA** khusus Pemilik SPBU. |
| 10 | **Daftar Hutang & Pembayaran (BKK)** | Admin | Tabel hutang berdasarkan status (`Belum Lunas`, `Sebagian Dibayar`, `Jatuh Tempo`, `Lunas`), form input pembayaran penuh atau bertahap dengan validasi sisa hutang, dan tampilan cetak Bukti Kas Keluar (BKK). |
| 11 | **Kartu Stok Digital & Pusat Laporan** | Pemilik SPBU, Admin | Filter wajib (rentang tanggal/bulan, jenis BBM, tangki, status dokumen), tabel riwayat mutasi stok (lengkap dengan nama user, waktu, & log koreksi), serta tombol ekspor PDF dan Excel/CSV untuk 4 laporan utama. |