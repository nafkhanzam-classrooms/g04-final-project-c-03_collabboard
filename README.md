[![Review Assignment Due Date](https://classroom.github.com/assets/deadline-readme-button-22041afd0340ce965d47ae6ef1cefeee28c7c493a6346c4f15d667ab976d596c.svg)](https://classroom.github.com/a/90Mprfp5)
# Network Programming - Final Project [G04]

## Anggota Kelompok

| Nama | NRP | Kelas |
| --- | --- | --- |
| Muhammad Quthbi Danish Abqori | 5025241036 | C |
| Muhammad Zaky Zein | 5025241148 | C |
| Isabella Sienna Sulisthio | 5025241199 | C |

## Link Youtube (Unlisted)

Link ditaruh di bawah ini

```
https://youtu.be/0OBAInCHwBc
```

---

# CollabBoard

## 1. Penjelasan Program

CollabBoard adalah aplikasi papan tulis kolaboratif secara *real-time* yang memungkinkan beberpa pengguna untuk menggambar, menuliskan pesan, dan melakukan brainstorming secara bersamaan dalam satu kanvas yang sama. Aplikasi ini terinspirasi dari Figma Jam dan Discord Activities Whiteboard yang menyediakan berbagai fitur interaktif, seperti *drawing primitives* berupa pensil, *shape*, *text*, dan *arrow*, pelacakan posisi kursor pengguna secara *real-time*, komunikasi berbasis kursor melalui fitur *chat* antar user, upload gambar, dan mekanisme undo/redo. Seluruh perubahan yang dilakukan pada kanvas akan disinkronisasi secara langsung menggunakan protokol websocket untuk memastikan konsistensi data antar pengguna.

Dalam implementasinya, CollabBoard menerapkan arsitektur client-server terdistribusi dengan beberapa server backend berbasis Python asinkron yang berjalan di belakang Nginx sebagai reverse proxy dan pengatur lalu lintas permintaan. Sisi frontend dikembangkan sebagai aplikasi berbasis web menggunakan HTML5, CSS, dan JavaScript untuk menangani proses rendering dan interaksi pengguna terhadap kanvas. Selain itu, dari sisi pengelolaan data, CollabBoard menggunakan PostgreSQL sebagai DBMS untuk menyimpan data secara permanen dan Redis Pub/Sub sebagai mekanisme komunikasi antar server dalam melakukan sinkronisasi event secara *real-time*, dan digunakan untuk mengelola data sementara (*ephemeral state,* contoh: aktivitas pengguna dan perubahan kanvas yang perlu diforward ke seluruh pengguna yang bergabung ke room yang sama). Selain itu, CollabBoard juga menerapkan mekanisme penghapusan otomatis terhadap kanvas yang tidak mengalami aktivitas selama 24 jam untuk mengoptimalkan penggunaan storage. 


## 2. Arsitektur Tingkat Tinggi

```mermaid
graph TB
    subgraph Clients ["Klien Browser"]
        C1["Klien A<br/>(HTML5 Canvas + JS)"]
        C2["Klien B<br/>(HTML5 Canvas + JS)"]
        C3["Klien N<br/>(HTML5 Canvas + JS)"]
    end

    subgraph LB ["Nginx Reverse Proxy"]
        NGINX["Terminasi TLS<br/>+ Load Balancer<br/>(ip_hash)"]
    end

    subgraph Backends ["Server WebSocket Python"]
        B1["Backend 1"]
        B2["Backend 2"]
    end

    subgraph Infra ["Infrastruktur Bersama"]
        REDIS["Redis<br/>(pub/sub + sesi)"]
        PG["PostgreSQL<br/>(penyimpanan persisten)"]
        FS["Volume Bersama<br/>(canvases/room_id/images/)"]
    end

    C1 <-->|"WSS"| NGINX
    C2 <-->|"WSS"| NGINX
    C3 <-->|"WSS"| NGINX

    NGINX <-->|"WS"| B1
    NGINX <-->|"WS"| B2

    B1 <--> REDIS
    B2 <--> REDIS
    B1 <--> PG
    B2 <--> PG
    B1 <--> FS
    B2 <--> FS
```

### 2.1 Network Protocol — Framing WebSocket

Semua pesan dikirim sebagai **frame teks WebSocket** yang berisi satu objek JSON dalam encoding UTF-8. WebSocket menyediakan framing pesan bawaan (RFC 6455), sehingga tidak diperlukan awalan panjang di tingkat aplikasi.

- Setiap frame teks WebSocket berisi tepat satu pesan JSON.
- Field `"type"` dalam objek JSON berfungsi sebagai pembeda pesan.
- Untuk data biner (unggahan gambar), byte gambar di-**encode base64** dalam payload JSON.

---

## 3. Tanggung Jawab Komponen

### 3.1 Komponen Server

| Komponen | Tanggung Jawab |
|----------|----------------|
| **WebSocket Handler** | Menerima koneksi WebSocket; mengelola state per-koneksi; merutekan JSON masuk ke Room Manager / Sync Engine; menangani cleanup saat koneksi terputus. Menggantikan TCP Connection Manager sebelumnya. |
| **Room Manager** | Membuat / menghapus ruangan; melacak keanggotaan; memberlakukan batas pengguna maksimum (global via PostgreSQL); menghasilkan kode ruangan |
| **Sync Engine** | Menerima operasi klien; menetapkan nomor urutan global via increment PostgreSQL atomik; menyiarkan ke peer WebSocket lokal dan mempublikasikan ke Redis pub/sub untuk relay lintas-server; mempertahankan state kanvas otoritatif di PostgreSQL |
| **Persistence Engine** | Menserialisasi state kanvas ke tabel `saved_canvases` PostgreSQL; menyimpan gambar yang diunggah ke filesystem bersama; menangani permintaan simpan/muat; menjalankan penyimpanan otomatis berkala (dengan Redis distributed lock untuk mencegah duplikasi) |
| **Cleanup Scheduler** | Task async yang berjalan setiap 6 jam (dengan Redis distributed lock); menghapus ruangan yang `last_activity`-nya melebihi 24 jam via PostgreSQL `DELETE` dengan `ON DELETE CASCADE` |
| **Static File Server** | Melayani aset frontend browser (HTML, CSS, JS) melalui HTTP |

### 3.2 Komponen Klien (Browser)

| Komponen | Tanggung Jawab |
|----------|----------------|
| **WebSocket Layer** (`app.js`) | Terhubung ke `wss://<host>/ws`; mengirim/menerima pesan JSON; menangani `onopen`, `onmessage`, `onclose`; mengimplementasikan koneksi ulang dengan exponential backoff |
| **Canvas Renderer** (`canvas.js`) | Elemen HTML5 `<canvas>` dengan `CanvasRenderingContext2D`; merender semua objek gambar, kursor jarak jauh, gelembung obrolan kursor, dan gambar yang diunggah |
| **Tool Manager** (`tools.js`) | Mengelola state alat aktif (pensil, persegi panjang, lingkaran, dll.); menerjemahkan event `mousedown`/`mousemove`/`mouseup` menjadi operasi menggambar |
| **Color Picker** | HTML `<input type="color">`; menyimpan warna garis dan isian saat ini |
| **Undo/Redo Manager** (`undo.js`) | Mempertahankan tumpukan aksi lokal; mengirim operasi undo/redo ke server via WebSocket |
| **Image Handler** | HTML `<input type="file" accept="image/png,image/jpeg">`; membaca dan mengkode gambar dengan base64 via API `FileReader`; mengirim operasi unggah |
| **UI Controller** (`ui.js`) | Toolbar, status bar, modal bergabung/buat ruangan, daftar peserta, input obrolan kursor |

---

## 4. Siklus Hidup Ruangan

```mermaid
stateDiagram-v2
    [*] --> Creating: Klien mengirim CREATE_ROOM
    Creating --> Active: Server menetapkan room_id
    Active --> Active: Pengguna bergabung / keluar
    Active --> Empty: Pengguna terakhir keluar
    Empty --> Active: Pengguna baru bergabung dalam 24 jam
    Empty --> Expired: 24 jam tidak aktif
    Expired --> [*]: Server menghapus data kanvas
```

| Event | Aksi |
|-------|----------|
| **Buat Ruangan** | Klien mengirim `create_room` dengan nama pengguna. Server membuat `room_id` alfanumerik 6 karakter, membuat state kanvas kosong, dan merespons dengan `room_created` yang berisi room_id. |
| **Bergabung ke Ruangan** | Klien mengirim `join_room` dengan room_id dan nama pengguna. Server memvalidasi bahwa ruangan ada dan di bawah kapasitas (8 pengguna). Jika berhasil, server mengirimkan snapshot kanvas penuh ke yang bergabung, lalu menyiarkan `user_joined` ke semua pengguna lain. |
| **Keluar dari Ruangan** | Klien mengirim `leave_room` atau koneksi terputus. Server menghapus pengguna dari ruangan, menyiarkan `user_left`, dan menghapus kursor mereka. |
| **Pengguna Terakhir Keluar** | Server memicu penyimpanan otomatis kanvas. State ruangan tetap ada di memori selama 5 menit (masa tenggang), kemudian dihapus. Data kanvas tetap tersimpan di disk. |
| **Bergabung Kembali ke Ruangan Kosong** | Jika data kanvas ada di disk, server memuatnya dan membuat ulang state ruangan di memori. |
| **Kedaluwarsa Ruangan** | Cleanup Scheduler memeriksa timestamp `last_activity`. Jika lebih dari 24 jam, seluruh direktori `canvases/<room_id>/` dihapus. |

---

## 5. Siklus Hidup Kanvas

```mermaid
stateDiagram-v2
    [*] --> Empty: Ruangan dibuat
    Empty --> Dirty: Operasi gambar pertama
    Dirty --> Dirty: Lebih banyak operasi
    Dirty --> Saved: Penyimpanan otomatis atau manual
    Saved --> Dirty: Operasi baru setelah simpan
    Saved --> Loaded: Muat dari disk
    Dirty --> Loaded: Muat dari disk menimpa
    Loaded --> Dirty: Operasi baru setelah muat
    Saved --> Expired: 24 jam tidak aktif
    Expired --> [*]: Dihapus
```

| Event | Aksi |
|-------|----------|
| **Operasi Menggambar** | Objek ditambahkan/dimodifikasi di kanvas. Timestamp `last_activity` diperbarui. Kanvas ditandai dirty. |
| **Penyimpanan Otomatis** | Dipicu setiap **60 detik** jika kanvas dalam keadaan dirty. Menulis `canvas.json` + file gambar ke disk. Menandai kanvas sebagai clean. |
| **Simpan Manual** | Klien mengirim `save_canvas`. Server segera menyimpan ke disk terlepas dari status dirty. Server merespons dengan `save_ack` dan timestamp. |
| **Muat Kanvas** | Klien mengirim `load_canvas` dengan room_id. Server membaca `canvas.json` dari disk, mengganti state dalam memori, dan menyiarkan snapshot kanvas penuh ke semua klien di ruangan. |
| **Ekspor** | Hanya di sisi klien. Klien merender kanvas ke gambar PIL dan menyimpan sebagai PNG secara lokal. Tidak melibatkan server. |

### 5.1 Struktur State Kanvas (Dalam Memori)

Kanvas adalah **daftar objek yang berurutan**. Setiap objek memiliki:

| Field | Deskripsi |
|-------|-----------|
| `obj_id` | String UUID, unik secara global |
| `obj_type` | Salah satu dari: `pencil`, `text`, `rectangle`, `circle`, `line`, `arrow`, `heart`, `image` |
| `created_by` | `user_id` (UUID) dari pembuat — merujuk ke tabel `users` |
| `created_at` | Timestamp ISO 8601 |
| `z_index` | Integer untuk urutan gambar (lebih tinggi = di atas) |
| `color` | String hex RGB, misalnya `"#FF5733"` |
| `stroke_width` | Integer, dalam piksel |
| `properties` | Properti khusus per tipe (lihat di bawah) |

**Properti khusus per tipe:**

| Tipe | Properti |
|------|----------|
| `pencil` | `points: [[x,y], ...]` — daftar pasangan koordinat |
| `text` | `x, y, content, font_size` |
| `rectangle` | `x, y, width, height, fill_color` (nullable) |
| `circle` | `cx, cy, radius, fill_color` (nullable) |
| `line` | `x1, y1, x2, y2` |
| `arrow` | `x1, y1, x2, y2` (dirender dengan kepala panah di x2,y2) |
| `heart` | `cx, cy, size` |
| `image` | `x, y, width, height, image_id` (merujuk ke file di disk) |

---

## 6. Model Sinkronisasi

### 6.1 Strategi: Siaran Otoritatif dari Server

Server memegang satu-satunya sumber kebenaran untuk state kanvas. Semua mutasi mengalir melalui server, yang menetapkan **nomor urutan** yang terus meningkat secara monoton dan menyiarkan ke setiap klien di ruangan.

```mermaid
sequenceDiagram
    participant A as Klien A
    participant S as Server
    participant B as Klien B

    A->>S: op: tambah objek
    S->>S: Tetapkan seq_num, perbarui state
    S->>A: op_ack dengan seq 42
    S->>B: op_broadcast dengan seq 42
```

### 6.2 Tipe Operasi

| Operasi | Deskripsi |
|---------|-----------|
| `add` | Menambahkan objek baru ke kanvas |
| `delete` | Menghapus objek berdasarkan `obj_id` |
| `modify` | Memperbarui properti objek yang ada (pembaruan parsial) |
| `cursor_move` | Memperbarui posisi kursor pengirim (tidak diurutkan, fire-and-forget) |
| `cursor_chat` | Menyiarkan pesan obrolan kursor |

### 6.3 Sinkronisasi Kursor

- Posisi kursor disiarkan dengan **laju terbatas 20 pembaruan/detik** per klien (interval minimum 50 ms).
- Pesan kursor **tidak diurutkan** dan **tidak disimpan**. Bersifat stateless fire-and-forget.
- Setiap pembaruan kursor berisi: nama pengguna, koordinat x, dan y.
- Server meneruskan pembaruan kursor ke semua klien lain di ruangan tanpa menyimpannya.

### 6.4 Cursor Chat

- Diaktifkan ketika pengguna menekan tombol `/` pada keyboard.
- Sebuah input teks kecil muncul di dekat kursor pengguna di klien mereka.
- Saat dikirim (Enter), klien mengirim pesan `cursor_chat` dengan nama pengguna, x, y, dan isi pesan.
- Server menyiarkan ke semua peer. Klien penerima menampilkan overlay gelembung ucapan di posisi yang ditentukan.
- Gelembung secara otomatis menghilang setelah **4 detik** di setiap klien penerima.

---

## 7. Model Persistensi

### 7.1 Tata Letak Penyimpanan

```
data/
└── canvases/
    ├── A1B2C3/
    │   ├── canvas.json          # state kanvas yang diserialisasi
    │   ├── meta.json            # metadata ruangan
    │   └── images/
    │       ├── img_uuid1.png
    │       └── img_uuid2.jpg
    └── X4Y5Z6/
        ├── canvas.json
        ├── meta.json
        └── images/
```

### Isi meta.json

| Field | Deskripsi |
|-------|-----------|
| `room_id` | Kode alfanumerik 6 karakter |
| `created_at` | Timestamp ISO 8601 |
| `last_activity` | Timestamp ISO 8601 (diperbarui setiap operasi dan saat pengguna bergabung/keluar) |
| `last_saved` | Timestamp ISO 8601 |
| `total_objects` | Jumlah integer objek di kanvas |

### 7.2 Penyimpanan Otomatis (Autosave)

1. Timer sisi server aktif setiap **60 detik**.
2. Untuk setiap ruangan aktif dengan `is_dirty = True`, server menserialisasi state kanvas ke `canvas.json` secara atomik (tulis ke `.tmp` lalu rename).
3. `meta.json` diperbarui dengan timestamp `last_saved` yang baru.
4. `is_dirty` dikembalikan ke `False`.

### 7.3 Alur Upload Gambar

1. Klien membaca file (maks 2 MB), mengkodenya dengan base64.
2. Klien mengirim operasi `add` dengan `obj_type: "image"` dan `image_data` berisi string base64.
3. Server mendekode data base64, menulis file ke `images/<uuid>.<ext>`.
4. Server hanya menyimpan referensi `image_id` di state kanvas (bukan base64 penuh).
5. Server menyiarkan operasi add dengan `image_id` (tanpa `image_data`).
6. Klien penerima meminta gambar via `image_request` dengan `image_id`.
7. Server merespons dengan `image_response` yang berisi data gambar berenkode base64.

### 7.4 Snapshot Kanvas Saat Bergabung

Saat klien bergabung ke ruangan, server mengirimkan state kanvas penuh:

1. Pesan `canvas_snapshot` yang berisi semua objek dan nomor urutan saat ini.
2. Untuk setiap objek gambar, klien harus meminta data gambar secara terpisah via `image_request`.

### 7.5 Penghapusan Otomatis

- Thread Cleanup Scheduler aktif setiap **6 jam**.
- Ia memindai semua file `meta.json` di bawah `data/canvases/`.
- Jika `last_activity` lebih dari **24 jam** dari waktu saat ini, seluruh direktori ruangan dihapus via `shutil.rmtree()`.
- Ruangan aktif (dengan klien yang terhubung) tidak pernah dihapus terlepas dari nilai `last_activity`.

---

## 8. Model Undo/Redo

### 8.1 Strategi: Tumpukan Aksi Lokal Per Pengguna

Setiap klien mempertahankan tumpukan undo dan redo masing-masing. Undo/redo hanya mempengaruhi objek yang dibuat atau dimodifikasi oleh pengguna tersebut.

```mermaid
graph LR
    subgraph Client Side
        US["Tumpukan Undo"]
        RS["Tumpukan Redo"]
    end

    US -->|"Ctrl+Z"| SEND["Kirim operasi inverse"]
    RS -->|"Ctrl+Y"| SEND2["Kirim operasi maju"]
    SEND --> SERVER["Server menerapkan dan menyiarkan"]
    SEND2 --> SERVER
```

### 8.2 Tabel Aksi

| Aksi | Tumpukan Undo | Tumpukan Redo | Efek Jaringan |
|------|---------------|---------------|---------------|
| Pengguna menggambar objek X | Push inverse: hapus X | Kosongkan | Kirim `add X` ke server |
| Pengguna menekan Ctrl+Z | Pop inverse, kirim | Push maju: tambah X | Kirim `delete X` ke server |
| Pengguna menekan Ctrl+Y | Push inverse: hapus X | Pop maju, kirim | Kirim `add X` ke server |
| Pengguna memodifikasi warna objek X | Push inverse: modifikasi X old_color | Kosongkan | Kirim `modify X` ke server |
| Pengguna menekan Ctrl+Z setelah modifikasi | Pop inverse, kirim | Push maju: modifikasi X new_color | Kirim `modify X` ke server |

### 8.3 Aturan

1. **Aksi baru mengosongkan tumpukan redo.** Setelah pengguna melakukan operasi baru, riwayat redo dihapus.
2. **Kedalaman tumpukan maksimum: 50 operasi.** Entri terlama dihapus ketika tumpukan melebihi 50.
3. **Undo objek yang sudah dihapus:** Jika objek telah dihapus oleh pengguna lain sementara itu, undo menjadi no-op. Server merespons dengan `op_rejected` dengan alasan `object_not_found` dan klien secara diam-diam membuang entri undo tersebut.
4. **Undo terbatas per pengguna.** Pengguna A tidak dapat meng-undo aksi Pengguna B.

---

## 9. Model Konkurensi

### 9.1 Arsitektur Async Server

```mermaid
graph TB
    LOOP["asyncio Event Loop"]
    LOOP --> WS1["ws_handler(Klien A)"]
    LOOP --> WS2["ws_handler(Klien B)"]
    LOOP --> WS3["ws_handler(Klien N)"]
    LOOP --> REDIS_SUB["Redis Subscriber"]
    LOOP --> AUTO["Task Penyimpanan Otomatis (60d)"]
    LOOP --> CLEAN["Task Cleanup (6j)"]

    WS1 --> PG["PostgreSQL<br/>(asyncpg pool)"]
    WS2 --> PG
    WS3 --> PG
    REDIS_SUB --> RELAY["Relay ke WebSocket lokal"]
```

### 9.2 Model Task Async

| Task | Jumlah | Tujuan |
|------|--------|--------|
| Event Loop | 1 per backend | Menjalankan semua coroutine async untuk satu instans backend |
| WebSocket Handler | 1 per klien | Loop `async for message in websocket`; mendeserialisasi JSON; mendispatch ke logika ruangan |
| Redis Subscriber | 1 per backend | Berlangganan ke channel ruangan; meneruskan siaran lintas-server ke koneksi WebSocket lokal |
| Task Penyimpanan Otomatis | 1 per backend | Loop `asyncio.sleep(60)`; mengiterasi ruangan dirty; dilindungi oleh Redis distributed lock |
| Task Cleanup | 1 per backend | Loop `asyncio.sleep(21600)`; menghapus ruangan yang sudah kedaluwarsa; dilindungi oleh Redis distributed lock |

### 9.3 Strategi Penguncian

| Sumber Daya | Tipe Kunci | Granularitas |
|-------------|------------|--------------|
| State kanvas ruangan (seq_counter) | Kunci tingkat baris PostgreSQL | Per-ruangan (atomik `UPDATE ... RETURNING`) |
| Pemeriksaan kapasitas ruangan (join) | Transaksi PostgreSQL `SERIALIZABLE` | Per-ruangan |
| Registri lintas-ruangan | PostgreSQL `SELECT COUNT(*)` | Global |
| Siklus penyimpanan otomatis | Redis `SETNX lock:autosave EX 55` | Global (satu backend sekaligus) |
| Siklus cleanup | Redis `SETNX lock:cleanup EX 21600` | Global (satu backend sekaligus) |

### 9.4 Resolusi Konflik

Karena server bersifat otoritatif dan menggunakan kunci tingkat baris PostgreSQL:

1. Semua operasi pada `seq_counter` ruangan **diserialisasi** melalui kunci tingkat baris PostgreSQL (`UPDATE rooms SET seq_counter = seq_counter + 1 ... RETURNING`). Operasi bersamaan dari backend berbeda menunggu kunci, memastikan pengurutan yang monoton.
2. Dua pengguna mengedit objek yang sama secara bersamaan: **last-write-wins**. Operasi `modify` kedua menimpa yang pertama.
3. Satu pengguna menghapus objek sementara pengguna lain memodifikasinya: penghapusan menang. Modifikasi menerima `op_rejected`.
4. Ini sengaja dibuat sederhana. Untuk 2–8 pengguna di papan tulis, konflik jarang terjadi dan last-write-wins sudah dapat diterima.

### 9.5 Konkurensi Klien

| Konteks | Tujuan |
|---------|--------|
| Thread utama (browser) | Event loop JavaScript; merender kanvas; menangani input pengguna; memproses pesan WebSocket |

Klien browser bersifat **single-threaded** (event loop JavaScript). Pesan WebSocket tiba via `ws.onmessage` dan diproses secara sinkron dalam event loop. Tidak diperlukan threading atau worker thread — model berbasis event browser menggantikan arsitektur tiga thread pada versi desktop.

---

## 10. Tanggung Jawab Tim

### 10.1 Penugasan Peran

| Anggota | Peran | Kepemilikan Utama |
|---------|-------|-------------------|
| **Muhammad Quthbi Danish Abqori** | Server & DevOps Engineer | Server WebSocket, Room Manager, konfigurasi Nginx, Docker Compose, integrasi Redis |
| **Muhammad Zaky Zein** | Frontend Engineer | UI Browser (HTML5 Canvas + JS), Canvas Renderer, Tool Manager, Color Picker, Image Handler |
| **Isabella Sienna Sulisthio** | Sync & Data Engineer | Sync Engine, persistensi PostgreSQL, Undo/Redo Manager, Cleanup Scheduler, Redis pub/sub |

### 10.2 Tanggung Jawab Bersama

- Format pesan WebSocket (disepakati pada Hari 1–2)
- Pengujian integrasi
- Perbaikan bug selama stabilisasi

### 10.3 Batas Kolaborasi

```mermaid
graph LR
    M1["Muhammad Quthbi Danish Abqori<br/>Server & DevOps"]
    M2["Muhammad Zaky Zein<br/>Frontend (Browser)"]
    M3["Isabella Sienna Sulisthio<br/>Sync & Data"]

    M1 <-->|"Kontrak pesan WebSocket"| M2
    M1 <-->|"API state ruangan + channel Redis"| M3
    M2 <-->|"Antarmuka Undo/Redo"| M3
```

---

## 11. Penjelasan Masing-Masing Komponen

### 11.1. Database

#### 11.1.1. ER Diagram

```
┌──────────────┐       ┌────────────────┐       ┌──────────────────┐
│    users     │       │     rooms      │       │  saved_canvases  │
├──────────────┤       ├────────────────┤       ├──────────────────┤
│ PK user_id   │       │ PK room_id     │◄──┐   │ PK save_id       │
│   username   │       │    created_at  │   │   │ FK room_id       │
│   color_hex  │       │   last_activity│   │   │    saved_at      │
│   created_at │       │    last_saved  │   │   │    save_type     │
└──────┬───────┘       │    is_dirty    │   │   │    snapshot_json │
       │               │    total_obj   │   │   │    total_objects │
       │               │    status      │   │   │    seq_at_save   │
       │               │    seq_counter │   │   └──────────────────┘
       │               └───────┬────────┘   │
       │                       │            │
       │  ┌────────────────┐   │            │
       │  │  room_members  │   │            │
       │  ├────────────────┤   │            │
       └─►│ FK user_id     │   │            │
          │ FK room_id     │◄──┘            │
          │    joined_at   │                │
          └────────────────┘                │
                                            │
┌──────────────────┐   ┌──────────────┐     │
│ canvas_objects   │   │    images    │     │
├──────────────────┤   ├──────────────┤     │
│ PK obj_id (UUID) │   │ PK image_id  │     │
│ FK room_id       │◄──┤ FK room_id   │     │
│ FK created_by    │   │ FK obj_id    │     │
│    obj_type      │   │    filename  │     │
│    z_index       │   │    mime_type │     │
│    color         │   │    file_size │     │
│    stroke_width  │   │   uploaded_at│     │
│    properties    │   └──────────────┘     │
│    created_at    │                        │
│    is_deleted    │                        │
└──────────────────┘                        │
                                            │
┌──────────────────┐                        │
│ action_history   │                        │
├──────────────────┤                        │
│ PK action_id     │                        │
│ FK room_id       │────────────────────────┘
│ FK user_id       │
│    seq_num       │
│    op_type       │
│    obj_id        │
│    forward_data  │
│    inverse_data  │
│    created_at    │
└──────────────────┘
```

#### 11.1.2. Custom Types

```sql
CREATE TYPE room_status AS ENUM ('active', 'empty', 'expired');
CREATE TYPE obj_type    AS ENUM ('pencil', 'text', 'rectangle', 'circle', 'line', 'arrow', 'heart', 'image');
CREATE TYPE op_type     AS ENUM ('add', 'delete', 'modify');
CREATE TYPE save_type   AS ENUM ('auto', 'manual');
CREATE TYPE mime_type   AS ENUM ('image/png', 'image/jpeg');
```

#### 11.1.3. Kegunaan Masing-Masing Table

- `users` ****: ****Sistem mencatat setiap user yang sedang terhubung. Tidak ada proses authentication, setiap user diidentifikasi melalui display name mereka. UUID primary key digunakan untuk menghindari ambiguitas jika terjadi duplikasi atau penggunaan ulang username.
- `rooms` : Digunakan untuk menyimpan metadata dari room. Setiap room memiliki kode 6 karakter alfanumerik. Komponen ini ter-mapping langsung dengan fields `meta.json` pada spesifikasi serta runtime state-nya.
- `room_members` : Berfungsi melacak user mana saja yang sedang berada di room tertentu. Komponen ini menerapkan batasan kapasitas maksimal 8 user. Data di dalam baris bersifat transient.
- `canvas_objects` : Digunakan untuk menyimpan seluruh drawing object pada canvas di dalam suatu room. Properti objek disimpan dalam format JSONB agar fleksibel terhadap berbagai jenis bentuk, sedangkan atribut z_index digunakan untuk menentukan urutan tampilan objek pada kanvas.
- `images` : Berfungsi melacak file gambar yang di-upload dan disimpan di dalam disk pada direktori `canvases/<room_id>/images/`, sekaligus menghubungkan gambar-gambar tersebut ke canvas objects masing-masing.
- `action_history` : Digunakan sebagai server-side operation log untuk memfasilitasi fungsi undo/redo. Setiap baris mencatat satu sequenced operation. Log ini menyimpan data forward dan inverse sebagai JSONB. Dibatasi maksimal 50 action untuk setiap user di dalam satu room.
- `saved_canvases` : Berfungsi menyimpan snapshot canvas dari fitur autosave (setiap 60 detik) dan manual save. Kolom `snapshot_json` menampung seluruh serialized canvas state dalam format JSONB untuk kebutuhan queryability dan serialization langsung ke clients.

### 11.2. Backend

#### 11.2.1. `main.py` (Entry Point)

- **`lifespan(app)`**: Mengatur proses yang berjalan saat server dinyalakan dan dimatikan. Ini mencakup inisialisasi *pool* database, koneksi Redis, serta menjalankan tugas latar belakang seperti *pub/sub subscriber* dan *autosave*.
- **`websocket_endpoint(websocket)`**: Menangani seluruh siklus hidup koneksi klien, mulai dari *handshake* (`hello`), validasi kapasitas server, hingga memproses berbagai jenis pesan (`ping`, `op`, `cursor_move`).

#### 11.2.2. `connection.py` (Manajemen Websocket)

- **`register()` & `disconnect()`**: Mendaftarkan klien baru dengan memberikan UUID v4, dan menghapusnya saat terputus.
- **`broadcast_to_room()`**: Mengirim pesan ke semua klien di ruangan tertentu yang terhubung ke server lokal tersebut.

#### 11.2.3. `rooms.py` (Room Logic)

- **`handle_create_room()`**: Membuat ID ruangan unik sepanjang 6 karakter, menyimpannya di DB, dan otomatis memasukkan pembuatnya ke dalam ruangan.
- **`handle_join_room()`**: Memvalidasi eksistensi ruangan, mengecek kapasitas maksimal (8 orang), lalu mengirimkan `canvas_snapshot` (kondisi kanvas saat ini) kepada pengguna yang baru bergabung.
- **`handle_disconnect_cleanup()`**: Menghapus pengguna dari DB dan Redis, lalu menyebarkan pesan `user_left` ke pengguna lain saat seseorang terputus.

#### 11.2.4. `sync.py` (Sinkronisasi Kanvas)

- **`handle_op()`**: Berfungsi sebagai *router* yang mengarahkan pesan berdasarkan nilai `op`.
- **`_handle_add()`**: Memvalidasi data objek menggunakan Pydantic, mengekstrak dan menyimpan data gambar *base64* ke penyimpanan disk lokal (jika objek berupa gambar), dan memasukkan datanya ke PostgreSQL.
- **`_handle_delete()`**: Melakukan *soft-delete* dengan mengubah kolom `is_deleted = TRUE` alih-alih menghapus data sepenuhnya dari database.

#### 11.2.5. `db.py` (Database)

- **`insert_room_member()`**: Menggunakan level isolasi `SERIALIZABLE` untuk mencegah *race condition* saat banyak pengguna mencoba masuk ke ruangan penuh secara bersamaan.

#### 11.2.6. `redis_client.py` & `pubsub.py` (Distributed Server)

- **`create_session()` & `refresh_session_ttl()`**: Menyimpan status pengguna di Redis dengan masa berlaku (TTL) 300 detik. TTL diperbarui setiap kali pengguna melakukan aktivitas.
- **`start_subscriber()` & `_handle_message()`**: Berjalan secara terus-menerus (`while True`) untuk mendengarkan saluran Redis `room:*` dan merelai pesan lintas server ke klien lokal.

#### 11.2.7. `cursor.py` (Interaksi Real-Time)

- **`handle_cursor_move()`**: Memvalidasi posisi batas koordinat kanvas (maksimal 1920x1080).

#### 11.2.8. `tasks.py` (Background tasks)

- **`autosave_loop()`**: Berjalan setiap 60 detik untuk memindai ruangan yang berubah (`is_dirty = TRUE`), membuat rekaman kanvas dalam format JSON, lalu mereset status perubahan.

#### 11.2.9. `models.py` (Validasi Skema Data)

- **`AddObjectPayload`**: Memastikan jenis objek sesuai dengan daftar *enum* (contoh: `pencil`, `rectangle`), dan memastikan kode warna sesuai format *hex* `#RRGGBB`.

### 11.3. Frontend

#### 11.3.1. `network.js` (Komunikasi dengan Websocket)

- **`EventEmitter`**: Sistem *event* ringan yang memungkinkan bagian aplikasi lain (seperti UI atau Kanvas) untuk "mendengarkan" pesan spesifik dari *server* (misalnya mendengarkan pesan `hello_ack` atau `user_joined`) tanpa harus mengubah kode di file jaringan secara langsung.
- **`_startPingCycle()`**: Mengirimkan pesan *ping* setiap 10 detik dan menunggu balasan *pong* dalam 5 detik untuk mendeteksi apakah *server* mati secara diam-diam (*silent death*).

#### 11.3.2. `canvas.js` (Render Kanvas & Kursor)

- **`renderLoop()`**: Berjalan secara terus-menerus (60 *frame* per detik) menggunakan `requestAnimationFrame`. Setiap *frame*, fungsi ini menghapus seluruh kanvas dan menggambar ulang semua objek berdasarkan urutan visualnya (`z_index`).
- **`CursorManager`**: Mengelola kursor pengguna lain. Kursor tidak digambar di dalam kanvas agar tidak berbayang/kotor, melainkan ditampilkan sebagai elemen HTML `div` absolut (`#cursor-overlay`) yang bergerak di atas kanvas menggunakan akselerasi GPU (`transform: translate`).

#### 11.3.3. `tools.js` (Manajemen Interaksi Menggambar)

- **`getLogicalCoordinates(e)`**: Mengonversi piksel layar fisik pengguna (yang ukurannya bisa berbeda-beda) ke dalam resolusi logis standar aplikasi, yaitu 1920x1080.
- **`processImage(file)`**: Mengecilkan/mengompres gambar secara lokal di *browser* sebelum dikirim ke *server* jika ukuran gambar melebihi batas 2MB.

#### 11.3.4. `undo.js` (Manajemen Undo/Redo)

- **`_computeInverse(action)`**: Mencari "kebalikan" dari sebuah aksi. Jika aksinya adalah menggambar (`add`), maka invers-nya adalah menghapus (`delete`). Jika aksinya memodifikasi (`modify`), maka invers-nya adalah mengubahnya kembali ke nilai sebelumnya.
- **`updateObjectId()`**: Karena objek pada awalnya menggunakan ID palsu (`temp-`), fungsi ini akan menukar ID palsu di riwayat *undo* dengan ID asli yang diberikan oleh database PostgreSQL *backend*.

#### 11.3.5. `main.js` (Logika Global & *Shortcut* Keyboard)

- **`openCursorChatInput()`**: Membuka kotak obrolan *floating* di posisi kursor terakhir yang dikontrol oleh penekanan tombol garis miring `/` di papan ketik.

#### 11.3.6. `ui.js` (Control UI & Room)

- **`handleConnect(action)`**: Memvalidasi *input* nama dan kode ruangan di modal (jendela *popup* awal), serta memastikan tombol masuk dalam status *loading* hingga *server* mengonfirmasi koneksi.
- **`_renderParticipants()`**: Secara dinamis membangun elemen HTML daftar peserta (*sidebar* dan avatar di bilah atas) dan otomatis membuat warna unik untuk setiap pengguna berdasarkan karakter nama mereka (`_hueFromUsername`).

#### 11.3.7. `index.html` & `css/style.css`

Struktur dan Desain Visual Website.

## Screenshot Hasil
1. Tampilan ketika user mencoba create room:

    ![](img/create.jpeg)

1. Tampilan ketika user mencoba join room:

    ![](img/join.jpeg)

1. Tampilan ketika user masuk pertama kali dalam room:

    ![](img/canvas-new.jpeg)

1. Tools utama dalam CollabBoard:

    ![](img/canvas.jpeg)

1. Fitur add image & selection:

    ![](img/addimage.jpeg)

1. Real time stroke dan cursor streaming:

    ![](img/realtimestroke.jpeg)

1. Fitur cursor chat:

    ![](img/cursorchat.png)

1. Melihat list user yang bergabung pada room yang sama:

    ![](img/listuser.jpeg)

1. Tampilan ketika user mencoba untuk leave room:

    ![](img/leave.png)