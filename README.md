<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Galaxia para Daniela</title>
  <style>
    body {
      margin: 0;
      padding: 0;
      background: radial-gradient(#000, #0a0a0a);
      overflow: hidden;
      font-family: 'Arial', sans-serif;
    }

    .galaxy-container {
      position: relative;
      width: 100vw;
      height: 100vh;
      perspective: 800px;
      overflow: hidden;
    }

    .message {
      position: absolute;
      color: #fff;
      font-size: 18px;
      white-space: nowrap;
      user-select: none;
      pointer-events: none;
      transform-origin: center center;
      animation-name: float;
      animation-timing-function: linear;
      animation-iteration-count: infinite;
    }

    .center {
      position: absolute;
      top: 50%;
      left: 50%;
      transform: translate(-50%, -50%);
      font-size: 36px;
      font-weight: bold;
      color: #ff4d6d;
      text-align: center;
    }

    @keyframes float {
      0% { transform: translate3d(0,0,0) rotateZ(0deg); }
      100% { transform: translate3d(0,0,1000px) rotateZ(360deg); }
    }
  </style>
</head>
<body>
  <div class="galaxy-container">
    <div class="center">Te amo ❤️</div>
  </div>

  <script>
    const messages = [
      "hermosa 🌸","perfecta","te adoro 💖","sos mi todo 💫","te pienso",
      "¿por qué tan linda hoy?","te quiero mucho","te amo mucho ❤️","te extraño 😢",
      "princesa 👑","diosa","reyna","preciosa","bella","divina","sos radiante",
      "sos encantadora","sos maravillosa","tesoro mío","mi cielo brillante","mi vida hermosa",
      "cielo hermoso","sos increíble","amada","amor eterno","cariño",
      "reina bonita","amorcito lindo","tesoro bello","vida linda","sol radiante ☀️",
      "sos impresionante","luna hermosa 🌙","estrella ⭐","hermosa mía","linda mía",
      "preciosa mía","diosa mía","sos única","reina mía","bombón","todo hermoso",
      "amor bello","sol","luna","sos preciosa","diosa","reina","cielo lindo",
      "vida querida","amor mío","linda y tierna","tesoro querido","princesa bella",
      "amor bonito","¿Qué tal tu día? ☕","te quiero","estás bien?","me encantas",
      "me volves feliz","sos adorable","tu risa me alegra","me volves loco",
      "cada día me enamoro más de vos ❤️","me encanta cómo sos","sos inspiradora",
      "tu energía es increíble","sos encantadora y divertida","tu mirada me enamora",
      "sos fascinante","siempre me sorprendes","sos espectacular","sos brillante",
      "me haces sonreír 😄","me encanta todo de vos","sos tierna","sos linda",
      "tu forma de ser me inspira","tu sonrisa me ilumina 😄","tus ojos me hipnotizan",
      "tu belleza me deslumbra","me encantan tus abrazos y mimos","siempre pienso en vos",
      "Cómo te fue hoy? ☕","Espero que estés bien","Te extraño mucho","Qué tal tu día amor?",
      "Cómo estás amor?","Espero que tengas un lindo día","Cómo dormiste?","Te quiero ver feliz",
      "Buen día amor","Qué tal tu tarde?","Sos increíblemente especial","Me encanta cómo sos",
      "Adoro tu forma de ser","Sos mi persona favorita","Sos mi felicidad","Me encanta tu compañía"
    ];

    const container = document.querySelector('.galaxy-container');

    function createMessage(msg) {
      const span = document.createElement('div');
      span.className = 'message';
      span.textContent = msg;

      // Posición inicial aleatoria
      span.style.top = Math.random() * 100 + 'vh';
      span.style.left = Math.random() * 100 + 'vw';

      // Tamaño y rotación aleatoria
      span.style.fontSize = 14 + Math.random() * 12 + 'px';
      span.style.transform = `rotate(${Math.random() * 360}deg)`;

      // Animación aleatoria
      span.style.animationDuration = 15 + Math.random() * 15 + 's';
      span.style.animationDelay = Math.random() * 10 + 's';

      container.appendChild(span);
    }

    function initGalaxy() {
      // Limpiamos cualquier mensaje anterior
      container.querySelectorAll('.message').forEach(m => m.remove());

      // Mezclamos mensajes
      const shuffled = messages.sort(() => Math.random() - 0.5);
      shuffled.forEach(msg => createMessage(msg));
    }

    // Inicializamos la galaxia al cargar
    initGalaxy();

    // Cada 30 segundos se regeneran las posiciones
    setInterval(initGalaxy, 30000);
  </script>
</body>
</html>
