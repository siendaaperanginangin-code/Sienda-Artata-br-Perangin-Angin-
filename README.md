<div align="center">

# 💧 OsmoCalc

### Kalkulator Tekanan Osmotik Larutan — cepat, akurat, dan *kelihatan* hasilnya

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Zero Dependency](https://img.shields.io/badge/dependency-0-8A4FFF?style=for-the-badge)
![License](https://img.shields.io/badge/license-MIT-2DA66A?style=for-the-badge)

**`π = i · M · R · T`**

[🚀 Coba Demo](https://USERNAME.github.io/osmotic-pressure-calculator/) · [🐞 Lapor Bug](../../issues) · [✨ Usul Fitur](../../issues)

</div>

---

## 🧪 Apa Itu OsmoCalc?

**OsmoCalc** adalah kalkulator web satu-file untuk menghitung **tekanan osmotik** berdasarkan persamaan **van 't Hoff**. Tidak perlu instalasi, tidak perlu internet (selain font opsional), cukup buka `index.html`.

Yang bikin beda: ada **animasi tabung U** — pelarut murni di kiri, larutan di kanan, dipisahkan membran semipermeabel. Semakin besar tekanan osmotiknya, semakin tinggi larutan naik. Teori jadi terlihat nyata. 🌊

## ✨ Fitur Unggulan

| Fitur | Keterangan |
|---|---|
| ⚡ **Hitung real-time** | Hasil berubah seketika saat angka diketik |
| 🧂 **Elektrolit & non-elektrolit** | Faktor van 't Hoff otomatis: `i = 1 + (n − 1)α` |
| 🧫 **Preset zat** | Glukosa, sukrosa, urea, NaCl, KCl, CaCl₂, Na₂SO₄, Al₂(SO₄)₃ |
| ⚖️ **2 cara input** | Langsung molaritas, atau dari massa + Mr + volume |
| 🌡️ **Suhu fleksibel** | °C atau Kelvin |
| 📏 **6 satuan tekanan** | atm, kPa, mmHg, bar, Pa, psi |
| 🩸 **Pembanding darah** | Penanda hipotonik / isotonik / hipertonik (≈ 7,7 atm) |
| 🎨 **Visualisasi tabung U** | Level cairan bergerak sesuai hasil |
| 🌙 **Mode gelap otomatis** | Mengikuti pengaturan sistem |
| 📱 **Responsif & ramah aksesibilitas** | HP, tablet, desktop; fokus keyboard jelas |

## 📐 Rumus yang Dipakai

```
π = i · M · R · T
```

| Simbol | Arti | Satuan |
|:---:|---|---|
| **π** | Tekanan osmotik | atm |
| **i** | Faktor van 't Hoff | – |
| **M** | Molaritas larutan | mol/L |
| **R** | Tetapan gas ideal = 0,082057 | L·atm/(mol·K) |
| **T** | Suhu mutlak | K |

Faktor van 't Hoff: `i = 1 + (n − 1)α`, dengan **n** = jumlah ion hasil ionisasi dan **α** = derajat ionisasi (non-elektrolit: `i = 1`).

## 🔢 Contoh Perhitungan

**Glukosa 0,1 M pada 27 °C**

```
T = 27 + 273,15 = 300,15 K
π = 1 × 0,1 × 0,082057 × 300,15 ≈ 2,463 atm
```

**NaCl 0,1 M pada 25 °C (α = 1)**

```
i = 1 + (2 − 1) × 1 = 2
π = 2 × 0,1 × 0,082057 × 298,15 ≈ 4,893 atm
```

Coba masukkan angka di atas ke OsmoCalc dan cocokkan hasilnya! ✅

## 🚀 Cara Menjalankan

**Lokal**

```bash
git clone https://github.com/USERNAME/osmotic-pressure-calculator.git
cd osmotic-pressure-calculator
# buka index.html di browser favoritmu
```

**Deploy gratis dengan GitHub Pages**

1. Push repositori ini ke GitHub
2. Buka **Settings → Pages**
3. Pada *Source*, pilih branch `main` dan folder `/ (root)`
4. Simpan, lalu tunggu ±1 menit. Situsmu live di  
   `https://USERNAME.github.io/osmotic-pressure-calculator/`

> Ganti `USERNAME` dengan nama pengguna GitHub-mu.

## 🗂️ Struktur Proyek

```
osmotic-pressure-calculator/
├── index.html   # seluruh aplikasi (HTML + CSS + JS)
└── README.md    # dokumentasi
```

## ⚠️ Batasan

- Mengasumsikan **larutan ideal (encer)**; pada konsentrasi tinggi, hasil nyata bisa menyimpang.
- Tinggi kolom air (`≈ π × 10,33 m` per atm) hanyalah perkiraan untuk larutan berair.
- Visualisasi tabung U dibatasi agar tetap muat di layar.
- Label isotonik terhadap darah memakai acuan ±7,7 atm (suhu tubuh 37 °C).

## 🤝 Kontribusi

Ide baru? Silakan *fork*, buat branch, lalu ajukan *pull request*. Beberapa ide yang menarik:

- [ ] Hitung **balik** molaritas atau massa molar dari tekanan osmotik
- [ ] Tambah lebih banyak preset zat
- [ ] Mode Inggris 🇬🇧
- [ ] Ekspor hasil ke gambar atau PDF

## 📄 Lisensi

Dirilis di bawah lisensi **MIT**. Bebas dipakai untuk belajar, mengajar, dan berkreasi.

<div align="center">

Dibuat dengan 💙 untuk para pencinta kimia

⭐ Kalau bermanfaat, beri bintang di repositori ini!

</div>
```
