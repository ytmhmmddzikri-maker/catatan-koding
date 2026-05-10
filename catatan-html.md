# 🔑 Fondasi HTML - 10/05/2026

---

## <!DOCTYPE html>

<!DOCTYPE html> bukan sekadar pemberitahuan "ini bahasa HTML", tapi lebih spesifik lagi: itu adalah pemberitahuan kepada Browser (seperti Chrome atau Edge) mengenai versi HTML yang kamu gunakan.
Berikut poin-poin singkatnya:
- Menentukan Versi: Penulisan <!DOCTYPE html> yang singkat itu menandakan kamu menggunakan HTML5 (versi standar saat ini).
- Mencegah "Quirks Mode": Tanpa baris ini, browser mungkin akan menganggap website kamu dibuat dengan teknologi jadul (tahun 90-an). Ini bisa membuat tampilan CSS kamu berantakan karena browser masuk ke mode "Quirks Mode" (mode serba salah).
- Bukan Tag HTML: Perhatikan bahwa ia tidak punya pasangan penutup (</...>). Ini adalah sebuah deklarasi, bukan elemen HTML.

**Cara Menulisnya di VS Code**
Karena kamu sedang belajar koding, jangan ketik satu per satu. Di VS Code ada trik cepat:
1. Buka file .html kosong.
2. Ketik tanda seru saja: !
3. Tekan Enter.

VS Code akan otomatis membuatkan struktur lengkapnya termasuk <!DOCTYPE html>, <html>, <head>, dan <body>. Ini jauh lebih cepat dan akurat. 

### Contoh Implementasi
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
</head>
<body>
    </body>
</html>
\```

## <html lang="en">
: Memberitahu browser bahwa bahasa utama web ini menggunakan bahasa inggris (bisa di ganti-ganti juga ke bahasa indo)

## <meta charset="UTF-8">
: Agar semua karakter (termasuk emoji dan simbol) tampil dengan benar

## <meta name="viewport"...>
: **Sangat Penting!** Baris inilah yang membuat tampilan bisa website tampil proporsional saat di buka di HP (responsif)