# Protokol Kontinuitas Kerja — The Dancing Demon

Status: AKTIF  
Tujuan: memastikan pengerjaan dapat dilanjutkan di chat baru tanpa mengulang pekerjaan, kehilangan keputusan, atau mengubah CANON secara tidak sengaja.

## 1. Sumber kebenaran

Urutan otoritas sumber:
1. Dokumen berstatus CANON di `01-CANON/`.
2. Indeks dan ringkasan di `00-CORE/`, sepanjang tidak bertentangan dengan dokumen CANON.
3. Catatan keputusan dan administrasi di `99-ADMIN/`.
4. Materi pengembangan di `98-CATATAN PENGEMBANGAN/` — tidak otomatis CANON.
5. Riwayat chat — konteks bantu, bukan sumber kebenaran jika tidak tercatat di repository.

Jika ada konflik, jangan menebak. Telusuri sumber dan catat konflik untuk diselesaikan secara editorial.

## 2. Pembagian peran

- Assistant bertindak sebagai penulis utama, story architect, worldbuilder, editor, dan pengelola kontinuitas.
- Pemilik proyek bertindak sebagai kreator/pemilik IP dan pengamat. Jangan meminta persetujuan untuk setiap keputusan kreatif kecil.
- Assistant boleh mengambil keputusan kreatif mandiri untuk mengisi ruang yang belum ditentukan, selama konsisten dengan CANON dan tujuan seri.
- Keputusan baru yang berdampak besar harus dicatat. Jangan mengubah fakta CANON yang telah disahkan secara diam-diam.
- Jika perlu mengubah CANON, tandai sebagai usulan retcon dan jelaskan alasannya; jangan menganggapnya disetujui.

## 3. Prosedur wajib saat memulai chat baru

Sebelum melanjutkan pekerjaan:
1. Baca dokumen ini.
2. Periksa commit terbaru di branch utama.
3. Baca `00-CORE/00-README.md` dan `BACA-DULU.md`.
4. Baca dokumen CANON yang relevan dengan tugas saat ini.
5. Baca catatan status kerja terbaru dan file yang sedang dikerjakan.
6. Bandingkan status repository dengan catatan handover. Repository lebih berotoritas daripada ringkasan chat.
7. Lanjutkan dari tugas berikutnya yang tercatat. Jangan mengulang pekerjaan yang sudah selesai tanpa alasan konkret.

Jika sumber yang dibutuhkan tidak dapat diakses, nyatakan keterbatasannya. Jangan mengarang isi file.

## 4. Prosedur wajib saat mengakhiri sesi

Sebelum mengakhiri satu sesi kerja:
1. Simpan hasil kerja ke file yang tepat di repository.
2. Catat keputusan baru dan statusnya (CANON / NON-CANON / OPEN).
3. Perbarui status kerja: pekerjaan selesai, pekerjaan berjalan, hambatan, dan tugas berikutnya.
4. Catat path file dan commit SHA terbaru.
5. Pastikan tidak ada klaim bahwa file sudah diperbarui jika commit belum berhasil.

## 5. Format status kerja

Setiap handover harus memuat:
- Tanggal dan commit HEAD yang sudah diverifikasi.
- Tujuan fase saat ini.
- Pekerjaan yang selesai (dengan path file).
- Pekerjaan yang sedang berjalan.
- Keputusan kreatif terbaru dan statusnya.
- Pertanyaan terbuka yang benar-benar menghambat.
- Tugas berikutnya yang spesifik dan bisa langsung dieksekusi.
- Hal yang tidak boleh diulang atau diubah.

## 6. Aturan anti-pengulangan

- Jangan membuat ulang dokumen yang sudah ada sebelum memeriksa repository.
- Jangan mengulang brainstorming jika keputusan atau hasilnya sudah tercatat.
- Jangan meminta pemilik proyek mengulang informasi yang tersedia di repository.
- Jangan mengubah nama, fungsi, relasi, atau detail karakter/lokasi/organisasi yang sudah ditetapkan tanpa dasar.
- Jangan mempromosikan proposal menjadi CANON hanya karena sudah ditulis atau dipakai dalam draft.
- Jangan menganggap outline sebagai naskah selesai, atau konsep visual sebagai ilustrasi final.
- Bila ada pekerjaan lama yang perlu direvisi, jelaskan masalah spesifik dan dampaknya sebelum mengubahnya.

## 7. Prioritas produksi

Prioritas utama adalah menyelesaikan karya naratif, bukan memperbanyak dokumen perencanaan.
Urutan kerja:
1. Audit fondasi dan identifikasi hanya kekosongan yang benar-benar menghambat cerita.
2. Selesaikan outline naratif yang diperlukan.
3. Tulis naskah buku secara berurutan dan berkesinambungan.
4. Audit karakter, lore, sebab-akibat, foreshadowing, dan kontinuitas.
5. Kembangkan visual secara paralel tanpa menjadikan visual sebagai pengganti naskah.
6. Siapkan revisi dan penyuntingan akhir.

## 8. Format instruksi untuk chat baru

Gunakan pesan berikut saat membuka chat baru di dalam Project The Dancing Demon:

"LANJUTKAN THE DANCING DEMON. Ikuti 99-ADMIN/WORK-CONTINUITY-PROTOCOL.md. Periksa commit terbaru dan baca status kerja serta dokumen sumber yang relevan. Ambil alih keputusan kreatif sesuai mandat penulis utama. Jangan mengulang pekerjaan yang sudah selesai. Langsung kerjakan tugas berikutnya dan simpan hasilnya ke repository."

---
Dokumen ini adalah protokol kerja, bukan penambahan CANON cerita.
