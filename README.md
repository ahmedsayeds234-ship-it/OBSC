# OBSC
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Obscura Protocol</title>
  <style>
    body {
      font-family: "Orbitron", sans-serif;
      background: #000;
      color: #eee;
      margin: 0;
      padding: 0;
      overflow-x: hidden;
    }
    canvas {
      position: fixed;
      top: 0;
      left: 0;
      z-index: -1;
    }
    header {
      text-align: center;
      padding: 50px 20px;
      background: rgba(0, 0, 0, 0.7);
    }
    header h1 {
      font-size: 3rem;
      color: #9d00ff;
      text-shadow: 0 0 10px #9d00ff, 0 0 20px #00ffea;
    }
    header p {
      font-size: 1.2rem;
      color: #bbb;
    }
    section {
      padding: 40px 20px;
      max-width: 900px;
      margin: auto;
    }
    h2 {
      color: #00ffea;
      margin-bottom: 10px;
      text-shadow: 0 0 5px #00ffea;
    }
    .progress-container {
      background: rgba(20, 20, 20, 0.8);
      border-radius: 8px;
      margin-bottom: 30px;
      padding: 20px;
      box-shadow: 0 0 15px rgba(0,255,234,0.2);
    }
    .progress-bar {
      height: 20px;
      background: #222;
      border-radius: 10px;
      overflow: hidden;
      margin-top: 10px;
    }
    .progress-fill {
      height: 100%;
      background: linear-gradient(90deg, #9d00ff, #00ffea);
      width: 0;
      transition: width 2s;
    }
    footer {
      text-align: center;
      padding: 20px;
      background: rgba(0, 0, 0, 0.7);
      font-size: 0.9rem;
      color: #555;
    }
  </style>
</head>
<body>
  <canvas id="matrix"></canvas>

  <header>
    <h1>🌑 Obscura Protocol</h1>
    <p>Privacy • Decentralization • Professional Development</p>
  </header>

  <section>
    <div class="progress-container">
      <h2>Step 1: The Reveal</h2>
      <p>Initial teaser and awareness — brand visuals and crypto community announcement.</p>
      <div class="progress-bar"><div class="progress-fill" data-progress="100%"></div></div>
    </div>

    <div class="progress-container">
      <h2>Step 2: Vision & Manifesto</h2>
      <p>Publish protocol manifesto: privacy-first, DAO governance, NFT access keys.</p>
      <div class="progress-bar"><div class="progress-fill" data-progress="90%"></div></div>
    </div>

    <div class="progress-container">
      <h2>Step 3: Community Onboarding</h2>
      <p>Discord/Telegram launch, early adopter NFT keys, whitelist process.</p>
      <div class="progress-bar"><div class="progress-fill" data-progress="76%"></div></div>
    </div>

    <div class="progress-container">
      <h2>Step 4: Technical Foundations</h2>
      <p>Core privacy architecture, DAO setup, NFT utility framework.</p>
      <div class="progress-bar"><div class="progress-fill" data-progress="65%"></div></div>
    </div>

    <div class="progress-container">
      <h2>Step 5: Launch Preparations</h2>
      <p>Smart contract audits, DEX listing readiness, tokenomics finalized.</p>
      <div class="progress-bar"><div class="progress-fill" data-progress="42%"></div></div>
    </div>

    <div class="progress-container">
      <h2>Step 6: Public Launch</h2>
      <p>Token goes live on PumpFun/DEX, initial marketing campaign.</p>
      <div class="progress-bar"><div class="progress-fill" data-progress="25%"></div></div>
    </div>

    <div class="progress-container">
      <h2>Step 7: Long-Term Roadmap</h2>
      <p>Dev logs, AI/DeFi integrations, partnerships, story/lore engagement.</p>
      <div class="progress-bar"><div class="progress-fill" data-progress="12%"></div></div>
    </div>
  </section>

  <footer>
    © 2025 Obscura Protocol • Built in the Shadows 🌑
  </footer>

  <script>
    // MATRIX BACKGROUND
    const canvas = document.getElementById("matrix");
    const ctx = canvas.getContext("2d");
    canvas.height = window.innerHeight;
    canvas.width = window.innerWidth;

    const chars = "01░▒▓█◎◇◆◈⊗◉◌◍⊙◊";
    const fontSize = 14;
    const columns = canvas.width / fontSize;
    const drops = [];

    for (let x = 0; x < columns; x++) {
      drops[x] = 1;
    }

    function drawMatrix() {
      ctx.fillStyle = "rgba(0, 0, 0, 0.05)";
      ctx.fillRect(0, 0, canvas.width, canvas.height);
      ctx.fillStyle = "#00ffea";
      ctx.font = fontSize + "px monospace";
      for (let i = 0; i < drops.length; i++) {
        const text = chars.charAt(Math.floor(Math.random() * chars.length));
        ctx.fillText(text, i * fontSize, drops[i] * fontSize);
        if (drops[i] * fontSize > canvas.height && Math.random() > 0.975) drops[i] = 0;
        drops[i]++;
      }
    }
    setInterval(drawMatrix, 33);
    window.addEventListener("resize", () => {
      canvas.height = window.innerHeight;
      canvas.width = window.innerWidth;
    });

    // Animate progress bars
    const progressFills = document.querySelectorAll('.progress-fill');
    progressFills.forEach(bar => {
      const width = bar.getAttribute('data-progress');
      setTimeout(() => { bar.style.width = width; }, 500);
    });
  </script>
</body>
</html>
