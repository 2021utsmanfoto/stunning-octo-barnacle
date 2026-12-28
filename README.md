# stunning-octo-barnacle
Test
hadaf-baal.github.io/
│
├── index.html
└── assets/
    └── profile.jpg
    
<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#171916">

<title>Hadaf Baal | Personal Portfolio</title>
<meta name="description" content="The personal portfolio of Hadaf Baal. Exploring knowledge, personal growth, creativity, and meaningful work.">
<meta name="author" content="Hadaf Baal">

<meta property="og:title" content="Hadaf Baal | Personal Portfolio">
<meta property="og:description" content="Learning. Growing. Creating with purpose.">
<meta property="og:type" content="website">

<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700&family=Playfair+Display:ital,wght@0,400;0,500;0,600;1,400;1,500&display=swap" rel="stylesheet">

<style>
:root {
  --bg:#171916;
  --surface:#20231f;
  --surface2:#292c26;
  --cream:#eeeadd;
  --muted:#a7a89c;
  --gold:#c3a779;
  --line:rgba(238,234,221,.13);
  --serif:'Playfair Display',Georgia,serif;
  --sans:'DM Sans',Arial,sans-serif;
}

* {
  margin:0;
  padding:0;
  box-sizing:border-box;
}

html {
  scroll-behavior:smooth;
  scroll-padding-top:90px;
}

body {
  background:var(--bg);
  color:var(--cream);
  font-family:var(--sans);
  line-height:1.7;
  overflow-x:hidden;
}

a {
  text-decoration:none;
  color:inherit;
}

button {
  font-family:inherit;
}

.container {
  width:min(1160px,88%);
  margin:auto;
}

::selection {
  background:var(--gold);
  color:var(--bg);
}

/* NAVIGATION */

nav {
  position:fixed;
  z-index:100;
  top:0;
  width:100%;
  background:rgba(23,25,22,.91);
  backdrop-filter:blur(18px);
  border-bottom:1px solid var(--line);
}

.nav-inner {
  height:78px;
  display:flex;
  justify-content:space-between;
  align-items:center;
}

.logo {
  font-family:var(--serif);
  font-size:25px;
  letter-spacing:2px;
}

.logo span {
  color:var(--gold);
}

.nav-right {
  display:flex;
  align-items:center;
  gap:32px;
}

.nav-links {
  display:flex;
  list-style:none;
  gap:27px;
}

.nav-links a {
  font-size:10px;
  letter-spacing:1.3px;
  color:var(--muted);
  transition:.3s;
}

.nav-links a:hover {
  color:var(--gold);
}

.lang-switch {
  display:flex;
  gap:5px;
  border:1px solid var(--line);
  padding:4px;
}

.lang-switch button {
  border:0;
  padding:5px 9px;
  font-size:10px;
  color:var(--muted);
  background:transparent;
  cursor:pointer;
}

.lang-switch button.active {
  background:var(--gold);
  color:var(--bg);
}

.menu-btn {
  display:none;
  background:none;
  border:0;
  color:var(--cream);
  font-size:25px;
  cursor:pointer;
}

/* HERO */

.hero {
  min-height:100vh;
  padding:150px 0 95px;
  display:flex;
  align-items:center;
  position:relative;
}

.hero::after {
  content:"";
  position:absolute;
  width:550px;
  height:550px;
  right:-170px;
  top:10%;
  background:radial-gradient(
    circle,rgba(195,167,121,.11),transparent 70%
  );
  pointer-events:none;
}

.hero-grid {
  display:grid;
  grid-template-columns:1.2fr .8fr;
  gap:65px;
  align-items:center;
}

.eyebrow {
  color:var(--gold);
  font-size:10px;
  letter-spacing:3px;
  text-transform:uppercase;
  margin-bottom:26px;
}

.hero h1 {
  font-family:var(--serif);
  font-size:clamp(60px,8vw,100px);
  line-height:1.04;
  font-weight:400;
  letter-spacing:-3px;
}

.hero h1 em {
  color:var(--gold);
  font-weight:400;
}

.hero-description {
  color:var(--muted);
  max-width:510px;
  margin:30px 0;
  font-size:14px;
}

.hero-actions {
  display:flex;
  align-items:center;
  gap:25px;
  flex-wrap:wrap;
}

