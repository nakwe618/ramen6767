# ramen6767
做拉麵
<!DOCTYPE html>
<html lang="zh-Hant">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
<title>大阪道頓堀・深夜拉麵店</title>
<style>
  :root {
    --bg-dark: #140f1a;
    --wood-dark: #3b2314;
    --wood-light: #6e4226;
    --neon-red: #ff3b5c;
    --neon-gold: #ffd166;
    --neon-cyan: #06d6a0;
    --paper: #fff8e7;
    --ink: #241914;
  }
  * { box-sizing: border-box; user-select: none; -webkit-user-select: none; }
  body {
    margin: 0;
    padding: 0;
    background: var(--bg-dark);
    color: var(--paper);
    font-family: "Microsoft JhengHei", "PingFang TC", "Hiragino Sans", sans-serif;
    display: flex;
    justify-content: center;
    align-items: center;
    min-height: 100vh;
    overflow: hidden;
  }
  #game-wrap {
    position: relative;
    width: 100%;
    max-width: 900px;
    height: 100vh;
    max-height: 660px;
    background: #1d1424;
    border: 3px solid #523421;
    border-radius: 14px;
    overflow: hidden;
    display: flex;
    flex-direction: column;
    box-shadow: 0 20px 60px rgba(0,0,0,0.75);
  }
  /* 頂部霓虹招牌與狀態列 */
  #hud {
    position: relative;
    z-index: 5;
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 10px 18px;
    background: linear-gradient(180deg, rgba(20,10,28,0.95) 0%, rgba(30,18,38,0.85) 100%);
    border-bottom: 2px solid #8a4b26;
  }
  .brand {
    display: flex;
    align-items: center;
    gap: 10px;
  }
  .brand-badge {
    background: var(--neon-red);
    color: #fff;
    padding: 4px 10px;
    border-radius: 6px;
    font-weight: 900;
    letter-spacing: 2px;
    box-shadow: 0 0 12px rgba(255,59,92,0.7);
    font-size: 16px;
  }
  .brand-sub {
    font-size: 13px;
    color: var(--neon-gold);
    text-shadow: 0 0 6px rgba(255,209,102,0.5);
    font-weight: 700;
  }
  .stats {
    display: flex;
    gap: 18px;
    font-size: 15px;
    font-weight: 700;
  }
  .stat-item span {
    color: var(--neon-gold);
    font-size: 18px;
    margin-left: 4px;
  }
  .stat-item.time span { color: #7ce8ff; }
  .stat-item.combo span { color: var(--neon-cyan); }

  /* 主畫面背景 Canvas (燈籠、道頓堀霓虹、蒸氣) */
  #scene {
    position: relative;
    flex: 1;
    display: flex;
    flex-direction: column;
    justify-content: space-between;
    overflow: hidden;
  }
  #bg-canvas {
    position: absolute;
    inset: 0;
    width: 100%;
    height: 100%;
    z-index: 0;
    pointer-events: none;
  }

  /* 客人排隊區 */
  #customers {
    position: relative;
    z-index: 2;
    display: flex;
    justify-content: space-around;
    align-items: flex-end;
    padding: 18px 16px 0 16px;
    height: 230px;
    gap: 10px;
  }
  .cust-slot {
    flex: 1;
    max-width: 195px;
    height: 205px;
    display: flex;
    flex-direction: column;
    justify-content: flex-end;
    align-items: center;
    position: relative;
    cursor: pointer;
    transition: transform 0.12s ease;
  }
  .cust-slot:hover .cust-card { transform: translateY(-4px); }
  .cust-card {
    width: 100%;
    background: var(--paper);
    color: var(--ink);
    border-radius: 12px;
    padding: 8px 10px;
    border: 3px solid #2b1d15;
    box-shadow: 0 8px 18px rgba(0,0,0,0.45);
    position: relative;
    margin-bottom: 8px;
    transition: transform 0.12s ease;
  }
  .cust-card::after {
    content: "";
    position: absolute;
    bottom: -10px;
    left: 50%;
    transform: translateX(-50%);
    border-width: 10px 8px 0 8px;
    border-style: solid;
    border-color: #2b1d15 transparent transparent transparent;
  }
  .order-title {
    font-size: 13px;
    font-weight: 900;
    text-align: center;
    margin-bottom: 5px;
    color: #9e1b32;
  }
  .order-tags {
    display: flex;
    flex-wrap: wrap;
    gap: 4px;
    justify-content: center;
    min-height: 24px;
  }
  .tag {
    font-size: 11px;
    font-weight: 800;
    padding: 2px 6px;
    border-radius: 99px;
    background: #efe2c6;
    border: 1px solid #b89f74;
    color: #3a2618;
  }
  .tag.soup-shoyu { background: #6b331d; color: #fff; border-color: #4a2110; }
  .tag.soup-miso { background: #d4892a; color: #fff; border-color: #a36317; }
  .tag.soup-tonkotsu { background: #f2ebd9; color: #5c4938; border-color: #c7b899; }
  .patience-bar {
    width: 100%;
    height: 7px;
    background: #ddd0b8;
    border-radius: 99px;
    margin-top: 6px;
    overflow: hidden;
  }
  .patience-fill {
    height: 100%;
    width: 100%;
    background: #2ec4b6;
    transition: width 0.1s linear, background-color 0.2s;
  }
  .cust-avatar {
    font-size: 46px;
    line-height: 1;
    filter: drop-shadow(0 4px 6px rgba(0,0,0,0.6));
    animation: bob 2.2s infinite ease-in-out;
  }
  @keyframes bob {
    0%, 100% { transform: translateY(0); }
    50% { transform: translateY(-4px); }
  }

  /* 吧台工作區 */
  #counter {
    position: relative;
    z-index: 3;
    background: linear-gradient(180deg, #7c4c2c 0%, #4d2c17 18%, #2e190c 100%);
    border-top: 6px solid #a86c3e;
    padding: 12px 16px 14px;
    display: flex;
    flex-direction: column;
    gap: 10px;
    box-shadow: 0 -10px 25px rgba(0,0,0,0.5);
  }
  #work-row {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 14px;
  }
  /* 拉麵碗預覽區 */
  #bowl-area {
    display: flex;
    align-items: center;
    gap: 14px;
    background: rgba(0,0,0,0.3);
    padding: 8px 14px;
    border-radius: 12px;
    border: 2px solid #6e4226;
    min-width: 290px;
  }
  #bowl-canvas {
    width: 112px;
    height: 112px;
    flex-shrink: 0;
  }
  #bowl-info {
    display: flex;
    flex-direction: column;
    gap: 4px;
  }
  #bowl-info .label {
    font-size: 12px;
    color: #e6c79c;
    font-weight: 700;
  }
  #bowl-status {
    font-size: 13px;
    color: #fff;
    font-weight: 700;
    min-height: 36px;
    line-height: 1.4;
  }
  .bowl-actions {
    display: flex;
    gap: 8px;
    margin-top: 4px;
  }
  .btn-act {
    border: none;
    border-radius: 8px;
    padding: 7px 12px;
    font-weight: 900;
    font-size: 13px;
    cursor: pointer;
    transition: transform 0.08s, filter 0.1s;
  }
  .btn-act:active { transform: scale(0.95); }
  .btn-serve {
    background: linear-gradient(180deg, #ff5f6d, #d92647);
    color: #fff;
    box-shadow: 0 3px 0 #8a142a;
  }
  .btn-trash {
    background: #5c4b42;
    color: #f3e5d8;
    box-shadow: 0 3px 0 #362b25;
  }

  /* 食材按鈕區 */
  #ingredients {
    flex: 1;
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 8px;
  }
  .ing-btn {
    background: linear-gradient(180deg, #fff6e5, #e6d2b3);
    color: #2b1a10;
    border: 2px solid #5e3820;
    border-radius: 10px;
    padding: 8px 6px;
    cursor: pointer;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    gap: 2px;
    box-shadow: 0 4px 0 #3d2312;
    transition: transform 0.08s, background 0.1s;
    position: relative;
  }
  .ing-btn:hover { background: linear-gradient(180deg, #fffdf7, #f0dfc4); }
  .ing-btn:active { transform: translateY(2px); box-shadow: 0 2px 0 #3d2312; }
  .ing-icon { font-size: 22px; line-height: 1.1; }
  .ing-name { font-size: 13px; font-weight: 900; }
  .ing-key {
    position: absolute;
    top: 4px;
    right: 6px;
    font-size: 10px;
    font-weight: 800;
    color: #7d583d;
    background: rgba(255,255,255,0.7);
    padding: 1px 4px;
    border-radius: 4px;
  }
  .ing-btn.soup {
    background: linear-gradient(180deg, #ffd7a6, #e6a960);
  }
  .ing-btn.noodle {
    background: linear-gradient(180deg, #fff0a8, #e6c65c);
  }

  /* 提示訊息浮動 */
  #toast {
    position: absolute;
    top: 66px;
    left: 50%;
    transform: translateX(-50%);
    z-index: 20;
    padding: 7px 18px;
    border-radius: 99px;
    font-weight: 900;
    font-size: 15px;
    pointer-events: none;
    opacity: 0;
    transition: opacity 0.2s, transform 0.2s;
    text-shadow: 0 1px 3px rgba(0,0,0,0.4);
  }
  #toast.show { opacity: 1; transform: translateX(-50%) translateY(6px); }
  #toast.good { background: #06d6a0; color: #092b21; }
  #toast.bad { background: #ff3b5c; color: #fff; }
  #toast.info { background: #ffd166; color: #362200; }

  /* 開始與結算遮罩 */
  #overlay {
    position: absolute;
    inset: 0;
    z-index: 30;
    background: rgba(15, 9, 22, 0.86);
    backdrop-filter: blur(4px);
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
    text-align: center;
    padding: 24px;
  }
  #overlay h1 {
    margin: 0 0 8px;
    font-size: 36px;
    color: var(--neon-gold);
    text-shadow: 0 0 18px rgba(255,209,102,0.6), 3px 3px 0 #7a1428;
    letter-spacing: 3px;
  }
  #overlay p {
    max-width: 480px;
    color: #f3e5d8;
    line-height: 1.7;
    font-size: 15px;
    margin: 8px 0 18px;
  }
  #overlay .keys-tip {
    background: rgba(255,255,255,0.08);
    border: 1px solid rgba(255,209,102,0.35);
    border-radius: 10px;
    padding: 10px 16px;
    font-size: 13px;
    color: #ffe3a3;
    margin-bottom: 20px;
  }
  #start-btn {
    background: linear-gradient(180deg, #ff5f6d, #c9183c);
    color: #fff;
    border: 3px solid #ffd166;
    border-radius: 99px;
    padding: 12px 38px;
    font-size: 20px;
    font-weight: 900;
    cursor: pointer;
    box-shadow: 0 6px 20px rgba(255,59,92,0.5);
    transition: transform 0.1s;
    letter-spacing: 2px;
  }
  #start-btn:hover { transform: scale(1.05); }
  #start-btn:active { transform: scale(0.97); }
</style>
</head>
<body>

<div id="game-wrap">
  <div id="hud">
    <div class="brand">
      <div class="brand-badge">深夜拉麵</div>
      <div class="brand-sub">大阪道頓堀屋台</div>
    </div>
    <div class="stats">
      <div class="stat-item">營業額<span id="score">¥0</span></div>
      <div class="stat-item combo">連擊<span id="combo">0</span></div>
      <div class="stat-item time">時間<span id="time">75</span>s</div>
    </div>
  </div>

  <div id="scene">
    <canvas id="bg-canvas"></canvas>
    <div id="toast"></div>

    <div id="customers"></div>

    <div id="counter">
      <div id="work-row">
        <div id="bowl-area">
          <canvas id="bowl-canvas" width="112" height="112"></canvas>
          <div id="bowl-info">
            <div class="label">目前拉麵碗</div>
            <div id="bowl-status">空碗（先加麵或湯底）</div>
            <div class="bowl-actions">
              <button class="btn-act btn-serve" id="btn-serve">出餐 [空白]</button>
              <button class="btn-act btn-trash" id="btn-trash">倒掉 [BS]</button>
            </div>
          </div>
        </div>

        <div id="ingredients">
          <button class="ing-btn soup" data-action="soup" data-val="shoyu">
            <span class="ing-key">1</span>
            <span class="ing-icon">🟤</span>
            <span class="ing-name">醬油湯底</span>
          </button>
          <button class="ing-btn soup" data-action="soup" data-val="miso">
            <span class="ing-key">2</span>
            <span class="ing-icon">🟠</span>
            <span class="ing-name">味噌湯底</span>
          </button>
          <button class="ing-btn soup" data-action="soup" data-val="tonkotsu">
            <span class="ing-key">3</span>
            <span class="ing-icon">⚪</span>
            <span class="ing-name">豚骨湯底</span>
          </button>
          <button class="ing-btn noodle" data-action="noodle">
            <span class="ing-key">Q</span>
            <span class="ing-icon">🍜</span>
            <span class="ing-name">煮好的麵</span>
          </button>
          <button class="ing-btn" data-action="topping" data-val="egg">
            <span class="ing-key">W</span>
            <span class="ing-icon">🥚</span>
            <span class="ing-name">糖心蛋</span>
          </button>
          <button class="ing-btn" data-action="topping" data-val="chashu">
            <span class="ing-key">E</span>
            <span class="ing-icon">🥩</span>
            <span class="ing-name">叉燒</span>
          </button>
          <button class="ing-btn" data-action="topping" data-val="negi">
            <span class="ing-key">R</span>
            <span class="ing-icon">🌿</span>
            <span class="ing-name">蔥花</span>
          </button>
          <button class="ing-btn" data-action="topping" data-val="nori">
            <span class="ing-key">T</span>
            <span class="ing-icon">⬛</span>
            <span class="ing-name">海苔</span>
          </button>
        </div>
      </div>
    </div>
  </div>

  <div id="overlay">
    <h1>道頓堀・深夜拉麵店</h1>
    <p>夜深了，道頓堀的燈籠剛點亮，餓扁的客人正陸續上門！<br>照著點餐單組好拉麵，在耐心歸零前把熱騰騰的一碗送出去。</p>
    <div class="keys-tip">
      快捷鍵：<strong>1/2/3</strong> 湯底 ｜ <strong>Q</strong> 麵 ｜ <strong>W/E/R/T</strong> 配料 ｜ <strong>空白鍵</strong> 出餐 ｜ <strong>Backspace</strong> 倒掉
    </div>
    <button id="start-btn">開張營業！</button>
  </div>
</div>

<script>
(() => {
  // === 簡易 Web Audio 音效 ===
  let audioCtx = null;
  function playTone(freq, type = 'sine', dur = 0.08, vol = 0.08) {
    try {
      if (!audioCtx) audioCtx = new (window.AudioContext || window.webkitAudioContext)();
      const osc = audioCtx.createOscillator();
      const gain = audioCtx.createGain();
      osc.type = type;
      osc.frequency.setValueAtTime(freq, audioCtx.currentTime);
      gain.gain.setValueAtTime(vol, audioCtx.currentTime);
      gain.gain.exponentialRampToValueAtTime(0.001, audioCtx.currentTime + dur);
      osc.connect(gain);
      gain.connect(audioCtx.destination);
      osc.start();
      osc.stop(audioCtx.currentTime + dur);
    } catch (e) {}
  }
  const sfx = {
    add: () => playTone(520, 'triangle', 0.07, 0.07),
    soup: () => playTone(260, 'sine', 0.14, 0.09),
    trash: () => { playTone(160, 'sawtooth', 0.12, 0.06); },
    serve: () => { playTone(660, 'sine', 0.08, 0.09); setTimeout(() => playTone(880, 'sine', 0.12, 0.09), 70); },
    fail: () => { playTone(200, 'square', 0.15, 0.06); setTimeout(() => playTone(150, 'square', 0.2, 0.06), 90); }
  };

  // === 常數與對照 ===
  const SOUP_NAMES = { shoyu: '醬油', miso: '味噌', tonkotsu: '豚骨' };
  const SOUP_COLORS = { shoyu: '#5c2814', miso: '#c77a22', tonkotsu: '#efe6cf' };
  const TOPPING_NAMES = { egg: '糖心蛋', chashu: '叉燒', negi: '蔥花', nori: '海苔' };
  const AVATARS = ['🧔', '👩', '🧑‍💼', '👵', '🧑‍🎤', '👨‍🍳', '👧', '🤓'];
  const MAX_SLOTS = 4;

  // === 遊戲狀態 ===
  let state = {
    running: false,
    score: 0,
    combo: 0,
    timeLeft: 75,
    served: 0,
    missed: 0,
    customers: [],
    bowl: { soup: null, noodle: false, toppings: new Set() },
    spawnTimer: 0,
    lastFrame: 0,
    steam: []
  };

  // === DOM ===
  const scoreEl = document.getElementById('score');
  const comboEl = document.getElementById('combo');
  const timeEl = document.getElementById('time');
  const customersEl = document.getElementById('customers');
  const bowlStatusEl = document.getElementById('bowl-status');
  const bowlCanvas = document.getElementById('bowl-canvas');
  const bctx = bowlCanvas.getContext('2d');
  const bgCanvas = document.getElementById('bg-canvas');
  const ctx = bgCanvas.getContext('2d');
  const toastEl = document.getElementById('toast');
  const overlayEl = document.getElementById('overlay');
  const startBtn = document.getElementById('start-btn');

  let toastTimer = null;
  function showToast(msg, type = 'info') {
    toastEl.textContent = msg;
    toastEl.className = `show ${type}`;
    clearTimeout(toastTimer);
    toastTimer = setTimeout(() => { toastEl.className = ''; }, 1200);
  }

  function resizeBg() {
    bgCanvas.width = bgCanvas.clientWidth;
    bgCanvas.height = bgCanvas.clientHeight;
  }
  window.addEventListener('resize', resizeBg);
  resizeBg();

  // === 繪製背景（道頓堀夜景、燈籠、蒸氣粒子） ===
  function drawBackground(now) {
    const w = bgCanvas.width, h = bgCanvas.height;
    const grad = ctx.createLinearGradient(0, 0, 0, h);
    grad.addColorStop(0, '#140c21');
    grad.addColorStop(0.55, '#2b1633');
    grad.addColorStop(1, '#3d1f26');
    ctx.fillStyle = grad;
    ctx.fillRect(0, 0, w, h);

    // 遠處霓虹看板剪影
    const signs = [
      { x: 0.08, y: 0.14, bw: 90, bh: 44, c: '#ff3b5c', t: '大阪' },
      { x: 0.28, y: 0.08, bw: 110, bh: 38, c: '#06d6a0', t: '道頓堀' },
      { x: 0.62, y: 0.10, bw: 98, bh: 42, c: '#ffd166', t: 'ラーメン' },
      { x: 0.80, y: 0.16, bw: 82, bh: 40, c: '#ff7b00', t: '營業中' }
    ];
    signs.forEach(s => {
      const sx = w * s.x, sy = h * s.y;
      ctx.save();
      ctx.shadowColor = s.c;
      ctx.shadowBlur = 14 + Math.sin(now / 400 + sx) * 4;
      ctx.strokeStyle = s.c;
      ctx.lineWidth = 2.5;
      ctx.fillStyle = 'rgba(18, 10, 26, 0.72)';
      ctx.fillRect(sx, sy, s.bw, s.bh);
      ctx.strokeRect(sx, sy, s.bw, s.bh);
      ctx.fillStyle = s.c;
      ctx.font = 'bold 16px sans-serif';
      ctx.textAlign = 'center';
      ctx.textBaseline = 'middle';
      ctx.fillText(s.t, sx + s.bw / 2, sy + s.bh / 2);
      ctx.restore();
    });

    // 屋台紅白燈籠
    const count = 6;
    for (let i = 0; i < count; i++) {
      const lx = (w / (count + 1)) * (i + 1);
      const sway = Math.sin(now / 700 + i * 1.3) * 4;
      const ly = 34;
      ctx.strokeStyle = '#1b110d';
      ctx.lineWidth = 2;
      ctx.beginPath();
      ctx.moveTo(lx, 0);
      ctx.lineTo(lx + sway, ly);
      ctx.stroke();

      ctx.save();
      ctx.translate(lx + sway, ly + 18);
      ctx.shadowColor = '#ffaa33';
      ctx.shadowBlur = 18;
      ctx.fillStyle = i % 2 === 0 ? '#e63946' : '#fff3d6';
      ctx.beginPath();
      ctx.ellipse(0, 0, 14, 19, 0, 0, Math.PI * 2);
      ctx.fill();
      ctx.fillStyle = '#2b1912';
      ctx.fillRect(-8, -21, 16, 4);
      ctx.fillRect(-8, 17, 16, 4);
      ctx.restore();
    }

    // 蒸氣粒子
    if (Math.random() < 0.25) {
      state.steam.push({
        x: Math.random() * w,
        y: h - 140,
        vx: (Math.random() - 0.5) * 0.4,
        vy: -0.4 - Math.random() * 0.6,
        r: 8 + Math.random() * 14,
        life: 1
      });
    }
    for (let i = state.steam.length - 1; i >= 0; i--) {
      const p = state.steam[i];
      p.x += p.vx;
      p.y += p.vy;
      p.r += 0.12;
      p.life -= 0.008;
      if (p.life <= 0) {
        state.steam.splice(i, 1);
        continue;
      }
      ctx.fillStyle = `rgba(255, 245, 230, ${p.life * 0.1})`;
      ctx.beginPath();
      ctx.arc(p.x, p.y, p.r, 0, Math.PI * 2);
      ctx.fill();
    }
  }

  // === 繪製目前的拉麵碗 ===
  function drawBowl() {
    bctx.clearRect(0, 0, 112, 112);
    const cx = 56, cy = 56;

    // 碗外緣
    bctx.fillStyle = '#221512';
    bctx.beginPath();
    bctx.arc(cx, cy, 48, 0, Math.PI * 2);
    bctx.fill();

    // 碗內緣紅邊
    bctx.strokeStyle = '#c92a2a';
    bctx.lineWidth = 4;
    bctx.beginPath();
    bctx.arc(cx, cy, 44, 0, Math.PI * 2);
    bctx.stroke();

    // 碗底白瓷
    bctx.fillStyle = '#f5ede0';
    bctx.beginPath();
    bctx.arc(cx, cy, 42, 0, Math.PI * 2);
    bctx.fill();

    // 湯底
    if (state.bowl.soup) {
      bctx.fillStyle = SOUP_COLORS[state.bowl.soup];
      bctx.beginPath();
      bctx.arc(cx, cy, 38, 0, Math.PI * 2);
      bctx.fill();
    }

    // 麵條
    if (state.bowl.noodle) {
      bctx.strokeStyle = '#f0cf65';
      bctx.lineWidth = 4;
      bctx.lineCap = 'round';
      for (let i = -2; i <= 2; i++) {
        bctx.beginPath();
        bctx.moveTo(cx - 24, cy + i * 7);
        bctx.bezierCurveTo(cx - 8, cy + i * 7 - 7, cx + 8, cy + i * 7 + 7, cx + 24, cy + i * 7);
        bctx.stroke();
      }
    }

    // 配料
    if (state.bowl.toppings.has('chashu')) {
      bctx.fillStyle = '#9e4738';
      bctx.beginPath();
      bctx.ellipse(cx - 14, cy - 10, 12, 9, -0.3, 0, Math.PI * 2);
      bctx.fill();
      bctx.strokeStyle = '#d9b59e';
      bctx.lineWidth = 2;
      bctx.stroke();
    }
    if (state.bowl.toppings.has('egg')) {
      bctx.fillStyle = '#fffaf0';
      bctx.beginPath();
      bctx.ellipse(cx + 15, cy - 8, 9, 11, 0.2, 0, Math.PI * 2);
      bctx.fill();
      bctx.fillStyle = '#ff922b';
      bctx.beginPath();
      bctx.arc(cx + 15, cy - 7, 5, 0, Math.PI * 2);
      bctx.fill();
    }
    if (state.bowl.toppings.has('negi')) {
      bctx.fillStyle = '#40c057';
      [[-4, 14], [4, 10], [0, 19], [-10, 18], [9, 16]].forEach(([dx, dy]) => {
        bctx.beginPath();
        bctx.arc(cx + dx, cy + dy, 3.5, 0, Math.PI * 2);
        bctx.fill();
      });
    }
    if (state.bowl.toppings.has('nori')) {
      bctx.fillStyle = '#1b2620';
      bctx.fillRect(cx - 18, cy - 30, 14, 12);
    }

    // 更新文字狀態
    const parts = [];
    if (state.bowl.soup) parts.push(`${SOUP_NAMES[state.bowl.soup]}湯`);
    if (state.bowl.noodle) parts.push('拉麵');
    state.bowl.toppings.forEach(t => parts.push(TOPPING_NAMES[t]));
    bowlStatusEl.textContent = parts.length ? parts.join(' + ') : '空碗（先加麵或湯底）';
  }

  // === 客人邏輯 ===
  function createCustomer() {
    const soups = ['shoyu', 'miso', 'tonkotsu'];
    const allTops = ['egg', 'chashu', 'negi', 'nori'];
    const soup = soups[Math.floor(Math.random() * soups.length)];
    const topCount = 1 + Math.floor(Math.random() * 3); // 1~3 種配料
    const shuffled = [...allTops].sort(() => Math.random() - 0.5);
    const toppings = shuffled.slice(0, topCount);
    const maxTime = 16 + Math.max(0, 6 - topCount * 1.5);

    return {
      id: Math.random().toString(36).slice(2),
      avatar: AVATARS[Math.floor(Math.random() * AVATARS.length)],
      soup,
      noodle: true,
      toppings,
      timeLeft: maxTime,
      maxTime
    };
  }

  function renderCustomers() {
    customersEl.innerHTML = '';
    state.customers.forEach((c) => {
      const slot = document.createElement('div');
      slot.className = 'cust-slot';
      slot.onclick = () => serveCustomer(c.id);

      const pct = Math.max(0, Math.min(100, (c.timeLeft / c.maxTime) * 100));
      const barColor = pct > 50 ? '#2ec4b6' : (pct > 25 ? '#ffbe0b' : '#ff3b5c');

      const tagsHtml = [
        `<span class="tag soup-${c.soup}">${SOUP_NAMES[c.soup]}湯</span>`,
        `<span class="tag">麵</span>`,
        ...c.toppings.map(t => `<span class="tag">${TOPPING_NAMES[t]}</span>`)
      ].join('');

      slot.innerHTML = `
        <div class="cust-card">
          <div class="order-title">來一碗 ${SOUP_NAMES[c.soup]}拉麵！</div>
          <div class="order-tags">${tagsHtml}</div>
          <div class="patience-bar">
            <div class="patience-fill" style="width:${pct}%;background:${barColor}"></div>
          </div>
        </div>
        <div class="cust-avatar">${c.avatar}</div>
      `;
      customersEl.appendChild(slot);
    });
  }

  function checkMatch(cust) {
    if (state.bowl.soup !== cust.soup) return false;
    if (!state.bowl.noodle) return false;
    if (state.bowl.toppings.size !== cust.toppings.length) return false;
    for (const t of cust.toppings) {
      if (!state.bowl.toppings.has(t)) return false;
    }
    return true;
  }

  function resetBowl() {
    state.bowl = { soup: null, noodle: false, toppings: new Set() };
    drawBowl();
  }

  function serveCustomer(targetId = null) {
    if (!state.running) return;
    if (!state.customers.length) {
      showToast('現在沒有客人啦', 'info');
      return;
    }
    let idx = -1;
    if (targetId) {
      idx = state.customers.findIndex(c => c.id === targetId);
    } else {
      // 自動找符合餐點且最急的客人
      idx = state.customers.findIndex(c => checkMatch(c));
    }

    if (idx === -1) {
      // 送錯了
      sfx.fail();
      state.combo = 0;
      state.score = Math.max(0, state.score - 200);
      showToast('做錯啦！客人傻眼中 (-¥200)', 'bad');
      resetBowl();
      updateHud();
      return;
    }

    const cust = state.customers[idx];
    if (!checkMatch(cust)) {
      sfx.fail();
      state.combo = 0;
      state.score = Math.max(0, state.score - 200);
      showToast('配料不對，不是這碗啦！(-¥200)', 'bad');
      resetBowl();
      updateHud();
      return;
    }

    // 成功出餐
    sfx.serve();
    state.combo += 1;
    state.served += 1;
    const base = 850 + cust.toppings.length * 150;
    const bonus = Math.min(state.combo, 8) * 80;
    const earned = base + bonus;
    state.score += earned;
    state.customers.splice(idx, 1);
    resetBowl();
    showToast(`好吃！+¥${earned} (${state.combo} 連擊)`, 'good');
    updateHud();
    renderCustomers();
  }

  function updateHud() {
    scoreEl.textContent = `¥${state.score.toLocaleString()}`;
    comboEl.textContent = state.combo;
    timeEl.textContent = Math.ceil(state.timeLeft);
  }

  function endGame() {
    state.running = false;
    overlayEl.style.display = 'flex';
    overlayEl.innerHTML = `
      <h1>打烊結算！</h1>
      <p style="font-size:20px;color:#ffd166;font-weight:900;">今晚總營業額：¥${state.score.toLocaleString()}</p>
      <p>成功出餐 <strong>${state.served}</strong> 碗 ｜ 氣跑客人 <strong>${state.missed}</strong> 位</p>
      <button id="start-btn">再開一晚</button>
    `;
    document.getElementById('start-btn').onclick = startGame;
  }

  function startGame() {
    state.running = true;
    state.score = 0;
    state.combo = 0;
    state.timeLeft = 75;
    state.served = 0;
    state.missed = 0;
    state.customers = [createCustomer(), createCustomer()];
    state.spawnTimer = 2.6;
    state.lastFrame = performance.now();
    resetBowl();
    updateHud();
    renderCustomers();
    overlayEl.style.display = 'none';
    showToast('いらっしゃいませ！開張啦！', 'info');
  }

  // === 主迴圈 ===
  function loop(now) {
    drawBackground(now);
    if (state.running) {
      const dt = Math.min(0.1, (now - state.lastFrame) / 1000);
      state.lastFrame = now;

      state.timeLeft -= dt;
      if (state.timeLeft <= 0) {
        state.timeLeft = 0;
        updateHud();
        endGame();
      } else {
        // 補客人
        state.spawnTimer -= dt;
        if (state.spawnTimer <= 0 && state.customers.length < MAX_SLOTS) {
          state.customers.push(createCustomer());
          state.spawnTimer = 2.8 + Math.random() * 1.8;
        }
        // 扣耐心
        for (let i = state.customers.length - 1; i >= 0; i--) {
          state.customers[i].timeLeft -= dt;
          if (state.customers[i].timeLeft <= 0) {
            state.customers.splice(i, 1);
            state.missed += 1;
            state.combo = 0;
            sfx.fail();
            showToast('客人等太久氣跑了！', 'bad');
          }
        }
        updateHud();
        renderCustomers();
      }
    }
    requestAnimationFrame(loop);
  }

  // === 綁定操作 ===
  function handleAction(action, val) {
    if (!state.running) return;
    if (action === 'soup') {
      state.bowl.soup = val;
      sfx.soup();
    } else if (action === 'noodle') {
      state.bowl.noodle = true;
      sfx.add();
    } else if (action === 'topping') {
      state.bowl.toppings.add(val);
      sfx.add();
    }
    drawBowl();
  }

  document.querySelectorAll('.ing-btn').forEach(btn => {
    btn.addEventListener('click', () => handleAction(btn.dataset.action, btn.dataset.val));
  });
  document.getElementById('btn-serve').addEventListener('click', () => serveCustomer(null));
  document.getElementById('btn-trash').addEventListener('click', () => {
    if (!state.running) return;
    sfx.trash();
    resetBowl();
    showToast('倒掉重做', 'info');
  });

  window.addEventListener('keydown', (e) => {
    if (!state.running) return;
    const k = e.key.toLowerCase();
    if (k === '1') handleAction('soup', 'shoyu');
    else if (k === '2') handleAction('soup', 'miso');
    else if (k === '3') handleAction('soup', 'tonkotsu');
    else if (k === 'q') handleAction('noodle');
    else if (k === 'w') handleAction('topping', 'egg');
    else if (k === 'e') handleAction('topping', 'chashu');
    else if (k === 'r') handleAction('topping', 'negi');
    else if (k === 't') handleAction('topping', 'nori');
    else if (k === ' ' || k === 'enter') {
      e.preventDefault();
      serveCustomer(null);
    } else if (k === 'backspace') {
      e.preventDefault();
      sfx.trash();
      resetBowl();
    }
  });

  startBtn.onclick = startGame;
  drawBowl();
  requestAnimationFrame(loop);
})();
</script>
</body>
</html>
