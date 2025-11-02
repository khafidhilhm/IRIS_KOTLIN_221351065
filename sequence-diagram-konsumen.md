# Sequence Diagram - Dual Consumer Flow

## Skenario 1: Konsumen Lama (Input Transaksi Langsung)

```mermaid
sequenceDiagram
    actor KL as Konsumen Lama
    participant UI as User Interface
    participant TS as Transaction Service
    participant KS as Customer Service
    participant DB as Database

    KL->>UI: Pilih menu transaksi
    UI->>KS: Cek data konsumen (ID/Phone)
    KS->>DB: Query data konsumen
    DB-->>KS: Return data konsumen
    KS-->>UI: Konsumen ditemukan

    UI->>KL: Tampilkan form transaksi
    KL->>UI: Input data transaksi
    UI->>TS: Submit transaksi
    TS->>DB: Simpan transaksi
    DB-->>TS: Transaksi berhasil
    TS-->>UI: Return konfirmasi
    UI-->>KL: Tampilkan sukses & detail transaksi
```

## Skenario 2: Konsumen Baru (Registrasi + Input Transaksi)

```mermaid
sequenceDiagram
    actor KB as Konsumen Baru
    participant UI as User Interface
    participant KS as Customer Service
    participant TS as Transaction Service
    participant DB as Database

    KB->>UI: Pilih menu transaksi
    UI->>KS: Cek data konsumen
    KS->>DB: Query data konsumen
    DB-->>KS: Konsumen tidak ditemukan
    KS-->>UI: Konsumen tidak terdaftar

    UI->>KB: Redirect ke form registrasi
    KB->>UI: Input data konsumen baru
    UI->>KS: Submit data konsumen
    KS->>DB: Validasi & simpan data konsumen
    DB-->>KS: Data konsumen tersimpan
    KS-->>UI: Return ID konsumen baru

    UI->>KB: Tampilkan form transaksi
    KB->>UI: Input data transaksi
    UI->>TS: Submit transaksi (dengan ID konsumen baru)
    TS->>DB: Simpan transaksi
    DB-->>TS: Transaksi berhasil
    TS-->>UI: Return konfirmasi
    UI-->>KB: Tampilkan sukses & detail transaksi
```

## Gabungan: Decision Flow untuk Kedua Skenario

```mermaid
sequenceDiagram
    actor K as Konsumen
    participant UI as User Interface
    participant KS as Customer Service
    participant TS as Transaction Service
    participant DB as Database

    K->>UI: Akses menu transaksi
    UI->>K: Minta identitas (ID/Phone/Email)
    K->>UI: Input identitas

    UI->>KS: Cek keberadaan konsumen
    KS->>DB: Query konsumen by identifier
    DB-->>KS: Return hasil query

    alt Konsumen Ditemukan (Konsumen Lama)
        KS-->>UI: Data konsumen exists
        UI->>K: Tampilkan form transaksi
    else Konsumen Tidak Ditemukan (Konsumen Baru)
        KS-->>UI: Data konsumen not found
        UI->>K: Tampilkan form registrasi
        K->>UI: Input data registrasi
        UI->>KS: Submit registrasi
        KS->>DB: Insert konsumen baru
        DB-->>KS: Konsumen ID baru
        KS-->>UI: Registrasi berhasil
        UI->>K: Tampilkan form transaksi
    end

    K->>UI: Input & submit transaksi
    UI->>TS: Proses transaksi
    TS->>DB: Insert transaksi
    DB-->>TS: Success
    TS-->>UI: Transaksi berhasil
    UI-->>K: Tampilkan konfirmasi
```

## Penjelasan Komponen

- **Actor (Konsumen)**: User yang mengakses sistem
- **User Interface (UI)**: Frontend/tampilan web
- **Customer Service (KS)**: Backend service untuk handle data konsumen
- **Transaction Service (TS)**: Backend service untuk handle transaksi
- **Database (DB)**: Penyimpanan data

## Alur Kerja

### Konsumen Lama:
1. Konsumen input identitas
2. Sistem cek ke database → **DITEMUKAN**
3. Langsung tampilkan form transaksi
4. Proses transaksi

### Konsumen Baru:
1. Konsumen input identitas
2. Sistem cek ke database → **TIDAK DITEMUKAN**
3. Redirect ke form registrasi konsumen
4. Simpan data konsumen baru
5. Tampilkan form transaksi
6. Proses transaksi
