<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/banner-light.svg" />
  <img alt="Yahya Zulfikri — Founder dan Systems Engineer di ZEDLABS Teknologi Indonesia" src="./assets/banner-dark.svg" width="100%" />
</picture>

<p align="center">
  <a href="https://zedlabs.id"><img src="https://img.shields.io/badge/ZEDLABS-zedlabs.id-000079?style=flat-square" alt="Situs ZEDLABS" /></a>
  <a href="https://github.com/ZEDLABS-TEKNOLOGI-INDONESIA"><img src="https://img.shields.io/badge/Organisasi-ZEDLABS--TEKNOLOGI--INDONESIA-161b22?style=flat-square&logo=github&logoColor=ffffff" alt="Organisasi GitHub ZEDLABS" /></a>
  <a href="https://www.linkedin.com/in/zulfikriyahya"><img src="https://img.shields.io/badge/LinkedIn-zulfikriyahya-0a66c2?style=flat-square&logo=linkedin&logoColor=ffffff" alt="LinkedIn Yahya Zulfikri" /></a>
  <a href="mailto:dev@zedlabs.id"><img src="https://img.shields.io/badge/Email-dev%40zedlabs.id-e8971b?style=flat-square&logo=gmail&logoColor=ffffff" alt="Email dev@zedlabs.id" /></a>
</p>

---

### Tentang

