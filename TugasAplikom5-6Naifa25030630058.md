* MENGGAMBAR GRAFIK 2D DENGAN EULER MATH TOOLBOX (EMT)
  Nama Mahasiswa : Naifa Calya Ramadhani
  NIM            : 25030630058
  Program Studi  : Matematika E

* Cakupan Materi dalam Catatan Ini
  // Catatan praktikum ini disusun secara sistematis menyerupai lembar kerja notebook Euler Math Toolbox (EMT)
  // untuk mencakup seluruh kompetensi dasar hingga tingkat lanjut dalam visualisasi grafik dua dimensi:
  // - Bab 1: Plot Dasar, Jendela Grafik, dan Aspek Plot
  // - Bab 2: Menggambar Grafik Fungsi Satu Variabel
  // - Bab 3: Menggambar Beberapa Kurva dalam Satu Bidang
  // - Bab 4: Gaya Kurva, Label Teks, Unicode, LaTeX, dan Legend

* BAB 1: Plot Dasar, Jendela Grafik, dan Aspek Plot
  // Euler Math Toolbox (EMT) menyediakan lingkungan visualisasi dua dimensi yang fleksibel.
  // Sistem grafis EMT membedakan dua jenis sistem koordinat:
  // 1. Koordinat Layar (Screen Coordinates): Selalu bernilai 0 hingga 1024 pada sumbu mendatar dan tegak.
  // 2. Koordinat Plot (Plot Coordinates): Koordinat matematis tempat kurva digambar, diatur via setplot(xmin, xmax, ymin, ymax).

* 1.1 Perintah Dasar Layar dan Penahanan Grafik (hold)
  // Secara default, setiap pemanggilan perintah plot() akan menghapus isi jendela grafik sebelumnya.
  // Gunakan perintah hold on sebelum menggambar dan akhiri dengan hold off.
  // Akhiri perintah dengan tanda titik dua (:) atau panggil insimg() untuk menyisipkan gambar ke notebook.