.primary-btn {
  display:inline-block;
  padding:14px 24px;
  background:var(--gold);
  color:var(--bg);
  font-size:10px;
  letter-spacing:1.5px;
  transition:.3s;
}

.primary-btn:hover {
  background:var(--cream);
  transform:translateY(-3px);
}

.text-link {
  font-size:11px;
  color:var(--muted);
  border-bottom:1px solid var(--gold);
  padding-bottom:5px;
}

.hero-photo {
  position:relative;
  max-width:390px;
  margin-left:auto;
}

.photo-frame {
  width:100%;
  aspect-ratio:4/5;
  overflow:hidden;
  background:var(--surface2);
  border:1px solid rgba(195,167,121,.4);
  position:relative;
}

.photo-frame img {
  width:100%;
  height:100%;
  object-fit:cover;
  display:block;
  filter:saturate(.72);
}

.photo-frame::after {
  content:"";
  position:absolute;
  inset:0;
  background:linear-gradient(
    to top,rgba(23,25,22,.3),transparent 50%
  );
  pointer-events:none;
}

.photo-caption {
  position:absolute;
  bottom:-20px;
  left:-35px;
  background:var(--surface);
  border:1px solid var(--line);
  padding:15px 22px;
  z-index:2;
}

.photo-caption span {
  display:block;
  font-size:9px;
  color:var(--gold);
  letter-spacing:2px;
}

.photo-caption strong {
  font-family:var(--serif);
  font-weight:400;
  font-size:17px;
}

/* COMMON SECTIONS */

section {
  padding:115px 0;
}

.section-heading {
  max-width:650px;
  margin-bottom:55px;
}

.section-number {
  color:var(--gold);
  font-size:10px;
  letter-spacing:3px;
  margin-bottom:18px;
}

.section-title {
  font-family:var(--serif);
  font-weight:400;
  font-size:clamp(38px,5vw,61px);
  line-height:1.2;
}

.section-title em {
  color:var(--gold);
}

.section-intro {
  color:var(--muted);
  max-width:540px;
  font-size:13px;
  margin-top:20px;
}

/* ABOUT */

.about {
  background:var(--cream);
  color:#24251f;
}

.about .section-number {
  color:#987a4f;
}

.about-grid {
  display:grid;
  grid-template-columns:1fr 1fr;
  gap:90px;
}

.about .section-title {
  color:#24251f;
}

.about-copy {
  font-size:14px;
  color:#626258;
}

.about-copy p {
  margin-bottom:19px;
}

.about-quote {
  border-left:2px solid #b69b70;
  padding:10px 0 10px 24px;
  margin-top:35px;
  font-family:var(--serif);
  font-size:24px;
  font-style:italic;
  color:#35352c;
}

.about-quote small {
  display:block;
  font-family:var(--sans);
  font-size:9px;
  font-style:normal;
  color:#987a4f;
  letter-spacing:2px;
  margin-top:15px;
}

/* JOURNEY */

.journey-grid {
  display:grid;
  grid-template-columns:repeat(2,1fr);
  border:1px solid var(--line);
}

.journey-card {
  padding:37px;
  border-bottom:1px solid var(--line);
  transition:.3s;
}

.journey-card:nth-child(odd) {
  border-right:1px solid var(--line);
}

.journey-card:nth-child(n+3) {
  border-bottom:0;
}

.journey-card:hover {
  background:var(--surface);
}

.card-index {
  font-family:var(--serif);
  color:var(--gold);
  font-size:16px;
}

.journey-card h3 {
  font-family:var(--serif);
  font-size:28px;
  font-weight:400;
  margin:17px 0 10px;
}

.journey-card p {
  font-size:12px;
  color:var(--muted);
  max-width:390px;
}

/* INTERESTS */

.expertise {
  background:var(--surface);
}

.expertise-grid {
  display:grid;
  grid-template-columns:repeat(3,1fr);
  gap:1px;
  background:var(--line);
  border:1px solid var(--line);
}

.expertise-card {
  background:var(--surface);
  padding:30px;
  min-height:190px;
  transition:.3s;
}

.expertise-card:hover {
  background:var(--surface2);
}

.expertise-card span {
  color:var(--gold);
  font-size:10px;
  letter-spacing:2px;
}

.expertise-card h3 {
  font-family:var(--serif);
  font-size:23px;
  font-weight:400;
  margin:18px 0 9px;
}

