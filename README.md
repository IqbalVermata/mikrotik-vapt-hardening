# VAPT & Hardening Gateway MikroTik RouterOS v7.16.2

Studi kasus penilaian kerentanan (*Vulnerability Assessment*) dan pengujian penetrasi eksternal (*Black-Box Penetration Testing*) pada perangkat gateway utama (*BRAS-CCR2004 / MikroTik RouterOS v7.16.2*), disertai panduan pengamanan (*hardening guide*) berbasis CLI.

> **Catatan Kerahasiaan:** Seluruh alamat IP publik dan subnet internal pada laporan ini telah disamarkan (`103.XXX.XXX.XXX` dan `192.xxx.xxx.0/24`) demi menjaga kerahasiaan infrastruktur.

## 🔍 Ringkasan Temuan & Validasi Teknis

| Aspek Pengujian | Tools | Hasil & Status |
| :--- | :--- | :--- |
| **Pemetaan Layanan Terbuka** | `nmap` | Teridentifikasi port manajemen terbuka ke publik (FTP/21, SSH/22, Telnet/23, HTTP Webfig/80, Bandwidth-Test/2000). |
| **Audit Konfigurasi SSH** | `ssh-audit` | **High Risk:** Ditemukan negosiasi kunci kuno `diffie-hellman-group1-sha1` & `group-exchange-sha1` (vektor Logjam). |
| **Enumerasi Direktori Webfig** | `wfuzz` | **Medium Risk:** Terpetakan jalur internal `/restore` dan `/restricted` (HTTP 401) di atas jalur HTTP tanpa enkripsi. |
| **Validasi Pertahanan Layer 7** | `slowhttptest` | **Aman:** Sistem memutus 840 dari 1.000 koneksi menggantung dalam 12 detik tanpa menurunkan ketersediaan layanan. |
| **Validasi Proteksi Brute-Force** | `hydra` | **Aman:** *Firewall Dynamic Address List* otomatis memblokir sementara IP penyerang saat terjadi percobaan login massal. |

## 🛡️ Langkah Mitigasi & Hardening (RouterOS CLI)

```routeros
# 1. Menonaktifkan layanan plaintext & bandwidth test publik
/ip service disable ftp
/ip service disable telnet
/ip service disable bandwidth-test

# 2. Mengubah port SSH & membatasi akses hanya dari subnet admin/NOC
/ip service set ssh port=2222 address=192.xxx.xxx.0/24

# 3. Mengaktifkan HTTPS (www-ssl) terbatas subnet admin & mematikan HTTP
/ip service set www-ssl address=192.xxx.xxx.0/24 disabled=no
/ip service disable www

# 4. Memaksa penggunaan enkripsi SSH modern (menolak cipher lemah)
/ip ssh set strong-crypto=yes
```

📄 **Laporan Lengkap:** Silakan buka file PDF dokumen audit di repositori ini untuk rincian analisis dan bukti teknis.
