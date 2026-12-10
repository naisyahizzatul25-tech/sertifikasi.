# 🏆 Sertifikasi & Kredensial Teknologi

Repositori ini mendokumentasikan kumpulan sertifikasi, *digital badge*, dan ringkasan pembelajaran yang telah diselesaikan.

**Disusun oleh:** Naisyah Izzatul Jannah K  
**Program Studi:** Informatika – Universitas Teknologi Digital Indonesia  

---

## Daftar Sertifikasi & Badge

| No | Judul Sertifikat / Badge | Penerbit | Tanggal | Verifikasi |
| :- | :--- | :--- | :--- | :--- |
| 1 | Introduction to Distributed SQL | Yugabyte University | Desember 2026 | [Link Verifikasi](https://www.credential.net/07a6f65c-ae18-4440-8222-1d903c472c8c#acc.PKJCqyjs) |
| 2 | **Practitioner: Introduction to YugabyteDB** | Yugabyte University | Desember 2026 | [Link Verifikasi](https://www.credential.net/2d1787b6-e318-4366-ae78-53660768d071#acc.fnGJ8wPb) |

---

### 1. Introduction to Distributed SQL

<p align="center">
 <img width="400" height="400" alt="a93bf3f2-b686-4952-8f10-9670f1c80cc9" src="https://github.com/user-attachments/assets/85aea7c1-44bd-4b33-ace2-a0c229e2a337" />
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
<img width="400" height="400" alt="b4683819-76ff-4142-8130-e7a72e739459" src="https://github.com/user-attachments/assets/6d2703c7-094d-4b60-b5eb-aa4a74a2ddc9" />
</p>

* **Penerbit:** Yugabyte University
* **Tautan Verifikasi Resmi:** ISI_LINK_KREDENSIAL_2
* **Ringkasan Kompetensi & Materi:**
  * **Arsitektur Cluster & Universe:** Memahami struktur *YugabyteDB Universe*, *cluster*, *node*, serta peran komponen utama seperti *YB-Master* dan *YB-TServer*.
  * **API & Penyimpanan Terdistribusi:** Mengenal API relasional **YSQL** (kompatibel PostgreSQL), pembagian data menjadi *tablet*, dan lapisan penyimpanan terdistribusi.
  * **Replikasi Raft & Fault Tolerance:** Memahami konsensus **Raft** antar *tablet-peers* (*leader* dan *follower*), replikasi *synchronous* dalam *cluster* vs *asynchronous* lintas-*cluster*, serta perhitungan *Replication Factor* ($\text{RF} = 2k + 1$) untuk toleransi kegagalan[cite: 17, 18].