.expertise-card p {
  color:var(--muted);
  font-size:11px;
}

/* PROJECTS */

.project-grid {
  display:grid;
  grid-template-columns:repeat(2,1fr);
  gap:20px;
}

.project-card {
  border:1px solid var(--line);
  padding:35px;
  min-height:275px;
  display:flex;
  flex-direction:column;
  transition:.35s;
}

.project-card:hover {
  border-color:var(--gold);
  transform:translateY(-5px);
}

.project-category {
  color:var(--gold);
  font-size:9px;
  letter-spacing:2px;
}

.project-card h3 {
  font-family:var(--serif);
  font-size:32px;
  font-weight:400;
  margin:26px 0 12px;
}

.project-card p {
  color:var(--muted);
  font-size:12px;
  max-width:430px;
}

.project-status {
  margin-top:auto;
  padding-top:25px;
  font-size:10px;
  color:var(--gold);
  letter-spacing:1px;
}

/* PHILOSOPHY */

.philosophy {
  background:var(--cream);
  color:#24251f;
}

.philosophy .section-number {
  color:#987a4f;
}

.principles {
  display:grid;
  grid-template-columns:repeat(3,1fr);
  gap:40px;
}

.principle {
  border-top:1px solid rgba(36,37,31,.2);
  padding-top:22px;
}

.principle h3 {
  font-family:var(--serif);
  font-size:28px;
  font-weight:400;
  margin-bottom:12px;
}

.principle p {
  color:#68675e;
  font-size:12px;
}

/* CONTACT */

.contact {
  text-align:center;
  padding:140px 0;
}

.contact .section-title {
  max-width:760px;
  margin:0 auto;
}

.contact p {
  color:var(--muted);
  font-size:13px;
  max-width:470px;
  margin:25px auto 35px;
}

.social-links {
  display:flex;
  justify-content:center;
  flex-wrap:wrap;
  gap:25px;
  margin-top:35px;
}

.social-links a {
  color:var(--muted);
  font-size:10px;
  letter-spacing:1px;
  transition:.3s;
}

.social-links a:hover {
  color:var(--gold);
}

/* FOOTER */

footer {
  border-top:1px solid var(--line);
  padding:28px 0;
}

.footer-inner {
  display:flex;
  justify-content:space-between;
  align-items:center;
  gap:15px;
  flex-wrap:wrap;
}

footer p {
  font-size:10px;
  color:var(--muted);
}

/* ANIMATION */

.reveal {
  opacity:0;
  transform:translateY(25px);
  transition:opacity .8s ease,transform .8s ease;
}

.reveal.visible {
  opacity:1;
  transform:translateY(0);
}

/* MOBILE */

@media(max-width:800px) {
  .nav-links {
    display:none;
    position:absolute;
    top:78px;
    left:0;
    width:100%;
    padding:25px 6%;
    background:var(--surface);
    flex-direction:column;
    gap:20px;
    border-bottom:1px solid var(--line);
  }

  .nav-links.open {
    display:flex;
  }

  .menu-btn {
    display:block;
  }

  .nav-right {
    gap:15px;
  }

  .hero-grid {
    grid-template-columns:1fr;
    gap:60px;
  }

  .hero-photo {
    width:75%;
    margin:0 auto;
  }

  .about-grid {
    grid-template-columns:1fr;
    gap:30px;
  }

  .expertise-grid {
    grid-template-columns:repeat(2,1fr);
  }

  .principles {
    grid-template-columns:1fr;
    gap:30px;
  }
}

@media(max-width:520px) {
  .container {
    width:89%;
  }

  .hero h1 {
    font-size:60px;
    letter-spacing:-2px;
  }

  .hero {
    padding-top:130px;
  }

  .hero-photo {
    width:85%;
  }

  .photo-caption {
    left:-15px;
  }

  section {
    padding:85px 0;
  }

  .journey-grid,
  .project-grid,
  .expertise-grid {
    grid-template-columns:1fr;
  }

  .journey-card {
    border-right:0!important;
    border-bottom:1px solid var(--line)!important;
    padding:28px;
  }

  .journey-card:last-child {
    border-bottom:0!important;
  }

  .expertise-card {
    min-height:150px;
  }

  .project-card {
    padding:28px;
  }

  .footer-inner {
    flex-direction:column;
    align-items:flex-start;
  }
}

