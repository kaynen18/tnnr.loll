StreetLegendsApp/<!DOCTYPE html>
<html>
<head>
<title>Street Legends — Test Build</title>
<meta name="viewport" content="width=device-width, initial-scale=1">

<style>
  body { margin:0; background:#111; color:white; font-family:Arial; overflow:hidden; }

  /* Splash Screen */
  #splash {
    position:fixed; top:0; left:0; width:100%; height:100%;
    background:#000; display:flex; flex-direction:column;
    justify-content:center; align-items:center; z-index:9999;
  }
  #splash h1 { font-size:40px; margin:0; }
  #splash p { font-size:20px; margin-top:10px; color:#ccc; }
  #loading {
    margin-top:30px; width:40px; height:40px;
    border:5px solid #444; border-top:5px solid #e00000;
    border-radius:50%; animation:spin 1s linear infinite;
  }
  @keyframes spin { 100% { transform:rotate(360deg); } }

  /* Game Canvas */
  canvas { background:#222; display:none; }

  /* Buttons */
  .btn {
    width:70px; height:70px; background:#444; border-radius:50%;
    display:flex; justify-content:center; align-items:center;
    color:white; font-size:26px; user-select:none;
    box-shadow:0 0 10px #000;
  }
  #controls {
    position:fixed; bottom:20px; left:50%; transform:translateX(-50%);
    display:none; gap:20px;
  }

  /* Menu Buttons */
  #menu {
    position:fixed; top:20px; left:20px; display:none; flex-direction:column; gap:10px;
  }
  .menuBtn {
    background:#333; padding:10px 20px; border-radius:8px; font-size:18px;
  }

  /* Panels */
  .panel {
    position:fixed; top:0; right:0; width:80%; height:100%;
    background:#000d; padding:20px; display:none; overflow-y:auto;
  }
  .panel h2 { margin-top:0; }

  textarea {
    width:100%; height:120px; border:none; border-radius:10px; padding:10px;
  }
  button {
    padding:10px 20px; background:#e00000; border:none; border-radius:8px; color:white;
    margin-top:10px;
  }
</style>
</head>
<body>

<!-- Splash Screen -->
<div id="splash">
  <h1>Street Legends</h1>
  <p>Created by Kayne</p>
  <div id="loading"></div>
</div>

<!-- Game Canvas -->
<canvas id="game" width="900" height="600"></canvas>

<!-- Controls -->
<div id="controls">
  <div class="btn" id="left">←</div>
  <div class="btn" id="right">→</div>
  <div class="btn" id="gas">▲</div>
  <div class="btn" id="brake">■</div>
</div>

<!-- Menu -->
<div id="menu">
  <div class="menuBtn" onclick="openPanel('settingsPanel')">⚙ Settings</div>
  <div class="menuBtn" onclick="openPanel('bugPanel')">🐞 Report Bug</div>
  <div class="menuBtn" onclick="openPanel('updatePanel')">🔄 Check Updates</div>
  <div class="menuBtn" onclick="openPanel('carsPanel')">🚘 Download Cars</div>
</div>

<!-- Settings Panel -->
<div id="settingsPanel" class="panel">
  <h2>Settings</h2>
  <button onclick="alert('Graphics set to High')">Graphics: High</button>
  <button onclick="alert('Graphics set to Medium')">Graphics: Medium</button>
  <button onclick="alert('Graphics set to Low')">Graphics: Low</button>
  <button onclick="closePanel()">Close</button>
</div>

<!-- Bug Report Panel -->
<div id="bugPanel" class="panel">
  <h2>Report a Bug</h2>
  <textarea placeholder="Describe the issue..."></textarea>
  <button onclick="alert('Bug report sent!')"><!DOCTYPE html>
<html>
<head>
<title>Street Legends — Test Build</title>
<meta name="viewport" content="width=device-width, initial-scale=1">

<style>
  body { margin:0; background:#111; color:white; font-family:Arial; overflow:hidden; }

  /* Splash Screen */
  #splash {
    position:fixed; top:0; left:0; width:100%; height:100%;
    background:#000; display:flex; flex-direction:column;
    justify-content:center; align-items:center; z-index:9999;
  }
  #splash h1 { font-size:40px; margin:0; }
  #splash p { font-size:20px; margin-top:10px; color:#ccc; }
  #loading {
    margin-top:30px; width:40px; height:40px;
    border:5px solid #444; border-top:5px solid #e00000;
    border-radius:50%; animation:spin 1s linear infinite;
  }
  @keyframes spin { 100% { transform:rotate(360deg); } }

  /* Game Canvas */
  canvas { background:#222; display:none; }

  /* Buttons */
  .btn {
    width:70px; height:70px; background:#444; border-radius:50%;
    display:flex; justify-content:center; align-items:center;
    color:white; font-size:26px; user-select:none;
    box-shadow:0 0 10px #000;
  }
  #controls {
    position:fixed; bottom:20px; left:50%; transform:translateX(-50%);
    display:none; gap:20px;
  }

  /* Menu Buttons */
  #menu {
    position:fixed; top:20px; left:20px; display:none; flex-direction:column; gap:10px;
  }
  .menuBtn {
    background:#333; padding:10px 20px; border-radius:8px; font-size:18px;
  }

  /* Panels */
  .panel {
    position:fixed; top:0; right:0; width:80%; height:100%;
    background:#000d; padding:20px; display:none; overflow-y:auto;
  }
  .panel h2 { margin-top:0; }

  textarea {
    width:100%; height:120px; border:none; border-radius:10px; padding:10px;
  }
  button {
    padding:10px 20px; background:#e00000; border:none; border-radius:8px; color:white;
    margin-top:10px;
  }
</style>
</head>
<body>

