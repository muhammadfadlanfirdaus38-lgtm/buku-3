
<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>PLAGIARISM - E-Book Digital</title>

<!-- Bootstrap 5 -->
<link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">

<!-- Google Fonts -->
<link href="https://fonts.googleapis.com/css2?family=Montserrat:wght@400;500;600;700;800;900&family=Playfair+Display:wght@700;800&display=swap" rel="stylesheet">

<style>
:root {
  --red: #e32636;
  --dark: #111111;
  --paper: #fffefa;
}

* { box-sizing: border-box; }

body {
  margin: 0;
  background: #171717;
  color: #fff;
  font-family: 'Montserrat', sans-serif;
  min-height: 100vh;
}

.navbar {
  background: #090909;
  border-bottom: 2px solid var(--red);
}

.brand {
  font-weight: 900;
  letter-spacing: 2px;
}

.brand span { color: var(--red); }

.book-area {
  min-height: 80vh;
  display: flex;
  justify-content: center;
  align-items: center;
  padding: 30px 15px;
  perspective: 1800px;
}

.book {
  width: 100%;
  max-width: 760px;
  min-height: 570px;
  position: relative;
  transform-style: preserve-3d;
}

.page {
  width: 100%;
  min-height: 570px;
  padding: 55px 65px;
  background: var(--paper);
  color: #222;
  border-radius: 5px 15px 15px 5px;
  box-shadow: 0 15px 50px rgba(0,0,0,.5);
  display: none;
  position: relative;
  animation: appear .45s ease;
  overflow: hidden;
}

.page.active { display: block; }

@keyframes appear {
  from { opacity: .3; transform: rotateY(-8deg); }
  to { opacity: 1; transform: rotateY(0); }
}

.page::before {
  content: "";
  position: absolute;
  left: 0;
  top: 0;
  height: 100%;
  width: 7px;
  background: var(--red);
}

.page h2 {
  font-weight: 900;
  color: #151515;
  font-size: 27px;
  margin-bottom: 20px;
  text-transform: uppercase;
}

.page h3 {
  font-weight: 800;
  color: var(--red);
  font-size: 19px;
  margin-top: 20px;
}

.page p, .page li {
  font-size: 14px;
  line-height: 1.9;
  color: #444;
  text-align: justify;
}

.page ul { padding-left: 22px; }

.page-number {
  position: absolute;
  bottom: 22px;
  right: 35px;
  color: #999;
  font-size: 12px;
}

.page-label {
  font-size: 11px;
  color: var(--red);
  letter-spacing: 3px;
  font-weight: 800;
  margin-bottom: 15px;
}

.cover {
  background: #101010;
  color: white;
  text-align: center;
  display: none;
  justify-content: center;
  align-items: center;
  flex-direction: column;
  border: 8px solid #222;
}

.cover.active { display: flex; }

.cover::before { background: var(--red); width: 12px; }

.cover .small-title {
  letter-spacing: 7px;
  color: #ccc;
  font-size: 13px;
  font-weight: 700;
}

.cover h1 {
  font-size: clamp(42px, 9vw, 76px);
  font-weight: 900;
  letter-spacing: 4px;
  color: white;
  margin: 25px 0 10px;
}

.cover h1 span { color: var(--red); }

.cover .subtitle {
  font-family: 'Playfair Display', serif;
  font-size: 19px;
  color: #ddd;
  max-width: 420px;
  line-height: 1.5;
}

.cover .author {
  margin-top: 55px;
  border-top: 2px solid var(--red);
  padding-top: 18px;
  font-size: 14px;
  font-weight: 700;
  letter-spacing: 1px;
}

.cover .year {
  margin-top: 30px;
  color: #999;
  font-size: 12px;
  letter-spacing: 4px;
}

.poster {
  background: #101010;
  color: white;
  text-align: center;
  display: none;
  justify-content: center;
  flex-direction: column;
  align-items: center;
}

.poster.active { display: flex; }

.poster::before { background: var(--red); }

.poster .poster-top {
  color: var(--red);
  letter-spacing: 5px;
  font-size: 12px;
  font-weight: 900;
}

.poster h2 {
  color: white;
  font-size: 43px;
  margin: 20px 0;
}

.poster h2 span { color: var(--red); }

.poster .line {
  width: 100px;
  height: 5px;
  background: var(--red);
  margin: 5px auto 25px;
}

.poster .poster-name {
  font-size: 23px;
  font-weight: 900;
  color: white;
}

.poster .poster-info {
  color: #ccc;
  text-align: center;
  line-height: 2;
  font-size: 14px;
}