@media(prefers-reduced-motion:reduce) {
  html { scroll-behavior:auto; }
  *,*::before,*::after {
    animation:none!important;
    transition:none!important;
  }
  .reveal {
    opacity:1;
    transform:none;
  }
}
</style>
</head>

<body>

<!-- NAVIGATION -->

<nav>
  <div class="container nav-inner">

    <a href="#home" class="logo">H<span>.</span>B</a>

    <div class="nav-right">

      <ul class="nav-links" id="navLinks">
        <li><a href="#about" data-id="Tentang" data-en="About">Tentang</a></li>
        <li><a href="#journey" data-id="Perjalanan" data-en="Journey">Perjalanan</a></li>
        <li><a href="#expertise" data-id="Bidang" data-en="Interests">Bidang</a></li>
        <li><a href="#projects" data-id="Karya" data-en="Works">Karya</a></li>
        <li><a href="#contact" data-id="Kontak" data-en="Contact">Kontak</a></li>
      </ul>

      <div class="lang-switch">
        <button id="idBtn" class="active" onclick="setLanguage('id')">ID</button>
        <button id="enBtn" onclick="setLanguage('en')">EN</button>
      </div>

      <button class="menu-btn" id="menuBtn" aria-label="Toggle menu">☰</button>

    </div>
  </div>
</nav>


<!-- HERO -->

<header class="hero" id="home">
  <div class="container hero-grid">

    <div class="reveal">

      <div class="eyebrow"
        data-id="PORTOFOLIO PERSONAL · MESIR"
        data-en="PERSONAL PORTFOLIO · EGYPT">
        PORTOFOLIO PERSONAL · MESIR
      </div>

      <h1>
        Learning.<br>
        Growing.<br>
        <em>Becoming.</em>
      </h1>

      <p class="hero-description"
        data-id="Saya adalah seorang mahasiswa Indonesia di Al-Azhar, Mesir, yang terus mengeksplorasi ilmu, mengembangkan diri, dan membangun karya dengan tujuan yang bermakna."
        data-en="I am an Indonesian student at Al-Azhar in Egypt, continuously exploring knowledge, developing myself, and building meaningful work.">
        Saya adalah seorang mahasiswa Indonesia di Al-Azhar, Mesir, yang terus mengeksplorasi ilmu, mengembangkan diri, dan membangun karya dengan tujuan yang bermakna.
      </p>

      <div class="hero-actions">
        <a href="#about" class="primary-btn"
          data-id="KENALI PERJALANAN SAYA ↗"
          data-en="EXPLORE MY JOURNEY ↗">
          KENALI PERJALANAN SAYA ↗
        </a>

        <a href="#projects" class="text-link"
          data-id="Lihat karya saya"
          data-en="Discover my work">
          Lihat karya saya
        </a>
      </div>

    </div>

    <div class="hero-photo reveal">

      <div class="photo-frame">
        <!-- GANTI FOTO DI assets/profile.jpg -->
        <img src="assets/profile.jpg"
          alt="Portrait of Hadaf Baal"
          onerror="this.style.display='none'">
      </div>

      <div class="photo-caption">
        <span>BASED IN CAIRO</span>
        <strong>Hadaf Baal</strong>
      </div>

    </div>

  </div>
</header>


<!-- ABOUT -->

