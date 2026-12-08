# Kumpulan Praktikum Euler Math Toolbox
**NIM: 25030630073**

# Pendahuluan dan Pengenalan Cara Kerja EMT

## Pendahuluan dan Pengenalan Cara Kerja EMT

Selamat datang! Ini adalah pengantar pertama ke Euler Math Toolbox (disingkat EMT
atau Euler). EMT adalah sistem terintegrasi yang merupakan perpaduan kernel
numerik Euler dan program komputer aljabar Maxima.

- Bagian numerik, GUI, dan komunikasi dengan Maxima telah dikembangkan oleh R.
Grothmann, seorang profesor matematika di Universitas EichstÃ¤tt, Jerman. Banyak
algoritma numerik dan pustaka software open source yang digunakan di dalamnya.

- Maxima adalah program open source yang matang dan sangat kaya untuk perhitungan
simbolik dan aritmatika tak terbatas. Software ini dikelola oleh sekelompok
pengembang di internet.

- Beberapa program lain (LaTeX, Povray, Tiny C Compiler, Python) dapat digunakan
di Euler untuk memungkinkan perhitungan yang lebih cepat maupun tampilan atau
grafik yang lebih baik.

Yang sedang Anda baca (jika dibaca di EMT) ini adalah berkas notebook di EMT.
Notebook aslinya bawaan EMT (dalam bahasa Inggris) dapat dibuka melalui menu
File, kemudian pilih "Open Tutorias and Example", lalu pilih file "00 First
Steps.en". Perhatikan, file notebook EMT memiliki ekstensi ".en". Melalui
notebook ini Anda akan belajar menggunakan software Euler untuk menyelesaikan
berbagai masalah matematika.

```text
//
```

Panduan ini ditulis dengan Euler dalam bentuk notebook Euler, yang berisi teks
(deskriptif), baris-baris perintah, tampilan hasil perintah (numerik, ekspresi
matematika, atau gambar/plot), dan gambar yang disisipkan dari file gambar.

Untuk menambah jendela EMT, Anda dapat menekan [F11]. EMT akan menampilkan
jendela grafik di layar desktop Anda. Tekan [F11] lagi untuk kembali ke tata
letak favorit Anda. Tata letak disimpan untuk sesi berikutnya.

Anda juga dapat menggunakan [Ctrl]+[G] untuk menyembunyikan jendela grafik.
Selanjutnya Anda dapat beralih antara grafik dan teks dengan tombol [TAB].

Seperti yang Anda baca, notebook ini berisi tulisan (teks) berwarna hijau, yang
dapat Anda edit dengan mengklik kanan teks atau tekan menu Edit -> Edit Comment
atau tekan [F5], dan juga baris perintah EMT yang ditandai dengan ">" dan
berwarna merah. Anda dapat menyisipkan baris perintah baru dengan cara menekan
tiga tombol bersamaan: [Shift]+[Ctrl]+[Enter].

### Komentar (Teks Uraian)

Komentar atau teks penjelasan dapat berisi beberapa "markup" dengan sintaks
sebagai berikut.

- * Judul
- ** Sub-Judul
- latex: F (x) = \int_a^x f (t) \, dt
- mathjax: \frac{x^2-1}{x-1} = x + 1
- maxima: 'integrate(x^3,x) = integrate(x^3,x) + C
- http://www.euler-math-toolbox.de
- See: http://www.google.de | Google
- image: hati.png
- ---

Hasil sintaks-sintaks di atas (tanpa diawali tanda strip) adalah sebagai berikut.

## Judul

### Sub-Judul

$$
F(x) = \int_a^x f(t) \, dt
$$

$$
\frac{x^2-1}{x-1} = x + 1
$$

maxima: 'integrate(x^3,x) = integrate(x^3,x) + C
http://www.euler-math-toolbox.de
See: http://www.google.de | Google
image: hati.png
---

Gambar diambil dari folder images di tempat file notebook berada dan tidak dapat
dibaca dari Web. Untuk "See:", tautan (URL)web lokal dapat digunakan.

Paragraf terdiri atas satu baris panjang di editor. Pergantian baris akan memulai
baris baru. Paragraf harus dipisahkan dengan baris kosong.

```text
// baris perintah diawali dengan >, komentar (keterangan) diawali dengan //
```

## Baris Perintah

Mari kita tunjukkan cara menggunakan EMT sebagai kalkulator yang sangat
canggih.

EMT berorientasi pada baris perintah. Anda dapat menuliskan satu atau lebih
perintah dalam satu baris perintah. Setiap perintah harus diakhiri dengan koma
atau titik koma.

- Titik koma menyembunyikan output (hasil) dari perintah.
- Sebuah koma mencetak hasilnya.
- Setelah perintah terakhir, koma diasumsikan secara otomatis (boleh tidak
ditulis).

Dalam contoh berikut, kita mendefinisikan variabel r yang diberi nilai 1,25.
Output dari definisi ini adalah nilai variabel. Tetapi karena tanda titik koma,
nilai ini tidak ditampilkan. Pada kedua perintah di belakangnya, hasil kedua
perhitungan tersebut ditampilkan.

```text
r=1.25; pi*r^2, 2*pi*r
4.90873852123
7.85398163397
```

### Latihan untuk Anda

- Sisipkan beberapa baris perintah baru
- Tulis perintah-perintah baru untuk melakukan suatu perhitungan yang Anda
inginkan, boleh menggunakan variabel, boleh tanpa variabel.
---
Beberapa catatan yang harus Anda perhatikan tentang penulisan sintaks perintah
EMT.

- Pastikan untuk menggunakan titik desimal, bukan koma desimal untuk bilangan!
- Gunakan * untuk perkalian dan ^ untuk eksponen (pangkat).
- Seperti biasa, * dan / bersifat lebih kuat daripada + atau -.
- ^ mengikat lebih kuat dari *, sehingga pi * r ^ 2 merupakan rumus luas
lingkaran.
- Jika perlu, Anda harus menambahkan tanda kurung, seperti pada 2 ^ (2 ^ 3).

Perintah r = 1.25 adalah menyimpan nilai ke variabel di EMT. Anda juga dapat
menulis r: = 1.25 jika mau. Anda dapat menggunakan spasi sesuka Anda.

