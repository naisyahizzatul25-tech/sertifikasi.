# 🏆 Sertifikasi & Kredensial Teknologi

Repositori ini mendokumentasikan kumpulan sertifikasi, *digital badge*, dan ringkasan pembelajaran yang telah diselesaikan.

**Disusun oleh:** Naisyah Izzatul Jannah K  
**Program Studi:** Informatika – Universitas Teknologi Digital Indonesia  

---

## 📌 Daftar Sertifikasi

| No | Nama Sertifikasi / Badge | Penerbit | Tanggal Terbit | Verifikasi |
| :--- | :--- | :--- | :--- | :--- |
| 1 | **Practitioner: Introduction to Distributed SQL** | YugabyteDB University | Desember 2026 | [Lihat Kredensial Resmi](https://www.credential.net/07a6f65c-ae18-4440-8222-1d903c472c8c) |

---

## 🎓 YugabyteDB University

### Practitioner: Introduction to Distributed SQL

<p align="center">
 <img width="400" height="400" alt="a93bf3f2-b686-4952-8f10-9670f1c80cc9" src="https://github.com/user-attachments/assets/3bb2f968-08d2-46ad-91d0-761c189edca0" />
</p>

* **Penerbit:** Yugabyte University (via Accredible)
* **Tautan Verifikasi Resmi:** https://www.credential.net/07a6f65c-ae18-4440-8222-1d903c472c8c
* **Ringkasan Kompetensi & Materi:**
  * **Arsitektur Distributed SQL:** Memahami perbedaan database relasional tradisional, NoSQL, dan Distributed SQL (SQL API, *distributed data storage*, *distributed query execution*, dan *distributed ACID transactions*).
  * **Replikasi & Konsistensi:** Konsep *strong consistency* menggunakan konsensus terdistribusi dibandingkan *eventual consistency*.
  * **Toleransi Kegagalan (*Fault Tolerance*):** Cara cluster database terdistribusi mendistribusikan *shard* data antar-node sehingga tetap tangguh saat terjadi gangguan node.
  * **Network Partition & CAP Theorem:** Memahami kondisi *network partition* dalam cluster serta pertukaran (*trade-off*) antara *Consistency* dan *Availability* berdasarkan *CAP theorem*.
 

| 2 | Practitioner: Introduction to YugabyteDB | Yugabyte University | [Verifikasi](LINK_KREDENSIAL_ANDA) |

---

### 2. Practitioner: Introduction to YugabyteDB

<p align="center">
  <img width="400" height="400" alt="b4683819-76ff-4142-8130-e7a72e739459" src="https://github.com/user-attachments/assets/6e495ba1-f1a2-422b-a35a-848c818e862c" />
</p>

* **Penerbit:** Yugabyte University
* **Tautan Verifikasi Resmi:** [Masukkan Link Kredensial / Accredible di sini]
* **Ringkasan Kompetensi & Materi:**
  * **Arsitektur Cluster & Universe:** Memahami struktur *YugabyteDB Universe*, *cluster*, *node*, serta peran komponen utama seperti *YB-Master* dan *YB-TServer*
  * **API & Penyimpanan Terdistribusi:** Mengenal API relasional **YSQL** (kompatibel PostgreSQL), pembagian data menjadi *tablet*, dan lapisan penyimpanan terdistribusi
  * **Replikasi Raft & Fault Tolerance:** Memahami konsensus **Raft** antar *tablet-peers* (*leader* dan *follower*), replikasi *synchronous* dalam *cluster* vs *asynchronous* lintas-*cluster*, serta perhitungan *Replication Factor* ($\text{RF} = 2k + 1$) untuk toleransi kegagalan[cite: 1, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17]