<section class="about" id="about">
  <div class="container about-grid">

    <div class="reveal">
      <div class="section-number">01 / ABOUT ME</div>

      <h2 class="section-title"
        data-id="Membangun diri melalui ilmu dan pengalaman."
        data-en="Building myself through knowledge and experience.">
        Membangun diri melalui ilmu dan pengalaman.
      </h2>
    </div>

    <div class="about-copy reveal">

      <p
        data-id="Saya merupakan mahasiswa Indonesia yang sedang menempuh perjalanan akademik di Universitas Al-Azhar, Mesir."
        data-en="I am an Indonesian student pursuing my academic journey at Al-Azhar University in Egypt.">
        Saya merupakan mahasiswa Indonesia yang sedang menempuh perjalanan akademik di Universitas Al-Azhar, Mesir.
      </p>

      <p
        data-id="Bagi saya, pendidikan bukan hanya tentang memperoleh gelar atau mengumpulkan pengetahuan. Ia merupakan proses membentuk cara berpikir, memperkuat karakter, dan memahami tanggung jawab."
        data-en="To me, education is not merely about earning a degree or accumulating knowledge. It is a process of shaping how we think, strengthening character, and understanding responsibility.">
        Bagi saya, pendidikan bukan hanya tentang memperoleh gelar atau mengumpulkan pengetahuan. Ia merupakan proses membentuk cara berpikir, memperkuat karakter, dan memahami tanggung jawab.
      </p>

      <p
        data-id="Di luar ruang akademik, saya tertarik pada pengembangan diri, komunikasi, penulisan, teknologi, serta penciptaan gagasan yang dapat diwujudkan menjadi karya."
        data-en="Beyond academics, I am interested in personal development, communication, writing, technology, and turning ideas into meaningful work.">
        Di luar ruang akademik, saya tertarik pada pengembangan diri, komunikasi, penulisan, teknologi, serta penciptaan gagasan yang dapat diwujudkan menjadi karya.
      </p>

      <p
        data-id="Saya percaya bahwa proses bertumbuh membutuhkan keseimbangan antara ilmu, pengalaman, refleksi, dan tindakan nyata."
        data-en="I believe meaningful growth requires a balance of knowledge, experience, reflection, and purposeful action.">
        Saya percaya bahwa proses bertumbuh membutuhkan keseimbangan antara ilmu, pengalaman, refleksi, dan tindakan nyata.
      </p>

      <div class="about-quote">
        "Mengetahui lebih banyak adalah awal. Menjadi lebih baik adalah tujuan."

        <small>PERSONAL PHILOSOPHY</small>
      </div>

    </div>
  </div>
</section>


<!-- JOURNEY -->

<section id="journey">
  <div class="container">

    <div class="section-heading reveal">
      <div class="section-number">02 / THE JOURNEY</div>

      <h2 class="section-title"
        data-id="Perjalanan yang terus <em>bertumbuh.</em>"
        data-en="A journey of continuous <em>growth.</em>">
        Perjalanan yang terus <em>bertumbuh.</em>
      </h2>

      <p class="section-intro"
        data-id="Beberapa dimensi yang membentuk perjalanan dan arah pengembangan diri saya."
        data-en="The different dimensions shaping my journey and personal development.">
        Beberapa dimensi yang membentuk perjalanan dan arah pengembangan diri saya.
      </p>
    </div>

    <div class="journey-grid">

      <article class="journey-card reveal">
        <span class="card-index">01</span>
        <h3 data-id="Perjalanan Akademik" data-en="Academic Journey">Perjalanan Akademik</h3>
        <p
          data-id="Menempuh pendidikan di Al-Azhar, memperdalam ilmu syar'i, bahasa Arab, dan berbagai disiplin keilmuan."
          data-en="Studying at Al-Azhar, exploring Islamic sciences, Arabic, and various fields of knowledge.">
          Menempuh pendidikan di Al-Azhar, memperdalam ilmu syar'i, bahasa Arab, dan berbagai disiplin keilmuan.
        </p>
      </article>

      <article class="journey-card reveal">
        <span class="card-index">02</span>
        <h3 data-id="Perjalanan Al-Qur'an" data-en="Qur'anic Journey">Perjalanan Al-Qur'an</h3>
        <p
          data-id="Membangun kedekatan dengan Al-Qur'an melalui hafalan, murajaah, bacaan, dan proses pembelajaran yang berkelanjutan."
          data-en="Building a lasting relationship with the Qur'an through memorisation, revision, recitation, and continuous learning.">
          Membangun kedekatan dengan Al-Qur'an melalui hafalan, murajaah, bacaan, dan proses pembelajaran yang berkelanjutan.
        </p>
      </article>

      <article class="journey-card reveal">
        <span class="card-index">03</span>
        <h3 data-id="Pengembangan Diri" data-en="Personal Development">Pengembangan Diri</h3>
        <p
          data-id="Mengembangkan disiplin, kemampuan komunikasi, pola pikir kritis, serta keterampilan mengambil keputusan."
          data-en="Developing discipline, communication skills, critical thinking, and thoughtful decision-making.">
          Mengembangkan disiplin, kemampuan komunikasi, pola pikir kritis, serta keterampilan mengambil keputusan.
        </p>
      </article>

      <article class="journey-card reveal">
        <span class="card-index">04</span>
        <h3 data-id="Kreativitas dan Karya" data-en="Creativity & Work">Kreativitas dan Karya</h3>
        <p
          data-id="Mengeksplorasi penulisan, teknologi, storytelling, dan pengembangan gagasan menjadi sesuatu yang bermanfaat."
          data-en="Exploring writing, technology, storytelling, and transforming ideas into something useful.">
          Mengeksplorasi penulisan, teknologi, storytelling, dan pengembangan gagasan menjadi sesuatu yang bermanfaat.
        </p>
      </article>

    </div>
  </div>