Anda juga dapat mengakhiri baris perintah dengan komentar yang diawali dengan dua
garis miring (//).

```text
r := 1.25 // Komentar: Menggunakan  := sebagai ganti =
1.25
```

Argumen atau input untuk fungsi ditulis di dalam tanda kurung.

```text
sin(45Â°), cos(pi), log(sqrt(E))
0.707106781187
-1
0.5
```

Seperti yang Anda lihat, fungsi trigonometri bekerja dengan radian, dan derajat
dapat diubah dengan Â°. Jika keyboard Anda tidak memiliki karakter derajat tekan
[F7], atau gunakan fungsi deg() untuk mengonversi.

EMT menyediakan banyak sekali fungsi dan operator matematika.Hampir semua fungsi
matematika sudah tersedia di EMT. Anda dapat melihat daftar lengkap fungsi-fungsi
matematika di EMT pada berkas Referensi (klik menu Help -> Reference)

Untuk membuat rangkaian komputasi lebih mudah, Anda dapat merujuk ke hasil
sebelumnya dengan "%". Cara ini sebaiknya hanya digunakan untuk merujuk hasil
perhitungan dalam baris perintah yang sama.

```text
(sqrt(5)+1)/2, %^2-%+1 // Memeriksa solusi x^2-x+1=0
1.61803398875
2
```

### Latihan untuk Anda

- Buka berkas Reference dan baca fungsi-fungsi matematika yang tersedia di EMT.
- Sisipkan beberapa baris perintah baru.
- Lakukan contoh-contoh perhitungan menggunakan fungsi-fungsi matematika di EMT.
---

## Satuan

EMT dapat mengubah unit satuan menjadi sistem standar internasional (SI).
Tambahkan satuan di belakang angka untuk konversi sederhana.

```text
1miles  // 1 mil = 1609,344 m
1609.344
```

Beberapa satuan yang sudah dikenal di dalam EMT adalah sebagai
berikut. Semua unit diakhiri dengan tanda dolar ($), namun boleh tidak
perlu ditulis dengan mengaktifkan easyunits.

kilometer$:=1000;
km$:=kilometer$;
cm$:=0.01;
mm$:=0.001;
minute$:=60;
min$:=minute$;
minutes$:=minute$;
hour$:=60*minute$;
h$:=hour$;
hours$:=hour$;
day$:=24*hour$;
days$:=day$;
d$:=day$;
year$:=365.2425*day$;
years$:=year$;
y$:=year$;
inch$:=0.0254;
in$:=inch$;
feet$:=12*inch$;
foot$:=feet$;
ft$:=feet$;
yard$:=3*feet$;
yards$:=yard$;
yd$:=yard$;
mile$:=1760*yard$;
miles$:=mile$;
kg$:=1;
sec$:=1;
ha$:=10000;
Ar$:=100;
Tagwerk$:=3408;
Acre$:=4046.8564224;
pt$:=0.376mm;

Untuk konversi ke dan antar unit, EMT menggunakan operator khusus,
yakni ->.

```text
4km -> miles, 4inch -> " mm"
2.48548476895
101.6 mm
```

## Format Tampilan Nilai

Akurasi internal untuk nilai bilangan di EMT adalah standar IEEE,
sekitar 16 digit desimal. Aslinya, EMT tidak mencetak semua digit
suatu bilangan. Ini untuk menghemat tempat dan agar terlihat lebih
baik. Untuk mengatrtamilan satu bilangan, operator berikut dapat
digunakan.

```text
pi
3.14159265359
longest pi
      3.141592653589793 
long pi
3.14159265359
short pi
3.1416
shortest pi
   3.1 
fraction pi
312689/99532
short 1200*1.03^10, long E, longest pi
1612.7
2.71828182846
      3.141592653589793 
```

Format aslinya untuk menampilkan nilai menggunakan sekitar 10 digit.
Format tampilan nilai dapat diatur secara global atau hanya untuk satu
nilai.

Anda dapat mengganti format tampilan bilangan untuk semua perintah
selanjutnya. Untuk mengembalikan ke format aslinya dapat digunakan
perintah "defformat" atau "reset".

```text
longestformat; pi, defformat; pi
3.141592653589793
3.14159265359
```

Kernel numerik EMT bekerja dengan bilangan titik mengambang (floating point)
dalam presisi ganda IEEE (berbeda dengan bagian simbolik EMT). Hasil numerik
dapat ditampilkan dalam bentuk pecahan.

```text
1/7+1/4, fraction %
0.392857142857
11/28
```

## Perintah Multibaris

Perintah multi-baris membentang di beberapa baris yang terhubung
dengan "..." di setiap akhir baris, kecuali baris terakhir. Untuk
menghasilkan tanda pindah baris tersebut, gunakan tombol
[Ctrl]+[Enter]. Ini akan menyambung perintah ke baris berikutnya dan
menambahkan "..." di akhir baris sebelumnya. Untuk menggabungkan suatu
baris ke baris sebelumnya, gunakan [Ctrl]+[Backspace].

Contoh perintah multi-baris berikut dapat dijalankan setiap kali
kursor berada di salah satu barisnya. Ini juga menunjukkan bahwa ...
harus berada di akhir suatu baris meskipun baris tersebut memuat
komentar.

```text
a=4; b=15; c=2; // menyelesaikan a*x^2+b*x+c=0 secara manual ...
D=sqrt(b^2/(a^2*4)-c/a); ...
-b/(2*a) + D, ...
-b/(2*a) - D
-0.138444501319
-3.61155549868
```

## Menampilkan Daftar Variabe

Untuk menampilkan semua variabel yang sudah pernah Anda definisikan
sebelumnya (dan dapat dilihat kembali nilainya), gunakan perintah
"listvar".

```text
listvar
r                   1.25
a                   4
b                   15
c                   2
D                   1.73655549868123
```

Perintah listvar hanya menampilkan variabel buatan pengguna.
Dimungkinkan untuk menampilkan variabel lain, dengan menambahkan
string  termuat di dalam nama variabel yang diinginkan.

Perlu Anda perhatikan, bahwa EMT membedakan huruf besar dan huruf
kecil. Jadi variabel "d" berbeda dengan variabel "D".

Contoh berikut ini menampilkan semua unit yang diakhiri dengan "m"
dengan mencari semua variabel yang berisi "m$".

```text
listvar m$
km$                 1000
cm$                 0.01
mm$                 0.001
nm$                 1853.24496
gram$               0.001
m$                  1
hquantum$           6.62606957e-34
atm$                101325
```

Untuk menghapus variabel tanpa harus memulai ulang EMT gunakan
perintah "remvalue".

```text
remvalue a,b,c,D
D
Variable D not found!
Error in:
D ...
 ^
```

## Menampilkan Panduan

Untuk mendapatkan panduan tentang penggunaan perintah atau fungsi di EMT, buka
jendela panduan dengan menekan [F1] dan cari fungsinya. Anda juga dapat
mengklik dua kali pada fungsi yang tertulis di baris perintah atau di teks
untuk membuka jendela panduan.

Coba klik dua kali pada perintah "intrandom" berikut ini!

```text
intrandom(10,6)
[4,  2,  6,  2,  4,  2,  3,  2,  2,  6]
```

Di jendela panduan, Anda dapat mengklik kata apa saja untuk menemukan
referensi atau fungsi.

Misalnya, coba klik kata "random" di jendela panduan. Kata tersebut
boleh ada dalam teks atau di bagian "See:" pada panduan. Anda akan
menemukan penjelasan fungsi "random", untuk menghasilkan bilangan acak
berdistribusi uniform antara 0,0 dan 1,0. Dari panduan untuk "random"
Anda dapat menampilkan panduan untuk fungsi "normal", dll.

```text
random(10)
[0.270906,  0.704419,  0.217693,  0.445363,  0.308411,  0.914541,  0.193585,
0.463387,  0.095153,  0.595017]
normal(10)
[-0.495418,  1.6463,  -0.390056,  -1.98151,  3.44132,  0.308178,  -0.733427,
-0.526167,  1.10018,  0.108453]
```

## Matriks dan Vektor

EMT merupakan suatu aplikasi matematika yang mengerti "bahasa matriks". Artinya,
EMT menggunakan vektor dan matriks untuk perhitungan-perhitungan tingkat lanjut.
Suatu vektor atau matriks dapat didefinisikan dengan tanda kurung siku.
Elemen-elemennya dituliskan di dalam tanda kurung siku, antar elemen dalam satu
baris dipisahkan oleh koma(,), antar baris dipisahkan oleh titik koma (;).

Vektor dan matriks dapat diberi nama seperti variabel biasa.

```text
v=[4,5,6,3,2,1]
[4,  5,  6,  3,  2,  1]
A=[1,2,3;4,5,6;7,8,9]
            1             2             3 
            4             5             6 
            7             8             9 
```

Karena EMT mengerti bahasa matriks, EMT memiliki kemampuan yang sangat canggih
untuk melakukan perhitungan matematis untuk masalah-masalah aljabar linier,
statistika, dan optimisasi.

Vektor juga dapat didefinisikan dengan menggunakan rentang nilai dengan interval
tertentu menggunakan tanda titik dua (:),seperti contoh berikut ini.

```text
c=1:5
[1,  2,  3,  4,  5]
w=0:0.1:1
[0,  0.1,  0.2,  0.3,  0.4,  0.5,  0.6,  0.7,  0.8,  0.9,  1]
mean(w^2)
0.35
```

## Bilangan Kompleks

EMT juga dapat menggunakan bilangan kompleks. Tersedia banyak fungsi untuk
bilangan kompleks di EMT. Bilangan imaginer

$$
i = \sqrt{-1}
$$

dituliskan dengan huruf I (huruf besar I), namun akan ditampilkan dengan huruf i
(i kecil).

re(x) : bagian riil pada bilangan kompleks x.
im(x) : bagian imaginer pada bilangan kompleks x.
complex(x) : mengubah bilangan riil x menjadi bilangan kompleks.
conj(x) : Konjugat untuk bilangan bilangan komplkes x.
arg(x) : argumen (sudut dalam radian) bilangan kompleks x.
real(x) : mengubah x menjadi bilangan riil.

Apabila bagian imaginer x terlalu besar, hasilnya akan menampilkan pesan
kesalahan.

>sqrt(-1) // Error!
>sqrt(complex(-1))

```text
z=2+3*I, re(z), im(z), conj(z), arg(z), deg(arg(z)), deg(arctan(3/2))
2+3i
2
3
2-3i
0.982793723247
56.309932474
56.309932474
deg(arg(I)) // 90Â°
90
sqrt(-1)
Floating point error!
Error in sqrt
Error in:
sqrt(-1) ...
        ^
sqrt(complex(-1))
0+1i
```

EMT selalu menganggap semua hasil perhitungan berupa bilangan riil dan tidak
akan secara otomatis mengubah ke bilangan kompleks.

Jadi akar kuadrat -1 akan menghasilkan kesalahan, tetapi akar kuadrat kompleks
didefinisikan untuk bidang koordinat dengan cara seperti biasa. Untuk mengubah
bilangan riil menjadi kompleks, Anda dapat menambahkan 0i atau menggunakan
fungsi "complex".

```text
complex(-1), sqrt(%)
-1+0i 
0+1i
```

## Matematika Simbolik

EMT dapat melakukan perhitungan matematika simbolis (eksak) dengan bantuan
software Maxima. Software Maxima otomatis sudah terpasang di komputer Anda ketika
Anda memasang EMT. Meskipun demikian, Anda dapat juga memasang software Maxima
tersendiri (yang terpisah dengan instalasi Maxima di EMT).

Pengguna Maxima yang sudah mahir harus memperhatikan bahwa terdapat sedikit
perbedaan dalam sintaks antara sintaks asli Maxima dan sintaks ekspresi simbolik
di EMT.

Untuk melakukan perhitungan matematika simbolis di EMT, awali perintah Maxima
dengan tanda "&". Setiap ekspresi yang dimulai dengan "&" adalah ekspresi
simbolis dan dikerjakan oleh Maxima.

```text
&(a+b)^2
                                           2
                                    (b + a)
&expand((a+b)^2), &factor(x^2+5*x+6)
                                  2            2
                                 b  + 2 a b + a
                                 (x + 2) (x + 3)
&solve(a*x^2+b*x+c,x) // rumus abc
                          2                          2
                 (- sqrt(b  - 4 a c)) - b      sqrt(b  - 4 a c) - b
            [x = ------------------------, x = --------------------]
                           2 a                         2 a
&(a^2-b^2)/(a+b), &ratsimp(%) // ratsimp menyederhanakan bentuk pecahan
                                      2    2
                                     a  - b
                                     -------
                                      b + a
                                      a - b
10! // nilai faktorial (modus EMT)
3628800
&10! //nilai faktorial (simbolik dengan Maxima)
                                     3628800
```

Untuk menggunakan perintah Maxima secara langsung (seperti perintah pada layar
Maxima) awali perintahnya dengan tanda "::" pada baris perintah EMT. Sintaks
Maxima disesuaikan dengan sintaks EMT (disebut "modus kompatibilitas").

```text
factor(1000) // mencari semua faktor 1000 (EMT)
[2,  2,  2,  5,  5,  5]
:: factor(1000) // faktorisasi prima 1000 (dengan Maxima) 
                                       3  3
                                      2  5
:: factor(20!)
                             18  8  4  2
                            2   3  5  7  11 13 17 19
```

Jika Anda sudah mahir menggunakan Maxima, Anda dapat menggunakan sintaks asli
perintah Maxima dengan menggunakan tanda ":::" untuk mengawali setiap perintah
Maxima di EMT. Perhatikan, harus ada spasi antara ":::" dan perintahnya.

```text
::: binomial(5,2); // nilai C(5,2)
                                       10
::: binomial(m,4); // C(m,4)=m!/(4!(m-4)!)
                            (m - 3) (m - 2) (m - 1) m
                            -------------------------
                                       24
::: trigexpand(cos(x+y)); // rumus cos(x+y)=cos(x) cos(y)-sin(x)sin(y) 
                          cos(x) cos(y) - sin(x) sin(y)
::: trigexpand(sin(x+y));
                          cos(x) sin(y) + sin(x) cos(y)
::: trigsimp(((1-sin(x)^2)*cos(x))/cos(x)^2+tan(x)*sec(x)^2) //menyederhanakan fungsi trigonometri
                                            4
                                sin(x) + cos (x)
                                ----------------
                                       3
                                    cos (x)
```

Untuk menyimpan ekspresi simbolik ke dalam suatu variabel digunakan tanda "&=".

```text
p1 &= (x^3+1)/(x+1)
                                      3
                                     x  + 1
                                     ------
                                     x + 1
&ratsimp(p1)
                                    2
                                   x  - x + 1
```

Untuk mensubstitusikan suatu nilai ke dalam variabel dapat digunakan perintah
"with".

```text
&p1 with x=3 // (3^3+1)/(3+1)
                                        7
&p1 with x=a+b, &ratsimp(%) //substitusi dengan variabel baru
                                         3
                                  (b + a)  + 1
                                  ------------
                                   b + a + 1
                           2                  2
                          b  + (2 a - 1) b + a  - a + 1
&diff(p1,x) //turunan p1 terhadap x
                                   2      3
                                3 x      x  + 1
                                ----- - --------
                                x + 1          2
                                        (x + 1)
&integrate(p1,x) // integral p1 terhadap x
                                   3      2
                                2 x  - 3 x  + 6 x
                                -----------------
                                        6
```

## Tampilan Matematika Simbolik dengan LaTeX

Anda dapat menampilkan hasil perhitunagn simbolik secara lebih bagus
menggunakan LaTeX. Untuk melakukan hal ini, tambahkan tanda dolar ($) di depan
tanda & pada setiap perintah Maxima.
Perhatikan, hal ini hanya dapat menghasilkan tampilan yang diinginkan apabila
komputer Anda sudah terpasang software LaTeX.

```text
$&(a+b)^2
$&expand((a+b)^2), $&factor(x^2+5*x+6)
$&solve(a*x^2+b*x+c,x) // rumus abc
$&(a^2-b^2)/(a+b), $&ratsimp(%)

```

## Selamat Belajar dan Berlatih!

Baik, itulah sekilas pengantar penggunaan software EMT. Masih banyak kemampuan
EMT yang akan Anda pelajari dan praktikkan.

Sebagai latihan untuk memperlancar penggunaan perintah-perintah EMT yang sudah
dijelaskan di atas, silakan Anda lakukan hal-hal sebagai berikut.

- Carilah soal-soal matematika dari buku-buku Matematika.
- Tambahkan beberapa baris perintah EMT pada notebook ini.
- Selesaikan soal-soal matematika tersebut dengan menggunakan EMT.
Pilih soal-soal yang sesuai dengan perintah-perintah yang sudah dijelaskan dan
dicontohkan di atas.

```text

```

## Contoh Perintah Tambahan dan Latihan yang Sudah Dilengkapi

Bagian berikut melengkapi latihan pada panduan ini dengan contoh perintah
yang dapat langsung dijalankan di Euler Math Toolbox. Jalankan setiap blok
perintah secara terpisah agar hasilnya mudah diperiksa.

### 1. Operasi Aritmetika dan Fungsi Matematika

Contoh menghitung operasi dasar, pangkat, akar, dan logaritma.

```text
a1=12; b1=5;
a1+b1, a1-b1, a1*b1, a1/b1
17
7
60
2.4
a1^2, sqrt(a1), log(E^2), exp(1)
144
3.46410161514
2
2.71828182846
```

### 2. Trigonometri

EMT menggunakan radian secara default. Gunakan tanda derajat atau deg()
untuk memasukkan sudut dalam derajat.

```text
sin(30°), cos(60°), tan(45°)
0.5
0.5
1
sin(pi/6), cos(pi/3), deg(arcsin(0.5))
0.5
0.5
30
```

### 3. Vektor dan Matriks

Contoh membuat vektor, menghitung rata-rata, serta operasi matriks.

```text
v1=[2,4,6,8,10];
mean(v1), sum(v1), max(v1), min(v1)
6
30
10
2
A1=[1,2;3,4];
B1=[5,6;7,8];
A1+B1, A1*B1, det(A1), transpose(A1)
            6             8 
           10            12 
            5            12 
           21            32 
-2
            1             3 
            2             4 
```

### 4. Bilangan Kompleks

Contoh menentukan bagian riil, bagian imajiner, dan modulus bilangan kompleks.

```text
z1=3+4*I;
re(z1), im(z1), abs(z1), conj(z1)
3
4
5
3-4i
```

### 5. Persamaan dan Faktorisasi Simbolik

Awali perintah simbolik dengan tanda &. Contoh berikut mengembangkan,
memfaktorkan, dan menyelesaikan persamaan kuadrat.

```text
&expand((x+2)^2)
                              2
                             x  + 4 x + 4
&factor(x^2+7*x+12)
                           (x + 3) (x + 4)
&solve(x^2-5*x+6=0,x)
                            [x = 3, x = 2]
```

### 6. Turunan dan Integral

Gunakan diff() untuk turunan dan integrate() untuk integral simbolik.

```text
&diff(x^3+2*x^2-5*x+1,x)
                               2
                            3 x  + 4 x - 5
&integrate(3*x^2+4*x-5,x)
                            3      2
                           x  + 2 x  - 5 x
```

### 7. Substitusi Nilai pada Ekspresi Simbolik

Simpan ekspresi dengan &=, kemudian gunakan with untuk memasukkan nilai.

```text
f1 &= x^2+3*x+2
                              2
                             x  + 3 x + 2
&f1 with x=2
                                  12
```

### 8. Grafik Fungsi Dua Dimensi

Perintah plot2d() digunakan untuk menggambar grafik fungsi. Contoh berikut
menggambar parabola y=x^2-4 pada interval -4 sampai 4.

```text
plot2d("x^2-4",-4,4)
```

Untuk menggambar fungsi sinus pada interval -2*pi sampai 2*pi:

```text
plot2d("sin(x)",-2*pi,2*pi)
```

### 9. Latihan Mandiri

Cobalah mengganti nilai atau fungsi pada perintah berikut, lalu jalankan
kembali untuk melihat perubahan hasilnya.

```text
p=7; q=3; p^2+q^2, p*q
58
21
M=[2,1;1,3]; det(M), trace(M)
5
Name expected at: (M)!
Error in:
 M=[2,1;1,3]; det(M), trace(M) ...
                           ^
&factor(x^2-9)
                           (x - 3) (x + 3)
&diff(sin(x),x)
                                cos(x)
plot2d("x^3-3*x",-3,3)

```

Catatan: Jika grafik tidak terlihat, tampilkan jendela grafik dengan F11.
Pastikan perintah plot2d dijalankan pada baris perintah EMT, bukan ditulis
sebagai komentar. Simpan notebook setelah seluruh perintah berhasil dijalankan.

## Akhir Dokumen

# EMT untuk Perhitungan Aljabar

## EMT untuk Perhitungan Aljabar

Pada notebook ini Anda belajar menggunakan EMT untuk melakukan berbagai perhitungan
terkait dengan materi atau topik dalam Aljabar. Kegiatan yang harus Anda lakukan adalah
sebagai berikut:

- Membaca secara cermat dan teliti notebook ini;
- Menerjemahkan teks bahasa Inggris ke bahasa Indonesia;
- Mencoba contoh-contoh perhitungan (perintah EMT) dengan cara meng-ENTER setiap
perintah EMT yang ada (pindahkan kursor ke baris perintah)
- Jika perlu Anda dapat memodifikasi perintah yang ada dan memberikan
keterangan/penjelasan tambahan terkait hasilnya.
- Menyisipkan baris-baris perintah baru untuk mengerjakan soal-soal Aljabar dari file
PDF yang saya berikan;
- Memberi catatan hasilnya.
- Jika perlu tuliskan soalnya pada teks notebook (menggunakan format LaTeX).
- Gunakan tampilan hasil semua perhitungan yang eksak atau simbolik dengan format
LaTeX. (Seperti contoh-contoh pada notebook ini.)

### Contoh pertama

Menyederhanakan bentuk aljabar:

$$
6x^{-3}y^5\times -7x^2y^{-9}
$$

```text
$&6*x^(-3)*y^5*-7*x^2*y^(-9)
```

Menjabarkan:

$$
(6x^{-3}+y^5)(-7x^2-y^{-9})
$$

```text
$&showev('expand((6*x^(-3)+y^5)*(-7*x^2-y^(-9))))
```

### The Command Line

A command line of Euler consists of one or several Euler commands followed by
a semicolon ";" or a comma ",". The semicolon prevents the printing of the
result. The comma after the last command can be omitted.

The following command line will only print the result of the expression, not
the assignments or the format commands.

```text
r:=2; h:=4; pi*r^2*h/3
16.7551608191
```

Commands must be separated with a blank. The following command line prints
its two results.

```text
pi*2*r*h, %+2*pi*r*h // Ingat tanda % menyatakan hasil perhitungan terakhir sebelumnya
50.2654824574
100.530964915
```

Command lines are executed in the order the user presses return. So you get a
new value each time you execute the second line.

```text
x := 1;
x := cos(x) // nilai cosinus (x dalam radian)
0.540302305868
x := cos(x)
0.857553215846
```

If two lines are connected with "..." both lines will always execute
simultaneously.

```text
x := 1.5; ...
x := (x+2/x)/2, x := (x+2/x)/2, x := (x+2/x)/2, 
1.41666666667
1.41421568627
1.41421356237
```

This is also a good way to spread a long command over two or more lines. You
can press Ctrl+Return to split a line in two at the current cursor position,
or Ctlr+Back to join the lines.

To fold all multi-lines press Ctrl+L. Then the subsequent lines will only be
visible, if one of them has the focus. To fold a single multi-line start the
first line with "%+ ".

```text
%+ x=4+5; ...
// This line will not be visible once the cursor is off the line
```

A line starting with %% will be completely invisible.

```text
%% x^2 // This line will be invisible.
81
```

Euler supports loops in command lines, as long as they fit into one single
line or a multi-line. In programs, this restrictions does not hold, of
course. For more information consult the following introduction.

```text
x=1; for i=1 to 5; x := (x+2/x)/2, end; // menghitung akar 2
1.5
1.41666666667
1.41421568627
1.41421356237
1.41421356237
```

It is okay to use a multi-line. Make sure the line ends with " ...".

```text
x := 1.5; // comments go here before the ...
repeat xnew:=(x+2/x)/2; until xnew~=x; ...
x := xnew; ...
end; ...
x,
1.41421356237
```

Conditional structures do also work.

```text
if E^pi>pi^E; then "Thought so!", endif;
Thought so!
```

When you execute a command, the cursor can be at any position in the command
line. You can go back to a previous command or skip to the next command with
the arrow keys. Or you can click into the comment section above the command
to go to the command.

When you move the cursor along the line the opening and closing pairs of
brackets or parentheses will highlight. Also, watch the status line. After
the opening bracket of the sqrt() function, the status line will display a
help text for the function. Execute the command with the return key.

```text
sqrt(sin(10°)/cos(20°))
0.429875017772
```

To see help for the most recent command, open the help window with F1. There,
you can enter text to search for. On an empty line, the help for the help
window will be displayed. You can press escape to clear the line, or to close
the help window.

You can double click on any command to open the help for this command. Try
double clicking the exp command below in the command line.

```text
exp(log(2.5))
2.5
```

You can copy and paste in Euler too. Use Ctrl-C and Ctrl-V for this. To mark
a text, drag the mouse or use shift together with any cursor key. Moreover,
you can copy the highlighted brackets.

```text
//
```

### Basic Syntax

Euler knows the usual mathematical functions. As you have seen above, trigonometric
functions work in radian or degree. To convert to degrees, append the degree symbol
(with the F7 key) to the value, or use the function rad(x). The square root function is
called sqrt in Euler. Of course, x^(1/2) is also possible.

To set variables, use either "=" or ":=". For the sake of clarity, this introduction
uses the latter form. Spaces do not matter. But a space between commands is expected.

Multiple commands in one line are separated with "," or ";". The semicolon suppresses
the output of the command. At the end of the command line a "," is assumed, if ";" is
missing.

```text
g:=9.81; t:=2.5; 1/2*g*t^2
30.65625
```

EMT uses a programming syntax for expressions. To enter

$$
e^2 \cdot \left( \frac{1}{3+4 \log(0.6)}+\frac{1}{7} \right)
$$

you have to set the correct brackets and use / for fractions. Watch the highlighted
brackets for assistance. Note that the Euler constant e is named E in EMT.

```text
E^2*(1/(3+4*log(0.6))+1/7)
8.77908249441
```

To compute a complicate expression like

$$
\left(\frac{\frac17 + \frac18 + 2}{\frac13 + \frac12}\right)^2 \pi
$$

you need to enter it in line form.

```text
((1/7 + 1/8 + 2) / (1/3 + 1/2))^2 * pi
23.2671801626
```

Carefully put brackets around sub-expressions that need to be computed first.
EMT assists you by highlighting the expression that the closing bracket finishes.
You will also have to enter the name "pi" for the Greek letter pi.

The result of this computation is a floating point number. It is by
default printed with about 12 digits accuracy.
In the following command line, we also learn how we can refer to the previous
result within the same line.

```text
1/3+1/7, fraction %
0.47619047619
10/21
```

An Euler command can be an expression or a primitive command. An expression
is made of operators and functions. If necessary, it must contain brackets to
force the correct order of execution. In doubt, setting a bracket is a good
idea. Note that EMT shows opening and closing brackets while editing the
command line.

```text
(cos(pi/4)+1)^3*(sin(pi/4)+1)^2
14.4978445072
```

The numerical operators of Euler include

+ unary or operator plus
- unary or operator minus
*, /
. the matrix product
a^b power for positive a or integer b (a**b works too)
n! the factorial operator

and many more.

Here are some of the functions you might need. There are many more.

sin,cos,tan,atan,asin,acos,rad,deg
log,exp,log10,sqrt,logbase
bin,logbin,logfac,mod,floor,ceil,round,abs,sign
conj,re,im,arg,conj,real,complex
beta,betai,gamma,complexgamma,ellrf,ellf,ellrd,elle
bitand,bitor,bitxor,bitnot

Some commands have aliases, e.g. ln for log.

```text
ln(E^2), arctan(tan(0.5))
2
0.5
sin(30°)
0.5
```

Make sure to use parentheses (round brackets), whenever there is doubt about
the order of execution! The following is not the same as (2^3)^4, which is
the default for 2^3^4 in EMT (some numerical systems do it the other way).

```text
2^3^4, (2^3)^4, 2^(3^4)
2.41785163923e+24
4096
2.41785163923e+24
```

### Real Numbers

The primary data type in Euler is the real number. Reals are
represented in IEEE format with about 16 decimal digits of accuracy.

```text
longest 1/3
     0.3333333333333333 
```

The internal dual representation takes 8 bytes.

```text
printdual(1/3)
1.0101010101010101010101010101010101010101010101010101*2^-2
printhex(1/3)
5.5555555555554*16^-1
```

### Strings

A string in Euler is defined with "...".

```text
"A string can contain anything."
A string can contain anything.
```

Strings can be concatenated with | or with +. This also works with numbers,
which are converted to strings in that case.

```text
"The area of the circle with radius " + 2 + " cm is " + pi*4 + " cm^2."
The area of the circle with radius 2 cm is 12.5663706144 cm^2.
```

The print function does also convert a number to a string. It can take a
number of digits and a number of places (0 for dense output), and optimally a
unit.

```text
"Golden Ratio : " + print((1+sqrt(5))/2,5,0)
Golden Ratio : 1.61803
```

There is a special string none, which does not print. It is returned by some
functions, when the result does not matter. (It is returned automatically, if
the function does not have a return statement.)

```text
none
```

To convert a string to a number simply evaluate it. This works for
expressions too (see below).

```text
"1234.5"()
1234.5
```

To define a string vector, use the vector [...] notation.

```text
v:=["affe","charlie","bravo"]
affe
charlie
bravo
```

The empty string vector is denoted by [none]. String vectors can be
concatenated.

```text
w:=[none]; w|v|v
affe
charlie
bravo
affe
charlie
bravo
```

Strings can contain Unicode characters. Internally, these strings contain
UTF-8 code. To generate such a string, use u"..." and one of the HTML
entities.

Unicode strings can be concatenated like other strings.

```text
u"&alpha; = " + 45 + u"&deg;" // pdfLaTeX mungkin gagal menampilkan secara benar
ï»¿Î± = 45Â°
```

I

```text

```

In comments, the same entities like &alpha;, &beta; etc. can be used. This may be
a quick alternative to Latex. (More details on comments below).

```text
//
```

There are some functions to create or analyze unicode strings. The function
strtochar() will recognize Unicode strings, and translate them correctly.

```text
v=strtochar(u"&Auml; is a German letter")
[196,  32,  105,  115,  32,  97,  32,  71,  101,  114,  109,  97,  110,
32,  108,  101,  116,  116,  101,  114]
```

The result is a vector of Unicode numbers. The converse function is
chartoutf().

```text
v[1]=strtochar(u"&Uuml;")[1]; chartoutf(v)
ï»¿Ãœ is a German letter
```

The function utf() can translate a string with entities in a variable into a
Unicode string.

```text
s="We have &alpha;=&beta;."; utf(s) // pdfLaTeX mungkin gagal menampilkan secara benar
ï»¿We have Î±=Î².
```

It is also possible to use numerical entities.

```text
u"&#196;hnliches"
ï»¿Ã„hnliches
```

### Boolean Values

Boolean values are represented with 1=true or 0=false in Euler.
Strings can be compared, just like numbers.

```text
2<1, "apel"<"banana"
0
1
```

"and" is the operator "&&" and "or" is the operator "||", as in the C
language. (The words "and" and "or" can only be used in conditions for "if".)

```text
2<E && E<3
1
```

Boolean operators obey the rules of the matrix language.

```text
(1:10)>5, nonzeros(%)
[0,  0,  0,  0,  0,  1,  1,  1,  1,  1]
[6,  7,  8,  9,  10]
```

You can use the function nonzeros() to extract specific elements form a
vector. In the example, we use the conditional isprime(n).

```text
N=2|3:2:99 // N berisi elemen 2 dan bilangan2 ganjil dari 3 s.d. 99
[2,  3,  5,  7,  9,  11,  13,  15,  17,  19,  21,  23,  25,  27,  29,
31,  33,  35,  37,  39,  41,  43,  45,  47,  49,  51,  53,  55,  57,
59,  61,  63,  65,  67,  69,  71,  73,  75,  77,  79,  81,  83,  85,
87,  89,  91,  93,  95,  97,  99]
N[nonzeros(isprime(N))] //pilih anggota2 N yang prima
[2,  3,  5,  7,  11,  13,  17,  19,  23,  29,  31,  37,  41,  43,  47,
53,  59,  61,  67,  71,  73,  79,  83,  89,  97]
```

### Output Formats

The default output format of EMT prints 12 digits. To make sure that
we see the default, we reset the format.

```text
defformat; pi
3.14159265359
```

Internally, EMT uses the IEEE standard for double numbers with about 16
decimal digits. To see the full number of digits, use the command
"longestformat", or we use the operator "longest" to display the result in
the longest format.

```text
longest pi
      3.141592653589793 
```

Here is the internal hexadecimal representation of a double number.

```text
printhex(pi)
3.243F6A8885A30*16^0
```

The output format can be changed permanently with a format command.

```text
format(12,5); 1/3, pi, sin(1)
    0.33333 
    3.14159 
    0.84147 
```

The default is format(12).

```text
format(12); 1/3
0.333333333333
```

Functions like "shortestformat", "shortformat", "longformat" work for vectors
in the following way.

```text
shortestformat; random(3,8)
  0.66    0.2   0.89   0.28   0.53   0.31   0.44    0.3 
  0.28   0.88   0.27    0.7   0.22   0.45   0.31   0.91 
  0.19   0.46  0.095    0.6   0.43   0.73   0.47   0.32 
```

The default format for scalars is format(12). But this can be changed.

```text
setscalarformat(5); pi
3.1416
```

The function "longestformat" set the scalar format too.

```text
longestformat; pi
3.141592653589793
```

For reference, here is a list of the most important output formats.

shortestformat shortformat longformat, longestformat
format(length,digits) goodformat(length)
fracformat(length)
defformat

The internal accuracy of EMT is about 16 decimal places, which is the IEEE
standard. Numbers are stored in this internal format.

But the output format of EMT can be set in a flexible way.

```text
longestformat; pi,
3.141592653589793
format(10,5); pi
  3.14159 
```

The default is defformat().

```text
defformat; // default
```

There are short operators which print only one value. The operator "longest"
will print all valid digits of a number.

```text
longest pi^2/2
      4.934802200544679 
```

There is also a short operator for printing a result in fractional format. We
have already used it above.

```text
fraction 1+1/2+1/3+1/4
25/12
```

Since the internal format uses a binary way to store numbers, the value 0.1
will not be represented exactly. The error adds up a bit, as you see in the
following computation.

```text
longest 0.1+0.1+0.1+0.1+0.1+0.1+0.1+0.1+0.1+0.1-1
 -1.110223024625157e-16 
```

But with the default "longformat" you will not notice this. For convenience,
the output of very small numbers is 0.

```text
0.1+0.1+0.1+0.1+0.1+0.1+0.1+0.1+0.1+0.1-1
0
```

## Expressions

Strings or names can be used to store mathematical expressions, which can be evaluated
by EMT. For this, use parentheses after the expression. If you intend to use a string
as an expression, use the convention to name it "fx" or "fxy" etc. Expressions take
precedence over functions.

Global variables can be used in the evaluation.

```text
r:=2; fx:="pi*r^2"; longest fx()
      12.56637061435917 
```

Parameters are assigned to x, y, and z in that order. Additional parameters
can be added using assigned parameters.

```text
fx:="a*sin(x)^2"; fx(5,a=-1)
-0.919535764538
```

Note that expression will always use global variables, even if there is a
variable in a function with the same name. (Otherwise the evaluation of
expressions in functions could have very confusing results for the user that
called the function.)

```text
at:=4; function f(expr,x,at) := expr(x); ...
f("at*x^2",3,5) // computes 4*3^2 not 5*3^2
36
```

If you want to use another value for "at" than the global value you need to
add "at=value".

```text
at:=4; function f(expr,x,a) := expr(x,at=a); ...
f("at*x^2",3,5)
45
```

For reference, we remark that call collections (discussed elsewhere) can
contain expressions. So we can make the above example as follows.

```text
at:=4; function f(expr,x) := expr(x); ...
f({{"at*x^2",at=5}},3)
45
```

Expressions in x are often used just like functions.
Note that defining a function with the same name like a global symbolic
expression deletes this variable to avoid confusion between symbolic
expressions and functions.

```text
f &= 5*x;
function f(x) := 6*x;
f(2)
12
```

By way of convention, symbolic or numerical expressions should be named fx,
fxy etc. This naming scheme should not be used for functions.

```text
fx &= diff(x^x,x); $&fx
```

A special form of an expression allows any variable as an unnamed parameter
to the evaluation of the expression, not just "x", "y" etc. For this, start
the expression with "@(variables) ...".

```text
"@(a,b) a^2+b^2", %(4,5)
@(a,b) a^2+b^2
41
```

This allows to manipulate expressions in other variables for functions of EMT
which need an expression in "x".

The most elementary way to define a simple function is to store its formula
in a symbolic or numerical expression. If the main variable is x, the
expression can be evaluated just like a function.

As you see in the following example, global variables are visible during the
evaluation.

```text
fx &= x^3-a*x;  ...
a=1.2; fx(0.5)
-0.475
```

All other variables in the expression can be specified in the evaluation
using an assigned parameter.

```text
fx(0.5,a=1.1)
-0.425
```

An expression needs not be symbolic. This is necessary, if the expression
contains functions, which are only known in the numerical kernel, not in
Maxima.

## Symbolic Mathematics

EMT does symbolic math with the help of Maxima. For details, start with the
following tutorial, or browse the reference for Maxima. Experts in Maxima
should note that there are differences in the syntax between the original
syntax of Maxima and the default syntax of symbolic expressions in EMT.

Symbolic math is integrated seamlessly into Euler with &. Any expression
starting with & is a symbolic expression. It is evaluated and printed by
Maxima.

First of all, Maxima has an "infinite" arithmetic which can handle
very large numbers.

```text
$&44!
```

This way, you can compute large results exactly. Let us compute

$$
C(44,10) = \frac{44!}{34! \cdot 10!}
$$

```text
$& 44!/(34!*10!) // nilai C(44,10)
```

Of course, Maxima has a more efficient function for this (as does the
numerical part of EMT).

```text
$binomial(44,10) //menghitung C(44,10) menggunakan fungsi binomial()
```

To learn more about a specific function double click on it. E.g., try double clicking
on "&binomial" in the previous command line. This opens the documentation of Maxima as
provided by the authors of that program.

You will learn that the following works too.

$$
C(x,3)=\frac{x!}{(x-3)!3!}=\frac{(x-2)(x-1)x}{6}
$$

```text
$binomial(x,3) // C(x,3)
```

If you want to replace x with any specific value use "with".

```text
$&binomial(x,3) with x=10 // substitusi x=10 ke C(x,3)
```

That way you can use a solution of an equation in another equation.

Symbolic expressions are printed by Maxima in 2D form. The reason for this is a special
symbolic flag in the string.

As you will have seen in previous and following examples, if you have LaTeX installed,
you can print a symbolic expression with Latex. If not, the following command will
issue an error message.

To print a symbolic expression with LaTeX, use $ infront of & (or you may ommit &)
before the command. Do not run the Maxima commands with $, if you don't have LaTeX
installed.

```text
$(3+x)/(x^2+1)
```

Symbolic expressions are parsed by Euler. If you need a complex syntax in one
expression, you can enclose the expression in "...". To use more than a
simple expression is possible, but strongly discouraged.

```text
&"v := 5; v^2"
                                  25
```

For completeness, we remark that symbolic expressions can be used in
programs, but need to be enclosed in quotes. Moreover, it is much more
effective to call Maxima at compile time if possible.

```text
$&expand((1+x)^4), $&factor(diff(%,x)) // diff: turunan, factor: faktor
```

Again, % refers to the previous result.

To make things easier we save the solution to a symbolic variable.
Symbolic variables are defined with "&=".

```text
fx &= (x+1)/(x^4+1); $&fx
```

Symbolic expressions can be used in other symbolic expressions.

```text
$&factor(diff(fx,x))
```

A direct input of Maxima commands is available too. Start the command line
with "::". The syntax of Maxima is adapted to the syntax of EMT (called the
"compatibility mode").

```text
&factor(20!)
                         2432902008176640000
::: factor(10!)
                               8  4  2
                              2  3  5  7
:: factor(20!)
                        18  8  4  2
                       2   3  5  7  11 13 17 19
```

If you are an expert in Maxima, you may wish to use the original syntax of
Maxima. You can do this with ":::".

```text
::: av:g$ av^2;
                                   2
                                  g
fx &= x^3*exp(x), $fx
                                 3  x
                                x  E
```

Such variables can be used in other symbolic expressions. Note, that in the
following command the right hand side of &= is evaluated before the
assignment to Fx.

```text
&(fx with x=5), $%, &float(%)
                                     5
                                125 E
                          18551.64488782208
fx(5)
18551.6448878

```

For the evaluation of an expression with specific values of the variables,
you can use the "with" operator.

The following command line also demonstrates that Maxima can evaluate an
expression numerically with float().

```text
&(fx with x=10)-(fx with x=5), &float(%)
                                10        5
                          1000 E   - 125 E
                         2.20079141499189e+7
$factor(diff(fx,x,2))
```

To get the Latex code for an expression, you can use the tex command.

```text
tex(fx)
x^3\,e^{x}
```

Symbolic expressions can be evaluated just like numerical expressions.

```text
fx(0.5)
0.206090158838
```

In symbolic expressions, this does not work, since Maxima does not support
it. Instead, use the "with" syntax (a nicer form of the at(...) command of
Maxima).

```text
$&fx with x=1/2
```

The assignment can also be symbolic.

```text
$&fx with x=1+t

```

The command solve solves symbolic expressions for a variable in Maxima. The
result is a vector of solutions.

```text
$&solve(x^2+x=4,x)
```

Compare with the numerical "solve" command in Euler, which needs a start
value, and optionally a target value.

```text
solve("x^2+x",1,y=4)
1.56155281281
```

The numerical values of the symbolic solution can be computed by evaluation
of the symbolic result. Euler will read over the assignments x= etc. If you
do not need the numerical results for further computations you can also let
Maxima find the numerical values.

```text
sol &= solve(x^2+2*x=4,x); $&sol, sol(), $&float(sol)
[-3.23607,  1.23607]
```

To get a specific symbolic solution, one can use "with" and an index.

```text
$&solve(x^2+x=1,x), x2 &= x with %[2]; $&x2
```

To solve a system of equations, use a vector of equations. The result is a
vector of solutions.

```text
sol &= solve([x+y=3,x^2+y^2=5],[x,y]); $&sol, $&x*y with sol[1]
```

Symbolic expressions can have flags, which indicate a special treatment in
Maxima. Some flags can be used as commands too, others can't. Flags are
appended with "|" (a nicer form of "ev(...,flags)")

```text
$& diff((x^3-1)/(x+1),x) //turunan bentuk pecahan
$& diff((x^3-1)/(x+1),x) | ratsimp //menyederhanakan pecahan
$&factor(%)
```

## Functions

In EMT, functions are programs defined with the command "function". It can be a
one-line function or multiline function.
A one-line function can be numerical or symbolic. A numerical one-line function is
defined by ":=".

```text
function f(x) := x*sqrt(x^2+1)
```

For an overview, we show all possible definitions for one-line functions. A
function can be evaluated just like any built-in Euler function.

```text
f(2)
4.472135955
```

This function will work for vectors too, obeying the matrix language of
Euler, since the expressions used in the function are vectorized.

```text
f(0:0.1:1)
[0,  0.100499,  0.203961,  0.313209,  0.430813,  0.559017,  0.699714,
0.854459,  1.0245,  1.21083,  1.41421]
```

Functions can be plotted. Instead of expressions, we need only provide the
function name.

In contrast to symbolic or numerical expressions, the function name must be
provided in a string.

```text
solve("f",1,y=1)
0.786151377757
```

By default, if you need to overwrite a built-in function, you must add the
keyword "overwrite". Overwriting built-in functions is dangerous and can
cause problems for other functions depending on them.

You can still call the built-in function as "_...", if it is function in the
Euler core.

```text
function overwrite sin (x) := _sin(x°) // redine sine in degrees
sin(45)
0.707106781187
```

We better remove this redefinition of sin.

```text
forget sin; sin(pi/4)
0.707106781187
```

### Default Parameters

Numerical function can have default parameters.

```text
function f(x,a=1) := a*x^2
```

Omitting this parameter uses the default value.

```text
f(4)
16
```

Setting it overwrites the default value.

```text
f(4,5)
80
```

An assigned parameter overwrite it too. This is used by many Euler functions
like plot2d, plot3d.

```text
f(4,a=1)
16
```

If a variable is not a parameter, it must be global. One-line functions can
see global variables.

```text
function f(x) := a*x^2
a=6; f(2)
24
```

But an assigned parameter overrides the global value.

If the argument is not in the list of pre-defined parameters, it must be
declared with ":="!

```text
f(2,a:=5)
20
```

Symbolic functions are defined with "&=". They are defined in Euler and
Maxima, and work in both worlds. The defining expression is run through
Maxima before the definition.

```text
function g(x) &= x^3-x*exp(-x); $&g(x)
```

Symbolic functions can be used in symbolic expressions.

```text
$&diff(g(x),x), $&% with x=4/3
```

They can also be used in numerical expressions. Of course, this will only
work if EMT can interpret everything inside the function.

```text
g(5+g(1))
178.635099908
```

They can be used to define other symbolic functions or expressions.

```text
function G(x) &= factor(integrate(g(x),x)); $&G(c) // integrate: mengintegralkan

solve(&g(x),0.5)
0.703467422498
```

The following works too, since Euler uses the symbolic expression in the
function g, if it does not find a symbolic variable g, and if there is a
symbolic function g.

```text
solve(&g,0.5)
0.703467422498
function P(x,n) &= (2*x-1)^n; $&P(x,n)
function Q(x,n) &= (x+2)^n; $&Q(x,n)
$&P(x,4), $&expand(%)
P(3,4)
625
$&P(x,4)+ Q(x,3), $&expand(%)
$&P(x,4)-Q(x,3), $&expand(%), $&factor(%)
$&P(x,4)*Q(x,3), $&expand(%), $&factor(%)
$&P(x,4)/Q(x,1), $&expand(%), $&factor(%)
function f(x) &= x^3-x; $&f(x)
```

With &= the function is symbolic, and can be used in other symbolic
expressions.

```text
$&integrate(f(x),x)
```

With := the function is numerical. A good example is a definite integral like

$$
f(x) = \int_1^x t^t \, dt,
$$

which can not be evaluated symbolically.

If we redefine the function with the keyword "map" it can be used for vectors
x. Internally, the function is called for all values of x once, and the
results are stored in a vector.

```text
function map f(x) := integrate("x^x",1,x)
f(0:0.5:2)
[-0.783431,  -0.410816,  0,  0.676863,  2.05045]
```

Functions can have default values for parameters.

```text
function mylog (x,base=10) := ln(x)/ln(base);
```

Now the function can be called with or without a parameter "base".

```text
mylog(100), mylog(2^6.7,2)
2
6.7
```

Moreover, it is possible to use assigned parameters.

```text
mylog(E^2,base=E)
2
```

Often, we want to use functions for vectors at one place, and for individual
elements at other places. This is possible with vector parameters.

```text
function f([a,b]) &= a^2+b^2-a*b+b; $&f(a,b), $&f(x,y)
```

Such a symbolic function can be used for symbolic variables.

But the function can also be used for a numerical vector.

```text
v=[3,4]; f(v)
17
```

There are also purely symbolic functions, which cannot be used numerically.

```text
function lapl(expr,x,y) &&= diff(expr,x,2)+diff(expr,y,2)//turunan parsial kedua
                 diff(expr, y, 2) + diff(expr, x, 2)
$&realpart((x+I*y)^4), $&lapl(%,x,y)
```

But of course, they can be used in symbolic expressions or in the definition
of symbolic functions.

```text
function f(x,y) &= factor(lapl((x+y^2)^5,x,y)); $&f(x,y)
```

To summarize

- &= defines symbolic functions,
- := defines numerical functions,
- &&= defines purely symbolic functions.

## Solving Expressions

Expressions can be solved numerically and symbolically.

To solve a simple expression of one variable, we can use the solve()
function. It needs a start value to start the search. Internally,
solve() uses the secant method.

```text
solve("x^2-2",1)
1.41421356237
```

This works for symbolic expression too. Take the following function.

```text
$&solve(x^2=2,x)
$&solve(x^2-2,x)
$&solve(a*x^2+b*x+c=0,x)
$&solve([a*x+b*y=c,d*x+e*y=f],[x,y])


px &= 4*x^8+x^7-x^4-x; $&px
```

Now we search the point, where the polynomial is 2. In solve(), the default
target value y=0 can be changed with an assigned variable.
We use y=2 and check by evaluating the polynomial at the previous result.

```text
solve(px,1,y=2), px(%)
0.966715594851
2
```

Solving a symbolic expression in symbolic form returns a list of solutions.
We use the symbolic solver solve() provided by Maxima.

```text
sol &= solve(x^2-x-1,x); $&sol
```

The easiest way to get the numerical values is to evaluate the solution
numerically just like an expression.

```text
longest sol()
    -0.6180339887498949       1.618033988749895 
```

To use the solutions symbolically in other expressions, the easiest way is
"with".

```text
$&x^2 with sol[1], $&expand(x^2-x-1 with sol[2])
```

Solving systems of equations symbolically can be done with vectors of
equations and the symbolic solver solve(). The answer is a list of lists of
equations.

```text
$&solve([x+y=2,x^3+2*y+x=4],[x,y])
```

The function f() can see global variables. But often we want to use
local parameters.

$$
a^x-x^a = 0.1
$$

with a=3.

```text
function f(x,a) := x^a-a^x;
```

One way to pass the additional parameter to f() is to use a list with the
function name and the parameters (the other way are semicolon parameters).

```text
solve({{"f",3}},2,y=0.1)
2.54116291558
```

This does also work with expressions. But then, a named list element has to
be used. (More on lists in the tutorial about the syntax of EMT).

```text
solve({{"x^a-a^x",a=3}},2,y=0.1)
2.54116291558
```

## Menyelesaikan Pertidaksamaan

Untuk menyelesaikan pertidaksamaan, EMT tidak akan dapat melakukannya,
melainkan dengan bantuan Maxima, artinya secara eksak (simbolik).
Perintah Maxima yang digunakan adalah fourier_elim(), yang harus
dipanggil dengan perintah "load(fourier_elim)" terlebih dahulu.

```text
&load(fourier_elim)
        C:/Program Files/Euler x64/maxima/share/maxima/5.35.1/share/f\
ourier_elim/fourier_elim.lisp
$&fourier_elim([x^2 - 1>0],[x]) // x^2-1 > 0
$&fourier_elim([x^2 - 1<0],[x]) // x^2-1 < 0
$&fourier_elim([x^2 - 1 # 0],[x]) // x^-1 <> 0
$&fourier_elim([x # 6],[x])
$&fourier_elim([x < 1, x > 1],[x]) // tidak memiliki penyelesaian
$&fourier_elim([minf < x, x < inf],[x]) // solusinya R
$&fourier_elim([x^3 - 1 > 0],[x])
$&fourier_elim([cos(x) < 1/2],[x]) // ??? gagal

$&fourier_elim([y-x < 5, x - y < 7, 10 < y],[x,y]) // sistem pertidaksamaan
$&fourier_elim([y-x < 5, x - y < 7, 10 < y],[y,x])
$&fourier_elim((x + y < 5) and (x - y >8),[x,y])
$&fourier_elim(((x + y < 5) and x < 1) or  (x - y >8),[x,y])
&fourier_elim([max(x,y) > 6, x # 8, abs(y-1) > 12],[x,y])
        [6 < x, x < 8, y < - 11] or [8 < x, y < - 11]
 or [x < 8, 13 < y] or [x = y, 13 < y] or [8 < x, x < y, 13 < y]
 or [y < x, 13 < y]
$&fourier_elim([(x+6)/(x-9) <= 6],[x])

```

## The Matrix Language

The documentation of the EMT core contains a detailed discussion on the
matrix language of Euler.

Vectors and matrices are entered with square brackets, elements separated by
commas, rows separated by semicolons.

```text
A=[1,2;3,4]
            1             2 
            3             4 
```

The matrix product is denoted by a dot.

```text
b=[3;4]
            3 
            4 
b' // transpose b
[3,  4]
inv(A) //inverse A
           -2             1 
          1.5          -0.5 
A.b //perkalian matriks
           11 
           25 
A.inv(A)
            1             0 
            0             1 
```

The main point of a matrix language is that all functions and operators work
element for element.

```text
A.A
            7            10 
           15            22 
A^2 //perpangkatan elemen2 A
            1             4 
            9            16 
A.A.A
           37            54 
           81           118 
power(A,3) //perpangkatan matriks
           37            54 
           81           118 
A/A //pembagian elemen-elemen matriks yang seletak
            1             1 
            1             1 
A/b //pembagian elemen2 A oleh elemen2 b kolom demi kolom (karena b vektor kolom)
     0.333333      0.666667 
         0.75             1 
A\b // hasilkali invers A dan b, A^(-1)b 
           -2 
          2.5 
inv(A).b
           -2 
          2.5 
A\A   //A^(-1)A
            1             0 
            0             1 
inv(A).A
            1             0 
            0             1 
A*A //perkalin elemen-elemen matriks seletak
            1             4 
            9            16 
```

This is not the matrix product, but a multiplication element by element. The
same works for vectors.

```text
b^2 // perpangkatan elemen-elemen matriks/vektor
            9 
           16 
```

If one of the operands is a vector or a scalar it is expanded in the
natural way.

```text
2*A
            2             4 
            6             8 
```

E.g., if the operand is a column vector its elements are applied to
all rows of A.

```text
[1,2]*A
            1             4 
            3             8 
```

If it is a row vector it is applied to all columns of A.

```text
A*[2,3]
            2             6 
            6            12 
```

One can imagine this multiplication as if the row vector v had been
duplicated to form a matrix of the same size as A.

```text
dup([1,2],2) // dup: menduplikasi/menggandakan vektor [1,2] sebanyak 2 kali (baris)
            1             2 
            1             2 
A*dup([1,2],2) 
            1             4 
            3             8 
```

This does also apply for two vectors where one is a row vector and the
other is a column vector. We compute i*j for i,j from 1 to 5. The trick is to multiply 1:5
with its transpose. The matrix language of Euler automatically
generates a table of values.

```text
(1:5)*(1:5)' // hasilkali elemen-elemen vektor baris dan vektor kolom
            1             2             3             4             5 
            2             4             6             8            10 
            3             6             9            12            15 
            4             8            12            16            20 
            5            10            15            20            25 
```

Again, remember that this is not the matrix product!

```text
(1:5).(1:5)' // hasilkali vektor baris dan vektor kolom
55
sum((1:5)*(1:5)) // sama hasilnya
55
```

Even operators like < or == work in the same way.

```text
(1:10)<6 // menguji elemen-elemen yang kurang dari 6
[1,  1,  1,  1,  1,  0,  0,  0,  0,  0]
```

E.g., we can count the number of elements satisfying a certain
condition with the function sum().

```text
sum((1:10)<6) // banyak elemen yang kurang dari 6
5
```

Euler has comparison operators, like "==", which checks for equality.

We get a vector of 0 and 1, where 1 stands for true.

```text
t=(1:10)^2; t==25 //menguji elemen2 t yang sama dengan 25 (hanya ada 1)
[0,  0,  0,  0,  1,  0,  0,  0,  0,  0]
```

From such a vector, "nonzeros" selects the non-zero elements.

In this case, we get the indices of all elements greater than 50.

```text
nonzeros(t>50) //indeks elemen2 t yang lebih besar daripada 50
[8,  9,  10]
```

Of course, we can use this vector of indices to get the corresponding
values in t.

```text
t[nonzeros(t>50)] //elemen2 t yang lebih besar daripada 50
[64,  81,  100]
```

As an example, let us find all squares of the numbers 1 to 1000, which
are 5 modulo 11 and 3 modulo 13.

```text
t=1:1000; nonzeros(mod(t^2,11)==5 && mod(t^2,13)==3)
[4,  48,  95,  139,  147,  191,  238,  282,  290,  334,  381,  425,
433,  477,  524,  568,  576,  620,  667,  711,  719,  763,  810,  854,
862,  906,  953,  997]
```

EMT is not completely effective for integer computations. It uses
double precision floating point internally. However, it is often very
useful.

We can check for primality. Let us find out, how many squares plus 1
are primes.

```text
t=1:1000; length(nonzeros(isprime(t^2+1)))
112
```

The function nonzeros() works only for vectors. For matrices, there is
mnonzeros().

```text
seed(2); A=random(3,4)
     0.765761      0.401188      0.406347      0.267829 
      0.13673      0.390567      0.495975      0.952814 
     0.548138      0.006085      0.444255      0.539246 
```

It returns the indices of the elements, which are not zeros.

```text
k=mnonzeros(A<0.4) //indeks elemen2 A yang kurang dari 0,4
            1             4 
            2             1 
            2             2 
            3             2 
```

These indices can be used to set the elements to some value.

```text
mset(A,k,0) //mengganti elemen2 suatu matriks pada indeks tertentu
     0.765761      0.401188      0.406347             0 
            0             0      0.495975      0.952814 
     0.548138             0      0.444255      0.539246 
```

The function mset() can also set the elements at the indices to the
entries of some other matrix.

```text
mset(A,k,-random(size(A)))
     0.765761      0.401188      0.406347     -0.126917 
    -0.122404     -0.691673      0.495975      0.952814 
     0.548138     -0.483902      0.444255      0.539246 
```

And it is possible to get the elements in a vector.

```text
mget(A,k)
[0.267829,  0.13673,  0.390567,  0.006085]
```

Another useful function is extrema, which returns the minimal and
maximal values in each row of the matrix and their positions.

```text
ex=extrema(A)
     0.267829             4      0.765761             1 
      0.13673             1      0.952814             4 
     0.006085             2      0.548138             1 
```

We can use this to extract the maximal values in each row.

```text
ex[,3]'
[0.765761,  0.952814,  0.548138]
```

This, of course, is the same as the function max().

```text
max(A)'
[0.765761,  0.952814,  0.548138]
```

But with mget(), we can extract the indices and use this information
to extract the elements at the same positions from another matrix.

```text
j=(1:rows(A))'|ex[,4], mget(-A,j)
            1             1 
            2             4 
            3             1 
[-0.765761,  -0.952814,  -0.548138]
```

## Other Matrix Functions (Building Matrix)

To build a matrix, we can stack one matrix on top of another. If both
do not have the same number of columns, the shorter one will be filled
with 0.

```text
v=1:3; v_v
            1             2             3 
            1             2             3 
```

Likewise, we can attach a matrix to another side by side, if both have
the same number of rows.

```text
A=random(3,4); A|v'
     0.032444     0.0534171      0.595713      0.564454             1 
      0.83916      0.175552      0.396988       0.83514             2 
    0.0257573      0.658585      0.629832      0.770895             3 
```

If they do not have the same number of rows the shorter matrix is
filled with 0.

There is an exception to this rule. A real number attached to a matrix
will be used as a column filled with that real number.

```text
A|1
     0.032444     0.0534171      0.595713      0.564454             1 
      0.83916      0.175552      0.396988       0.83514             1 
    0.0257573      0.658585      0.629832      0.770895             1 
```

It is possible to make a matrix of row and column vectors.

```text
[v;v]
            1             2             3 
            1             2             3 
[v',v']
            1             1 
            2             2 
            3             3 
```

The main purpose of this is to interpret a vector of expressions for
column vectors.

```text
"[x,x^2]"(v')
            1             1 
            2             4 
            3             9 
```

To get the size of A, we can use the following functions.

```text
C=zeros(2,4); rows(C), cols(C), size(C), length(C)
2
4
[2,  4]
4
```

For vectors, there is length().

```text
length(2:10)
9
```

There are many other functions, which generate matrices.

```text
ones(2,2)
            1             1 
            1             1 
```

This can also be used with one parameter. To get a vector with another
number than 1, use the following.

```text
ones(5)*6
[6,  6,  6,  6,  6]
```

Also a matrix of random numbers can be generated with random (uniform
distribution) or normal (Gauß distribution).

```text
random(2,2)
      0.66566      0.831835 
        0.977      0.544258 
```

Here is another useful function, which restructures the elements of a
matrix into another matrix.

```text
redim(1:9,3,3) // menyusun elemen2 1, 2, 3, ..., 9 ke bentuk matriks 3x3
            1             2             3 
            4             5             6 
            7             8             9 
```

With the following function, we can use this and the dup function to
write a rep() function, which repeats a vector n times.

```text
function rep(v,n) := redim(dup(v,n),1,n*cols(v))
```

Let us test.

```text
rep(1:3,5)
[1,  2,  3,  1,  2,  3,  1,  2,  3,  1,  2,  3,  1,  2,  3]
```

The function multdup() duplicates elements of a vector.

```text
multdup(1:3,5), multdup(1:3,[2,3,2])
[1,  1,  1,  1,  1,  2,  2,  2,  2,  2,  3,  3,  3,  3,  3]
[1,  1,  2,  2,  2,  3,  3]
```

The functions flipx() and flipy() revert the order of the rows or
columns of a matrix. I.e., the function flipx() flips horizontally.

```text
flipx(1:5) //membalik elemen2 vektor baris
[5,  4,  3,  2,  1]
```

For rotations, Euler has rotleft() and rotright().

```text
rotleft(1:5) // memutar elemen2 vektor baris
[2,  3,  4,  5,  1]
```

A special function is drop(v,i), which removes the elements with the
indices in i from the vector v.

```text
drop(10:20,3)
[10,  11,  13,  14,  15,  16,  17,  18,  19,  20]
```

Note that the vector i in drop(v,i) refers to indices of elements in
v, not the values of the elements. If you want to remove elements, you
need to find the elements first. The function indexof(v,x) can be used
to find elements x in a sorted vector v.

```text
v=primes(50), i=indexof(v,10:20), drop(v,i)
[2,  3,  5,  7,  11,  13,  17,  19,  23,  29,  31,  37,  41,  43,  47]
[0,  5,  0,  6,  0,  0,  0,  7,  0,  8,  0]
[2,  3,  5,  7,  23,  29,  31,  37,  41,  43,  47]
```

As you see, it does not harm to include indices out of range (like 0),
double indices, or unsorted indices.

```text
drop(1:10,shuffle([0,0,5,5,7,12,12]))
[1,  2,  3,  4,  6,  8,  9,  10]
```

There are some special functions to set diagonals or to generate a
diagonal matrix.

We start with the identity matrix.

```text
A=id(5) // matriks identitas 5x5
            1             0             0             0             0 
            0             1             0             0             0 
            0             0             1             0             0 
            0             0             0             1             0 
            0             0             0             0             1 
```

Then we set the lower diagonal (-1) to 1:4.

```text
setdiag(A,-1,1:4) //mengganti diagonal di bawah diagonal utama
            1             0             0             0             0 
            1             1             0             0             0 
            0             2             1             0             0 
            0             0             3             1             0 
            0             0             0             4             1 
```

Note that we did not change the matrix A. We get a new matrix as
result of setdiag().

Here is a function, which returns a tri-diagonal matrix.

```text
function tridiag (n,a,b,c) := setdiag(setdiag(b*id(n),1,c),-1,a); ...
tridiag(5,1,2,3)
            2             3             0             0             0 
            1             2             3             0             0 
            0             1             2             3             0 
            0             0             1             2             3 
            0             0             0             1             2 
```

The diagonal of a matrix can also be extracted from the matrix. To
demonstrate this, we restructure the vector 1:9 to a 3x3 matrix.

```text
A=redim(1:9,3,3)
            1             2             3 
            4             5             6 
            7             8             9 
```

Now we can extract the diagonal.

```text
d=getdiag(A,0)
[1,  5,  9]
```

E.g. We can divide the matrix by its diagonal. The matrix language
takes care that the column vector d is applied to the matrix row by
row.

```text
fraction A/d'
        1         2         3 
      4/5         1       6/5 
      7/9       8/9         1 
```

## Vectorization

Almost all functions in Euler work for matrix and vector input too,
whenever this makes sense.

E.g., the sqrt() function computes the square root of all elements of
the vector or matrix.

```text
sqrt(1:3)
[1,  1.41421,  1.73205]
```

So you can easily create a table of values. This is one way to plot a
function (the alternative uses an expression).

```text
x=1:0.01:5; y=log(x)/x^2; // terlalu panjang untuk ditampikan
```

With this and the colon operator a:delta:b, vectors of values of functions
can be generated easily.

In the following example, we generate a vector of values t[i] with spacing
0.1 from -1 to 1. Then we generate a vector of values of the function

$$
s = t^3-t
$$

```text
t=-1:0.1:1; s=t^3-t
[0,  0.171,  0.288,  0.357,  0.384,  0.375,  0.336,  0.273,  0.192,
0.099,  0,  -0.099,  -0.192,  -0.273,  -0.336,  -0.375,  -0.384,
-0.357,  -0.288,  -0.171,  0]
```

EMT expands operators for scalars, vectors, and matrices in the obvious way.

E.g., a column vector times a row vector expands to matrix, if an an operator
is applied. In the following, v' is the transposed vector (a column vector).

```text
shortest (1:5)*(1:5)'
     1      2      3      4      5 
     2      4      6      8     10 
     3      6      9     12     15 
     4      8     12     16     20 
     5     10     15     20     25 
```

Note, that this is quite different from the matrix product. The matrix
product is denoted with a dot "." in EMT.

```text
(1:5).(1:5)'
55
```

By default, row vectors are printed in a compact format.

```text
[1,2,3,4]
[1,  2,  3,  4]
```

For matrices the special operator . denotes matrix multiplication, and A'
denotes transposing. A 1x1 matrix can be used just like a real number.

```text
v:=[1,2]; v.v', %^2
5
25
```

To transpose a matrix we use the apostrophe.

```text
v=1:4; v'
            1 
            2 
            3 
            4 
```

So we can compute matrix A times vector b.

```text
A=[1,2,3,4;5,6,7,8]; A.v'
           30 
           70 
```

Note that v is still a row vector. So v'.v is different from v.v'.

```text
v'.v
            1             2             3             4 
            2             4             6             8 
            3             6             9            12 
            4             8            12            16 
```

v.v' computes the norm of v squared for row vectors v. The result is a
1x1 vector, which works just like a real number.

```text
v.v'
30
```

There is also the function norm (along with many other function of
Linear Algebra).

```text
norm(v)^2
30
```

Operators and functions obey the matrix language of Euler.

Here is a summary of the rules.

- A function applied to a vector or matrix is applied to each element.

- An operator operating on two matrices of same size is applied pairwise to
the elements of the matrices.

- If the two matrices have different dimensions, both are expanded in a
sensible way, so that they have the same size.

E.g., a scalar value times a vector multiplies the value with each element of
the vector. Or a matrix times a vector (with *, not .) expands the vector to
the size of the matrix by duplicating it.

The following is a simple case with the operator ^.

```text
[1,2,3]^2
[1,  4,  9]
```

Here is a more complicated case. A row vector times a column vector expands
both by duplicating.

```text
v:=[1,2,3]; v*v'
            1             2             3 
            2             4             6 
            3             6             9 
```

Note that the scalar product uses the matrix product, not the *!

```text
v.v'
14
```

There are numerous functions for matrices. We give a short list. You should to consult
the documentation for more information on these commands.

sum,prod computes the sum and products of the rows
cumsum,cumprod does the same cumulatively
computes the extremal values of each row
extrema returns a vector with the extremal information
diag(A,i) returns the i-th diagonal
setdiag(A,i,v) sets the i-th diagonal
id(n) the identity matrix
det(A) the determinant
charpoly(A) the characteristic polynomial
eigenvalues(A) the eigenvalues

```text
v*v, sum(v*v), cumsum(v*v)
[1,  4,  9]
14
[1,  5,  14]
```

The : operator generates an equally spaces row vector, optionally with a step
size.

```text
1:4, 1:2:10
[1,  2,  3,  4]
[1,  3,  5,  7,  9]
```

To concatenate matrices and vectors there are the operators "|" and "_".

```text
[1,2,3]|[4,5], [1,2,3]_1
[1,  2,  3,  4,  5]
            1             2             3 
            1             1             1 
```

The elements of a matrix are referred with "A[i,j]".

```text
A:=[1,2,3;4,5,6;7,8,9]; A[2,3]
6
```

For row or column vectors, v[i] is the i-th element of the vector. For
matrices, this returns the complete i-th row of the matrix.

```text
v:=[2,4,6,8]; v[3], A[3]
6
[7,  8,  9]
```

The indices can also be row vectors of indices. : denotes all indices.

```text
v[1:2], A[:,2]
[2,  4]
            2 
            5 
            8 
```

A short form for : is omitting the index completely.

```text
A[,2:3]
            2             3 
            5             6 
            8             9 
```

For purposes of vectorization, the elements of a matrix can be accessed as if
they were vectors.

```text
A{4}
4
```

A matrix can also be flattened, using the redim() function. This is
implemented in the function flatten().

```text
redim(A,1,prod(size(A))), flatten(A)
[1,  2,  3,  4,  5,  6,  7,  8,  9]
[1,  2,  3,  4,  5,  6,  7,  8,  9]
```

To use matrices for tables, let us reset to the default format, and
compute a table of sine and cosine values. Note that angles are in
radians by default.

```text
defformat; w=0°:45°:360°; w=w'; deg(w)
            0 
           45 
           90 
          135 
          180 
          225 
          270 
          315 
          360 
```

Now we append columns to a matrix.

```text
M = deg(w)|w|cos(w)|sin(w)
            0             0             1             0 
           45      0.785398      0.707107      0.707107 
           90        1.5708             0             1 
          135       2.35619     -0.707107      0.707107 
          180       3.14159            -1             0 
          225       3.92699     -0.707107     -0.707107 
          270       4.71239             0            -1 
          315       5.49779      0.707107     -0.707107 
          360       6.28319             1             0 
```

Using the matrix language, we can generate several tables of several
functions at once.

In the following example, we compute t[j]^i for i from 1 to n. We get a matrix,
where each row is a table of t^i for one i. I.e., the matrix has the
elements

$$
a_{i,j} = t_j^i, \quad 1 \le j \le 101, \quad 1 \le i \le n
$$

A function which does not work for vector input should be "vectorized". This
can be achieved by the "map" keyword in the function definition. Then the
function will be evaluated for each element of a vector parameter.

The numerical integration integrate() works only for scalar interval bounds.
So we need to vectorize it.

```text
function map f(x) := integrate("x^x",1,x)
```

The "map" keyword vectorizes the function. The function will now work
for vectors of numbers.

```text
f([1:5])
[0,  2.05045,  13.7251,  113.336,  1241.03]
```

## Sub-Matrices and Matrix-Elements

To access a matrix element, use the bracket notation.

```text
A=[1,2,3;4,5,6;7,8,9], A[2,2]
            1             2             3 
            4             5             6 
            7             8             9 
5
```

We can access a complete line of a matrix.

```text
A[2]
[4,  5,  6]
```

In case of row or column vectors, this returns an element of the
vector.

```text
v=1:3; v[2]
2
```

To make sure, you get the first row for a 1xn and a mxn matrix,
specify all columns using an empty second index.

```text
A[2,]
[4,  5,  6]
```

If the index is a vector of indices, Euler will return the
corresponding rows of the matrix.

Here we want the first and second row of A.

```text
A[[1,2]]
            1             2             3 
            4             5             6 
```

We can even reorder A using vectors of indices. To be precise, we do
not change A here, but compute a reordered version of A.

```text
A[[3,2,1]]
            7             8             9 
            4             5             6 
            1             2             3 
```

The index trick works with columns too.

This example selects all rows of A and the second and third column.

```text
A[1:3,2:3]
            2             3 
            5             6 
            8             9 
```

For abbreviation ":" denotes all row or column indices.

```text
A[:,3]
            3 
            6 
            9 
```

Alternatively, leave the first index empty.

```text
A[,2:3]
            2             3 
            5             6 
            8             9 
```

We can also get the last line of A.

```text
A[-1]
[7,  8,  9]
```

Now let us change elements of A by assigning a submatrix of A to some
value. This does in fact change the stored matrix A.

```text
A[1,1]=4
            4             2             3 
            4             5             6 
            7             8             9 
```

We can also assign a value to a row of A.

```text
A[1]=[-1,-1,-1]
           -1            -1            -1 
            4             5             6 
            7             8             9 
```

We can even assign to a sub-matrix if it has the proper size.

```text
A[1:2,1:2]=[5,6;7,8]
            5             6            -1 
            7             8             6 
            7             8             9 
```

Moreover, some shortcuts are allowed.

```text
A[1:2,1:2]=0
            0             0            -1 
            0             0             6 
            7             8             9 
```

A warning: Indices out of bounds return empty matrices, or an error
message, depending on a system setting. The default is an error
message. Remember, however, that negative indices may be used to
access the elements of a matrix counting from the end.

```text
A[4]
Row index 4 out of bounds!
Error in:
A[4] ...
    ^
```

## Sorting and Shuffling

The function sort() sorts a row vector.

```text
sort([5,6,4,8,1,9])
[1,  4,  5,  6,  8,  9]
```

It is often necessary to know the indices of the sorted vector in the
original vector. This can be used to reorder another vector in the
same way.

Let us shuffle a vector.

```text
v=shuffle(1:10)
[4,  5,  10,  6,  8,  9,  1,  7,  2,  3]
```

The indices contain the proper order of v.

```text
{vs,ind}=sort(v); v[ind]
[1,  2,  3,  4,  5,  6,  7,  8,  9,  10]
```

This works for string vectors too.

```text
s=["a","d","e","a","aa","e"]
a
d
e
a
aa
e
{ss,ind}=sort(s); ss
a
a
aa
d
e
e
```

As you see, the position of double entries is somewhat random.

```text
ind
[4,  1,  5,  2,  6,  3]
```

The function unique returns a sorted list of unique elements of a
vector.

```text
intrandom(1,10,10), unique(%)
[4,  4,  9,  2,  6,  5,  10,  6,  5,  1]
[1,  2,  4,  5,  6,  9,  10]
```

This works for string vectors too.

```text
unique(s)
a
aa
d
e
```

## Linear Algebra

EMT has lots of functions to solve linear systems, sparse systems, or
regression problems.

For linear systems Ax=b, you can use the Gauss algorithm, the inverse matrix
or a linear fit. The operator A\b uses a version of the Gauss algorithm.

```text
A=[1,2;3,4]; b=[5;6]; A\b
           -4 
          4.5 
```

For another example, we generate a 200x200 matrix and the sum of its rows.
Then we solve Ax=b using the inverse matrix. We measure the error as the
maximal deviation of all elements from 1, which of course is the correct
solution.

```text
A=normal(200,200); b=sum(A); longest totalmax(abs(inv(A).b-1))
  8.790745908981989e-13 
```

If the system does not have a solution, a linear fit minimizes the norm of
the error Ax-b.

```text
A=[1,2,3;4,5,6;7,8,9]
            1             2             3 
            4             5             6 
            7             8             9 
```

The determinant of this matrix is 0.

```text
det(A)
0
```

## Symbolic Matrices

Maxima has symbolic matrices. Of course, Maxima can be used for such simple linear algebra problems.
We can define the matrix for Euler and Maxima with &:=, and then use
it in symbolic expressions.
The usual [...] form to define matrices can be used in Euler to define symbolic
matrices.

```text
A &= [a,1,1;1,a,1;1,1,a]; $A
$&det(A), $&factor(%)
$&invert(A) with a=0
A &= [1,a;b,2]; $A
```

Like all symbolic variables, these matrices can be used in other
symbolic expressions.

```text
$&det(A-x*ident(2)), $&solve(%,x)
```

The eigenvalues can also be computed automatically. The result is a
vector with two vectors of eigenvalues and multiplicities.

```text
$&eigenvalues([a,1;1,a])
```

To extract a specific eigenvector needs careful indexing.

```text
$&eigenvectors([a,1;1,a]), &%[2][1][1]
                               [1, - 1]
```

Symbolic matrices can be evaluated in Euler numerically just like
other symbolic expressions.

```text
A(a=4,b=5)
            1             4 
            5             2 
```

In symbolic expressions, use with.

```text
$&A with [a=4,b=5]
```

Access to rows of symbolic matrices work just like with numerical
matrices.

```text
$&A[1]
```

A symbolic expression can contain an assignment. And that changes the
matrix A.

```text
&A[1,1]:=t+1; $&A
```

There are symbolic functions in Maxima to create vectors and matrices.
For this, refer to the documentation of Maxima or to the tutorial
about Maxima in EMT.

```text
v &= makelist(1/(i+j),i,1,3); $v
```

```text
B &:= [1,2;3,4]; $B, $&invert(B)
```

The result can be evaluated numerically in Euler. For more information
about Maxima, see the introduction to Maxima.

```text
$&invert(B)()
           -2             1 
          1.5          -0.5 
```

Euler has also a powerful function xinv(), which makes a bigger effort
and gets more exact results.

Note, that with &:= the matrix B has been defined as symbolic in
symbolic expressions and as numerical in numerical expressions. So we
can use it here.

```text
longest B.xinv(B)
                      1                       0 
                      0                       1 
```

E.g. the eigenvalues of A can be computed numerically.

```text
A=[1,2,3;4,5,6;7,8,9]; real(eigenvalues(A))
[16.1168,  -1.11684,  0]
```

Or symbolically. See the tutorial about Maxima for details on this.

```text
$&eigenvalues(@A)
```

## Numerical Values in symbolic Expressions

A symbolic expression is just a string containing an expression. If we
want to define a value both for symbolic expressions and for numerical
expressions, we must use "&:=".

```text
A &:= [1,pi;4,5]
            1       3.14159 
            4             5 
```

There is still a difference between the numerical and the symbolic
form. When transferring the matrix to the symbolic form, fractional
approximations for reals will be used.

```text
$&A
```

To avoid this, there is the function "mxmset(variable)".

```text
mxmset(A); $&A
```

Maxima can also compute with floating point numbers, and even with big
floating numbers with 32 digits. The evaluation is much slower,
however.

```text
$&bfloat(sqrt(2)), $&float(sqrt(2))
```

The precision of the big floating point numbers can be changed.

```text
&fpprec:=100; &bfloat(pi)
        3.14159265358979323846264338327950288419716939937510582097494\
4592307816406286208998628034825342117068b0
```

A numerical variable can be used in any symbolic expressions using
"@var".

Note that this is only necessary, if the variable has been defined
with ":=" or "=" as a numerical variable.

```text
B:=[1,pi;3,4]; $&det(@B)
```

## Demo - Interest Rates

Below, we use Euler Math Toolbox (EMT) for the calculation of interest rates.
We do that numerically and symbolically to show you how Euler can be used to
solve real life problems.

Assume you have a seed capital of 5000 (say in dollars).

```text
K=5000
5000
```

Now we assume an interest rate of 3% per year. Let us add one simple rate and
compute the result.

```text
K*1.03
5150
```

Euler would understand the following syntax too.

```text
K+K*3%
5150
```

But it is easier to use the factor

```text
q=1+3%, K*q
1.03
5150
```

For 10 years, we can simply multiply the factors and get the final value with
compound interest rates.

```text
K*q^10
6719.58189672
```

For our purposes, we can set the format to 2 digits after the decimal dot.

```text
format(12,2); K*q^10
    6719.58 
```

Let us print that rounded to 2 digits in a complete sentence.

```text
"Starting from " + K + "$ you get " + round(K*q^10,2) + "$."
Starting from 5000$ you get 6719.58$.
```

What if we want to know the intermediate results from year 1 to year 9? For
this, Euler's matrix language is a big help. You do not have to write a loop,
but simply enter

```text
K*q^(0:10)
Real 1 x 11 matrix
    5000.00     5150.00     5304.50     5463.64     ...
```

How does this miracle work? First the expression 0:10 returns a vector of
integers.

```text
short 0:10
[0,  1,  2,  3,  4,  5,  6,  7,  8,  9,  10]
```

Then all operators and functions in Euler can be applied to vectors element
for element. So

```text
short q^(0:10)
[1,  1.03,  1.0609,  1.0927,  1.1255,  1.1593,  1.1941,  1.2299,
1.2668,  1.3048,  1.3439]
```

is a vector of factors q^0 to q^10. This is multiplied by K, and we get the
vector of values.

```text
VK=K*q^(0:10);
```

Of course, the realistic way to compute these interest rates would be to
round to the nearest cent after each year. Let us add a function for this.

```text
function oneyear (K) := round(K*q,2)
```

Let us compare the two results, with and without rounding.

```text
longest oneyear(1234.57), longest 1234.57*q
                1271.61 
              1271.6071 
```

Now there is no simple formula for the n-th year, and we must loop over the
years. Euler provides many solutions for this.

The easiest way is the function iterate, which iterates a given function a
number of times.

```text
VKr=iterate("oneyear",5000,10)
Real 1 x 11 matrix
    5000.00     5150.00     5304.50     5463.64     ...
```

We can print that in a friendly way, using our format with fixed decimal
places.

```text
VKr'
    5000.00 
    5150.00 
    5304.50 
    5463.64 
    5627.55 
    5796.38 
    5970.27 
    6149.38 
    6333.86 
    6523.88 
    6719.60 
```

To get a specific element of the vector, we use indices in square brackets.

```text
VKr[2], VKr[1:3]
    5150.00 
    5000.00     5150.00     5304.50 
```

Surprisingly, we can also use a vector of indices. Remember that 1:3 produced
the vector [1,2,3].

Let us compare the last element of the rounded values with the full values.

```text
VKr[-1], VK[-1]
    6719.60 
    6719.58 
```

The difference is very small.

## Solving Equations

Now we take a more advanced function, which adds a certain rate of money each
year.

```text
function onepay (K) := K*q+R
```

We do not have to specify q or R for the definition of the function. Only if
we run the command, we have to define these values. We select R=200.

```text
R=200; iterate("onepay",5000,10)
Real 1 x 11 matrix
    5000.00     5350.00     5710.50     6081.82     ...
```

What if we remove the same amount each year?

```text
R=-200; iterate("onepay",5000,10)
Real 1 x 11 matrix
    5000.00     4950.00     4898.50     4845.45     ...
```

We see that the money decreases. Obviously, if we get only 150 of interest in
the first year, but remove 200, we lose money each year.

How can we determine the number of years the money will last? We would have
to write a loop for this. The easiest way is to iterate long enough.

```text
VKR=iterate("onepay",5000,50)
Real 1 x 51 matrix
    5000.00     4950.00     4898.50     4845.45     ...
```

Using the matrix language, we can determine the first negative value in the
following way.

```text
min(nonzeros(VKR<0))
      48.00 
```

The reason for this is that nonzeros(VKR<0) returns a vector of indices i,
where VKR[i]<0, and min computes the minimal index.

Since vectors always start with index 1, the answer is 47 years.

The function iterate() has one more trick. It can take an end condition as an
argument. Then it will return the value and the number of iterations.

```text
{x,n}=iterate("onepay",5000,till="x<0"); x, n,
     -19.83 
      47.00 
```

Let us try to answer a more ambiguous question. Assume we know that the value
is 0 after 50 years. What would be the interest rate?

This is a question, which can only be answered numerically. Below, we will
derive the necessary formulas. Then you will see that there is no easy
formula for the interest rate. But for now, we aim for a numerical solution.

The first step is to define a function which does the iteration n times. We
add all parameters to this function.

```text
function f(K,R,P,n) := iterate("x*(1+P/100)+R",K,n;P,R)[-1]
```

The iteration is just as above

$$
x_{n+1} = x_n \cdot \left(1+ \frac{P}{100}\right) + R
$$

But we do longer use the global value of R in our expression. Functions like
iterate() have a special trick in Euler. You can pass the values of variables
in the expression as semicolon parameters. In this case P and R.

Moreover, we are only interested in the last value. So we take the index
[-1].

Let us try a test.

```text
f(5000,-200,3,47)
     -19.83 
```

Now we can solve our problem.

```text
solve("f(5000,-200,x,50)",3)
       3.15 
```

The solve routine solves expression=0 for the variable x. The answer is 3.15%
per year. We take the start value of 3% for the algorithm. The solve()
function always needs a start value.

We can use the same function to solve the following question: How much can we
remove per year so that the seed capital is exhausted after 20 years assuming
an interest rate of 3% per year.

```text
solve("f(5000,x,3,20)",-200)
    -336.08 
```

Note that you cannot solve for the number of years, since our function
assumes n to be an integer value.

### Symbolic Solutions to the Interest Rate Problem

We can use the symbolic part of Euler to study the problem. First we define
our function onepay() symbolically.

```text
function op(K) &= K*q+R; $&op(K)
```

We can now iterate this.

```text
$&op(op(op(op(K)))), $&expand(%)
```

We see a pattern. After n periods we have

$$
K_n = q^n K + R (1+q+\ldots+q^{n-1}) = q^n K + \frac{q^n-1}{q-1} R
$$

The formula is the formula for the geometric sum, which is known to Maxima.

```text
&sum(q^k,k,0,n-1); $& % = ev(%,simpsum)
```

This is a bit tricky. The sum is evaluated with the flag "simpsum" to reduce
it to the quotient.

Let us make a function for this.

```text
function fs(K,R,P,n) &= (1+P/100)^n*K + ((1+P/100)^n-1)/(P/100)*R; $&fs(K,R,P,n)
```

The function does the same as our function f before. But it is more
effective.

```text
longest f(5000,-200,3,47), longest fs(5000,-200,3,47)
     -19.82504734650985 
     -19.82504734652684 
```

We can now use it to ask for the time n. When is our capital exhausted? Our
initial guess is 30 years.

```text
solve("fs(5000,-330,3,x)",30)
      20.51 
```

This answer says that it will be negative after 21 years.

We can also use the symbolic side of Euler to compute formulas for the
payments.

Assume we get a loan of K, and pay n payments of R (starting after the first
year) leaving a residual debt of Kn (at the time of the last payment). The
formula for this is clearly

```text
equ &= fs(K,R,P,n)=Kn; $&equ
```

Usually this formula is given in terms of

$$
i = \frac{P}{100}
$$

```text
equ &= (equ with P=100*i); $&equ
```

We can solve for the rate R symbolically.

```text
$&solve(equ,R)
```

As you can see from the formula, this function returns a floating point error
for i=0. Euler plots it nevertheless.

Of course, we have the following limit.

```text
$&limit(R(5000,0,x,10),x,0)
```

Clearly, without interest we have to pay back 10 rates of 500.

The equation can also be solved for n. It looks nicer, if we apply some
simplification to it.

```text
fn &= solve(equ,n) | ratsimp; $&fn

```

# Menggambar Grafik 2D dengan EMT

## Menggambar Grafik 2D dengan EMT

Notebook ini menjelaskan tentang cara menggambar berbagaikurva dan grafik 2D dengan
software EMT. EMT menyediakan fungsi plot2d() untuk menggambar berbagai kurva dan grafik
dua dimensi (2D).

### BasicÂ Plots

Bagian ini memperkenalkan fungsi dasar untuk membuat grafik. There are screen coordinates, which always
range from 0 to 1024 in each axis, no matter if the screen is square or not. Ant there
are plot coordinates, which can be set with setplot(). The mapping between the
coordinates depends on the current plot window. E.g., the default shrinkwindow() leaves
space for axis labels and a plot title.

Pada contoh ini, beberapa garis dengan posisi dan warna acak digambar. For details on these
functions, study the core functions of EMT.

```text
clg; // bersihkan layar
window(0,0,1024,1024); // gunakan seluruh jendela
setplot(0,1,0,1); // atur koordinat grafik
hold on; // mulai mode penimpaan
n=100; X=random(n,2); Y=random(n,2);  // bangkitkan titik acak
colors=rgb(random(n),random(n),random(n)); // bangkitkan warna acak
loop 1 to n; color(colors[#]); plot(X[#],Y[#]); end; // plot
hold off; // akhiri mode penimpaan
insimg; // sisipkan ke notebook
```

Keterangan hasil: keluaran berupa garis-garis dengan posisi dan warna acak. Gambar dapat berubah setiap kali dijalankan karena data dibangkitkan secara acak.

```text
reset;
```

It is necessary to hold the graphics, since the plot() command would clear the plot
window.

Untuk mengembalikan pengaturan grafik ke kondisi awal, gunakan reset().

Untuk menampilkan gambar hasil plot di layar notebook, perintah plot2d() dapat diakhiri
dengan titik dua (:). Cara lain adalah perintah plot2d() diakhiri dengan titik koma (;),
kemudian menggunakan perintah insimg() untuk menampilkan gambar hasil plot.

Pada contoh berikutnya, sebuah grafik kecil disisipkan ke dalam grafik utama. This is done by
defining a smaller plot window. Note that this window does not provide room for the axis
labels outside the plot window. Oleh karena itu, margin perlu ditambahkan jika diperlukan. Note that
we save and restore the full window, and hold the current plot while we plot the inset.

```text
plot2d("x^3-x");
xw=200; yw=100; ww=300; hw=300;
ow=window();
window(xw,yw,xw+ww,yw+hw);
hold on;
barclear(xw-50,yw-10,ww+60,ww+60);
plot2d("x^4-x",grid=6):
```

Keterangan hasil: grafik fungsi ditampilkan pada rentang yang ditentukan. Amati bentuk kurva, skala sumbu, titik potong, titik ekstrem, serta bagian domain yang tidak terdefinisi.

```text
hold off;
window(ow);
```

A plot with multiple figures is achieved in the same way. There is the utility figure()
function for this.

### PlotÂ Aspect

Secara bawaan, area grafik berbentuk persegi. You can change this with the function
aspect(). Setelah selesai, kembalikan pengaturan rasio menggunakan aspect() atau reset(). You can also change this default in
the menu with "Set Aspect" to a specific aspect ratio or to the current size of the
graphics window.

But you can change it also for one plot. For this, the current size of the plot area is
changed, and the window is set so that the labels have enough space.

```text
aspect(2); // rasio panjang dan lebar 2:1
plot2d(["sin(x)","cos(x)"],0,2pi):
```

Keterangan hasil: kurva trigonometri memperlihatkan pola periodik. Amati amplitudo, periode, titik potong, serta pergeseran fase sesuai ekspresi yang digunakan.

```text
aspect();
reset;
```

Perintah reset() mengembalikan pengaturan grafik, termasuk rasio panjang dan lebarnya, ke nilai bawaan.

## 2D Plots in Euler

EMT Math Toolbox menyediakan fasilitas grafik dua dimensi (2D), baik untuk data maupun fungsi. EMT uses the function
plot2d. Perintah ini dapat menggambarkan fungsi maupun data.

It is possible to plot in Maxima using Gnuplot or in Python using Math Plot Lib.

Euler can plot 2D plots of

- ekspresi
- functions, variables, or parameterized curves,
- vectors of x-y-values,
- clouds of points in the plane,
- implicit curves with levels or level regions.
- Complex function

Gaya grafik mencakup garis, titik, diagram batang, dan daerah yang diarsir.

## Plot Ekspresi atau Variabel

A single expression in "x" (e.g. "4*x^2") or the name of a function (e.g. "f") produces
a graph of the function.

Here is the most basic example, which uses the default range and sets a proper y-range
to fit the plot of the function.

Note: If you end a command line with a colon ":", the plot will be inserted into the
text window. Otherwise, press TAB to see the plot if the plot window is covered.

```text
plot2d("x^2"):
```

Keterangan hasil: grafik fungsi ditampilkan pada rentang yang ditentukan. Amati bentuk kurva, skala sumbu, titik potong, titik ekstrem, serta bagian domain yang tidak terdefinisi.

```text
aspect(1.5); plot2d("x^3-x"):
```

Keterangan hasil: grafik fungsi ditampilkan pada rentang yang ditentukan. Amati bentuk kurva, skala sumbu, titik potong, titik ekstrem, serta bagian domain yang tidak terdefinisi.

```text
a:=5.6; plot2d("exp(-a*x^2)/a"); insimg(30); // menampilkan gambar hasil plot setinggi 25 baris
```

Keterangan hasil: grafik fungsi ditampilkan pada rentang yang ditentukan. Amati bentuk kurva, skala sumbu, titik potong, titik ekstrem, serta bagian domain yang tidak terdefinisi.
Dari beberapa contoh sebelumnya Anda dapat melihat bahwa aslinya gambar plot
menggunakan sumbu X dengan rentang nilai dari -2 sampai dengan 2. Untuk mengubah
rentang nilai X dan Y, Anda dapat menambahkan nilai-nilai batas X (dan Y) di
belakang ekspresi yang digambar.

Rentang grafik dapat diatur menggunakan parameter berikut.

- a,b: x-range (default -2,2)
- c,d: y-range (default: scale with values)
- r: alternatively a radius around the plot center
- cx,cy: the coordinates of the plot center (default 0,0)

```text
plot2d("x^3-x",-1,2):
 %image% TugasApliKom5-6Sharon25030630073-001.png
```

Keterangan hasil: grafik fungsi ditampilkan pada rentang yang ditentukan. Amati bentuk kurva, skala sumbu, titik potong, titik ekstrem, serta bagian domain yang tidak terdefinisi.

```text
plot2d("sin(x)",-2*pi,2*pi): // plot sin(x) pada interval [-2pi, 2pi]
 %image% TugasApliKom5-6Sharon25030630073-002.png
```

Keterangan hasil: kurva trigonometri memperlihatkan pola periodik. Amati amplitudo, periode, titik potong, serta pergeseran fase sesuai ekspresi yang digunakan.

```text
plot2d("cos(x)","sin(3*x)",xmin=0,xmax=2pi):
 %image% TugasApliKom5-6Sharon25030630073-003.png
```

Keterangan hasil: kurva trigonometri memperlihatkan pola periodik. Amati amplitudo, periode, titik potong, serta pergeseran fase sesuai ekspresi yang digunakan.
An alternative to the colon is the command insimg(lines), which inserts the plot
occupying a specified number of text lines.

In the options, the plots can be set to appear

- in a separate resizable window,
- in the notebook window.

More styles can be achieved with specific plot commands.

In any case, press the tabulator key to see the plot, if it is hidden.

Untuk membagi jendela menjadi beberapa grafik, gunakan perintah figure(). In the example, we
plot x^1 to x^4 into 4 parts of the window. figure(0) resets the default window.

```text
reset;
figure(2,2); ...
for n=1 to 4; figure(n); plot2d("x^"+n); end; ...
figure(0):
 %image% TugasApliKom5-6Sharon25030630073-004.png
```

Keterangan hasil: grafik fungsi ditampilkan pada rentang yang ditentukan. Amati bentuk kurva, skala sumbu, titik potong, titik ekstrem, serta bagian domain yang tidak terdefinisi.
Perintah plot2d() menyediakan beberapa pilihan tampilan kisi melalui parameter grid=x. For an overview, we
show the various grid styles in one figure (see below for the figure() command). The
style grid=0 is not included. It shows no grid and no frame.

```text
figure(3,3); ...
for k=1:9; figure(k); plot2d("x^3-x",-2,1,grid=k); end; ...
figure(0):
 %image% TugasApliKom5-6Sharon25030630073-005.png
```

Keterangan hasil: grafik fungsi ditampilkan pada rentang yang ditentukan. Amati bentuk kurva, skala sumbu, titik potong, titik ekstrem, serta bagian domain yang tidak terdefinisi.
If the the arguments to plot2d() are an expression followed by four numbers, these
numbers are the x- and y-ranges for the plot.

Alternatively, a, b, c, d can be specified as assigned parameters as a=... etc.

In the following example, we change the grid style, add labels, and use vertical labels
for the y-axis.

```text
aspect(1.5); plot2d("sin(x)",0,2pi,-1.2,1.2,grid=3,xl="x",yl="sin(x)"):
 %image% TugasApliKom5-6Sharon25030630073-006.png
```

Keterangan hasil: kurva trigonometri memperlihatkan pola periodik. Amati amplitudo, periode, titik potong, serta pergeseran fase sesuai ekspresi yang digunakan.

```text
plot2d("sin(x)+cos(2*x)",0,4pi):
 %image% TugasApliKom5-6Sharon25030630073-007.png
```

Keterangan hasil: kurva trigonometri memperlihatkan pola periodik. Amati amplitudo, periode, titik potong, serta pergeseran fase sesuai ekspresi yang digunakan.
The images generated by inserting the plot into the text window are stored in the same
directory as the notebook, by default in a subdirectory named "images". They are also
used by the HTML export.

You can simply mark any image and copy it to the clipboard with Ctrl-C. Of course, you
can also export the current graphics with the functions in the File menu.

The function or the expression in plot2d is evaluated adaptively. For more speed, switch
off adaptive plots with <adaptive and specify the number of subintervals with n=... This
should be necessary in rare cases only.

```text
plot2d("sign(x)*exp(-x^2)",-1,1,<adaptive,n=10000):
 %image% TugasApliKom5-6Sharon25030630073-008.png
```

Keterangan hasil: grafik fungsi ditampilkan pada rentang yang ditentukan. Amati bentuk kurva, skala sumbu, titik potong, titik ekstrem, serta bagian domain yang tidak terdefinisi.

```text
plot2d("x^x",r=1.2,cx=1,cy=1):
 %image% TugasApliKom5-6Sharon25030630073-009.png
```

Keterangan hasil: grafik fungsi ditampilkan pada rentang yang ditentukan. Amati bentuk kurva, skala sumbu, titik potong, titik ekstrem, serta bagian domain yang tidak terdefinisi.
Note that x^x is not defined for x<=0. The plot2d function catches this error, and
starts plotting as soon as the function is defined. This works for all functions which
return NAN out of their range of definition.

```text
plot2d("log(x)",-0.1,2):
 %image% TugasApliKom5-6Sharon25030630073-010.png
```

Keterangan hasil: grafik fungsi ditampilkan pada rentang yang ditentukan. Amati bentuk kurva, skala sumbu, titik potong, titik ekstrem, serta bagian domain yang tidak terdefinisi.
The parameter square=true (or >square) selects the y-range automatically so that the
result is a square plot window. Note that by default, Euler uses a square space inside
the plot window.

```text
plot2d("x^3-x",>square):
 %image% TugasApliKom5-6Sharon25030630073-011.png
```

Keterangan hasil: grafik fungsi ditampilkan pada rentang yang ditentukan. Amati bentuk kurva, skala sumbu, titik potong, titik ekstrem, serta bagian domain yang tidak terdefinisi.

```text
plot2d(''integrate("sin(x)*exp(-x^2)",0,x)'',0,2): // plot integral
 %image% TugasApliKom5-6Sharon25030630073-012.png
```

Keterangan hasil: kurva trigonometri memperlihatkan pola periodik. Amati amplitudo, periode, titik potong, serta pergeseran fase sesuai ekspresi yang digunakan.
If you need more space for the y-labels, call shrinkwindow() with the smaller parameter,
or set a positive value for "smaller" in plot2d().

```text
plot2d("gamma(x)",1,10,yl="y-values",smaller=6,<vertical):
 %image% TugasApliKom5-6Sharon25030630073-013.png
```

Keterangan hasil: grafik fungsi ditampilkan pada rentang yang ditentukan. Amati bentuk kurva, skala sumbu, titik potong, titik ekstrem, serta bagian domain yang tidak terdefinisi.
Symbolic expressions can also be used, since they are stored as simple string
expressions.

```text
x=linspace(0,2pi,1000); plot2d(sin(5x),cos(7x)):
 %image% TugasApliKom5-6Sharon25030630073-014.png
```

Keterangan hasil: kurva trigonometri memperlihatkan pola periodik. Amati amplitudo, periode, titik potong, serta pergeseran fase sesuai ekspresi yang digunakan.

```text
a:=5.6; expr &= exp(-a*x^2)/a; // definisikan ekspresi
plot2d(expr,-2,2): // gambar pada interval -2 to 2
 %image% TugasApliKom5-6Sharon25030630073-015.png
```

Keterangan hasil: grafik fungsi ditampilkan pada rentang yang ditentukan. Amati bentuk kurva, skala sumbu, titik potong, titik ekstrem, serta bagian domain yang tidak terdefinisi.

```text
plot2d(expr,r=1,thickness=2): // plot in a square around (0,0)
 %image% TugasApliKom5-6Sharon25030630073-016.png
```

Keterangan hasil: grafik fungsi ditampilkan pada rentang yang ditentukan. Amati bentuk kurva, skala sumbu, titik potong, titik ekstrem, serta bagian domain yang tidak terdefinisi.

```text
plot2d(&diff(expr,x),>add,style="--",color=red): // tambahkan grafik lain
 %image% TugasApliKom5-6Sharon25030630073-017.png
```

Keterangan hasil: grafik fungsi ditampilkan pada rentang yang ditentukan. Amati bentuk kurva, skala sumbu, titik potong, titik ekstrem, serta bagian domain yang tidak terdefinisi.

```text
plot2d(&diff(expr,x,2),a=-2,b=2,c=-2,d=1): // plot in rectangle
 %image% TugasApliKom5-6Sharon25030630073-018.png
```

Keterangan hasil: grafik fungsi ditampilkan pada rentang yang ditentukan. Amati bentuk kurva, skala sumbu, titik potong, titik ekstrem, serta bagian domain yang tidak terdefinisi.

```text
plot2d(&diff(expr,x),a=-2,b=2,>square): // keep plot square
 %image% TugasApliKom5-6Sharon25030630073-019.png
```

Keterangan hasil: grafik fungsi ditampilkan pada rentang yang ditentukan. Amati bentuk kurva, skala sumbu, titik potong, titik ekstrem, serta bagian domain yang tidak terdefinisi.

```text
plot2d("x^2",0,1,steps=1,color=red,n=10):
 %image% TugasApliKom5-6Sharon25030630073-020.png
```

Keterangan hasil: grafik fungsi ditampilkan pada rentang yang ditentukan. Amati bentuk kurva, skala sumbu, titik potong, titik ekstrem, serta bagian domain yang tidak terdefinisi.

```text
plot2d("x^2",>add,steps=2,color=blue,n=10):
 %image% TugasApliKom5-6Sharon25030630073-021.png
```

Keterangan hasil: grafik fungsi ditampilkan pada rentang yang ditentukan. Amati bentuk kurva, skala sumbu, titik potong, titik ekstrem, serta bagian domain yang tidak terdefinisi.

## Functions in one Parameter

Perintah utama untuk menggambar grafik pada bidang koordinat adalah plot2d(). The function is
implemented in the Euler language in the file "plot.e", which is loaded at the start of
the program.

Berikut beberapa contoh penggunaan fungsi. As usual in EMT, functions that work for other
functions or expressions, you can pass additional parameters (besides x) which are not
global variables to the function with semicolon parameters or with a call collection.

```text
function f(x,a) := x^2/a+a*x^2-x; // definisikan fungsi
a=0.3; plot2d("f",0,1;a): // gambar dengan a=0.3
 %image% TugasApliKom5-6Sharon25030630073-022.png
```

Keterangan hasil: grafik fungsi ditampilkan pada rentang yang ditentukan. Amati bentuk kurva, skala sumbu, titik potong, titik ekstrem, serta bagian domain yang tidak terdefinisi.

```text
plot2d("f",0,1;0.4): // gambar dengan a=0.4
 %image% TugasApliKom5-6Sharon25030630073-023.png
```

Keterangan hasil: grafik fungsi ditampilkan pada rentang yang ditentukan. Amati bentuk kurva, skala sumbu, titik potong, titik ekstrem, serta bagian domain yang tidak terdefinisi.

```text
plot2d({{"f",0.2}},0,1): // gambar dengan a=0.2
 %image% TugasApliKom5-6Sharon25030630073-024.png
```

Keterangan hasil: grafik fungsi ditampilkan pada rentang yang ditentukan. Amati bentuk kurva, skala sumbu, titik potong, titik ekstrem, serta bagian domain yang tidak terdefinisi.

```text
plot2d({{"f(x,b)",b=0.1}},0,1): // gambar dengan 0.1
 %image% TugasApliKom5-6Sharon25030630073-025.png
```

Keterangan hasil: grafik fungsi ditampilkan pada rentang yang ditentukan. Amati bentuk kurva, skala sumbu, titik potong, titik ekstrem, serta bagian domain yang tidak terdefinisi.

```text
function f(x) := x^3-x; ...
plot2d("f",r=1):
 %image% TugasApliKom5-6Sharon25030630073-026.png
```

Keterangan hasil: grafik fungsi ditampilkan pada rentang yang ditentukan. Amati bentuk kurva, skala sumbu, titik potong, titik ekstrem, serta bagian domain yang tidak terdefinisi.
Jenis masukan fungsi yang dapat digunakan dirangkum sebagai berikut.

- expressions or symbolic expressions in x
- functions or symbolic functions by name as "f"
- symbolic functions just by the name f

Perintah plot2d() juga menerima fungsi simbolik. For symbolic functions, the name
alone works.

```text
function f(x) &= diff(x^x,x)
                            x
                           x  (log(x) + 1)
plot2d (f,0,2):
Function f needs at least one argument!
Use: f (x) 
Error in:
plot2d (f,0,2): ...
         ^
```

Keterangan hasil: grafik fungsi ditampilkan pada rentang yang ditentukan. Amati bentuk kurva, skala sumbu, titik potong, titik ekstrem, serta bagian domain yang tidak terdefinisi.
Of course, for expressions or symbolic expressions the name of the variable is enough to
plot them.

```text
expr &= sin(x)*exp(-x)
                              - x
                             E    sin(x)
plot2d(expr,0,3pi):
 %image% TugasApliKom5-6Sharon25030630073-027.png
```

Keterangan hasil: kurva trigonometri memperlihatkan pola periodik. Amati amplitudo, periode, titik potong, serta pergeseran fase sesuai ekspresi yang digunakan.

```text
function f(x) &= x^x;
plot2d(f,r=1,cx=1,cy=1,color=blue,thickness=2);
plot2d(&diff(f(x),x),>add,color=red,style="-.-"):
 %image% TugasApliKom5-6Sharon25030630073-028.png
```

Keterangan hasil: grafik fungsi ditampilkan pada rentang yang ditentukan. Amati bentuk kurva, skala sumbu, titik potong, titik ekstrem, serta bagian domain yang tidak terdefinisi.

Terdapat beberapa pilihan untuk mengatur gaya garis.

- style="...". Select from "-", "--", "-.", ".", ".-.", "-.-".
- color: See below for colors.
- thickness: Default is 1.

Colors can be selected as one of the default colors, or as an RGB
color.

- 0..15: the default color indices.
- color constants: white, black, red, green, blue, cyan, olive,
lightgray, gray, darkgray, orange, lightgreen, turquoise, lightblue,
lightorange, yellow
- rgb(red,green,blue): parameters are reals in [0,1].

```text
plot2d("exp(-x^2)",r=2,color=red,thickness=3,style="--"):
 %image% TugasApliKom5-6Sharon25030630073-029.png
```

Keterangan hasil: grafik fungsi ditampilkan pada rentang yang ditentukan. Amati bentuk kurva, skala sumbu, titik potong, titik ekstrem, serta bagian domain yang tidak terdefinisi.
Here is a view of the predefined colors of EMT.

```text
aspect(2); columnsplot(ones(1,16),lab=0:15,grid=0,color=0:15):
 %image% TugasApliKom5-6Sharon25030630073-030.png
```

Keterangan hasil: grafik fungsi ditampilkan pada rentang yang ditentukan. Amati bentuk kurva, skala sumbu, titik potong, titik ekstrem, serta bagian domain yang tidak terdefinisi.
But you can use any color.

```text
columnsplot(ones(1,16),grid=0,color=rgb(0,0,linspace(0,1,15))):
 %image% TugasApliKom5-6Sharon25030630073-031.png
```

Keterangan hasil: grafik fungsi ditampilkan pada rentang yang ditentukan. Amati bentuk kurva, skala sumbu, titik potong, titik ekstrem, serta bagian domain yang tidak terdefinisi.

## Menggambar Beberapa Kurva pada bidang koordinat yang sama

The plot more than one function (multiple functions) into one window can be done with
different ways. One of the methos is using >add for several calls to plot2d in all, but
the first call. We have used this feature already in the examples above.

```text
aspect(); plot2d("cos(x)",r=2,grid=6); plot2d("x",style=".",>add):
 %image% TugasApliKom5-6Sharon25030630073-032.png
```

Keterangan hasil: kurva trigonometri memperlihatkan pola periodik. Amati amplitudo, periode, titik potong, serta pergeseran fase sesuai ekspresi yang digunakan.

```text
aspect(1.5); plot2d("sin(x)",0,2pi); plot2d("cos(x)",color=blue,style="--",>add):
 %image% TugasApliKom5-6Sharon25030630073-033.png
```

Keterangan hasil: kurva trigonometri memperlihatkan pola periodik. Amati amplitudo, periode, titik potong, serta pergeseran fase sesuai ekspresi yang digunakan.
Salah satu kegunaan >add adalah untuk menambahkan titik pada kurva.

```text
plot2d("sin(x)",0,pi); plot2d(2,sin(2),>points,>add):
 %image% TugasApliKom5-6Sharon25030630073-034.png
```

Keterangan hasil: kurva trigonometri memperlihatkan pola periodik. Amati amplitudo, periode, titik potong, serta pergeseran fase sesuai ekspresi yang digunakan.
We add the intersection point with a label (at position "cl" for center left), and
insert the result into the notebook. We also add a title to the plot.

```text
plot2d(["cos(x)","x"],r=1.1,cx=0.5,cy=0.5, ...
color=[black,blue],style=["-","."], ...
grid=1);
x0=solve("cos(x)-x",1);  ...
plot2d(x0,x0,>points,>add,title="Intersection Demo");  ...
label("cos(x) = x",x0,x0,pos="cl",offset=20):
 %image% TugasApliKom5-6Sharon25030630073-035.png
```

Keterangan hasil: kurva trigonometri memperlihatkan pola periodik. Amati amplitudo, periode, titik potong, serta pergeseran fase sesuai ekspresi yang digunakan.
In the following demo, we plot the sinc(x)=sin(x)/x function and its 8-th and 16-th
Taylor expansion. We compute this expansion using Maxima via symbolic expressions.
This plot is done in the following multi-line command with three calls to plot2d().
The second and the third have the >add flag set, which makes the plots use the
previous ranges.

We add a label box explaining the functions.

```text
$taylor(sin(x)/x,x,0,4)
```

Keterangan hasil: kurva trigonometri memperlihatkan pola periodik. Amati amplitudo, periode, titik potong, serta pergeseran fase sesuai ekspresi yang digunakan.

```text
plot2d("sinc(x)",0,4pi,color=green,thickness=2); ...
plot2d(&taylor(sin(x)/x,x,0,8),>add,color=blue,style="--"); ...
plot2d(&taylor(sin(x)/x,x,0,16),>add,color=red,style="-.-"); ...
labelbox(["sinc","T8","T16"],styles=["-","--","-.-"], ...
colors=[black,blue,red]):
 %image% TugasApliKom5-6Sharon25030630073-036.png
```

Keterangan hasil: kurva trigonometri memperlihatkan pola periodik. Amati amplitudo, periode, titik potong, serta pergeseran fase sesuai ekspresi yang digunakan.
In the following example, we generate the Bernstein-Polynomials.

$$
B_i(x) = \binom{n}{i} x^i (1-x)^{n-i}
$$

Keterangan hasil: grafik fungsi ditampilkan pada rentang yang ditentukan. Amati bentuk kurva, skala sumbu, titik potong, titik ekstrem, serta bagian domain yang tidak terdefinisi.

```text
plot2d("(1-x)^10",0,1); // plot first function
for i=1 to 10; plot2d("bin(10,i)*x^i*(1-x)^(10-i)",>add); end;
insimg;
 %image% TugasApliKom5-6Sharon25030630073-037.png
```

Keterangan hasil: grafik fungsi ditampilkan pada rentang yang ditentukan. Amati bentuk kurva, skala sumbu, titik potong, titik ekstrem, serta bagian domain yang tidak terdefinisi.
The second method is using a pair of a matrix of x-values and a matrix of
y-values of the same size.

We generate a matrix of values with one Bernstein-Polynomial in each row. For
this, we simply use a column vector of i. Have a look into the introduction
about the matrix language to learn more details.

```text
x=linspace(0,1,500);
n=10; k=(0:n)'; // n is row vector, k is column vector
y=bin(n,k)*x^k*(1-x)^(n-k); // y is a matrix then
plot2d(x,y):
 %image% TugasApliKom5-6Sharon25030630073-038.png
```

Keterangan hasil: grafik fungsi ditampilkan pada rentang yang ditentukan. Amati bentuk kurva, skala sumbu, titik potong, titik ekstrem, serta bagian domain yang tidak terdefinisi.
Note that the color parameter can be a vector. Then each color is used for each row of
the matrix.

```text
x=linspace(0,1,200); y=x^(1:10)'; plot2d(x,y,color=1:10):
 %image% TugasApliKom5-6Sharon25030630073-039.png
```

Keterangan hasil: grafik fungsi ditampilkan pada rentang yang ditentukan. Amati bentuk kurva, skala sumbu, titik potong, titik ekstrem, serta bagian domain yang tidak terdefinisi.
Another method is using a vector of expressions (strings). You can then use a
color array, an array of styles, and an array of thicknesses of the same length.

```text
plot2d(["sin(x)","cos(x)"],0,2pi,color=4:5): 
 %image% TugasApliKom5-6Sharon25030630073-040.png
```

Keterangan hasil: kurva trigonometri memperlihatkan pola periodik. Amati amplitudo, periode, titik potong, serta pergeseran fase sesuai ekspresi yang digunakan.

```text
plot2d(["sin(x)","cos(x)"],0,2pi): // plot vector of expressions
 %image% TugasApliKom5-6Sharon25030630073-041.png
```

Keterangan hasil: kurva trigonometri memperlihatkan pola periodik. Amati amplitudo, periode, titik potong, serta pergeseran fase sesuai ekspresi yang digunakan.
We can get such a vector from Maxima using makelist() and mxm2str().

```text
v &= makelist(binomial(10,i)*x^i*(1-x)^(10-i),i,0,10) // make list
               10            9              8  2             7  3
       [(1 - x)  , 10 (1 - x)  x, 45 (1 - x)  x , 120 (1 - x)  x , 
           6  4             5  5             4  6             3  7
210 (1 - x)  x , 252 (1 - x)  x , 210 (1 - x)  x , 120 (1 - x)  x , 
          2  8              9   10
45 (1 - x)  x , 10 (1 - x) x , x  ]
mxm2str(v) // get a vector of strings from the symbolic vector
(1-x)^10
10*(1-x)^9*x
45*(1-x)^8*x^2
120*(1-x)^7*x^3
210*(1-x)^6*x^4
252*(1-x)^5*x^5
210*(1-x)^4*x^6
120*(1-x)^3*x^7
45*(1-x)^2*x^8
10*(1-x)*x^9
x^10
plot2d(mxm2str(v),0,1): // plot functions
Variable or function v not found.
Error in:
plot2d(mxm2str(v),0,1): // plot functions ...
                ^
```

Keterangan hasil: grafik fungsi ditampilkan pada rentang yang ditentukan. Amati bentuk kurva, skala sumbu, titik potong, titik ekstrem, serta bagian domain yang tidak terdefinisi.
Another alternative is to use the matrix language of Euler.

If an expression produces a matrix of functions, with one function in each row, all
these functions will be plotted into one plot.

For this, use a parameter vector in form of a column vector. If a color array is added
it will be used for each row of the plot.

```text
n=(1:10)'; plot2d("x^n",0,1,color=1:10):
 %image% TugasApliKom5-6Sharon25030630073-042.png
```

Keterangan hasil: grafik fungsi ditampilkan pada rentang yang ditentukan. Amati bentuk kurva, skala sumbu, titik potong, titik ekstrem, serta bagian domain yang tidak terdefinisi.
Expressions and one-line functions can see global variables.

If you cannot use a global variable, you need to use a function with an extra parameter,
and pass this parameter as a semicolon parameter.

Take care, to put all assigned parameters to the end of the plot2d command. In the
example we pass a=5 to the function f, which we plot from -10 to 10.

```text
function f(x,a) := 1/a*exp(-x^2/a); ...
plot2d("f",-10,10;5,thickness=2,title="a=5"):
 %image% TugasApliKom5-6Sharon25030630073-043.png
```

Keterangan hasil: grafik fungsi ditampilkan pada rentang yang ditentukan. Amati bentuk kurva, skala sumbu, titik potong, titik ekstrem, serta bagian domain yang tidak terdefinisi.
Alternatively, use a collection with the function name and all extra parameters. These
special lists are called call collections, and that is the preferred way to pass
arguments to a function which is itself passed as an argument to another function.

In the following example, we use a loop to plot several functions (see the tutorial
about programming for loops).

```text
plot2d({{"f",1}},-10,10); ...
for a=2:10; plot2d({{"f",a}},>add); end:
 %image% TugasApliKom5-6Sharon25030630073-044.png
```

Keterangan hasil: grafik fungsi ditampilkan pada rentang yang ditentukan. Amati bentuk kurva, skala sumbu, titik potong, titik ekstrem, serta bagian domain yang tidak terdefinisi.
We could achieve the same result in the following way using the matrix language of EMT.
Each row of the matrix f(x,a) is one function. Moreover, we can set colors for each row
of the matrix. Double click on the function getspectral() for an explanation.

```text
x=-10:0.01:10; a=(1:10)'; plot2d(x,f(x,a),color=getspectral(a/10)):
 %image% TugasApliKom5-6Sharon25030630073-045.png
```

Keterangan hasil: grafik fungsi ditampilkan pada rentang yang ditentukan. Amati bentuk kurva, skala sumbu, titik potong, titik ekstrem, serta bagian domain yang tidak terdefinisi.

### Text Labels

Simple decorations can be

- a title with title="..."
- x- and y-labels with xl="...", yl="..."
- another text label with label("...",x,y)

The label command will plot into the current plot at the plot oordinates (x,y). It can
take a positional argument.

```text
plot2d("x^3-x",-1,2,title="y=x^3-x",yl="y",xl="x"):
 %image% TugasApliKom5-6Sharon25030630073-046.png
```

Keterangan hasil: grafik fungsi ditampilkan pada rentang yang ditentukan. Amati bentuk kurva, skala sumbu, titik potong, titik ekstrem, serta bagian domain yang tidak terdefinisi.

```text
expr := "log(x)/x"; ...
plot2d(expr,0.5,5,title="y="+expr,xl="x",yl="y"); ...
label("(1,0)",1,0); label("Max",E,expr(E),pos="lc"):
 %image% TugasApliKom5-6Sharon25030630073-047.png
```

Keterangan hasil: grafik fungsi ditampilkan pada rentang yang ditentukan. Amati bentuk kurva, skala sumbu, titik potong, titik ekstrem, serta bagian domain yang tidak terdefinisi.
There is also the function labelbox(), which can show the functions and a text. It takes
vectors of strings and colors, one item for each function.

```text
function f(x) &= x^2*exp(-x^2);  ...
plot2d(&f(x),a=-3,b=3,c=-1,d=1);  ...
plot2d(&diff(f(x),x),>add,color=blue,style="--"); ...
labelbox(["function","derivative"],styles=["-","--"], ...
colors=[black,blue],w=0.4):
 %image% TugasApliKom5-6Sharon25030630073-048.png
```

Keterangan hasil: grafik fungsi ditampilkan pada rentang yang ditentukan. Amati bentuk kurva, skala sumbu, titik potong, titik ekstrem, serta bagian domain yang tidak terdefinisi.
The box is anchored at the top right by default, but >left anchors it at the top left.
You can move it to any place you like. The anchor position is the top right corner of
the box, and the numbers are fractions of the size of the graphics window. The width is
automatic.

For point plots, the label box works too. Add a parameter >points, or a vector of flags,
one for each label.

In the following example, there is only one function. So we can use strings instead of
vectors of strings. We set the text color to black for this example.

```text
n=10; plot2d(0:n,bin(n,0:n),>addpoints); ...
labelbox("Binomials",styles="[]",>points,x=0.1,y=0.1, ...
tcolor=black,>left):
 %image% TugasApliKom5-6Sharon25030630073-049.png
```

Keterangan hasil: data ditampilkan sebagai titik atau garis. Jika garis pendekatan ikut ditambahkan, garis tersebut memperlihatkan kecenderungan hubungan antara data x dan data y.
This style of plot is also available in statplot(). Like in plot2d() colors can be set
for each row of the plot. There are more special plots for statistical purposes (see the
tutorial about statistics).

```text
statplot(1:10,random(2,10),color=[red,blue]):
 %image% TugasApliKom5-6Sharon25030630073-050.png
```

Keterangan hasil: keluaran berupa garis-garis dengan posisi dan warna acak. Gambar dapat berubah setiap kali dijalankan karena data dibangkitkan secara acak.
A similar feature is the function textbox().

The width is by default the maximal widths of the text lines. But it can be set by the
user too.

```text
function f(x) &= exp(-x)*sin(2*pi*x); ...
plot2d("f(x)",0,2pi); ...
textbox(latex("\text{Example of a damped oscillation}\ f(x)=e^{-x}sin(2\pi x)"),w=0.85):
```

Keterangan hasil: kurva trigonometri memperlihatkan pola periodik. Amati amplitudo, periode, titik potong, serta pergeseran fase sesuai ekspresi yang digunakan.
Text labels, titles, label boxes and other text can contain Unicode strings (see the
syntax of EMT for more about Unicode strings).

```text
plot2d("x^3-x",title=u"x &rarr; x&sup3; - x"):
 %image% TugasApliKom5-6Sharon25030630073-051.png
```

Keterangan hasil: grafik fungsi ditampilkan pada rentang yang ditentukan. Amati bentuk kurva, skala sumbu, titik potong, titik ekstrem, serta bagian domain yang tidak terdefinisi.
The labels on the x- and y-axis can be vertical, as well as the axis.

```text
plot2d("sinc(x)",0,2pi,xl="x",yl=u"x &rarr; sinc(x)",>vertical):
 %image% TugasApliKom5-6Sharon25030630073-052.png
```

Keterangan hasil: grafik fungsi ditampilkan pada rentang yang ditentukan. Amati bentuk kurva, skala sumbu, titik potong, titik ekstrem, serta bagian domain yang tidak terdefinisi.

### LaTeX

You can also plot LaTeX formulas if you have installed the LaTeX system. I recommend
MiKTeX. The path to the binaries "latex" and "dvipng" should be in the system path, or
you have to setup LaTeX in the options menu.

Note, that parsing LaTeX is slow. If you want to use LaTeX in animated plots, you should
call latex() before the loop once and use the result (an image in a RGB matrix).

In the following plot, we use LaTeX for x- and y-labels, a label, a label box and the
title of the plot.

```text
plot2d("exp(-x)*sin(x)/x",a=0,b=2pi,c=0,d=1,grid=6,color=blue, ...
title=latex("\text{Function $\Phi$}"), ...
xl=latex("\phi"),yl=latex("\Phi(\phi)")); ...
textbox( ...
latex("\Phi(\phi) = e^{-\phi} \frac{\sin(\phi)}{\phi}"),x=0.8,y=0.5); ...
label(latex("\Phi",color=blue),1,0.4):
```

Keterangan hasil: kurva trigonometri memperlihatkan pola periodik. Amati amplitudo, periode, titik potong, serta pergeseran fase sesuai ekspresi yang digunakan.
Often, we wish a non-conformal spacing and text labels on the x-axis. We can use xaxis()
and yaxis() as we will show later.

The easiest way is to do a blank plot with a frame using grid=4, and then to add the
grids with ygrid() and xgrid(). In the following example, we use three LaTeX strings for
the labels on the x-axis with xtick().

```text
plot2d("sinc(x)",0,2pi,grid=4,<ticks); ...
ygrid(-2:0.5:2,grid=6); ...
xgrid([0:2]*pi,<ticks,grid=6);  ...
xtick([0,pi,2pi],["0","\pi","2\pi"],>latex):
```

Keterangan hasil: grafik fungsi ditampilkan pada rentang yang ditentukan. Amati bentuk kurva, skala sumbu, titik potong, titik ekstrem, serta bagian domain yang tidak terdefinisi.
Of course, functions can also be used.

```text
function map f(x) ...
$if x>0 then return x^4
$else return x^2
$endif
$endfunction
```

The "map" parameter helps to use the function for vectors. For the
plot, it would not be necessary. But to demonstrate that vectorization
is useful, we add some key points to the plot at x=-1, x=0 and x=1.

In the following plot, we also enter some LaTeX code. We use it for
two labels and a text box. Of course, you will only be able to use
LaTeX if you have LaTeX installed properly.

```text
plot2d("f",-1,1,xl="x",yl="f(x)",grid=6);  ...
plot2d([-1,0,1],f([-1,0,1]),>points,>add); ...
label(latex("x^3"),0.72,f(0.72)); ...
label(latex("x^2"),-0.52,f(-0.52),pos="ll"); ...
textbox( ...
latex("f(x)=\begin{cases} x^3 & x>0 \\ x^2 & x \le 0\end{cases}"), ...
x=0.7,y=0.2):
```

Keterangan hasil: data ditampilkan sebagai titik atau garis. Jika garis pendekatan ikut ditambahkan, garis tersebut memperlihatkan kecenderungan hubungan antara data x dan data y.

### User Interaction

When plotting a function or an expression, the parameter >user allows the user to zoom
and shift the plot with the cursor keys or the mouse. The user can

- zoom with + or -
- move the plot with the cursor keys
- select a plot window with the mouse
- reset the view with space
- exit with return

The space key will reset the plot to the original plot window.

When plotting a data, the >user flag will simply wait for key stroke.

```text
plot2d({{"x^3-a*x",a=1}},>user,title="Press any key!"):
```

Keterangan hasil: grafik fungsi ditampilkan pada rentang yang ditentukan. Amati bentuk kurva, skala sumbu, titik potong, titik ekstrem, serta bagian domain yang tidak terdefinisi.

```text
plot2d("exp(x)*sin(x)",user=true, ...
title="+/- or cursor keys (return to exit)"):
```

Keterangan hasil: kurva trigonometri memperlihatkan pola periodik. Amati amplitudo, periode, titik potong, serta pergeseran fase sesuai ekspresi yang digunakan.
The following demonstrates an advanced way of user interaction (see the tutorial about
programming for details).

The built-in function mousedrag() waits for mouse or keyboard events. It reports mouse
down, mouse moved or mouse up, and key presses. The function dragpoints() makes use of
this, and lets the user drag any point in a plot.

We need a plot function first. For an example, we interpolate in 5 points with a
polynomial. The function should plot into a fixed plot area.

```text
function plotf(xp,yp,select) ...
$  d=interp(xp,yp);
$  plot2d("interpval(xp,d,x)";d,xp,r=2);
$  plot2d(xp,yp,>points,>add);
$  if select>0 then
$    plot2d(xp[select],yp[select],color=red,>points,>add);
$  endif;
$  title("Drag one point, or press space or return!");
$endfunction
```

Note the semicolon parameters in plot2d (d and xp), which are passed to the evaluation
of the interp() function. Without this, we must write a function plotinterp() first,
accessing the values globally.

Now we generate some random values, and let the user drag the points.

```text
t=-1:0.5:1; dragpoints("plotf",t,random(size(t))-0.5):
```

Keterangan hasil: keluaran berupa garis-garis dengan posisi dan warna acak. Gambar dapat berubah setiap kali dijalankan karena data dibangkitkan secara acak.
There is also a function, which plots another function depending on a vector of
parameters, and lets the user adjust these parameters.

First we need the plot function.

```text
function plotf([a,b]) := plot2d("exp(a*x)*cos(2pi*b*x)",0,2pi;a,b);
```

Then we need names for the parameters, initial values and a nx2 matrix of ranges,
optionally a heading line.
There are interactive sliders, which can set values by the user. The function
dragvalues() provides this.

```text
dragvalues("plotf",["a","b"],[-1,2],[[-2,2];[1,10]], ...
heading="Drag these values:",hcolor=black):
```

Keterangan hasil: kurva trigonometri memperlihatkan pola periodik. Amati amplitudo, periode, titik potong, serta pergeseran fase sesuai ekspresi yang digunakan.
It is possible to restrict the dragged values to integers. For an example, we write a
plot function, which plots a Taylor polynomial of degree n to the cosine function.

```text
function plotf(n) ...
$plot2d("cos(x)",0,2pi,>square,grid=6);
$plot2d(&"taylor(cos(x),x,0,@n)",color=blue,>add);
$textbox("Taylor polynomial of degree "+n,0.1,0.02,style="t",>left);
$endfunction
```

Now we allow the degree n to vary from 0 to 20 in 20 stops. The result of dragvalues()
is used to plot the sketch with this n, and to insert the plot into the notebook.

```text
nd=dragvalues("plotf","degree",2,[0,20],20,y=0.8, ...
heading="Drag the value:"); ...
plotf(nd):
```

Keterangan hasil: grafik fungsi ditampilkan pada rentang yang ditentukan. Amati bentuk kurva, skala sumbu, titik potong, titik ekstrem, serta bagian domain yang tidak terdefinisi.
The following is a simple demonstration of the function. The user can draw over the plot
window, leaving a trace of points.

```text
function dragtest ...
$  plot2d(none,r=1,title="Drag with the mouse, or press any key!");
$  start=0;
$  repeat
$    {flag,m,time}=mousedrag();
$    if flag==0 then return; endif;
$    if flag==2 then
$      hold on; mark(m[1],m[2]); hold off;
$    endif;
$  end
$endfunction
dragtest // lihat hasilnya dan cobalah lakukan!
```

### StylesÂ ofÂ 2DÂ Plots

By default, EMT computes automatic axis ticks and adds labels to each tick. This can be
changed with the grid parameter. The default style of the axis and the labels can be
modified. Additionally, labels and a title can be added manually. To reset to the
default styles, use reset().

```text
aspect();
figure(3,4); ...
figure(1); plot2d("x^3-x",grid=0); ... // no grid, frame or axis
figure(2); plot2d("x^3-x",grid=1); ... // x-y-axis
figure(3); plot2d("x^3-x",grid=2); ... // default ticks
figure(4); plot2d("x^3-x",grid=3); ... // x-y- axis with labels inside
figure(5); plot2d("x^3-x",grid=4); ... // no ticks, only labels
figure(6); plot2d("x^3-x",grid=5); ... // default, but no margin
figure(7); plot2d("x^3-x",grid=6); ... // axes only
figure(8); plot2d("x^3-x",grid=7); ... // axes only, ticks at axis
figure(9); plot2d("x^3-x",grid=8); ... // axes only, finer ticks at axis
figure(10); plot2d("x^3-x",grid=9); ... // default, small ticks inside
figure(11); plot2d("x^3-x",grid=10); ...// no ticks, axes only
figure(0):
```

Keterangan hasil: grafik fungsi ditampilkan pada rentang yang ditentukan. Amati bentuk kurva, skala sumbu, titik potong, titik ekstrem, serta bagian domain yang tidak terdefinisi.
The parameter <frame switches off the frame, and framecolor=blue sets the frame to a
blue color.

If you want your own ticks, you can use style=0, and add everything later.

```text
aspect(1.5); 
plot2d("x^3-x",grid=0); // plot
frame; xgrid([-1,0,1]); ygrid(0): // add frame and grid
```

Keterangan hasil: grafik fungsi ditampilkan pada rentang yang ditentukan. Amati bentuk kurva, skala sumbu, titik potong, titik ekstrem, serta bagian domain yang tidak terdefinisi.
For the plot title and labels of the axes, see the following example.

```text
plot2d("exp(x)",-1,1);
textcolor(black); // set the text color to black
title(latex("y=e^x")); // title above the plot
xlabel(latex("x")); // "x" for x-axis
ylabel(latex("y"),>vertical); // vertical "y" for y-axis
label(latex("(0,1)"),0,1,color=blue): // label a point
```

Keterangan hasil: grafik fungsi ditampilkan pada rentang yang ditentukan. Amati bentuk kurva, skala sumbu, titik potong, titik ekstrem, serta bagian domain yang tidak terdefinisi.
The axis can be drawn separately with xaxis() and yaxis().

```text
plot2d("x^3-x",<grid,<frame);
xaxis(0,xx=-2:1,style="->"); yaxis(0,yy=-5:5,style="->"):
```

Keterangan hasil: grafik fungsi ditampilkan pada rentang yang ditentukan. Amati bentuk kurva, skala sumbu, titik potong, titik ekstrem, serta bagian domain yang tidak terdefinisi.
Text on the plot can be set with label(). In the following example, "lc" means
lower center. It sets the position of the label relative to the plot coordinates.

```text
function f(x) &= x^3-x
                                 3
                                x  - x
plot2d(f,-1,1,>square);
x0=fmin(f,0,1); // compute point of minimum
label("Rel. Min.",x0,f(x0),pos="lc"): // add a label there
```

Keterangan hasil: grafik fungsi ditampilkan pada rentang yang ditentukan. Amati bentuk kurva, skala sumbu, titik potong, titik ekstrem, serta bagian domain yang tidak terdefinisi.
There are also text boxes.

```text
plot2d(&f(x),-1,1,-2,2); // function
plot2d(&diff(f(x),x),>add,style="--",color=red); // derivative
labelbox(["f","f'"],["-","--"],[black,red]): // label box
```

Keterangan hasil: grafik fungsi ditampilkan pada rentang yang ditentukan. Amati bentuk kurva, skala sumbu, titik potong, titik ekstrem, serta bagian domain yang tidak terdefinisi.

```text
plot2d(["exp(x)","1+x"],color=[black,blue],style=["-","-.-"]):
```

Keterangan hasil: grafik fungsi ditampilkan pada rentang yang ditentukan. Amati bentuk kurva, skala sumbu, titik potong, titik ekstrem, serta bagian domain yang tidak terdefinisi.

```text
gridstyle("->",color=gray,textcolor=gray,framecolor=gray);  ...
plot2d("x^3-x",grid=1);   ...
settitle("y=x^3-x",color=black); ...
label("x",2,0,pos="bc",color=gray);  ...
label("y",0,6,pos="cl",color=gray); ...
reset():
```

Keterangan hasil: grafik fungsi ditampilkan pada rentang yang ditentukan. Amati bentuk kurva, skala sumbu, titik potong, titik ekstrem, serta bagian domain yang tidak terdefinisi.
For even more control, the x-axis and the y-axis can be done manually.

The command fullwindow() expands the plot window since we no longer
need place for labels outside the plot window. Use shrinkwindow() or
reset() to reset to the defaults.

```text
fullwindow; ...
gridstyle(color=darkgray,textcolor=darkgray); ...
plot2d(["2^x","1","2^(-x)"],a=-2,b=2,c=0,d=4,<grid,color=4:6,<frame); ...
xaxis(0,-2:1,style="->"); xaxis(0,2,"x",<axis); ...
yaxis(0,4,"y",style="->"); ...
yaxis(-2,1:4,>left); ...
yaxis(2,2^(-2:2),style=".",<left); ...
labelbox(["2^x","1","2^-x"],colors=4:6,x=0.8,y=0.2); ...
reset:
```

Keterangan hasil: grafik fungsi ditampilkan pada rentang yang ditentukan. Amati bentuk kurva, skala sumbu, titik potong, titik ekstrem, serta bagian domain yang tidak terdefinisi.
Here is another example, where Unicode strings are used and axes
outside the plot area.

```text
aspect(1.5); 
plot2d(["sin(x)","cos(x)"],0,2pi,color=[red,green],<grid,<frame); ...
xaxis(-1.1,(0:2)*pi,xt=["0",u"&pi;",u"2&pi;"],style="-",>ticks,>zero);  ...
xgrid((0:0.5:2)*pi,<ticks); ...
yaxis(-0.1*pi,-1:0.2:1,style="-",>zero,>grid); ...
labelbox(["sin","cos"],colors=[red,green],x=0.5,y=0.2,>left); ...
xlabel(u"&phi;"); ylabel(u"f(&phi;)"):
```

Keterangan hasil: kurva trigonometri memperlihatkan pola periodik. Amati amplitudo, periode, titik potong, serta pergeseran fase sesuai ekspresi yang digunakan.

## Plotting 2D Data

If x and y are data vectors, these data will be used as x- and y-coordinates of a
curve. In this case, a, b, c, and d, or a radius r can be specified, or the plot
window will adjust automatically to the data. Alternatively, >square can be set to
keep a square aspect ratio.

Plotting an expression is only an abbreviation for data plots. For data plots, you
need one or more rows of x-values, and one or more rows of y-values. From the range
and the x-values the plot2d function will compute the data to plot, by default with
adaptive evaluation of the function. For point plots use ">points", for mixed lines
and points use ">addpoints".

But you can enter data directly.

- Use row vectors for x and y for one function.
- Matrices for x and y are plotted line by line.

Here is an example with one row for x and y.

```text
x=-10:0.1:10; y=exp(-x^2)*x; plot2d(x,y):
```

Keterangan hasil: grafik fungsi ditampilkan pada rentang yang ditentukan. Amati bentuk kurva, skala sumbu, titik potong, titik ekstrem, serta bagian domain yang tidak terdefinisi.
Data juga dapat ditampilkan sebagai kumpulan titik. Use points=true for this. The plot works like
polygons, but draws only the corners.

- style="...": Select from "[]", "<>", "o", ".", "..", "+", "*", "[]#", "<>#", "o#",
"..#", "#", "|".

To plot sets of points use >points. If the color is a vector of colors, each points
gets a different color. For a matrix of coordinates and a column vector, the color
applies to the rows of the matrix.
The parameter >addpoints adds points to line segments for plots of data.

```text
xdata=[1,1.5,2.5,3,4]; ydata=[3,3.1,2.8,2.9,2.7]; // data
plot2d(xdata,ydata,a=0.5,b=4.5,c=2.5,d=3.5,style="."); // lines
plot2d(xdata,ydata,>points,>add,style="o"): // add points
```

Keterangan hasil: data ditampilkan sebagai titik atau garis. Jika garis pendekatan ikut ditambahkan, garis tersebut memperlihatkan kecenderungan hubungan antara data x dan data y.

```text
p=polyfit(xdata,ydata,1); // get regression line
plot2d("polyval(p,x)",>add,color=red): // add plot of line
```

Keterangan hasil: data ditampilkan sebagai titik atau garis. Jika garis pendekatan ikut ditambahkan, garis tersebut memperlihatkan kecenderungan hubungan antara data x dan data y.

## Menggambar Daerah Yang Dibatasi Kurva

Data plots are really polygons. We can also plot curves or filled curves.

- filled=true fills the plot.
- style="...": Select from "#", "/", "\", "\/".
- fillcolor: See above for available colors.

The fill color is determined by the argument "fillcolor", and on optional <outline
prevents drawing the boundary for all styles but the default one.

```text
t=linspace(0,2pi,1000); // parameter for curve
x=sin(t)*exp(t/pi); y=cos(t)*exp(t/pi); // x(t) and y(t)
figure(1,2); aspect(16/9)
figure(1); plot2d(x,y,r=10); // plot curve
figure(2); plot2d(x,y,r=10,>filled,style="/",fillcolor=red); // fill curve
figure(0):
```

Keterangan hasil: kurva trigonometri memperlihatkan pola periodik. Amati amplitudo, periode, titik potong, serta pergeseran fase sesuai ekspresi yang digunakan.
In the following examples we plot a filled ellips and two filled hexagons using a
closed curve with 6 points with different fill style.

```text
x=linspace(0,2pi,1000); plot2d(sin(x),cos(x)*0.5,r=1,>filled,style="/"):
```

Keterangan hasil: kurva trigonometri memperlihatkan pola periodik. Amati amplitudo, periode, titik potong, serta pergeseran fase sesuai ekspresi yang digunakan.

```text
t=linspace(0,2pi,6); ...
plot2d(cos(t),sin(t),>filled,style="/",fillcolor=red,r=1.2):
```

Keterangan hasil: kurva trigonometri memperlihatkan pola periodik. Amati amplitudo, periode, titik potong, serta pergeseran fase sesuai ekspresi yang digunakan.

```text
t=linspace(0,2pi,6); plot2d(cos(t),sin(t),>filled,style="#"):
```

Keterangan hasil: kurva trigonometri memperlihatkan pola periodik. Amati amplitudo, periode, titik potong, serta pergeseran fase sesuai ekspresi yang digunakan.
Another example is a septagon, which we create with 7 points on the unit circle.

```text
t=linspace(0,2pi,7);  ...
plot2d(cos(t),sin(t),r=1,>filled,style="/",fillcolor=red):
```

Keterangan hasil: kurva trigonometri memperlihatkan pola periodik. Amati amplitudo, periode, titik potong, serta pergeseran fase sesuai ekspresi yang digunakan.
The following is the set of the maximal value of four linear conditions less than or
equal 3. This is A[k].v<=3 for all rows of A. To get nice corners, we use n relatively
large.

```text
A=[2,1;1,2;-1,0;0,-1];
function f(x,y) := max([x,y].A');
plot2d("f",r=4,level=[0;3],color=green,n=111):
```

Keterangan hasil: keluaran menunjukkan kurva tingkat atau kontur. Garis menghubungkan titik-titik dengan nilai fungsi yang sama.
The main point of the matrix language is that it allows to generate tables of
functions easily.

```text
t=linspace(0,2pi,1000); x=cos(3*t); y=sin(4*t);
```

We now have vectors x and y of values. plot2d() can plot these values
as a curve connecting the points. The plot can be filled. In this case
this yields a nice result due to the winding rule, which is used for
the fill.

```text
plot2d(x,y,<grid,<frame,>filled):
```

Keterangan hasil: kurva trigonometri memperlihatkan pola periodik. Amati amplitudo, periode, titik potong, serta pergeseran fase sesuai ekspresi yang digunakan.

A vector of intervals is plotted against x values as a filled region
between lower and upper values of the intervals.

This is can be useful to plot errors of the computation. But it can
also be used to plot statistical errors.

```text
t=0:0.1:1; ...
plot2d(t,interval(t-random(size(t)),t+random(size(t))),style="|");  ...
plot2d(t,t,add=true):
```

Keterangan hasil: keluaran berupa garis-garis dengan posisi dan warna acak. Gambar dapat berubah setiap kali dijalankan karena data dibangkitkan secara acak.
If x is a sorted vector, and y is a vector of intervals, then plot2d will plot the
filled ranges of the intervals in the plane.The fill styles are the same as the styles
of polygons.

```text
t=-1:0.01:1; x=~t-0.01,t+0.01~; y=x^3-x;
plot2d(t,y):
```

Keterangan hasil: grafik fungsi ditampilkan pada rentang yang ditentukan. Amati bentuk kurva, skala sumbu, titik potong, titik ekstrem, serta bagian domain yang tidak terdefinisi.

It is possible to fill regions of values for a specific function. For
this, level must be a 2xn matrix. The first row are the lower bounds
and the second row contains the upper bounds.

```text
expr := "2*x^2+x*y+3*y^4+y"; // define an expression f(x,y)
plot2d(expr,level=[0;1],style="-",color=blue): // 0 <= f(x,y) <= 1
```

Keterangan hasil: keluaran menunjukkan kurva tingkat atau kontur. Garis menghubungkan titik-titik dengan nilai fungsi yang sama.
We can also fill ranges of values like

$$
-1 \le (x^2+y^2)^2-x^2+y^2 \le 0.
$$

Keterangan hasil: grafik fungsi ditampilkan pada rentang yang ditentukan. Amati bentuk kurva, skala sumbu, titik potong, titik ekstrem, serta bagian domain yang tidak terdefinisi.

```text
plot2d("(x^2+y^2)^2-x^2+y^2",r=1.2,level=[-1;0],style="/"):
```

Keterangan hasil: keluaran menunjukkan kurva tingkat atau kontur. Garis menghubungkan titik-titik dengan nilai fungsi yang sama.

```text
plot2d("cos(x)","sin(x)^3",xmin=0,xmax=2pi,>filled,style="/"):
```

Keterangan hasil: kurva trigonometri memperlihatkan pola periodik. Amati amplitudo, periode, titik potong, serta pergeseran fase sesuai ekspresi yang digunakan.

## Grafik Fungsi Parametrik

Nilai-nilai x tidak harus diurutkan. Pasangan koordinat (x,y) membentuk suatu kurva. If x is sorted, the
curve is a graph of a function.

In the following example, we plot the spiral

$$
\gamma(t) = t \cdot (\cos(2\pi t),\sin(2\pi t))
$$

Keterangan hasil: grafik fungsi ditampilkan pada rentang yang ditentukan. Amati bentuk kurva, skala sumbu, titik potong, titik ekstrem, serta bagian domain yang tidak terdefinisi.

We either need to use very many points for a smooth look or the function adaptive() to
evaluate the expressions (see the function adaptive() for more details).

```text
t=linspace(0,1,1000); ...
plot2d(t*cos(2*pi*t),t*sin(2*pi*t),r=1):
```

Keterangan hasil: kurva trigonometri memperlihatkan pola periodik. Amati amplitudo, periode, titik potong, serta pergeseran fase sesuai ekspresi yang digunakan.
Alternatively, it is possible to use two expressions for curves. The
following plots the same curve as above.

```text
plot2d("x*cos(2*pi*x)","x*sin(2*pi*x)",xmin=0,xmax=1,r=1):
```

Keterangan hasil: kurva trigonometri memperlihatkan pola periodik. Amati amplitudo, periode, titik potong, serta pergeseran fase sesuai ekspresi yang digunakan.

```text
t=linspace(0,1,1000); r=exp(-t); x=r*cos(2pi*t); y=r*sin(2pi*t);
plot2d(x,y,r=1):
```

Keterangan hasil: kurva trigonometri memperlihatkan pola periodik. Amati amplitudo, periode, titik potong, serta pergeseran fase sesuai ekspresi yang digunakan.
In the next example, we plot the curve

$$
\gamma(t) = (r(t) \cos(t), r(t) \sin(t))
$$

Keterangan hasil: grafik fungsi ditampilkan pada rentang yang ditentukan. Amati bentuk kurva, skala sumbu, titik potong, titik ekstrem, serta bagian domain yang tidak terdefinisi.

with

$$
r(t) = 1 + \dfrac{\sin(3t)}{2}.
$$

Keterangan hasil: grafik fungsi ditampilkan pada rentang yang ditentukan. Amati bentuk kurva, skala sumbu, titik potong, titik ekstrem, serta bagian domain yang tidak terdefinisi.

```text
t=linspace(0,2pi,1000); r=1+sin(3*t)/2; x=r*cos(t); y=r*sin(t); ...
plot2d(x,y,>filled,fillcolor=red,style="/",r=1.5):
```

Keterangan hasil: kurva trigonometri memperlihatkan pola periodik. Amati amplitudo, periode, titik potong, serta pergeseran fase sesuai ekspresi yang digunakan.

## Menggambar Grafik Bilangan Kompleks

An array of complex numbers can also be plotted. Then the grid points will be
connected. If a number of grid lines is specified (or a 1x2 vector of grid lines) in
the argument cgrid only those grid lines are visible.

A matrix of complex numbers will automatically plot as a grid in the complex plane.

In the following example, we plot the image of the unit circle under the exponential
function. The cgrid parameter hides some of the grid curves.

```text
aspect(); r=linspace(0,1,50); a=linspace(0,2pi,80)'; z=r*exp(I*a);...
plot2d(z,a=-1.25,b=1.25,c=-1.25,d=1.25,cgrid=10):
```

Keterangan hasil: grafik fungsi ditampilkan pada rentang yang ditentukan. Amati bentuk kurva, skala sumbu, titik potong, titik ekstrem, serta bagian domain yang tidak terdefinisi.

```text
aspect(1.25); r=linspace(0,1,50); a=linspace(0,2pi,200)'; z=r*exp(I*a);
plot2d(exp(z),cgrid=[40,10]):
```

Keterangan hasil: grafik fungsi ditampilkan pada rentang yang ditentukan. Amati bentuk kurva, skala sumbu, titik potong, titik ekstrem, serta bagian domain yang tidak terdefinisi.

```text
r=linspace(0,1,10); a=linspace(0,2pi,40)'; z=r*exp(I*a);
plot2d(exp(z),>points,>add):
```

Keterangan hasil: data ditampilkan sebagai titik atau garis. Jika garis pendekatan ikut ditambahkan, garis tersebut memperlihatkan kecenderungan hubungan antara data x dan data y.
A vector of complex numbers is automatically plotted as a curve in the complex plane
with real part and imaginary part.

In the example, we plot the unit circle with

$$
\gamma(t) = e^{it}
$$

Keterangan hasil: grafik fungsi ditampilkan pada rentang yang ditentukan. Amati bentuk kurva, skala sumbu, titik potong, titik ekstrem, serta bagian domain yang tidak terdefinisi.

```text
t=linspace(0,2pi,1000); ...
plot2d(exp(I*t)+exp(4*I*t),r=2):
```

Keterangan hasil: grafik fungsi ditampilkan pada rentang yang ditentukan. Amati bentuk kurva, skala sumbu, titik potong, titik ekstrem, serta bagian domain yang tidak terdefinisi.

## StatisticalÂ Plots

There are many functions which are specialized on statistical plots. One of the often
used plots is a column plot.

A cumulative sum of a 0-1-normal distributed values produces a random walk.

```text
plot2d(cumsum(randnormal(1,1000))):
```

Keterangan hasil: grafik fungsi ditampilkan pada rentang yang ditentukan. Amati bentuk kurva, skala sumbu, titik potong, titik ekstrem, serta bagian domain yang tidak terdefinisi.
Using two rows shows a walk in two dimensions.

```text
X=cumsum(randnormal(2,1000)); plot2d(X[1],X[2]):
```

Keterangan hasil: grafik fungsi ditampilkan pada rentang yang ditentukan. Amati bentuk kurva, skala sumbu, titik potong, titik ekstrem, serta bagian domain yang tidak terdefinisi.

```text
columnsplot(cumsum(random(10)),style="/",color=blue):
```

Keterangan hasil: keluaran berupa garis-garis dengan posisi dan warna acak. Gambar dapat berubah setiap kali dijalankan karena data dibangkitkan secara acak.
It can also show strings as labels.

```text
months=["Jan","Feb","Mar","Apr","May","Jun", ...
"Jul","Aug","Sep","Oct","Nov","Dec"];
values=[10,12,12,18,22,28,30,26,22,18,12,8];
columnsplot(values,lab=months,color=red,style="-");
title("Temperature"):
```

Keterangan hasil: grafik fungsi ditampilkan pada rentang yang ditentukan. Amati bentuk kurva, skala sumbu, titik potong, titik ekstrem, serta bagian domain yang tidak terdefinisi.

```text
k=0:10;
plot2d(k,bin(10,k),>bar):
```

Keterangan hasil: grafik fungsi ditampilkan pada rentang yang ditentukan. Amati bentuk kurva, skala sumbu, titik potong, titik ekstrem, serta bagian domain yang tidak terdefinisi.

```text
plot2d(k,bin(10,k)); plot2d(k,bin(10,k),>points,>add):
```

Keterangan hasil: data ditampilkan sebagai titik atau garis. Jika garis pendekatan ikut ditambahkan, garis tersebut memperlihatkan kecenderungan hubungan antara data x dan data y.

```text
plot2d(normal(1000),normal(1000),>points,grid=6,style=".."):
```

Keterangan hasil: data ditampilkan sebagai titik atau garis. Jika garis pendekatan ikut ditambahkan, garis tersebut memperlihatkan kecenderungan hubungan antara data x dan data y.

```text
plot2d(normal(1,1000),>distribution,style="O"):
```

Keterangan hasil: grafik fungsi ditampilkan pada rentang yang ditentukan. Amati bentuk kurva, skala sumbu, titik potong, titik ekstrem, serta bagian domain yang tidak terdefinisi.

```text
plot2d("qnormal",0,5;2.5,0.5,>filled):
```

Keterangan hasil: grafik fungsi ditampilkan pada rentang yang ditentukan. Amati bentuk kurva, skala sumbu, titik potong, titik ekstrem, serta bagian domain yang tidak terdefinisi.
To plot an experimental statistical distribution, you can use distribution=n with
plot2d.

```text
w=randexponential(1,1000); // exponential distribution
plot2d(w,>distribution): // or distribution=n with n intervals
```

Keterangan hasil: grafik fungsi ditampilkan pada rentang yang ditentukan. Amati bentuk kurva, skala sumbu, titik potong, titik ekstrem, serta bagian domain yang tidak terdefinisi.
Or you can compute the distribution from the data and plot the result with >bar in
plot3d, or with a column plot.

```text
w=normal(1000); // 0-1-normal distribution
{x,y}=histo(w,10,v=[-6,-4,-2,-1,0,1,2,4,6]); // interval bounds v
plot2d(x,y,>bar):
```

Keterangan hasil: grafik fungsi ditampilkan pada rentang yang ditentukan. Amati bentuk kurva, skala sumbu, titik potong, titik ekstrem, serta bagian domain yang tidak terdefinisi.
The statplot() function sets the style with a simple string.

```text
statplot(1:10,cumsum(random(10)),"b"):
```

Keterangan hasil: keluaran berupa garis-garis dengan posisi dan warna acak. Gambar dapat berubah setiap kali dijalankan karena data dibangkitkan secara acak.

```text
n=10; i=0:n; ...
plot2d(i,bin(n,i)/2^n,a=0,b=10,c=0,d=0.3); ...
plot2d(i,bin(n,i)/2^n,points=true,style="ow",add=true,color=blue):
```

Keterangan hasil: data ditampilkan sebagai titik atau garis. Jika garis pendekatan ikut ditambahkan, garis tersebut memperlihatkan kecenderungan hubungan antara data x dan data y.
Moreover, data can be plotted as bars. In this case, x should be sorted and one
element longer than y. The bars will extend from x[i] to x[i+1] with values y[i]. If x
has the same size as y, it will be extended by one element with the last spacing.

Fill styles can be used just as above.

```text
n=10; k=bin(n,0:n); ...
plot2d(-0.5:n+0.5,k,bar=true,fillcolor=lightgray):
```

Keterangan hasil: grafik fungsi ditampilkan pada rentang yang ditentukan. Amati bentuk kurva, skala sumbu, titik potong, titik ekstrem, serta bagian domain yang tidak terdefinisi.
The data for bar plots (bar=1) and histograms (histogram=1) can either be explicitly
given in xv and yv, or can be computed from an empirical distribution in xv with
>distribution (or distribution=n). Histograms of xv values will be computed
automatically with >histogram. If >even is specified, the xv values will be counted in
integer intervals.

```text
plot2d(normal(10000),distribution=50):
```

Keterangan hasil: grafik fungsi ditampilkan pada rentang yang ditentukan. Amati bentuk kurva, skala sumbu, titik potong, titik ekstrem, serta bagian domain yang tidak terdefinisi.

```text
k=0:10; m=bin(10,k); x=(0:11)-0.5; plot2d(x,m,>bar):
```

Keterangan hasil: grafik fungsi ditampilkan pada rentang yang ditentukan. Amati bentuk kurva, skala sumbu, titik potong, titik ekstrem, serta bagian domain yang tidak terdefinisi.

```text
columnsplot(m,k):
```

Keterangan hasil: grafik fungsi ditampilkan pada rentang yang ditentukan. Amati bentuk kurva, skala sumbu, titik potong, titik ekstrem, serta bagian domain yang tidak terdefinisi.

```text
plot2d(random(600)*6,histogram=6):
```

Keterangan hasil: keluaran berupa garis-garis dengan posisi dan warna acak. Gambar dapat berubah setiap kali dijalankan karena data dibangkitkan secara acak.
For distributions, there is the parameter distribution=n, which counts values
automatically and prints the relative distribution with n sub-intervals.

```text
plot2d(normal(1,1000),distribution=10,style="\/"):
```

Keterangan hasil: grafik fungsi ditampilkan pada rentang yang ditentukan. Amati bentuk kurva, skala sumbu, titik potong, titik ekstrem, serta bagian domain yang tidak terdefinisi.
With the parameter even=true, this will use integer intervals.

```text
plot2d(intrandom(1,1000,10),distribution=10,even=true):
```

Keterangan hasil: keluaran berupa garis-garis dengan posisi dan warna acak. Gambar dapat berubah setiap kali dijalankan karena data dibangkitkan secara acak.
Note that there are many statistical plots, which might be useful. Have a look at the
tutorial about statistics.

```text
columnsplot(getmultiplicities(1:6,intrandom(1,6000,6))):
```

Keterangan hasil: keluaran berupa garis-garis dengan posisi dan warna acak. Gambar dapat berubah setiap kali dijalankan karena data dibangkitkan secara acak.

```text
plot2d(normal(1,1000),>distribution); ...
plot2d("qnormal(x)",color=red,thickness=2,>add):
```

Keterangan hasil: grafik fungsi ditampilkan pada rentang yang ditentukan. Amati bentuk kurva, skala sumbu, titik potong, titik ekstrem, serta bagian domain yang tidak terdefinisi.
There are also many special plots for statistics. A boxplot shows the quartiles of
this distribution and lots of outliers. By definition, outliers in a boxplot are data
which exceed 1.5 times the middle 50% range of the plot.

```text
M=normal(5,1000); boxplot(quartiles(M)):
```

Keterangan hasil: grafik fungsi ditampilkan pada rentang yang ditentukan. Amati bentuk kurva, skala sumbu, titik potong, titik ekstrem, serta bagian domain yang tidak terdefinisi.

## Implicit Functions

Implicit plots show level lines solving f(x,y)=level, where "level" can be a single
value or a vector of values. If level="auto", there will be nc level lines, which will
spread between the minimum and the maximum of the function evenly. Darker or lighter
color can be added with >hue to indicate value of the function. For implicit
functions, xv must be a function or an expression of the parameters x and y, or,
alternatively, xv can be a matrix of values.

Euler can mark the level lines

$$
f(x,y) = c
$$

Keterangan hasil: grafik fungsi ditampilkan pada rentang yang ditentukan. Amati bentuk kurva, skala sumbu, titik potong, titik ekstrem, serta bagian domain yang tidak terdefinisi.

of any function.

To draw the set f(x,y)=c for one or more constants c you can use plot2d() with its
implicit plots in the plane. The parameter for c is level=c, where c can be vector of
level lines. Additionally, a color scheme can be drawn in the background to indicate
the value of the function for each point in the plot. The parameter "n" determines the
fineness of the plot.

```text
aspect(1.5); 
plot2d("x^2+y^2-x*y-x",r=1.5,level=0,contourcolor=red):
```

Keterangan hasil: keluaran menunjukkan kurva tingkat atau kontur. Garis menghubungkan titik-titik dengan nilai fungsi yang sama.

```text
expr := "2*x^2+x*y+3*y^4+y"; // define an expression f(x,y)
plot2d(expr,level=0): // Solutions of f(x,y)=0
```

Keterangan hasil: keluaran menunjukkan kurva tingkat atau kontur. Garis menghubungkan titik-titik dengan nilai fungsi yang sama.

```text
plot2d(expr,level=0:0.5:20,>hue,contourcolor=white,n=200): // nice
```

Keterangan hasil: keluaran menunjukkan kurva tingkat atau kontur. Garis menghubungkan titik-titik dengan nilai fungsi yang sama.

```text
plot2d(expr,level=0:0.5:20,>hue,>spectral,n=200,grid=4): // nicer
```

Keterangan hasil: keluaran menunjukkan kurva tingkat atau kontur. Garis menghubungkan titik-titik dengan nilai fungsi yang sama.
This works for data plots too. But you will have to specify the ranges
for the axis labels.

```text
x=-2:0.05:1; y=x'; z=expr(x,y);
plot2d(z,level=0,a=-1,b=2,c=-2,d=1,>hue):
```

Keterangan hasil: keluaran menunjukkan kurva tingkat atau kontur. Garis menghubungkan titik-titik dengan nilai fungsi yang sama.

```text
plot2d("x^3-y^2",>contour,>hue,>spectral):
```

Keterangan hasil: keluaran menunjukkan kurva tingkat atau kontur. Garis menghubungkan titik-titik dengan nilai fungsi yang sama.

```text
plot2d("x^3-y^2",level=0,contourwidth=3,>add,contourcolor=red):
```

Keterangan hasil: keluaran menunjukkan kurva tingkat atau kontur. Garis menghubungkan titik-titik dengan nilai fungsi yang sama.

```text
z=z+normal(size(z))*0.2;
plot2d(z,level=0.5,a=-1,b=2,c=-2,d=1):
```

Keterangan hasil: keluaran menunjukkan kurva tingkat atau kontur. Garis menghubungkan titik-titik dengan nilai fungsi yang sama.

```text
plot2d(expr,level=[0:0.2:5;0.05:0.2:5.05],color=lightgray):
```

Keterangan hasil: keluaran menunjukkan kurva tingkat atau kontur. Garis menghubungkan titik-titik dengan nilai fungsi yang sama.

```text
plot2d("x^2+y^3+x*y",level=1,r=4,n=100):
```

Keterangan hasil: keluaran menunjukkan kurva tingkat atau kontur. Garis menghubungkan titik-titik dengan nilai fungsi yang sama.

```text
plot2d("x^2+2*y^2-x*y",level=0:0.1:10,n=100,contourcolor=white,>hue):
```

Keterangan hasil: keluaran menunjukkan kurva tingkat atau kontur. Garis menghubungkan titik-titik dengan nilai fungsi yang sama.
It is also possible to fill the set

$$
a \le f(x,y) \le b
$$

Keterangan hasil: grafik fungsi ditampilkan pada rentang yang ditentukan. Amati bentuk kurva, skala sumbu, titik potong, titik ekstrem, serta bagian domain yang tidak terdefinisi.

with a level range.

It is possible to fill regions of values for a specific function. For this, level must
be a 2xn matrix. The first row are the lower bounds and the second row contains the
upper bounds.

```text
plot2d(expr,level=[0;1],style="-",color=blue): // 0 <= f(x,y) <= 1
```

Keterangan hasil: keluaran menunjukkan kurva tingkat atau kontur. Garis menghubungkan titik-titik dengan nilai fungsi yang sama.

Implicit plots can also show ranges of levels. Then level must be a 2xn matrix of
level intervals, where the first row contains the start and the second row the end of
each interval. Alternatively, a simple row vector can be used for level, and a
parameter dl extends the level values to intervals.

```text
plot2d("x^4+y^4",r=1.5,level=[0;1],color=blue,style="/"):
```

Keterangan hasil: keluaran menunjukkan kurva tingkat atau kontur. Garis menghubungkan titik-titik dengan nilai fungsi yang sama.

```text
plot2d("x^2+y^3+x*y",level=[0,2,4;1,3,5],style="/",r=2,n=100):
```

Keterangan hasil: keluaran menunjukkan kurva tingkat atau kontur. Garis menghubungkan titik-titik dengan nilai fungsi yang sama.

```text
plot2d("x^2+y^3+x*y",level=-10:20,r=2,style="-",dl=0.1,n=100):
```

Keterangan hasil: keluaran menunjukkan kurva tingkat atau kontur. Garis menghubungkan titik-titik dengan nilai fungsi yang sama.

```text
plot2d("sin(x)*cos(y)",r=pi,>hue,>levels,n=100):
```

Keterangan hasil: kurva trigonometri memperlihatkan pola periodik. Amati amplitudo, periode, titik potong, serta pergeseran fase sesuai ekspresi yang digunakan.
It is also possible to mark a region

$$
a \le f(x,y) \le b.
$$

Keterangan hasil: grafik fungsi ditampilkan pada rentang yang ditentukan. Amati bentuk kurva, skala sumbu, titik potong, titik ekstrem, serta bagian domain yang tidak terdefinisi.

This is done by adding a level with two rows.

```text
plot2d("(x^2+y^2-1)^3-x^2*y^3",r=1.3, ...
style="#",color=red,<outline, ...
level=[-2;0],n=100):
```

Keterangan hasil: keluaran menunjukkan kurva tingkat atau kontur. Garis menghubungkan titik-titik dengan nilai fungsi yang sama.

It is possible to specify a specific level. E.g., we can plot the solution of an
equation like

$$
x^3-xy+x^2y^2=6
$$

Keterangan hasil: grafik fungsi ditampilkan pada rentang yang ditentukan. Amati bentuk kurva, skala sumbu, titik potong, titik ekstrem, serta bagian domain yang tidak terdefinisi.

```text
plot2d("x^3-x*y+x^2*y^2",r=6,level=1,n=100):
```

Keterangan hasil: keluaran menunjukkan kurva tingkat atau kontur. Garis menghubungkan titik-titik dengan nilai fungsi yang sama.

```text
function starplot1 (v, style="/", color=green, lab=none) ...
$  if !holding() then clg; endif;
$  w=window(); window(0,0,1024,1024);
$  h=holding(1);
$  r=max(abs(v))*1.2;
$  setplot(-r,r,-r,r);
$  n=cols(v); t=linspace(0,2pi,n);
$  v=v|v[1]; c=v*cos(t); s=v*sin(t);
$  cl=barcolor(color); st=barstyle(style);
$  loop 1 to n
$    polygon([0,c[#],c[#+1]],[0,s[#],s[#+1]],1);
$    if lab!=none then
$      rlab=v[#]+r*0.1;
$      {col,row}=toscreen(cos(t[#])*rlab,sin(t[#])*rlab);
$      ctext(""+lab[#],col,row-textheight()/2);
$    endif;
$  end;
$  barcolor(cl); barstyle(st);
$  holding(h);
$  window(w);
$endfunction
```

There is no grid or axis ticks here. Moreover, we use the full window for the plot.

We call reset before we test this plot to restore the graphics defaults. This is not
necessary, if you are sure that your plot works.

```text
reset; starplot1(normal(1,10)+5,color=red,lab=1:10):
```

Keterangan hasil: grafik fungsi ditampilkan pada rentang yang ditentukan. Amati bentuk kurva, skala sumbu, titik potong, titik ekstrem, serta bagian domain yang tidak terdefinisi.
Sometimes, you may want to plot something that plot2d cannot do, but almost.

In the following function, we do a logarithmic impulse plot. plot2d can do logarithmic
plots, but not for impulse bars.

```text
function logimpulseplot1 (x,y) ...
$  {x0,y0}=makeimpulse(x,log(y)/log(10));
$  plot2d(x0,y0,>bar,grid=0);
$  h=holding(1);
$  frame();
$  xgrid(ticks(x));
$  p=plot();
$  for i=-10 to 10;
$    if i<=p[4] and i>=p[3] then
$       ygrid(i,yt="10^"+i);
$    endif;
$  end;
$  holding(h);
$endfunction
```

Let us test it with exponentially distributed values.

```text
aspect(1.5); x=1:10; y=-log(random(size(x)))*200; ...
logimpulseplot1(x,y):
```

Keterangan hasil: keluaran berupa garis-garis dengan posisi dan warna acak. Gambar dapat berubah setiap kali dijalankan karena data dibangkitkan secara acak.
Let us animate a 2D curve using direct plots. The plot(x,y) command
simply plots a curve into the plot window. setplot(a,b,c,d) sets this
window.

The wait(0) function forces the plot to appear on the graphics
windows. Otherwise, the redraw takes place in sparse time intervals.

```text
function animliss (n,m) ...
$t=linspace(0,2pi,500);
$f=0;
$c=framecolor(0);
$l=linewidth(2);
$setplot(-1,1,-1,1);
$repeat
$  clg;
$  plot(sin(n*t),cos(m*t+f));
$  wait(0);
$  if testkey() then break; endif;
$  f=f+0.02;
$end;
$framecolor(c);
$linewidth(l);
$endfunction
```

Press any key to stop this animation.

```text
animliss(2,3); // lihat hasilnya, jika sudah puas, tekan ENTER
```

## LogarithmicÂ Plots

EMT uses the "logplot" parameter for logarithmic scales.
Logarithmic plots can be plotted either using a logarithmic scale in y with logplot=1,
or using logarithmic scales in x and y with logplot=2, or in x with logplot=3.

- logplot=1: y-logarithmic
- logplot=2: x-y-logarithmic
- logplot=3: x-logarithmic

```text
plot2d("exp(x^3-x)*x^2",1,5,logplot=1):
```

Keterangan hasil: grafik menggunakan skala logaritmik sesuai parameter logplot. Jarak pada sumbu logaritmik menunjukkan perubahan secara perkalian.

```text
plot2d("exp(x+sin(x))",0,100,logplot=1):
```

Keterangan hasil: grafik menggunakan skala logaritmik sesuai parameter logplot. Jarak pada sumbu logaritmik menunjukkan perubahan secara perkalian.

```text
plot2d("exp(x+sin(x))",10,100,logplot=2):
```

Keterangan hasil: grafik menggunakan skala logaritmik sesuai parameter logplot. Jarak pada sumbu logaritmik menunjukkan perubahan secara perkalian.

```text
plot2d("gamma(x)",1,10,logplot=1):
```

Keterangan hasil: grafik menggunakan skala logaritmik sesuai parameter logplot. Jarak pada sumbu logaritmik menunjukkan perubahan secara perkalian.

```text
plot2d("log(x*(2+sin(x/100)))",10,1000,logplot=3):
```

Keterangan hasil: grafik menggunakan skala logaritmik sesuai parameter logplot. Jarak pada sumbu logaritmik menunjukkan perubahan secara perkalian.

Pengaturan skala logaritmik ini juga dapat diterapkan pada grafik data.

```text
x=10^(1:20); y=x^2-x;
plot2d(x,y,logplot=2):
```

Keterangan hasil: grafik menggunakan skala logaritmik sesuai parameter logplot. Jarak pada sumbu logaritmik menunjukkan perubahan secara perkalian.

```text

```

## Rujukan Lengkap Fungsi plot2d()

function plot2d (xv, yv, btest, a, b, c, d, xmin, xmax, r, n,  ..
logplot, grid, frame, framecolor, square, color, thickness, style, ..
auto, add, user, delta, points, addpoints, pointstyle, bar, histogram,  ..
distribution, even, steps, own, adaptive, hue, level, contour,  ..
nc, filled, fillcolor, outline, title, xl, yl, maps, contourcolor, ..
contourwidth, ticks, margin, clipping, cx, cy, insimg, spectral,  ..
cgrid, vertical, smaller, dl, niveau, levels)

Multipurpose plot function for plots in the plane (2D plots). This function can do
plots of functions of one variables, data plots, curves in the plane, bar plots, grids
of complex numbers, and implicit plots of functions of two variables.

Parameters

x,y       : equations, functions or data vectors
a,b,c,d   : Plot area (default a=-2,b=2)
r         : if r is set, then a=cx-r, b=cx+r, c=cy-r, d=cy+r
r can be a vector [rx,ry] or a vector [rx1,rx2,ry1,ry2].
xmin,xmax : range of the parameter for curves
auto      : Determine y-range automatically (default)
square    : if true, try to keep square x-y-ranges
n         : number of intervals (default is adaptive)
grid      : 0 = no grid and labels,
1 = axis only,
2 = normal grid (see below for the number of grid lines)
3 = inside axis
4 = no grid
5 = full grid including margin
6 = ticks at the frame
7 = axis only
8 = axis only, sub-ticks
frame     : 0 = no frame
framecolor: color of the frame and the grid
margin    : number between 0 and 0.4 for the margin around the plot
color     : Color of curves. If this is a vector of colors,
it will be used for each row of a matrix of plots. In the case of
point plots, it should be a column vector. If a row vector or a
full matrix of colors is used for point plots, it will be used for
each data point.
thickness : line thickness for curves
This value can be smaller than 1 for very thin lines.
style     : Plot style for lines, markers, and fills.
For points use
"[]", "<>", ".", "..", "...",
"*", "+", "|", "-", "o"
"[]#", "<>#", "o#" (filled shapes)
"[]w", "<>w", "ow" (non-transparent)
For lines use
"-", "--", "-.", ".", ".-.", "-.-", "->"
For filled polygons or bar plots use
"#", "#O", "O", "/", "\", "\/",
"+", "|", "-", "t"
points    : plot single points instead of line segments
addpoints : if true, plots line segments and points
add       : add the plot to the existing plot
user      : enable user interaction for functions
delta     : step size for user interaction
bar       : bar plot (x are the interval bounds, y the interval values)
histogram : plots the frequencies of x in n subintervals
distribution=n : plots the distribution of x with n subintervals
even      : use inter values for automatic histograms.
steps     : plots the function as a step function (steps=1,2)
adaptive  : use adaptive plots (n is the minimal number of steps)
level     : plot level lines of an implicit function of two variables
outline   : draws boundary of level ranges.

If the level value is a 2xn matrix, ranges of levels will be drawn
in the color using the given fill style. If outline is true, it
will be drawn in the contour color. Using this feature, regions of
f(x,y) between limits can be marked.

hue       : add hue color to the level plot to indicate the function
value
contour   : Use level plot with automatic levels
nc        : number of automatic level lines
title     : plot title (default "")
xl, yl    : labels for the x- and y-axis
smaller   : if >0, there will be more space to the left for labels.
vertical  :
Turns vertical labels on or off. This changes the global variable
verticallabels locally for one plot. The value 1 sets only vertical
text, the value 2 uses vertical numerical labels on the y axis.
filled    : fill the plot of a curve
fillcolor : fill color for bar and filled curves
outline   : boundary for filled polygons
logplot   : set logarithmic plots
1 = logplot in y,
2 = logplot in xy,
3 = logplot in x
own       :
A string, which points to an own plot routine. With >user, you get
the same user interaction as in plot2d. The range will be set
before each call to your function.
maps      : map expressions (0 is faster), functions are always mapped.
contourcolor : color of contour lines
contourwidth : width of contour lines
clipping  : toggles the clipping (default is true)
title     :
This can be used to describe the plot. The title will appear above
the plot. Moreover, a label for the x and y axis can be added with
xl="string" or yl="string". Other labels can be added with the
functions label() or labelbox(). The title can be a unicode
string or an image of a Latex formula.
cgrid     :
Determines the number of grid lines for plots of complex grids.
Should be a divisor of the the matrix size minus 1 (number of
subintervals). cgrid can be a vector [cx,cy].

Overview

The function can plot

- expressions, call collections or functions of one variable,
- parametric curves,
- x data against y data,
- implicit functions,
- bar plots,
- complex grids,
- polygons.

If a function or expression for xv is given, plot2d() will compute
values in the given range using the function or expression. The
expression must be an expression in the variable x. The range must
be defined in the parameters a and b unless the default range
[-2,2] should be used. The y-range will be computed automatically,
unless c and d are specified, or a radius r, which yields the range
[-r,r] for x and y. For plots of functions, plot2d will use an
adaptive evaluation of the function by default. To speed up the
plot for complicated functions, switch this off with <adaptive, and
optionally decrease the number of intervals n. Moreover, plot2d()
will by default use mapping. I.e., it will compute the plot element
for element. If your expression or your functions can handle a
vector x, you can switch that off with <maps for faster evaluation.

Note that adaptive plots are always computed element for element.
If functions or expressions for both xv and for yv are specified,
plot2d() will compute a curve with the xv values as x-coordinates
and the yv values as y-coordinates. In this case, a range should be
defined for the parameter using xmin, xmax. Expressions contained
in strings must always be expressions in the parameter variable x.

## Materi Teori dan Contoh Tambahan

Grafik fungsi y=f(x) merupakan himpunan titik (x,f(x)) pada bidang koordinat.
Domain adalah himpunan nilai masukan x yang diperbolehkan, sedangkan range
adalah himpunan nilai keluaran fungsi. Grafik membantu mengamati titik potong,
interval naik dan turun, nilai ekstrem, simetri, periodisitas, dan asimtot.

Fungsi kuadrat berbentuk f(x)=ax^2+bx+c dengan a tidak sama dengan nol.
Grafiknya berupa parabola. Jika a positif, parabola terbuka ke atas; jika
a negatif, parabola terbuka ke bawah. Absis titik puncak adalah -b/(2a).

## Contoh Aljabar: Fungsi Kuadrat

Soal: Gambarkan \(f(x)=x^2-4x+3\) pada interval \(-1\leq x\leq 5\).

```text
plot2d("x^2-4*x+3",-1,5,title="Grafik f(x)=x^2-4x+3",xl="x",yl="f(x)",grid=3):
```

Penjelasan hasil: grafik berupa parabola terbuka ke atas. Grafik memotong
sumbu-x di x=1 dan x=3 serta memiliki titik minimum (2,-1).

## Contoh Aljabar: Fungsi Rasional

Soal: Gambarkan \(g(x)=\frac{1}{x-1}\) pada bagian kiri dan kanan \(x=1\).
Penyebut tidak boleh nol, sehingga x=1 tidak termasuk domain dan menjadi
asimtot tegak.

```text
plot2d("1/(x-1)",-3,0.9,title="g(x)=1/(x-1), x<1",xl="x",yl="g(x)",grid=3):
plot2d("1/(x-1)",1.1,3,title="g(x)=1/(x-1), x>1",xl="x",yl="g(x)",grid=3):
```

Penjelasan hasil: terdapat dua cabang yang mendekati garis x=1. Cabang kiri
bernilai negatif dan cabang kanan bernilai positif.

## Contoh Eksponensial dan Logaritma

Soal: Gambarkan \(p(x)=2^x\) dan \(q(x)=\ln(x)\).
Fungsi eksponensial dengan basis lebih dari satu meningkat. Logaritma natural
hanya terdefinisi untuk x positif dan merupakan invers dari fungsi e^x.

```text
plot2d("2^x",-3,3,title="Grafik fungsi 2^x",xl="x",yl="2^x",grid=3):
plot2d("log(x)",0.05,5,title="Grafik fungsi ln(x)",xl="x",yl="ln(x)",grid=3):
```

Penjelasan hasil: grafik 2^x selalu positif dan meningkat. Grafik ln(x)
hanya muncul untuk x>0, meningkat, dan memotong sumbu-x di x=1.

## Contoh Trigonometri

Soal: Gambarkan \(y=\sin(x)\) dan \(y=\cos(x)\) pada interval \(0\leq x\leq 2\pi\).
Sinus dan kosinus memiliki amplitudo 1 dan periode 2pi. EMT menggunakan
satuan radian untuk argumen trigonometri.

```text
plot2d(["sin(x)","cos(x)"],0,2*pi,-1.2,1.2,title="Grafik sinus dan kosinus",xl="x (radian)",yl="nilai fungsi",grid=3):
```

Penjelasan hasil: kedua kurva berosilasi antara -1 dan 1. Sinus dimulai
dari nol, sedangkan kosinus dimulai dari satu.

## Contoh Kalkulus: Turunan

Soal: Gambarkan \(f(x)=x^3-3x\) dan \(f'(x)=3x^2-3\) pada interval \(-2\leq x\leq 2\).
Turunan pertama menyatakan laju perubahan sesaat dan kemiringan garis singgung.
Fungsi meningkat ketika turunannya positif dan menurun ketika turunannya negatif.

```text
plot2d("x^3-3*x",-2,2,title="f(x)=x^3-3x",xl="x",yl="f(x)",grid=3):
plot2d("3*x^2-3",-2,2,title="f'(x)=3x^2-3",xl="x",yl="f'(x)",grid=3):
```

Penjelasan hasil: turunan bernilai nol pada x=-1 dan x=1. Fungsi meningkat
untuk x<-1 dan x>1, serta menurun pada -1<x<1. Maka terdapat maksimum lokal
di x=-1 dan minimum lokal di x=1.

## Contoh Kalkulus: Integral

Soal: Gambarkan \(A(x)=\int_0^x 2t\,dt\) pada interval \(0\leq x\leq 3\).
Integral tentu menyatakan akumulasi bertanda atau luas bersih.

```text
plot2d(''integrate("2*x",0,x)'',0,3,title="Fungsi akumulasi",xl="x",yl="A(x)",grid=3):
 %image% TugasApliKom5-6Sharon25030630073-053.png
```

Penjelasan hasil: fungsi akumulasi sama dengan A(x)=x^2. Kurva meningkat
semakin cepat dan kemiringannya sama dengan integran 2x.

## Contoh Kurva Parametrik

Soal: Gambarkan lingkaran satuan \(x(t)=\cos(t)\), \(y(t)=\sin(t)\), untuk \(0\leq t\leq 2\pi\).
Pada kurva parametrik, koordinat x dan y dinyatakan sebagai fungsi parameter t.

```text
t=linspace(0,2*pi,500); plot2d(cos(t),sin(t),r=1,title="Lingkaran satuan"):
 %image% TugasApliKom5-6Sharon25030630073-054.png
```

Penjelasan hasil: grafik membentuk lingkaran berpusat di (0,0) dan berjari-jari
satu karena setiap titik memenuhi x^2+y^2=1.

## Contoh Kurva Implisit

Soal: Gambarkan kurva \(x^2+y^2=4\).
Persamaan implisit menentukan kurva melalui hubungan antara x dan y.

```text
plot2d("x^2+y^2",r=2,level=4,title="Kurva implisit x^2+y^2=4"):
 %image% TugasApliKom5-6Sharon25030630073-055.png

```

Penjelasan hasil: kurva tingkat f(x,y)=4 membentuk lingkaran berpusat di
titik asal dengan jari-jari 2.

## Petunjuk Praktik dan Pemeriksaan

Jalankan setiap perintah yang diawali > dengan menekan ENTER. Untuk melihat
grafik yang tertutup, tekan TAB. Tanda titik dua pada akhir plot2d() menyisipkan
grafik ke notebook. Gunakan >add untuk menambahkan kurva pada bidang yang sama
dan reset untuk mengembalikan pengaturan grafik. Periksa domain, rentang sumbu,
judul, label, serta kesesuaian bentuk grafik dengan teori.

# Menggambar Grafik 3D dengan EMT

## MATERI PRAKTIKUM

## MENGGAMBAR GRAFIK TIGA DIMENSI (3D)

## MENGGUNAKAN EULER MATH TOOLBOX

Nama : Sharon Nadira Umi Khotimah
NIM  : 25030630073

Panduan penggunaan:
1. Baris yang diawali tanda % merupakan komentar atau penjelasan.
2. Baris yang diawali tanda > merupakan perintah EMT.
3. Jalankan perintah satu per satu dengan menempatkan kursor pada
baris perintah, kemudian tekan ENTER.
4. Grafik akan ditampilkan pada jendela grafik EMT.

============================================================
KATA PENGANTAR
============================================================

Puji syukur ke hadirat Tuhan Yang Maha Esa karena materi praktikum
Menggambar Grafik Tiga Dimensi (3D) Menggunakan Euler Math Toolbox
ini dapat disusun. Notebook ini menjadi pendamping pembelajaran dengan
menyajikan dasar teori, contoh perintah, dan visualisasi grafik.

Pembahasan berfokus pada grafik fungsi dua variabel, permukaan
parametrik, kurva ruang, titik-titik data, grafik implisit, serta
visualisasi menggunakan Povray. Perintah EMT ditulis agar dapat
dicoba langsung pada Euler Math Toolbox.

============================================================
DAFTAR ISI
============================================================

BAB I   Pendahuluan
BAB II  Dasar Teori Grafik 3D
BAB III Pengenalan Perintah Plot3d pada EMT
BAB IV  Variasi Grafik Permukaan
BAB V   Grafik Kontur dan Fungsi Implisit
BAB VI  Grafik Parametrik dan Kurva Ruang
BAB VII Grafik Data dan Povray
BAB VIII Contoh Soal dan Penyelesaian
BAB IX  Kesimpulan
Daftar Pustaka

============================================================
BAB I PENDAHULUAN
============================================================

1.1 Latar Belakang

Grafik tiga dimensi digunakan untuk menggambarkan hubungan antara
tiga besaran yang dinyatakan dalam koordinat x, y, dan z. Dalam
kalkulus multivariabel, grafik 3D membantu memahami fungsi dengan
dua variabel bebas, bentuk permukaan, perubahan ketinggian, serta
hubungan antarvariabel. Euler Math Toolbox (EMT) menyediakan
perintah plot3d() untuk menggambar permukaan, kurva ruang, dan data
tiga dimensi.

1.2 Tujuan

1. Memahami konsep koordinat dan permukaan dalam ruang tiga dimensi.
2. Mengenali sintaks dasar plot3d() dan pengaturan tampilannya.
3. Menggambar fungsi dua variabel, permukaan parametrik, kurva ruang,
serta grafik implisit.
4. Menafsirkan bentuk grafik berdasarkan persamaan matematisnya.
5. Menerapkan EMT untuk menyelesaikan contoh visualisasi matematika.

1.3 Pengenalan EMT

Euler Math Toolbox merupakan perangkat lunak matematika yang
memadukan komputasi numerik, aljabar simbolik, dan visualisasi.
Notebook EMT memuat komentar, perintah, keluaran, dan gambar dalam
satu dokumen. Baris perintah diawali tanda >, sedangkan komentar
diawali tanda %. Perintah grafik dijalankan pada baris perintah,
bukan ditulis sebagai komentar.

============================================================
BAB II DASAR TEORI GRAFIK 3D
============================================================

2.1 Sistem Koordinat Kartesius Ruang

Sistem koordinat Kartesius ruang menggunakan tiga sumbu yang saling
tegak lurus, yaitu sumbu x, y, dan z. Suatu titik ditulis sebagai
P(x,y,z). Jarak dua titik P1(x1,y1,z1) dan P2(x2,y2,z2) adalah:

d = sqrt((x2-x1)^2 + (y2-y1)^2 + (z2-z1)^2)

Titik tengah ruas garis yang menghubungkan kedua titik tersebut:

M = ((x1+x2)/2, (y1+y2)/2, (z1+z2)/2)

2.2 Grafik Fungsi Dua Variabel

Grafik fungsi z=f(x,y) merupakan himpunan titik (x,y,f(x,y)) di
ruang. Setiap pasangan (x,y) pada domain menghasilkan satu nilai
ketinggian z. Sebagai contoh, z=x^2+y^2 membentuk paraboloid yang
terbuka ke atas. Nilai z semakin besar ketika jarak titik (x,y)
dari titik asal semakin besar.

2.3 Permukaan Parametrik

Permukaan dapat dinyatakan menggunakan dua parameter, misalnya
u dan v, melalui x=x(u,v), y=y(u,v), dan z=z(u,v). Bentuk ini
berguna untuk menggambarkan benda yang sulit ditulis sebagai
z=f(x,y), seperti bola, torus, dan permukaan berpilin.

2.4 Fungsi Implisit

Permukaan implisit dinyatakan oleh persamaan F(x,y,z)=0. Berbeda
dengan z=f(x,y), persamaan implisit tidak harus menyatakan z secara
tunggal sebagai fungsi x dan y. Contohnya persamaan bola
x^2+y^2+z^2-r^2=0.

2.5 Kaitan dengan Kalkulus

Pada kalkulus multivariabel, turunan parsial mengukur laju perubahan
fungsi terhadap satu variabel ketika variabel lainnya dianggap
tetap. Untuk z=f(x,y), turunan parsialnya adalah df/dx dan df/dy.
Gradien menunjukkan arah kenaikan tercepat pada bidang xy. Konsep
ini membantu menafsirkan kemiringan dan titik ekstrem pada permukaan.

============================================================
BAB III PENGENALAN PERINTAH PLOT3D PADA EMT
============================================================

3.1 Sintaks Dasar

Perintah utama untuk menggambar fungsi dua variabel adalah
plot3d(). Ekspresi fungsi ditulis sebagai teks. Perintah berikut
menggambar permukaan paraboloid z=x^2+y^2.

```text
plot3d("x^2+y^2")
```

Jika rentang tidak ditentukan, EMT menggunakan rentang bawaan.

3.2 Menentukan Rentang dan Kerapatan

Dua angka pertama menentukan batas x, sedangkan dua angka
berikutnya menentukan batas y. Parameter n mengatur kerapatan
grid. Nilai n lebih besar biasanya menghasilkan permukaan lebih
halus, tetapi membutuhkan komputasi lebih banyak.

```text
plot3d("x^2+sin(y)",-5,5,0,6*pi):
plot3d("exp(-(x^2+y^2)/5)",r=10,n=80):
```

3.3 Mengatur Sudut Pandang dan Skala

Parameter angle mengatur arah pandang mendatar, height mengatur
ketinggian sudut pandang, dan zoom mengatur pembesaran. Parameter
scale mengatur skala tampilan, sedangkan center menggeser pusat
pandangan.

```text
plot3d("x^2+y^2",angle=45Â°,height=25Â°,zoom=3):
```

3.4 Interaksi Grafik

Dengan parameter user, pengguna dapat memutar sudut pandang
menggunakan tombol arah, memperbesar atau memperkecil menggunakan
tombol + dan -, serta mengakhiri interaksi dengan tombol Enter.
Tombol spasi mengembalikan tampilan awal.

============================================================
BAB IV VARIASI GRAFIK PERMUKAAN
============================================================

4.1 Paraboloid

Persamaan: z=x^2+y^2.
Permukaan berbentuk mangkuk dan memiliki titik minimum di (0,0,0).

```text
plot3d("x^2+y^2",r=3,n=80):
 %image% Tugas ApliKom7-8Sharon25030630073-001.png
```

4.2 Permukaan Lonceng

Persamaan: z=exp(-(x^2+y^2)/2).
Nilai tertinggi berada di sekitar titik asal dan menurun ketika
menjauhi pusat.

```text
plot3d("exp(-(x^2+y^2)/2)",r=3,n=80,>hue):
 %image% Tugas ApliKom7-8Sharon25030630073-002.png
```

4.3 Permukaan Pelana

Persamaan: z=x^2-y^2.
Permukaan naik sepanjang arah x dan turun sepanjang arah y.
Titik asal merupakan titik pelana.

```text
plot3d("x^2-y^2",r=3,n=80,>spectral,>contour):
 %image% Tugas ApliKom7-8Sharon25030630073-003.png
```

4.4 Permukaan Bergelombang

Persamaan: z=x^2+sin(y).
Permukaan berupa parabola pada arah x yang diberi gelombang sinus
pada arah y.

```text
plot3d("x^2+sin(y)",-3,3,-2*pi,2*pi,n=80):
 %image% Tugas ApliKom7-8Sharon25030630073-004.png
```

4.5 Permukaan Hasil Kali

Persamaan: z=xy.
Nilai positif muncul ketika x dan y bertanda sama, sedangkan nilai
negatif muncul ketika tandanya berbeda.

```text
plot3d("x*y",r=3,n=80,>contour):
 %image% Tugas ApliKom7-8Sharon25030630073-005.png
```

4.6 Gelombang Melingkar

Persamaan: z=sin(sqrt(x^2+y^2)).
Puncak dan lembah membentuk lingkaran konsentris karena nilai
fungsi bergantung pada jarak dari titik asal.

```text
plot3d("sin(sqrt(x^2+y^2))",r=8,n=100,>spectral):
 %image% Tugas ApliKom7-8Sharon25030630073-006.png
```

============================================================
BAB V GRAFIK KONTUR DAN FUNGSI IMPLISIT
============================================================

5.1 Grafik Kontur

Garis kontur menghubungkan titik-titik pada permukaan yang
mempunyai nilai z sama. Garis ini memudahkan pembacaan ketinggian
tanpa harus melihat bentuk permukaan dari samping.

Parameter contour mengaktifkan garis kontur. Parameter level
dapat digunakan untuk menentukan nilai kontur tertentu, sedangkan
spectral memberi pewarnaan bertingkat.

```text
plot3d("x^2+y^2",>contour,>spectral,n=100):
 %image% Tugas ApliKom7-8Sharon25030630073-007.png
plot3d("x^2-y^2",0,5,0,5,level=-1:0.1:1,color=redgreen):
 %image% Tugas ApliKom7-8Sharon25030630073-008.png
```

5.2 Permukaan Implisit

Untuk menggambar himpunan titik yang memenuhi F(x,y,z)=0, EMT
menyediakan fitur implicit pada plot3d(). Persamaan
x^2+y^2+z^2-9=0 merepresentasikan bola berjari-jari 3.

```text
plot3d("x^2+y^2+z^2-9",r=3,>implicit):
 %image% Tugas ApliKom7-8Sharon25030630073-009.png
```

5.3 Contoh Persamaan Implisit

Persamaan x^2+y^2+z^2-4=0 merepresentasikan bola berjari-jari 2.
Jika tampilan tidak sesuai, sesuaikan rentang, zoom, dan nilai
implicit sesuai sintaks versi EMT yang digunakan.

```text
plot3d("x^2+y^2+z^2-4",r=2,implicit=7,zoom=3):
 %image% Tugas ApliKom7-8Sharon25030630073-010.png
```

============================================================
BAB VI GRAFIK PARAMETRIK DAN KURVA RUANG
============================================================

6.1 Permukaan Parametrik: Bola Satuan

Permukaan parametrik ditentukan oleh tiga persamaan koordinat yang
bergantung pada dua parameter. Bola satuan menggunakan:
x=cos(s)*cos(t), y=cos(s)*sin(t), dan z=sin(s).

```text
t=linspace(0,2*pi,180); s=linspace(-pi/2,pi/2,90)';
x=cos(s)*cos(t); y=cos(s)*sin(t); z=sin(s);
plot3d(x,y,z,>hue,<frame,grid=[10,20],zoom=3):
 %image% Tugas ApliKom7-8Sharon25030630073-011.png
```

Parameter t mengelilingi sumbu vertikal, sedangkan s menentukan
posisi dari kutub bawah hingga kutub atas.

6.2 Torus

Torus merupakan permukaan seperti donat. Bentuk parametriknya
menggunakan jari-jari utama R dan jari-jari tabung r:
x=(R+r*cos(v))*cos(u)
y=(R+r*cos(v))*sin(u)
z=r*sin(v)

```text
u=linspace(0,2*pi,100); v=linspace(0,2*pi,100)';
R=3; r=1;
X=(R+r*cos(v))*cos(u);
Y=(R+r*cos(v))*sin(u);
Z=r*sin(v)*ones(1,length(u));
plot3d(X,Y,Z,>hue,<frame,zoom=3):
 %image% Tugas ApliKom7-8Sharon25030630073-012.png
```

6.3 Kurva Ruang: Heliks

Kurva ruang dinyatakan oleh x=x(t), y=y(t), dan z=z(t).
Contoh heliks berputar mengelilingi sumbu z sambil bergerak naik.

```text
t=linspace(0,8*pi,500);
plot3d(sin(t),cos(t),t/10,>wire,zoom=3):
 %image% Tugas ApliKom7-8Sharon25030630073-013.png
```

============================================================
BAB VII GRAFIK DATA DAN POVRAY
============================================================

7.1 Titik Data 3D

Data titik dalam ruang dapat digambarkan dengan tiga vektor yang
berisi koordinat x, y, dan z. Parameter points=true menampilkan
titik-titik tersebut.

```text
n=200;
x=normal(1,n); y=normal(1,n); z=normal(1,n);
plot3d(x,y,z,points=true,style="."):
 %image% Tugas ApliKom7-8Sharon25030630073-014.png
```

7.2 Grafik Batang 3D

Grafik batang tiga dimensi dapat digunakan untuk menampilkan data
yang disusun pada kisi koordinat.

```text
x=-1:0.1:1; y=x'; z=x^2+y^2;
plot3d(x,y,z,bar=true):
 %image% Tugas ApliKom7-8Sharon25030630073-015.png
```

7.3 Povray

Povray merupakan perangkat lunak perenderan yang dapat dipanggil
melalui antarmuka EMT. Fungsi pov3d() dapat digunakan untuk
menghasilkan tampilan permukaan yang lebih realistis. Fitur ini
memerlukan instalasi Povray dan pengaturan lokasi programnya.

Jalankan bagian ini hanya jika Povray sudah terpasang dan
dikonfigurasi pada komputer.

```text
load povray;
plot3d("x^2+y^2",zoom=2):
 %image% Tugas ApliKom7-8Sharon25030630073-016.png
pov3d("x^2+y^2",zoom=3);
Command was not allowed!
exec:
    return _exec(program,param,dir,print,hidden,wait);
povray:
    exec(program,params,defaulthome);
Try "trace errors" to inspect local variables after errors.
pov3d:
    if povray then povray(currentfile,w,h,w/h); endif;
```

Jika Povray belum terpasang atau jalur program belum diatur,
perintah pov3d() dapat gagal dijalankan. Perintah plot3d() tetap
dapat digunakan tanpa Povray.

============================================================
BAB VIII CONTOH SOAL DAN PENYELESAIAN
============================================================

Contoh 1. Menggambar Paraboloid

Soal:
Gambarkan permukaan z=x^2+y^2 untuk -3<=x<=3 dan -3<=y<=3.

Perintah EMT:

```text
plot3d("x^2+y^2",-3,3,-3,3,n=80,>hue):
 %image% Tugas ApliKom7-8Sharon25030630073-017.png
```

Penjelasan hasil:
Grafik berbentuk mangkuk terbuka ke atas. Nilai minimum z=0
terjadi di titik (0,0).

Contoh 2. Menggambar Permukaan Pelana

Soal:
Gambarkan z=x^2-y^2 pada daerah -3<=x,y<=3.

Perintah EMT:

```text
plot3d("x^2-y^2",-3,3,-3,3,n=80,>spectral,>contour):
 %image% Tugas ApliKom7-8Sharon25030630073-018.png
```

Penjelasan hasil:
Grafik naik pada arah sumbu x dan turun pada arah sumbu y.
Titik (0,0,0) merupakan titik pelana.

Contoh 3. Menggambar Gelombang Melingkar

Soal:
Gambarkan z=sin(sqrt(x^2+y^2)) pada daerah -8<=x,y<=8.

Perintah EMT:

```text
plot3d("sin(sqrt(x^2+y^2))",-8,8,-8,8,n=100,>spectral):
 %image% Tugas ApliKom7-8Sharon25030630073-019.png
```

Penjelasan hasil:
Pola puncak dan lembah membentuk lingkaran konsentris.

Contoh 4. Menggambar Bola Parametrik

Soal:
Buat visualisasi bola satuan menggunakan parameter t dan s.

Perintah EMT:

```text
t=linspace(0,2*pi,180); s=linspace(-pi/2,pi/2,90)';
x=cos(s)*cos(t); y=cos(s)*sin(t); z=sin(s);
plot3d(x,y,z,>hue,<frame):
 %image% Tugas ApliKom7-8Sharon25030630073-020.png
```

Penjelasan hasil:
Koordinat tersebut menghasilkan permukaan bola berjari-jari satu.

Contoh 5. Menggambar Heliks

Soal:
Gambarkan kurva x=cos(t), y=sin(t), z=t/(2*pi), untuk 0<=t<=4*pi.

Perintah EMT:

```text
t=linspace(0,4*pi,500);
plot3d(cos(t),sin(t),t/(2*pi),>wire,linewidth=3):
 %image% Tugas ApliKom7-8Sharon25030630073-021.png

```

Penjelasan hasil:
Kurva membentuk dua putaran mengelilingi sumbu z dan naik
secara teratur.

============================================================
BAB IX KESIMPULAN
============================================================

Euler Math Toolbox dapat digunakan untuk memvisualisasikan berbagai
objek tiga dimensi, mulai dari grafik fungsi dua variabel, garis
kontur, permukaan implisit, permukaan parametrik, kurva ruang,
hingga data titik. Perintah utama plot3d() menyediakan pengaturan
rentang, kerapatan grid, sudut pandang, skala, warna, dan garis
kontur. Pemahaman teori koordinat ruang dan kalkulus multivariabel
membantu pengguna menafsirkan bentuk grafik secara matematis.

Untuk memperoleh keluaran grafik secara langsung, jalankan setiap
perintah pada notebook EMT dan sesuaikan parameter tampilan apabila
diperlukan.

============================================================
DAFTAR PUSTAKA
============================================================

1. Alexander, D. C., & Koeberlein, G. M. (2014). Elementary Geometry
for College Students (Edisi ke-6). Cengage Learning.
2. Bronshtein, I. N., Semendyayev, K. A., Musiol, G., & MÃ¼hlig, G.
(2015). Handbook of Mathematics (Edisi ke-6). Springer.
3. Hannan, Z. (2015). wxMaxima for Calculus I. Solano Community College.
4. Hannan, Z. (2015). wxMaxima for Calculus II. Solano Community College.
5. Euler Math Toolbox. EMT4Plot3D: Notebook pengantar visualisasi
grafik tiga dimensi.

AKHIR NOTEBOOK

# Kalkulus dengan EMT

## Kalkulus dengan EMT

Materi Kalkulus mencakup di antaranya:

- Fungsi (fungsi aljabar, trigonometri, eksponensial, logaritma, komposisi fungsi)
- Limit Fungsi,
- Turunan Fungsi,
- Integral Tak Tentu,
- Integral Tentu dan Aplikasinya,
- Barisan dan Deret (kekonvergenan barisan dan deret).

EMT (bersama Maxima) dapat digunakan untuk melakukan semua perhitungan di dalam kalkulus, baik secara numerik maupun analitik
(eksak).

### Mendefinisikan Fungsi

Terdapat beberapa cara mendefinisikan fungsi pada EMT, yakni:

- Menggunakan format nama_fungsi := rumus fungsi (untuk fungsi numerik),
- Menggunakan format nama_fungsi &= rumus fungsi (untuk fungsi simbolik, namun dapat dihitung secara numerik),
- Menggunakan format nama_fungsi &&= rumus fungsi (untuk fungsi simbolik murni, tidak dapat dihitung langsung),
- Fungsi sebagai program EMT.

Setiap format harus diawali dengan perintah function (bukan sebagai ekspresi).

Berikut adalah adalah beberapa contoh cara mendefinisikan fungsi:

$$
f(x)=2x^2+e^{\sin(x)}.
$$

```text
function f(x) := 2*x^2+exp(sin(x)) // fungsi numerik
f(0), f(1), f(pi)
1
4.31977682472
20.7392088022
f(a) // tidak dapat dihitung nilainya
Variable or function a not found.
Error in:
f(a) // tidak dapat dihitung nilainya ...
   ^
```

Silakan Anda plot kurva fungsi di atas!

Berikutnya kita definisikan fungsi:

$$
g(x)=\frac{\sqrt{x^2-3x}}{x+1}.
$$

```text
function g(x) := sqrt(x^2-3*x)/(x+1)
g(3)
0
g(0)
0
g(1) // kompleks, tidak dapat dihitung oleh fungsi numerik
Floating point error!
Error in sqrt
Try "trace errors" to inspect local variables after errors.
g:
    useglobal; return sqrt(x^2-3*x)/(x+1) 
Error in:
g(1) ...
    ^
```

Silakan Anda plot kurva fungsi di atas!

```text
f(g(5)) // komposisi fungsi
2.20920171961
g(f(5))
0.950898070639
function h(x) := f(g(x)) // definisi komposisi fungsi 
h(5) // sama dengan f(g(5))
2.20920171961
```

Silakan Anda plot kurva fungsi komposisi fungsi f dan g:

$$
h(x)=f(g(x))
$$

dan

$$
u(x)=g(f(x))
$$

bersama-sama kurva fungsi f dan g dalam satu bidang koordinat.

```text
f(0:10) // nilai-nilai f(0), f(1), f(2), ..., f(10)
[1,  4.31978,  10.4826,  19.1516,  32.4692,  50.3833,  72.7562,  99.929,  130.69,
163.51,  200.58]
fmap(0:10) // sama dengan f(0:10), berlaku untuk semua fungsi
[1,  4.31978,  10.4826,  19.1516,  32.4692,  50.3833,  72.7562,  99.929,  130.69,
163.51,  200.58]
gmap(200:210)
[0.987534,  0.987596,  0.987657,  0.987718,  0.987778,  0.987837,  0.987896,  0.987954,  0.988012,  0.988069,  0.988126]
```

Misalkan kita akan mendefinisikan fungsi

$$
f(x) = \begin{cases} x^3 & x>0 \\ x^2 & x\le 0. \end{cases}
$$

Fungsi tersebut tidak dapat didefinisikan sebagai fungsi numerik secara "inline" menggunakan
format :=, melainkan didefinisikan sebagai program. Perhatikan, kata "map" digunakan agar fungsi
dapat menerima vektor sebagai input, dan hasilnya berupa vektor. Jika tanpa kata "map" fungsinya
hanya dapat menerima input satu nilai.

```text
function map f(x) ...
$  if x>0 then return x^3
$  else return x^2
$  endif;
$endfunction
f(1)
1
f(-2)
4
f(-5:5)
[25,  16,  9,  4,  1,  0,  1,  8,  27,  64,  125]
aspect(1.5); plot2d("f(x)",-5,5):
function f(x) &= 2*E^x // fungsi simbolik
                                                                   x
                                                                2 E
$f(a) // nilai fungsi secara simbolik
f(E) // nilai fungsi berupa bilangan desimal
30.308524483
$f(E), $float(%)
function g(x) &= 3*x+1
                                                              3 x + 1
function h(x) &= f(g(x)) // komposisi fungsi
                                                                3 x + 1
                                                             2 E
plot2d("h(x)",-1,1):

```

## Latihan

Bukalah buku Kalkulus. Cari dan pilih beberapa (paling sedikit 5 fungsi berbeda
tipe/bentuk/jenis) fungsi dari buku tersebut, kemudian definisikan fungsi-fungsi tersebut dan
komposisinya di EMT pada baris-baris perintah berikut (jika perlu tambahkan lagi). Untuk setiap
fungsi, hitung beberapa nilainya, baik untuk satu nilai maupun vektor. Gambar grafik
fungsi-fungsi tersebut dan komposisi-komposisi 2 fungsi.

Juga, carilah fungsi beberapa (dua) variabel. Lakukan hal sama seperti di atas.

```text






```

## Menghitung Limit

Perhitungan limit pada EMT dapat dilakukan dengan menggunakan fungsi Maxima, yakni "limit".
Fungsi "limit" dapat digunakan untuk menghitung limit fungsi dalam bentuk ekspresi maupun fungsi
yang sudah didefinisikan sebelumnya. Nilai limit dapat dihitung pada sebarang nilai atau pada tak
hingga (-inf, minf, dan inf). Limit kiri dan limit kanan juga dapat dihitung, dengan cara memberi
opsi "plus" atau "minus". Hasil limit dapat berupa nilai, "und" (tak definisi), "ind" (tak tentu
namun terbatas), "infinity" (kompleks tak hingga).

Perhatikan beberapa contoh berikut. Perhatikan cara menampilkan perhitungan secara lengkap, tidak
hanya menampilkan hasilnya saja.

```text
$showev('limit(sqrt(x^2-3*x)/(x+1),x,inf))
$limit((x^3-13*x^2+51*x-63)/(x^3-4*x^2-3*x+18),x,3)
```

maxima: 'limit((x^3-13*x^2+51*x-63)/(x^3-4*x^2-3*x+18),x,3)=limit((x^3-13*x^2+51*x-63)/(x^3-4*x^2-3*x+18),x,3)

Fungsi tersebut diskontinu di titik x=3. Berikut adalah grafik fungsinya.

```text
aspect(1.5); plot2d("(x^3-13*x^2+51*x-63)/(x^3-4*x^2-3*x+18)",0,4); plot2d(3,-4/5,>points,style="ow",>add):
$limit(2*x*sin(x)/(1-cos(x)),x,0)
```

maxima: 'limit(2*x*sin(x)/(1-cos(x)),x,0)=limit(2*x*sin(x)/(1-cos(x)),x,0)

Fungsi tersebut diskontinu di titik x=0. Berikut adalah grafik fungsinya.

```text
plot2d("2*x*sin(x)/(1-cos(x))",-pi,pi); plot2d(0,4,>points,style="ow",>add):
$limit(cot(7*h)/cot(5*h),h,0)
```

maxima: showev('limit(cot(7*h)/cot(5*h),h,0))

Fungsi tersebut juga diskontinu (karena tidak terdefinisi) di x=0. Berikut adalah grafiknya.

```text
plot2d("cot(7*x)/cot(5*x)",-0.001,0.001); plot2d(0,5/7,>points,style="ow",>add):
$showev('limit(((x/8)^(1/3)-1)/(x-8),x,8))
```

Tunjukkan limit tersebut dengan grafik, seperti contoh-contoh sebelumnya.

```text
$showev('limit(1/(2*x-1),x,0))
```

Tunjukkan limit tersebut dengan grafik, seperti contoh-contoh sebelumnya.

```text
$showev('limit((x^2-3*x-10)/(x-5),x,5))
```

Tunjukkan limit tersebut dengan grafik, seperti contoh-contoh sebelumnya.

```text
$showev('limit(sqrt(x^2+x)-x,x,inf))
```

Tunjukkan limit tersebut dengan grafik, seperti contoh-contoh sebelumnya.

```text
$showev('limit(abs(x-1)/(x-1),x,1,minus))
```

Hitung limit di atas untuk x menuju 1 dari kanan.
Tunjukkan limit tersebut dengan grafik, seperti contoh-contoh sebelumnya.

```text

$showev('limit(sin(x)/x,x,0))
plot2d("sin(x)/x",-pi,pi); plot2d(0,1,>points,style="ow",>add):
$showev('limit(sin(x^3)/x,x,0))
```

Tunjukkan limit tersebut dengan grafik, seperti contoh-contoh sebelumnya.

```text
$showev('limit(log(x), x, minf))
$showev('limit((-2)^x,x, inf))
$showev('limit(t-sqrt(2-t),t,2,minus))
$showev('limit(t-sqrt(2-t),t,2,plus))
$showev('limit(t-sqrt(2-t),t,5,plus)) // Perhatikan hasilnya
plot2d("x-sqrt(2-x)",0,2):
$showev('limit((x^2-9)/(2*x^2-5*x-3),x,3))
```

Tunjukkan limit tersebut dengan grafik, seperti contoh-contoh sebelumnya.

```text
$showev('limit((1-cos(x))/x,x,0))
```

Tunjukkan limit tersebut dengan grafik, seperti contoh-contoh sebelumnya.

```text
$showev('limit((x^2+abs(x))/(x^2-abs(x)),x,0))
```

Tunjukkan limit tersebut dengan grafik, seperti contoh-contoh sebelumnya.

```text
$showev('limit((1+1/x)^x,x,inf))
plot2d("(1+1/x)^x",0,1000):
$showev('limit((1+k/x)^x,x,inf))
$showev('limit((1+x)^(1/x),x,0))
```

Tunjukkan limit tersebut dengan grafik, seperti contoh-contoh sebelumnya.

```text
$showev('limit((x/(x+k))^x,x,inf))
$showev('limit((E^x-E^2)/(x-2),x,2))
```

Tunjukkan limit tersebut dengan grafik, seperti contoh-contoh sebelumnya.

```text
$showev('limit(sin(1/x),x,0))
$showev('limit(sin(1/x),x,inf))
plot2d("sin(1/x)",-0.001,0.001):
```

## Latihan

Bukalah buku Kalkulus. Cari dan pilih beberapa (paling sedikit 5 fungsi berbeda
tipe/bentuk/jenis) fungsi dari buku tersebut, kemudian definisikan di EMT pada
baris-baris perintah berikut (jika perlu tambahkan lagi). Untuk setiap fungsi, hitung
nilai limit fungsi tersebut di beberapa nilai dan di tak hingga. Gambar grafik fungsi
tersebut untuk mengkonfirmasi nilai-nilai limit tersebut.

```text


```

## Turunan Fungsi

Definisi turunan:

$$
f'(x) = \lim_{h\to 0} \frac{f(x+h)-f(x)}{h}
$$

Berikut adalah contoh-contoh menentukan turunan fungsi dengan menggunakan definisi turunan
(limit).

```text
$showev('limit(((x+h)^2-x^2)/h,h,0)) // turunan x^2
p &= expand((x+h)^2-x^2)|simplify; $p //pembilang dijabarkan dan disederhanakan
q &=ratsimp(p/h); $q // ekspresi yang akan dihitung limitnya disederhanakan
$limit(q,h,0) // nilai limit sebagai turunan
$showev('limit(((x+h)^n-x^n)/h,h,0)) // turunan x^n
```

Mengapa hasilnya seperti itu? Tuliskan atau tunjukkan bahwa hasil limit tersebut
benar, sehingga benar turunan fungsinya benar.  Tulis penjelasan Anda di komentar
ini.

Sebagai petunjuk, ekspansikan (x+h)^n dengan menggunakan teorema binomial.

```text
$showev('limit((sin(x+h)-sin(x))/h,h,0)) // turunan sin(x)
```

Mengapa hasilnya seperti itu? Tuliskan atau tunjukkan bahwa hasil limit tersebut
benar, sehingga benar turunan fungsinya benar.  Tulis penjelasan Anda di komentar
ini.

Sebagai petunjuk, ekspansikan sin(x+h) dengan menggunakan rumus jumlah dua sudut.

```text
$showev('limit((log(x+h)-log(x))/h,h,0)) // turunan log(x)
```

Mengapa hasilnya seperti itu? Tuliskan atau tunjukkan bahwa hasil limit tersebut
benar, sehingga benar turunan fungsinya benar.  Tulis penjelasan Anda di komentar
ini.

Sebagai petunjuk, gunakan sifat-sifat logaritma dan hasil limit pada bagian
sebelumnya di atas.

```text
$showev('limit((1/(x+h)-1/x)/h,h,0)) // turunan 1/x
$showev('limit((E^(x+h)-E^x)/h,h,0)) // turunan f(x)=e^x
Answering "Is x an integer?" with "integer"
Answering "Is x an integer?" with "integer"
Answering "Is x an integer?" with "integer"
Answering "Is x an integer?" with "integer"
Answering "Is x an integer?" with "integer"
Maxima is asking
Acceptable answers are: yes, y, Y, no, n, N, unknown, uk
Is x an integer?
Use assume!
Error in:
 $showev('limit((E^(x+h)-E^x)/h,h,0)) // turunan f(x)=e^x ...
                                     ^
```

Maxima bermasalah dengan limit:

$$
\lim_{h\to 0}\frac{e^{x+h}-e^x}{h}.
$$

Oleh karena itu diperlukan trik khusus agar hasilnya benar.

```text
$showev('limit((E^h-1)/h,h,0))
$showev('factor(E^(x+h)-E^x))
$showev('limit(factor((E^(x+h)-E^x)/h),h,0)) // turunan f(x)=e^x
function f(x) &= x^x
                                                                  x
                                                                 x
$showev('limit(f(x),x,0))
```

Silakan Anda gambar kurva

$$
y=x^x.
$$

```text
$showev('limit((f(x+h)-f(x))/h,h,0)) // turunan f(x)=x^x
```

Di sini Maxima juga bermasalah terkait limit:

$$
\lim_{h\to 0} \frac{(x+h)^{x+h}-x^x}{h}.
$$

Dalam hal ini diperlukan asumsi nilai x.

```text
&assume(x>0); $showev('limit((f(x+h)-f(x))/h,h,0)) // turunan f(x)=x^x
```

Mengapa hasilnya seperti itu? Tuliskan atau tunjukkan bahwa hasil limit tersebut benar, sehingga benar turunan fungsinya benar.
Tulis penjelasan Anda di komentar ini.

```text
&forget(x>0) // jangan lupa, lupakan asumsi untuk kembali ke semula
                                       [x > 0]
&forget(x<0)
                                       [x < 0]
&facts()
                                         []
$showev('limit((asin(x+h)-asin(x))/h,h,0)) // turunan arcsin(x)
```

Mengapa hasilnya seperti itu? Tuliskan atau tunjukkan bahwa hasil limit tersebut benar, sehingga
benar turunan fungsinya benar. Tulis penjelasan Anda di komentar ini.

```text
$showev('limit((tan(x+h)-tan(x))/h,h,0)) // turunan tan(x)
```

Mengapa hasilnya seperti itu? Tuliskan atau tunjukkan bahwa hasil limit tersebut benar, sehingga
benar turunan fungsinya benar. Tulis penjelasan Anda di komentar ini.

```text
function f(x) &= sinh(x) // definisikan f(x)=sinh(x)
                                                             sinh(x)
function df(x) &= limit((f(x+h)-f(x))/h,h,0); $df(x) // df(x) = f'(x)
```

Hasilnya adalah cosh(x), karena

$$
\frac{e^x+e^{-x}}{2}=\cosh(x).
$$

```text
plot2d(["f(x)","df(x)"],-pi,pi,color=[blue,red]):
function f(x) &= sin(3*x^5+7)^2
                                                             2    5
                                                          sin (3 x  + 7)
diff(f,3), diffc(f,3)
1198.32948904
1198.72863721
```

Apakah perbedaan diff dan diffc?

```text
$showev('diff(f(x),x))
$% with x=3
$float(%)
plot2d(f,0,3.1):
function f(x) &=5*cos(2*x)-2*x*sin(2*x) // mendifinisikan fungsi f
                                                    5 cos(2 x) - 2 x sin(2 x)
function df(x) &=diff(f(x),x) // fd(x) = f'(x)
                                                  (- 12 sin(2 x)) - 4 x cos(2 x)
$'f(1)=f(1), $float(f(1)), $'f(2)=f(2), $float(f(2)) // nilai f(1) dan f(2)
xp=solve("df(x)",1,2,0) // solusi f'(x)=0 pada interval [1, 2]
1.35822987384
df(xp), f(xp) // cek bahwa f'(xp)=0 dan nilai ekstrim di titik tersebut
0
-5.67530133759
plot2d(["f(x)","df(x)"],0,2*pi,color=[blue,red]): //grafik fungsi dan turunannya
```

Perhatikan titik-titik "puncak" grafik y=f(x) dan nilai turunan pada saat grafik fungsinya mencapai titik "puncak" tersebut.

```text



```

## Latihan

Bukalah buku Kalkulus. Cari dan pilih beberapa (paling sedikit 5 fungsi berbeda tipe/bentuk/jenis) fungsi dari buku tersebut,
kemudian definisikan di EMT pada baris-baris perintah berikut (jika perlu tambahkan lagi). Untuk setiap fungsi, tentukan turunannya
dengan menggunakan definisi turunan (limit), menggunakan perintah diff, dan secara manual (langkah demi langkah yang dihitung dengan
Maxima) seperti contoh-contoh di atas. Gambar grafik fungsi asli dan fungsi turunannya pada sumbu koordinat yang sama.

```text




```

## Integral

EMT dapat digunakan untuk menghitung integral, baik integral tak tentu maupun
integral tentu. Untuk integral tak tentu (simbolik) sudah tentu EMT menggunakan
Maxima, sedangkan untuk perhitungan integral tentu EMT sudah menyediakan beberapa
fungsi yang mengimplementasikan algoritma kuadratur (perhitungan integral tentu
menggunakan metode numerik).

Pada notebook ini akan ditunjukkan perhitungan integral tentu dengan menggunakan
Teorema Dasar Kalkulus:

$$
\int_a^b f(x)\ dx = F(b)-F(a), \quad \text{ dengan  } F'(x) = f(x).
$$

Fungsi untuk menentukan integral adalah integrate. Fungsi ini dapat digunakan untuk
menentukan, baik integral tentu maupun tak tentu (jika fungsinya memiliki
antiderivatif). Untuk perhitungan integral tentu fungsi integrate menggunakan metode
numerik (kecuali fungsinya tidak integrabel, kita tidak akan menggunakan metode ini).

```text
$showev('integrate(x^n,x))
Answering "Is n equal to -1?" with "no"
$showev('integrate(1/(1+x),x))
$showev('integrate(1/(1+x^2),x))
$showev('integrate(1/sqrt(1-x^2),x))
$showev('integrate(sin(x),x,0,pi))
plot2d("sin(x)",0,2*pi):
$showev('integrate(sin(x),x,a,b))
$showev('integrate(x^n,x,a,b))
Answering "Is n positive, negative or zero?" with "positive"
$showev('integrate(x^2*sqrt(2*x+1),x))
$showev('integrate(x^2*sqrt(2*x+1),x,0,2))
$ratsimp(%)
$showev('integrate((sin(sqrt(x)+a)*E^sqrt(x))/sqrt(x),x,0,pi^2))
$factor(%)
function map f(x) &= E^(-x^2)
                                                     2
                                                  - x
                                                 E
$showev('integrate(f(x),x))
```

Fungsi f tidak memiliki antiturunan, integralnya masih memuat integral lain.

$$
erf(x) = \int \frac{e^{-x^2}}{\sqrt{\pi}} \ dx.
$$

Kita tidak dapat menggunakan teorema Dasar kalkulus untuk menghitung integral tentu fungsi tersebut jika semua batasnya berhingga.
Dalam hal ini dapat digunakan metode numerik (rumus kuadratur).

Misalkan kita akan menghitung:

maxima: 'integrate(f(x),x,0,pi)

```text
x=0:0.1:pi-0.1; plot2d(x,f(x+0.1),>bar); plot2d("f(x)",0,pi,>add):
```

Integral tentu

maxima: 'integrate(f(x),x,0,pi)

dapat dihampiri dengan jumlah luas persegi-persegi panjang di bawah kurva y=f(x)
tersebut. Langkah-langkahnya adalah sebagai berikut.

```text
t &= makelist(a,a,0,pi-0.1,0.1); // t sebagai list untuk menyimpan nilai-nilai x
fx &= makelist(f(t[i]+0.1),i,1,length(t)); // simpan nilai-nilai f(x)
// jangan menggunakan x sebagai list, kecuali Anda pakar Maxima!
```

Hasilnya adalah:

maxima: 'integrate(f(x),x,0,pi) = 0.1*sum(fx[i],i,1,length(fx))

Jumlah tersebut diperoleh dari hasil kali lebar sub-subinterval (=0.1) dan jumlah nilai-nilai f(x) untuk
x = 0.1, 0.2, 0.3, ..., 3.2.

```text
0.1*sum(f(x+0.1)) // cek langsung dengan perhitungan numerik EMT
0.836219610253
```

Untuk mendapatkan nilai integral tentu yang mendekati nilai sebenarnya, lebar
sub-intervalnya dapat diperkecil lagi, sehingga daerah di bawah kurva tertutup
semuanya, misalnya dapat digunakan lebar subinterval 0.001. (Silakan dicoba!)

Meskipun Maxima tidak dapat menghitung integral tentu fungsi tersebut untuk
batas-batas yang berhingga, namun integral tersebut dapat dihitung secara eksak jika
batas-batasnya tak hingga. Ini adalah salah satu keajaiban di dalam matematika, yang
terbatas tidak dapat dihitung secara eksak, namun yang tak hingga malah dapat
dihitung secara eksak.

```text
$showev('integrate(f(x),x,0,inf))
```

Tunjukkan kebenaran hasil di atas!

Berikut adalah contoh lain fungsi yang tidak memiliki antiderivatif, sehingga integral tentunya hanya
dapat dihitung dengan metode numerik.

```text
function f(x) &= x^x
                                              x
                                             x
$showev('integrate(f(x),x,0,1))
x=0:0.1:1-0.01; plot2d(x,f(x+0.01),>bar); plot2d("f(x)",0,1,>add):
```

Maxima gagal menghitung integral tentu tersebut secara langsung menggunakan perintah
integrate. Berikut kita lakukan seperti contoh sebelumnya untuk mendapat hasil atau
pendekatan nilai integral tentu tersebut.

```text
t &= makelist(a,a,0,1-0.01,0.01);
fx &= makelist(f(t[i]+0.01),i,1,length(t));
```

maxima: 'integrate(f(x),x,0,1) = 0.01*sum(fx[i],i,1,length(fx))

Apakah hasil tersebut cukup baik? perhatikan gambarnya.

```text
function f(x) &= sin(3*x^5+7)^2
                                                             2    5
                                                          sin (3 x  + 7)
integrate(f,0,1)
0.542581176074
&showev('integrate(f(x),x,0,1))
         1                           1              pi
        /                      gamma(-) sin(14) sin(--)
        [     2    5                 5              10        4/5                  1          4/5                  1
        I  sin (3 x  + 7) dx = ------------------------ - (((6    gamma_incomplete(-, 6 I) + 6    gamma_incomplete(-, - 6 I))
        ]                                  1/5                                     5                               5
        /                              10 6
         0
                                    4/5                    1          4/5                    1                       pi
                        sin(14) + (6    I gamma_incomplete(-, 6 I) - 6    I gamma_incomplete(-, - 6 I)) cos(14)) sin(--) - 60)/120
                                                           5                                 5                       10
&float(%)
         1.0
        /
        [       2      5
        I    sin (3.0 x  + 7.0) dx = 0.09820784258795788 - 0.008333333333333333
        ]
        /
         0.0
 (0.3090169943749474 (0.1367372182078336 (4.192962712629476 I gamma____incomplete(0.2, 6.0 I)
 - 4.192962712629476 I gamma____incomplete(0.2, - 6.0 I)) + 0.9906073556948704
 (4.192962712629476 gamma____incomplete(0.2, 6.0 I) + 4.192962712629476 gamma____incomplete(0.2, - 6.0 I))) - 60.0)
$showev('integrate(x*exp(-x),x,0,1)) // Integral tentu (eksak)
```

## Aplikasi Integral Tentu

```text
plot2d("x^3-x",-0.1,1.1); plot2d("-x^2",>add);  ...
b=solve("x^3-x+x^2",0.5); x=linspace(0,b,200); xi=flipx(x); ...
plot2d(x|xi,x^3-x|-xi^2,>filled,style="|",fillcolor=1,>add): // Plot daerah antara 2 kurva
a=solve("x^3-x+x^2",0), b=solve("x^3-x+x^2",1) // absis titik-titik potong kedua kurva
0
0.61803398875
integrate("(-x^2)-(x^3-x)",a,b) // luas daerah yang diarsir
0.0758191713542
```

Hasil tersebut akan kita bandingkan dengan perhitungan secara analitik.

```text
a &= solve((-x^2)-(x^3-x),x); $a // menentukan absis titik potong kedua kurva secara eksak
$showev('integrate(-x^2-x^3+x,x,0,(sqrt(5)-1)/2)) // Nilai integral secara eksak
$float(%)

```

### Panjang Kurva

Hitunglah panjang kurva berikut ini dan luas daerah di dalam kurva tersebut.

$$
\gamma(t) = (r(t) \cos(t), r(t) \sin(t))
$$

dengan

$$
r(t) = 1 + \dfrac{\sin(3t)}{2},\quad 0\le t\le 2\pi.
$$

```text
t=linspace(0,2pi,1000); r=1+sin(3*t)/2; x=r*cos(t); y=r*sin(t); ...
plot2d(x,y,>filled,fillcolor=red,style="/",r=1.5): // Kita gambar kurvanya terlebih dahulu
function r(t) &= 1+sin(3*t)/2; $'r(t)=r(t)
function fx(t) &= r(t)*cos(t); $'fx(t)=fx(t)
function fy(t) &= r(t)*sin(t); $'fy(t)=fy(t)
function ds(t) &= trigreduce(radcan(sqrt(diff(fx(t),t)^2+diff(fy(t),t)^2))); $'ds(t)=ds(t)
$integrate(ds(x),x,0,2*pi) //panjang (keliling) kurva
```

Maxima gagal melakukan perhitungan eksak integral tersebut.

Berikut kita hitung integralnya secara umerik dengan perintah EMT.

```text
integrate("ds(x)",0,2*pi)
9.0749467823
```

Spiral Logaritmik

$$
x=e^{ax}\cos x,\ y=e^{ax}\sin x.
$$

```text
a=0.1; plot2d("exp(a*x)*cos(x)","exp(a*x)*sin(x)",r=2,xmin=0,xmax=2*pi):
&kill(a) // hapus expresi a
                                                               done
function fx(t) &= exp(a*t)*cos(t); $'fx(t)=fx(t)
function fy(t) &= exp(a*t)*sin(t); $'fy(t)=fy(t)
function df(t) &= trigreduce(radcan(sqrt(diff(fx(t),t)^2+diff(fy(t),t)^2))); $'df(t)=df(t)
S &=integrate(df(t),t,0,2*%pi); $S // panjang kurva (spiral)
S(a=0.1) // Panjang kurva untuk a=0.1
8.78817491636
```

Soal:

Tunjukkan bahwa keliling lingkaran dengan jari-jari r adalah K=2.pi.r.

Berikut adalah contoh menghitung panjang parabola.

```text
plot2d("x^2",xmin=-1,xmax=1):
$showev('integrate(sqrt(1+diff(x^2,x)^2),x,-1,1))
$float(%)
x=-1:0.2:1; y=x^2; plot2d(x,y);  ...
plot2d(x,y,points=1,style="o#",add=1):
```

Panjang tersebut dapat dihampiri dengan menggunakan jumlah panjang ruas-ruas garis yang menghubungkan titik-titik pada parabola
tersebut.

```text
i=1:cols(x)-1; sum(sqrt((x[i+1]-x[i])^2+(y[i+1]-y[i])^2))
2.95191957027
```

Hasilnya mendekati panjang yang dihitung secara eksak. Untuk mendapatkan hampiran yang cukup akurat, jarak antar titik dapat
diperkecil, misalnya 0.1, 0.05, 0.01, dan seterusnya. Cobalah Anda ulangi perhitungannya dengan nilai-nilai tersebut.

### Koordinat Kartesius

Berikut diberikan contoh perhitungan panjang kurva menggunakan koordinat Kartesius. Kita akan hitung panjang kurva dengan
persamaan implisit:

$$
x^3+y^3-3xy=0.
$$

```text
z &= x^3+y^3-3*x*y; $z
plot2d(z,r=2,level=0,n=100):
```

Kita tertarik pada kurva di kuadran pertama.

```text
plot2d(z,a=0,b=2,c=0,d=2,level=[-10;0],n=100,contourwidth=3,style="/"):
```

Kita selesaikan persamaannya untuk x.

```text
$z with y=l*x, sol &= solve(%,x); $sol
```

Kita gunakan solusi tersebut untuk mendefinisikan fungsi dengan Maxima.

```text
function f(l) &= rhs(sol[1]); $'f(l)=f(l)
```

Fungsi tersebut juga dapat digunaka untuk menggambar kurvanya. Ingat, bahwa fungsi tersebut adalah nilai x dan nilai y=l*x, yakni
x=f(l) dan y=l*f(l).

```text
plot2d(&f(x),&x*f(x),xmin=-0.5,xmax=2,a=0,b=2,c=0,d=2,r=1.5):
```

Elemen panjang kurva adalah:

$$
ds=\sqrt{f'(l)^2+(lf'(l)+f(l))^2}.
$$

```text
function ds(l) &= ratsimp(sqrt(diff(f(l),l)^2+diff(l*f(l),l)^2)); $'ds(l)=ds(l)
$integrate(ds(l),l,0,1)
```

Integral tersebut tidak dapat dihitung secara eksak menggunakan Maxima. Kita hitung integral etrsebut secara numerik dengan Euler.
Karena kurva simetris, kita hitung untuk nilai variabel integrasi dari 0 sampai 1, kemudian hasilnya dikalikan 2.

```text
2*integrate("ds(x)",0,1)
4.91748872168
2*romberg(&ds(x),0,1)// perintah Euler lain untuk menghitung nilai hampiran integral yang sama
4.91748872168
```

Perhitungan di datas dapat dilakukan untuk sebarang fungsi x dan y dengan mendefinisikan fungsi EMT, misalnya kita beri nama
panjangkurva. Fungsi ini selalu memanggil Maxima untuk menurunkan fungsi yang diberikan.

```text
function panjangkurva(fx,fy,a,b) ...
$ds=mxm("sqrt(diff(@fx,x)^2+diff(@fy,x)^2)");
$return romberg(ds,a,b);
$endfunction
panjangkurva("x","x^2",-1,1) // cek untuk menghitung panjang kurva parabola sebelumnya
2.95788571509
```

Bandingkan dengan nilai eksak di atas.

```text
2*panjangkurva(mxm("f(x)"),mxm("x*f(x)"),0,1) // cek contoh terakhir, bandingkan hasilnya!
4.91748872168
```

Kita hitung panjang spiral Archimides berikut ini dengan fungsi tersebut.

```text
plot2d("x*cos(x)","x*sin(x)",xmin=0,xmax=2*pi,square=1):
panjangkurva("x*cos(x)","x*sin(x)",0,2*pi)
21.2562941482
```

Berikut kita definisikan fungsi yang sama namun dengan Maxima, untuk perhitungan eksak.

```text
&kill(ds,x,fx,fy)
                                                               done
function ds(fx,fy) &&= sqrt(diff(fx,x)^2+diff(fy,x)^2)
                                                         2              2
                                                sqrt(diff (fy, x) + diff (fx, x))
sol &= ds(x*cos(x),x*sin(x)); $sol // Kita gunakan untuk menghitung panjang kurva terakhir di atas
$sol | trigreduce | expand, $integrate(%,x,0,2*pi), %()
21.2562941482
```

Hasilnya sama dengan perhitungan menggunakan fungsi EMT.

Berikut adalah contoh lain penggunaan fungsi Maxima tersebut.

```text
plot2d("3*x^2-1","3*x^3-1",xmin=-1/sqrt(3),xmax=1/sqrt(3),square=1):
sol &= radcan(ds(3*x^2-1,3*x^3-1)); $sol
$showev('integrate(sol,x,0,1/sqrt(3))), $2*float(%) // panjang kurva di atas

```

### Sikloid

Berikut kita akan menghitung panjang kurva lintasan (sikloid) suatu titik pada lingkaran yang berputar ke kanan pada permukaan
datar. Misalkan jari-jari lingkaran tersebut adalah r. Posisi titik pusat lingkaran pada saat t adalah:

$$
(rt,r).
$$

Misalkan posisi titik pada lingkaran tersebut mula-mula (0,0) dan posisinya pada saat t adalah:

$$
(r(t-\sin(t)),r(1-\cos(t))).
$$

Berikut kita plot lintasan tersebut dan beberapa posisi lingkaran ketika t=0, t=pi/2, t=r*pi.

```text
x &= r*(t-sin(t))
                                                          r (t - sin(t))
y &= r*(1-cos(t))
                                                          r (1 - cos(t))

```

Berikut kita gambar sikloid untuk r=1.

```text
ex &= x-sin(x); ey &= 1-cos(x); aspect(1);
plot2d(ex,ey,xmin=0,xmax=4pi,square=1); ...
plot2d("2+cos(x)","1+sin(x)",xmin=0,xmax=2pi,>add,color=blue); ...
plot2d([2,ex(2)],[1,ey(2)],color=red,>add); ...
plot2d(ex(2),ey(2),>points,>add,color=red); ...
plot2d("2pi+cos(x)","1+sin(x)",xmin=0,xmax=2pi,>add,color=blue); ...
plot2d([2pi,ex(2pi)],[1,ey(2pi)],color=red,>add);  ...
plot2d(ex(2pi),ey(2pi),>points,>add,color=red):
```

Berikut dihitung panjang lintasan untuk 1 putaran penuh. (Jangan salah menduga bahwa panjang lintasan 1 putaran penuh sama dengan
keliling lingkaran!)

```text
ds &= radcan(sqrt(diff(ex,x)^2+diff(ey,x)^2)); $ds=trigsimp(ds) // elemen panjang kurva sikloid
ds &= trigsimp(ds); $ds
$showev('integrate(ds,x,0,2*pi)) // hitung panjang sikloid satu putaran penuh
integrate(mxm("ds"),0,2*pi) // hitung secara numerik
8
romberg(mxm("ds"),0,2*pi) // cara lain hitung secara numerik
8
```

Perhatikan, seperti terlihat pada gambar, panjang sikloid lebih besar daripada keliling lingkarannya, yakni:

$$
2\pi.
$$

```text


```

### Kurvatur (Kelengkungan) Kurva

image: Osculating.png

Aslinya, kelengkungan kurva diferensiabel (yakni, kurva mulus yang tidak lancip) di titik P didefinisikan melalui lingkaran
oskulasi (yaitu, lingkaran yang melalui titik P dan terbaik memperkirakan, paling banyak menyinggung kurva di sekitar P). Pusat
dan radius kelengkungan kurva di P adalah pusat dan radius lingkaran oskulasi. Kelengkungan adalah kebalikan dari radius
kelengkungan:

$$
\kappa =\frac {1}{R}
$$

dengan R adalah radius kelengkungan. (Setiap lingkaran memiliki kelengkungan ini pada setiap titiknya, dapat diartikan, setiap
lingkaran berputar 2pi sejauh 2piR.)
Definisi ini sulit dimanipulasi dan dinyatakan ke dalam rumus untuk kurva umum. Oleh karena itu digunakan definisi lain yang
ekivalen.

### Definisi Kurvatur dengan Fungsi Parametrik Panjang Kurva

Setiap kurva diferensiabel dapat dinyatakan dengan persamaan parametrik terhadap panjang kurva s:

$$
\gamma(s) = (x(s),\ y(s)),
$$

dengan x dan y adalah fungsi riil yang diferensiabel, yang memenuhi:

$$
\|\gamma'(s)\|=\sqrt{x'(s)^2+y'(s)^2}=1.
$$

Ini berarti bahwa vektor singgung

$$
\mathbf{T}(s)=(x'(s),\ y'(s))
$$

memiliki norm 1 dan merupakan vektor singgung satuan.

Apabila kurvanya memiliki turunan kedua, artinya turunan kedua x dan y ada, maka T'(s) ada. Vektor ini merupakan normal kurva yang
arahnya menuju pusat kurvatur, norm-nya merupakan nilai kurvatur (kelengkungan):

$$
\begin{aligned}\mathbf{T}(s) &= \mathbf{\gamma}'(s),\\ \mathbf{T}^{2}(s) &=1\ \text{(konstanta)}\Rightarrow \mathbf{T}'(s)\cdot \mathbf{T}(s)=0\\ \kappa(s) &=\|\mathbf {T}'(s)\|= \|\mathbf{\gamma}''(s)\|=\sqrt{x''(s)^{2}+y''(s)^{2}}.\end{aligned}
$$

Nilai

$$
R(s)=\frac{1}{\kappa(s)}
$$

disebut jari-jari (radius) kelengkungan kurva.

Bilangan riil

$$
k(s) = \pm\kappa(s)
$$

disebut nilai kelengkungan bertanda.

Contoh:
Akan ditentukan kurvatur lingkaran

$$
x=r\cos t,\ y= r\sin t.
$$

```text
fx &= r*cos(t); fy &=r*sin(t);
&assume(t>0,r>0); s &=integrate(sqrt(diff(fx,t)^2+diff(fy,t)^2),t,0,t); s // elemen panjang kurva, panjang busur lingkaran (s)
                                                               r t
&kill(s); fx &= r*cos(s/r); fy &=r*sin(s/r); // definisi ulang persamaan parametrik terhadap s dengan substitusi t=s/r
k &= trigsimp(sqrt(diff(fx,s,2)^2+diff(fy,s,2)^2)); $k // nilai kurvatur lingkaran dengan menggunakan definisi di atas

```

Untuk representasi parametrik umum, misalkan

$$
x = x(t),\ y= y(t)
$$

merupakan persamaan parametrik untuk kurva bidang yang terdiferensialkan dua kali. Kurvatur untuk kurva tersebut didefinisikan
sebagai

$$
\begin{aligned}\kappa &= \frac{d\phi}{ds}=\frac{\frac{d\phi}{dt}}{\frac{ds}{dt}}\quad (\phi \text{ adalah sudut kemiringan garis singgung dan }s \text{ adalah panjang kurva})\\ &=\frac{\frac{d\phi}{dt}}{\sqrt{(\frac{dx}{dt})^2+(\frac{dy}{dt})^2}}= \frac{\frac{d\phi}{dt}}{\sqrt{x'(t)^2+y'(t)^2}}.\end{aligned}.
$$

Selanjutnya, pembilang pada persamaan di atas dapat dicari sebagai berikut.

$$
\begin{aligned}\sec^2\phi\frac{d\phi}{dt} &= \frac{d}{dt}\left(\tan\phi\right)= \frac{d}{dt}\left(\frac{dy}{dx}\right)= \frac{d}{dt}\left(\frac{dy/dt}{dx/dt}\right)= \frac{d}{dt}\left(\frac{y'(t)}{x'(t)}\right)=\frac{x'(t)y''(t)-x''(t)y'(t)}{x'(t)^2}.\\ & \\ \frac{d\phi}{dt} &= \frac{1}{\sec^2\phi}\frac{x'(t)y''(t)-x''(t)y'(t)}{x'(t)^2}\\ &= \frac{1}{1+\tan^2\phi}\frac{x'(t)y''(t)-x''(t)y'(t)}{x'(t)^2}\\ &= \frac{1}{1+\left(\frac{y'(t)}{x'(t)}\right)^2}\frac{x'(t)y''(t)-x''(t)y'(t)}{x'(t)^2}\\ &= \frac{x'(t)y''(t)-x''(t)y'(t)}{x'(t)^2+y'(t)^2}.\end{aligned}
$$

Jadi, rumus kurvatur untuk kurva parametrik

$$
x=x(t),\ y=y(t)
$$

adalah

$$
\kappa(t) = \frac{x'(t)y''(t)-x''(t)y'(t)}{\left(x'(t)^2+y'(t)^2\right)^{3/2}}.
$$

```text

```

Jika kurvanya dinyatakan dengan persamaan parametrik pada koordinat kutub

$$
x=r(\theta)\cos\theta,\ y=r(\theta)\sin\theta,
$$

maka rumus kurvaturnya adalah

$$
\kappa(\theta) = \frac{r(\theta)^2+2r'(\theta)^2-r(\theta)r''(\theta)}{\left(r'(\theta)^2+r'(\theta)^2\right)^{3/2}}.
$$

(Silakan Anda turunkan rumus tersebut!)

Contoh:
Lingkaran dengan pusat (0,0) dan jari-jari r dapat dinyatakan dengan persamaan parametrik

$$
x=r\cos t,\ y=r\sin t.
$$

Nilai kelengkungan lingkaran tersebut adalah

$$
\kappa(t)=\frac{x'(t)y''(t)-x''(t)y'(t)}{\left(x'(t)^2+y'(t)^2\right)^{3/2}}=\frac{r^2}{r^3}=\frac 1 r.
$$

Hasil cocok dengan definisi kurvatur suatu kelengkungan.

```text

```

Kurva

$$
y=f(x)
$$

dapat dinyatakan ke dalam persamaan parametrik

$$
x=t,\ y=f(t),\ \text{ dengan } x'(t)=1,\ x''(t)=0,
$$

sehingga kurvaturnya adalah

$$
\kappa(t) = \frac{y''(t)}{\left(1+y'(t)^2\right)^{3/2}}.
$$

Contoh:
Akan ditentukan kurvatur parabola

$$
y=ax^2+bx+c.
$$

```text
function f(x) &= a*x^2+b*x+c; $y=f(x)
function k(x) &= (diff(f(x),x,2))/(1+diff(f(x),x)^2)^(3/2); $'k(x)=k(x) // kelengkungan parabola 
function f(x) &= x^2+x+1; $y=f(x) // akan kita plot kelengkungan parabola untuk a=b=c=1
function k(x) &= (diff(f(x),x,2))/(1+diff(f(x),x)^2)^(3/2); $'k(x)=k(x) // kelengkungan parabola 
```

Berikut kita gambar parabola tersebut beserta kurva kelengkungan, kurva jari-jari kelengkungan dan salah satu lingkaran oskulasi
di titik puncak parabola. Perhatikan, puncak parabola dan jari-jari lingkaran oskulasi di puncak parabola adalah

$$
(-1/2,3/4),\ 1/k(2)=1/2,
$$

sehingga pusat lingkaran oskulasi adalah (-1/2, 5/4).

```text
plot2d(["f(x)", "k(x)"],-2,1, color=[blue,red]); plot2d("1/k(x)",-1.5,1,color=green,>add); ...
plot2d("-1/2+1/k(-1/2)*cos(x)","5/4+1/k(-1/2)*sin(x)",xmin=0,xmax=2pi,>add,color=blue):
```

Untuk kurva yang dinyatakan dengan fungsi implisit

$$
F(x,y)=0
$$

dengan turunan-turunan parsial

$$
F_x=\frac{\partial F}{\partial x},\ F_y=\frac{\partial F}{\partial y},\ F_{xy}=\frac{\partial}{\partial y}\left(\frac{\partial F}{\partial x}\right),\ F_{xx}=\frac{\partial}{\partial x}\left(\frac{\partial F}{\partial x}\right),\ F_{yy}=\frac{\partial}{\partial y}\left(\frac{\partial F}{\partial y}\right),
$$

berlaku

$$
F_x dx+ F_y dy = 0\text{ atau } \frac{dy}{dx}=-\frac{F_x}{F_y},
$$

sehingga kurvaturnya adalah

$$
\kappa =\frac {F_y^2F_{xx}-2F_xF_yF_{xy}+F_x^2F_{yy}}{\left(F_x^2+F_y^2\right)^{3/2}}.
$$

(Silakan Anda turunkan sendiri!)

Contoh 1:
Parabola

$$
y=ax^2+bx+c
$$

dapat dinyatakan ke dalam persamaan implisit

$$
ax^2+bx+c-y=0.
$$

```text
function F(x,y) &=a*x^2+b*x+c-y; $F(x,y)
Fx &= diff(F(x,y),x), Fxx &=diff(F(x,y),x,2), Fy &=diff(F(x,y),y), Fxy &=diff(diff(F(x,y),x),y), Fyy &=diff(F(x,y),y,2)  
                                                            2 a x + b
                                                               2 a
                                                               - 1
                                                                0
                                                                0
function k(x) &= (Fy^2*Fxx-2*Fx*Fy*Fxy+Fx^2*Fyy)/(Fx^2+Fy^2)^(3/2); $'k(x)=k(x) // kurvatur parabola tersebut
```

Hasilnya sama dengan sebelumnya yang menggunakan persamaan parabola biasa.

```text

```

## Latihan

- Bukalah buku Kalkulus.
- Cari dan pilih beberapa (paling sedikit 5 fungsi berbeda tipe/bentuk/jenis) fungsi dari buku tersebut, kemudian definisikan di
EMT pada baris-baris perintah berikut (jika perlu tambahkan lagi).
- Untuk setiap fungsi, tentukan anti turunannya (jika ada), hitunglah integral tentu dengan batas-batas yang menarik (Anda
tentukan sendiri), seperti contoh-contoh tersebut.
- Lakukan hal yang sama untuk fungsi-fungsi yang tidak dapat diintegralkan (cari sedikitnya 3 fungsi).
- Gambar grafik fungsi dan daerah integrasinya pada sumbu koordinat yang sama.
- Gunakan integral tentu untuk mencari luas daerah yang dibatasi oleh dua kurva yang berpotongan di dua titik. (Cari dan gambar
kedua kurva dan arsir (warnai) daerah yang dibatasi oleh keduanya.)
- Gunakan integral tentu untuk menghitung volume benda putar kurva y= f(x) yang diputar mengelilingi sumbu x dari x=a sampai x=b,
yakni

$$
V = \int_a^b \pi (f(x)^2\ dx.
$$

(Pilih fungsinya dan gambar kurva dan benda putar yang dihasilkan. Anda dapat mencari contoh-contoh bagaimana cara menggambar
benda hasil perputaran suatu kurva.)
- Gunakan integral tentu untuk menghitung panjang kurva y=f(x) dari x=a sampai x=b dengan menggunakan rumus:

$$
S = \int_a^b \sqrt{1+(f'(x))^2} \ dx.
$$

(Pilih fungsi dan gambar kurvanya.)
- Apabila fungsi dinyatakan dalam koordinat kutub x=f(r,t), y=g(r,t), r=h(t), x=a bersesuaian dengan t=t0 dan x=b bersesuian
dengan t=t1, maka rumus di atas akan menjadi:

$$
S=\int_{t_0}^{t_1} \sqrt{x'(t)^2+y'(t)^2}\ dt.
$$

- Pilih beberapa kurva menarik (selain lingkaran dan parabola) dari buku  kalkulus. Nyatakan setiap kurva tersebut dalam bentuk:
a. koordinat Kartesius (persamaan y=f(x))
b. koordinat kutub ( r=r(theta))
c. persamaan parametrik x=x(t), y=y(t)
d. persamaan implit F(x,y)=0
- Tentukan kurvatur masing-masing kurva dengan menggunakan keempat representasi tersebut (hasilnya harus sama).
- Gambarlah kurva asli, kurva kurvatur, kurva jari-jari lingkaran oskulasi, dan salah satu lingkaran oskulasinya.

```text



```

## Barisan dan Deret

(Catatan: bagian ini belum lengkap. Anda dapat membaca contoh-contoh pengguanaan EMT dan
Maxima untuk menghitung limit barisan, rumus jumlah parsial suatu deret, jumlah tak hingga
suatu deret konvergen, dan sebagainya. Anda dapat mengeksplor contoh-contoh di EMT atau
perbagai panduan penggunaan Maxima di software Maxima atau dari Internet.)

Barisan dapat didefinisikan dengan beberapa cara di dalam EMT, di antaranya:

- dengan cara yang sama seperti mendefinisikan vektor dengan elemen-elemen beraturan
(menggunakan titik dua ":");
- menggunakan perintah "sequence" dan rumus barisan (suku ke -n);
- menggunakan perintah "iterate" atau "niterate";
- menggunakan fungsi Maxima "create_list" atau "makelist" untuk menghasilkan barisan
simbolik;
- menggunakan fungsi biasa yang inputnya vektor atau barisan;
- menggunakan fungsi rekursif.

EMT menyediakan beberapa perintah (fungsi) terkait barisan, yakni:

- sum: menghitung jumlah semua elemen suatu barisan
- cumsum: jumlah kumulatif suatu barisan
- differences: selisih antar elemen-elemen berturutan

EMT juga dapat digunakan untuk menghitung jumlah deret berhingga maupun deret tak hingga,
dengan menggunakan perintah (fungsi) "sum". Perhitungan dapat dilakukan secara numerik
maupun simbolik dan eksak.

Berikut adalah beberapa contoh perhitungan barisan dan deret menggunakan EMT.

```text
1:10 // barisan sederhana
[1,  2,  3,  4,  5,  6,  7,  8,  9,  10]
1:2:30
[1,  3,  5,  7,  9,  11,  13,  15,  17,  19,  21,  23,  25,  27,  29]
```

## Iterasi dan Barisan

EMT menyediakan fungsi iterate("g(x)", x0, n) untuk melakukan iterasi

$$
x_{k+1}=g(x_k), \ x_0=x_0, k= 1, 2, 3, ..., n.
$$

Berikut ini disajikan contoh-contoh penggunaan iterasi dan rekursi dengan EMT. Contoh
pertama menunjukkan pertumbuhan dari nilai awal 1000 dengan laju pertambahan 5%, selama 10
periode.

```text
q=1.05; iterate("x*q",1000,n=10)'
         1000 
         1050 
       1102.5 
      1157.63 
      1215.51 
      1276.28 
       1340.1 
       1407.1 
      1477.46 
      1551.33 
      1628.89 
```

Contoh berikutnya memperlihatkan bahaya menabung di bank pada masa sekarang! Dengan bunga
tabungan sebesar 6% per tahun atau 0.5% per bulan dipotong pajak 20%, dan biaya administrasi
10000 per bulan, tabungan sebesar 1 juta tanpa diambil selama sekitar 10 tahunan akan habis
diambil oleh bank!

```text
r=0.005; plot2d(iterate("(1+0.8*r)*x-10000",1000000,n=130)):
```

Silakan Anda coba-coba, dengan tabungan minimal berapa agar tidak akan habis diambil oleh
bank dengan ketentuan bunga dan biaya administrasi seperti di atas.

Berikut adalah perhitungan minimal tabungan agar aman di bank dengan bunga sebesar r dan
biaya administrasi a, pajak bunga 20%.

```text
$solve(0.8*r*A-a,A), $% with [r=0.005, a=10] 
```

Berikut didefinisikan fungsi untuk menghitung saldo tabungan, kemudian dilakukan iterasi.

```text
function saldo(x,r,a) := round((1+0.8*r)*x-a,2);
iterate({{"saldo",0.005,10}},1000,n=6)
[1000,  994,  987.98,  981.93,  975.86,  969.76,  963.64]
iterate({{"saldo",0.005,10}},2000,n=6)
[2000,  1998,  1995.99,  1993.97,  1991.95,  1989.92,  1987.88]
iterate({{"saldo",0.005,10}},2500,n=6)
[2500,  2500,  2500,  2500,  2500,  2500,  2500]
```

Tabungan senilai 2,5 juta akan aman dan tidak akan berubah nilai (jika tidak ada penarikan),
sedangkan jika tabungan awal kurang dari 2,5 juta, lama kelamaan akan berkurang meskipun
tidak pernah dilakukan penarikan uang tabungan.

```text
iterate({{"saldo",0.005,10}},3000,n=6)
[3000,  3002,  3004.01,  3006.03,  3008.05,  3010.08,  3012.12]
```

Tabungan yang lebih dari 2,5 juta baru akan bertambah jika tidak ada penarikan.

Untuk barisan yang lebih kompleks dapat digunakan fungsi "sequence()". Fungsi ini menghitung
nilai-nilai x[n] dari semua nilai sebelumnya, x[1],...,x[n-1] yang diketahui.
Berikut adalah contoh barisan Fibonacci.

$$
x_n = x_{n-1}+x_{n-2}, \quad x_1=1, \quad x_2 =1
$$

```text
sequence("x[n-1]+x[n-2]",[1,1],15)
[1,  1,  2,  3,  5,  8,  13,  21,  34,  55,  89,  144,  233,  377,  610]
```

Barisan Fibonacci memiliki banyak sifat menarik, salah satunya adalah akar pangkat ke-n suku
ke-n akan konvergen ke pecahan emas:

```text
$'(1+sqrt(5))/2=float((1+sqrt(5))/2)
plot2d(sequence("x[n-1]+x[n-2]",[1,1],250)^(1/(1:250))):
```

Barisan yang sama juga dapat dihasilkan dengan menggunakan loop.

```text
x=ones(500); for k=3 to 500; x[k]=x[k-1]+x[k-2]; end;
```

Rekursi dapat dilakukan dengan menggunakan rumus yang tergantung pada semua elemen
sebelumnya. Pada contoh berikut, elemen ke-n merupakan jumlah (n-1) elemen sebelumnya,
dimulai dengan 1 (elemen ke-1). Jelas, nilai elemen ke-n adalah 2^(n-2), untuk n=2, 4, 5,
....

```text
sequence("sum(x)",1,10)
[1,  1,  2,  4,  8,  16,  32,  64,  128,  256]
```

Selain menggunakan ekspresi dalam x dan n, kita juga dapat menggunakan fungsi.

Pada contoh berikut, digunakan iterasi

$$
x_n =A \cdot x_{n-1},
$$

dengan A suatu matriks 2x2, dan setiap x[n] merupakan matriks/vektor 2x1.

```text

A=[1,1;1,2]; function suku(x,n) := A.x[,n-1]
sequence("suku",[1;1],6)
            1             2             5            13            34            89 
            1             3             8            21            55           144 
```

Hasil yang sama juga dapat diperoleh dengan menggunakan fungsi perpangkatan matriks
"matrixpower()". Cara ini lebih cepat, karena hanya menggunakan perkalian matriks sebanyak
log_2(n).

$$
x_n=A.x_{n-1}=A^2.x_{n-2}=A^3.x_{n-3}= ... = A^{n-1}.x_1.
$$

```text
sequence("matrixpower(A,n).[1;1]",1,6)
            1             5            13            34            89           233 
            1             8            21            55           144           377 

```

## Spiral Theodorus

image: Spiral_of_Theodorus.png
Spiral Theodorus (spiral segitiga siku-siku) dapat digambar secara rekursif. Rumus
rekursifnya adalah:

$$
x_n = \left( 1 + \frac{i}{\sqrt{n-1}} \right) \, x_{n-1}, \quad x_1=1,
$$

yang menghasilkan barisan bilangan kompleks.

```text
function g(n) := 1+I/sqrt(n)
```

Rekursinya dapat dijalankan sebanyak 17 untuk menghasilkan barisan 17 bilangan kompleks,
kemudian digambar bilangan-bilangan kompleksnya.

```text
x=sequence("g(n-1)*x[n-1]",1,17); plot2d(x,r=3.5); textbox(latex("Spiral\ Theodorus"),0.4):
```

Selanjutnya dihubungan titik 0 dengan titik-titik kompleks tersebut menggunakan loop.

```text
for i=1:cols(x); plot2d([0,x[i]],>add); end:

```

Spiral tersebut juga dapat didefinisikan menggunakan fungsi rekursif, yang tidak memmerlukan
indeks dan bilangan kompleks. Dalam hal ini diigunakan vektor kolom pada bidang.

```text
function gstep (v) ...
$w=[-v[2];v[1]];
$return v+w/norm(w);
$endfunction
```

Jika dilakukan iterasi 16 kali dimulai dari [1;0] akan didapatkan matriks yang memuat
vektor-vektor dari setiap iterasi.

```text
x=iterate("gstep",[1;0],16); plot2d(x[1],x[2],r=3.5,>points):
```

## Kekonvergenan

Terkadang kita ingin melakukan iterasi sampai konvergen. Apabila iterasinya tidak konvergen
setelah ditunggu lama, Anda dapat menghentikannya dengan menekan tombol [ESC].

```text
iterate("cos(x)",1) // iterasi x(n+1)=cos(x(n)), dengan x(0)=1.
0.739085133216
```

Iterasi tersebut konvergen ke penyelesaian persamaan

$$
x = \cos(x).
$$

Iterasi ini juga dapat dilakukan pada interval, hasilnya adalah barisan interval yang memuat
akar tersebut.

```text
hasil := iterate("cos(x)",~1,2~) //iterasi x(n+1)=cos(x(n)), dengan interval awal (1, 2)
~0.739085133211,0.7390851332133~
```

Jika interval hasil tersebut sedikit diperlebar, akan terlihat bahwa interval tersebut
memuat akar persamaan x=cos(x).

```text
h=expand(hasil,100), cos(h) << h
~0.73908513309,0.73908513333~
1
```

Iterasi juga dapat digunakan pada fungsi yang didefinisikan.

```text
function f(x) := (x+2/x)/2
```

Iterasi x(n+1)=f(x(n)) akan konvergen ke akar kuadrat 2.

```text
iterate("f",2), sqrt(2)
1.41421356237
1.41421356237
```

Jika pada perintah iterate diberikan tambahan parameter n, maka hasil iterasinya akan
ditampilkan mulai dari iterasi pertama sampai ke-n.

```text
iterate("f",2,5)
[2,  1.5,  1.41667,  1.41422,  1.41421,  1.41421]
```

Untuk iterasi ini tidak dapat dilakukan terhadap interval.

```text
niterate("f",~1,2~,5)
[ ~1,2~,  ~1,2~,  ~1,2~,  ~1,2~,  ~1,2~,  ~1,2~ ]
```

Perhatikan, hasil iterasinya sama dengan interval awal. Alasannya adalah perhitungan dengan
interval bersifat terlalu longgar. Untuk meingkatkan perhitungan pada ekspresi dapat
digunakan pembagian intervalnya, menggunakan fungsi ieval().

```text
function s(x) := ieval("(x+2/x)/2",x,10)
```

Selanjutnya dapat dilakukan iterasi hingga diperoleh hasil optimal, dan intervalnya tidak
semakin mengecil. Hasilnya berupa interval yang memuat akar persamaan:

$$
x = \frac{1}{2} \left( x + \frac{2}{x} \right).
$$

Satu-satunya solusi adalah

$$
x = \sqrt2.
$$

```text
iterate("s",~1,2~)
~1.41421356236,1.41421356239~
```

Fungsi "iterate()" juga dapat bekerja pada vektor. Berikut adalah contoh fungsi vektor, yang
menghasilkan rata-rata aritmetika dan rata-rata geometri.

$$
(a_{n+1},b_{n+1}) = \left( \frac{a_n+b_n}{2}, \sqrt{a_nb_n} \right)
$$

Iterasi ke-n disimpan pada vektor kolom x[n].

```text
function g(x) := [(x[1]+x[2])/2;sqrt(x[1]*x[2])]
```

Iterasi dengan menggunakan fungsi tersebut akan konvergen ke rata-rata aritmetika dan
geometri dari nilai-nilai awal.

```text
iterate("g",[1;5])
      2.60401 
      2.60401 
```

Hasil tersebut konvergen agak cepat, seperti kita cek sebagai berikut.

```text
iterate("g",[1;5],4)
            1             3       2.61803       2.60403       2.60401 
            5       2.23607       2.59002       2.60399       2.60401 
```

Iterasi pada interval dapat dilakukan dan stabil, namun tidak menunjukkan bahwa limitnya
pada batas-batas yang dihitung.

```text
iterate("g",[~1~;~5~],4)
Interval 2 x 5 matrix
~0.999999999999999778,1.00000000000000022~     ...
~4.99999999999999911,5.00000000000000089~     ...
```

Iterasi berikut konvergen sangat lambat.

$$
x_{n+1} = \sqrt{x_n}.
$$

```text
iterate("sqrt(x)",2,10)
[2,  1.41421,  1.18921,  1.09051,  1.04427,  1.0219,  1.01089,  1.00543,  1.00271,  1.00135,
1.00068]
```

Kekonvergenan iterasi tersebut dapat dipercepatdengan percepatan Steffenson:

```text
steffenson("sqrt(x)",2,10)
[1.04888,  1.00028,  1,  1]
```

## Iterasi menggunakan Loop yang ditulis Langsung

Berikut adalah beberapa contoh penggunaan loop untuk melakukan iterasi yang ditulis langsung
pada baris perintah.

```text
x=2; repeat x=(x+2/x)/2; until x^2~=2; end; x,
1.41421356237
```

Penggabungan matriks menggunakan tanda "|" dapat digunakan untuk menyimpan semua hasil
iterasi.

```text
v=[1]; for i=2 to 8; v=v|(v[i-1]*i); end; v,
[1,  2,  6,  24,  120,  720,  5040,  40320]
```

hasil iterasi juga dapat disimpan pada vektor yang sudah ada.

```text
v=ones(1,100); for i=2 to cols(v); v[i]=v[i-1]*i; end; ...
plot2d(v,logplot=1); textbox(latex(&log(n)),x=0.5):
A =[0.5,0.2;0.7,0.1]; b=[2;2]; ...
x=[1;1]; repeat xnew=A.x-b; until all(xnew~=x); x=xnew; end; ...
x,
     -7.09677 
     -7.74194 
//
```

## Iterasi di dalam Fungsi

Fungsi atau program juga dapat menggunakan iterasi dan dapat digunakan untuk melakukan iterasi. Berikut adalah beberapa contoh
iterasi di dalam fungsi.

Contoh berikut adalah suatu fungsi untuk menghitung berapa lama suatu iterasi konvergen. Nilai fungsi tersebut adalah hasil akhir
iterasi dan banyak iterasi sampai konvergen.

```text
function map hiter(f$,x0) ...
$x=x0;
$maxiter=0;
$repeat
$  xnew=f$(x);
$  maxiter=maxiter+1;
$  until xnew~=x;
$  x=xnew;
$end;
$return maxiter;
$endfunction
```

Misalnya, berikut adalah iterasi untuk mendapatkan hampiran akar kuadrat 2, cukup cepat,
konvergen pada iterasi ke-5, jika dimulai dari hampiran awal 2.

```text
hiter("(x+2/x)/2",2)
5
```

Karena fungsinya didefinisikan menggunakan "map". maka nilai awalnya dapat berupa vektor.

```text
x=1.5:0.1:10; hasil=hiter("(x+2/x)/2",x); ...
plot2d(x,hasil):
```

Dari gambar di atas terlihat bahwa kekonvergenan iterasinya semakin lambat, untuk nilai awal
semakin besar, namun penambahnnya tidak kontinu. Kita dapat menemukan kapan maksimum
iterasinya bertambah.

```text
hasil[1:10]
[4,  5,  5,  5,  5,  5,  6,  6,  6,  6]
x[nonzeros(differences(hasil))]
[1.5,  2,  3.4,  6.6]
```

maksimum iterasi sampai konvergen meningkat pada saat nilai awalnya 1.5, 2, 3.4, dan 6.6.

Contoh berikutnya adalah metode Newton pada polinomial kompleks berderajat 3.

```text
p &= x^3-1; newton &= x-p/diff(p,x); $newton
```

Selanjutnya didefinisikan fungsi untuk melakukan iterasi (aslinya 10 kali).

```text
function iterasi(f$,x,n=10) ...
$loop 1 to n; x=f$(x); end;
$return x;
$endfunction
```

Kita mulai dengan menentukan titik-titik grid pada bidang kompleksnya.

```text
r=1.5; x=linspace(-r,r,501); Z=x+I*x'; W=iterasi(newton,Z);
```

Berikut adalah akar-akar polinomial di atas.

```text
z=&solve(p)()
[ -0.5+0.866025i,  -0.5-0.866025i,  1+0i  ]
```

Untuk menggambar hasil iterasinya, dihitung jarak dari hasil iterasi ke-10 ke masing-masing
akar, kemudian digunakan untuk menghitung warna yang akan digambar, yang menunjukkan limit
untuk masing-masing nilai awal.

Fungsi plotrgb() menggunakan jendela gambar terkini untuk menggambar warna RGB sebagai
matriks.

```text
C=rgb(max(abs(W-z[1]),1),max(abs(W-z[2]),1),max(abs(W-z[3]),1)); ...
plot2d(none,-r,r,-r,r); plotrgb(C):
```

## Iterasi Simbolik

Seperti sudah dibahas sebelumnya, untuk menghasilkan barisan ekspresi simbolik dengan Maxima
dapat digunakan fungsi makelist().

```text
&powerdisp:true // untuk menampilkan deret pangkat mulai dari suku berpangkat terkecil
                                          true
deret &= makelist(taylor(exp(x),x,0,k),k,1,3); $deret // barisan deret Taylor untuk e^x
```

Untuk mengubah barisan deret tersebut menjadi vektor string di EMT digunakan fungsi
mxm2str(). Selanjutnya, vektor string/ekspresi hasilnya dapat digambar seperti menggambar
vektor eskpresi pada EMT.

```text
plot2d("exp(x)",0,3); // plot fungsi aslinya, e^x
plot2d(mxm2str("deret"),>add,color=4:6): // plot ketiga deret taylor hampiran fungsi tersebut
```

Selain cara di atas dapat juga dengan cara menggunakan indeks pada vektor/list yang
dihasilkan.

```text
$deret[3]
plot2d(["exp(x)",&deret[1],&deret[2],&deret[3]],0,3,color=1:4):
$sum(sin(k*x)/k,k,1,5)
```

Berikut adalah cara menggambar kurva

$$
y=\sin(x) + \dfrac{\sin 3x}{3} + \dfrac{\sin 5x}{5} + \ldots.
$$

```text
plot2d(&sum(sin((2*k+1)*x)/(2*k+1),k,0,20),0,2pi):
```

Hal serupa juga dapat dilakukan dengan menggunakan matriks, misalkan kita akan menggambar
kurva

$$
y = \sum_{k=1}^{100} \dfrac{\sin(kx)}{k},\quad 0\le x\le 2\pi.
$$

```text
x=linspace(0,2pi,1000); k=1:100; y=sum(sin(k*x')/k)'; plot2d(x,y):

```

## Tabel Fungsi

Terdapat cara menarik untuk menghasilkan barisan dengan ekspresi Maxima. Perintah
mxmtable() berguna untuk menampilkan dan menggambar barisan dan menghasilkan barisan sebagai
vektor kolom.

Sebagai contoh berikut adalah barisan turunan ke-n x^x di x=1.

```text
mxmtable("diffat(x^x,x=1,n)","n",1,8,frac=1);
        1 
        2 
        3 
        8 
       10 
       54 
      -42 
      944 

$'sum(k, k, 1, n) = factor(ev(sum(k, k, 1, n),simpsum=true)) // simpsum:menghitung deret secara simbolik
$'sum(1/(3^k+k), k, 0, inf) = factor(ev(sum(1/(3^k+k), k, 0, inf),simpsum=true))
```

Di sini masih gagal, hasilnya tidak dihitung.

```text

$'sum(1/x^2, x, 1, inf)= ev(sum(1/x^2, x, 1, inf),simpsum=true) // ev: menghitung nilai ekspresi
$'sum((-1)^(k-1)/k, k, 1, inf) = factor(ev(sum((-1)^(x-1)/x, x, 1, inf),simpsum=true))
```

Di sini masih gagal, hasilnya tidak dihitung.

```text
$'sum((-1)^k/(2*k-1), k, 1, inf) = factor(ev(sum((-1)^k/(2*k-1), k, 1, inf),simpsum=true))
$ev(sum(1/n!, n, 0, inf),simpsum=true)
```

Di sini masih gagal, hasilnya tidak dihitung, harusnya hasilnya e.

```text
&assume(abs(x)<1); $'sum(a*x^k, k, 0, inf)=ev(sum(a*x^k, k, 0, inf),simpsum=true), &forget(abs(x)<1);
```

Deret geometri tak hingga, dengan asumsi rasional antara -1 dan 1.

```text
$'sum(x^k/k!,k,0,inf)=ev(sum(x^k/k!,k,0,inf),simpsum=true)
$limit(sum(x^k/k!,k,0,n),n,inf)
function d(n) &= sum(1/(k^2-k),k,2,n); $'d(n)=d(n)
$d(10)=ev(d(10),simpsum=true)
$d(100)=ev(d(100),simpsum=true)


```

## Deret Taylor

Deret Taylor suatu fungsi f yang diferensiabel sampai tak hingga di sekitar x=a adalah:

$$
f(x) = \sum_{k=0}^\infty \frac{(x-a)^k f^{(k)}(a)}{k!}.
$$

```text
$'e^x =taylor(exp(x),x,0,10) // deret Taylor e^x di sekitar x=0, sampai suku ke-11
$'log(x)=taylor(log(x),x,1,10)// deret log(x) di sekitar x=1






```

============================================================
PELENGKAP MATERI KALKULUS DENGAN EMT
NIM: 25030630073
============================================================

Catatan: Bagian sebelumnya dipertahankan. Bagian berikut melengkapi
teori, contoh, latihan, dan topik fungsi multivariabel.

## Fungsi dan Komposisi Fungsi: Contoh Tambahan

Fungsi merupakan aturan yang memasangkan setiap anggota domain
dengan tepat satu anggota kodomain. Domain adalah himpunan masukan,
sedangkan range adalah himpunan nilai keluaran yang dihasilkan.

Contoh fungsi aljabar, trigonometri, eksponensial, logaritma,
dan komposisi fungsi.

```text

function fa(x) &= x^2-4*x+3
function ft(x) &= sin(x)+cos(2*x)
function fe(x) &= E^(2*x)
function fl(x) &= log(x+2)
function fc(x) &= fa(ft(x))

$fa(x), $ft(x), $fe(x), $fl(x)

fa(0:5), ft(0:5), fe(0:5), fl(0:5)

plot2d(["fa(x)","ft(x)"],-2,5):

plot2d(["fe(x)","fl(x)"],-1.9,2):

plot2d(["fa(x)","fc(x)"],-2,2):
```

Keterangan:
fa merupakan fungsi polinom kuadrat, ft merupakan fungsi trigonometri,
fe merupakan fungsi eksponensial, dan fl merupakan fungsi logaritma.
Fungsi logaritma fl memiliki syarat x+2>0 atau x>-2.
Komposisi fc(x)=fa(ft(x)) berarti nilai ft(x) dimasukkan ke fungsi fa.

Fungsi dua variabel dapat ditulis dalam bentuk z=f(x,y).
Nilai z bergantung pada dua masukan, yaitu x dan y.

```text

function fxy(x,y) &= x^2+y^2
fxy(1,2), fxy(3,4)
plot3d("x^2+y^2",-2,2,-2,2):
```

Grafik permukaan memperlihatkan nilai fungsi pada berbagai pasangan
(x,y). Untuk f(x,y)=x^2+y^2, permukaannya berbentuk paraboloid terbuka
ke atas dan memiliki nilai minimum 0 di (0,0).

## Limit Fungsi: Limit Satu Sisi dan Kontinuitas

Limit kiri adalah nilai yang didekati f(x) ketika x mendekati a
dari nilai yang lebih kecil. Limit kanan adalah nilai yang didekati
ketika x mendekati a dari nilai yang lebih besar.
Limit dua sisi ada apabila limit kiri dan limit kanan sama.

Contoh fungsi potongan:

$$
f(x)=\begin{cases}x+1,&x<1\\3-x,&x\geq 1.\end{cases}
$$

```text

function map fp(x) ...
$  if x<1 then return x+1
$  else return 3-x
$  endif;
$endfunction

$limit(x+1,x,1,minus)
$limit(3-x,x,1,plus)
plot2d("x+1",-1,1); plot2d("3-x",1,3,>add):
```

Kedua limit satu sisi bernilai 2 sehingga limit dua sisi di x=1 ada.
Kontinuitas di x=a mensyaratkan f(a) terdefinisi, limit f(x) saat
x menuju a ada, dan nilai limit sama dengan f(a).

Contoh limit kiri dan kanan yang tidak sama:

```text
$limit(abs(x)/x,x,0,minus)
$limit(abs(x)/x,x,0,plus)
plot2d("abs(x)/x",-2,2):
```

Karena limit kiri dan kanan berbeda, limit dua sisi di x=0 tidak ada.

## Turunan Fungsi: Aturan dan Aplikasi

Turunan menyatakan laju perubahan sesaat suatu fungsi. Secara geometri,
turunan di suatu titik merupakan gradien garis singgung kurva.
Aturan dasar yang digunakan antara lain:

$$
(x^n)'=nx^{n-1},\quad (u+v)'=u'+v',
$$

$$
(uv)'=u'v+uv',\quad
$$

$$
\left(\frac{u}{v}\right)'=\frac{u'v-uv'}{v^2}.
$$

Aturan rantai:

$$
\frac{d}{dx}f(g(x))=f'(g(x))g'(x).
$$

```text

function q(x) &= x^3-3*x^2-9*x+5
function dq(x) &= diff(q(x),x)
$q(x), $dq(x)
plot2d(["q(x)","dq(x)"],-2,4):

```

Titik kritis dicari dari q'(x)=0. Titik kritis dapat menjadi kandidat
titik maksimum lokal, minimum lokal, atau titik datar.

```text
$solve(diff(q(x),x)=0,x)

```

Contoh aplikasi: posisi benda dinyatakan oleh s(t)=t^3-6t^2+9t.
Kecepatan merupakan turunan pertama posisi dan percepatan turunan
kedua posisi.

```text

function s(t) &= t^3-6*t^2+9*t
function v(t) &= diff(s(t),t)
function a(t) &= diff(v(t),t)
$s(t), $v(t), $a(t)
plot2d(["s(t)","v(t)","a(t)"],0,5):
```

## Integral Tak Tentu

Integral tak tentu adalah keluarga antiturunan suatu fungsi.
Jika F'(x)=f(x), maka:

$$
\int f(x)\,dx=F(x)+C.
$$

Konstanta C muncul karena turunan konstanta sama dengan nol.
Sifat linear:

$$
\int(af(x)+bg(x))\,dx
$$

$$
=a\int f(x)\,dx+b\int g(x)\,dx.
$$

```text

$showev('integrate(3*x^2-4*x+2,x))
$showev('integrate(cos(x)+2*E^x,x))
$showev('integrate(1/x,x))

```

Periksa hasil integral dengan menurunkannya kembali.

```text
$diff(integrate(3*x^2-4*x+2,x),x)

```

Grafik beberapa antiturunan dari f(x)=2x dapat ditampilkan
dengan memilih konstanta integrasi yang berbeda.

```text
plot2d(["x^2","x^2+2","x^2-2"],-3,3):
```

## Integral Tentu dan Aplikasinya

Integral tentu menyatakan akumulasi bersih fungsi pada interval
[a,b]. Secara geometri, integral tentu dapat ditafsirkan sebagai
luas bertanda di antara kurva dan sumbu-x.
Teorema Dasar Kalkulus:

$$
\int_a^b f(x)\,dx=F(b)-F(a),\quad F'(x)=f(x).
$$

```text
function r(x) &= x^2
$showev('integrate(r(x),x,0,3))
plot2d("r(x)",0,3):

```

Contoh aplikasi: luas daerah di bawah y=x^2 pada interval [0,3].
Hasil integralnya adalah 9 satuan luas.

```text

```

Contoh nilai rata-rata fungsi pada [a,b]:

$$
f_{\mathrm{rata-rata}}=\frac{1}{b-a}\int_a^b f(x)\,dx.
$$

```text
$integrate(x^2,x,0,3)/3
```

## Barisan dan Deret: Definisi, Limit, dan Kekonvergenan

Barisan adalah susunan bilangan yang mengikuti aturan tertentu,
ditulis (a_n). Barisan konvergen apabila limit a_n saat n menuju
tak hingga ada dan bernilai hingga.
Deret adalah penjumlahan suku-suku barisan:

$$
\sum_{n=1}^{\infty}a_n.
$$

Deret tak hingga konvergen jika barisan jumlah parsialnya konvergen.

Contoh barisan a_n=1/n yang konvergen ke 0.

```text

n=1:100
a=1/n
plot2d(n,a):
$limit(1/n,n,inf)
```

Contoh barisan b_n=(1/2)^n yang konvergen ke 0.

```text
n=0:30
b=(1/2)^n
plot2d(n,b):
$limit((1/2)^n,n,inf)
```

Deret geometri tak hingga memiliki jumlah a/(1-r) jika |r|<1.
Jika |r|>=1, deret geometri tidak konvergen.

```text

$'sum((1/2)^k,k,0,n)=ev(sum((1/2)^k,k,0,n),simpsum=true)
$limit(sum((1/2)^k,k,0,n),n,inf)

```

Deret harmonik sum(1/n) divergen, sedangkan deret sum(1/n^2)
konvergen. Suku menuju nol merupakan syarat perlu, tetapi bukan
syarat cukup bagi kekonvergenan deret.

```text

$limit(1/n,n,inf)
$sum(1/n^2,n,1,inf)

```

Visualisasi jumlah parsial deret geometri:

```text
n=0:20; S=2*(1-(1/2)^(n+1)); plot2d(n,S):
```

Aplikasi barisan dapat dijumpai pada pertumbuhan populasi, bunga
majemuk, peluruhan, dan proses iterasi numerik.

## Fungsi Multivariabel

Fungsi multivariabel memiliki dua atau lebih variabel bebas.
Untuk dua variabel, bentuk umumnya z=f(x,y). Grafiknya berupa
permukaan di ruang tiga dimensi.
Turunan parsial terhadap x diperoleh dengan menganggap y konstan,
sedangkan turunan parsial terhadap y diperoleh dengan menganggap
x konstan.

```text

function F(x,y) &= x^2+3*x*y+2*y^2
$F(x,y)
$diff(F(x,y),x)
$diff(F(x,y),y)

```

Turunan parsial kedua:

```text
$diff(F(x,y),x,2)
$diff(F(x,y),x,y)
$diff(F(x,y),y,2)

```

Grafik permukaan fungsi:

```text
plot3d("x^2+3*x*y+2*y^2",-3,3,-3,3):
```

Gradien merupakan vektor turunan parsial pertama:

$$
\nabla f(x,y)=\left(f_x(x,y),f_y(x,y)\right).
$$

Gradien menunjukkan arah kenaikan tercepat fungsi.

```text

$'gradF=[diff(F(x,y),x),diff(F(x,y),y)]

```

Integral lipat dua menghitung akumulasi fungsi pada suatu daerah.
Pada daerah persegi panjang, contoh berikut dapat dihitung bertahap:

$$
\int_0^1\int_0^2 (x+y)\,dy\,dx.
$$

```text

$integrate(integrate(x+y,y,0,2),x,0,1)

```

Aplikasi fungsi multivariabel antara lain menentukan suhu pada
bidang, ketinggian permukaan, luas/volume, serta optimasi dengan
lebih dari satu variabel.

## Latihan Akhir

1. Definisikan lima fungsi dengan tipe berbeda, hitung nilainya,
dan gambarkan grafiknya.
2. Tentukan limit kiri, kanan, dan dua sisi untuk fungsi potongan.
3. Tentukan turunan lima fungsi dan bandingkan grafik fungsi dengan
grafik turunannya.
4. Hitung integral tak tentu dan tentu dari fungsi polinom,
trigonometri, dan eksponensial.
5. Tentukan limit barisan dan periksa kekonvergenan beberapa deret.
6. Untuk f(x,y)=x^2+xy+y^2, hitung turunan parsial, gradien,
dan integral lipat dua pada daerah persegi panjang.

Akhir pelengkap materi.
