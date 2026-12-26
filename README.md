
<!DOCTYPE html>
<html lang="mn">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#080808">
<title>DUK FILMS | Official Movie Website</title>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

html {
  scroll-behavior: smooth;
}

body {
  background: #080808;
  color: #fff;
  font-family: Arial, sans-serif;
}

header {
  width: 100%;
  padding: 22px 7%;
  display: flex;
  align-items: center;
  justify-content: space-between;
  background: #090909;
  border-bottom: 1px solid #292929;
  position: sticky;
  top: 0;
  z-index: 10;
}

.logo {
  font-size: 27px;
  font-weight: 900;
  letter-spacing: 4px;
  color: #d9ad62;
}

nav {
  display: flex;
  gap: 22px;
}

nav a {
  color: #ddd;
  text-decoration: none;
  font-size: 14px;
}

nav a:hover {
  color: #d9ad62;
}

.hero {
  min-height: 570px;
  padding: 130px 9%;
  display: flex;
  flex-direction: column;
  justify-content: center;
  background:
    linear-gradient(90deg, #080808 5%, #080808dd 55%, #08080855),
    linear-gradient(135deg, #392c20, #111 65%);
}

.hero small {
  color: #d9ad62;
  letter-spacing: 5px;
  margin-bottom: 20px;
}

.hero h1 {
  font-size: clamp(42px, 8vw, 76px);
  line-height: 1.1;
  margin-bottom: 20px;
}

.hero p {
  color: #ccc;
  max-width: 520px;
  line-height: 1.8;
  font-size: 16px;
}

.btn {
  display: inline-block;
  width: fit-content;
  margin-top: 30px;
  padding: 15px 30px;
  background: #d9ad62;
  color: #080808;
  font-weight: bold;
  text-decoration: none;
  border: none;
  cursor: pointer;
}

.btn:hover {
  background: #f0ca85;
}

section {
  padding: 65px 8%;
}

.section-title {
  color: #d9ad62;
  font-size: 27px;
  margin-bottom: 30px;
}

.film-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
  gap: 22px;
}

.film-card {
  background: #151515;
  border: 1px solid #303030;
  transition: 0.3s;
  overflow: hidden;
}

.film-card:hover {
  transform: translateY(-5px);
  border-color: #d9ad62;
}

.poster {
  height: 280px;
  display: flex;
  align-items: center;
  justify-content: center;
  background: linear-gradient(145deg, #30261b, #101010);
  color: #d9ad62;
  font-size: 22px;
  font-weight: bold;
  letter-spacing: 3px;
}

.film-info {
  padding: 22px;
}

.film-info h3 {
  margin-bottom: 12px;
  color: #fff;
}

.film-info p {
  color: #999;
  font-size: 14px;
  line-height: 1.7;
}

.tag {
  color: #d9ad62;
  font-size: 12px;
  margin-top: 10px;
}

.about {
  background: #101010;
}

.about p {
  color: #aaa;
  line-height: 1.9;
  max-width: 700px;
}

.contact {
  text-align: center;
}

.contact p {
  color: #aaa;
  margin-top: 15px;
}

footer {
  padding: 35px 8%;
  text-align: center;
  border-top: 1px solid #292929;
  color: #777;
  font-size: 13px;
}

@media(max-width:650px) {
  header {
    padding: 18px 5%;
    flex-direction: column;
    gap: 18px;
  }

  nav {
    gap: 14px;
  }

  nav a {
    font-size: 12px;
  }

  .hero {
    min-height: 480px;
    padding: 90px 7%;
  }

  section {
    padding: 45px 6%;
  }
}
</style>
</head>

<body>

<header>
  <div class="logo">DUK FILMS</div>

  <nav>
    <a href="#home">НҮҮР</a>
    <a href="#films">КИНО</a>
    <a href="#series">ЦУВРАЛ</a>
    <a href="#about">БИДНИЙ ТУХАЙ</a>
  </nav>
</header>

<main>

<div class="hero" id="home">
  <small>WELCOME TO DUK FILMS</small>

  <h1>YOUR STORY.<br>YOUR WORLD.</h1>

  <p>
    DUK FILMS — Монголын шинэ үеийн кино,
    цуврал бүтээлүүдийг хүргэх кино студи.
    Шинэ ертөнц, шинэ түүх, шинэ мэдрэмж.
  </p>

  <a class="btn" href="#films">КИНО ҮЗЭХ</a>
</div>

<section id="films">
  <h2 class="section-title">ОНЦЛОХ КИНО</h2>

  <div class="film-grid">

    <div class="film-card">
      <div class="poster">DUK FILMS</div>

      <div class="film-info">
        <h3>СҮҮЛЧИЙН ДОХИО</h3>

        <p>
          2049 он. Говийн судалгааны станцад
          үл мэдэгдэх радио дохио ирнэ.
          Гэвч тэр дохио хүний нэрийг мэдэж байв.
        </p>

        <div class="tag">
          SCI-FI • MYSTERY • DRAMA
        </div>

        <p style="margin-top:15px;color:#d9ad62">
          УДАХГҮЙ...
        </p>
      </div>
    </div>

    <div class="film-card">
      <div class="poster">COMING SOON</div>

      <div class="film-info">
        <h3>ШИНЭ БҮТЭЭЛ</h3>
        <p>DUK FILMS-ийн дараагийн кино удахгүй.</p>
        <div class="tag">COMING SOON</div>
      </div>
    </div>

  </div>
</section>

<section id="series">
  <h2 class="section-title">КИНО ЦУВРАЛ</h2>

  <div class="film-grid">
    <div class="film-card">
      <div class="poster">DUK SERIES</div>

      <div class="film-info">
        <h3>ШИНЭ ЦУВРАЛ</h3>
        <p>Шинэ цуврал бүтээлүүд удахгүй нэмэгдэнэ.</p>
      </div>
    </div>
  </div>
</section>

<section class="about" id="about">
  <h2 class="section-title">БИДНИЙ ТУХАЙ</h2>

  <p>
    DUK FILMS бол кино, цуврал бүтээлээр
    дамжуулан шинэ түүх, шинэ ертөнцийг
    бүтээх зорилготой Монголын кино студи юм.
    Бидний уриа:
    YOUR STORY. YOUR WORLD.
  </p>
</section>

<section class="contact" id="contact">
  <h2 class="section-title">DUK FILMS</h2>
  <p>YOUR STORY. YOUR WORLD.</p>
  <p>Монгол кино. Шинэ ертөнц.</p>
</section>

</main>

<footer>
  © 2026 DUK FILMS. All Rights Reserved.
</footer>

</body>
</html>