Saya **Yahya Zulfikri**, pendiri dan arsitek sistem di **[ZEDLABS Teknologi Indonesia](https://github.com/ZEDLABS-TEKNOLOGI-INDONESIA)** sekaligus Teknisi TI di **MTs Negeri 1 Pandeglang**, Banten. Sejak 2017, saya merancang dan membangun perangkat lunak produksi dari lapisan infrastruktur hingga antarmuka pengguna — mencakup layanan web multi-tenant, aplikasi desktop dan mobile native, perangkat keras IoT, serta pengelolaan server Linux.

Fokus utama saya saat ini adalah membangun ekosistem layanan pendidikan dan operasional instansi yang terintegrasi melalui arsitektur microservices berbasis **Go**, frontend **Astro SSR + React**, basis data **PostgreSQL multi-tenant (RLS)**, dan infrastruktur **Proxmox LXC** yang ringan serta terukur.

---

### Arsitektur Produksi

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/arsitektur-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/arsitektur-light.svg" />
  <img alt="Diagram arsitektur produksi ekosistem zulfikriyahya dan ZEDLABS Teknologi Indonesia" src="./assets/arsitektur-dark.svg" width="100%" />
</picture>

---

### Teknologi yang Digunakan

Daftar berikut disusun langsung dari stack produksi di repositori [@zulfikriyahya](https://github.com/zulfikriyahya?tab=repositories) dan [@ZEDLABS-TEKNOLOGI-INDONESIA](https://github.com/ZEDLABS-TEKNOLOGI-INDONESIA).

| Lapisan | Teknologi & Standar | Peran di Proyek |
|---|---|---|
| **Bahasa Utama** | Go, TypeScript, JavaScript, Rust, Kotlin, Dart, Python, PHP, C/C++, PL/pgSQL, Shell | Layanan backend, web, desktop native, mobile, firmware mikrokontroler, dan otomasi sistem |
| **Web & Desain** | Astro SSR (`@astrojs/node`), React 19, Tailwind CSS v4, GitHub Primer, MDX, PWA, Playwright | Portal instansi, panel admin MPA/Islands, sistem desain terang/gelap, pengujian lintas viewport |
| **Desktop & Mobile** | Gio (Go), Wails v2, Tauri (Rust), Kotlin Android, Flutter, NSIS | Utilitas desktop Linux/Windows offline, aplikasi mobile instansi, dan kemasan installer |
| **Backend & API** | Go `net/http`, `pgx/v5`, `sqlc`, OpenAPI 3.1, Transactional Outbox, Node.js, Laravel (legacy) | Microservices terpisah (`api`, `worker`, `migrasi`), gateway WhatsApp, dan layanan integrasi |
| **Data & Cache** | PostgreSQL (`FORCE RLS`, PgBouncer, pgBackRest), Redis (ACL), SQLite | Basis data terpusat multi-tenant, manajemen sesi, rate limit fail-closed, dan penyimpanan offline |
| **Keamanan** | JWT EdDSA, Argon2id, TOTP MFA, HMAC-SHA256 v2, AES-256-GCM, Audit Hash-Chain | Autentikasi berputar, isolasi tenant lintas instansi, enkripsi data sensitif, dan log audit utuh |
| **Infrastruktur** | Proxmox VE (LXC), Debian Linux, systemd, Nginx, Cloudflare (Tunnel, DNS, CDN), Makefile, GitHub Actions, UPX | Isolasi kontainer native tanpa Docker, deploy atomik idempoten, dan otomasi CI/CD |
| **IoT & Perangkat** | ESP32, Arduino, Raspberry Pi, RFID/NFC, Bluetooth, LoRa, Rust Serial Bridge, ADB, scrcpy | Mesin presensi fisik, jembatan serial RFID/SDCard, kiosk, bel otomatis, dan utilitas Android USB |

<p align="center">
  <img src="https://img.shields.io/badge/Go-161b22?style=flat-square&logo=go&logoColor=00ADD8" alt="Go" />
  <img src="https://img.shields.io/badge/TypeScript-161b22?style=flat-square&logo=typescript&logoColor=3178C6" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Rust-161b22?style=flat-square&logo=rust&logoColor=F74C00" alt="Rust" />
  <img src="https://img.shields.io/badge/Kotlin-161b22?style=flat-square&logo=kotlin&logoColor=7F52FF" alt="Kotlin" />
  <img src="https://img.shields.io/badge/Flutter-161b22?style=flat-square&logo=flutter&logoColor=02569B" alt="Flutter" />
  <img src="https://img.shields.io/badge/Python-161b22?style=flat-square&logo=python&logoColor=3776AB" alt="Python" />
  <img src="https://img.shields.io/badge/PHP-161b22?style=flat-square&logo=php&logoColor=777BB4" alt="PHP" />
  <img src="https://img.shields.io/badge/C%2FC%2B%2B-161b22?style=flat-square&logo=cplusplus&logoColor=00599C" alt="C/C++" />
  <img src="https://img.shields.io/badge/Shell-161b22?style=flat-square&logo=gnubash&logoColor=ffffff" alt="Shell" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Astro-161b22?style=flat-square&logo=astro&logoColor=FF5D01" alt="Astro" />
  <img src="https://img.shields.io/badge/React-161b22?style=flat-square&logo=react&logoColor=61DAFB" alt="React" />
  <img src="https://img.shields.io/badge/Tailwind_CSS-161b22?style=flat-square&logo=tailwindcss&logoColor=06B6D4" alt="Tailwind CSS" />
  <img src="https://img.shields.io/badge/Tauri-161b22?style=flat-square&logo=tauri&logoColor=FFC131" alt="Tauri" />
  <img src="https://img.shields.io/badge/PostgreSQL-161b22?style=flat-square&logo=postgresql&logoColor=4169E1" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/Redis-161b22?style=flat-square&logo=redis&logoColor=DC382D" alt="Redis" />
  <img src="https://img.shields.io/badge/SQLite-161b22?style=flat-square&logo=sqlite&logoColor=0F80CC" alt="SQLite" />
  <img src="https://img.shields.io/badge/Proxmox-161b22?style=flat-square&logo=proxmox&logoColor=E57000" alt="Proxmox" />
  <img src="https://img.shields.io/badge/Debian-161b22?style=flat-square&logo=debian&logoColor=A81D33" alt="Debian" />
  <img src="https://img.shields.io/badge/Nginx-161b22?style=flat-square&logo=nginx&logoColor=009639" alt="Nginx" />
  <img src="https://img.shields.io/badge/Cloudflare-161b22?style=flat-square&logo=cloudflare&logoColor=F38020" alt="Cloudflare" />
  <img src="https://img.shields.io/badge/ESP32-161b22?style=flat-square&logo=espressif&logoColor=E7352C" alt="ESP32" />
  <img src="https://img.shields.io/badge/Raspberry_Pi-161b22?style=flat-square&logo=raspberrypi&logoColor=A22846" alt="Raspberry Pi" />
</p>

---

### Proyek Publik Pilihan

| Proyek | Stack | Ringkasan |
|---|---|---|
| [zedlabs-android](https://github.com/zulfikriyahya/zedlabs-android) | `Go` `Gio` `ADB` `scrcpy` | Aplikasi desktop Linux & Windows untuk pencadangan satu arah terverifikasi SHA-256, transfer berkas, dan mirroring Android via USB. |
| [zedlabs-wedding-service](https://github.com/ZEDLABS-TEKNOLOGI-INDONESIA/zedlabs-wedding-service) | `Astro` `React` `TypeScript` `SQLite` | Platform undangan pernikahan interaktif dengan manajemen tamu, RSVP real-time, dan notifikasi otomatis. |
| [sirkulasi-ompreng](https://github.com/ZEDLABS-TEKNOLOGI-INDONESIA/sirkulasi-ompreng) | `Go` `Wails v2` `SQLite` `RFID` | Aplikasi desktop offline pencatatan sirkulasi Makanan Bergizi Gratis (MBG) berbasis kartu RFID dengan ekspor Excel dan PDF. |
| [kartu-madrasah](https://github.com/ZEDLABS-TEKNOLOGI-INDONESIA/kartu-madrasah) | `Go` `SVG` `Inkscape` | Generator massal kartu identitas standar KTP dari templat SVG dan data CSV. |
| [rfid_bridge](https://github.com/ZEDLABS-TEKNOLOGI-INDONESIA/rfid_bridge) & [sdcard_bridge](https://github.com/ZEDLABS-TEKNOLOGI-INDONESIA/sdcard_bridge) | `Rust` `Serial` `Embedded` | Jembatan perangkat keras serial lintas platform untuk pembaca kartu RFID dan pengelolaan SD Card perangkat. |
| [class-monitoring](https://github.com/ZEDLABS-TEKNOLOGI-INDONESIA/class-monitoring) | `ESP32` `LoRa` `Bluetooth` `PHP` | Sistem pemantauan kehadiran berbasis IoT dengan notifikasi WhatsApp otomatis ke orang tua dan pengelola. |
| [koding-penggalang](https://github.com/zulfikriyahya/koding-penggalang) | `Python` `CLI` `GUI` | Modul belajar, latihan soal, dan penguji otomatis untuk Lomba Coding Python Pramuka Penggalang (SMP/MTs). |
| [router-setup](https://github.com/ZEDLABS-TEKNOLOGI-INDONESIA/router-setup) & [dokumentasi-debian-12](https://github.com/ZEDLABS-TEKNOLOGI-INDONESIA/dokumentasi-debian-12) | `Linux` `Shell` `MDX` | Skrip konfigurasi router WiFi-to-LAN pada Linux serta panduan pengelolaan server dan desktop Debian. |

---

### Rekam Jejak

| Periode | Peran & Instansi | Fokus Utama |
|---|---|---|
| **2017 — Sekarang** | Independent Systems & Full-Stack Engineer | Perancangan aplikasi web, desktop, otomasi, dan konsultasi sistem secara langsung. |
| **2018 — Sekarang** | Founder & Lead Architect, **ZEDLABS Teknologi Indonesia** | Pengembangan ekosistem layanan multi-tenant, integrasi WhatsApp, pembayaran, dan perangkat keras sekolah/instansi. |
| **2022 — Sekarang** | Teknisi TI, **MTs Negeri 1 Pandeglang** | Pengelolaan infrastruktur jaringan, server lokal, sistem informasi madrasah, dan pembinaan talenta koding siswa. |

---

### Aktivitas Kontribusi

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/zulfikriyahya/zulfikriyahya/output/github-snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/zulfikriyahya/zulfikriyahya/output/github-snake-light.svg" />
  <img alt="Grafik kontribusi GitHub zulfikriyahya" src="https://raw.githubusercontent.com/zulfikriyahya/zulfikriyahya/output/github-snake-dark.svg" width="100%" />
</picture>

---

<p align="center">
  <sub>ZEDLABS Teknologi Indonesia · Banten, Indonesia · <a href="https://zedlabs.id">zedlabs.id</a> · <a href="mailto:dev@zedlabs.id">dev@zedlabs.id</a></sub>
</p>
