<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Untuk Kamu, Sayangku ❤️</title>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  background: linear-gradient(135deg, #160018, #45002f, #10001a);
  color: white;
  font-family: Arial, sans-serif;
  text-align: center;
  overflow-x: hidden;
  min-height: 100vh;
}

header {
  padding: 20px;
  font-size: 22px;
  color: #ff8bc8;
  text-shadow: 0 0 15px #ff1493;
}

.hero {
  padding: 50px 20px 30px;
}

h1 {
  font-size: clamp(42px, 8vw, 75px);
  color: #ff65bd;
  text-shadow: 0 0 30px #ff1493;
  margin-bottom: 20px;
}

.subtitle {
  font-size: 20px;
  line-height: 1.7;
  max-width: 650px;
  margin: auto;
  color: #ffd9ef;
}

.card {
  background: rgba(255,255,255,0.08);
  border: 1px solid #ff52b5;
  box-shadow: 0 0 25px #ff1493;
  border-radius: 25px;
  padding: 30px;
  max-width: 600px;
  margin: 30px auto;
}

h2 {
  color: #ff8bc8;
  margin-bottom: 20px;
}

button {
  background: linear-gradient(45deg, #ff1493, #ff69b4);
  color: white;
  border: none;
  padding: 15px 25px;
  border-radius: 40px;
  font-size: 17px;
  cursor: pointer;
  box-shadow: 0 0 20px #ff1493;
  margin: 10px;
  transition: 0.3s;
}

button:hover {
  transform: scale(1.08);
  box-shadow: 0 0 35px #ff69b4;
}

#surprise {
  display: none;
  font-size: 25px;
  color: #ff9bd5;
  line-height: 1.8;
  animation: muncul 1s;
}

#letter {
  display: none;
  color: #ffe0f0;
  font-size: 18px;
  line-height: 1.9;
  animation: muncul 1s;
}

.countdown {
  font-size: 28px;
  color: #ff9bd5;
  margin: 20px;
}

.heart {
  position: fixed;
  bottom: -30px;
  color: #ff1493;
  animation: naik 7s linear forwards;
  pointer-events: none;
  z-index: 0;
}

main, header, footer {
  position: relative;
  z-index: 1;
}

@keyframes naik {
  to {
    transform: translateY(-110vh) rotate(360deg);
    opacity: 0;
  }
}

@keyframes muncul {
  from {
    opacity: 0;
    transform: translateY(30px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

footer {
  padding: 30px;
  color: #ff8bc8;
}
</style>
</head>

<body>

<header>
  ❤️ Muhamad Rafli Awabin ❤️
  <br>
  <small>Untuk Kamu, Sayangku</small>
</header>

<main>
<section class="hero">
  <h1>Happy New Year 2027 ❤️</h1>

  <p class="subtitle">
    Tahun baru, harapan baru...<br>
    Tapi satu hal yang tidak ingin aku ubah,<br>
    yaitu kamu yang selalu ada di hatiku.
    <br><br>
    Terima kasih sudah hadir dalam hidupku.
    Semoga tahun ini membawa lebih banyak
    kebahagiaan untuk kita berdua.
  </p>
</section>

<div class="countdown" id="countdown">
  ❤️ Selamat Tahun Baru 2027 ❤️
</div>

<section class="card">
  <h2>💌 Surat Cinta Untukmu</h2>

  <p style="margin-bottom:20px">
    Ada sesuatu yang ingin aku sampaikan
    dari lubuk hatiku...
  </p>

  <button onclick="bukaSurat()">
    💌 Buka Surat Cinta
  </button>

  <div id="letter">
    <br>
    Sayangku ❤️<br><br>

    Selamat Tahun Baru 2027, cintaku.<br><br>

    Terima kasih sudah menjadi bagian
    terindah dalam hidupku. Terima kasih
    untuk setiap senyum, tawa, perhatian,
    dan semua kenangan yang kita buat bersama.<br><br>

    Aku tidak tahu apa yang akan terjadi
    di masa depan, tetapi aku berharap
    kita selalu bisa saling menjaga,
    memahami, dan menyayangi.<br><br>

    Jika tahun lalu kita punya banyak cerita,
    semoga tahun ini kita punya lebih banyak
    alasan untuk bahagia bersama.<br><br>

    Aku ingin terus menemani kamu,
    mendukung impianmu, dan menjadi
    seseorang yang selalu bisa kamu andalkan.<br><br>

    <strong>
      I LOVE YOU FOREVER ❤️
      <br>
      Selamat Tahun Baru, Sayangku! 🎆
    </strong>
  </div>
</section>

<section class="card">
  <h2>🎁 Kejutan Untukmu</h2>

  <p style="margin-bottom:20px">
    Ada satu pesan spesial yang hanya
    ingin aku sampaikan untukmu.
  </p>

  <button onclick="kejutan()">
    ❤️ Aku Sayang Kamu
  </button>

  <div id="surprise">
    <br>
    Kamu adalah salah satu alasan<br>
    aku tersenyum setiap hari. 🥰<br><br>

    Terima kasih sudah menjadi kamu.<br>
    Jangan pernah berhenti bahagia.<br><br>

    Aku sayang kamu,<br>
    hari ini, besok, dan seterusnya. ❤️<br><br>

    <span style="font-size:45px">💖💗💓💕</span>
  </div>
</section>
</main>

<footer>
  Dibuat dengan sepenuh hati ❤️
  <br>
  Bersamamu, sampai kapan pun.
  <br><br>
  Happy New Year 2027 🎆
</footer>

<script>
function bukaSurat() {
  let surat = document.getElementById("letter");

  if (surat.style.display === "block") {
    surat.style.display = "none";
  } else {
    surat.style.display = "block";
  }
}

function kejutan() {
  document.getElementById("surprise").style.display = "block";

  for (let i = 0; i < 30; i++) {
    buatHati();
  }
}

function buatHati() {
  let hati = document.createElement("div");
  hati.className = "heart";
  hati.innerHTML = ["❤️", "💖", "💕", "💗"][
    Math.floor(Math.random() * 4)
  ];

  hati.style.left = Math.random() * 100 + "vw";
  hati.style.fontSize = (15 + Math.random() * 30) + "px";
  hati.style.animationDuration = (4 + Math.random() * 5) + "s";

  document.body.appendChild(hati);

  setTimeout(() => hati.remove(), 9000);
}

setInterval(buatHati, 400);

function hitungMundur() {
  let tujuan = new Date("January 1, 2027 00:00:00").getTime();
  let sekarang = new Date().getTime();
  let selisih = tujuan - sekarang;

  let tulisan = document.getElementById("countdown");

  if (selisih <= 0) {
    tulisan.innerHTML = "🎆 HAPPY NEW YEAR 2027 ❤️";
    return;
  }

  let hari = Math.floor(selisih / (1000 * 60 * 60 * 24));
  let jam = Math.floor((selisih / (1000 * 60 * 60)) % 24);
  let menit = Math.floor((selisih / (1000 * 60)) % 60);
  let detik = Math.floor((selisih / 1000) % 60);

  tulisan.innerHTML =
    "🎆 Menuju Tahun Baru 2027 ❤️<br>" +
    hari + " Hari " + jam + " Jam " +
    menit + " Menit " + detik + " Detik";
}

setInterval(hitungMundur, 1000);
hitungMundur();
</script>

</body>
</html>
