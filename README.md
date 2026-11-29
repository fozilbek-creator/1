<!DOCTYPE html>
<html lang="uz">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no" />
  <title>Space Dodger</title>
  <style>
    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      user-select: none;
    }
    body {
      background: #0b0f19;
      color: #f8fafc;
      font-family: system-ui, -apple-system, sans-serif;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      min-height: 100vh;
      padding: 12px;
      touch-action: none;
    }
    .hud {
      width: 100%;
      max-width: 420px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 8px;
      font-weight: 600;
      font-size: 16px;
    }
    canvas {
      width: 100%;
      max-width: 420px;
      height: 560px;
      background: radial-gradient(circle at top, #172038, #090d16);
      border: 2px solid #26334d;
      border-radius: 12px;
      display: block;
    }
    .hint {
      margin-top: 10px;
      font-size: 13px;
      color: #94a3b8;
      text-align: center;
    }
    button {
      margin-top: 12px;
      padding: 10px 22px;
      font-size: 15px;
      font-weight: 600;
      border: none;
      border-radius: 8px;
      background: #3b82f6;
      color: #fff;
      cursor: pointer;
    }
    button:hover {
      background: #2563eb;
    }
  </style>
</head>
<body>
  <div class="hud">
    <div>Ball: <span id="score">0</span></div>
    <div>Rekord: <span id="best">0</span></div>
  </div>

  <canvas id="game" width="420" height="560"></canvas>

  <button id="restartBtn" style="display: none;">Qayta boshlash</button>
  <div class="hint">Kompyuter: ← → yoki A / D · Telefon: ekranni suring yoki bosing</div>

  <script>
    const canvas = document.getElementById("game");
    const ctx = canvas.getContext("2d");
    const scoreEl = document.getElementById("score");
    const bestEl = document.getElementById("best");
    const restartBtn = document.getElementById("restartBtn");

    let bestScore = Number(localStorage.getItem("space_dodger_best") || 0);
    bestEl.textContent = bestScore;

    const keys = {};
    let score = 0;
    let gameOver = false;
    let frame = 0;
    let speedMultiplier = 1;

    const player = {
      x: canvas.width / 2 - 20,
      y: canvas.height - 65,
      w: 40,
      h: 40,
      speed: 6
    };

    let obstacles = [];
    let stars = Array.from({ length: 45 }, () => ({
      x: Math.random() * canvas.width,
      y: Math.random() * canvas.height,
      r: Math.random() * 1.8 + 0.5,
      s: Math.random() * 1.5 + 0.5
    }));

    function resetGame() {
      score = 0;
      gameOver = false;
      frame = 0;
      speedMultiplier = 1;
      obstacles = [];
      player.x = canvas.width / 2 - player.w / 2;
      scoreEl.textContent = 0;
      restartBtn.style.display = "none";
      loop();
    }

    restartBtn.addEventListener("click", resetGame);

    window.addEventListener("keydown", (e) => {
      keys[e.key.toLowerCase()] = true;
    });
    window.addEventListener("keyup", (e) => {
      keys[e.key.toLowerCase()] = false;
    });

    // Telefon/sensor boshqaruvi
    canvas.addEventListener("touchmove", (e) => {
      if (gameOver) return;
      const rect = canvas.getBoundingClientRect();
      const touchX = e.touches[0].clientX - rect.left;
      const scaledX = (touchX / rect.width) * canvas.width;
      player.x = Math.max(0, Math.min(canvas.width - player.w, scaledX - player.w / 2));
    }, { passive: true });

    canvas.addEventListener("touchstart", (e) => {
      if (gameOver) return;
      const rect = canvas.getBoundingClientRect();
      const touchX = e.touches[0].clientX - rect.left;
      const scaledX = (touchX / rect.width) * canvas.width;
      player.x = Math.max(0, Math.min(canvas.width - player.w, scaledX - player.w / 2));
    }, { passive: true });

    function spawnObstacle() {
      const size = Math.random() * 26 + 22;
      obstacles.push({
        x: Math.random() * (canvas.width - size),
        y: -size,
        w: size,
        h: size,
        speed: (Math.random() * 2.5 + 2.5) * speedMultiplier
      });
    }

    function isColliding(a, b) {
      return (
        a.x < b.x + b.w &&
        a.x + a.w > b.x &&
        a.y < b.y + b.h &&
        a.y + a.h > b.y
      );
    }

    function update() {
      frame++;
      speedMultiplier = 1 + Math.min(2.2, score / 40);

      if (keys["arrowleft"] || keys["a"]) player.x -= player.speed;
      if (keys["arrowright"] || keys["d"]) player.x += player.speed;
      player.x = Math.max(0, Math.min(canvas.width - player.w, player.x));

      for (const star of stars) {
        star.y += star.s * speedMultiplier;
        if (star.y > canvas.height) {
          star.y = 0;
          star.x = Math.random() * canvas.width;
        }
      }

      const spawnRate = Math.max(18, Math.floor(42 / speedMultiplier));
      if (frame % spawnRate === 0) {
        spawnObstacle();
      }

      for (let i = obstacles.length - 1; i >= 0; i--) {
        const obs = obstacles[i];
        obs.y += obs.speed;

        if (isColliding(player, obs)) {
          gameOver = true;
          if (score > bestScore) {
            bestScore = score;
            localStorage.setItem("space_dodger_best", bestScore);
            bestEl.textContent = bestScore;
          }
          restartBtn.style.display = "inline-block";
        }

        if (obs.y > canvas.height + obs.h) {
          obstacles.splice(i, 1);
          if (!gameOver) {
            score++;
            scoreEl.textContent = score;
          }
        }
      }
    }

    function draw() {
      ctx.clearRect(0, 0, canvas.width, canvas.height);

      // Yulduzlar
      ctx.fillStyle = "#cbd5e1";
      for (const star of stars) {
        ctx.beginPath();
        ctx.arc(star.x, star.y, star.r, 0, Math.PI * 2);
        ctx.fill();
      }

      // O'yinchi kemasi (uchburchak)
      ctx.fillStyle = "#38bdf8";
      ctx.beginPath();
      ctx.moveTo(player.x + player.w / 2, player.y);
      ctx.lineTo(player.x + player.w, player.y + player.h);
      ctx.lineTo(player.x, player.y + player.h);
      ctx.closePath();
      ctx.fill();

      // Meteorlar
      ctx.fillStyle = "#f97316";
      for (const obs of obstacles) {
        ctx.beginPath();
        ctx.roundRect(obs.x, obs.y, obs.w, obs.h, 6);
        ctx.fill();
      }

      if (gameOver) {
        ctx.fillStyle = "rgba(9, 13, 22, 0.72)";
        ctx.fillRect(0, 0, canvas.width, canvas.height);

        ctx.fillStyle = "#f8fafc";
        ctx.font = "bold 28px system-ui, sans-serif";
        ctx.textAlign = "center";
        ctx.fillText("O'yin tugadi!", canvas.width / 2, canvas.height / 2 - 15);

        ctx.font = "18px system-ui, sans-serif";
        ctx.fillStyle = "#cbd5e1";
        ctx.fillText(`Yakuniy ball: ${score}`, canvas.width / 2, canvas.height / 2 + 20);
      }
    }

    function loop() {
      update();
      draw();
      if (!gameOver) {
        requestAnimationFrame(loop);
      }
    }

    loop();
  </script>
</body>
</html>
