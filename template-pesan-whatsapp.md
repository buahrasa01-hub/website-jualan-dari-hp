# Template Pesan WhatsApp (tautan `wa.me`)

Tombol "Pesan lewat WhatsApp" di website kalian sebenarnya adalah tautan
biasa. Formatnya:

```
https://wa.me/<NOMOR>?text=<PESAN>
```

## Aturan nomor

- Kode negara Indonesia: `62`. Angka `0` di depan nomor **diganti** `62`.
- Tanpa tanda `+`, tanpa spasi, tanpa strip.
- Contoh: nomor `0812-3456-7890` menjadi `6281234567890`.

## Cara menulis pesan awal

- Spasi ditulis `%20`, koma ditulis `%2C`, tanda tanya ditulis `%3F`.
- Cara paling mudah: tulis pesannya dulu dengan spasi biasa, lalu ganti
  tiap spasi menjadi `%20`. Atau salin template di bawah dan ganti
  bagian yang ditandai `[…]`.

## Template siap salin

### 1. Pesan umum (untuk tombol di halaman depan + kontak)

```
https://wa.me/6281234567890?text=Halo%2C%20saya%20mau%20tanya-tanya%20tentang%20produk%20di%20website%20kalian
```

Dibaca pembeli sebagai: "Halo, saya mau tanya-tanya tentang produk di
website kalian"

### 2. Pesan per produk (untuk tombol di bawah tiap produk di katalog)

Ganti `[NAMA PRODUK]` dan `[HARGA]`:

```
https://wa.me/6281234567890?text=Halo%2C%20saya%20mau%20pesan%20%5BNAMA%20PRODUK%5D%20%28%5BHARGA%5D%29
```

Contoh terisi (Keripik Singkong Original, Rp15.000):

```
https://wa.me/6281234567890?text=Halo%2C%20saya%20mau%20pesan%20Keripik%20Singkong%20Original%20%28Rp15.000%29
```

### 3. Pesan paket (untuk tombol di halaman katalog)

```
https://wa.me/6281234567890?text=Halo%2C%20saya%20mau%20pesan%20Paket%20Campur%20%283%20rasa%29%20Rp45.000
```

## Cara memasang di Google Sites

1. Ketuk **Sisipkan** → **Tombol**.
2. Tulis teks tombol: `Pesan lewat WhatsApp`.
3. Tempel tautan `wa.me` sebagai tujuan tombol.
4. Letakkan tombol di 3 tempat: halaman depan, akhir katalog, halaman
   kontak.

## Cara menguji (wajib!)

1. Buka pratinjau website di HP, tekan tombolnya.
2. WhatsApp harus terbuka ke **nomor kalian** dengan pesan awal terisi.
3. Minta satu orang lain menekannya dari HP mereka.
4. Kalau yang terbuka halaman error atau nomor yang salah — periksa lagi
   nomornya, satu angka keliru saja membuat chat terbuka ke orang lain.

## Yang TIDAK boleh dilakukan

- Jangan memakai nomor yang sudah tidak aktif.
- Jangan meminta pembeli membayar penuh sebelum barang dikirim kalau
  belum saling percaya — sepakati dulu (misalnya DP 50% atau bayar saat
  barang diterima).