>clg; // membersihkan layar grafik
>window(0, 0, 1024, 1024); // menggunakan seluruh area jendela
>setplot(0, 1, 0, 1); // menetapkan koordinat plot [0,1] x [0,1]
>hold on; // memulai mode penimpaan grafik
>n=100; X=random(n,2); Y=random(n,2); // membangkitkan 100 segmen acak
>colors=rgb(random(n), random(n), random(n)); // warna RGB acak
>loop 1 to n; color(colors[#]); plot(X[#], Y[#]); end;
>hold off; // mengakhiri mode penimpaan
>insimg; // menyisipkan gambar ke notebook
>reset;

* 1.2 Membuat Grafik Sisipan (Inset Plot)
  // Menyisipkan grafik kecil (inset) di dalam grafik utama dengan menyimpan jendela awal via ow=window(),
  // lalu mendefinisikan jendela baru yang lebih kecil dengan window(x1, y1, x2, y2).
  // Perintah barclear() digunakan untuk membersihkan latar belakang kotak inset sebelum menggambar kurva.

>plot2d("x^3 - x"); // grafik utama
>xw=200; yw=100; ww=300; hw=300;
>ow=window(); // menyimpan jendela awal
>window(xw, yw, xw+ww, yw+hw); // mengatur jendela inset
>hold on;
>barclear(xw-50, yw-10, ww+60, hw+60); // membersihkan area inset
>plot2d("x^4 - x", grid=6):
>hold off;
>window(ow); // mengembalikan jendela penuh

* 1.3 Mengatur Rasio Aspek Plot (aspect)
  // Plot default EMT menggunakan jendela berbentuk persegi (rasio 1:1).
  // Rasio lebar terhadap tinggi dapat diubah dengan fungsi aspect(rasio) dan dikembalikan dengan aspect().

>aspect(2); // rasio lebar : tinggi = 2 : 1
>plot2d(["sin(x)", "cos(x)"], 0, 2*pi):
>aspect(); // mengembalikan rasio aspek default
>reset;

* 1.4 Membagi Jendela Menjadi Beberapa Sub-Plot (figure)
  // Menampilkan beberapa grafik terpisah dalam bentuk kisi baris dan kolom dengan figure(baris, kolom).
  // Setiap sel diaktifkan dengan figure(indeks) dan ditutup dengan figure(0) untuk kembali ke jendela tunggal.

>reset;
>figure(2, 2); // membagi kanvas menjadi 2 baris x 2 kolom
>for n=1 to 4
$  figure(n);
$  plot2d("x^"+n, title="y = x^"+n);
$end;
>figure(0):

* 1.5 Memilih Gaya Kisi-Kisi (grid) dan Mengatur Ruang Label
  // Parameter grid=k mengatur tampilan garis kisi-kisi, sumbu koordinat, serta posisi angka penanda (ticks).
  // Parameter smaller=n memberikan ruang margin kiri tambahan agar label sumbu-y yang lebar tidak terpotong.

>figure(3, 3);
>for k=1:9; figure(k); plot2d("x^3 - x", -2, 1, grid=k); end;
>figure(0):
>// Memberikan ruang tambahan untuk label sumbu-y yang besar:
>plot2d("gamma(x)", 1, 10, yl="Nilai Gamma", smaller=6, <vertical):

* BAB 2: Menggambar Grafik Fungsi Satu Variabel
  // Perintah utama untuk visualisasi dua dimensi di EMT adalah plot2d().
  // Secara bawaan, plot2d() menggunakan rentang sumbu mendatar a = -2 hingga b = 2.

* 2.1 Metode 1: Fungsi dalam Bentuk Ekspresi Langsung
  // Menuliskan rumus matematika dalam variabel x secara langsung di dalam tanda petik ganda pada argumen pertama plot2d().
  // Jika suatu fungsi tidak terdefinisi pada sebagian interval (menghasilkan NAN), plot2d() melewatinya secara otomatis.

>plot2d("x^2"): // rentang default [-2, 2]
>plot2d("x^3 - 3*x + 1", -2.5, 2.5): // rentang x in [-2.5, 2.5]
>plot2d("sin(x)", -2*pi, 2*pi): // interval [-2pi, 2pi]
>plot2d("x^x", r=1.2, cx=1, cy=1):
>plot2d("log(x)", -0.1, 2):

* 2.2 Metode 2: Rumus Disimpan dalam Variabel Ekspresi
  // Menyimpan rumus ke dalam variabel bertipe string menggunakan operator penugasan := untuk penggunaan berulang.

>expr := "sin(x) * exp(-0.2*x)";
>plot2d(expr, 0, 15):
>// Menggunakan variabel ekspresi untuk integrasi numerik:
>plot2d("integrate(\"sin(t)*exp(-t^2)\", 0, x)", 0, 2):

* 2.3 Metode 3: Fungsi Didefinisikan sebagai Fungsi Numerik
  // Mendefinisikan fungsi numerik menggunakan blok function ... endfunction atau definisi satu baris.
  // Jika memiliki parameter tambahan selain x, teruskan menggunakan titik koma (;) atau koleksi panggilan {{"f", nilai}}.

>function f(x)
$  return x^2 * cos(x);
$endfunction
>plot2d("f", -6, 6):
>// Contoh fungsi sepotong-sepotong (piecewise) dengan kata kunci map:
>function map g_piece(x)
$  if x > 0 then return x^3
$  else return x^2
$  endif
$endfunction
>plot2d("g_piece", -1.5, 1.5):
>function fparam(x, a) := x^2/a + a*x^2 - x;
>plot2d("fparam", 0, 1; 0.3): // memplot dengan a = 0.3
>plot2d({{"fparam", 0.2}}, 0, 1): // memplot dengan koleksi panggilan a = 0.2

* 2.4 Metode 4: Fungsi Didefinisikan sebagai Fungsi Simbolik
  // Fungsi simbolik Maxima didefinisikan menggunakan operator &= (evaluasi langsung) atau &:= (evaluasi tertunda).
  // Pada plot2d(), cukup tuliskan nama fungsi simbolik tanpa tanda petik.

>function g(x) &= diff(x^4 - 4*x^2 + 2, x)
>plot2d(g, -2.5, 2.5):
>// Memplot fungsi asli beserta turunan pertamanya:
>expr &= exp(-5.6*x^2)/5.6;
>plot2d(expr, -2, 2, thickness=2);
>plot2d(&diff(expr, x), >add, style="--", color=red):

* BAB 3: Menggambar Beberapa Kurva dalam Satu Bidang
  // Membandingkan perilaku beberapa fungsi sekaligus, mencari titik potong, atau mengamati keluarga kurva.

* 3.1 Menggambar Beberapa Kurva Sekaligus dengan Vektor Baris
  // Beberapa ekspresi fungsi dimasukkan bersamaan ke dalam plot2d() sebagai satu vektor baris ["f1", "f2", "f3"].

>plot2d(["sin(x)", "cos(x)", "0.5*x"], -pi, pi, ...
>  color=[blue, red, green], style=["-", "--", "-."], thickness=[2, 2, 1]):

* 3.2 Menumpuk Kurva dan Titik dengan Parameter >add
  // Memanggil plot2d() secara berurutan dengan menambahkan opsi >add (atau add=true) pada pemanggilan berikutnya.

>plot2d("x^2", -2, 2, color=blue, thickness=2);
>plot2d("2*x + 1", color=red, style="--", >add);
>plot2d("-x^2 + 3", color=darkgreen, style="-.", >add):
>// Menandai titik potong cos(x) = x menggunakan solve() dan >points:
>plot2d(["cos(x)", "x"], r=1.1, cx=0.5, cy=0.5, color=[black, blue]);
>x0 = solve("cos(x) - x", 1);
>plot2d(x0, x0, >points, style="o#", color=red, >add, title="Titik Potong cos(x) = x"):

* 3.3 Sekumpulan Kurva dengan Satu Perintah plot2d (Bahasa Matriks)
  // Operasi antara vektor kolom M x 1 dan vektor baris 1 x N menghasilkan matriks M x N.
  // Saat matriks diberikan ke plot2d(), setiap baris otomatis digambar sebagai satu kurva terpisah.

>a := [0.5; 1; 1.5; 2; 2.5]; // vektor kolom 5x1
>x := linspace(-2, 2, 200);   // vektor baris 1x200
>plot2d(x, a * x^2, color=1:5, title="Keluarga Parabola y = a*x^2"):
>// Contoh lain: Polinomial Bernstein derajat 10
>n := 10; k := (0:n)';
>t := linspace(0, 1, 300);
>y := bin(n, k) * t^k * (1 - t)^(n - k);
>plot2d(t, y, color=1:11, title="Basis Polinomial Bernstein"):
>// Membangkitkan daftar ekspresi simbolik Maxima dengan makelist() dan mxm2str():
>v &= makelist(binomial(10, i)*x^i*(1-x)^(10-i), i, 0, 10);
>plot2d(mxm2str(v), 0, 1, color=getspectral((0:10)/10)):

* BAB 4: Gaya Kurva, Label Teks, LaTeX, dan Legend
  // Penyesuaian visual mulai dari tipe garis, skema warna RGB, penempatan label koordinat, kotak legenda, hingga sumbu manual.

* 4.1 Pengaturan Gaya Garis, Titik, Ketebalan, dan Warna
  // Gaya garis (style): "-", "--", ":", "-.", ".-.", "->".
  // Gaya titik (marker): "[]", "<>", "o", ".", "+", "*", atau akhiran # (misal "o#").
  // Warna (color): indeks 0..15, konstanta nama warna, rgb(r, g, b), atau getspectral(v).

>aspect(1.5);
>plot2d("exp(-x)*sin(5*x)", 0, 4, color=purple, style="--", thickness=3):
>// Menampilkan palet 16 warna default EMT:
>aspect(2); columnsplot(ones(1,16), lab=0:15, grid=0, color=0:15):
>aspect();

* 4.2 Judul Grafik, Label Sumbu, Anotasi label(), dan labelbox()
  // Judul utama ditambahkan dengan parameter title, label sumbu dengan xl dan yl.
  // Fungsi label("teks", x, y, pos=...) menempatkan teks di koordinat tertentu, labelbox() membuat legenda.

>plot2d(["sin(x)", "cos(x)"], 0, 2*pi, color=[blue, red], ...
>  style=["-", "--"], thickness=2, ...
>  xl="Sudut (radian)", yl="Nilai Fungsi", title="Grafik Trigonometri");
>label("y = sin(x)", 1.6, 0.9, color=blue, pos="cl");
>label("y = cos(x)", 3.1, -0.9, color=red, pos="lc");
>labelbox(["Sinus", "Kosinus"], styles=["-", "--"], ...
>  colors=[blue, red], x=0.82, y=0.9):
>// Kotak teks bebas dengan textbox():
>plot2d("exp(-x)*sin(2*pi*x)", 0, 2*pi);
>textbox("Osilasi Teredam: f(x) = exp(-x) sin(2 pi x)", w=0.75):

* 4.3 Menggunakan Karakter Unicode dan Formula LaTeX
  // String di EMT mendukung entitas Unicode (diawali huruf u sebelum tanda kutip, misal u"&pi;") serta formula LaTeX.

>plot2d("sinc(x)", 0, 2*pi, grid=4, <ticks, ...
>  title=u"Fungsi x &rarr; sinc(x)", xl=u"&phi;", yl=u"f(&phi;)");
>ygrid(-0.2:0.2:1, grid=6);
>xgrid([0, pi, 2*pi], <ticks, grid=6);
>xtick([0, pi, 2*pi], ["0", u"&pi;", u"2&pi;"]):

* 4.4 Kustomisasi Sumbu Manual dengan xaxis() dan yaxis()
  // Mematikan grid dan bingkai bawaan menggunakan <grid dan <frame, lalu menggambar sumbu berpanah via xaxis() dan yaxis().

>plot2d("x^3 - x", -2, 2, <grid, <frame, thickness=2, color=navy);
>xaxis(0, xx=-2:1:2, style="->");
>yaxis(0, yy=-5:1:5, style="->");
>label("x", 1.9, -0.4); label("y", 0.15, 5.5):