.poster .poster-quote {
  font-family: 'Playfair Display', serif;
  color: #eee;
  font-size: 17px;
  margin-top: 35px;
  max-width: 420px;
}

.controls {
  text-align: center;
  padding: 15px;
}

.btn-red {
  background: var(--red);
  border: none;
  color: white;
  padding: 12px 25px;
  font-weight: 700;
  border-radius: 30px;
}

.btn-red:hover {
  background: #bd1728;
  color: white;
}

.btn-outline-light {
  border-radius: 30px;
  padding: 11px 23px;
}

.progress {
  max-width: 350px;
  height: 5px;
  margin: 15px auto;
  background: #444;
}

.progress-bar { background: var(--red); }

.footer {
  text-align: center;
  padding: 20px;
  color: #999;
  font-size: 12px;
}

@media(max-width:600px) {
  .book-area { padding: 15px 10px; }
  .book { min-height: 650px; }
  .page {
    min-height: 650px;
    padding: 40px 25px;
  }
  .page h2 { font-size: 23px; }
  .page p, .page li { font-size: 12px; line-height: 1.8; }
  .poster h2 { font-size: 35px; }
  .poster .poster-name { font-size: 19px; }
}

@media print {
  body { background: white; }
  .navbar, .controls, .footer { display: none !important; }
  .book-area { display: block; padding: 0; }
  .book { max-width: 100%; }
  .page {
    display: block !important;
    box-shadow: none;
    page-break-after: always;
    min-height: 95vh;
    border-radius: 0;
  }
}
</style>
</head>

<body>

<!-- NAVBAR -->
<nav class="navbar navbar-dark">
  <div class="container">
    <a class="navbar-brand brand" href="#">
      PLAGI<span>ARISM.</span>
    </a>
    <span class="text-white-50 small">DIGITAL E-BOOK 2026</span>
  </div>
</nav>

<!-- BOOK -->
<div class="book-area">
<div class="book" id="book">

<!-- PAGE 1: COVER -->
<section class="page cover active">
  <div class="small-title">DIGITAL LITERACY BOOK</div>
  <h1>PLAGI<span>ARISM</span></h1>
  <div class="subtitle">
    Memahami dan Menghindari Plagiarisme di Era Digital
  </div>
  <div class="author">
    DISUSUN OLEH<br>
    MUHAMAD FADLAN FIRDAUS
  </div>
  <div class="year">BISNIS DIGITAL • 2026</div>
  <div class="page-number text-white-50">01</div>
</section>

<!-- PAGE 2: POSTER IDENTITAS -->
<section class="page poster">
  <div class="poster-top">AUTHOR PROFILE • 2026</div>
  <h2>ABOUT <span>THE AUTHOR</span></h2>
  <div class="line"></div>
  <div class="poster-name">MUHAMAD FADLAN FIRDAUS</div>
  <div class="poster-info mt-3">
    NIM: 2021912026030<br>
    PROGRAM STUDI: BISNIS DIGITAL<br>
    E-BOOK: LITERASI DIGITAL<br>
    TAHUN: 2026
  </div>
  <div class="poster-quote">
    "Kejujuran adalah dasar dari setiap karya yang bermakna."
  </div>
  <div class="page-number text-white-50">02</div>
</section>

<!-- PAGE 3: KATA PENGANTAR -->
<section class="page">
  <div class="page-label">INTRODUCTION</div>
  <h2>Kata Pengantar</h2>
  <p>
    Puji syukur ke hadirat Tuhan Yang Maha Esa karena atas rahmat dan karunia-Nya,
    e-book yang berjudul "Plagiarism: Memahami dan Menghindari Plagiarisme di Era
    Digital" dapat diselesaikan dengan baik.
  </p>
  <p>
    Buku ini dibuat untuk memberikan pemahaman mengenai plagiarisme yang sering
    terjadi dalam dunia pendidikan maupun lingkungan digital. Perkembangan teknologi
    membuat informasi semakin mudah ditemukan, tetapi kemudahan tersebut juga dapat
    mendorong seseorang untuk mengambil karya orang lain tanpa mencantumkan sumbernya.
  </p>
  <p>
    Dalam buku ini dibahas pengertian plagiarisme, jenis-jenisnya, penyebab, dampak,
    serta cara menghindarinya. Selain itu, terdapat pembahasan mengenai pentingnya
    sitasi, daftar pustaka, dan penggunaan kecerdasan buatan atau AI secara bijak.
  </p>
  <p>
    Penulis berharap e-book ini dapat menambah wawasan pembaca dan meningkatkan
    kesadaran tentang pentingnya kejujuran akademik.
  </p>
  <p>
    Semoga buku ini memberikan manfaat bagi para pembaca.
  </p>
  <p class="fw-bold text-end mt-4">Penulis,<br>Muhamad Fadlan Firdaus</p>
  <div class="page-number">03</div>
