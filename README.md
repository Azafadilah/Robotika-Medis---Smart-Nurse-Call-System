# Robotika-Medis Smart-Nurse-Call-System
**ESP32 DevKit klasik • ROS 2 Jazzy • Ruang 01**

Simulator panggilan perawat menggunakan satu tombol. Durasi tekan menentukan prioritas. Monitor mengurutkan permintaan dan mencatat penerimaan sampai selesai. Prototipe untuk demonstrasi kelas, tidak untuk layanan klinis. Ambang waktu adalah aturan proyek. Panggilan baru dikirim setelah tombol dilepas.

[Tim](#tim) · [Rancangan](#rancangan) · [Instalasi](#instalasi) · [Hardware](#hardware) · [Package](#package) · [Operasi](#operasi) · [Pengujian](#pengujian) · [Kendala](#kendala) · [Publikasi](#publikasi)

## Tim
Lengkapi sebelum publikasi. Sesuaikan baris dengan jumlah anggota. Ganti identitas contoh maintainer di src/nurse_call/package.xml.

| Nama | NIM | Kontribusi |
|---|---|---|
| [Azaria Fadilah] | [123430065] | [peran dan bagian yang dikerjakan] |
| [Jordi Dwi Setaiawan] | [NIM] | [peran dan bagian yang dikerjakan] |
| [Sulthan Rayyanir Yursyadul Rizq] | [NIM] | [peran dan bagian yang dikerjakan] |

## Rancangan
Tombol sederhana hanya memberi informasi ditekan atau dilepas. Proyek ini menunjukkan bagaimana satu tombol dapat menghasilkan tiga jenis permintaan dan bagaimana operator dapat menangani beberapa panggilan tanpa kehilangan daftar sebelumnya. Tujuan pengujian adalah membandingkan hasil klasifikasi dengan durasi yang dikirim, mengamati komunikasi dua node dan menguji urutan penanganan.

```mermaid
flowchart LR
 A["BOOT GPIO0"] --> B["ESP32"]
 B -->|USB 115200| C["/nurse_input"]
 C -->|/nurse_call| D["/nurse_monitor"]
 D -->|HTTP lokal| E["Layar laptop"]
```

| Durasi tercatat | Contoh pesan | Klasifikasi |
|---|---|---|
| Di bawah 50 ms | diabaikan | penyaringan sentuhan singkat |
| 50–1999 ms | CALL:650 | Panggilan biasa |
| 2000–5000 ms | CALL:3500 | Butuh bantuan |
| 5001 ms atau lebih | CALL:6100 | Darurat |

Publisher membaca USB dan memvalidasi pesan. Subscriber memakai aturan di model.py untuk menentukan prioritas, mencatat waktu penerimaan lokal dan menyediakan GUI. GUI menampilkan prioritas tertinggi lebih dahulu, lalu nomor terkecil jika setara. Panggilan yang sudah diterima tetap aktif sampai ditandai selesai. Panggilan darurat baru dapat muncul di atas panggilan biasa yang sudah diterima. Riwayat tetap terlihat.

**Batas sistem.** Satu ruang, satu Publisher, satu operator. Data berada di memori Subscriber dan hilang saat node itu ditutup. Pesan ketika Subscriber belum aktif dapat terlewat. Sistem tidak memiliki jaminan pengiriman ulang atau autentikasi klinis. Gunakan data simulasi dan jaringan tepercaya.

## Instalasi

### 1. Coba GUI dahulu di Windows atau Ubuntu
Ekstrak ZIP. Buka src/nurse_call/nurse_call/index.html di browser modern. Klik Biasa, Bantuan, lalu Darurat. Klik Terima panggilan, kemudian Tandai selesai. Ulangi sampai antrean kosong. Muat ulang untuk menghapus sesi demo. Mode file lokal ini hanya menguji antarmuka. Untuk bukti UAS gunakan mode ROS di langkah 8.

### 2. Siapkan Ubuntu
Panduan ini memakai Ubuntu Desktop 24.04 LTS amd64, terminal Bash dan ROS 2 Jazzy. Jika sudah terpasang, periksa dengan `cat /etc/os-release`. Jika laptop Windows, opsi praktis adalah VM Ubuntu Desktop. Unduh [ISO Ubuntu 24.04](https://releases.ubuntu.com/24.04/) dan [VirtualBox](https://www.virtualbox.org/). Buat VM Linux Ubuntu 64-bit dengan ISO tersebut dan disk virtual baru. Contoh alokasi bila laptop mencukupi adalah 4 inti, RAM 6 GB dan disk virtual 40 GB. Instal Ubuntu ke **disk virtual**. Jalankan semua terminal ROS dan browser monitor dalam Ubuntu yang sama. Saat memakai ESP32, pilih Devices → USB → perangkat serial ESP32 di VM. Satu sistem saja yang dapat menguasai port pada satu waktu.

Ekstrak arsip ke Home Ubuntu sehingga `~/NurseCall/README.md` dan `~/NurseCall/src` ada. Bila ada dua folder NurseCall bertingkat, gunakan folder yang langsung memuat src. Periksa dengan `ls ~/NurseCall`.

### 3. Pasang ROS 2 Jazzy
Lewati konfigurasi repositori jika ROS 2 Jazzy sudah terpasang. Gunakan [panduan resmi ROS 2](https://docs.ros.org/en/jazzy/Installation/Ubuntu-Install-Debs.html) jika paket berubah. Jalankan blok berikut berurutan. Hentikan jika ada galat.

```bash
. /etc/os-release
echo "$VERSION_CODENAME"
# Lanjutkan untuk noble (Ubuntu 24.04)
sudo apt update
sudo apt install -y locales software-properties-common curl python3
sudo locale-gen en_US.UTF-8
export LANG=en_US.UTF-8
sudo add-apt-repository -y universe
sudo apt update
```

Tambahkan repositori resmi ROS.
```bash
V=$(curl -fsSL https://api.github.com/repos/ros-infrastructure/ros-apt-source/releases/latest | python3 -c 'import json,sys; print(json.load(sys.stdin)["tag_name"])')
echo "$V"
curl -fL -o /tmp/ros2-apt-source.deb "https://github.com/ros-infrastructure/ros-apt-source/releases/download/$V/ros2-apt-source_${V}.noble_all.deb"
sudo dpkg -i /tmp/ros2-apt-source.deb
sudo apt update
```

Instal desktop, alat build, driver komunikasi Python dan utilitas dokumentasi.
```bash
sudo apt install -y ros-jazzy-desktop ros-jazzy-rqt-graph python3-colcon-common-extensions python3-serial tree
source /opt/ros/jazzy/setup.bash
ros2 --help
python3 -c "import serial, rclpy; print('Siap')"
```

## Hardware

### 4. Siapkan ESP32
Gunakan ESP32 DevKit klasik dengan modul ESP32-WROOM-32, tombol BOOT pada GPIO0, kabel USB **data** dan laptop. Tidak ada jumper. Sambungkan board ke USB. Jangan tekan EN untuk memanggil karena EN me-reset board. Jika memakai C3, S3 atau varian lain, periksa skema board sebelum memilih pin dan profil board. [Penjelasan GPIO0 dan bootloader](https://docs.espressif.com/projects/esptool/en/latest/esp32/advanced-topics/boot-mode-selection.html).

Di Ubuntu jalankan
```bash
sudo usermod -aG dialout "$USER"
```
Keluar dari akun Ubuntu dan masuk lagi. Bandingkan daftar port sebelum dan setelah USB dipasang.
```bash
groups
ls /dev/ttyUSB* /dev/ttyACM* 2>/dev/null
```

### 5. Unggah firmware
1. Pasang [Arduino IDE](https://www.arduino.cc/en/software/) di Windows atau Ubuntu. Jika mengunggah di Windows, lepaskan perangkat dari VM dahulu.
2. File → Preferences → Additional Boards Manager URLs. Tambahkan `https://espressif.github.io/arduino-esp32/package_esp32_index.json`. Ikuti [panduan Espressif](https://docs.espressif.com/projects/arduino-esp32/en/latest/installing.html).
3. Boards Manager → cari esp32 by Espressif Systems → Install. Pilih ESP32 Dev Module untuk DevKit klasik dan port yang baru muncul.
4. Buka firmware/NurseCall/NurseCall.ino. Tekan Verify lalu Upload. Bila tertahan pada Connecting, tahan BOOT sampai proses penulisan dimulai lalu lepas. Setelah unggah, biarkan BOOT lepas dan tekan EN sekali bila perlu.
5. Buka Serial Monitor 115200 baud. Harapkan PING tiap detik. Tekan BOOT sekitar 3 detik dan lepaskan. Harapkan CALL: dengan angka sekitar 3000. Firmware menunggu sinyal stabil 30 ms untuk mengurangi pantulan kontak.
6. Tutup Serial Monitor. Jika memakai VM, hubungkan kembali USB ke Ubuntu, cek port lagi. Jangan menahan BOOT saat reset atau membuka port karena board bisa masuk bootloader.

## Package

### 6. Kenali dan siapkan dua node
Kode lengkap ada di ZIP. Jalur tercepat adalah menggunakan folder src yang disertakan. Untuk belajar membuat kerangka sendiri, gunakan folder latihan terpisah. Blok opsional ini hanya membuat kerangka, jangan jalankan di src proyek yang sudah ada.

```bash
source /opt/ros/jazzy/setup.bash
mkdir -p ~/kerangka_uas/src
cd ~/kerangka_uas/src
ros2 pkg create --build-type ament_python nurse_call --dependencies rclpy std_msgs
```

Untuk mengisi kerangka, ikuti urutan ini dengan menyalin berkas bernama sama dari src/nurse_call dalam ZIP.
1. Letakkan model.py di dalam subfolder modul nurse_call, sejajar dengan __init__.py. Fungsi parse memvalidasi CALL, PING dan simulasi. Fungsi level menguji ambang, Desk menyimpan riwayat dan perubahan status.
2. Tambahkan sensor.py. Buat node nurse_input dan Publisher std_msgs/msg/String pada /nurse_call dengan kedalaman antrean 20. Timer membaca serial 115200 atau menghasilkan pesan simulasi. Jika port gagal dibuka, node mencoba lagi setiap dua detik.
3. Tambahkan monitor.py dan index.html di subfolder modul yang sama. Buat node nurse_monitor dengan Subscription pada nama topic dan tipe yang sama. Callback memasukkan pesan ke Desk. Server lokal melayani GUI pada port 8765. Browser meminta status setiap 500 ms.
4. Di akar package salin setup.py, setup.cfg dan package.xml. setup.py memasukkan HTML dan mendaftarkan input_node serta monitor. Pastikan resource/nurse_call dan nurse_call/__init__.py ada. Kedua berkas penanda tersebut boleh kosong.
5. Langkah berikut memakai proyek utama ~/NurseCall. Jika membangun kerangka sendiri, salin uji.py ke akar workspace latihan dan sesuaikan jalur seluruh terminal.

### 7. Uji dan build
```bash
cd ~/NurseCall
source /opt/ros/jazzy/setup.bash
python3 uji.py
colcon build --packages-select nurse_call
source install/setup.bash
ros2 pkg executables nurse_call
tree src/nurse_call -I '__pycache__|*.egg-info'
```

Harapkan lima uji lulus dan executable nurse_call input_node serta nurse_call monitor. Simpan screenshot perintah tree dan seluruh hasil sebagai bukti/tree.png. Setelah mengubah kode, ulangi build, source dan jalankan ulang node.

## Operasi

### 8. Jalankan dua node dan buka GUI
**Terminal A — Subscriber lebih dulu.** Biarkan terbuka.
```bash
cd ~/NurseCall
source /opt/ros/jazzy/setup.bash
source install/setup.bash
ros2 run nurse_call monitor
```
Buka [monitor lokal](http://127.0.0.1:8765/) dalam browser Ubuntu. Status awal menunggu Publisher. Jika tiga tombol simulasi lokal muncul, browser membuka file HTML langsung. Gunakan alamat HTTP di atas.

**Terminal B — pilih satu Publisher.** Untuk pengujian awal tanpa board, jalankan
```bash
cd ~/NurseCall
source /opt/ros/jazzy/setup.bash
source install/setup.bash
ros2 run nurse_call input_node --ros-args -p sim:=true
```
Sumber bertuliskan Simulasi ROS. Tiap 6 detik satu panggilan muncul bergantian dengan durasi 650, 3500 dan 6100 ms. Hentikan B dengan Ctrl+C. Untuk sesi bersih hentikan A juga, mulai lagi A dan muat ulang halaman.

**Terminal B — demonstrasi ESP32.** Sesuaikan port dengan hasil langkah 4. Jangan jalankan Publisher simulasi bersamaan.
```bash
cd ~/NurseCall
source /opt/ros/jazzy/setup.bash
source install/setup.bash
ros2 run nurse_call input_node --ros-args -p port:=/dev/ttyUSB0
```
Tunggu ESP32 terhubung. Tekan BOOT sekitar 1 detik lalu lepas. Ulangi 3 dan 6 detik tanpa menutup panggilan. Pilih Terima panggilan lalu Tandai selesai pada tiap nomor. Urutan seharusnya Darurat → Butuh bantuan → Panggilan biasa. Ambil screenshot GUI saat antrean masih terlihat. Simpan sebelum menutup terminal A.

### 9. Rekam komunikasi ROS 2
**Terminal C** saat A dan B aktif
```bash
source /opt/ros/jazzy/setup.bash
ros2 node list
ros2 topic list
ros2 topic info /nurse_call
ros2 topic echo /nurse_call
```
Tekan BOOT lalu lepas. Amati PING dan CALL. Hentikan echo dengan Ctrl+C agar node tambahan tidak muncul. Jalankan
```bash
ros2 run rqt_graph rqt_graph
```
Pilih Nodes/Topics (all), klik Refresh dan sesuaikan zoom. Cari **/nurse_input → /nurse_call → /nurse_monitor**. Pastikan nama topic terlihat. Ambil screenshot asli sebagai bukti/graph.png. Diagram rancangan tidak menggantikan screenshot. Setelah selesai ambil bukti, tutup RQT lalu tekan Ctrl+C di B dan A.

## Pengujian
Catat hasil sesuai durasi aktual dari echo. Jangan mengisi kolom hasil hanya berdasarkan nilai harapan.

| Percobaan | Harapan | Durasi aktual dan hasil |
|---|---|---|
| Diam 5 detik | PING tanpa panggilan | [isi] |
| BOOT sekitar 1 detik | Biasa setelah dilepas | [isi] |
| BOOT sekitar 3 detik | Butuh bantuan | [isi] |
| BOOT sekitar 6 detik | Darurat | [isi] |
| Tiga panggilan belum diterima | Prioritas tertinggi tampil dahulu | [isi] |
| Dua panggilan setara | Nomor lebih awal tampil dahulu | [isi] |
| Terima lalu selesai | Riwayat tetap ada, jumlah aktif turun satu | [isi] |
| Hentikan B selama 5 detik | Status terputus setelah sekitar 3,5–4 detik | [isi] |
| Mulai kembali B | Status pulih saat pesan diterima | [isi] |

**Analisis dan kesimpulan kelompok** — isi jumlah percobaan benar dibanding total, selisih antara waktu tekan perkiraan dan aktual, batasan alat serta usulan perbaikan. Bahas risiko menunggu pelepasan tombol pada tekan lama.

## Kendala
Tabel ini hanya referensi diagnosis. Isi log terpisah berdasarkan kejadian nyata.

| Gejala | Pemeriksaan dan tindakan |
|---|---|
| Tidak ada port | Ganti kabel data, cek menu USB VM, bandingkan hasil ls saat dicabut dan dipasang |
| Permission denied | Cek groups, tambahkan dialout lalu logout dan login |
| Port sibuk atau data tidak stabil | Tutup Serial Monitor dan Publisher kedua |
| Tidak ada PING | Cek 115200 baud, lepas BOOT, tekan EN lalu tunggu board menyala |
| Package not found | Jalankan build di ~/NurseCall dan source install/setup.bash di setiap terminal |
| Import serial gagal | Instal python3-serial dan gunakan Python bawaan Ubuntu tanpa virtualenv |
| Address already in use | Periksa apakah monitor sebelumnya masih berjalan di port 8765 |
| GUI tidak terhubung | Gunakan browser di Ubuntu yang menjalankan monitor, cek terminal A dan alamat HTTP |
| Grafik kosong | Pastikan kedua node aktif, ROS_DOMAIN_ID sama, pilih Nodes/Topics dan Refresh |

| Tanggal | Gejala nyata | Penyebab | Tindakan | Bukti uji ulang |
|---|---|---|---|---|
| [isi] | [isi] | [isi] | [isi] | [isi] |

## Publikasi
1. Isi profil, identitas package, hasil pengujian, kesimpulan dan log kendala. Jangan unggah data pasien, sandi atau kredensial.
2. Buat folder bukti di samping README.md. Simpan foto board sebagai alat.jpg, hasil tree sebagai tree.png, RQT Graph sebagai graph.png dan GUI sebagai gui.png. Gunakan huruf kecil sesuai contoh.
3. Setelah file ada, pindahkan empat baris Markdown berikut keluar dari blok kode ke bagian pengujian agar gambar tampil.

```md
![Perangkat ESP32](bukti/alat.jpg)
![Struktur package](bukti/tree.png)
![Komunikasi node ROS 2](bukti/graph.png)
![Antrean panggilan](bukti/gui.png)
```

4. Buka [GitHub](https://github.com/new), buat repositori publik smart-nurse-call-ros2 jika diizinkan kelompok. Pilih Upload files. Seret README.md, uji.py, folder src, firmware dan bukti langsung ke akar repositori. Hindari build, log, install, __pycache__ dan *.egg-info. Pastikan resource/nurse_call dan __init__.py ikut terunggah. Klik Commit changes.
5. Buka tautan repositori dari jendela privat tanpa login. Periksa profil, heading, gambar, nama node dan topic, langkah instalasi, bukti kendala serta akses kode. Bagikan URL repositori sesuai arahan dosen dan pertahankan akses sampai 31 Desember 2026. Alamat 127.0.0.1 hanya untuk demo di laptop.
6. Sebelum presentasi, lakukan satu latihan dari awal. Tampilkan board, tekan BOOT, tunjukkan pesan CALL di terminal, perubahan GUI, dua node dan topic di RQT, lalu hasil pengujian di GitHub.

