**soal 1.**
let a = 15;
let b = 4;
console.log(a % b);
Apa hasilnya, dan kenapa?
Jawaban: 3
Alasan: Modulus mengembalikan sisa dari operasi pembagian.Ketika 15 dibagi 4, perkalian 4 terdekat yang tidak melebihi 15 adalah 4 x 3 =12. Selisih antara 15 dan 12 adalah 3, yang merupakan sisa pembagiannya.

**soal 2.**
Jawaban (kode): n % 2 == 0
Alasan (kenapa logikanya begitu): Jika sisa bagi adalah 0, perbandingan 0 == 0 menghasilkan true (bilangan genap).

Jika sisa bagi bukan 0 (yaitu 1), perbandingan 1 == 0 menghasilkan false (bilangan ganjil).

**soal 3.**
let saldo = 50000;
saldo -= 15000;
saldo += 5000;
console.log(saldo);
Apa hasil akhir saldo ?
Tulis juga proses hitungnya langkah demi langkah.
Jawaban: 40000
Alasan / langkah hitung: 50000 - 15000 = 35000 trus ditambah lagi 5000 jadi 35000 + 5000 = 40000.

**soal 4.**
console.log(10 == "10"); true, karena string 10 di ubah menjadi number 10
console.log(10 === "10"); false, karena tipe data nya berbeda yg satu tipe number dan yg satunya lagi tipe string.
console.log(0 == false); true, karena ini perbandingan nya menjadi 0 == 0 makanya hasil nya true.
console.log(null === undefined); false, karena tipe data nya gak sama makanya hasilnya false.

**soal 5.**
jawaban: karena perilaku lebih mudah di prediksi. dan Operator === jauh lebih aman karena tidak melakukan pengubahan tipe data otomatis.

**soal 6.**
let hafalanSelesai = true;
let ujianLisan = false;
console.log(hafalanSelesai && ujianLisan);
console.log(hafalanSelesai || ujianLisan);
console.log(!ujianLisan);
Isi hasil tiap baris, dan jelaskan kenapa && dan || bisa menghasilkan nilai yang berbeda dari input yang sama.
Jawaban baris 1: false — Alasan: karena AND: semua kondisi harus true console.log(hafalanSelesai && ujianLisan); Output: false, Karena ujianLisan masih false, hasilnya false.
Jawaban baris 2: true — Alasan: karena OR: cukup satu kondisi yang true console.log(hafalanSelesai || ujianLisan); Output: true,Karena hafalanSelesai bernilai true, hasilnya true.
Jawaban baris 3: true — Alasan: karena nilai nya dibalik.

<!-- tugas 2 -->

**soal 1.**
let biayaPokok = 150000;
let anakAlumni = true;
let biayaAkhir = biayaPokok;
console.log(biayaAkhir) output = 100000;

alassan milih: karena merupakan bentuk ringkas dari biayaAkhir = biayaAkhir - 50000. Operator ini membuat kode lebih singkat, bersih, dan mempermudah pengubahan nilai variabel berdasarkan nilai lamanya secara langsung.

**soal 2**
let usia = 13;
let punyaKTPKK = true;

let lolosVerifikasi = usia >= 12 && punyaKTPKK;
console.log("Lolos Verifikasi:", lolosVerifikasi);

alasan memilih: Menggunakan && (AND) karena aturan mewajibkan kedua syarat dipenuhi secara bersamaan (usia minimal 12 tahun DAN sudah punya KTP/KK).

**soal 3**
let dariLuarKota = false;
let jalurBeasiswa = true;

let wajibFormTambahan = dariLuarKota || jalurBeasiswa;
console.log("Wajib Form Tambahan:", wajibFormTambahan);

alasan memilih: Menggunakan || (OR) karena aturan menyatakan jika salah satu dari kondisi tersebut terpenuhi (luar kota ATAU beasiswa), calon santri sudah wajib mengisi form tambahan.

**soal 4**
let formSudahDiisi = false;

let siapDiproses = lolosVerifikasi && (!wajibFormTambahan || formSudahDiisi);
console.log("Siap Diproses:", siapDiproses);

penjelasan: Bagian di dalam tanda kurung (!wajibFormTambahan || formSudahDiisi) dievaluasi terlebih dahulu.

Di dalam tanda kurung, operator ! dievaluasi pertama untuk membalikkan nilai wajibFormTambahan, lalu di-OR (||) kan dengan formSudahDiisi.

Terakhir, hasil dari dalam tanda kurung digabungkan dengan lolosVerifikasi menggunakan operator &&.

Penggunaan tanda kurung () memastikan logika kelompok syarat form tambahan dievaluasi sebagai satu kesatuan sebelum digabungkan dengan syarat utama verifikasi.

** TUGAS TANTANGAN TAMBAHAN **

** REFLEKSI **

1. yg lumayan paham bagian aritmatika dan yg masih bingung bagian logika, karena saya bingung dalam penulisan dan pegurutan nya.

2. Iya, agsk keliru di Tugas 2.4 jika tidak memakai tanda kurung (), karena lupa kalau && diproses lebih dulu daripada ||.

3. 2,5 / 5.

4. mungkin yg akan saya tanyakan bagian operator logika.