</section>

<!-- PAGE 4: DAFTAR ISI -->
<section class="page">
  <div class="page-label">BOOK CONTENT</div>
  <h2>Daftar Isi</h2>
  <ul class="list-group list-group-flush">
    <li class="list-group-item">01. Sampul Buku</li>
    <li class="list-group-item">02. Identitas Penulis</li>
    <li class="list-group-item">03. Kata Pengantar</li>
    <li class="list-group-item">04. Daftar Isi</li>
    <li class="list-group-item">05. Pengertian Plagiarisme</li>
    <li class="list-group-item">06. Jenis dan Penyebab Plagiarisme</li>
    <li class="list-group-item">07. Dampak dan Cara Menghindari Plagiarisme</li>
    <li class="list-group-item">08. Sitasi, Daftar Pustaka, dan AI</li>
    <li class="list-group-item">09. Kejujuran Akademik dan Kesimpulan</li>
    <li class="list-group-item">10. Daftar Pustaka</li>
  </ul>
  <div class="page-number">04</div>
</section>

<!-- PAGE 5: PENGERTIAN -->
<section class="page">
  <div class="page-label">CHAPTER 01</div>
  <h2>Pengertian dan Pentingnya Memahami Plagiarisme</h2>
  <h3>Apa Itu Plagiarisme?</h3>
  <p>
    Plagiarisme atau plagiarism adalah tindakan mengambil atau menggunakan ide,
    tulisan, pendapat, maupun karya orang lain tanpa mencantumkan sumber atau
    memberikan pengakuan kepada pemilik aslinya. Secara sederhana, plagiarisme
    sering disebut sebagai tindakan menjiplak atau mengakui karya orang lain
    sebagai hasil karya sendiri.
  </p>
  <p>
    Plagiarisme sering ditemukan dalam dunia pendidikan, terutama ketika mahasiswa
    mengerjakan tugas, membuat makalah, menyusun artikel, maupun menulis karya ilmiah.
    Contohnya adalah menyalin tulisan dari internet kemudian mengumpulkannya sebagai
    tugas pribadi tanpa mencantumkan sumber.
  </p>
  <p>
    Di era digital, informasi sangat mudah diperoleh melalui internet. Mahasiswa
    dapat mengakses buku, jurnal, artikel, dan berbagai referensi lainnya. Namun,
    kemudahan tersebut juga dapat meningkatkan risiko plagiarisme jika informasi
    digunakan tanpa tanggung jawab.
  </p>
  <p>
    Memahami plagiarisme sangat penting karena setiap karya memiliki nilai pemikiran,
    kreativitas, waktu, dan usaha dari pembuatnya. Oleh karena itu, mahasiswa perlu
    membiasakan diri menulis menggunakan pemikiran sendiri dan menghargai karya orang lain.
  </p>
  <div class="page-number">05</div>
</section>

<!-- PAGE 6: JENIS -->
<section class="page">
  <div class="page-label">CHAPTER 02</div>
  <h2>Jenis dan Penyebab Plagiarisme</h2>
  <h3>Jenis-Jenis Plagiarisme</h3>
  <p><b>1. Plagiarisme Langsung</b><br>
    Tindakan menyalin tulisan orang lain secara persis tanpa mencantumkan sumber aslinya.
  </p>
  <p><b>2. Plagiarisme Tidak Langsung</b><br>
    Mengubah beberapa kata dari tulisan orang lain, tetapi tetap menggunakan ide tersebut
    tanpa memberikan sumber.
  </p>
  <p><b>3. Self-Plagiarism</b><br>
    Penggunaan kembali karya sendiri yang sebelumnya pernah dipublikasikan atau dinilai
    tanpa pengungkapan atau persetujuan yang sesuai.
  </p>
  <p><b>4. Plagiarisme Ide</b><br>
    Mengambil gagasan atau pemikiran orang lain tanpa memberikan pengakuan kepada pencetusnya.
  </p>
  <p><b>5. Plagiarisme Sumber</b><br>
    Menggunakan informasi dari referensi tertentu tetapi tidak mencantumkan sumbernya
    dengan benar.
  </p>
  <h3>Faktor Penyebab</h3>
  <p>
    Beberapa faktor penyebab plagiarisme adalah kurangnya pemahaman mengenai aturan
    penulisan, kebiasaan menyalin informasi dari internet, tekanan waktu, kurangnya
    kemampuan menulis, dan penyalahgunaan teknologi.
  </p>
  <div class="page-number">06</div>
