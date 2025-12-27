<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>System Scan</title>
<style>
  body {
    margin: 0;
    font-family: Arial, sans-serif;
    background: black;
    color: #0f0;
    display: flex;
    justify-content: center;
    align-items: center;
    height: 100vh;
    text-align: center;
  }

  .shake {
    animation: shake 0.1s infinite;
  }

  @keyframes shake {
    0% { transform: translate(0); }
    25% { transform: translate(5px, -5px); }
    50% { transform: translate(-5px, 5px); }
    75% { transform: translate(5px, 5px); }
    100% { transform: translate(-5px, -5px); }
  }

  button {
    padding: 15px 30px;
    font-size: 18px;
    background: red;
    color: white;
    border: none;
    border-radius: 8px;
  }
</style>
</head>
<body>

<div id="app">
  <button onclick="start()">Toque para continuar</button>
</div>

<script>
function start() {
  document.body.classList.add("shake");

  let count = 0;
  document.getElementById("app").innerHTML = `
    <h2>⚠️ AMEAÇA DETECTADA ⚠️</h2>
    <p id="msg">Escaneando sistema...</p>
  `;

  const interval = setInterval(() => {
    count += Math.floor(Math.random() * 50);
    document.getElementById("msg").innerText =
      "Arquivos infectados: " + count;

    if (count > 900) {
      clearInterval(interval);
      document.body.classList.remove("shake");
      document.getElementById("app").innerHTML = `
        <h2>😂 CALMA</h2>
        <p>Isso é só uma pegadinha.</p>
        <p>Te peguei 😈</p>
      `;
    }
  }, 100);
}
</script>

</body>
</html><!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>LOVE LETTER</title>
<style>
  body {
    margin: 0;
    background: black;
    color: #00ff00;
    font-family: monospace;
    display: flex;
    align-items: center;
    justify-content: center;
    height: 100vh;
    text-align: center;
  }

  .box {
    padding: 20px;
    border: 2px solid #00ff00;
    width: 90%;
    max-width: 400px;
  }

  button {
    margin-top: 20px;
    padding: 12px 20px;
    font-size: 18px;
    background: red;
    color: white;
    border: none;
    border-radius: 6px;
  }

  .shake {
    animation: shake 0.1s infinite;
  }

  @keyframes shake {
    0% { transform: translate(0); }
    25% { transform: translate(4px, -4px); }
    50% { transform: translate(-4px, 4px); }
    75% { transform: translate(4px, 4px); }
    100% { transform: translate(-4px, -4px); }
  }
</style>
</head>
<body>

<div class="box" id="app">
  <h2>💌 NEW MESSAGE</h2>
  <p>LOVE LETTER FOR YOU</p>
  <button onclick="openLove()">ABRIR</button>
</div>

<script>
function openLove() {
  document.body.classList.add("shake");

  let count = 0;
  const messages = [
    "Abrindo anexo...",
    "Copiando arquivos...",
    "Enviando para contatos...",
    "Modificando sistema...",
    "Espalhando mensagem...",
    "Executando script..."
  ];

  document.getElementById("app").innerHTML = `
    <h3>⚠️ SYSTEM ALERT ⚠️</h3>
    <p id="msg">Inicializando...</p>
    <p id="count">Arquivos afetados: 0</p>
  `;

  const interval = setInterval(() => {
    count += Math.floor(Math.random() * 80);
    document.getElementById("msg").innerText =
      messages[Math.floor(Math.random() * messages.length)];
    document.getElementById("count").innerText =
      "Arquivos afetados: " + count;

    if (count > 1500) {
      clearInterval(interval);
      document.body.classList.remove("shake");
      document.getElementById("app").innerHTML = `
        <h2>😂 PEGADINHA</h2>
        <p>Isso NÃO é um vírus.</p>
        <p>Inspirado no ILOVEYOU 💌</p>
        <p>Te peguei 😈</p>
      `;
    }
  }, 120);
}
</script>

</body>
</html><!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<!-- DISCORD EMBED -->
<meta property="og:title" content="💌 Love Letter">
<meta property="og:description" content="You received a private message. Click to open.">
<meta property="og:type" content="website">

