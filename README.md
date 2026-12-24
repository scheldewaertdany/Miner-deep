<!DOCTYPE html>
<html lang="fr">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <meta name="theme-color" content="#0c0f15" />
  <title>Mine Clicker RPG — Fissures, Ennemis & Speed-Mine</title>
  <style>
    :root {
      --bg: #0a0d12;
      --panel: rgba(20, 24, 34, 0.88);
      --panel-2: rgba(33, 39, 54, 0.92);
      --text: #f3f6fb;
      --muted: #b0bccf;
      --accent: #ffbe1a;
      --gem: #22d3ee;
      --star: #c084fc;
      --forge: #38bdf8;
      --danger: #f87171;
      --border: rgba(255, 200, 110, 0.24);
    }

    * {
      box-sizing: border-box;
      -webkit-user-select: none;
      user-select: none;
      -webkit-tap-highlight-color: transparent;
    }

    html, body {
      margin: 0;
      min-height: 100vh;
      font-family: system-ui, -apple-system, Segoe UI, Roboto, sans-serif;
      color: var(--text);
      background: var(--bg);
      overflow-x: hidden;
      touch-action: manipulation;
    }

    .world-bg { position: fixed; inset: 0; z-index: 0; pointer-events: none; overflow: hidden; }
    .world-bg svg { width: 100%; height: 100%; display: block; object-fit: cover; }

    .world-vignette {
      position: fixed; inset: 0; z-index: 1; pointer-events: none;
      background:
        radial-gradient(circle at 50% 24%, rgba(255, 185, 70, 0.14), rgba(10, 13, 18, 0.62) 55%, rgba(6, 8, 12, 0.88) 100%),
        linear-gradient(180deg, rgba(8, 10, 15, 0.55) 0%, rgba(10, 13, 18, 0.35) 52%, rgba(6, 8, 12, 0.86) 100%);
    }

    .torch-glow {
      position: fixed; width: 340px; height: 340px; border-radius: 50%;
      background: radial-gradient(circle, rgba(255, 168, 46, 0.18), transparent 70%);
      filter: blur(14px); z-index: 1; pointer-events: none;
      animation: torchFlicker 2.8s ease-in-out infinite alternate;
    }
    .torch-glow.left { top: 6%; left: -60px; }
    .torch-glow.right { top: 10%; right: -60px; animation-delay: -1.3s; }

    @keyframes torchFlicker {
      0% { transform: scale(0.94); opacity: 0.75; }
      100% { transform: scale(1.08); opacity: 1; }
    }

    .page { position: relative; z-index: 2; min-height: 100vh; display: flex; justify-content: center; padding: 12px; }

    .app { width: 100%; max-width: 1180px; display: grid; grid-template-columns: 1.15fr 1fr; gap: 14px; align-items: start; }
    @media (max-width: 860px) { .app { grid-template-columns: 1fr; } }

    .card {
      background: var(--panel); backdrop-filter: blur(8px); -webkit-backdrop-filter: blur(8px);
      border: 1px solid var(--border); border-bottom: 3px solid rgba(120, 74, 28, 0.7);
      border-radius: 18px; padding: 14px;
      box-shadow: 0 14px 36px rgba(0, 0, 0, 0.55), inset 0 1px 0 rgba(255, 255, 255, 0.08);
    }

    .game-header {
      display: flex; align-items: center; justify-content: space-between; gap: 10px;
      margin-bottom: 10px; padding: 6px 10px; border-radius: 12px;
      background: linear-gradient(90deg, rgba(200, 125, 50, 0.22), rgba(255, 190, 26, 0.08));
      border: 1px solid rgba(255, 190, 26, 0.25);
    }
    .game-title { font-weight: 900; letter-spacing: 0.04em; text-transform: uppercase; font-size: 14px; color: var(--accent); }
    .depth-pill { font-size: 11px; font-weight: 800; padding: 3px 9px; border-radius: 999px; background: rgba(0,0,0,0.45); border: 1px solid rgba(255,255,255,0.14); }

    .stats-bar { display: grid; grid-template-columns: repeat(6, 1fr); gap: 7px; margin-bottom: 12px; }
    @media (max-width: 820px) { .stats-bar { grid-template-columns: repeat(3, 1fr); } }
    @media (max-width: 480px) { .stats-bar { grid-template-columns: repeat(2, 1fr); } }

    .stat { background: var(--panel-2); border-radius: 12px; padding: 8px 9px; border: 1px solid rgba(255,255,255,0.08); }
    .stat small { color: var(--muted); display: block; font-size: 10px; }
    .stat strong { font-size: 14px; }
    .stat.gem strong { color: var(--gem); }
    .stat.star strong { color: var(--star); }

    .mine-stage {
      position: relative;
      background: linear-gradient(180deg, rgba(24, 29, 41, 0.55) 0%, rgba(12, 16, 24, 0.72) 72%, rgba(7, 9, 14, 0.92) 100%);
      border: 1px solid rgba(255, 190, 26, 0.25); border-radius: 16px;
      height: 365px; display: flex; flex-direction: column; align-items: center; justify-content: center;
      overflow: hidden; box-shadow: inset 0 0 40px rgba(0, 0, 0, 0.65);
    }

    .speed-banner {
      position: absolute; top: 10px; left: 12px; right: 12px; z-index: 4;
      display: flex; justify-content: space-between; align-items: center; gap: 8px;
      font-size: 11px; font-weight: 800; pointer-events: none;
    }
    .speed-chip {
      padding: 3px 9px; border-radius: 999px;
      background: rgba(10, 14, 22, 0.85); border: 1px solid rgba(34, 211, 238, 0.45); color: var(--gem);
    }
    .speed-chip.gold { border-color: rgba(255, 190, 26, 0.5); color: var(--accent); }

    .mine-floor { position: absolute; left: 0; right: 0; bottom: 0; height: 78px; background: linear-gradient(180deg, rgba(255,190,26,0.06), rgba(0,0,0,0.62)); border-top: 2px solid rgba(200,125,50,0.35); z-index: 1; }
    .bg-miners { position: absolute; inset: 0; pointer-events: none; z-index: 2; }

    .miner { position: absolute; bottom: 18px; width: 64px; height: 64px; display: none; opacity: 0; transition: opacity 0.25s ease, transform 0.12s ease; filter: drop-shadow(0 4px 6px rgba(0,0,0,0.75)); }
    .miner.active { display: block; opacity: 1; }
    .miner.left { left: 7%; }
    .miner.right { right: 7%; transform: scaleX(-1); }
    .miner.far-left { left: 21%; bottom: 44px; transform: scale(0.78); }
    .miner.far-right { right: 21%; bottom: 44px; transform: scale(-0.78, 0.78); }
    .miner.far-left.active, .miner.far-right.active { opacity: 0.85; }
    .miner .pick-arm { transform-origin: 36px 34px; }
    .miner.swing .pick-arm { animation: pickSwing 0.24s ease-out; }
    .miner.swing { animation: minerHop 0.24s ease-out; }
    .miner.right.swing { animation: minerHopRight 0.24s ease-out; }
    .miner.far-right.swing { animation: minerHopFarRight 0.24s ease-out; }

    @keyframes pickSwing { 0% { transform: rotate(22deg); } 45% { transform: rotate(-58deg); } 100% { transform: rotate(0deg); } }
    @keyframes minerHop { 0% { transform: translateY(0); } 45% { transform: translateY(-5px); } 100% { transform: translateY(0); } }
    @keyframes minerHopRight { 0% { transform: scaleX(-1) translateY(0); } 45% { transform: scaleX(-1) translateY(-5px); } 100% { transform: scaleX(-1) translateY(0); } }
    @keyframes minerHopFarRight { 0% { transform: scale(-0.78,0.78) translateY(0); } 45% { transform: scale(-0.78,0.78) translateY(-5px); } 100% { transform: scale(-0.78,0.78) translateY(0); } }

    .spark { position: absolute; width: 7px; height: 7px; border-radius: 50%; background: var(--accent); pointer-events: none; z-index: 4; animation: sparkPop 0.45s ease-out forwards; }
    @keyframes sparkPop { 0% { opacity: 1; transform: translate(-50%,-50%) scale(1); } 100% { opacity: 0; transform: translate(calc(-50% + var(--dx)), calc(-50% + var(--dy))) scale(0.2); } }

    .ore-info { text-align: center; margin-bottom: 8px; z-index: 3; margin-top: 16px; }
    .ore-rarity { display: inline-block; padding: 3px 10px; border-radius: 999px; font-size: 11px; font-weight: 800; text-transform: uppercase; letter-spacing: 0.06em; background: rgba(0,0,0,0.55); border: 1px solid rgba(255,255,255,0.14); margin-bottom: 4px; }

    .ore-btn {
      width: 148px; height: 148px; border-radius: 28px; border: 3px solid rgba(255,220,140,0.45);
      cursor: pointer; display: flex; align-items: center; justify-content: center;
      position: relative; z-index: 3; touch-action: manipulation; overflow: hidden;
      transition: transform 0.07s ease, box-shadow 0.2s ease;
    }
    .ore-btn.enemy { border-color: rgba(248, 113, 113, 0.75); }
    .ore-btn:active, .ore-btn.hit { transform: scale(0.92) rotate(-2deg); }

    .crack-overlay {
      position: absolute; inset: 0; pointer-events: none; opacity: 0;
      transition: opacity 0.14s ease;
    }
    .crack-overlay.stage-1 { opacity: 0.55; }
    .crack-overlay.stage-2 { opacity: 0.85; }
    .crack-overlay.stage-3 { opacity: 1; }

    .mat-icon { display: inline-flex; align-items: center; justify-content: center; vertical-align: middle; flex-shrink: 0; filter: drop-shadow(0 3px 5px rgba(0,0,0,0.55)); }

    .click-dmg-badge { margin-top: 8px; padding: 4px 12px; border-radius: 999px; background: rgba(10,13,18,0.9); border: 1px solid rgba(255,190,26,0.4); font-size: 12px; font-weight: 800; color: var(--accent); z-index: 3; }
    .hp-wrap { width: 80%; margin-top: 10px; z-index: 3; }
    .hp-bar { width: 100%; height: 16px; background: rgba(8,10,15,0.92); border-radius: 999px; overflow: hidden; border: 1px solid rgba(255,255,255,0.16); }
    .hp-fill { height: 100%; width: 100%; background: linear-gradient(90deg, #e5484d, #ffbe1a); transition: width 0.1s linear; }
    .hp-text { text-align: center; font-size: 12px; color: var(--muted); margin-top: 5px; font-weight: 600; }

    .floating-text { position: absolute; font-weight: 900; font-size: 15px; pointer-events: none; animation: floatUp 0.78s ease-out forwards; text-shadow: 0 2px 8px rgba(0,0,0,0.95); z-index: 6; white-space: nowrap; display: inline-flex; align-items: center; gap: 4px; }
    @keyframes floatUp { 0% { opacity: 1; transform: translate(-50%,0) scale(0.95); } 100% { opacity: 0; transform: translate(-50%,-70px) scale(1.16); } }

    .prestige-box { margin-top: 12px; background: linear-gradient(135deg, rgba(192,132,252,0.2), rgba(28,33,46,0.92)); border: 1px solid rgba(192,132,252,0.5); border-radius: 14px; padding: 12px; display: flex; justify-content: space-between; align-items: center; gap: 10px; flex-wrap: wrap; }
    .prestige-box small { color: var(--muted); display: block; margin-top: 2px; font-size: 12px; }
    .prestige-btn { background: linear-gradient(180deg, #b85cff, #7e22ce); color: #fff; border: 1px solid rgba(255,255,255,0.25); border-bottom: 3px solid #4c1d95; border-radius: 12px; padding: 10px 14px; font-weight: 900; font-size: 13px; cursor: pointer; }
    .prestige-btn:disabled { opacity: 0.4; cursor: not-allowed; }

    .perk-shop { margin-top: 12px; background: rgba(15,19,28,0.88); border: 1px solid rgba(192,132,252,0.35); border-radius: 14px; padding: 12px; }
    .perk-shop h3 { margin: 0 0 8px; font-size: 14px; color: var(--star); }
    .perk-list { display: grid; gap: 7px; }
    .perk-btn { width: 100%; text-align: left; background: var(--panel-2); border: 1px solid rgba(192,132,252,0.3); border-bottom: 2px solid rgba(0,0,0,0.45); color: var(--text); border-radius: 11px; padding: 9px 11px; cursor: pointer; display: flex; justify-content: space-between; align-items: center; gap: 8px; }
    .perk-btn:disabled { opacity: 0.45; cursor: not-allowed; }
    .perk-btn small { color: var(--muted); display: block; margin-top: 2px; font-size: 11px; }
    .perk-cost { color: var(--star); font-weight: 900; white-space: nowrap; font-size: 12px; }

    h2 { margin: 0 0 9px; font-size: 16px; color: #ffe19c; }
    .upgrades { display: grid; gap: 7px; margin-bottom: 13px; max-height: 340px; overflow-y: auto; padding-right: 4px; }
    .upgrade-btn { width: 100%; text-align: left; background: var(--panel-2); border: 1px solid rgba(255,255,255,0.12); border-bottom: 3px solid rgba(0,0,0,0.5); color: var(--text); border-radius: 12px; padding: 9px 12px; cursor: pointer; display: flex; justify-content: space-between; align-items: center; gap: 8px; }
    .upgrade-btn.locked { opacity: 0.55; border-style: dashed; border-color: rgba(192,132,252,0.35); }
    .upgrade-btn:disabled { opacity: 0.45; cursor: not-allowed; }
    .upgrade-btn small { color: var(--muted); display: block; margin-top: 2px; font-size: 11px; }

    .forge-box { background: rgba(14,22,34,0.9); border: 1px solid rgba(56,189,248,0.35); border-radius: 14px; padding: 11px; margin-bottom: 13px; }
    .forge-box h2 { color: var(--forge); margin-bottom: 8px; }
    .forge-list { display: grid; gap: 8px; max-height: 230px; overflow-y: auto; padding-right: 4px; }
    .forge-card { background: var(--panel-2); border: 1px solid rgba(56,189,248,0.25); border-radius: 12px; padding: 9px 11px; display: flex; justify-content: space-between; align-items: center; gap: 10px; }
    .forge-meta small { display: block; color: var(--muted); font-size: 11px; margin-top: 2px; }
    .forge-recipe { display: flex; flex-wrap: wrap; gap: 4px; margin-top: 5px; }
    .req-pill { font-size: 10px; font-weight: 700; padding: 2px 7px; border-radius: 999px; border: 1px solid rgba(255,255,255,0.14); background: rgba(0,0,0,0.35); display: inline-flex; align-items: center; gap: 3px; }
    .req-pill.ok { color: #4ade80; border-color: rgba(74,222,128,0.45); }
    .req-pill.missing { color: #f87171; border-color: rgba(248,113,113,0.35); }
    .forge-btn { background: linear-gradient(180deg, #0ea5e9, #0369a1); color: #fff; border: 1px solid rgba(255,255,255,0.2); border-bottom: 2px solid #0c4a6e; border-radius: 10px; padding: 8px 11px; font-size: 12px; font-weight: 800; cursor: pointer; white-space: nowrap; }
    .forge-btn:disabled { opacity: 0.42; cursor: not-allowed; }
    .forge-btn.equipped { background: rgba(34,197,94,0.2); border-color: rgba(74,222,128,0.5); color: #86efac; }

    .inventory { display: grid; grid-template-columns: repeat(2, 1fr); gap: 6px; max-height: 280px; overflow-y: auto; padding-right: 4px; }
    .inv-item { background: var(--panel-2); border: 1px solid rgba(255,255,255,0.08); border-radius: 10px; padding: 7px 9px; display: flex; justify-content: space-between; align-items: center; font-size: 12px; gap: 6px; }
    .inv-item.junk { border-color: rgba(248,113,113,0.25); opacity: 0.88; }
    .inv-label { display: inline-flex; align-items: center; gap: 6px; }

    .chance-table { margin-top: 12px; font-size: 11px; color: var(--muted); display: flex; flex-wrap: wrap; gap: 5px; max-height: 82px; overflow-y: auto; }
    .chance-pill { background: rgba(16,20,30,0.85); border: 1px solid rgba(255,255,255,0.12); padding: 3px 7px; border-radius: 999px; display: inline-flex; align-items: center; gap: 4px; }

    .actions { display: flex; flex-wrap: wrap; gap: 8px; margin-top: 12px; }
    .secondary-btn { background: rgba(24,30,44,0.9); border: 1px solid rgba(255,190,26,0.25); border-bottom: 2px solid rgba(0,0,0,0.5); color: var(--text); padding: 8px 12px; border-radius: 10px; cursor: pointer; font-size: 12px; font-weight: 700; }

    .save-io { margin-top: 10px; background: rgba(12,16,24,0.94); border: 1px solid rgba(255,190,26,0.25); border-radius: 12px; padding: 10px; display: none; }
    .save-io.open { display: block; }
    .save-io textarea { width: 100%; min-height: 92px; background: #080b10; color: var(--text); border: 1px solid rgba(255,255,255,0.14); border-radius: 8px; padding: 8px; font-family: ui-monospace, SFMono-Regular, Menlo, monospace; font-size: 11px; resize: vertical; -webkit-user-select: text; user-select: text; }
    .save-io-row { display: flex; flex-wrap: wrap; gap: 8px; margin-top: 8px; }
    .status-msg { margin-top: 8px; font-size: 12px; color: var(--accent); min-height: 16px; font-weight: 700; }
  </style>
</head>
<body>
  <div class="world-bg" aria-hidden="true">
    <svg viewBox="0 0 1200 900" preserveAspectRatio="xMidYMid slice">
      <defs>
        <linearGradient id="rockGrad" x1="0" y1="0" x2="0" y2="1">
          <stop offset="0%" stop-color="#2b2623" /><stop offset="45%" stop-color="#1b191c" /><stop offset="100%" stop-color="#101218" />
        </linearGradient>
        <linearGradient id="timberGrad" x1="0" y1="0" x2="1" y2="0">
          <stop offset="0%" stop-color="#5c3618" /><stop offset="50%" stop-color="#7c4a21" /><stop offset="100%" stop-color="#42250f" />
        </linearGradient>
      </defs>
      <rect width="1200" height="900" fill="url(#rockGrad)" />
      <path d="M0 160 Q300 125 600 175 T1200 150 L1200 900 L0 900 Z" fill="#17161d" opacity="0.7" />
      <path d="M0 420 Q360 375 740 435 T1200 400 L1200 900 L0 900 Z" fill="#12141c" opacity="0.75" />
      <path d="M0 680 Q420 650 820 705 T1200 675 L1200 900 L0 900 Z" fill="#0b0d13" opacity="0.85" />
      <rect x="40" y="0" width="38" height="900" fill="url(#timberGrad)" opacity="0.55" />
      <rect x="1122" y="0" width="38" height="900" fill="url(#timberGrad)" opacity="0.55" />
      <rect x="0" y="54" width="1200" height="28" fill="url(#timberGrad)" opacity="0.45" />
      <rect x="0" y="838" width="1200" height="12" fill="#374151" opacity="0.65" />
    </svg>
  </div>
  <div class="torch-glow left" aria-hidden="true"></div>
  <div class="torch-glow right" aria-hidden="true"></div>
  <div class="world-vignette" aria-hidden="true"></div>

  <div class="page">
    <div class="app">
      <div class="card">
        <div class="game-header">
          <div class="game-title">⛏️ Deep Mine Clicker</div>
          <div class="depth-pill" id="depthBadge">Profondeur 0m</div>
        </div>

        <div class="stats-bar">
          <div class="stat"><small>Pièces</small><strong id="coins">0</strong></div>
          <div class="stat gem"><small>Gemmes</small><strong id="gems">0</strong></div>
          <div class="stat"><small>DPS Auto</small><strong id="dps">0</strong></div>
          <div class="stat"><small>Cadence</small><strong id="atkSpeed">0.00/s</strong></div>
          <div class="stat"><small>Cassés</small><strong id="minedCount">0</strong></div>
          <div class="stat star"><small>Éclats</small><strong id="shardsStat">0 (x1.00)</strong></div>
        </div>

        <div class="mine-stage" id="mineStage">
          <div class="speed-banner">
            <span class="speed-chip" id="speedTimerChip">⏱️ Chrono : prêt</span>
            <span class="speed-chip gold" id="speedRecordChip">🏆 Record : --</span>
          </div>
          <div class="mine-floor"></div>

          <div class="bg-miners" aria-hidden="true">
            <svg class="miner left miner-svg" id="miner1" viewBox="0 0 64 64"><rect x="20" y="34" width="20" height="18" rx="4" fill="#3b82f6" /><circle cx="30" cy="24" r="10" fill="#fcd34d" /><path d="M18 22 Q30 10 42 22 Z" fill="#f5b700" /><g class="pick-arm"><line x1="36" y1="36" x2="54" y2="20" stroke="#a16207" stroke-width="4" stroke-linecap="round" /><path d="M47 13 Q57 18 60 28" fill="none" stroke="#cbd5e1" stroke-width="4" stroke-linecap="round" /></g></svg>
            <svg class="miner right miner-svg" id="miner2" viewBox="0 0 64 64"><rect x="20" y="34" width="20" height="18" rx="4" fill="#ef4444" /><circle cx="30" cy="24" r="10" fill="#fcd34d" /><path d="M18 22 Q30 10 42 22 Z" fill="#f5b700" /><g class="pick-arm"><line x1="36" y1="36" x2="54" y2="20" stroke="#a16207" stroke-width="4" stroke-linecap="round" /><path d="M47 13 Q57 18 60 28" fill="none" stroke="#cbd5e1" stroke-width="4" stroke-linecap="round" /></g></svg>
            <svg class="miner far-left miner-svg" id="miner3" viewBox="0 0 64 64"><rect x="20" y="34" width="20" height="18" rx="4" fill="#10b981" /><circle cx="30" cy="24" r="10" fill="#fcd34d" /><path d="M18 22 Q30 10 42 22 Z" fill="#f5b700" /><g class="pick-arm"><line x1="36" y1="36" x2="54" y2="20" stroke="#a16207" stroke-width="4" stroke-linecap="round" /><path d="M47 13 Q57 18 60 28" fill="none" stroke="#cbd5e1" stroke-width="4" stroke-linecap="round" /></g></svg>
            <svg class="miner far-right miner-svg" id="miner4" viewBox="0 0 64 64"><rect x="20" y="34" width="20" height="18" rx="4" fill="#a855f7" /><circle cx="30" cy="24" r="10" fill="#fcd34d" /><path d="M18 22 Q30 10 42 22 Z" fill="#f5b700" /><g class="pick-arm"><line x1="36" y1="36" x2="54" y2="20" stroke="#a16207" stroke-width="4" stroke-linecap="round" /><path d="M47 13 Q57 18 60 28" fill="none" stroke="#cbd5e1" stroke-width="4" stroke-linecap="round" /></g></svg>
          </div>

          <div class="ore-info">
            <div class="ore-rarity" id="oreRarity">Commun</div>
            <div id="oreName" style="font-size: 21px; font-weight: 800;">Pierre</div>
          </div>

          <button class="ore-btn" id="oreBtn" type="button" aria-label="Miner le bloc"></button>
          <div class="click-dmg-badge" id="clickDmgBadge">1 clic = 1 dégât</div>

          <div class="hp-wrap">
            <div class="hp-bar"><div class="hp-fill" id="hpFill"></div></div>
            <div class="hp-text" id="hpText">12 / 12 HP</div>
          </div>
        </div>

        <div class="prestige-box">
          <div>
            <strong style="color: var(--star);">✨ Prestige Stellaire (Renaissances : <span id="prestigeCount">0</span>)</strong>
            <small id="prestigeInfo">Gain potentiel : +0 éclat | +15% permanent par éclat</small>
          </div>
          <button class="prestige-btn" id="prestigeBtn" type="button" disabled>Prestige (+0 ✨)</button>
        </div>

        <div class="perk-shop">
          <h3>Boutique Permanente (Éclats stellaires)</h3>
          <div class="perk-list" id="perkShopList"></div>
        </div>

        <div class="chance-table" id="chanceTable"></div>

        <div class="actions">
          <button class="secondary-btn" id="sellAllBtn" type="button">Vendre minerais</button>
          <button class="secondary-btn" id="exportJsonBtn" type="button">Exporter JSON</button>
          <button class="secondary-btn" id="importJsonBtn" type="button">Importer JSON</button>
          <button class="secondary-btn" id="resetBtn" type="button">Reset total</button>
        </div>

        <div class="save-io" id="saveIoPanel">
          <textarea id="saveJsonArea" placeholder="Colle ici un JSON de sauvegarde..."></textarea>
          <div class="save-io-row">
            <button class="secondary-btn" id="copyJsonBtn" type="button">Copier JSON</button>
            <button class="secondary-btn" id="downloadJsonBtn" type="button">Télécharger .json</button>
            <button class="secondary-btn" id="applyJsonBtn" type="button">Charger ce JSON</button>
            <button class="secondary-btn" id="closeJsonBtn" type="button">Fermer</button>
          </div>
        </div>

        <div class="status-msg" id="statusMsg"></div>
      </div>

      <div class="card">
        <h2>Améliorations (débloquées aussi par Prestige)</h2>
        <div class="upgrades" id="upgradesList"></div>

        <div class="forge-box">
          <h2>🔨 Forge (Fusion d'outils spéciaux)</h2>
          <div class="forge-list" id="forgeList"></div>
        </div>

        <h2>Inventaire (24 matériaux + loot ennemis)</h2>
        <div class="inventory" id="inventory"></div>
      </div>
    </div>
  </div>

  <script>
    const MATERIALS = [
      { id: "stone",      name: "Pierre",             shape: "rock",    rarity: "Commun",       color: "#6b7280", shade: "#374151", light: "#9ca3af", weight: 38,   baseHp: 12,   value: 2,     luckScale: -0.45 },
      { id: "clay",       name: "Argile",             shape: "brick",   rarity: "Commun",       color: "#b45309", shade: "#78350f", light: "#f59e0b", weight: 30,   baseHp: 16,   value: 3,     luckScale: -0.35 },
      { id: "sandstone",  name: "Grès",               shape: "brick",   rarity: "Commun",       color: "#d6b36a", shade: "#927134", light: "#fde68a", weight: 25,   baseHp: 20,   value: 4,     luckScale: -0.25 },
      { id: "coal",       name: "Charbon",            shape: "rock",    rarity: "Peu commun",   color: "#334155", shade: "#0f172a", light: "#64748b", weight: 21,   baseHp: 26,   value: 6,     luckScale: -0.05 },
      { id: "copper",     name: "Cuivre",             shape: "brick",   rarity: "Peu commun",   color: "#ea580c", shade: "#9a3412", light: "#fdba74", weight: 18,   baseHp: 34,   value: 9,     luckScale: 0.05 },
      { id: "iron",       name: "Fer",                shape: "ingot",   rarity: "Peu commun",   color: "#94a3b8", shade: "#475569", light: "#e2e8f0", weight: 15,   baseHp: 45,   value: 14,    luckScale: 0.12 },
      { id: "tin",        name: "Étain",              shape: "brick",   rarity: "Rare",         color: "#cbd5e1", shade: "#64748b", light: "#f8fafc", weight: 11,   baseHp: 62,   value: 22,    luckScale: 0.22 },
      { id: "silver",     name: "Argent",             shape: "ingot",   rarity: "Rare",         color: "#e2e8f0", shade: "#94a3b8", light: "#ffffff", weight: 8.5,  baseHp: 85,   value: 35,    luckScale: 0.32 },
      { id: "gold",       name: "Or",                 shape: "ingot",   rarity: "Rare",         color: "#f5b700", shade: "#b45309", light: "#fef08a", weight: 6.5,  baseHp: 120,  value: 55,    luckScale: 0.45 },
      { id: "quartz",     name: "Quartz Rose",        shape: "crystal", rarity: "Épique",       color: "#f472b6", shade: "#be185d", light: "#fbcfe8", weight: 4.8,  baseHp: 170,  value: 85,    luckScale: 0.55 },
      { id: "amethyst",   name: "Améthyste",          shape: "crystal", rarity: "Épique",       color: "#a855f7", shade: "#6b21a8", light: "#e9d5ff", weight: 3.6,  baseHp: 240,  value: 130,   luckScale: 0.65 },
      { id: "emerald",    name: "Émeraude",           shape: "crystal", rarity: "Épique",       color: "#10b981", shade: "#047857", light: "#a7f3d0", weight: 2.7,  baseHp: 330,  value: 200,   luckScale: 0.72 },
      { id: "ruby",       name: "Rubis",              shape: "crystal", rarity: "Légendaire",   color: "#ef4444", shade: "#991b1b", light: "#fecaca", weight: 1.9,  baseHp: 460,  value: 320,   luckScale: 0.85 },
      { id: "sapphire",   name: "Saphir",             shape: "crystal", rarity: "Légendaire",   color: "#3b82f6", shade: "#1d4ed8", light: "#bfdbfe", weight: 1.4,  baseHp: 640,  value: 500,   luckScale: 0.92 },
      { id: "diamond",    name: "Diamant",            shape: "crystal", rarity: "Légendaire",   color: "#38bdf8", shade: "#0369a1", light: "#e0f2fe", weight: 1.0,  baseHp: 900,  value: 800,   luckScale: 1.0 },
      { id: "obsidian",   name: "Obsidienne",         shape: "rock",    rarity: "Mythique",     color: "#4f46e5", shade: "#1e1b4b", light: "#a5b4fc", weight: 0.72, baseHp: 1250, value: 1300,  luckScale: 1.15 },
      { id: "mythril",    name: "Mithril",            shape: "ingot",   rarity: "Mythique",     color: "#2dd4bf", shade: "#0f766e", light: "#99f6e4", weight: 0.52, baseHp: 1750, value: 2100,  luckScale: 1.25 },
      { id: "aether",     name: "Cristal d'Éther",    shape: "crystal", rarity: "Mythique",     color: "#c084fc", shade: "#7e22ce", light: "#f3e8ff", weight: 0.36, baseHp: 2450, value: 3400,  luckScale: 1.4 },
      { id: "orichalque", name: "Orichalque",         shape: "brick",   rarity: "Relique",      color: "#fb923c", shade: "#c2410c", light: "#ffedd5", weight: 0.24, baseHp: 3400, value: 5600,  luckScale: 1.55 },
      { id: "solarium",   name: "Solarium",           shape: "core",    rarity: "Relique",      color: "#facc15", shade: "#ca8a04", light: "#fef9c3", weight: 0.16, baseHp: 4800, value: 9200,  luckScale: 1.7 },
      { id: "voidstone",  name: "Pierre du Néant",    shape: "rock",    rarity: "Relique",      color: "#6366f1", shade: "#1e1b4b", light: "#c7d2fe", weight: 0.10, baseHp: 6800, value: 15000, luckScale: 1.85 },
      { id: "stardust",   name: "Poussière d'Étoile", shape: "core",    rarity: "Céleste",      color: "#f472b6", shade: "#9d174d", light: "#fce7f3", weight: 0.06, baseHp: 9600, value: 25000, luckScale: 2.0 },
      { id: "chronite",   name: "Chronite",           shape: "core",    rarity: "Céleste",      color: "#34d399", shade: "#065f46", light: "#d1fae5", weight: 0.03, baseHp: 14000,value: 42000, luckScale: 2.2 },
      { id: "omega",      name: "Cœur Oméga",         shape: "core",    rarity: "Transcendant", color: "#e0f2fe", shade: "#0284c7", light: "#ffffff", weight: 0.015,baseHp: 22000,value: 80000, luckScale: 2.5 }
    ];

    const ENEMIES = [
      { id: "zombie",   name: "Zombie de Galerie", emoji: "🧟", color: "#4ade80", hpMult: 1.25, coins: 4, junkId: "rotten_flesh", junkName: "Chair putréfiée", junkIcon: "🥩", junkValue: 1 },
      { id: "spider",   name: "Araignée des Caves", emoji: "🕷️", color: "#f87171", hpMult: 1.05, coins: 5, junkId: "cobweb",       junkName: "Toile collante",    junkIcon: "🕸️", junkValue: 1 },
      { id: "skeleton", name: "Squelette Errant",   emoji: "💀", color: "#e2e8f0", hpMult: 1.18, coins: 6, junkId: "bone_dust",    junkName: "Poudre d'os",       junkIcon: "🦴", junkValue: 1 }
    ];

    const FORGE_TOOLS = [
      { id: "copper_pick", name: "Pioche Renforcée", icon: "🪓", effectText: "+15 dégâts de clic", clickBonus: 15, critBonus: 0, valueBonus: 0, ingredients: { stone: 12, copper: 4 } },
      { id: "gold_hammer", name: "Marteau d'Or", icon: "🔨", effectText: "+55 dégâts de clic & +5% crit", clickBonus: 55, critBonus: 0.05, valueBonus: 0, ingredients: { iron: 6, gold: 4 } },
      { id: "crystal_drill", name: "Foreuse Cristalline", icon: "💠", effectText: "+180 dégâts de clic & +15% valeur", clickBonus: 180, critBonus: 0, valueBonus: 0.15, ingredients: { emerald: 3, diamond: 2 } },
      { id: "aether_breaker", name: "Brise-Faille Éthéré", icon: "⚡", effectText: "+520 dégâts de clic & +10% crit", clickBonus: 520, critBonus: 0.10, valueBonus: 0.20, ingredients: { mythril: 2, aether: 2 } },
      { id: "omega_gauntlet", name: "Gantelet Oméga", icon: "👑", effectText: "+1600 dégâts de clic & +35% valeur", clickBonus: 1600, critBonus: 0.15, valueBonus: 0.35, ingredients: { stardust: 1, omega: 1 } }
    ];

    const UPGRADES = [
      { id: "pickLevel", name: "Pioche (Puissance clic)", baseCost: 20, growth: 1.52, unlockPrestige: 0, getDesc: (s) => "1 clic = " + getClickDamage(s) + " dégât" + (getClickDamage(s) > 1 ? "s" : "") },
      { id: "critChanceLevel", name: "Chance Critique", baseCost: 45, growth: 1.65, maxLevel: 25, unlockPrestige: 0, getDesc: (s) => "Crit : " + Math.round(getCritChance(s) * 100) + "% (max 80%)" },
      { id: "critMultLevel", name: "Multiplicateur Crit", baseCost: 85, growth: 1.72, unlockPrestige: 0, getDesc: (s) => "Dégâts crit : x" + getCritMult(s).toFixed(1) },
      { id: "minerLevel", name: "Mineur Auto (DPS)", baseCost: 50, growth: 1.58, unlockPrestige: 0, getDesc: (s) => s.minerLevel === 0 ? "Aucun mineur acheté" : "Dégâts/coup auto : " + getMinerHitDamage(s) },
      { id: "minerSpeedLevel", name: "Vitesse d'attaque Mineurs", baseCost: 110, growth: 1.85, maxLevel: 20, unlockPrestige: 0, getDesc: (s) => "Frappe : " + getAttacksPerSecond(s).toFixed(2) + " / sec" },
      { id: "luckLevel", name: "Chance Rareté", baseCost: 130, growth: 1.82, unlockPrestige: 0, getDesc: (s) => "Pousse les minerais rares au spawn" },
      { id: "yieldLevel", name: "Butin & Valeur", baseCost: 160, growth: 1.78, unlockPrestige: 0, getDesc: (s) => "Valeur vente : x" + getValueMult(s).toFixed(2) + " | Bonus x" + getYieldBonus(s) },
      { id: "seismicLevel", name: "Frappe Sismique", baseCost: 320, growth: 1.85, unlockPrestige: 1, getDesc: (s) => "+" + (s.seismicLevel * 20) + " dégâts fixes par clic" },
      { id: "gemHunterLevel", name: "Aimant à Gemmes", baseCost: 600, growth: 1.95, unlockPrestige: 2, getDesc: (s) => "+" + (s.gemHunterLevel * 1) + " gemme bonus sur Speed-Mine" },
      { id: "bossSlayerLevel", name: "Exterminateur de Galeries", baseCost: 1200, growth: 2.0, unlockPrestige: 3, getDesc: (s) => "Réduit l'embuscade ennemie & +" + (s.bossSlayerLevel * 15) + "% pièces" }
    ];

    const PRESTIGE_PERKS = [
      { id: "clickMastery", name: "Résonance de Pioche", baseCost: 1, growth: 1.6, maxLevel: 20, getDesc: (s) => "+" + (s.perkLevels.clickMastery * 25) + "% dégâts de clic permanents" },
      { id: "autoSwarm", name: "Essaim Stellaire", baseCost: 1, growth: 1.65, maxLevel: 20, getDesc: (s) => "+" + (s.perkLevels.autoSwarm * 25) + "% DPS auto permanent" },
      { id: "astroLuck", name: "Astro-Chance", baseCost: 2, growth: 1.8, maxLevel: 12, getDesc: (s) => "+" + (s.perkLevels.astroLuck * 0.25).toFixed(2) + " bonus rareté au spawn" },
      { id: "speedMastery", name: "Maîtrise du Chrono", baseCost: 2, growth: 1.75, maxLevel: 10, getDesc: (s) => "+" + (s.perkLevels.speedMastery * 25) + "% récompenses Speed-Mine" },
      { id: "richStart", name: "Départ Riche", baseCost: 2, growth: 1.9, maxLevel: 10, getDesc: (s) => (s.perkLevels.richStart * 1500).toLocaleString("fr-FR") + " pièces au prochain Prestige" }
    ];

    const STORAGE_KEY = "mine_clicker_spck_mega_v5";
    const PRESTIGE_THRESHOLD = 5000;

    function createDefaultPerkLevels() { return { clickMastery: 0, autoSwarm: 0, astroLuck: 0, speedMastery: 0, richStart: 0 }; }
    function createDefaultJunk() { return { rotten_flesh: 0, cobweb: 0, bone_dust: 0 }; }

    function createDefaultState(keepPrestige = null) {
      const perks = keepPrestige ? keepPrestige.perkLevels : createDefaultPerkLevels();
      const startCoins = perks.richStart * 1500;
      const nextPrestigeCount = keepPrestige ? keepPrestige.prestigeCount : 0;
      return {
        coins: startCoins, gems: keepPrestige ? keepPrestige.gems : 0, totalEarnedCoins: startCoins, minedCount: 0,
        bestSpeedSec: keepPrestige ? keepPrestige.bestSpeedSec : null,
        pickLevel: 1, critChanceLevel: 0, critMultLevel: 0, minerLevel: 0, minerSpeedLevel: 0, luckLevel: 0, yieldLevel: 0,
        seismicLevel: 0, gemHunterLevel: 0, bossSlayerLevel: 0,
        stellarShards: keepPrestige ? keepPrestige.stellarShards : 0,
        claimedShards: keepPrestige ? keepPrestige.claimedShards : 0,
        prestigeCount: nextPrestigeCount,
        perkLevels: { ...createDefaultPerkLevels(), ...perks },
        forgedTools: keepPrestige ? [...keepPrestige.forgedTools] : [],
        equippedToolId: keepPrestige ? keepPrestige.equippedToolId : null,
        inventory: MATERIALS.reduce((acc, m) => { acc[m.id] = 0; return acc; }, {}),
        junk: createDefaultJunk(),
        currentKind: "ore", currentOreId: "stone", currentEnemyId: "zombie",
        currentHp: 12, maxHp: 12
      };
    }

    function sanitizeState(parsed) {
      const fallback = createDefaultState();
      if (!parsed || typeof parsed !== "object") return fallback;
      const cleanInv = { ...fallback.inventory };
      if (parsed.inventory && typeof parsed.inventory === "object") {
        for (const m of MATERIALS) { const v = Number(parsed.inventory[m.id]); if (Number.isFinite(v) && v >= 0) cleanInv[m.id] = Math.floor(v); }
      }
      const cleanJunk = createDefaultJunk();
      if (parsed.junk && typeof parsed.junk === "object") {
        for (const k of Object.keys(cleanJunk)) { const v = Number(parsed.junk[k]); if (Number.isFinite(v) && v >= 0) cleanJunk[k] = Math.floor(v); }
      }
      const cleanPerks = { ...fallback.perkLevels };
      if (parsed.perkLevels && typeof parsed.perkLevels === "object") {
        for (const p of PRESTIGE_PERKS) { const v = Number(parsed.perkLevels[p.id]); if (Number.isFinite(v) && v >= 0) cleanPerks[p.id] = Math.min(p.maxLevel, Math.floor(v)); }
      }
      const validToolIds = new Set(FORGE_TOOLS.map((t) => t.id));
      const forgedTools = Array.isArray(parsed.forgedTools) ? [...new Set(parsed.forgedTools.filter((id) => validToolIds.has(id)))] : [];
      const equippedToolId = validToolIds.has(parsed.equippedToolId) && forgedTools.includes(parsed.equippedToolId) ? parsed.equippedToolId : (forgedTools[forgedTools.length - 1] || null);
      const num = (key, min, def) => { const v = Number(parsed[key]); return Number.isFinite(v) && v >= min ? Math.floor(v) : def; };
      const oreExists = MATERIALS.some((m) => m.id === parsed.currentOreId);
      const enemyExists = ENEMIES.some((e) => e.id === parsed.currentEnemyId);
      const maxHp = num("maxHp", 1, 12);
      const currentHp = Math.min(maxHp, Math.max(1, num("currentHp", 1, maxHp)));
      const bestSpeedSec = typeof parsed.bestSpeedSec === "number" && Number.isFinite(parsed.bestSpeedSec) && parsed.bestSpeedSec > 0 ? parsed.bestSpeedSec : null;
      return {
        coins: num("coins", 0, 0), gems: num("gems", 0, 0), totalEarnedCoins: num("totalEarnedCoins", 0, 0), minedCount: num("minedCount", 0, 0), bestSpeedSec,
        pickLevel: Math.max(1, num("pickLevel", 1, 1)), critChanceLevel: Math.min(25, num("critChanceLevel", 0, 0)),
        critMultLevel: num("critMultLevel", 0, 0), minerLevel: num("minerLevel", 0, 0), minerSpeedLevel: Math.min(20, num("minerSpeedLevel", 0, 0)),
        luckLevel: num("luckLevel", 0, 0), yieldLevel: num("yieldLevel", 0, 0),
        seismicLevel: num("seismicLevel", 0, 0), gemHunterLevel: num("gemHunterLevel", 0, 0), bossSlayerLevel: num("bossSlayerLevel", 0, 0),
        stellarShards: num("stellarShards", 0, 0), claimedShards: num("claimedShards", 0, 0), prestigeCount: num("prestigeCount", 0, 0),
        perkLevels: cleanPerks, forgedTools, equippedToolId, inventory: cleanInv, junk: cleanJunk,
        currentKind: parsed.currentKind === "enemy" ? "enemy" : "ore",
        currentOreId: oreExists ? parsed.currentOreId : "stone",
        currentEnemyId: enemyExists ? parsed.currentEnemyId : "zombie",
        currentHp, maxHp
      };
    }

    function renderMaterialIcon(mat, size = 22, extraClass = "") {
      const c = mat.color, s = mat.shade, l = mat.light;
      let inner = "";
      if (mat.shape === "brick") {
        inner = '<polygon points="10,24 32,12 54,24 32,36" fill="' + l + '"/><polygon points="10,24 32,36 32,52 10,40" fill="' + c + '"/><polygon points="32,36 54,24 54,40 32,52" fill="' + s + '"/>';
      } else if (mat.shape === "ingot") {
        inner = '<polygon points="14,44 22,22 42,22 50,44" fill="' + c + '"/><polygon points="22,22 42,22 39,29 25,29" fill="' + l + '"/><polygon points="14,44 20,38 44,38 50,44" fill="' + s + '"/>';
      } else if (mat.shape === "crystal") {
        inner = '<polygon points="32,8 50,24 44,54 20,54 14,24" fill="' + c + '"/><polygon points="32,8 50,24 32,32" fill="' + l + '"/><polygon points="32,32 50,24 44,54" fill="' + s + '"/>';
      } else if (mat.shape === "core") {
        inner = '<circle cx="32" cy="32" r="20" fill="' + s + '"/><polygon points="32,10 38,26 54,32 38,38 32,54 26,38 10,32 26,26" fill="' + c + '"/><circle cx="32" cy="32" r="7" fill="' + l + '"/>';
      } else {
        inner = '<polygon points="14,44 12,26 26,13 44,15 53,31 46,48 26,52" fill="' + c + '"/><polygon points="26,13 44,15 35,30 12,26" fill="' + l + '"/><polygon points="35,30 53,31 46,48 26,52" fill="' + s + '"/>';
      }
      return '<span class="mat-icon ' + extraClass + '" style="width:' + size + 'px;height:' + size + 'px"><svg viewBox="0 0 64 64" width="' + size + '" height="' + size + '" aria-hidden="true">' + inner + "</svg></span>";
    }

    function renderCracksSvg(stage) {
      if (stage <= 0) return "";
      const p1 = '<path d="M74 4 L62 42 L82 68 L54 106" fill="none" stroke="#090b10" stroke-width="3.5" stroke-linecap="round"/>';
      const p2 = '<path d="M62 42 L32 58 M82 68 L118 84 M54 106 L34 142" fill="none" stroke="#090b10" stroke-width="2.6" stroke-linecap="round"/>';
      const p3 = '<path d="M142 36 L104 62 L114 96 L88 144 M12 88 L46 98" fill="none" stroke="#090b10" stroke-width="2.2" stroke-linecap="round"/>';
      const cls = "crack-overlay stage-" + stage;
      return '<svg class="' + cls + '" viewBox="0 0 148 148" aria-hidden="true">' + p1 + (stage >= 2 ? p2 : "") + (stage >= 3 ? p3 : "") + "</svg>";
    }

    let state = loadState();
    let clickTurn = 0;
    let autoTimer = null;
    let speedStartMs = null;
    let speedInterval = null;

    function loadState() {
      try { const raw = localStorage.getItem(STORAGE_KEY); return raw ? sanitizeState(JSON.parse(raw)) : createDefaultState(); } catch (e) { return createDefaultState(); }
    }
    function saveState() { try { localStorage.setItem(STORAGE_KEY, JSON.stringify(state)); } catch (e) {} }
    function setStatus(msg) { const el = document.getElementById("statusMsg"); el.textContent = msg; clearTimeout(setStatus._t); setStatus._t = setTimeout(() => { el.textContent = ""; }, 3000); }
    function vibrate(ms) { if (navigator.vibrate) { try { navigator.vibrate(ms); } catch (e) {} } }
    function getEquippedTool(s = state) { return FORGE_TOOLS.find((t) => t.id === s.equippedToolId) || null; }
    function getPrestigeMultiplier(s = state) { return 1 + s.stellarShards * 0.15; }
    function getPendingShards(s = state) { return Math.max(0, Math.floor(Math.pow(s.totalEarnedCoins / PRESTIGE_THRESHOLD, 0.55)) - s.claimedShards); }
    function getPerkCost(perk) { return Math.max(1, Math.round(perk.baseCost * Math.pow(perk.growth, state.perkLevels[perk.id] || 0))); }
    function getClickDamage(s = state) {
      const base = 1 + (s.pickLevel - 1) * 2 + Math.floor(Math.pow(s.pickLevel - 1, 1.35)) + (s.seismicLevel || 0) * 20;
      return Math.max(1, Math.round((base + (getEquippedTool(s)?.clickBonus || 0)) * getPrestigeMultiplier(s) * (1 + (s.perkLevels.clickMastery || 0) * 0.25)));
    }
    function getCritChance(s = state) { return Math.min(0.8, 0.05 + s.critChanceLevel * 0.03 + (getEquippedTool(s)?.critBonus || 0)); }
    function getCritMult(s = state) { return 2.0 + s.critMultLevel * 0.35; }
    function getMinerHitDamage(s = state) {
      if (s.minerLevel === 0) return 0;
      const base = Math.round(2 * Math.pow(1.26, s.minerLevel - 1));
      return Math.max(1, Math.round(base * getPrestigeMultiplier(s) * (1 + (s.perkLevels.autoSwarm || 0) * 0.25)));
    }
    function getAttackIntervalMs(s = state) { return Math.max(220, Math.round(1000 * Math.pow(0.89, s.minerSpeedLevel))); }
    function getAttacksPerSecond(s = state) { return s.minerLevel === 0 ? 0 : 1000 / getAttackIntervalMs(s); }
    function getMinerDps(s = state) { return getMinerHitDamage(s) * getAttacksPerSecond(s); }
    function getValueMult(s = state) { return (1 + s.yieldLevel * 0.15 + (getEquippedTool(s)?.valueBonus || 0) + (s.bossSlayerLevel || 0) * 0.15) * getPrestigeMultiplier(s); }
    function getYieldBonus(s = state) { return 1 + Math.floor(s.yieldLevel / 4); }
    function getUpgradeCost(up) { return Math.round(up.baseCost * Math.pow(up.growth, up.id === "pickLevel" ? state[up.id] - 1 : state[up.id])); }
    function canCraftTool(tool) { return Object.entries(tool.ingredients).every(([matId, qty]) => (state.inventory[matId] || 0) >= qty); }

    function getAdjustedWeights() {
      const depthBoost = Math.min(2.5, state.minedCount / 180);
      const astroBonus = (state.perkLevels.astroLuck || 0) * 0.25;
      const jitter = 0.75 + Math.random() * 0.55;
      const weights = MATERIALS.map((m) => Math.max(0.005, m.weight * jitter * (1 + (state.luckLevel * 0.14 + depthBoost * 0.25 + astroBonus) * m.luckScale)));
      const total = weights.reduce((a, b) => a + b, 0);
      return weights.map((w) => ({ weight: w, pct: (w / total) * 100, total }));
    }

    function rollMaterial() {
      const adj = getAdjustedWeights();
      let r = Math.random() * adj[0].total;
      for (let i = 0; i < MATERIALS.length; i++) { r -= adj[i].weight; if (r <= 0) return MATERIALS[i]; }
      return MATERIALS[0];
    }

    function spawnNewTarget() {
      speedStartMs = null;
      const depthScale = 1 + Math.floor(state.minedCount / 20) * 0.12;
      const enemyChance = Math.max(0.06, Math.min(0.24, 0.14 - (state.bossSlayerLevel || 0) * 0.02));
      if (state.minedCount >= 2 && Math.random() < enemyChance) {
        const enemy = ENEMIES[Math.floor(Math.random() * ENEMIES.length)];
        state.currentKind = "enemy";
        state.currentEnemyId = enemy.id;
        state.maxHp = Math.max(14, Math.round(24 * depthScale * enemy.hpMult));
        state.currentHp = state.maxHp;
      } else {
        const mat = rollMaterial();
        state.currentKind = "ore";
        state.currentOreId = mat.id;
        state.maxHp = Math.max(12, Math.round(mat.baseHp * depthScale));
        state.currentHp = state.maxHp;
      }
    }

    function getCurrentOre() { return MATERIALS.find((m) => m.id === state.currentOreId) || MATERIALS[0]; }
    function getCurrentEnemy() { return ENEMIES.find((e) => e.id === state.currentEnemyId) || ENEMIES[0]; }

    function triggerMinerSwing(minerEl, color) {
      if (!minerEl || !minerEl.classList.contains("active")) return;
      minerEl.classList.remove("swing"); void minerEl.offsetWidth; minerEl.classList.add("swing");
      const stage = document.getElementById("mineStage"), stageRect = stage.getBoundingClientRect(), rect = minerEl.getBoundingClientRect();
      const originX = rect.left - stageRect.left + rect.width * 0.72, originY = rect.top - stageRect.top + rect.height * 0.42;
      for (let i = 0; i < 2; i++) {
        const spark = document.createElement("div"); spark.className = "spark";
        spark.style.left = originX + "px"; spark.style.top = originY + "px"; spark.style.background = color || "#f5b700";
        spark.style.setProperty("--dx", ((Math.random() - 0.5) * 40) + "px");
        spark.style.setProperty("--dy", (-10 - Math.random() * 26) + "px");
        stage.appendChild(spark); setTimeout(() => spark.remove(), 450);
      }
    }

    function spawnFloatingText(html, color, x, y) {
      const stage = document.getElementById("mineStage"), el = document.createElement("div");
      el.className = "floating-text"; el.innerHTML = html; el.style.color = color;
      el.style.left = x + "px"; el.style.top = y + "px";
      stage.appendChild(el); setTimeout(() => el.remove(), 780);
    }

    function addCoins(amount) { state.coins += amount; state.totalEarnedCoins += amount; }

    function awardSpeedBonus(elapsedSec, stageRect) {
      const mastery = 1 + (state.perkLevels.speedMastery || 0) * 0.25;
      const gemHunter = state.gemHunterLevel || 0;
      let bonusCoins = 0, bonusGems = 0, tier = "";
      if (elapsedSec <= 2.2) { tier = "⚡ éclair"; bonusCoins = Math.round(35 * mastery); bonusGems = 2 + gemHunter; }
      else if (elapsedSec <= 4.5) { tier = "🔥 rapide"; bonusCoins = Math.round(18 * mastery); bonusGems = 1 + Math.floor(gemHunter / 2); }
      else if (elapsedSec <= 7.5) { tier = "⏱️ chrono"; bonusCoins = Math.round(8 * mastery); bonusGems = gemHunter > 0 ? 1 : 0; }
      if (!tier) return;
      addCoins(bonusCoins);
      state.gems += bonusGems;
      if (state.bestSpeedSec === null || elapsedSec < state.bestSpeedSec) state.bestSpeedSec = Number(elapsedSec.toFixed(2));
      spawnFloatingText(tier + " +" + bonusCoins + "🪙" + (bonusGems ? " +" + bonusGems + "💎" : ""), "#22d3ee", stageRect.width / 2, stageRect.height * 0.16);
    }

    function applyDamage(amount, isCrit, clientX, clientY, source) {
      if (source === "click" && speedStartMs === null) speedStartMs = performance.now();
      state.currentHp -= amount;
      const stage = document.getElementById("mineStage"), rect = stage.getBoundingClientRect();
      const x = typeof clientX === "number" && clientX > 0 ? clientX - rect.left : rect.width * (0.35 + Math.random() * 0.3);
      const y = typeof clientY === "number" && clientY > 0 ? clientY - rect.top  : rect.height * 0.45;
      spawnFloatingText(isCrit ? "CRIT -" + amount + "!" : "-" + amount, isCrit ? "#ff5c77" : "#ffffff", x, y);

      if (state.currentHp <= 0) {
        const elapsedSec = speedStartMs !== null ? (performance.now() - speedStartMs) / 1000 : null;
        if (state.currentKind === "enemy") {
          const enemy = getCurrentEnemy();
          const coinGain = Math.max(1, Math.round(enemy.coins * getPrestigeMultiplier()));
          state.junk[enemy.junkId] = (state.junk[enemy.junkId] || 0) + 1;
          addCoins(coinGain);
          state.minedCount += 1;
          vibrate(30);
          spawnFloatingText(enemy.emoji + " vaincu ! +1 " + enemy.junkIcon + " +" + coinGain + "🪙", enemy.color, rect.width / 2, rect.height * 0.28);
        } else {
          const ore = getCurrentOre();
          const qty = (ore.id === "stone" ? 2 : 1) * getYieldBonus();
          const coinGain = Math.round(ore.value * getPrestigeMultiplier());
          state.inventory[ore.id] += qty;
          addCoins(coinGain);
          state.minedCount += 1;
          vibrate(25);
          spawnFloatingText("+" + qty + " " + renderMaterialIcon(ore, 20) + " +" + coinGain + "🪙", ore.color, rect.width / 2, rect.height * 0.28);
        }
        if (elapsedSec !== null) awardSpeedBonus(elapsedSec, rect);
        spawnNewTarget();
      }
      render(); saveState();
    }

    function restartAutoLoop() {
      if (autoTimer) clearInterval(autoTimer);
      autoTimer = setInterval(() => {
        const hitDmg = getMinerHitDamage();
        if (hitDmg > 0) {
          const color = state.currentKind === "enemy" ? getCurrentEnemy().color : getCurrentOre().color;
          const minerEl = state.minerSpeedLevel >= 3 ? document.getElementById("miner4") : document.getElementById("miner3");
          triggerMinerSwing(minerEl, color);
          applyDamage(hitDmg, false, null, null, "auto");
        }
      }, getAttackIntervalMs());
    }

    function render() {
      const isEnemy = state.currentKind === "enemy";
      const ore = getCurrentOre(), enemy = getCurrentEnemy(), adj = getAdjustedWeights();
      const clickDmg = getClickDamage(), pending = getPendingShards(), mult = getPrestigeMultiplier(), equippedTool = getEquippedTool();

      document.getElementById("depthBadge").textContent = "Profondeur " + (state.minedCount * 3) + "m";
      document.getElementById("coins").textContent = state.coins.toLocaleString("fr-FR");
      document.getElementById("gems").textContent = state.gems.toLocaleString("fr-FR");
      document.getElementById("dps").textContent = Math.round(getMinerDps()).toLocaleString("fr-FR");
      document.getElementById("atkSpeed").textContent = getAttacksPerSecond().toFixed(2) + "/s";
      document.getElementById("minedCount").textContent = state.minedCount.toLocaleString("fr-FR");
      document.getElementById("shardsStat").textContent = state.stellarShards + " (x" + mult.toFixed(2) + ")";
      document.getElementById("speedRecordChip").textContent = "🏆 Record : " + (state.bestSpeedSec !== null ? state.bestSpeedSec.toFixed(2) + "s" : "--");

      document.getElementById("prestigeCount").textContent = state.prestigeCount;
      document.getElementById("prestigeInfo").textContent = "Cumul : " + state.totalEarnedCoins.toLocaleString("fr-FR") + " 🪙 | Gain : +" + pending + " ✨ | Mult : x" + mult.toFixed(2);
      const pBtn = document.getElementById("prestigeBtn");
      pBtn.textContent = "Prestige (+" + pending + " ✨)"; pBtn.disabled = pending <= 0;

      const perkList = document.getElementById("perkShopList");
      perkList.innerHTML = PRESTIGE_PERKS.map((perk) => {
        const lvl = state.perkLevels[perk.id] || 0, maxed = lvl >= perk.maxLevel, cost = getPerkCost(perk), disabled = maxed || state.stellarShards < cost;
        return '<button class="perk-btn" data-perk="' + perk.id + '" type="button" ' + (disabled ? "disabled" : "") + "><div><strong>" + perk.name + " (Niv. " + lvl + "/" + perk.maxLevel + ")</strong><small>" + perk.getDesc(state) + "</small></div><span class='perk-cost'>" + (maxed ? "MAX" : cost + " ✨") + "</span></button>";
      }).join("");
      perkList.querySelectorAll(".perk-btn").forEach((btn) => btn.addEventListener("click", () => {
        const perk = PRESTIGE_PERKS.find((p) => p.id === btn.getAttribute("data-perk"));
        if (!perk) return;
        const lvl = state.perkLevels[perk.id] || 0, cost = getPerkCost(perk);
        if (lvl >= perk.maxLevel || state.stellarShards < cost) return;
        state.stellarShards -= cost; state.perkLevels[perk.id] = lvl + 1;
        setStatus(perk.name + " améliorée !"); render(); saveState();
      }));

      document.getElementById("miner1").classList.toggle("active", state.minerLevel > 0);
      document.getElementById("miner2").classList.toggle("active", state.minerLevel >= 3);
      document.getElementById("miner3").classList.toggle("active", state.minerSpeedLevel > 0);
      document.getElementById("miner4").classList.toggle("active", state.minerSpeedLevel >= 3);

      const rarityEl = document.getElementById("oreRarity");
      const oreBtn = document.getElementById("oreBtn");
      const hpRatio = Math.max(0, state.currentHp / state.maxHp);
      const crackStage = hpRatio <= 0.33 ? 3 : hpRatio <= 0.66 ? 2 : hpRatio < 0.99 ? 1 : 0;

      if (isEnemy) {
        rarityEl.textContent = "Ennemi · Loot faible"; rarityEl.style.color = enemy.color;
        document.getElementById("oreName").textContent = enemy.name;
        oreBtn.classList.add("enemy");
        oreBtn.innerHTML = '<span style="font-size:74px">' + enemy.emoji + "</span>" + renderCracksSvg(crackStage);
        oreBtn.style.background = "radial-gradient(circle at 30% 30%, rgba(248,113,113,0.35), #161118)";
        oreBtn.style.boxShadow = "0 0 38px rgba(248,113,113,0.45)";
      } else {
        rarityEl.textContent = ore.rarity; rarityEl.style.color = ore.color;
        document.getElementById("oreName").textContent = ore.name;
        oreBtn.classList.remove("enemy");
        oreBtn.innerHTML = renderMaterialIcon(ore, 104) + renderCracksSvg(crackStage);
        oreBtn.style.background = "radial-gradient(circle at 30% 30%, " + ore.color + "55, #111622)";
        oreBtn.style.boxShadow = "0 0 42px " + ore.color + "55";
      }

      document.getElementById("clickDmgBadge").textContent = "1 clic = " + clickDmg + " dégât" + (clickDmg > 1 ? "s" : "") + (equippedTool ? " · " + equippedTool.icon + " " + equippedTool.name : "");
      document.getElementById("hpFill").style.width = (hpRatio * 100) + "%";
      document.getElementById("hpText").textContent = Math.max(0, Math.ceil(state.currentHp)) + " / " + state.maxHp + " HP";

      const upList = document.getElementById("upgradesList");
      upList.innerHTML = UPGRADES.map((up) => {
        const locked = (up.unlockPrestige || 0) > state.prestigeCount;
        const lvl = state[up.id] || 0, maxed = up.maxLevel && lvl >= up.maxLevel, cost = getUpgradeCost(up);
        if (locked) {
          return '<button class="upgrade-btn locked" type="button" disabled><div><strong>🔒 ' + up.name + "</strong><small>Débloqué à la Renaissance " + up.unlockPrestige + "</small></div><span>PRESTIGE " + up.unlockPrestige + "</span></button>";
        }
        const disabled = maxed || state.coins < cost;
        return '<button class="upgrade-btn" data-up="' + up.id + '" type="button" ' + (disabled ? "disabled" : "") + "><div><strong>" + up.name + " (Niv. " + lvl + ")</strong><small>" + up.getDesc(state) + "</small></div><span>" + (maxed ? "MAX" : cost + " 🪙") + "</span></button>";
      }).join("");
      upList.querySelectorAll("[data-up]").forEach((btn) => btn.addEventListener("click", () => {
        const up = UPGRADES.find((u) => u.id === btn.getAttribute("data-up"));
        if (!up || (up.unlockPrestige || 0) > state.prestigeCount) return;
        const cost = getUpgradeCost(up);
        if ((up.maxLevel && state[up.id] >= up.maxLevel) || state.coins < cost) return;
        state.coins -= cost; state[up.id] = (state[up.id] || 0) + 1;
        if (up.id === "minerSpeedLevel") restartAutoLoop();
        render(); saveState();
      }));

      const forgeList = document.getElementById("forgeList");
      forgeList.innerHTML = FORGE_TOOLS.map((tool) => {
        const owned = state.forgedTools.includes(tool.id), equipped = state.equippedToolId === tool.id, craftable = canCraftTool(tool);
        const pills = Object.entries(tool.ingredients).map(([matId, qty]) => {
          const mat = MATERIALS.find((m) => m.id === matId), have = state.inventory[matId] || 0;
          return '<span class="req-pill ' + (have >= qty ? "ok" : "missing") + '">' + (mat ? renderMaterialIcon(mat, 14) : "") + " " + have + "/" + qty + "</span>";
        }).join("");
        const actionHtml = equipped ? '<button class="forge-btn equipped" type="button" disabled>Équipé</button>'
          : owned ? '<button class="forge-btn" data-equip="' + tool.id + '" type="button">Équiper</button>'
          : '<button class="forge-btn" data-craft="' + tool.id + '" type="button" ' + (craftable ? "" : "disabled") + ">Fusionner</button>";
        return '<div class="forge-card"><div class="forge-meta"><strong>' + tool.icon + " " + tool.name + "</strong><small>" + tool.effectText + '</small><div class="forge-recipe">' + pills + "</div></div>" + actionHtml + "</div>";
      }).join("");
      forgeList.querySelectorAll("[data-craft]").forEach((btn) => btn.addEventListener("click", () => {
        const tool = FORGE_TOOLS.find((t) => t.id === btn.getAttribute("data-craft"));
        if (!tool || state.forgedTools.includes(tool.id) || !canCraftTool(tool)) return;
        for (const [matId, qty] of Object.entries(tool.ingredients)) state.inventory[matId] -= qty;
        state.forgedTools.push(tool.id); state.equippedToolId = tool.id;
        setStatus(tool.name + " forgée et équipée !"); render(); saveState();
      }));
      forgeList.querySelectorAll("[data-equip]").forEach((btn) => btn.addEventListener("click", () => {
        const id = btn.getAttribute("data-equip"); if (!state.forgedTools.includes(id)) return;
        state.equippedToolId = id; render(); saveState();
      }));

      const junkHtml = ENEMIES.map((e) =>
        '<div class="inv-item junk"><span class="inv-label">' + e.emoji + " " + e.junkName + '</span><strong>' + (state.junk[e.junkId] || 0) + "</strong></div>"
      ).join("");
      const matHtml = MATERIALS.map((m) =>
        '<div class="inv-item"><span class="inv-label">' + renderMaterialIcon(m, 20) + " " + m.name + '</span><strong>' + state.inventory[m.id] + "</strong></div>"
      ).join("");
      document.getElementById("inventory").innerHTML = junkHtml + matHtml;

      document.getElementById("chanceTable").innerHTML = MATERIALS.map((m, i) =>
        '<span class="chance-pill" style="border-color:' + m.color + '66">' + renderMaterialIcon(m, 14) + " " + adj[i].pct.toFixed(2) + "%</span>"
      ).join("");
    }

    speedInterval = setInterval(() => {
      const chip = document.getElementById("speedTimerChip");
      if (speedStartMs === null) { chip.textContent = "⏱️ Chrono : prêt"; return; }
      const s = (performance.now() - speedStartMs) / 1000;
      chip.textContent = "⏱️ Chrono : " + s.toFixed(1) + "s";
    }, 100);

    document.getElementById("oreBtn").addEventListener("pointerdown", (e) => {
      const btn = e.currentTarget, color = state.currentKind === "enemy" ? getCurrentEnemy().color : getCurrentOre().color;
      btn.classList.add("hit"); setTimeout(() => btn.classList.remove("hit"), 80);
      const activeMiner = clickTurn % 2 === 0 ? document.getElementById("miner1") : document.getElementById("miner2");
      clickTurn += 1; triggerMinerSwing(activeMiner, color);
      const isCrit = Math.random() < getCritChance();
      const dmg = isCrit ? Math.round(getClickDamage() * getCritMult()) : getClickDamage();
      vibrate(isCrit ? 15 : 6); applyDamage(dmg, isCrit, e.clientX, e.clientY, "click");
    });

    document.getElementById("prestigeBtn").addEventListener("click", () => {
      const gain = getPendingShards(); if (gain <= 0) return;
      state = createDefaultState({
        gems: state.gems, bestSpeedSec: state.bestSpeedSec,
        stellarShards: state.stellarShards + gain, claimedShards: state.claimedShards + gain,
        prestigeCount: state.prestigeCount + 1, perkLevels: { ...state.perkLevels },
        forgedTools: [...state.forgedTools], equippedToolId: state.equippedToolId
      });
      restartAutoLoop(); setStatus("Renaissance " + state.prestigeCount + " ! +" + gain + " ✨ & nouvelles améliorations."); render(); saveState();
    });

    document.getElementById("sellAllBtn").addEventListener("click", () => {
      let gained = 0; const mult = getValueMult();
      for (const m of MATERIALS) { const qty = state.inventory[m.id]; if (qty > 0) { gained += Math.round(qty * m.value * mult); state.inventory[m.id] = 0; } }
      for (const e of ENEMIES) { const qty = state.junk[e.junkId] || 0; if (qty > 0) { gained += qty * e.junkValue; state.junk[e.junkId] = 0; } }
      addCoins(gained); setStatus(gained > 0 ? "Vendu pour +" + gained + " pièces !" : "Rien à vendre."); render(); saveState();
    });

    const saveIoPanel = document.getElementById("saveIoPanel"), saveJsonArea = document.getElementById("saveJsonArea");
    function buildExportPayload() { return JSON.stringify({ game: "mine_clicker_mega", version: 5, exportedAt: new Date().toISOString(), state }, null, 2); }
    document.getElementById("exportJsonBtn").addEventListener("click", async () => {
      const payload = buildExportPayload(); saveJsonArea.value = payload; saveIoPanel.classList.add("open");
      if (navigator.clipboard && navigator.clipboard.writeText) { try { await navigator.clipboard.writeText(payload); setStatus("JSON exporté et copié."); return; } catch (e) {} }
      setStatus("JSON affiché.");
    });
    document.getElementById("downloadJsonBtn").addEventListener("click", () => {
      const payload = saveJsonArea.value.trim() || buildExportPayload(); saveJsonArea.value = payload;
      const blob = new Blob([payload], { type: "application/json;charset=utf-8" }), url = URL.createObjectURL(blob), link = document.createElement("a");
      link.href = url; link.download = "deep-mine-clicker-save-" + new Date().toISOString().slice(0, 10) + ".json";
      document.body.appendChild(link); link.click(); link.remove(); setTimeout(() => URL.revokeObjectURL(url), 1000);
      setStatus("Téléchargement .json lancé.");
    });
    document.getElementById("importJsonBtn").addEventListener("click", () => { saveJsonArea.value = ""; saveIoPanel.classList.add("open"); saveJsonArea.focus(); });
    document.getElementById("copyJsonBtn").addEventListener("click", async () => {
      if (!saveJsonArea.value.trim()) return;
      if (navigator.clipboard && navigator.clipboard.writeText) { try { await navigator.clipboard.writeText(saveJsonArea.value); setStatus("JSON copié."); return; } catch (e) {} }
      saveJsonArea.select(); try { document.execCommand("copy"); setStatus("JSON copié."); } catch (e) {}
    });
    document.getElementById("applyJsonBtn").addEventListener("click", () => {
      const raw = saveJsonArea.value.trim(); if (!raw) return;
      try {
        const parsed = JSON.parse(raw), rawState = parsed && parsed.state && typeof parsed.state === "object" ? parsed.state : parsed;
        if (!rawState || typeof rawState !== "object") return setStatus("JSON invalide.");
        state = sanitizeState(rawState); restartAutoLoop(); saveState(); render(); saveIoPanel.classList.remove("open"); setStatus("Sauvegarde importée.");
      } catch (e) { setStatus("Erreur JSON."); }
    });
    document.getElementById("closeJsonBtn").addEventListener("click", () => saveIoPanel.classList.remove("open"));
    document.getElementById("resetBtn").addEventListener("click", () => { try { localStorage.removeItem(STORAGE_KEY); } catch (e) {} state = createDefaultState(); restartAutoLoop(); setStatus("Reset total."); render(); });

    restartAutoLoop(); render();
  </script>
</body>
</html>
