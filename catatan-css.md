# 📝 Pendalaman CSS - 

[10/05/2026]

## 💡 Konsep Penting: Pseudo-class :root
`:root` adalah selector CSS yang merepresentasikan element `<html>`, dengan "specificity" lebih tinggi dibanding selector `html` biasa.

**Kenapa Pakai Ini?**
1. Lebih mudah ganti tema warna.
2. Kode jadi lebih "bersih" (clean code).

### Contoh Implementasi

```css
/* Definisikan di sini */
:root {
  --primary: #ff5733;
}

/* Cara panggilnya */
button {
  background-color: var(--primary);
}
```

---

## 💡 Universal Selector `*`

`*` adalah selector yang menargetkan **semua elemen** di halaman.

**Fungsi utama**: CSS Reset untuk menyamakan tampilan di semua browser.
1. `margin: 0` & `padding: 0`: Menghapus jarak bawaan browser agar layout lebih presisi.
2. `box-sizing: border-box`: Memastikan ukuran elemen (lebar/tinggi) tetap konsisten meski ditambah padding atau border.

Kesimpulan: Memberikan kontrol penuh pada desainer untuk mengatur tata letak dari nol.


### Contoh Implementasi

```css
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}
```

---

### Pertanyaan ❓

-