<!-- Splash Screen -->
<div id="splash">
  <h1>Street Legends</h1>
  <p>Created by Kayne</p>
  <div id="loading"></div>
</div>

<!-- Game Canvas -->
<canvas id="game" width="900" height="600"></canvas>

<!-- Controls -->
<div id="controls">
  <div class="btn" id="left">←</div>
  <div class="btn" id="right">→</div>
  <div class="btn" id="gas">▲</div>
  <div class="btn" id="brake">■</div>
</div>

<!-- Menu -->
<div id="menu">
  <div class="menuBtn" onclick="openPanel('settingsPanel')">⚙ Settings</div>
  <div class="menuBtn" onclick="openPanel('bugPanel')">🐞 Report Bug</div>
  <div class="menuBtn" onclick="openPanel('updatePanel')">🔄 Check Updates</div>
  <div class="menuBtn" onclick="openPanel('carsPanel')">🚘 Download Cars</div>
</div>

<!-- Settings Panel -->
<div id="settingsPanel" class="panel">
  <h2>Settings</h2>
  <button onclick="alert('Graphics set to High')">Graphics: High</button>
  <button onclick="alert('Graphics set to Medium')">Graphics: Medium</button>
  <button onclick="alert('Graphics set to Low')">Graphics: Low</button>
  <button onclick="closePanel()">Close</button>
</div>

<!-- Bug Report Panel -->
<div id="bugPanel" class="panel">
  <h2>Report a Bug</h2>
  <textarea placeholder="Describe the issue..."></textarea>
  <button onclick="alert('Bug report sent!')">Submit</button>
  <button onclick="closePanel()">Close</button>
</div>

<!-- Update Checker Panel -->
<div id="updatePanel" class="panel">
  <h2>Check for Updates</h2>
  <p>Current Version: 0.2</p>
  <button onclick="alert('No updates available — you are on the latest version!')">Check</button>
  <button onclick="closePanel()">Close</button>
</div>

<!-- Download Cars Panel -->
<div id="carsPanel" class="panel">
  <h2>Download New Cars</h2>
  <button onclick="alert('Downloaded: Skyline R34')">Skyline R34</button>
  <button onclick="alert('Downloaded: Supra MK4')">Supra MK4</button>
  <button onclick="alert('Downloaded: RX7 FD')">RX7 FD</button>
  <button onclick="closePanel()">Close</button>
</div>

<script>
/* Splash Screen */
setTimeout(() => {
  document.getElementById("splash").style.display = "none";
  document.getElementById("game").style.display = "block";
  document.getElementById("controls").style.display = "flex";
  document.getElementById("menu").style.display = "flex";
}, 2500);

/* Panels */
function openPanel(id) {
  document.getElementById(id).style.display = "block";
}
function closePanel() {
  document.querySelectorAll('.panel').forEach(p => p.style.display = "none");
}

/* Game Logic (same as your prototype) */
const canvas = document.getElementById("game");
const ctx = canvas.getContext("2d");

let car = { x:450, y:500, angle:0, speed:0, maxSpeed:7, accel:0.25, friction:0.06, turnSpeed:0.045 };

let keys = { left:false, right:false, up:false, down:false };

document.addEventListener("keydown", e => {
  if(["ArrowLeft","a"].includes(e.key)) keys.left = true;
  if(["ArrowRight","d"].includes(e.key)) keys.right = true;
  if(["ArrowUp","w"].includes(e.key)) keys.up = true;
  if(["ArrowDown","s"].includes(e.key)) keys.down = true;
});
document.addEventListener("keyup", e => {
  if(["ArrowLeft","a"].includes(e.key)) keys.left = false;
  if(["ArrowRight","d"].includes(e.key)) keys.right = false;
  if(["ArrowUp","w"].includes(e.key)) keys.up = false;
  if(["ArrowDown","s"].includes(e.key)) keys.down = false;
});

function bindTouch(id, key) {
  const el = document.getElementById(id);
  el.addEventListener("touchstart", () => keys[key] = true);
  el.addEventListener("touchend", () => keys[key] = false);
}
bindTouch("left","left");
bindTouch("right","right");
bindTouch("gas","up");
bindTouch("brake","down");

function update() {
  if(keys.up) car.speed += car.accel;
  if(keys.down) car.speed -= car.accel * 0.7;

  car.speed = Math.max(Math.min(car.speed, car.maxSpeed), -car.maxSpeed/2);

  let steerFactor = (car.speed / car.maxSpeed);
  if(keys.left) car.angle -= car.turnSpeed * steerFactor;
  if(keys.right) car.angle += car.turnSpeed * steerFactor;

  car.x += Math.sin(car.angle) * car.speed;
  car.y -= Math.cos(car.angle) * car.speed;

  if(car.speed > 0) car.speed -= car.friction;
  if(car.speed < 0) car.speed += car.friction;
}

function drawRoad() {
  ctx.fillStyle = "#444";
  ctx.fillRect(200, 0, 500, 600);

  ctx.strokeStyle = "yellow";
  ctx.lineWidth = 4;
  ctx.setLineDash([25, 25]);
  ctx.beginPath();
  ctx.moveTo(450, 0);
  ctx.lineTo(450, 600);
  ctx.stroke();
}

function drawCar() {
  ctx.save();
  ctx.translate(car.x, car.y);
  ctx.rotate(car.angle);
  ctx.fillStyle = "#e00000";
  ctx.fillRect(-20, -40, 40, 80);
  ctx.restore();
}

function loop() {
  ctx.clearRect(0, 0, canvas.width, canvas.height);
  drawRoad();
  update();
  drawCar();
  requestAnimationFrame(loop);
}

loop();
</script>

</body>
</html><!DOCTYPE html>
<html>
<head>
<title>Street Legends — Test Build</title>