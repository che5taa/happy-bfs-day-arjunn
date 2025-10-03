<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Happy Boyfriend's Day 💖</title>
  <style>
    body {
      margin: 0;
      font-family: 'Segoe UI', sans-serif;
      text-align: center;
      background: url('download.png') repeat;
      background-size: 200px;
      min-height: 100vh;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: flex-start;
      color: #4a2b3b;
    }
    header {
      background: rgba(255, 255, 255, 0.8);
      border-radius: 16px;
      padding: 20px;
      margin-top: 20px;
      box-shadow: 0 8px 20px rgba(0,0,0,0.1);
    }
    h1 {
      color: #ff4d94;
      font-size: 2rem;
    }
    .game {
      background: rgba(255, 255, 255, 0.9);
      border-radius: 20px;
      margin: 30px;
      padding: 20px;
      max-width: 500px;
      box-shadow: 0 10px 30px rgba(0,0,0,0.15);
    }
    .btn {
      background: #ff4d94;
      color: white;
      border: none;
      padding: 10px 16px;
      border-radius: 12px;
      font-weight: bold;
      cursor: pointer;
      margin: 6px;
    }
    .btn:hover {
      background: #e63b80;
    }
    .heart {
      font-size: 2rem;
      position: absolute;
      animation: floatUp 4s linear forwards;
    }
    @keyframes floatUp {
      from { transform: translateY(0); opacity: 1; }
      to { transform: translateY(-500px); opacity: 0; }
    }
  </style>
</head>
<body>
  <header>
    <h1>💝 Happy Boyfriend's Day 💝</h1>
    <p>Here’s a Hello Kitty–themed surprise with a fun little game for you!</p>
  </header>

  <div class="game">
    <h2>Heart Pop Game</h2>
    <p>Click the button to make hearts appear. Try to catch as many as you can by clicking them!</p>
    <button class="btn" onclick="startGame()">Start Game</button>
    <p>Score: <span id="score">0</span></p>
  </div>

  <script>
    let score = 0;
    function startGame() {
      const interval = setInterval(() => {
        const heart = document.createElement('div');
        heart.classList.add('heart');
        heart.textContent = '💖';
        heart.style.left = Math.random() * window.innerWidth + 'px';
        heart.style.bottom = '0px';
        heart.onclick = () => {
          score++;
          document.getElementById('score').textContent = score;
          heart.remove();
        };
        document.body.appendChild(heart);
        setTimeout(() => heart.remove(), 4000);
      }, 800);
      setTimeout(() => clearInterval(interval), 20000);
    }
  </script>
</body>
</html>
