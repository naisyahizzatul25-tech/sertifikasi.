# 🏆 Sertifikasi & Kredensial Teknologi

Repositori ini mendokumentasikan kumpulan sertifikasi, *digital badge*, dan ringkasan pembelajaran yang telah diselesaikan.

**Disusun oleh:** Naisyah Izzatul Jannah K  
**Program Studi:** Informatika – Universitas Teknologi Digital Indonesia  

---

## Daftar Sertifikasi & Badge

| No | Judul Sertifikat / Badge | Penerbit | Tanggal | Verifikasi |
| :- | :--- | :--- | :--- | :--- |
| 1 | Introduction to Distributed SQL | Yugabyte University | Desember 2026 | [Link Verifikasi](ISI_LINK_KREDENSIAL_1) |
| 2 | **Practitioner: Introduction to YugabyteDB** | Yugabyte University | Desember 2026 | [Link Verifikasi](ISI_LINK_KREDENSIAL_2) |

---

### 1. Introduction to Distributed SQL

<p align="center">
  <img src="sertifikat/introduction-to-distributed-sql.png" alt="Introduction to Distributed SQL" width="240"/>
</p>

* **Penerbit:** Yugabyte University
* **Tautan Verifikasi Resmi:** ISI_LINK_KREDENSIAL_1
* **Ringkasan Kompetensi & Materi:**
  * **Konsep Dasar Distributed SQL:** Memahami perbedaan database SQL tradisional, NoSQL, dan Distributed SQL.
  * **Transaksi Terdistribusi & ACID:** Memahami bagaimana transaksi lintas-node tetap menjaga jaminan ACID secara penuh.
  * **Sharding & Replikasi:** Mengenal pembagian data (*sharding/tablets*) dan dasar replikasi antar-*node* agar sistem tetap tahan gangguan.

---

### 2. Practitioner: Introduction to YugabyteDB

<p align="center">
  <img src="sertifikat/introduction-to-yugabytedb-practitioner.png" alt="YugabyteDB Practitioner: Introduction to YugabyteDB" width="240"/>
</p>

* **Penerbit:** Yugabyte University
* **Tautan Verifikasi Resmi:** ISI_LINK_KREDENSIAL_2
* **Ringkasan Kompetensi & Materi:**
  * **Arsitektur Cluster & Universe:** Memahami struktur *YugabyteDB Universe*, *cluster*, *node*, serta peran komponen utama seperti *YB-Master* dan *YB-TServer*.
  * **API & Penyimpanan Terdistribusi:** Mengenal API relasional **YSQL** (kompatibel PostgreSQL), pembagian data menjadi *tablet*, dan lapisan penyimpanan terdistribusi.
  * **Replikasi Raft & Fault Tolerance:** Memahami konsensus **Raft** antar *tablet-peers* (*leader* dan *follower*), replikasi *synchronous* dalam *cluster* vs *asynchronous* lintas-*cluster*, serta perhitungan *Replication Factor* ($\text{RF} = 2k + 1$) untuk toleransi kegagalan[cite: 17, 18].