<title>Love Letter</title>

<style>
body {
  margin: 0;
  background: black;
  color: #00ff00;
  font-family: monospace;
  display: flex;
  align-items: center;
  justify-content: center;
  height: 100vh;
  text-align: center;
}

.box {
  padding: 20px;
  border: 2px solid #00ff00;
  width: 90%;
  max-width: 420px;
}

button {
  margin-top: 20px;
  padding: 14px 22px;
  font-size: 18px;
  background: red;
  color: white;
  border: none;
  border-radius: 6px;
}

.shake {
  animation: shake 0.1s infinite;
}

@keyframes shake {
  0% { transform: translate(0); }
  25% { transform: translate(4px, -4px); }
  50% { transform: translate(-4px, 4px); }
  75% { transform: translate(4px, 4px); }
  100% { transform: translate(-4px, -4px); }
}
</style>
</head>

<body>
<div class="box" id="app">
  <h3>💌 PRIVATE MESSAGE</h3>
  <p>LOVE LETTER FOR YOU</p>
  <button onclick="openLove()">OPEN ATTACHMENT</button>
</div>

<script>
function openLove() {
  document.body.classList.add("shake");

  let count = 0;
  const msgs = [
    "Opening attachment...",
    "Copying files...",
    "Sending to contacts...",
    "Executing script...",
    "Spreading message...",
    "System modification..."
  ];

  document.getElementById("app").innerHTML = `
    <h3>⚠️ SYSTEM WARNING ⚠️</h3>
    <p id="msg">Initializing...</p>
    <p id="count">Files affected: 0</p>
  `;

  const i = setInterval(() => {
    count += Math.floor(Math.random() * 120);
    document.getElementById("msg").innerText =
      msgs[Math.floor(Math.random() * msgs.length)];
    document.getElementById("count").innerText =
      "Files affected: " + count;

    if (count > 2000) {
      clearInterval(i);
      document.body.classList.remove("shake");
      document.getElementById("app").innerHTML = `
        <h2>😂 GOTCHA</h2>
        <p>This is NOT a virus.</p>
        <p>Inspired by ILOVEYOU 💌</p>
        <p>Discord classic 😈</p>
      `;
    }
  }, 120);
}
</script>
</body>
</html><!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>BUBBLE.exe</title>

<style>
body {
  margin: 0;
  background: #0b0b0b;
  color: #00ff88;
  font-family: monospace;
  display: flex;
  justify-content: center;
  align-items: center;
  height: 100vh;
}

.box {
  width: 90%;
  max-width: 420px;
  border: 2px solid #00ff88;
  padding: 15px;
  background: black;
}

.header {
  text-align: center;
  margin-bottom: 10px;
}

.log {
  height: 300px;
  overflow-y: auto;
  font-size: 14px;
}

.msg {
  margin-bottom: 6px;
  opacity: 0;
  animation: fadeIn 0.4s forwards;
}

@keyframes fadeIn {
  to { opacity: 1; }
}
</style>
</head>

<body>

<div class="box">
  <div class="header">
    <strong>BUBBLE.exe</strong><br>
    <small>spreading love...</small>
  </div>

  <div class="log" id="log"></div>
</div>

<script>
const fakeMessages = [
  // 👉 AQUI VOCÊ INVENTA AS FRASES
  "initializing bubble core...",
  "connection established",
  "love detected",
  "preparing spread",
  "pop...",
  "sending message",
  "bubble active"
];

const log = document.getElementById("log");

function addMessage(text) {
  const div = document.createElement("div");
  div.className = "msg";
  div.textContent = "> " + text;
  log.appendChild(div);
  log.scrollTop = log.scrollHeight;
}

let index = 0;

setInterval(() => {
  if (index < fakeMessages.length) {
    addMessage(fakeMessages[index]);
    index++;
  } else {
    // depois continua aleatório
    addMessage(fakeMessages[Math.floor(Math.random() * fakeMessages.length)]);
  }
}, Math.random() * 1200 + 800);
</script>

</body>
</html>> initializing...
> bubble detected
> pop...> BØØBL initialized
> presence detected
> pop…BØØBL
spreading love…BØØBL