</section>


<!-- EXPERTISE -->

<section class="expertise" id="expertise">
  <div class="container">

    <div class="section-heading reveal">
      <div class="section-number">03 / AREAS OF INTEREST</div>

      <h2 class="section-title"
        data-id="Ruang untuk terus <em>berkembang.</em>"
        data-en="Areas to keep <em>growing.</em>">
        Ruang untuk terus <em>berkembang.</em>
      </h2>

      <p class="section-intro"
        data-id="Bidang-bidang yang sedang saya pelajari, dalami, dan kembangkan. Bukan daftar klaim keahlian, melainkan arah pertumbuhan."
        data-en="Fields I am exploring, studying, and developing. Not a list of claimed expertise, but areas of ongoing growth.">
        Bidang-bidang yang sedang saya pelajari, dalami, dan kembangkan. Bukan daftar klaim keahlian, melainkan arah pertumbuhan.
      </p>
    </div>

    <div class="expertise-grid">

      <article class="expertise-card reveal">
        <span>01 / KNOWLEDGE</span>
        <h3>Islamic Studies</h3>
        <p data-id="Ilmu syar'i, kajian Islam, dan tradisi keilmuan." data-en="Islamic sciences, scholarship, and intellectual traditions.">
          Ilmu syar'i, kajian Islam, dan tradisi keilmuan.
        </p>
      </article>

      <article class="expertise-card reveal">
        <span>02 / LANGUAGE</span>
        <h3>Languages</h3>
        <p data-id="Bahasa Arab, bahasa Inggris, dan komunikasi lintas budaya." data-en="Arabic, English, and cross-cultural communication.">
          Bahasa Arab, bahasa Inggris, dan komunikasi lintas budaya.
        </p>
      </article>

      <article class="expertise-card reveal">
        <span>03 / DEVELOPMENT</span>
        <h3>Personal Growth</h3>
        <p data-id="Disiplin, pengembangan karakter, dan kemampuan berpikir." data-en="Discipline, character development, and critical thinking.">
          Disiplin, pengembangan karakter, dan kemampuan berpikir.
        </p>
      </article>

      <article class="expertise-card reveal">
        <span>04 / COMMUNICATION</span>
        <h3>Communication</h3>
        <p data-id="Komunikasi interpersonal, negosiasi, dan penyampaian gagasan." data-en="Interpersonal communication, negotiation, and presenting ideas.">
          Komunikasi interpersonal, negosiasi, dan penyampaian gagasan.
        </p>
      </article>

      <article class="expertise-card reveal">
        <span>05 / CREATIVITY</span>
        <h3>Writing & Content</h3>
        <p data-id="Penulisan reflektif, storytelling, dan pengembangan konten digital." data-en="Reflective writing, storytelling, and digital content creation.">
          Penulisan reflektif, storytelling, dan pengembangan konten digital.
        </p>
      </article>

      <article class="expertise-card reveal">
        <span>06 / TECHNOLOGY</span>
        <h3>Digital Innovation</h3>
        <p data-id="Eksplorasi teknologi, sistem produktivitas, dan pengembangan produk digital." data-en="Exploring technology, productivity systems, and digital products.">
          Eksplorasi teknologi, sistem produktivitas, dan pengembangan produk digital.
        </p>
      </article>

    </div>
  </div>
</section>


<!-- PROJECTS -->

