# fifi-sayang
<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">

  <title>Untuk Fifi Sayang 💙</title>

  <style>
    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      font-family: "Poppins", Arial, sans-serif;
    }

    body {
      min-height: 100vh;
      overflow: hidden;
      background: linear-gradient(135deg, #071a3d, #0d47a1, #42a5f5);
      color: white;
      display: flex;
      justify-content: center;
      align-items: center;
    }

    .container {
      width: 90%;
      max-width: 500px;
      text-align: center;
      padding: 35px 25px;
      border-radius: 30px;
      background: rgba(255, 255, 255, 0.13);
      backdrop-filter: blur(15px);
      box-shadow: 0 15px 40px rgba(0,0,0,0.3);
      animation: muncul 1.2s ease;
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

    .heart {
      font-size: 55px;
      animation: detak 1.2s infinite;
      margin-bottom: 15px;
    }

    @keyframes detak {
      0%, 100% {
        transform: scale(1);
      }
      50% {
        transform: scale(1.2);
      }
    }

    h1 {
      font-size: 30px;
      margin-bottom: 15px;
    }

    .opening {
      font-size: 18px;
      line-height: 1.7;
      margin-bottom: 25px;
    }

    .countdown {
      font-size: 55px;
      font-weight: bold;
      margin: 20px 0;
      text-shadow: 0 0 20px #90caf9;
    }

    .message {
      display: none;
      animation: muncul 1s ease;
    }

    .message h2 {
      font-size: 28px;
      margin-bottom: 18px;
    }

    .message p {
      font-size: 18px;
      line-height: 1.8;
      margin-bottom: 25px;
    }

    button {
      border: none;
      padding: 13px 25px;
      border-radius: 30px;
      background: white;
      color: #0d47a1;
      font-size: 16px;
      font-weight: bold;
      cursor: pointer;
      transition: 0.3s;
      margin: 7px;
      box-shadow: 0 5px 15px rgba(0,0,0,0.2);
    }

    button:hover {
      transform: scale(1.08);
      box-shadow: 0 8px 20px rgba(0,0,0,0.3);
    }

    .surprise {
      display: none;
      margin-top: 25px;
      font-size: 20px;
      line-height: 1.7;
      animation: muncul 1s ease;
    }

    .music {
      margin-top: 20px;
    }

    .floating-heart {
      position: fixed;
      bottom: -30px;
      font-size: 20px;
      animation: naik 6s linear forwards;
      pointer-events: none;
    }

    @keyframes naik {
      0% {
        transform: translateY(0) rotate(0deg);
        opacity: 1;
      }

      100% {
        transform: translateY(-110vh) rotate(360deg);
        opacity: 0;
      }
    }

    .small {
      font-size: 12px;
      opacity: 0.7;
      margin-top: 15px;
    }
  </style>
</head>

<body>

  <div class="container">

    <div class="heart">💙</div>

    <div id="opening">
      <h1>Halo Fifi sayang 💙</h1>

      <p class="opening">
        Gimana hari inii??? 🥺<br>
        Semangatt yaaa ✨<br>
        Jangan lupa senyum hari inii!
      </p>

      <div class="countdown" id="countdown">5</div>

      <p>ada sesuatu buat kamuuu 💌</p>
    </div>


    <div class="message" id="message">

      <h2>I Love You Sayang 💙</h2>

      <p>
        I love you sayangg 🥺💙<br><br>

        Aku sayang banget sama kamuu.
        Semoga hari kamu selalu dipenuhi hal-hal baik.
        Kalau hari ini terasa berat, jangan menyerah yaa.
        Kamu hebat dan kamu pasti bisa melewatinya ✨
        <br><br>

        Tetap semangat yaaa, Fifi sayang 💙
      </p>

      <button onclick="showSurprise()">
        🎁 Tombol Kejutan
      </button>

      <button onclick="toggleMusic()">
        🎵 Putar Musik
      </button>

      <div class="surprise" id="surprise">
        💙✨ SURPRISE! ✨💙
        <br><br>
        Kamu adalah salah satu alasan
        kenapa hari ini terasa lebih indah 🥺
        <br><br>
        Jangan lupa...
        <br>
        <b>I LOVE YOUUU, FIFI SAYANGGG! 💙</b>
      </div>

      <div class="music">
        <audio id="music" loop>
          <source src="forever-young.mp3" type="audio/mpeg">
        </audio>
      </div>

      <p class="small">
        Made with 💙 khusus buat Fifi
      </p>

    </div>

  </div>


  <script>

    // COUNTDOWN 5 DETIK
    let waktu = 5;

    const countdown = document.getElementById("countdown");
    const opening = document.getElementById("opening");
    const message = document.getElementById("message");

    const timer = setInterval(() => {

      waktu--;

      countdown.textContent = waktu;

      if (waktu <= 0) {

        clearInterval(timer);

        opening.style.display = "none";
        message.style.display = "block";

        createHearts();
      }

    }, 1000);


    // TOMBOL KEJUTAN
    function showSurprise() {

      const surprise = document.getElementById("surprise");

      surprise.style.display = "block";

      createHearts();

    }


    // MUSIK
    let playing = false;

    function toggleMusic() {

      const music = document.getElementById("music");

      if (!playing) {

        music.play();
        playing = true;

      } else {

        music.pause();
        playing = false;

      }

    }


    // HATI TERBANG
    function createHearts() {

      for (let i = 0; i < 15; i++) {

        setTimeout(() => {

          const heart = document.createElement("div");

          heart.classList.add("floating-heart");

          heart.innerHTML = Math.random() > 0.5 ? "💙" : "✨";

          heart.style.left =
            Math.random() * 100 + "vw";

          heart.style.animationDuration =
            (4 + Math.random() * 4) + "s";

          document.body.appendChild(heart);

          setTimeout(() => {
            heart.remove();
          }, 8000);

        }, i * 150);

      }

    }

  </script>

</body>
</html>
