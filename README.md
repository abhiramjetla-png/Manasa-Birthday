<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Happy Birthday!</title>
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; }
    body {
      min-height: 100vh;
      display: flex;
      align-items: center;
      justify-content: center;
      padding: 24px;
      font-family: system-ui, -apple-system, Segoe UI, Roboto, sans-serif;
      background: radial-gradient(circle at top, #2b1055, #0f0c29 70%);
      color: #fff;
      text-align: center;
      overflow-x: hidden;
    }
    .card {
      width: 100%;
      max-width: 520px;
      background: rgba(255, 255, 255, 0.08);
      border: 1px solid rgba(255, 255, 255, 0.18);
      backdrop-filter: blur(12px);
      border-radius: 24px;
      padding: 36px 24px;
      box-shadow: 0 20px 60px rgba(0, 0, 0, 0.45);
    }
    .badge {
      display: inline-block;
      padding: 6px 14px;
      border-radius: 999px;
      background: rgba(255, 215, 0, 0.16);
      color: #ffd700;
      font-size: 13px;
      font-weight: 600;
      margin-bottom: 16px;
    }
    h1 {
      font-size: clamp(2rem, 6vw, 3rem);
      line-height: 1.15;
      margin-bottom: 12px;
      background: linear-gradient(90deg, #ff9a9e, #fad0c4, #ffd700);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
    }
    p {
      color: rgba(255, 255, 255, 0.88);
      font-size: 1.05rem;
      line-height: 1.6;
      margin-bottom: 24px;
    }
    .actions {
      display: flex;
      gap: 12px;
      justify-content: center;
      flex-wrap: wrap;
    }
    button {
      border: none;
      border-radius: 14px;
      padding: 13px 22px;
      font-size: 1rem;
      font-weight: 700;
      cursor: pointer;
      transition: transform 0.15s ease, opacity 0.15s ease;
    }
    button:active { transform: scale(0.97); }
    .play-btn {
      background: linear-gradient(135deg, #ff512f, #dd2476);
      color: #fff;
    }
    .confetti-btn {
      background: #ffd700;
      color: #1a102b;
    }
    .note {
      margin-top: 18px;
      font-size: 0.85rem;
      color: rgba(255, 255, 255, 0.65);
    }
    .confetti {
      position: fixed;
      top: -12px;
      width: 10px;
      height: 16px;
      border-radius: 2px;
      pointer-events: none;
      animation: fall linear forwards;
    }
    @keyframes fall {
      to {
        transform: translateY(110vh) rotate(720deg);
        opacity: 0;
      }
    }
  </style>
</head>
<body>
  <main class="card">
    <div class="badge">SPECIAL DAY</div>
    <h1>Happy Birthday!</h1>
    <p>
      May your year ahead be filled with big smiles, great memories,
      endless success, and everything you’ve been wishing for.
    </p>

    <!-- Song file name exact ga repo lo unna name tho match avvali -->
    <audio id="bdaySong" src="song.mp3" loop preload="auto"></audio>

    <div class="actions">
      <button class="play-btn" id="songBtn" type="button">Play Song</button>
      <button class="confetti-btn" id="burstBtn" type="button">Celebrate</button>
    </div>

    <div class="note" id="statusText">Add <b>song.mp3</b> in the same GitHub folder, then tap Play Song.</div>
  </main>

  <script>
    const song = document.getElementById("bdaySong");
    const songBtn = document.getElementById("songBtn");
    const burstBtn = document.getElementById("burstBtn");
    const statusText = document.getElementById("statusText");

    songBtn.addEventListener("click", async () => {
      try {
        if (song.paused) {
          await song.play();
          songBtn.textContent = "Pause Song";
          statusText.textContent = "Playing birthday song...";
        } else {
          song.pause();
          songBtn.textContent = "Play Song";
          statusText.textContent = "Paused.";
        }
      } catch (err) {
        statusText.textContent = "Song file not found. Upload song.mp3 to the repo.";
      }
    });

    function launchConfetti(count = 45) {
      const colors = ["#ff512f", "#ffd700", "#00f5d4", "#ff77e9", "#4cc9f0"];
      for (let i = 0; i < count; i++) {
        const piece = document.createElement("div");
        piece.className = "confetti";
        piece.style.left = Math.random() * 100 + "vw";
        piece.style.background = colors[Math.floor(Math.random() * colors.length)];
        piece.style.animationDuration = (2.2 + Math.random() * 2.3) + "s";
        document.body.appendChild(piece);
        setTimeout(() => piece.remove(), 4600);
      }
    }

    burstBtn.addEventListener("click", () => launchConfetti(60));
    window.addEventListener("load", () => launchConfetti(30));
  </script>
</body>
</html>