<section id="projects">
  <div class="container">

    <div class="section-heading reveal">
      <div class="section-number">04 / SELECTED WORKS</div>

      <h2 class="section-title"
        data-id="Gagasan yang sedang <em>dibangun.</em>"
        data-en="Ideas in the process of <em>becoming.</em>">
        Gagasan yang sedang <em>dibangun.</em>
      </h2>

      <p class="section-intro"
        data-id="Beberapa inisiatif dan proyek yang merepresentasikan minat, pemikiran, dan proses kreatif saya."
        data-en="Selected initiatives and projects reflecting my interests, thinking, and creative process.">
        Beberapa inisiatif dan proyek yang merepresentasikan minat, pemikiran, dan proses kreatif saya.
      </p>
    </div>

    <div class="project-grid">

      <article class="project-card reveal">
        <span class="project-category">01 / DIGITAL PRODUCT</span>

        <h3>THALIB OS</h3>

        <p
          data-id="Konsep sistem produktivitas pribadi untuk mengintegrasikan hafalan Al-Qur'an, murajaah, pembelajaran ilmu syar'i, jadwal, dan evaluasi."
          data-en="A personal productivity system concept integrating Qur'anic memorisation, revision, Islamic studies, scheduling, and evaluation.">
          Konsep sistem produktivitas pribadi untuk mengintegrasikan hafalan Al-Qur'an, murajaah, pembelajaran ilmu syar'i, jadwal, dan evaluasi.
        </p>

        <div class="project-status"
          data-id="STATUS: DALAM PENGEMBANGAN"
          data-en="STATUS: IN DEVELOPMENT">
          STATUS: DALAM PENGEMBANGAN
        </div>
      </article>

      <article class="project-card reveal">
        <span class="project-category">02 / WRITING</span>

        <h3>Personal Writing</h3>

        <p
          data-id="Proyek penulisan personal yang mengeksplorasi pengalaman hidup, refleksi, pertumbuhan, dan perjalanan pembentukan karakter."
          data-en="A personal writing project exploring life experiences, reflections, growth, and the journey of character development.">
          Proyek penulisan personal yang mengeksplorasi pengalaman hidup, refleksi, pertumbuhan, dan perjalanan pembentukan karakter.
        </p>

        <div class="project-status"
          data-id="STATUS: PROSES KREATIF"
          data-en="STATUS: CREATIVE PROCESS">
          STATUS: PROSES KREATIF
        </div>
      </article>

      <article class="project-card reveal">
        <span class="project-category">03 / DIGITAL STORYTELLING</span>

        <h3>Life in Egypt</h3>

        <p
          data-id="Dokumentasi perjalanan sebagai mahasiswa di Mesir melalui cerita, pengalaman, pembelajaran, dan perspektif kehidupan."
          data-en="Documenting student life in Egypt through stories, experiences, learning, and personal perspectives.">
          Dokumentasi perjalanan sebagai mahasiswa di Mesir melalui cerita, pengalaman, pembelajaran, dan perspektif kehidupan.
        </p>

        <div class="project-status"
          data-id="STATUS: BERKELANJUTAN"
          data-en="STATUS: ONGOING">
          STATUS: BERKELANJUTAN
        </div>
      </article>

      <article class="project-card reveal">
        <span class="project-category">04 / KNOWLEDGE</span>

        <h3>Learning Archive</h3>

        <p
          data-id="Upaya membangun dokumentasi pembelajaran, rangkuman, pemikiran, dan catatan perjalanan intelektual."
          data-en="An ongoing effort to document learning materials, reflections, ideas, and intellectual development.">
          Upaya membangun dokumentasi pembelajaran, rangkuman, pemikiran, dan catatan perjalanan intelektual.
        </p>

        <div class="project-status"
          data-id="STATUS: BERKELANJUTAN"
          data-en="STATUS: ONGOING">
          STATUS: BERKELANJUTAN
        </div>
      </article>

    </div>
  </div>
</section>


<!-- PHILOSOPHY -->

<section class="philosophy">
  <div class="container">

    <div class="section-heading reveal">
      <div class="section-number">05 / PERSONAL PHILOSOPHY</div>

      <h2 class="section-title"
        data-id="Prinsip yang membimbing <em>perjalanan.</em>"
        data-en="Principles that guide the <em>journey.</em>">
        Prinsip yang membimbing <em>perjalanan.</em>
      </h2>
    </div>

    <div class="principles">

      <article class="principle reveal">
        <h3>Knowledge</h3>
        <p
          data-id="Belajar dengan kesungguhan. Memahami sebelum menyimpulkan."
          data-en="Learn with depth. Understand before drawing conclusions.">
          Belajar dengan kesungguhan. Memahami sebelum menyimpulkan.
        </p>
      </article>

      <article class="principle reveal">
        <h3>Integrity</h3>
        <p
          data-id="Menjaga keselarasan antara nilai, perkataan, dan tindakan."
          data-en="Maintain consistency between values, words, and actions.">
          Menjaga keselarasan antara nilai, perkataan, dan tindakan.
        </p>
      </article>

      <article class="principle reveal">
        <h3>Contribution</h3>
        <p
          data-id="Mengubah pengetahuan dan pengalaman menjadi sesuatu yang bermanfaat."
          data-en="Turn knowledge and experience into something meaningful.">
          Mengubah pengetahuan dan pengalaman menjadi sesuatu yang bermanfaat.
        </p>
      </article>

    </div>
  </div>
