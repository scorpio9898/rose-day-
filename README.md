<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Happy Rose day My Love  🌹</title>

  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }

    body {
      height: 100vh;
      background: radial-gradient(circle at top, #ffe3f0, #ffb3d9);
      display: flex;
      align-items: center;
      justify-content: center;
      overflow: hidden;
      font-family: 'Poppins', sans-serif;
    }

    .container {
      text-align: center;
    }

    h1 {
      margin-top: 40px;
      font-size: 3rem;
      color: #b1124d;
      opacity: 0;
      animation: textFade 2s ease forwards;
      animation-delay: 4s;
    }

    /* ===== REALISTIC ROSE ===== */

    .rose {
      position: relative;
      width: 300px;
      height: 220px;
      margin: auto;
    }

    .petal {
      position: absolute;
      width: 120px;
      height: 160px;
      background: radial-gradient(circle at top left, #ff9acb, #d81b60);
      border-radius: 60% 60% 70% 70%;
      transform-origin: bottom center;
      opacity: 0;
      filter: drop-shadow(0 6px 8px rgba(0,0,0,0.2));
      animation: openPetal 3s ease forwards;
    }

    .petal:nth-child(1) { transform: rotate(0deg) scale(0.2); animation-delay: 0.5s; }
    .petal:nth-child(2) { transform: rotate(45deg) scale(0.2); animation-delay: 1s; }
    .petal:nth-child(3) { transform: rotate(90deg) scale(0.2); animation-delay: 1.5s; }
    .petal:nth-child(4) { transform: rotate(135deg) scale(0.2); animation-delay: 2s; }
    .petal:nth-child(5) { transform: rotate(180deg) scale(0.2); animation-delay: 2.5s; }

 

    /* ===== FLOATING PETALS ===== */

    .fall {
      position: absolute;
      width: 18px;
      height: 24px;
      background: linear-gradient(#ff8fc4, #d81b60);
      border-radius: 50% 50% 60% 60%;
      opacity: 0.7;
      animation: fall 7s linear infinite;
    }

    /* ===== ANIMATIONS ===== */

    @keyframes openPetal {
      0% { opacity: 0; transform: scale(0) rotate(var(--r)); }
      100% { opacity: 1; transform: scale(1) rotate(var(--r)); }
    }

    @keyframes innerBloom {
      to { transform: translate(-50%, -50%) scale(1); }
    }

    @keyframes textFade {
      to { opacity: 1; }
    }

    @keyframes fall {
      0% { top: -10%; transform: rotate(0deg); }
      100% { top: 110%; transform: rotate(360deg); }
    }
  </style>
</head>
<body>

  <div class="container">
    <div class="rose">
      <div class="petal"></div>
      <div class="petal"></div>
      <div class="petal"></div>
      <div class="petal"></div>
      <div class="petal"></div>
      <div class="inner"></div>
    </div>
    <h1>🌹 Happy Rose Day My Love😊 🌹</h1>
  </div>

  <!-- Background Music -->
  <audio id="bgm" loop>
    <source src="https://cdn.pixabay.com/audio/2022/03/15/audio_7c8d3c5a07.mp3" type="audio/mpeg">
  </audio>

  <script>
    // Fade-in music
    const music = document.getElementById('bgm');
    music.volume = 0;
    music.play();

    let vol = 0;
    const fade = setInterval(() => {
      if (vol < 0.5) {
        vol += 0.01;
        music.volume = vol;
      } else {
        clearInterval(fade);
      }
    }, 200);

    // Falling petals
    for (let i = 0; i < 15; i++) {
      const p = document.createElement('div');
      p.className = 'fall';
      p.style.left = Math.random() * 100 + 'vw';
      p.style.animationDelay = Math.random() * 5 + 's';
      p.style.animationDuration = 5 + Math.random() * 5 + 's';
      document.body.appendChild(p);
    }
  </script>

</body>
</html>
