<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <title>HAMZA GUJJAR'S ARENA</title>
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <style>
    :root {
      --bg: #0b1220; --ui: #121a2b; --neon: #00e0ff;
      --pink: #ff3b81; --blue: #008bff; --text: #e8f0ff;
      --good: #3cff92; --bad: #ff5a5a;
    }
    html, body { height:100%; margin:0; background:var(--bg); color:var(--text); font-family:Impact, Arial Black, sans-serif; }
    .wrap { display:grid; grid-template-columns:300px 1fr; gap:16px; padding:16px; min-height:100vh; box-sizing:border-box; }
    @media(max-width:900px){ .wrap { grid-template-columns:1fr; } }

    .panel { background:#121a2b; border-radius:12px; padding:16px; }
    .arena-title {
      font-size:36px; font-weight:900; text-align:center; color:var(--neon);
      text-shadow:3px 3px 10px var(--pink), -2px -2px 7px var(--blue); margin:0 0 12px;
    }

    .hud { display:grid; grid-template-columns:1fr 1fr; gap:8px; }
    .badge { background:#0e1627; border-radius:10px; padding:12px; display:flex; justify-content:space-between; font-weight:700; }
    .bar { height:10px; background:#333; border-radius:8px; overflow:hidden; margin-top:8px; }
    .bar span { display:block; height:100%; background:var(--good); width:100%; transition:width .2s; }

    .controls { margin-top:12px; font-size:14px; }
    .key { background:#222; padding:6px 10px; border-radius:8px; font-weight:700; }

    button {
      background:linear-gradient(180deg,var(--neon),#008bff); color:#06101f; border:none; border-radius:10px;
      padding:12px; font-weight:800; cursor:pointer; margin-top:12px;
    }

    .stage { position:relative; border-radius:12px; overflow:hidden; height:70vh; background:#0b1220; touch-action:none; }
    canvas { width:100%; height:100%; }
    .crosshair {
      position:absolute; width:22px; height:22px; border:2px solid var(--neon);
      border-radius:50%; transform:translate(-50%,-50%); pointer-events:none;
    }

    .mobile {
      position:absolute; bottom:12px; left:12px; right:12px; display:grid;
      grid-template-columns:1fr 1fr; gap:12px; pointer-events:none;
    }
    .stick, .fire {
      pointer-events:auto; background:rgba(0,0,0,0.25); border:1px solid #555; border-radius:50%;
      display:flex; align-items:center; justify-content:center; color:#fff; font-weight:bold; user-select:none;
    }
    .stick { width:120px; height:120px; }
    .fire { width:80px; height:80px; justify-self:end; }

    #musicToggle {
      position:fixed; right:16px; top:16px; z-index:50;
      background:linear-gradient(180deg,#00e0ff,#008bff); color:#06101f; border:none; border-radius:10px;
      padding:10px 12px; font-weight:800; cursor:pointer; box-shadow:0 8px 20px rgba(0,224,255,0.25);
    }
  </style>
</head>
<body>
  <!-- Background Music (swap arena-theme.mp3 with your track if you want) -->
  <audio id="bgMusic" preload="auto" loop>
    <source id="bgSource" src="arena-theme.mp3" type="audio/mpeg">
    Your browser does not support the audio element.
  </audio>
  <button id="musicToggle">Mute Music</button>

  <div class="wrap">
    <div class="panel">
      <h1 class="arena-title">HAMZA GUJJAR'S ARENA</h1>
      <div class="hud">
        <div class="badge">Score <span id="score">0</span></div>
        <div class="badge">Level <span id="level">1</span></div>
      </div>
      <div class="badge">
        <div style="flex:1;">
          <div style="display:flex;justify-content:space-between;">
            <strong>Health</strong><strong id="hpLabel">100</strong>
          </div>
          <div class="bar"><span id="hpBar"></span></div>
        </div>
      </div>
      <div class="controls">
        <p>Move: <span class="key">W</span><span class="key">A</span><span class="key">S</span><span class="key">D</span></p>
        <p>Aim: Mouse / Touch • Fire: Click / Tap</p>
        <p>Dash: <span class="key">Space</span> • Pause: <span class="key">P</span></p>
      </div>
      <button id="startBtn">Start / Restart</button>
    </div>

    <div class="panel stage" id="stage">
      <canvas id="game"></canvas>
      <div class="crosshair" id="crosshair"></div>
      <div class="mobile" id="mobileUI">
        <div class="stick" id="stick">Move</div>
        <div class="fire" id="fireBtn">Shoot</div>
      </div>
    </div>
  </div>

  <script>
  (function(){
    "use strict";

    // Paste your base64 data URL below to use your exact photo in-game:
    // Example: const DATA_URL = "data:image/png;base64,AAA...";
    // The placeholder SVG below keeps it fully functional until you replace it.
    const DATA_URL =
      "data:image/svg+xml;utf8," +
      encodeURIComponent(
        `<svg xmlns='http://www.w3.org/2000/svg' width='128' height='128'>
           <defs>
             <linearGradient id='g' x1='0' y1='0' x2='1' y2='1'>
               <stop offset='0' stop-color='#1e2a44'/>
               <stop offset='1' stop-color='#0b1220'/>
             </linearGradient>
           </defs>
           <rect width='128' height='128' fill='url(#g)'/>
           <circle cx='64' cy='64' r='50' fill='none' stroke='#6cc3ff' stroke-width='4'/>
           <text x='64' y='72' font-family='Arial' font-size='20' fill='#e8f0ff' text-anchor='middle'>HAMZA</text>
         </svg>`
      );

    // Elements
    const canvas = document.getElementById("game");
    const ctx = canvas.getContext("2d");
    const stage = document.getElementById("stage");
    const crosshair = document.getElementById("crosshair");
    const scoreEl = document.getElementById("score");
    const levelEl = document.getElementById("level");
    const hpLabel = document.getElementById("hpLabel");
    const hpBar = document.getElementById("hpBar");
    const startBtn = document.getElementById("startBtn");
    const stick = document.getElementById("stick");
    const fireBtn = document.getElementById("fireBtn");
    const bgMusic = document.getElementById("bgMusic");
    const musicToggle = document.getElementById("musicToggle");

    // Music
    bgMusic.volume = 1.0;
    musicToggle.addEventListener("click", () => {
      bgMusic.muted = !bgMusic.muted;
      musicToggle.textContent = bgMusic.muted ? "Unmute Music" : "Mute Music";
    });

    // Prevent touch scrolling inside stage
    ["touchstart","touchmove","touchend"].forEach(ev => {
      stage.addEventListener(ev, e => e.preventDefault(), { passive: false });
    });

    // Canvas sizing
    let W = 800, H = 500;
    function resize() {
      W = stage.clientWidth || 800;
      H = stage.clientHeight || 500;
      canvas.width = W;
      canvas.height = H;
    }
    resize();
    window.addEventListener("resize", resize);

    // Game state
    const state = {
      running: false,
      paused: false,
      score: 0,
      level: 1,
      hp: 100,
      maxHp: 100,
      targets: [],   // image targets
      bullets: [],
      particles: [],
      pistol: { x: W/2, y: H-40, angle: -Math.PI/2, recoil: 0 },
      time: 0
    };
    const keys = Object.create(null);
    let fireCD = 0;

    // Load embedded image
    const targetImg = new Image();
    targetImg.src = DATA_URL;
    let imageReady = false;
    targetImg.onload = () => { imageReady = true; };
    targetImg.onerror = () => { imageReady = false; };

    const bossScale = 1.6;

    // Start/reset
    startBtn.addEventListener("click", startGame);
    function startGame() {
      Object.assign(state, {
        running: true,
        paused: false,
        score: 0,
        level: 1,
        hp: 100,
        targets: [],
        bullets: [],
        particles: [],
        pistol: { x: W/2, y: H-40, angle: -Math.PI/2, recoil: 0 }
      });
      spawnLevel(1);
      loop();
      bgMusic.play().catch(() => {});
    }

    // Levels up to 100, boss at 100
    function spawnLevel(level) {
      state.targets.length = 0;
      const capped = Math.min(level, 100);
      const baseCount = 6 + capped * 2;
      const speedScale = 1 + capped * 0.05;
      const hpScale = 1 + Math.floor(capped / 10);

      if (capped >= 100) {
        state.targets.push({
          x: W/2, y: -80, w: 72*bossScale, h: 72*bossScale,
          speed: speedScale * 0.85, hp: 30, boss: true
        });
      }

      for (let i = 0; i < baseCount; i++) {
        state.targets.push({
          x: Math.random() * W,
          y: -20 - Math.random() * 120,
          w: 64, h: 64,
          speed: speedScale,
          hp: hpScale,
          boss: false
        });
      }

      updateHUD();
    }

    // Input
    window.addEventListener("keydown", (e) => {
      keys[e.code] = true;
      if (e.code === "KeyP") { e.preventDefault(); togglePause(); }
      if (e.code === "Space") { dash(); }
    });
    window.addEventListener("keyup", (e) => { keys[e.code] = false; });

    // Mouse aim and shooting
    stage.addEventListener("mousemove", (e) => {
      const r = stage.getBoundingClientRect();
      const x = e.clientX - r.left, y = e.clientY - r.top;
      crosshair.style.left = x + "px";
      crosshair.style.top = y + "px";
      state.pistol.angle = Math.atan2(y - state.pistol.y, x - state.pistol.x);
    });
    stage.addEventListener("mousedown", () => shoot(true)); // burst per click

    // Touch aim
    stage.addEventListener("touchstart", (e) => {
      const t = e.touches[0];
      const r = stage.getBoundingClientRect();
      const x = t.clientX - r.left, y = t.clientY - r.top;
      crosshair.style.left = x + "px";
      crosshair.style.top = y + "px";
      state.pistol.angle = Math.atan2(y - state.pistol.y, x - state.pistol.x);
    }, { passive: false });
    stage.addEventListener("touchmove", (e) => {
      const t = e.touches[0];
      const r = stage.getBoundingClientRect();
      const x = t.clientX - r.left, y = t.clientY - r.top;
      crosshair.style.left = x + "px";
      crosshair.style.top = y + "px";
      state.pistol.angle = Math.atan2(y - state.pistol.y, x - state.pistol.x);
    }, { passive: false });

    // Mobile joystick and fire
    let stickActive = false;
    let stickCenter = { x: 0, y: 0 };

    stick.addEventListener("touchstart", (e) => {
      stickActive = true;
      const r = stick.getBoundingClientRect();
      stickCenter = { x: r.left + r.width/2, y: r.top + r.height/2 };
    }, { passive: false });

    stick.addEventListener("touchmove", (e) => {
      if (!stickActive) return;
      const t = e.touches[0];
      const dx = t.clientX - stickCenter.x;
      const len = Math.abs(dx) || 1;
      const nx = dx / len;
      keys["KeyA"] = nx < -0.2;
      keys["KeyD"] = nx > 0.2;
    }, { passive: false });

    stick.addEventListener("touchend", () => {
      stickActive = false;
      keys["KeyA"] = keys["KeyD"] = false;
    }, { passive: false });

    fireBtn.addEventListener("touchstart", (e) => {
      e.preventDefault();
      shoot(true); // multiple taps = multiple shots
    }, { passive: false });

    // Actions
    function shoot(burst = false) {
      if (!state.running || state.paused) return;
      if (!burst && fireCD > 0) return;
      fireCD = 2;

      const ang = state.pistol.angle;
      const speed = 8.2;
      state.bullets.push({
        x: state.pistol.x + Math.cos(ang) * 14,
        y: state.pistol.y + Math.sin(ang) * 14,
        vx: Math.cos(ang) * speed,
        vy: Math.sin(ang) * speed,
        life: 90
      });
      state.pistol.recoil = 6;

      for (let i = 0; i < 8; i++) {
        state.particles.push({
          x: state.pistol.x, y: state.pistol.y,
          vx: Math.cos(ang) * (Math.random() * 2 + 1),
          vy: Math.sin(ang) * (Math.random() * 2 + 1),
          life: 12, color: "#00e0ff"
        });
      }
    }

    function dash() {
      if (!state.running || state.paused) return;
      const dx = Math.cos(state.pistol.angle);
      state.pistol.x = clamp(state.pistol.x + dx * 24, 20, W - 20);
    }

    function togglePause() {
      if (!state.running) return;
      state.paused = !state.paused;
      if (!state.paused) loop();
      drawOverlay(state.paused ? "Paused (Press P)" : "");
    }

    // HUD
    function updateHUD() {
      scoreEl.textContent = String(state.score);
      levelEl.textContent = String(state.level);
      hpLabel.textContent = String(Math.max(0, Math.floor(state.hp)));
      const pct = Math.max(0, (state.hp / state.maxHp) * 100);
      hpBar.style.width = pct + "%";
      hpBar.style.background = state.hp > 40
        ? "linear-gradient(90deg,#3cff92,#00ffa7)"
        : "linear-gradient(90deg,#ff9c5a,#ff5a5a)";
    }

    // Loop
    function loop() {
      if (!state.running) { draw(); return; }
      if (!state.paused) {
        update();
        draw();
        requestAnimationFrame(loop);
      } else {
        draw();
      }
    }

    // Update
    function update() {
      state.time++;
      if (fireCD > 0) fireCD--;
      if (state.pistol.recoil > 0) state.pistol.recoil--;

      // Movement (A/D or joystick)
      let ax = 0;
      if (keys["KeyA"]) ax -= 1;
      if (keys["KeyD"]) ax += 1;
      state.pistol.x = clamp(state.pistol.x + ax * 3.0, 20, W - 20);

      // Targets falling + sway
      for (let i = state.targets.length - 1; i >= 0; i--) {
        const f = state.targets[i];
        const sway = Math.sin((state.time + i * 23) * 0.02) * (f.boss ? 1.2 : 2.0);
        f.x = clamp(f.x + sway, 10, W - 10);
        f.y += f.speed;

        if (f.y > H + Math.max(f.h, 30)) {
          state.hp -= f.boss ? 12 : 5;
          state.targets.splice(i, 1);
        }
      }

      // Bullets
      for (let i = state.bullets.length - 1; i >= 0; i--) {
        const b = state.bullets[i];
        b.x += b.vx; b.y += b.vy; b.life--;
        if (b.life <= 0 || b.x < -10 || b.x > W + 10 || b.y < -10 || b.y > H + 10) {
          state.bullets.splice(i, 1);
        }
      }

      // Collisions
      for (let i = state.targets.length - 1; i >= 0; i--) {
        const f = state.targets[i];
        const cx = f.x, cy = f.y, rad = Math.max(f.w, f.h) * 0.4;
        for (let j = state.bullets.length - 1; j >= 0; j--) {
          const b = state.bullets[j];
          if (Math.hypot(b.x - cx, b.y - cy) < (rad + 6)) {
            f.hp -= 1;
            state.bullets.splice(j, 1);
            state.score += f.boss ? 20 : 10;

            for (let k = 0; k < 7; k++) {
              state.particles.push({
                x: cx, y: cy,
                vx: (Math.random() - 0.5) * 3,
                vy: (Math.random() - 0.5) * 3,
                life: 16,
                color: "#6cc3ff"
              });
            }

            if (f.hp <= 0) {
              for (let k = 0; k < (f.boss ? 24 : 12); k++) {
                state.particles.push({
                  x: cx, y: cy,
                  vx: (Math.random() - 0.5) * (f.boss ? 5 : 4),
                  vy: (Math.random() - 0.5) * (f.boss ? 5 : 4),
                  life: f.boss ? 26 : 20,
                  color: "#ff6ca8"
                });
              }
              state.targets.splice(i, 1);
              break;
            }
          }
        }
      }

      // Particles decay
      for (let i = state.particles.length - 1; i >= 0; i--) {
        const p = state.particles[i];
        p.x += p.vx; p.y += p.vy; p.life--;
        if (p.life <= 0) state.particles.splice(i, 1);
      }

      // Level progress
      if (state.targets.length === 0) {
        if (state.level < 100) {
          state.level++;
          state.hp = Math.min(state.maxHp, state.hp + 10);
          spawnLevel(state.level);
        } else {
          state.running = false; // victory
        }
      }

      // Game over
      if (state.hp <= 0) {
        state.hp = 0;
        state.running = false;
      }

      updateHUD();
    }

    // Draw
    function draw() {
      ctx.clearRect(0, 0, W, H);

      // background grid
      ctx.save();
      ctx.globalAlpha = 0.08;
      for (let x = 0; x < W; x += 40) {
        ctx.beginPath(); ctx.moveTo(x, 0); ctx.lineTo(x, H);
        ctx.strokeStyle = "#6cc3ff"; ctx.stroke();
      }
      for (let y = 0; y < H; y += 40) {
        ctx.beginPath(); ctx.moveTo(0, y); ctx.lineTo(W, y);
        ctx.strokeStyle = "#ff6ca8"; ctx.stroke();
      }
      ctx.restore();

      // pistol
      const ang = state.pistol.angle;
      const px = state.pistol.x, py = state.pistol.y;
      const recoilOffset = state.pistol.recoil * 0.6;
      ctx.save();
      ctx.translate(px, py);
      ctx.rotate(ang);
      ctx.fillStyle = "#00e0ff";
      ctx.strokeStyle = "#008bff";
      ctx.lineWidth = 2;
      ctx.fillRect(-8, -6, 16, 12);                // grip
      ctx.fillRect(8 - recoilOffset, -3, 18, 6);   // barrel
      ctx.strokeRect(8 - recoilOffset, -3, 18, 6);
      ctx.restore();

      // targets (embedded image)
      for (const f of state.targets) {
        const w = f.w, h = f.h;
        const x = f.x - w / 2;
        const y = f.y - h / 2;

        if (imageReady) {
          ctx.drawImage(targetImg, x, y, w, h);
        } else {
          ctx.fillStyle = "#1e2a44";
          ctx.fillRect(x, y, w, h);
        }

        ctx.beginPath();
        ctx.arc(f.x, f.y, Math.max(w, h) * 0.5, 0, Math.PI * 2);
        ctx.strokeStyle = f.boss ? "#ff6ca8" : "#6cc3ff";
        ctx.lineWidth = f.boss ? 3 : 2;
        ctx.stroke();
      }

      // bullets
      for (const b of state.bullets) {
        ctx.beginPath();
        ctx.arc(b.x, b.y, 3, 0, Math.PI * 2);
        ctx.fillStyle = "#e8f0ff";
        ctx.fill();
      }

      // particles
      for (const p of state.particles) {
        ctx.beginPath();
        ctx.arc(p.x, p.y, 2, 0, Math.PI * 2);
        ctx.fillStyle = p.color;
        ctx.fill();
      }

      if (state.paused) {
        drawOverlay("Paused (Press P)");
      } else if (!state.running && state.hp <= 0) {
        drawOverlay("Game Over — Click Start / Restart");
      } else if (!state.running && state.level >= 100) {
        drawOverlay("Champion of HAMZA GUJJAR'S ARENA!");
      }
    }

    function drawOverlay(text) {
      ctx.save();
      ctx.fillStyle = "rgba(0,0,0,0.45)";
      ctx.fillRect(0, 0, W, H);
      ctx.fillStyle = "#ffffff";
      ctx.textAlign = "center";
      ctx.font = "bold 28px Arial";
      ctx.fillText(text, W / 2, H / 2);
      ctx.restore();
    }

    function clamp(v, min, max) { return Math.max(min, Math.min(max, v)); }
  }());
  </script>
</body>
</html>
