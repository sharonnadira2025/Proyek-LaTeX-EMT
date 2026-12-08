# Menggambar Grafik 3D dengan EMT
**NIM: 25030630073**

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