</section>

<!-- PAGE 7: DAMPAK -->
<section class="page">
  <div class="page-label">CHAPTER 03</div>
  <h2>Dampak dan Cara Menghindari Plagiarisme</h2>
  <h3>Dampak Plagiarisme</h3>
  <p>
    Plagiarisme memiliki dampak negatif terhadap individu maupun lingkungan pendidikan.
    Bagi mahasiswa, plagiarisme dapat menghambat kemampuan berpikir kritis, mengurangi
    kreativitas, menurunkan kemampuan menulis, serta membentuk kebiasaan tidak jujur.
  </p>
  <p>
    Bagi dunia pendidikan, plagiarisme dapat menurunkan kualitas pembelajaran karena
    hasil tugas tidak lagi menggambarkan kemampuan mahasiswa yang sebenarnya. Pemilik
    karya asli juga dapat dirugikan karena hasil pemikirannya digunakan tanpa pengakuan
    yang sesuai.
  </p>
  <h3>Cara Menghindari Plagiarisme</h3>
  <ul>
    <li>Membiasakan menulis menggunakan bahasa sendiri.</li>
    <li>Memahami materi sebelum membuat tulisan.</li>
    <li>Mencantumkan sumber referensi yang digunakan.</li>
    <li>Menggunakan tanda kutip untuk kutipan langsung.</li>
    <li>Membuat daftar pustaka dengan benar.</li>
    <li>Memeriksa kembali tulisan sebelum dikumpulkan.</li>
    <li>Mengembangkan ide dan kreativitas sendiri.</li>
  </ul>
  <p>
    Menghindari plagiarisme bukan berarti tidak boleh menggunakan karya orang lain
    sebagai referensi. Kita tetap boleh menggunakan informasi dari buku, jurnal,
    atau internet selama mencantumkan sumber dan mengikuti aturan penulisan yang benar.
  </p>
  <div class="page-number">07</div>
</section>

<!-- PAGE 8: SITASI DAN AI -->
<section class="page">
  <div class="page-label">CHAPTER 04</div>
  <h2>Sitasi, Daftar Pustaka, dan Penggunaan AI</h2>
  <h3>Pentingnya Sitasi</h3>
  <p>
    Sitasi merupakan cara mencantumkan sumber informasi yang digunakan dalam sebuah
    tulisan. Sitasi diperlukan ketika seseorang menggunakan teori, pendapat, data,
    atau gagasan dari penulis lain.
  </p>
  <p>
    Daftar pustaka adalah kumpulan informasi mengenai sumber referensi yang digunakan
    dalam penyusunan karya tulis. Keduanya membantu pembaca mengetahui asal informasi
    yang digunakan.
  </p>
  <h3>Penggunaan AI secara Bijak</h3>
  <p>
    Artificial Intelligence atau AI dapat membantu mahasiswa mencari ide, memahami
    materi, membuat rangkuman, dan menyusun tulisan. Namun, penggunaannya harus
    dilakukan secara bertanggung jawab.
  </p>
  <ul>
    <li>Menggunakan AI sebagai alat bantu belajar.</li>
    <li>Memeriksa kembali informasi yang diberikan.</li>
    <li>Tidak membuat referensi palsu.</li>
    <li>Mengembangkan jawaban dengan pemahaman sendiri.</li>
    <li>Mengikuti aturan kampus mengenai penggunaan AI.</li>
    <li>Memberikan pengungkapan penggunaan AI jika diwajibkan.</li>
  </ul>
  <p>
    Teknologi seharusnya membantu meningkatkan kemampuan manusia, bukan menggantikan
    tanggung jawab dan proses berpikir seseorang.
  </p>
  <div class="page-number">08</div>
</section>

