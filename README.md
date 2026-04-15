# Tugas Lab Docker: WordPress CMS dengan Redis Cache

---

## 1. Langkah Menjalankan Stack

1. Clone repository ini.
2. Jalankan perintah: `docker-compose up -d`.
3. Akses WordPress di `http://localhost:8000`.

## 2. Dokumentasi Screenshot

### A. WordPress Login

![Login Page](img/Screenshot1.png)

### B. WordPress Dashboard

![Dashboard](img/Screenshot2.png)

### C. Docker Containers Running (docker ps)

![Docker PS](img/Screenshot3.png)

### D. Redis CLI Ping Test

![Redis Ping](img/Screenshot4.png)

### E. Redis Object Cache Connected

![Redis Connected](img/Screenshot5.png)

### F. Post Page

![POST](img/Screenshot6.png)

---

## 3. Jawaban Pertanyaan

1. **Kenapa perlu volume untuk MySQL?** Volume diperlukan agar data database tetap tersimpan secara permanen di host machine. Tanpa volume, data akan hilang saat container dihapus (ephemeral).

2. **Apa fungsi `depends_on`?** Untuk mengatur urutan startup service. Memastikan MySQL dan Redis berjalan lebih dulu sebelum WordPress mencoba melakukan koneksi.

3. **Bagaimana cara WordPress container connect ke MySQL?** Melalui Docker Networking, WordPress menggunakan nama service `mysql` (sebagai hostname) yang didefinisikan di docker-compose.yml.

4. **Apa keuntungan pakai Redis untuk WordPress?** Mempercepat loading website dengan menyimpan object cache di RAM, sehingga mengurangi query langsung ke database MySQL.
