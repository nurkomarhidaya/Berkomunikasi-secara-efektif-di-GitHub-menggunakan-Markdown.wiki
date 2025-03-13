# Perkenalan

Markdown memungkinkan Anda untuk mengatur dan menekankan apa yang Anda coba komunikasikan di GitHub.

Bahasa markup, Markdown menawarkan pendekatan ramping untuk pengeditan konten. Ini mendefinisikan sintaks ringkas dan ringan yang menghilangkan overhead yang melekat pada HTML, memberikan pengalaman pembuatan yang lebih mudah didekati. Ini telah menjadi standar untuk situs seperti GitHub, dan menikmati dukungan editor yang luas dalam bentuk klien dan browser.

Dalam modul ini, Anda akan mempelajari cara menggunakan Markdown untuk berkomunikasi secara lebih ekspresif di seluruh GitHub.

# Tujuan pembelajaran
Dalam modul ini, Anda akan:

* Gunakan Markdown untuk menambahkan daftar, gambar, dan tautan dalam komentar atau file teks.
* Tentukan di mana dan bagaimana menggunakan Markdown di repositori GitHub.
* Pelajari tentang ekstensi sintaks yang tersedia di GitHub (Markdown rasa GitHub).

# Apa itu Markdown?

Markdown adalah bahasa markup yang menawarkan pendekatan ramping untuk pengeditan konten dengan melindungi pembuat konten dari overhead HTML. Meskipun HTML sangat bagus untuk merender konten persis seperti yang dimaksudkan, HTML memakan banyak ruang dan bisa jadi berat untuk dikerjakan, bahkan dalam dosis kecil. Markdown menawarkan kompromi yang bagus antara kekuatan HTML untuk deskripsi konten dan kemudahan teks biasa untuk pengeditan.

Pada unit ini, kita akan membahas struktur dan sintaks Markdown. Kami juga akan membahas fitur GitHub-Flavored Markdown (GFM), yang merupakan ekstensi sintaks yang memungkinkan Anda mengintegrasikan fitur GitHub ke dalam konten.

![image](https://github.com/user-attachments/assets/d0ac0b01-0973-4e86-811a-ce0cbd2d6298)

## Tekankan teks

Bagian terpenting dari setiap komunikasi di GitHub biasanya adalah teks itu sendiri, tetapi bagaimana Anda menunjukkan bahwa beberapa bagian teks lebih penting daripada yang lain?

Menggunakan huruf miring dalam teks semudah mengelilingi teks target dengan tanda bintang tunggal () atau garis bawah tunggal (). Pastikan untuk menutup penekanan dengan karakter yang sama dengan yang Anda gunakan untuk membukanya. Perhatikan bagaimana Anda menggabungkan penggunaan tanda bintang dan garis bawah. Berikut adalah beberapa contohnya:*_

```
This is *italic* text.
This is also _italic_ text.
```
> Ini adalah teks miring. Ini juga teks miring.

Buat teks tebal dengan menggunakan dua tanda bintang () atau dua garis bawah ().

```
This is **bold** text.
This is also __bold__ text.
```

> Ini adalah teks tebal. Ini juga teks tebal.

Anda juga dapat mencampur penekanan yang berbeda.


```
_This is **italic and bold** text_ using a single underscore for italic and double asterisks for bold.
__This is bold and *italic* text__ using double underscores for bold and single asterisks for italic.
```
> Ini adalah teks miring dan tebal menggunakan garis bawah tunggal untuk miring dan tanda bintang ganda untuk tebal. Ini adalah teks tebal dan miring menggunakan garis bawah ganda untuk tebal dan tanda bintang tunggal untuk miring.

Untuk menggunakan tanda bintang literal, awali dengan karakter escape; di GFM, itu adalah garis miring terbalik (). Contoh ini menghasilkan garis bawah dan tanda bintang ditampilkan dalam output.\
```
\_This is all \*\*plain\*\* text\_.
```
> _This semua **polos** text_.


## Mendeklarasikan judul

HTML menyediakan judul konten seperti tag. Di Markdown, ini didukung melalui simbol #. Cukup gunakan satu # untuk setiap level judul dari 1 hingga 6.<h1>

```
###### This is H6 text
```
Ini adalah teks H6

# Tautan ke gambar dan situs

Link gambar dan situs menggunakan sintaks yang serupa.
``
![Link an image.](/learn/azure-devops/shared/media/mara.png)
```

```
[Link to Microsoft Training](/training)
```

# Buat daftar

Anda dapat menentukan daftar yang diurutkan atau tidak berurutan. Anda juga dapat menentukan item berlapis melalui lekukan.

  * Daftar berurutan dimulai dengan angka.
  * Daftar yang tidak berurutan dapat menggunakan tanda bintang atau tanda hubung ()

Berikut Markdown untuk daftar yang diurutkan:

```
1. First
1. Second
1. Third
```

Hasil:
> Pertama
> Kedua
> Ketiga

Berikut adalah Markdown untuk daftar yang tidak berurutan:

```
 - First
   - Nested
 - Second
 - Third
```


# Membangun tabel

Anda dapat membuat tabel menggunakan kombinasi pipa () untuk jeda kolom dan tanda hubung () untuk menunjuk baris sebelumnya sebagai header.

```
First|Second
-|-
1|2
3|4
```

# Teks kutipan

Anda dapat membuat kutipan blok menggunakan karakter yang lebih besar dari ()

```
 This is quoted text.
```

![image](https://github.com/user-attachments/assets/92bfdb02-4204-4b6a-b188-4b5904e0f3b3)

![image](https://github.com/user-attachments/assets/fb7fea90-57ef-4cfd-836f-d101f804d9e7)

![image](https://github.com/user-attachments/assets/20085692-fb75-4c6d-a811-9b8ed8bb92b7)

## Masalah tautan silang dan permintaan pull

GFM mendukung berbagai format kode pendek untuk memudahkan menautkan ke masalah dan permintaan pull. Cara termudah untuk melakukannya adalah dengan menggunakan format , seperti . GitHub secara otomatis menyesuaikan tautan yang lebih panjang ke format ini jika Anda menempelkannya. Ada juga konvensi tambahan yang dapat Anda ikuti, seperti jika Anda bekerja dengan alat lain atau ingin menentukan proyek/cabang lain.#ID#3602

![image](https://github.com/user-attachments/assets/c9c7119b-be8c-4a5f-95d1-ad3ab31f8be2)

Untuk informasi selengkapnya, lihat artikel Referensi dan URL yang ditautkan otomatis di unit Ringkasan modul ini.

## Menautkan commit tertentu

