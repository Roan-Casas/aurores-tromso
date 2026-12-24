# aurores-tromsø
<!DOCTYPE html>
<html lang="ca">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover" />
  <meta name="apple-mobile-web-app-capable" content="yes" />
  <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent" />
  <meta name="apple-mobile-web-app-title" content="Dau · Aurores" />
  <meta name="theme-color" content="#0b2538" />
  <title>Dau · Les Aurores</title>
  <style>
    :root {
      --bg-top: #0b2538;
      --bg-bot: #16485b;
      --panel: rgba(12, 34, 49, 0.72);
      --border: rgba(155, 224, 240, 0.22);
      --accent: #22c1a7;
      --text: #eef8fc;
      --muted: #a9c7d4;
    }

    * {
      box-sizing: border-box;
      -webkit-tap-highlight-color: transparent;
      user-select: none;
    }

    html, body {
      margin: 0;
      width: 100%;
      height: 100%;
      min-height: 100dvh;
      overflow: hidden;
      background: linear-gradient(170deg, var(--bg-top) 0%, var(--bg-bot) 100%);
      color: var(--text);
      font-family: -apple-system, BlinkMacSystemFont, "SF Pro Display", "Segoe UI", Roboto, sans-serif;
    }

    .app {
      width: 100%;
      height: 100dvh;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      padding-top: calc(env(safe-area-inset-top) + 12px);
      padding-right: calc(env(safe-area-inset-right) + 16px);
      padding-bottom: calc(env(safe-area-inset-bottom) + 14px);
      padding-left: calc(env(safe-area-inset-left) + 16px);
    }

    .topbar {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
    }

    .brand {
      display: flex;
      align-items: center;
      gap: 10px;
      font-weight: 700;
      font-size: 1.05rem;
      line-height: 1.15;
    }

    .brand-icon {
      width: 34px;
      height: 34px;
      border-radius: 10px;
      display: grid;
      place-items: center;
      background: rgba(255, 255, 255, 0.12);
      border: 1px solid var(--border);
      font-size: 1.1rem;
    }

    .controls {
      display: flex;
      gap: 8px;
    }

    .pill {
      appearance: none;
      border: 1px solid var(--border);
      background: var(--panel);
      color: var(--text);
      border-radius: 999px;
      padding: 7px 12px;
      font-size: 0.8rem;
      font-weight: 600;
      cursor: pointer;
    }

    .pill.active {
      background: var(--accent);
      color: #052226;
      border-color: transparent;
    }

    .stage {
      flex: 1;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      gap: 18px;
      cursor: pointer;
    }

    .dice-row {
      display: flex;
      gap: 18px;
      align-items: center;
      justify-content: center;
    }

    .die {
      width: 152px;
      height: 152px;
      border-radius: 28px;
      background: linear-gradient(145deg, #ffffff 0%, #dcecf5 100%);
      box-shadow:
        0 18px 40px rgba(0, 0, 0, 0.35),
        inset 0 0 0 4px rgba(130, 198, 232, 0.55);
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      grid-template-rows: repeat(3, 1fr);
      padding: 22px;
      transition: transform 0.25s ease;
    }

    .dice-row.two .die {
      width: 122px;
      height: 122px;
      padding: 17px;
      border-radius: 22px;
    }

    .die.rolling {
      transform: rotate(18deg) scale(1.05);
    }

    .pip {
      width: 22px;
      height: 22px;
      border-radius: 50%;
      background: #0d2b44;
      place-self: center;
      opacity: 0;
    }

    .dice-row.two .pip {
      width: 17px;
      height: 17px;
    }

    .pip.on {
      opacity: 1;
    }

    .value {
      font-size: 3.1rem;
      font-weight: 800;
      line-height: 1;
      color: #36e2c2;
    }

    .hint {
      font-size: 0.95rem;
      color: var(--muted);
      text-align: center;
    }

    .history {
      background: var(--panel);
      border: 1px solid var(--border);
      border-radius: 18px;
      padding: 12px 14px;
    }

    .history-title {
      font-size: 0.72rem;
      letter-spacing: 0.08em;
      text-transform: uppercase;
      color: var(--muted);
      margin-bottom: 8px;
      font-weight: 700;
    }

    .history-list {
      display: flex;
      gap: 8px;
      flex-wrap: wrap;
      min-height: 30px;
    }

    .chip {
      width: 30px;
      height: 30px;
      border-radius: 999px;
      display: grid;
      place-items: center;
      font-size: 0.85rem;
      font-weight: 700;
      background: rgba(255, 255, 255, 0.08);
      border: 1px solid rgba(155, 224, 240, 0.35);
    }
  </style>
</head>
<body>
  <main class="app">
    <header class="topbar">
      <div class="brand">
        <div class="brand-icon">🌌</div>
        <div>Dau · Les<br />Aurores</div>
      </div>
      <div class="controls">
        <button id="btn1" class="pill active" type="button">1 dau</button>
        <button id="btn2" class="pill" type="button">2 daus</button>
        <button id="btnSound" class="pill active" type="button">So</button>
      </div>
    </header>

    <section id="stage" class="stage" aria-label="Tirar el dau">
      <div id="diceRow" class="dice-row"></div>
      <div id="value" class="value">1</div>
      <div id="hint" class="hint">Has tret un 1 · Toca per tornar a tirar</div>
    </section>

    <footer class="history">
      <div class="history-title">Últimes tirades</div>
      <div id="historyList" class="history-list"></div>
    </footer>
  </main>

  <script>
    const PIP_MAP = {
      1: [4],
      2: [2, 6],
      3: [2, 4, 6],
      4: [0, 2, 6, 8],
      5: [0, 2, 4, 6, 8],
      6: [0, 2, 3, 5, 6, 8]
    };

    let count = 1;
    let soundOn = true;
    let history = [1];

    const diceRow = document.getElementById("diceRow");
    const valueEl = document.getElementById("value");
    const hintEl = document.getElementById("hint");
    const historyList = document.getElementById("historyList");
    const btn1 = document.getElementById("btn1");
    const btn2 = document.getElementById("btn2");
    const btnSound = document.getElementById("btnSound");
    const stage = document.getElementById("stage");

    function playTick() {
      if (!soundOn) return;
      try {
        const ctx = new (window.AudioContext || window.webkitAudioContext)();
        const osc = ctx.createOscillator();
        const gain = ctx.createGain();
        osc.type = "triangle";
        osc.frequency.value = 520;
        gain.gain.setValueAtTime(0.08, ctx.currentTime);
        gain.gain.exponentialRampToValueAtTime(0.001, ctx.currentTime + 0.07);
        osc.connect(gain);
        gain.connect(ctx.destination);
        osc.start();
        osc.stop(ctx.currentTime + 0.08);
      } catch (_) {}
    }

    function renderDice(rolls, rolling = false) {
      diceRow.className = count === 2 ? "dice-row two" : "dice-row";
      diceRow.innerHTML = "";
      rolls.forEach((n) => {
        const die = document.createElement("div");
        die.className = rolling ? "die rolling" : "die";
        const active = PIP_MAP[n] || [];
        for (let i = 0; i < 9; i++) {
          const pip = document.createElement("span");
          pip.className = active.includes(i) ? "pip on" : "pip";
          die.appendChild(pip);
        }
        diceRow.appendChild(die);
      });
    }

    function renderHistory() {
      historyList.innerHTML = "";
      history.slice(0, 10).forEach((v) => {
        const chip = document.createElement("span");
        chip.className = "chip";
        chip.textContent = v;
        historyList.appendChild(chip);
      });
    }

    function rollDice() {
      playTick();
      const temp = Array.from({ length: count }, () => Math.floor(Math.random() * 6) + 1);
      renderDice(temp, true);

      setTimeout(() => {
        const rolls = Array.from({ length: count }, () => Math.floor(Math.random() * 6) + 1);
        const total = rolls.reduce((a, b) => a + b, 0);
        renderDice(rolls, false);
        valueEl.textContent = total;
        hintEl.textContent = count === 1
          ? `Has tret un ${total} · Toca per tornar a tirar`
          : `Daus: ${rolls.join(" + ")} = ${total} · Toca per tornar a tirar`;
        history.unshift(total);
        history = history.slice(0, 20);
        renderHistory();
      }, 150);
    }

    btn1.addEventListener("click", () => {
      count = 1;
      btn1.classList.add("active");
      btn2.classList.remove("active");
      renderDice([1]);
      valueEl.textContent = "1";
    });

    btn2.addEventListener("click", () => {
      count = 2;
      btn2.classList.add("active");
      btn1.classList.remove("active");
      renderDice([1, 1]);
      valueEl.textContent = "2";
    });

    btnSound.addEventListener("click", () => {
      soundOn = !soundOn;
      btnSound.classList.toggle("active", soundOn);
    });

    stage.addEventListener("click", rollDice);

    renderDice([1]);
    renderHistory();
  </script>
</body>
</html>
