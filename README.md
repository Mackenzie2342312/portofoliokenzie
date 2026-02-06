<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0"/>

<title>Portofolio MACKENZIE</title>

<style>
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family:'Segoe UI',sans-serif;
}

body{
    background: linear-gradient(135deg,#0f2027,#203a43,#2c5364);
    color:white;
    scroll-behavior:smooth;
}

/* NAVBAR */
nav{
    position:fixed;
    width:100%;
    top:0;
    background:rgba(0,0,0,0.5);
    display:flex;
    justify-content:space-between;
    padding:15px 40px;
}

nav a{
    color:white;
    text-decoration:none;
    margin-left:18px;
}

nav a:hover{
    color:#00f2fe;
}

/* SECTION */
section{
    padding:100px 20px;
    text-align:center;
}

/* HERO */
.hero{
    height:100vh;
    display:flex;
    flex-direction:column;
    justify-content:center;
    align-items:center;
}

/* FOTO PROFIL BARU */
.hero img{
    width:170px;
    height:170px;
    object-fit:cover;
    border-radius:50%;
    border:4px solid #00f2fe;
    box-shadow:0 0 25px #00f2fe;
    margin-bottom:20px;
}

.hero span{
    color:#00f2fe;
}

/* CARD */
.card{
    background:rgba(255,255,255,0.08);
    border-radius:20px;
    padding:25px;
    max-width:750px;
    margin:20px auto;
    text-align:left;
}

/* PROJECT STYLE MODERN */
.projects{
    display:flex;
    flex-wrap:wrap;
    justify-content:center;
    gap:25px;
    margin-top:30px;
}

.project{
    width:270px;
    background:rgba(0,0,0,0.45);
    border-radius:18px;
    padding:20px;
    text-align:left;
    transition:0.3s;
}

.project:hover{
    transform:translateY(-8px);
    box-shadow:0 0 20px #00f2fe;
}

.project h3{
    color:#00f2fe;
    margin-bottom:10px;
}

footer{
    background:black;
    padding:20px;
    text-align:center;
}

/* RESPONSIVE */
@media(max-width:700px){
    .projects{
        flex-direction:column;
        align-items:center;
    }
}
</style>
</head>

<body>

<!-- NAVBAR -->
<nav>
    <h3>MACKENZIE</h3>
    <div>
        <a href="#about">About</a>
        <a href="#skills">Skills</a>
        <a href="#hobby">Hobby</a>
        <a href="#projects">Project</a>
        <a href="#contact">Contact</a>
    </div>
</nav>

<!-- HERO -->
<section class="hero">
    <!-- GANTI FOTO DI SINI JIKA MAU -->
    <img src="https://images.unsplash.com/photo-1535713875002-d1d0cf377fde?w=400">
    <h1>Halo, Saya <span>MACKENZIE</span></h1>
    <p>Pelajar • Python Developer • GUI App Creator</p>
</section>

<!-- ABOUT -->
<section id="about">
<h2>📌 Biodata</h2>
<div class="card">
<b>Nama:</b> Muhammad Mackenzie Andhara Surentu <br>
<b>Lahir:</b> Bekasi, 01 Januari 2010 <br>
<b>Negara:</b> Indonesia <br>
<b>Status:</b> Pelajar & Junior Programmer <br><br>

Saya adalah pelajar yang memiliki minat besar di bidang teknologi dan pemrograman sejak usia dini. 
Saya senang mempelajari bagaimana aplikasi dan website dibuat, kemudian mencoba membangunnya sendiri dari nol. 
Fokus utama saya saat ini adalah pengembangan aplikasi desktop menggunakan Python (Tkinter) serta pembuatan website modern menggunakan HTML dan CSS.

Bagi saya, ngoding bukan hanya tugas sekolah, tetapi juga hobi dan passion. 
Saya selalu tertantang untuk memecahkan masalah, memperbaiki bug, dan membuat program yang lebih cepat, rapi, dan mudah digunakan. 
Target saya ke depan adalah menjadi Software Engineer profesional dan menciptakan aplikasi yang bermanfaat bagi banyak orang.
</div>
</section>

<!-- SKILLS -->
<section id="skills">
<h2>💻 Skills</h2>
<div class="card">
• Python Programming (Logic, Function, OOP Dasar) <br>
• Tkinter GUI Development (Desktop App Interface) <br>
• HTML & CSS (Responsive Web Design) <br>
• Git & GitHub (Version Control & Deployment) <br>
• Pembuatan aplikasi kasir, parkir, dan sistem data <br>
• Debugging, Problem Solving, dan Algoritma dasar <br>
• Desain tampilan sederhana yang bersih dan modern
</div>
</section>

<!-- HOBBY -->
<section id="hobby">
<h2>🎯 Hobby</h2>
<div class="card">
  • Ngoding dan membuat project baru setiap minggu <br>
• Belajar teknologi terbaru dari internet dan YouTube <br>
• Eksperimen fitur Python dan mencoba ide aplikasi unik <br>
• Mendesain tampilan website agar terlihat modern dan menarik <br>
• Bermain game strategi untuk melatih logika dan fokus <br>
• Mencari inspirasi desain dan portofolio developer lain
</div>
</section>

<!-- PROJECT (SUDAH JADI KARTU MODERN) -->
<div class="projects">
<section id="projects">
<h2>🚀 Projects</h2>

<div class="projects">

<div class="project">
<h3>💳 Sistem Kasir</h3>
Aplikasi kasir desktop berbasis Python Tkinter yang mampu menghitung total belanja, 
menambahkan barang, menghitung kembalian, dan mempercepat proses transaksi secara otomatis.
</div>

<div class="project">
<h3>🚗 Sistem Parkir</h3>
Program parkir pintar untuk mencatat waktu masuk dan keluar kendaraan, 
menghitung durasi parkir, serta menentukan biaya secara akurat dan otomatis.
</div>

<div class="project">
<h3>📚 Data Siswa GUI</h3>
Aplikasi manajemen data siswa dengan fitur tambah, edit, hapus, dan simpan data 
menggunakan tampilan GUI sederhana dan mudah digunakan.
</div>

<div class="project">
<h3>🌐 Website Portofolio</h3>
Website pribadi responsif untuk menampilkan biodata, skill, hobi, project, dan kontak. 
Dibangun dengan HTML, CSS, dan dihosting menggunakan GitHub Pages.
</div>

</div>
</section>

</div>

</div>
</section>

<!-- CONTACT -->
<section id="contact">
<h2>📬 Contact</h2>
<div class="card">
Saya terbuka untuk diskusi, kolaborasi project, atau sekadar berbagi pengalaman seputar dunia programming. <br><br>
<section id="contact">
<h2>📬 Contact</h2>

<div class="card contact-list">

<a href="mailto:kenzieandhara74@email.com" target="_blank">
    <img src="https://cdn-icons-png.flaticon.com/512/732/732200.png">
    kenzieandhara74@email.com
</a>

<a href="https://github.com/kezihie" target="_blank">
    <img src="https://cdn-icons-png.flaticon.com/512/733/733553.png">
    github.com/kezihie
</a>

<a href="https://wa.me/6285178266306" target="_blank">
    <img src="https://cdn-icons-png.flaticon.com/512/733/733585.png">
    085178266306
</a>

<a href="https://instagram.com/kenzziecuyy" target="_blank">
    <img src="https://cdn-icons-png.flaticon.com/512/2111/2111463.png">
    @kenzziecuyy
</a>

</div>
</section>

</div>
</section>

<footer>
© 2026 MACKENZIE | Portfolio Website
</footer>

</body>
</html>
