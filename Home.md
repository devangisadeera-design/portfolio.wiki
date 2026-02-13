Welcome to the portfolio wiki!
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>everlasting valentine ✨</title>
  <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;500;700&display=swap" rel="stylesheet">
  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
      font-family: 'Poppins', sans-serif;
    }

    body {
      min-height: 100vh;
      background: radial-gradient(circle at 30% 30%, #1a1a2e, #16213e, #0f3460);
      display: flex;
      align-items: center;
      justify-content: center;
      overflow: hidden;         /* no page scroll */
      position: relative;
      color: #f5e6fe;
    }

    /* floating hearts background (non‑interactive) */
    .bg-hearts {
      position: fixed;
      top: 0;
      left: 0;
      width: 100%;
      height: 100%;
      pointer-events: none;
      z-index: 0;
      overflow: hidden;
    }
    .heart-float {
      position: absolute;
      color: rgba(255, 105, 180, 0.25);
      font-size: 1.8rem;
      animation: rise 12s linear infinite;
      bottom: -10vh;
      user-select: none;
      pointer-events: none;
    }
    @keyframes rise {
      0% { transform: translateY(0) rotate(0deg); opacity: 0.3; }
      100% { transform: translateY(-110vh) rotate(360deg); opacity: 0; }
    }

    /* intro screen (full viewport) */
    #intro {
      position: fixed;
      inset: 0;
      background: linear-gradient(145deg, #ff0080, #ff8c00, #ff2b4b);
      background-size: 300% 300%;
      animation: gradientWave 8s ease infinite;
      display: flex;
      flex-direction: column;
      justify-content: center;
      align-items: center;
      text-align: center;
      z-index: 20;
      padding: 1.5rem;
      transition: opacity 1s ease, visibility 1s;
      box-shadow: 0 0 60px rgba(0,0,0,0.6) inset;
    }
    @keyframes gradientWave {
      0% { background-position: 0% 50%; }
      50% { background-position: 100% 50%; }
      100% { background-position: 0% 50%; }
    }
    #intro h1 {
      font-size: clamp(2rem, 8vw, 3.5rem);
      font-weight: 700;
      text-shadow: 0 0 20px gold;
      margin-bottom: 2rem;
      backdrop-filter: blur(2px);
    }
    .unlock-btn {
      background: rgba(255,255,240,0.9);
      border: none;
      padding: 1.2rem 3rem;
      border-radius: 60px;
      font-size: 1.6rem;
      font-weight: 700;
      color: #b3005e;
      cursor: pointer;
      box-shadow: 0 10px 30px rgba(0,0,0,0.5);
      transition: 0.3s;
      border: 3px solid #fff3bf;
      letter-spacing: 2px;
    }
    .unlock-btn:hover {
      transform: scale(1.1) rotate(1deg);
      background: #fffbf0;
      box-shadow: 0 0 40px #ffd966;
    }

    /* main valentine card – side by side layout */
    .card {
      display: none;
      width: 90%;
      max-width: 900px;
      max-height: 85vh;          /* stays inside viewport */
      background: rgba(20, 20, 40, 0.7);
      backdrop-filter: blur(20px);
      -webkit-backdrop-filter: blur(20px);
      border: 1px solid rgba(255, 192, 203, 0.5);
      border-radius: 2.5rem;
      padding: 1.2rem;
      box-shadow: 0 40px 70px rgba(0,0,0,0.7), 0 0 0 2px #ffb6c180 inset;
      z-index: 10;
      position: relative;
      animation: cardGlow 4s infinite alternate;
      /* grid layout: image left, content right */
      display: grid;
      grid-template-columns: 1fr 1.8fr;
      gap: 1.2rem;
      overflow: hidden;          /* no outer scroll */
    }
    @keyframes cardGlow {
      0% { box-shadow: 0 40px 70px rgba(0,0,0,0.7), 0 0 0 2px #ffb6c180 inset; }
      100% { box-shadow: 0 40px 90px #ff69b460, 0 0 0 4px #ffb6c1 inset; }
    }

    /* left column – image */
    .left-col {
      display: flex;
      flex-direction: column;
      justify-content: center;
      height: 100%;
      overflow: hidden;
    }
    .image-frame {
      width: 100%;
      border-radius: 1.8rem;
      overflow: hidden;
      border: 3px solid rgba(255, 220, 240, 0.9);
      box-shadow: 0 12px 25px #00000060;
      max-height: 60vh;          /* allow tall images to scale */
    }
    img {
      width: 100%;
      height: 100%;
      object-fit: cover;
      display: block;
    }
    .img-fallback {
      background: linear-gradient(145deg, #fc4a6c, #67113a);
      min-height: 250px;
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 3rem;
      color: white;
      border-radius: 1.8rem;
      width: 100%;
      aspect-ratio: 3/4;
    }

    /* right column – all content */
    .right-col {
      display: flex;
      flex-direction: column;
      height: 100%;
      overflow: hidden;          /* prevent column overflow */
      padding-right: 0.2rem;
    }

    .card h2 {
      flex-shrink: 0;
      font-size: 2rem;
      background: linear-gradient(135deg, #ffe6f0, #ffd9e8);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
      font-weight: 700;
      margin: 0 0 0.5rem 0;
      text-shadow: 2px 2px 10px #ff99cc;
      letter-spacing: 1px;
      line-height: 1.2;
    }

    /* typing container – scrollable if message overflows */
    .typing-wrapper {
      flex: 1 1 auto;            /* takes remaining space */
      overflow-y: auto;          /* internal scroll only if needed */
      background: rgba(0, 0, 0, 0.35);
      border-radius: 1.5rem;
      padding: 0.8rem 1rem;
      margin: 0.3rem 0 0.5rem;
      border: 2px dashed #ffacc9;
      scrollbar-width: thin;
      scrollbar-color: #ffb3d9 #3a1e2c;
    }
    .typing-wrapper::-webkit-scrollbar {
      width: 5px;
    }
    .typing-wrapper::-webkit-scrollbar-track {
      background: #3a1e2c;
      border-radius: 10px;
    }
    .typing-wrapper::-webkit-scrollbar-thumb {
      background: #ffb3d9;
      border-radius: 10px;
    }

    #typing {
      font-size: 0.95rem;
      line-height: 1.5;
      font-weight: 300;
      color: #fff0f7;
      text-shadow: 0 0 5px hotpink;
      white-space: pre-wrap;
      word-break: break-word;
    }
    .cursor {
      display: inline-block;
      width: 3px;
      height: 1.2rem;
      background-color: #ffb3d9;
      margin-left: 4px;
      animation: blink 1s infinite;
      vertical-align: middle;
    }
    @keyframes blink {
      0%, 100% { opacity: 1; }
      50% { opacity: 0; }
    }

    /* question / button blocks – fixed height */
    .question-block, .double-btns {
      flex-shrink: 0;
      margin: 0.2rem 0 0.2rem;
    }
    .valentine-btn {
      background: linear-gradient(145deg, #ff5e7d, #ff2e63);
      border: none;
      padding: 0.7rem 1rem;
      border-radius: 40px;
      font-weight: 700;
      font-size: 1.4rem;
      color: #fff6e5;
      cursor: pointer;
      box-shadow: 0 6px 0 #9e003f, 0 5px 15px black;
      transition: 0.1s linear;
      width: 100%;
      letter-spacing: 1px;
    }
    .valentine-btn:active {
      transform: translateY(4px);
      box-shadow: 0 2px 0 #9e003f, 0 5px 15px black;
    }

    .double-btns {
      display: flex;
      gap: 10px;
      justify-content: center;
      flex-wrap: wrap;
    }
    .answer-btn {
      background: #fff0f5;
      border: 3px solid #ffa0c5;
      color: #b3406c;
      font-weight: 700;
      font-size: 1.3rem;
      padding: 0.5rem 1.2rem;
      border-radius: 40px;
      cursor: pointer;
      transition: 0.2s;
      box-shadow: 0 4px 0 #b3788f;
      flex: 1 1 auto;
      min-width: 100px;
    }
    .answer-btn:hover {
      background: #ffe2ed;
      transform: scale(1.05);
    }
    #noBtn {
      background: #ffd9e2;
      border-color: #c0a0b0;
      color: #5d3a47;
    }

    #finalMsg {
      flex-shrink: 0;
      font-size: 1.8rem;
      font-weight: 700;
      background: linear-gradient(145deg, #fde4ff, #fff0b5);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
      text-shadow: 0 0 30px #ffb6f0;
      margin: 0.2rem 0 0;
      animation: popPulse 1.4s infinite alternate;
      display: none;
    }
    @keyframes popPulse {
      0% { transform: scale(1); text-shadow: 0 0 15px #ff80bf; }
      100% { transform: scale(1.06); text-shadow: 0 0 40px #ffd0e6; }
    }

    .replay-type {
      flex-shrink: 0;
      background: transparent;
      border: 2px solid #ffb7c5;
      color: #ffdae5;
      padding: 0.2rem 1rem;
      border-radius: 30px;
      font-size: 0.85rem;
      margin-top: 0.4rem;
      cursor: pointer;
      transition: 0.2s;
      align-self: flex-start;
    }
    .replay-type:hover {
      background: #ff477070;
    }

    /* music toggle */
    .music-toggle {
      position: fixed;
      bottom: 20px;
      right: 20px;
      background: rgba(255, 140, 200, 0.7);
      border: none;
      border-radius: 50px;
      padding: 0.7rem 1.2rem;
      font-size: 1.4rem;
      cursor: pointer;
      z-index: 40;
      backdrop-filter: blur(8px);
      box-shadow: 0 0 20px gold;
      transition: 0.3s;
      color: #2e0219;
    }
    .music-toggle:hover {
      transform: scale(1.2);
      background: #ffb3d9;
    }

    /* sparkles */
    .spark {
      position: fixed;
      top: -10px;
      animation: fall linear forwards;
      pointer-events: none;
      z-index: 9999;
      font-size: 1.8rem;
    }
    @keyframes fall {
      to { transform: translateY(110vh); opacity: 0; }
    }

    /* canvas confetti */
    #confettiCanvas {
      position: fixed;
      top: 0;
      left: 0;
      width: 100%;
      height: 100%;
      pointer-events: none;
      z-index: 25;
    }
  </style>
</head>
<body>

<!-- floating hearts background -->
<div class="bg-hearts" id="bgHearts"></div>

<!-- intro screen -->
<div id="intro">
  <h1>💌 someone special has a message for you 💌</h1>
  <button class="unlock-btn" id="unlockBtn">tap to unlock 💖</button>
</div>

<!-- main card – side by side layout -->
<div class="card" id="mainCard">
  <!-- left column: image -->
  <div class="left-col">
    <div class="image-frame">
      <img src="anjana.jpg.jpeg" alt="Anjana" id="profileImg" onerror="handleImageError(this)">
    </div>
  </div>

  <!-- right column: content -->
  <div class="right-col">
    <h2>Anjana Aiya ❤️</h2>

    <!-- typing area with internal scroll -->
    <div class="typing-wrapper">
      <div id="typing"></div>
      <span class="cursor"></span>
    </div>

    <!-- question & buttons (appear step by step) -->
    <div class="question-block" id="questionBlock" style="display: none;">
      <button class="valentine-btn" id="triggerQuestion">💘 will you be my Valentine? 💘</button>
    </div>

    <div class="double-btns" id="doubleBtns" style="display: none;">
      <button class="answer-btn" id="yesBtn">yes 💞</button>
      <button class="answer-btn" id="noBtn">hmm... maybe?</button>
    </div>

    <div id="finalMsg">💖 you just made me the happiest! 💖</div>

    <button class="replay-type" id="replayTyping">🔁 read again</button>
  </div>
</div>

<!-- music toggle -->
<button class="music-toggle" id="musicBtn">🎵</button>
<audio id="romanticAudio" loop preload="none">
  <source src="https://www.soundhelix.com/examples/mp3/SoundHelix-Song-2.mp3" type="audio/mp3">
</audio>

<!-- confetti canvas -->
<canvas id="confettiCanvas"></canvas>

<script>
  (function() {
    // --- setup references ---
    const intro = document.getElementById('intro');
    const mainCard = document.getElementById('mainCard');
    const typingDiv = document.getElementById('typing');
    const cursorSpan = document.querySelector('.cursor');
    const questionBlock = document.getElementById('questionBlock');
    const doubleBtns = document.getElementById('doubleBtns');
    const finalMsg = document.getElementById('finalMsg');
    const triggerBtn = document.getElementById('triggerQuestion');
    const yesBtn = document.getElementById('yesBtn');
    const noBtn = document.getElementById('noBtn');
    const replayBtn = document.getElementById('replayTyping');
    const musicBtn = document.getElementById('musicBtn');
    const audio = document.getElementById('romanticAudio');

    // long love message
    const fullMessage = `From the moment you came into my life, everything became brighter ✨
You are my peace, my happiness, and my forever favorite person.
Every day with you feels like a beautiful dream I never want to wake up from.
Anjana Aiya, you are the poetry my heart always wanted to recite. Love You So Much Patiyoo 💕`;

    let typingIndex = 0;
    let isTyping = false;
    let typingTimer = null;

    // --- background hearts ---
    function generateHearts(count = 12) {
      const container = document.getElementById('bgHearts');
      for (let i = 0; i < count; i++) {
        let heart = document.createElement('div');
        heart.classList.add('heart-float');
        heart.innerHTML = ['❤️', '🧡', '💛', '💚', '💙', '💜', '🩷', '❤️‍🔥'][Math.floor(Math.random() * 6)];
        heart.style.left = Math.random() * 100 + '%';
        heart.style.animationDuration = 7 + Math.random() * 12 + 's';
        heart.style.fontSize = (1.2 + Math.random() * 2.2) + 'rem';
        heart.style.opacity = 0.2 + Math.random() * 0.3;
        container.appendChild(heart);
        setTimeout(() => heart.remove(), 15000);
      }
    }
    setInterval(() => generateHearts(5), 4000);
    generateHearts(18);

    // image fallback
    window.handleImageError = function(img) {
      img.style.display = 'none';
      const frame = img.parentElement;
      const fallbackDiv = document.createElement('div');
      fallbackDiv.className = 'img-fallback';
      fallbackDiv.innerHTML = '🌸🌺🌸<br>Anjana';
      frame.appendChild(fallbackDiv);
    };

    // typewriter effect
    function startTypewriter(reset = true) {
      if (reset) {
        typingDiv.innerHTML = '';
        typingIndex = 0;
      }
      if (typingTimer) clearTimeout(typingTimer);
      isTyping = true;

      function type() {
        if (typingIndex < fullMessage.length) {
          typingDiv.innerHTML += fullMessage.charAt(typingIndex);
          typingIndex++;
          typingTimer = setTimeout(type, 40);
        } else {
          isTyping = false;
          cursorSpan.style.opacity = '1';
          questionBlock.style.display = 'block';
        }
      }
      type();
    }

    // unlock intro
    document.getElementById('unlockBtn').addEventListener('click', function() {
      intro.style.opacity = '0';
      intro.style.visibility = 'hidden';
      setTimeout(() => {
        intro.style.display = 'none';
        mainCard.style.display = 'grid';   // show as grid
        startTypewriter(true);
      }, 900);
    });

    // trigger question -> show yes/no
    triggerBtn.addEventListener('click', function() {
      questionBlock.style.display = 'none';
      doubleBtns.style.display = 'flex';
    });

    // yes button -> final celebration
    yesBtn.addEventListener('click', function() {
      doubleBtns.style.display = 'none';
      finalMsg.style.display = 'block';
      launchConfetti();
      sparkles(50);
    });

    // playful "no" – runs away and eventually acts like yes
    noBtn.addEventListener('mouseenter', function(e) {
      if (doubleBtns.style.display !== 'flex') return;
      const x = (Math.random() * 60 - 30);
      const y = (Math.random() * 30 - 20);
      noBtn.style.transform = `translate(${x}px, ${y}px) scale(1.03)`;
      noBtn.style.transition = '0.2s';
      noBtn.innerText = ['💘 sure?', '🙈 really?', '🥺 perhaps?', '💌 click yes!'][Math.floor(Math.random() * 4)];
    });
    noBtn.addEventListener('click', function() {
      yesBtn.click();
    });

    // replay typing
    replayBtn.addEventListener('click', function() {
      if (isTyping) {
        clearTimeout(typingTimer);
        isTyping = false;
      }
      typingDiv.innerHTML = '';
      typingIndex = 0;
      questionBlock.style.display = 'none';
      doubleBtns.style.display = 'none';
      finalMsg.style.display = 'none';
      startTypewriter(true);
    });

    // music toggle
    musicBtn.addEventListener('click', function() {
      if (audio.paused) {
        audio.play().catch(() => {});
        musicBtn.innerHTML = '🔊';
      } else {
        audio.pause();
        musicBtn.innerHTML = '🎵';
      }
    });

    // sparkles
    function sparkles(count = 40) {
      for (let i = 0; i < count; i++) {
        let s = document.createElement('div');
        s.classList.add('spark');
        s.innerHTML = ['✨', '💫', '🌟', '⚡', '💖'][Math.floor(Math.random() * 5)];
        s.style.left = Math.random() * 100 + '%';
        s.style.animationDuration = (2 + Math.random() * 2) + 's';
        s.style.fontSize = (16 + Math.random() * 20) + 'px';
        document.body.appendChild(s);
        setTimeout(() => s.remove(), 4000);
      }
    }

    // canvas confetti
    const canvas = document.getElementById('confettiCanvas');
    const ctx = canvas.getContext('2d');
    let width, height;
    let particles = [];
    let animationId = null;

    function resizeCanvas() {
      width = window.innerWidth;
      height = window.innerHeight;
      canvas.width = width;
      canvas.height = height;
    }
    window.addEventListener('resize', resizeCanvas);
    resizeCanvas();

    function launchConfetti() {
      particles = [];
      for (let i = 0; i < 150; i++) {
        particles.push({
          x: Math.random() * width,
          y: Math.random() * height - height,
          size: Math.random() * 7 + 3,
          speedY: Math.random() * 6 + 4,
          speedX: Math.random() * 4 - 2,
          color: `hsl(${Math.random() * 40 + 320}, 80%, 65%)`,
          rotation: Math.random() * 360,
        });
      }
      if (animationId) cancelAnimationFrame(animationId);
      drawConfetti();
    }

    function drawConfetti() {
      ctx.clearRect(0, 0, width, height);
      let anyAlive = false;
      for (let p of particles) {
        if (p.y < height + 20) anyAlive = true;
        p.y += p.speedY * 0.5;
        p.x += p.speedX * 0.3;
        p.rotation += 2;

        ctx.save();
        ctx.translate(p.x, p.y);
        ctx.rotate((p.rotation * Math.PI) / 180);
        ctx.fillStyle = p.color;
        ctx.fillRect(-p.size / 2, -p.size / 2, p.size, p.size * 1.5);
        ctx.restore();
      }
      if (anyAlive) {
        animationId = requestAnimationFrame(drawConfetti);
      } else {
        ctx.clearRect(0, 0, width, height);
        animationId = null;
      }
    }
  })();
</script>
</body>
</html>