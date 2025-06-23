# Para-a-Clarinha

Para a Clarinha 

<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <title>Para a Clarinha</title>
  <style>
    body {
      text-align: center;
      margin-top: 80px;
      font-family: Arial, sans-serif;
      background-color: #fdf6e3;
    }

    h1 {
      font-size: 28px;
      margin-bottom: 50px;
    }

    .button-container {
      position: relative;
      width: 100%;
      height: 250px;
      max-width: 400px;
      margin: 0 auto;
    }

    button {
      padding: 15px 25px;
      font-size: 18px;
      cursor: pointer;
      margin: 10px;
      border-radius: 8px;
      border: none;
      transition: 0.2s;
      position: absolute;
    }

    #sim {
      background-color: #4CAF50;
      color: white;
      top: 20px;
      left: 50px;
    }

    #nao {
      background-color: #ff4d4d;
      color: white;
      bottom: 20px;
      left: 50%;
      transform: translateX(-50%);
      position: absolute;
    }
  </style>
</head>
<body>
  <h1>Você quer saber algo muito secreto?</h1>
  <div class="button-container">
    <button id="sim">Sim</button>
    <button id="nao" onclick="abrirNota()">Não</button>
  </div>

  <script>
    const simButton = document.getElementById("sim");
    const container = document.querySelector(".button-container");

    function getRandomPosition() {
      const maxX = container.clientWidth - simButton.offsetWidth;
      const maxY = container.clientHeight - simButton.offsetHeight;
      const randomX = Math.floor(Math.random() * maxX);
      const randomY = Math.floor(Math.random() * maxY);
      return { x: randomX, y: randomY };
    }

    function moveButton() {
      const pos = getRandomPosition();
      simButton.style.left = pos.x + "px";
      simButton.style.top = pos.y + "px";
    }

    // Evento para mouse
    simButton.addEventListener("mouseover", moveButton);

    // Evento para toque no celular
    simButton.addEventListener("touchstart", function (e) {
      e.preventDefault();
      moveButton();
    });

    // Abre o link ao clicar em "Não"
    function abrirNota() {
      window.open("https://pt.anotepad.com/notes/ryy935fh", "_blank");
    }
  </script>
</body>
</html>