<!-- PAGE 9: KESIMPULAN -->
<section class="page">
  <div class="page-label">CHAPTER 05</div>
  <h2>Kejujuran Akademik dan Kesimpulan</h2>
  <h3>Membangun Kejujuran Akademik</h3>
  <p>
    Kejujuran akademik merupakan sikap bertanggung jawab dalam mencari, menggunakan,
    mengolah, dan menyampaikan informasi. Nilai ini sangat penting bagi setiap mahasiswa
    karena menjadi dasar dalam menghasilkan karya yang berkualitas.
  </p>
  <p>
    Membangun budaya kejujuran akademik dapat dimulai dari kebiasaan sederhana,
    seperti mengerjakan tugas secara mandiri, mencantumkan referensi, tidak menyalin
    pekerjaan orang lain, dan menghargai hasil pemikiran orang lain.
  </p>
  <h3>Kesimpulan</h3>
  <p>
    Plagiarisme merupakan tindakan menggunakan ide, tulisan, maupun karya orang lain
    tanpa memberikan pengakuan yang sesuai. Tindakan ini dapat merugikan pemilik karya
    dan menghambat perkembangan kemampuan seseorang.
  </p>
  <p>
    Di era digital, setiap mahasiswa harus lebih berhati-hati dalam menggunakan
    informasi yang diperoleh dari internet maupun teknologi AI.
  </p>
  <p>
    Menghindari plagiarisme dapat dilakukan dengan menulis menggunakan bahasa sendiri,
    mencantumkan sitasi, membuat daftar pustaka, serta bertanggung jawab terhadap
    setiap karya yang dihasilkan.
  </p>
  <div class="p-3 mt-3 border-start border-danger border-4 bg-light">
    <p class="fw-bold mb-0">
      "Lebih baik menghasilkan karya sederhana dari pemikiran sendiri daripada
      mendapatkan pengakuan melalui karya orang lain."
    </p>
  </div>
  <div class="page-number">09</div>
</section>

<!-- PAGE 10: DAFTAR PUSTAKA -->
<section class="page">
  <div class="page-label">REFERENCES</div>
  <h2>Daftar Pustaka</h2>
  <p>
    1. American Psychological Association. (2020).
    <i>Publication Manual of the American Psychological Association</i> (7th ed.).
  </p>
  <p>
    2. Committee on Publication Ethics (COPE).
    <i>Publication Ethics.</i>
    https://publicationethics.org/
  </p>
  <p>
    3. International Center for Academic Integrity.
    <i>The Fundamental Values of Academic Integrity.</i>
    https://academicintegrity.org/
  </p>
  <p>
    4. Republik Indonesia. (2010).
    <i>Peraturan Menteri Pendidikan Nasional Nomor 17 Tahun 2010 tentang
    Pencegahan dan Penanggulangan Plagiat di Perguruan Tinggi.</i>
  </p>
  <p>
    5. UNESCO. (2023).
    <i>Guidance for Generative AI in Education and Research.</i>
    https://unesdoc.unesco.org/ark:/48223/pf0000386693
  </p>
  <div class="mt-5 text-center">
    <h3>TERIMA KASIH</h3>
    <p>Telah membaca e-book ini.</p>
    <p class="fw-bold">Muhamad Fadlan Firdaus</p>
    <p>Bisnis Digital • 2026</p>
  </div>
  <div class="page-number">10</div>
</section>

</div>
</div>

<!-- CONTROLS -->
<div class="controls">
  <div class="text-white mb-2">
    <span id="pageCounter">Halaman 1 dari 10</span>
  </div>

  <div class="progress">
    <div class="progress-bar" id="progressBar" style="width:10%"></div>
  </div>

  <button class="btn btn-outline-light me-2" id="prevBtn" onclick="prevPage()">
    ← Previous
  </button>

  <button class="btn btn-red" id="nextBtn" onclick="nextPage()">
    Next →
  </button>

  <button class="btn btn-outline-light ms-2 mt-2 mt-sm-0" onclick="window.print()">
    Print / PDF
  </button>
</div>

<footer class="footer">
  <p>PLAGIARISM DIGITAL BOOK © 2026</p>
  <p>Disusun oleh Muhamad Fadlan Firdaus | Bisnis Digital</p>
</footer>

<script>
const pages = document.querySelectorAll(".page");
let currentPage = 0;

function showPage(index) {
  if (index < 0 || index >= pages.length) return;

  pages.forEach((page, i) => {
    page.classList.toggle("active", i === index);
  });

  currentPage = index;

  document.getElementById("pageCounter").textContent =
    `Halaman ${index + 1} dari ${pages.length}`;

  document.getElementById("progressBar").style.width =
    `${((index + 1) / pages.length) * 100}%`;

  document.getElementById("prevBtn").disabled = index === 0;
  document.getElementById("nextBtn").disabled =
    index === pages.length - 1;

  document.getElementById("prevBtn").style.opacity =
    index === 0 ? ".4" : "1";

  document.getElementById("nextBtn").style.opacity =
    index === pages.length - 1 ? ".4" : "1";

  window.scrollTo({ top: 0, behavior: "smooth" });
}

function nextPage() {
  if (currentPage < pages.length - 1) {
    showPage(currentPage + 1);
  }
}

function prevPage() {
  if (currentPage > 0) {
    showPage(currentPage - 1);
  }
}

document.addEventListener("keydown", function(event) {
  if (event.key === "ArrowRight") nextPage();
  if (event.key === "ArrowLeft") prevPage();
});

showPage(0);
</script>

</body>
</html>

