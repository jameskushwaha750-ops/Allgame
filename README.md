<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>James Game</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <style>
    .cell {
      transition: transform 0.2s, background-color 0.3s;
    }
    .cell:hover {
      transform: scale(1.1);
      cursor: pointer;
    }
    .popup {
      background-color: rgba(0, 0, 0, 0.7);
    }
    .popup-content {
      animation: popupScale 0.3s ease-in-out;
    }
    @keyframes popupScale {
      from { transform: scale(0.7); opacity: 0; }
      to { transform: scale(1); opacity: 1; }
    }
  </style>
</head>
<body class="bg-gradient-to-br from-indigo-600 to-pink-500 min-h-screen flex items-center justify-center font-sans">
  <div class="text-center">
    <h1 class="text-4xl font-extrabold text-white mb-3 animate-bounce">🎮 James'Ka Game</h1>
    <p class="text-lg text-yellow-200 mb-6">Tic-Tac-Toe Fun Begins Now!</p>
    <div id="board" class="grid grid-cols-3 gap-2 bg-white p-4 rounded-2xl shadow-xl w-72 mx-auto">
      <!-- Cells inserted by JS -->
    </div>
    <button onclick="restartGame()" class="mt-6 bg-yellow-400 text-black font-bold py-2 px-4 rounded-xl hover:bg-yellow-500 transition duration-300 shadow-md">
      🔄 Restart
    </button>
  </div>

  <!-- Popup -->
  <div id="popup" class="fixed inset-0 flex items-center justify-center popup hidden">
    <div class="bg-white p-6 rounded-2xl shadow-2xl popup-content text-center">
      <h2 id="popupMessage" class="text-2xl font-bold mb-4">Winner!</h2>
      <button onclick="restartGame()" class="bg-green-500 text-white py-2 px-4 rounded hover:bg-green-600 transition">
        Play Again
      </button>
    </div>
  </div>

  <!-- Sounds -->
  <audio id="clickSound" src="https://www.soundjay.com/buttons/sounds/button-16.mp3"></audio>
  <audio id="winSound" src="https://www.soundjay.com/misc/sounds/bell-ringing-05.mp3"></audio>

  <!-- Google AdSense Code -->
  <div class="mt-6 text-center">
    <script async src="https://pagead2.googlesyndication.com/pagead/js/adsbygoogle.js?client=ca-pub-6010445693383536"
     crossorigin="anonymous"></script>
    <ins class="adsbygoogle"
     style="display:block"
     data-ad-format="fluid"
     data-ad-layout-key="-f9+5v+4m-d8+7b"
     data-ad-client="ca-pub-6010445693383536"
     data-ad-slot="8832053348"></ins>
    <script>
     (adsbygoogle = window.adsbygoogle || []).push({});
    </script>
  </div>

  <script>
    const board = document.getElementById("board");
    const popup = document.getElementById("popup");
    const popupMessage = document.getElementById("popupMessage");
    const clickSound = document.getElementById("clickSound");
    const winSound = document.getElementById("winSound");

    let cells = [];
    let currentPlayer = "X";
    let gameActive = true;

    const winCombos = [
      [0,1,2], [3,4,5], [6,7,8],
      [0,3,6], [1,4,7], [2,5,8],
      [0,4,8], [2,4,6]
    ];

    function createBoard() {
      board.innerHTML = "";
      cells = [];
      for (let i = 0; i < 9; i++) {
        const cell = document.createElement("div");
        cell.className = "cell w-20 h-20 flex items-center justify-center text-3xl font-bold text-gray-800 bg-blue-200 hover:bg-blue-300 rounded shadow";
        cell.dataset.index = i;
        cell.addEventListener("click", handleCellClick);
        board.appendChild(cell);
        cells.push(cell);
      }
    }

    function handleCellClick(e) {
      const cell = e.target;
      const index = cell.dataset.index;

      if (!gameActive || cell.textContent !== "") return;

      clickSound.play();
      cell.textContent = currentPlayer;
      cell.classList.add(currentPlayer === "X" ? "text-red-500" : "text-green-500");

      if (checkWin(currentPlayer)) {
        gameActive = false;
        showPopup(`${currentPlayer} Wins! 🎉`);
        winSound.play();
      } else if (isDraw()) {
        gameActive = false;
        showPopup("It's a Draw! 🤝");
      } else {
        currentPlayer = currentPlayer === "X" ? "O" : "X";
      }
    }

    function checkWin(player) {
      return winCombos.some(combo => {
        return combo.every(index => cells[index].textContent === player);
      });
    }

    function isDraw() {
      return cells.every(cell => cell.textContent !== "");
    }

    function showPopup(message) {
      popupMessage.textContent = message;
      popup.classList.remove("hidden");
    }

    function restartGame() {
      currentPlayer = "X";
      gameActive = true;
      popup.classList.add("hidden");
      createBoard();
    }

    // Start the game
    createBoard();
  </script>
</body>
</html>