</section>


<!-- CONTACT -->

<section class="contact" id="contact">
  <div class="container reveal">

    <div class="section-number">06 / LET'S CONNECT</div>

    <h2 class="section-title"
      data-id="Setiap perjalanan bermakna selalu membuka ruang untuk koneksi baru."
      data-en="Every meaningful journey leaves room for new connections.">
      Setiap perjalanan bermakna selalu membuka ruang untuk koneksi baru.
    </h2>

    <p
      data-id="Terbuka untuk percakapan bermakna, pertukaran gagasan, kolaborasi, dan kesempatan untuk belajar serta berkontribusi."
      data-en="Open to meaningful conversations, exchange of ideas, collaborations, and opportunities to learn and contribute.">
      Terbuka untuk percakapan bermakna, pertukaran gagasan, kolaborasi, dan kesempatan untuk belajar serta berkontribusi.
    </p>

    <!-- GANTI EMAIL DI BAWAH -->
    <a href="mailto:EMAIL_KAMU@example.com" class="primary-btn">
      GET IN TOUCH ↗
    </a>

    <div class="social-links">

      <!-- GANTI URL SOSIAL MEDIA -->
      <a href="https://instagram.com/" target="_blank" rel="noopener">INSTAGRAM ↗</a>

      <a href="https://linkedin.com/" target="_blank" rel="noopener">LINKEDIN ↗</a>

      <a href="https://tiktok.com/" target="_blank" rel="noopener">TIKTOK ↗</a>

      <a href="https://github.com/" target="_blank" rel="noopener">GITHUB ↗</a>

    </div>

  </div>
</section>


<!-- FOOTER -->

<footer>
  <div class="container footer-inner">

    <p>© <span id="year"></span> Hadaf Baal. All rights reserved.</p>

    <p
      data-id="Dibangun dengan tujuan dan proses."
      data-en="Built with purpose and intention.">
      Dibangun dengan tujuan dan proses.
    </p>

  </div>
</footer>


<script>

// LANGUAGE SWITCHER

function setLanguage(lang) {
  document.documentElement.lang = lang;

  document.querySelectorAll('[data-id]').forEach(el => {
    const value = el.getAttribute('data-' + lang);
    if(value !== null) el.innerHTML = value;
  });

  document.getElementById('idBtn')
    .classList.toggle('active', lang === 'id');

  document.getElementById('enBtn')
    .classList.toggle('active', lang === 'en');

  document.title = lang === 'id'
    ? 'Hadaf Baal | Personal Portfolio'
    : 'Hadaf Baal | Personal Portfolio';
}


// MOBILE MENU

const menuBtn = document.getElementById('menuBtn');
const navLinks = document.getElementById('navLinks');

menuBtn.addEventListener('click', () => {
  const isOpen = navLinks.classList.toggle('open');
  menuBtn.setAttribute('aria-expanded', isOpen);
  menuBtn.textContent = isOpen ? '×' : '☰';
});

document.querySelectorAll('.nav-links a').forEach(link => {
  link.addEventListener('click', () => {
    navLinks.classList.remove('open');
    menuBtn.setAttribute('aria-expanded', 'false');
    menuBtn.textContent = '☰';
  });
});


// SCROLL ANIMATION

const observer = new IntersectionObserver(entries => {
  entries.forEach(entry => {
    if(entry.isIntersecting) {
      entry.target.classList.add('visible');
      observer.unobserve(entry.target);
    }
  });
}, {threshold:0.12});

document.querySelectorAll('.reveal').forEach(el => {
  observer.observe(el);
});


// CURRENT YEAR

document.getElementById('year').textContent =
  new Date().getFullYear();

</script>

</body>
</html>
