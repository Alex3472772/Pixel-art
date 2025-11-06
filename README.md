# Pixel-art
<!DOCTYPE html>
<html lang="fr">
<head>
  <meta charset="UTF-8">
  <title>Pixel Art Magique</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      text-align: center;
      margin: 10px;
    }

    #controls {
      margin-bottom: 10px;
    }

    #grid {
      display: grid;
      grid-template-columns: repeat(16, 20px);
      grid-template-rows: repeat(16, 20px);
      gap: 1px;
      justify-content: center;
      margin-top: 10px;
      touch-action: none;
    }

    .pixel {
      width: 20px;
      height: 20px;
      background-color: white;
      border: 1px solid #ccc;
    }

    button {
      margin: 5px;
      padding: 5px 10px;
    }

    .color-inputs {
      margin-top: 10px;
    }

    .speed-control {
      margin-top: 10px;
    }
  </style>
</head>
<body>
  <h1>🎨 Pixel Art Magique</h1>
  <div id="controls">
    <input type="color" id="colorPicker" value="#000000">
    <button onclick="setMode('draw')">🖌️ Dessiner</button>
    <button onclick="setMode('erase')">🧽 Gomme</button>
    <button onclick="setMode('magic')">✨ Étoile</button>
    <button onclick="setMode('crystal')">🔷 Cristal</button>
    <button onclick="setMode('flame')">🔥 Flamme</button>
    <button onclick="setMode('neon')">🌌 Néon</button>
    <button onclick="setMode('ice')">❄️ Glace</button>
    <button onclick="setMode('rainbow')">🌈 Arc-en-ciel</button>
    <button onclick="setMode('holo')">🪩 Holographique</button>
    <button onclick="setMode('hypno')">🌀 Hypnose</button>
    <button onclick="setMode('fabric')">🧵 Tissu</button>
    <button onclick="setMode('cosmos')">🪐 Cosmos</button>
    <button onclick="fillGrid()">🪄 Remplir</button>
    <button onclick="clearGrid()">🗑️ Effacer</button>
    <button onclick="undo()">↩️ Retour</button>
    <button onclick="addFrame()">➕ Ajouter une frame</button>
    <button onclick="playAnimation()">▶️ Lire l’animation</button>
    <button onclick="resetFrames()">🗑️ Réinitialiser les frames</button>
  </div>

  <div class="color-inputs">
    <label>🎨 Dégradé magique :</label>
    <input type="color" id="gradColor1" value="#ff00ff">
    <input type="color" id="gradColor2" value="#00ffff">
    <button onclick="applyGradient()">Appliquer</button>
  </div>

  <div class="speed-control">
    <label for="speedRange">⏱️ Vitesse animation :</label>
    <input type="range" id="speedRange" min="100" max="2000" step="100" value="500">
    <span id="speedValue">500ms</span>
  </div>

  <div id="grid"></div>
  <script>
  let mode = "draw";
  let history = [];
  let frames = [];
  let animationInterval = null;
  let isTouching = false;

  const grid = document.getElementById("grid");
  const colorPicker = document.getElementById("colorPicker");
  const speedRange = document.getElementById("speedRange");
  const speedValue = document.getElementById("speedValue");

  const effects = {
    magic: "radial-gradient(white 1px, transparent 1px)",
    crystal: "repeating-linear-gradient(45deg, white 1px, transparent 2px)",
    flame: "radial-gradient(circle at center, orange 1px, transparent 2px)",
    neon: "repeating-linear-gradient(0deg, white 1px, transparent 2px)",
    ice: "repeating-linear-gradient(135deg, white 1px, transparent 2px)",
    rainbow: "repeating-linear-gradient(90deg, red, orange, yellow, green, blue, indigo, violet)",
    holo: "repeating-linear-gradient(45deg, #ccc 1px, transparent 2px)",
    hypno: "radial-gradient(circle, white 1px, transparent 2px)",
    fabric: "repeating-linear-gradient(90deg, white 1px, transparent 2px), repeating-linear-gradient(0deg, white 1px, transparent 2px)",
    cosmos: "radial-gradient(circle, white 1px, transparent 3px)"
  };

  function setMode(newMode) {
    mode = newMode;
  }

  function createGrid(size = 16) {
    for (let i = 0; i < size * size; i++) {
      const pixel = document.createElement("div");
      pixel.classList.add("pixel");

      // Souris
      pixel.addEventListener("mousedown", () => {
        isTouching = true;
        paint(pixel);
      });

      pixel.addEventListener("mouseover", () => {
        if (isTouching) paint(pixel);
      });

      document.addEventListener("mouseup", () => {
        isTouching = false;
      });

      // Tactile Android
      pixel.addEventListener("touchstart", (e) => {
        e.preventDefault();
        isTouching = true;
        paint(pixel);
      });

      pixel.addEventListener("touchmove", (e) => {
        e.preventDefault();
        const touch = e.touches[0];
        const target = document.elementFromPoint(touch.clientX, touch.clientY);
        if (target && target.classList.contains("pixel")) {
          paint(target);
        }
      });

      pixel.addEventListener("touchend", () => {
        isTouching = false;
      });

      grid.appendChild(pixel);
    }
  }

  function paint(pixel) {
    const color = colorPicker.value;
    pixel.style.backgroundColor = color;

    if (mode === "draw") {
      pixel.style.backgroundImage = "";
    } else if (mode === "erase") {
      pixel.style.backgroundColor = "white";
      pixel.style.backgroundImage = "";
    } else if (effects[mode]) {
      pixel.style.backgroundImage = effects[mode];
      pixel.style.backgroundSize = "4px 4px";
    }

    history.push(pixel);
  }

  function undo() {
    const lastPixel = history.pop();
    if (lastPixel) {
      lastPixel.style.backgroundColor = "white";
      lastPixel.style.backgroundImage = "";
    }
  }

  function clearGrid() {
    document.querySelectorAll(".pixel").forEach(p => {
      p.style.backgroundColor = "white";
      p.style.backgroundImage = "";
    });
    history = [];
  }

  function fillGrid() {
    const pixels = document.querySelectorAll(".pixel");
    const color = colorPicker.value;

    pixels.forEach(pixel => {
      if (mode === "draw") {
        pixel.style.backgroundColor = color;
        pixel.style.backgroundImage = "";
      } else if (mode === "erase") {
        pixel.style.backgroundColor = "white";
        pixel.style.backgroundImage = "";
      } else if (effects[mode]) {
        pixel.style.backgroundColor = color;
        pixel.style.backgroundImage = effects[mode];
        pixel.style.backgroundSize = "4px 4px";
      }
    });
  }

  function hexToRgb(hex) {
    const bigint = parseInt(hex.slice(1), 16);
    return {
      r: (bigint >> 16) & 255,
      g: (bigint >> 8) & 255,
      b: bigint & 255
    };
  }

  function applyGradient() {
    const c1Hex = document.getElementById("gradColor1").value;
    const c2Hex = document.getElementById("gradColor2").value;
    const c1 = hexToRgb(c1Hex);
    const c2 = hexToRgb(c2Hex);
    const pixels = document.querySelectorAll(".pixel");
    const steps = pixels.length;
    for (let i = 0; i < steps; i++) {
      const ratio = i / steps;
      const r = Math.round((1 - ratio) * c1.r + ratio * c2.r);
      const g = Math.round((1 - ratio) * c1.g + ratio * c2.g);
      const b = Math.round((1 - ratio) * c1.b + ratio * c2.b);
      pixels[i].style.backgroundColor = `rgb(${r},${g},${b})`;
      pixels[i].style.backgroundImage = "";
    }
  }

  function getCurrentFrame() {
    const pixels = document.querySelectorAll(".pixel");
    return Array.from(pixels).map(p => ({
      color: p.style.backgroundColor,
      image: p.style.backgroundImage,
      size: p.style.backgroundSize
    }));
  }

  function applyFrame(frame) {
    const pixels = document.querySelectorAll(".pixel");
    frame.forEach((data, i) => {
      pixels[i].style.backgroundColor = data.color;
      pixels[i].style.backgroundImage = data.image;
      pixels[i].style.backgroundSize = data.size;
    });
  }

  function addFrame() {
    frames.push(getCurrentFrame());
    alert(`✅ Frame ${frames.length} ajoutée !`);
  }

  function playAnimation() {
    if (frames.length < 2) {
      alert("Ajoute au moins 2 frames pour lancer l'animation !");
      return;
    }
    let index = 0;
    clearInterval(animationInterval);
    const speed = parseInt(speedRange.value);
    animationInterval = setInterval(() => {
      applyFrame(frames[index]);
      index = (index + 1) % frames.length;
    }, speed);
  }

  function resetFrames() {
    frames = [];
    clearInterval(animationInterval);
    alert("🗑️ Toutes les frames ont été supprimées.");
  }

  speedRange.addEventListener("input", () => {
    speedValue.textContent = speedRange.value + "ms";
  });

  createGrid();
</script>
</body>
</html>
