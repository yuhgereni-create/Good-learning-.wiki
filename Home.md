Welcome to the Good-learning- wiki!
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">

  <title>A–Z Learning</title>

  <style>
    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      font-family: Arial, sans-serif;
      background: #0b1020;
      color: white;
      min-height: 100vh;
    }

    header {
      text-align: center;
      padding: 35px 20px;
      background: linear-gradient(135deg, #182848, #4b6cb7);
    }

    header h1 {
      font-size: 42px;
      margin-bottom: 10px;
    }

    header p {
      font-size: 17px;
      opacity: 0.9;
    }

    .container {
      max-width: 1000px;
      margin: auto;
      padding: 30px 20px;
    }

    .alphabet {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(90px, 1fr));
      gap: 15px;
    }

    .letter {
      background: #151d35;
      border: 1px solid #2e3c67;
      border-radius: 15px;
      padding: 25px 10px;
      text-align: center;
      cursor: pointer;
      transition: 0.25s;
    }

    .letter:hover {
      transform: translateY(-7px);
      background: #24345f;
      box-shadow: 0 10px 25px rgba(0,0,0,0.3);
    }

    .letter span {
      display: block;
      font-size: 42px;
      font-weight: bold;
      color: #61dafb;
    }

    .letter small {
      display: block;
      margin-top: 8px;
      color: #ddd;
    }

    .message {
      text-align: center;
      margin-top: 35px;
      padding: 25px;
      background: #151d35;
      border-radius: 15px;
      min-height: 80px;
    }

    footer {
      text-align: center;
      padding: 30px;
      color: #aaa;
    }
  </style>
</head>

<body>

  <header>
    <h1>🔤 A–Z Learning</h1>
    <p>Click a letter to explore the alphabet</p>
  </header>

  <main class="container">

    <div class="alphabet">

      <div class="letter" onclick="showLetter('A', 'Apple')">
        <span>A</span>
        <small>Apple 🍎</small>
      </div>

      <div class="letter" onclick="showLetter('B', 'Ball')">
        <span>B</span>
        <small>Ball ⚽</small>
      </div>

      <div class="letter" onclick="showLetter('C', 'Cat')">
        <span>C</span>
        <small>Cat 🐱</small>
      </div>

      <div class="letter" onclick="showLetter('D', 'Dog')">
        <span>D</span>
        <small>Dog 🐶</small>
      </div>

      <div class="letter" onclick="showLetter('E', 'Elephant')">
        <span>E</span>
        <small>Elephant 🐘</small>
      </div>

      <div class="letter" onclick="showLetter('F', 'Fish')">
        <span>F</span>
        <small>Fish 🐟</small>
      </div>

      <div class="letter" onclick="showLetter('G', 'Giraffe')">
        <span>G</span>
        <small>Giraffe 🦒</small>
      </div>

      <div class="letter" onclick="showLetter('H', 'House')">
        <span>H</span>
        <small>House 🏠</small>
      </div>

      <div class="letter" onclick="showLetter('I', 'Ice cream')">
        <span>I</span>
        <small>Ice cream 🍦</small>
      </div>

      <div class="letter" onclick="showLetter('J', 'Juice')">
        <span>J</span>
        <small>Juice 🧃</small>
      </div>

      <div class="letter" onclick="showLetter('K', 'Kite')">
        <span>K</span>
        <small>Kite 🪁</small>
      </div>

      <div class="letter" onclick="showLetter('L', 'Lion')">
        <span>L</span>
        <small>Lion 🦁</small>
      </div>

      <div class="letter" onclick="showLetter('M', 'Monkey')">
        <span>M</span>
        <small>Monkey 🐒</small>
      </div>

      <div class="letter" onclick="showLetter('N', 'Nest')">
        <span>N</span>
        <small>Nest 🪺</small>
      </div>

      <div class="letter" onclick="showLetter('O', 'Orange')">
        <span>O</span>
        <small>Orange 🍊</small>
      </div>

      <div class="letter" onclick="showLetter('P', 'Panda')">
        <span>P</span>
        <small>Panda 🐼</small>
      </div>

      <div class="letter" onclick="showLetter('Q', 'Queen')">
        <span>Q</span>
        <small>Queen 👑</small>
      </div>

      <div class="letter" onclick="showLetter('R', 'Robot')">
        <span>R</span>
        <small>Robot 🤖</small>
      </div>

      <div class="letter" onclick="showLetter('S', 'Sun')">
        <span>S</span>
        <small>Sun ☀️</small>
      </div>

      <div class="letter" onclick="showLetter('T', 'Tree')">
        <span>T</span>
        <small>Tree 🌳</small>
      </div>

      <div class="letter" onclick="showLetter('U', 'Umbrella')">
        <span>U</span>
        <small>Umbrella ☂️</small>
      </div>

      <div class="letter" onclick="showLetter('V', 'Violin')">
        <span>V</span>
        <small>Violin 🎻</small>
      </div>

      <div class="letter" onclick="showLetter('W', 'Whale')">
        <span>W</span>
        <small>Whale 🐋</small>
      </div>

      <div class="letter" onclick="showLetter('X', 'Xylophone')">
        <span>X</span>
        <small>Xylophone 🎵</small>
      </div>

      <div class="letter" onclick="showLetter('Y', 'Yak')">
        <span>Y</span>
        <small>Yak 🐂</small>
      </div>

      <div class="letter" onclick="showLetter('Z', 'Zebra')">
        <span>Z</span>
        <small>Zebra 🦓</small>
      </div>

    </div>

    <div class="message" id="message">
      👆 Click any letter above!
    </div>

  </main>

  <footer>
    <p>Made while learning web development 🚀</p>
  </footer>

  <script>
    function showLetter(letter, word) {
      document.getElementById("message").innerHTML =
        "You selected <strong>" + letter +
        "</strong> — " + word + "!";
    }
  </script>

</body>
</html>