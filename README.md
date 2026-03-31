1. RGB ke Grayscale

Teori:
Konversi citra RGB menjadi grayscale dilakukan dengan menggabungkan tiga komponen warna (R, G, B) menjadi satu nilai intensitas keabuan (0–255).

Penjelasan kode:
Pada program, fungsi cv2.cvtColor() digunakan untuk mengubah citra berwarna menjadi grayscale secara otomatis.

2. Grayscale ke Biner

Teori:
Konversi grayscale ke biner dilakukan dengan metode threshold, yaitu membandingkan nilai pixel dengan nilai ambang tertentu.

Penjelasan kode:
Digunakan fungsi cv2.threshold() untuk mengubah pixel menjadi 0 (hitam) atau 255 (putih).

3. Grayscale ke m-bit

Teori:
Proses ini mengurangi jumlah level keabuan dari 256 menjadi 2^m, sehingga detail gambar menjadi lebih sederhana.

Penjelasan kode:
Dilakukan dengan membagi nilai pixel ke dalam interval tertentu menggunakan operasi pembagian dan pembulatan.

4. Brightness

Teori:
Brightness adalah proses penambahan nilai intensitas pixel untuk membuat gambar lebih terang.

Penjelasan kode:
Menggunakan cv2.convertScaleAbs() dengan parameter beta untuk menambah nilai pixel.

5. Contrast

Teori:
Contrast adalah proses memperbesar perbedaan antara pixel terang dan gelap.

Penjelasan kode:
Menggunakan parameter alpha pada cv2.convertScaleAbs() untuk mengalikan nilai pixel.

6. Grayscale ke Histogram

Teori:
Histogram menunjukkan distribusi intensitas pixel dalam citra grayscale.

Penjelasan kode:
Fungsi cv2.calcHist() digunakan untuk menghitung jumlah pixel pada setiap tingkat keabuan.

7. Histogram Equalization

Teori:
Histogram equalization adalah teknik untuk meratakan distribusi histogram agar kontras gambar meningkat.

Penjelasan kode:
Menggunakan cv2.equalizeHist() untuk mendistribusikan ulang intensitas pixel.




Proses pada teori di kelas dan implementasi pada kode di Google Colab pada dasarnya sama karena menggunakan konsep yang identik dalam pengolahan citra. Perbedaannya terletak pada implementasi, dimana pada teori dilakukan secara manual menggunakan rumus matematika, sedangkan pada kode digunakan library OpenCV yang telah mengotomatisasi proses tersebut sehingga lebih cepat dan efisien.
