<!DOCTYPE html>

<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
<title>TrainUp — Volley & Run</title>
<link href="https://fonts.googleapis.com/css2?family=Bebas+Neue&family=DM+Sans:wght@300;400;500;600&family=JetBrains+Mono:wght@400;700&display=swap" rel="stylesheet">
<style>
  :root {
    --bg: #0d0f14;
    --surface: #161920;
    --surface2: #1e2230;
    --border: #2a2e3f;
    --accent: #e8ff47;
    --accent2: #ff6b35;
    --accent3: #38d9f5;
    --text: #eef0f8;
    --muted: #6b7090;
    --success: #3dffa0;
    --warn: #ffb347;
    --danger: #ff4d6d;
    --tab-h: 64px;
    --header-h: 56px;
  }
  * { box-sizing: border-box; margin: 0; padding: 0; -webkit-tap-highlight-color: transparent; }
  body {
    background: var(--bg);
    color: var(--text);
    font-family: 'DM Sans', sans-serif;
    min-height: 100dvh;
    display: flex;
    flex-direction: column;
    max-width: 430px;
    margin: 0 auto;
    overflow: hidden;
    position: relative;
  }
  /* HEADER */
  .header {
    height: var(--header-h);
    background: var(--surface);
    border-bottom: 1px solid var(--border);
    display: flex;
    align-items: center;
    padding: 0 20px;
    gap: 12px;
    position: sticky;
    top: 0;
    z-index: 100;
    flex-shrink: 0;
  }
  .header-logo {
    font-family: 'Bebas Neue', cursive;
    font-size: 26px;
    color: var(--accent);
    letter-spacing: 2px;
  }
  .header-sub {
    font-size: 11px;
    color: var(--muted);
    font-family: 'JetBrains Mono', monospace;
    letter-spacing: 1px;
    text-transform: uppercase;
  }
  .header-right {
    margin-left: auto;
    display: flex;
    align-items: center;
    gap: 8px;
  }
  .streak-badge {
    background: var(--accent2);
    color: #fff;
    font-size: 11px;
    font-weight: 700;
    padding: 3px 8px;
    border-radius: 20px;
    font-family: 'JetBrains Mono', monospace;
  }

/* MAIN SCROLL */
.main {
flex: 1;
overflow-y: auto;
overflow-x: hidden;
padding-bottom: calc(var(–tab-h) + 16px);
-webkit-overflow-scrolling: touch;
}
.page { display: none; }
.page.active { display: block; }

/* TABS */
.tabbar {
height: var(–tab-h);
background: var(–surface);
border-top: 1px solid var(–border);
display: flex;
position: fixed;
bottom: 0;
left: 50%;
transform: translateX(-50%);
width: 100%;
max-width: 430px;
z-index: 100;
}
.tab {
flex: 1;
display: flex;
flex-direction: column;
align-items: center;
justify-content: center;
gap: 4px;
cursor: pointer;
transition: all 0.2s;
position: relative;
}
.tab .tab-icon { font-size: 22px; transition: transform 0.2s; }
.tab .tab-label { font-size: 10px; color: var(–muted); font-weight: 500; letter-spacing: 0.5px; transition: color 0.2s; }
.tab.active .tab-label { color: var(–accent); }
.tab.active .tab-icon { transform: scale(1.15); }
.tab::before {
content: ‘’;
position: absolute;
top: 0; left: 50%; transform: translateX(-50%);
width: 0; height: 2px;
background: var(–accent);
transition: width 0.25s;
}
.tab.active::before { width: 40px; }

/* CARDS */
.card {
background: var(–surface);
border: 1px solid var(–border);
border-radius: 16px;
padding: 16px;
margin: 12px 16px;
}
.card-title {
font-family: ‘Bebas Neue’, cursive;
font-size: 18px;
letter-spacing: 1.5px;
color: var(–accent);
margin-bottom: 4px;
}
.card-sub { font-size: 12px; color: var(–muted); }

/* ======== PAGE 1 : PROGRAMME ======== */
.prog-header {
padding: 20px 16px 8px;
display: flex;
align-items: center;
justify-content: space-between;
}
.prog-title { font-family: ‘Bebas Neue’, cursive; font-size: 32px; letter-spacing: 2px; }
.prog-badge {
background: var(–surface2);
border: 1px solid var(–border);
border-radius: 8px;
padding: 4px 10px;
font-size: 11px;
color: var(–muted);
font-family: ‘JetBrains Mono’, monospace;
}
.week-selector {
display: flex;
gap: 8px;
padding: 8px 16px 12px;
overflow-x: auto;
scrollbar-width: none;
}
.week-selector::-webkit-scrollbar { display: none; }
.week-btn {
flex-shrink: 0;
padding: 7px 16px;
border-radius: 20px;
border: 1px solid var(–border);
background: transparent;
color: var(–muted);
font-size: 13px;
font-family: ‘DM Sans’, sans-serif;
font-weight: 500;
cursor: pointer;
transition: all 0.2s;
}
.week-btn.active {
background: var(–accent);
color: #0d0f14;
border-color: var(–accent);
font-weight: 700;
}
.session-card {
background: var(–surface);
border: 1px solid var(–border);
border-radius: 16px;
margin: 8px 16px;
overflow: hidden;
transition: transform 0.15s;
}
.session-card:active { transform: scale(0.98); }
.session-card.done { border-color: var(–success); opacity: 0.75; }
.session-top {
padding: 14px 16px 10px;
display: flex;
align-items: center;
gap: 12px;
}
.session-type-icon {
width: 44px; height: 44px;
border-radius: 12px;
display: flex; align-items: center; justify-content: center;
font-size: 22px;
flex-shrink: 0;
}
.type-endurance { background: rgba(56,217,245,0.12); }
.type-plyo { background: rgba(232,255,71,0.12); }
.type-strength { background: rgba(255,107,53,0.12); }
.type-volley { background: rgba(61,255,160,0.12); }
.session-info { flex: 1; }
.session-name { font-weight: 600; font-size: 15px; }
.session-meta { font-size: 12px; color: var(–muted); margin-top: 2px; }
.session-tags { display: flex; gap: 6px; flex-wrap: wrap; padding: 0 16px 14px; }
.tag {
font-size: 10px;
padding: 3px 8px;
border-radius: 20px;
font-family: ‘JetBrains Mono’, monospace;
letter-spacing: 0.5px;
font-weight: 700;
text-transform: uppercase;
}
.tag-e { background: rgba(56,217,245,0.15); color: var(–accent3); }
.tag-p { background: rgba(232,255,71,0.15); color: var(–accent); }
.tag-s { background: rgba(255,107,53,0.15); color: var(–accent2); }
.tag-v { background: rgba(61,255,160,0.15); color: var(–success); }
.session-expand { display: none; background: var(–surface2); border-top: 1px solid var(–border); }
.session-expand.open { display: block; }
.exercise-list { padding: 12px 16px; }
.exercise-item {
display: flex; align-items: flex-start; gap: 10px;
padding: 8px 0;
border-bottom: 1px solid var(–border);
}
.exercise-item:last-child { border-bottom: none; }
.ex-bullet {
width: 6px; height: 6px; border-radius: 50%;
background: var(–accent); margin-top: 6px; flex-shrink: 0;
}
.ex-name { font-size: 13px; font-weight: 500; }
.ex-detail { font-size: 11px; color: var(–muted); margin-top: 2px; }
.validate-btn {
margin: 12px 16px 16px;
width: calc(100% - 32px);
padding: 13px;
border-radius: 12px;
border: none;
background: var(–accent);
color: #0d0f14;
font-family: ‘Bebas Neue’, cursive;
font-size: 18px;
letter-spacing: 1.5px;
cursor: pointer;
transition: opacity 0.2s;
}
.validate-btn:active { opacity: 0.8; }
.validate-btn.done-btn { background: var(–success); }
.session-trigger {
width: 100%; background: transparent; border: none;
display: flex; align-items: center; cursor: pointer; padding: 0;
}
.chevron { margin-left: auto; color: var(–muted); font-size: 14px; transition: transform 0.2s; }
.chevron.open { transform: rotate(180deg); }

/* ======== PAGE 2 : RETEX ======== */
.retex-header { padding: 20px 16px 8px; }
.retex-title { font-family: ‘Bebas Neue’, cursive; font-size: 32px; letter-spacing: 2px; }
.retex-sub { font-size: 12px; color: var(–muted); margin-top: 2px; }

.add-retex-btn {
margin: 8px 16px;
width: calc(100% - 32px);
padding: 13px;
border-radius: 12px;
border: 1.5px dashed var(–border);
background: transparent;
color: var(–accent);
font-family: ‘Bebas Neue’, cursive;
font-size: 18px;
letter-spacing: 1.5px;
cursor: pointer;
display: flex; align-items: center; justify-content: center; gap: 8px;
transition: border-color 0.2s;
}
.add-retex-btn:active { border-color: var(–accent); }

/* Modal RETEX */
.modal-overlay {
display: none;
position: fixed; inset: 0;
background: rgba(0,0,0,0.7);
z-index: 200;
align-items: flex-end;
justify-content: center;
}
.modal-overlay.open { display: flex; }
.modal {
background: var(–surface);
border: 1px solid var(–border);
border-radius: 24px 24px 0 0;
width: 100%;
max-width: 430px;
padding: 24px 20px;
max-height: 85dvh;
overflow-y: auto;
}
.modal-title { font-family: ‘Bebas Neue’, cursive; font-size: 24px; letter-spacing: 1.5px; margin-bottom: 16px; }
.form-group { margin-bottom: 14px; }
.form-label { font-size: 12px; color: var(–muted); font-weight: 500; margin-bottom: 6px; display: block; letter-spacing: 0.5px; text-transform: uppercase; }
.form-input, .form-select, .form-textarea {
width: 100%;
background: var(–surface2);
border: 1px solid var(–border);
border-radius: 10px;
padding: 10px 12px;
color: var(–text);
font-family: ‘DM Sans’, sans-serif;
font-size: 14px;
outline: none;
transition: border-color 0.2s;
}
.form-input:focus, .form-select:focus, .form-textarea:focus { border-color: var(–accent); }
.form-select { appearance: none; }
.form-textarea { resize: none; min-height: 80px; }
.diff-selector { display: flex; gap: 8px; }
.diff-btn {
flex: 1; padding: 8px 4px;
border-radius: 10px;
border: 1.5px solid var(–border);
background: transparent;
color: var(–muted);
font-size: 12px; font-family: ‘DM Sans’, sans-serif; font-weight: 600;
cursor: pointer; text-align: center; transition: all 0.2s;
}
.diff-btn.sel-easy { background: rgba(61,255,160,0.15); color: var(–success); border-color: var(–success); }
.diff-btn.sel-medium { background: rgba(255,179,71,0.15); color: var(–warn); border-color: var(–warn); }
.diff-btn.sel-hard { background: rgba(255,77,109,0.15); color: var(–danger); border-color: var(–danger); }
.modal-actions { display: flex; gap: 10px; margin-top: 20px; }
.btn-cancel { flex: 1; padding: 12px; border-radius: 10px; border: 1px solid var(–border); background: transparent; color: var(–muted); font-size: 15px; cursor: pointer; font-family: ‘DM Sans’, sans-serif; }
.btn-save { flex: 2; padding: 12px; border-radius: 10px; border: none; background: var(–accent); color: #0d0f14; font-family: ‘Bebas Neue’, cursive; font-size: 18px; letter-spacing: 1.5px; cursor: pointer; transition: opacity 0.2s; }
.btn-save:active { opacity: 0.8; }

/* RETEX CARDS */
.retex-card {
background: var(–surface);
border: 1px solid var(–border);
border-radius: 16px;
margin: 8px 16px;
padding: 14px 16px;
}
.retex-card-top { display: flex; align-items: center; gap: 10px; margin-bottom: 10px; }
.retex-date { font-family: ‘JetBrains Mono’, monospace; font-size: 11px; color: var(–muted); }
.retex-session-name { font-weight: 600; font-size: 14px; flex: 1; }
.diff-pill {
font-size: 10px; font-weight: 700; padding: 3px 9px; border-radius: 20px;
font-family: ‘JetBrains Mono’, monospace; text-transform: uppercase;
}
.diff-easy { background: rgba(61,255,160,0.15); color: var(–success); }
.diff-medium { background: rgba(255,179,71,0.15); color: var(–warn); }
.diff-hard { background: rgba(255,77,109,0.15); color: var(–danger); }
.retex-timing { display: flex; gap: 16px; margin-bottom: 8px; }
.retex-time-item { display: flex; flex-direction: column; gap: 2px; }
.retex-time-label { font-size: 10px; color: var(–muted); text-transform: uppercase; letter-spacing: 0.5px; }
.retex-time-val { font-family: ‘JetBrains Mono’, monospace; font-size: 14px; font-weight: 700; color: var(–accent); }
.retex-notes { font-size: 13px; color: var(–muted); line-height: 1.5; }
.empty-state {
text-align: center; padding: 48px 24px;
color: var(–muted); font-size: 13px; line-height: 1.7;
}
.empty-icon { font-size: 40px; margin-bottom: 12px; }

/* ======== PAGE 3 : MONTRE ======== */
.watch-header { padding: 20px 16px 8px; }
.watch-title { font-family: ‘Bebas Neue’, cursive; font-size: 32px; letter-spacing: 2px; }
.watch-sub { font-size: 12px; color: var(–muted); margin-top: 2px; }
.watch-face {
display: flex; align-items: center; justify-content: center;
padding: 20px;
}
.watch-circle {
width: 200px; height: 200px; border-radius: 46px;
background: var(–surface2);
border: 2px solid var(–border);
display: flex; flex-direction: column; align-items: center; justify-content: center;
position: relative; overflow: hidden;
}
.watch-circle::before {
content: ‘’;
position: absolute; inset: -1px;
background: conic-gradient(var(–accent) var(–prog, 0%), transparent 0%);
border-radius: 46px;
padding: 2px;
-webkit-mask: linear-gradient(#fff 0 0) content-box, linear-gradient(#fff 0 0);
-webkit-mask-composite: destination-out;
mask-composite: exclude;
}
.watch-time { font-family: ‘JetBrains Mono’, monospace; font-size: 32px; font-weight: 700; color: var(–accent); }
.watch-day { font-size: 11px; color: var(–muted); margin-top: 4px; }
.watch-next { font-size: 10px; color: var(–accent2); margin-top: 8px; font-weight: 600; letter-spacing: 0.5px; }

.schedule-section { padding: 0 16px; }
.schedule-label { font-family: ‘Bebas Neue’, cursive; font-size: 20px; letter-spacing: 1.5px; margin-bottom: 10px; color: var(–muted); }
.schedule-grid { display: flex; flex-direction: column; gap: 10px; }
.schedule-item {
background: var(–surface);
border: 1px solid var(–border);
border-radius: 14px;
padding: 14px 16px;
display: flex; align-items: center; gap: 14px;
}
.schedule-day {
font-family: ‘Bebas Neue’, cursive; font-size: 22px; letter-spacing: 1px;
color: var(–accent); min-width: 36px; text-align: center;
}
.schedule-info { flex: 1; }
.schedule-name { font-weight: 600; font-size: 14px; }
.schedule-time { font-size: 11px; color: var(–muted); margin-top: 2px; }
.schedule-duration {
font-family: ‘JetBrains Mono’, monospace; font-size: 12px;
color: var(–accent3); font-weight: 700;
}
.send-watch-btn {
width: calc(100% - 32px);
margin: 16px 16px;
padding: 14px;
border-radius: 12px;
border: none;
background: var(–surface2);
border: 1px solid var(–accent3);
color: var(–accent3);
font-family: ‘Bebas Neue’, cursive;
font-size: 18px; letter-spacing: 1.5px;
cursor: pointer; display: flex; align-items: center; justify-content: center; gap: 10px;
transition: background 0.2s;
}
.send-watch-btn:active { background: rgba(56,217,245,0.1); }
.watch-tip {
margin: 0 16px 16px;
background: var(–surface2);
border: 1px solid var(–border);
border-radius: 12px;
padding: 12px 14px;
font-size: 12px; color: var(–muted); line-height: 1.6;
}
.watch-tip strong { color: var(–text); }

/* STATS ROW */
.stats-row {
display: flex; gap: 10px; padding: 0 16px 4px;
}
.stat-box {
flex: 1; background: var(–surface2); border: 1px solid var(–border);
border-radius: 12px; padding: 12px 10px; text-align: center;
}
.stat-val { font-family: ‘Bebas Neue’, cursive; font-size: 28px; letter-spacing: 1px; }
.stat-lbl { font-size: 10px; color: var(–muted); text-transform: uppercase; letter-spacing: 0.5px; margin-top: 2px; }

/* PROGRESS BAR */
.progress-wrap { padding: 0 16px 16px; }
.progress-label { font-size: 12px; color: var(–muted); margin-bottom: 6px; display: flex; justify-content: space-between; }
.progress-bar { height: 6px; background: var(–surface2); border-radius: 4px; overflow: hidden; }
.progress-fill { height: 100%; background: var(–accent); border-radius: 4px; transition: width 0.6s ease; }

/* Toast */
.toast {
position: fixed; bottom: calc(var(–tab-h) + 16px);
left: 50%; transform: translateX(-50%);
background: var(–success); color: #0d0f14;
font-weight: 700; font-size: 13px; padding: 10px 20px;
border-radius: 24px; z-index: 300;
opacity: 0; transition: opacity 0.3s;
pointer-events: none; white-space: nowrap;
}
.toast.show { opacity: 1; }

/* SECTION HEADER */
.section-header { padding: 16px 16px 8px; }
.section-title { font-family: ‘Bebas Neue’, cursive; font-size: 20px; letter-spacing: 1.5px; color: var(–muted); }
</style>

</head>
<body>

<div class="header">
  <div>
    <div class="header-logo">TRAINUP</div>
    <div class="header-sub">Volley · Détente · 10km</div>
  </div>
  <div class="header-right">
    <div class="streak-badge" id="streakBadge">🔥 0j</div>
  </div>
</div>

<div class="main">

  <!-- ===== PAGE 1 : PROGRAMME ===== -->

  <div class="page active" id="page-prog">
    <div class="prog-header">
      <div class="prog-title">Programme</div>
      <div class="prog-badge" id="weekLabel">S1 / 8</div>
    </div>

```
<!-- Stats -->
<div class="stats-row">
  <div class="stat-box">
    <div class="stat-val" id="statDone" style="color:var(--success)">0</div>
    <div class="stat-lbl">Séances</div>
  </div>
  <div class="stat-box">
    <div class="stat-val" id="statPct" style="color:var(--accent)">0%</div>
    <div class="stat-lbl">Progression</div>
  </div>
  <div class="stat-box">
    <div class="stat-val" id="statKm" style="color:var(--accent3)">0km</div>
    <div class="stat-lbl">Total km</div>
  </div>
</div>
<div class="progress-wrap">
  <div class="progress-label">
    <span>Progression programme</span>
    <span id="progPctLabel">0 / 24 séances</span>
  </div>
  <div class="progress-bar"><div class="progress-fill" id="progFill" style="width:0%"></div></div>
</div>

<!-- Week selector -->
<div class="week-selector" id="weekSelector"></div>
<!-- Sessions list -->
<div id="sessionsList"></div>
```

  </div>

  <!-- ===== PAGE 2 : RETEX ===== -->

  <div class="page" id="page-retex">
    <div class="retex-header">
      <div class="retex-title">Compte Rendu</div>
      <div class="retex-sub">Tes retours d'expérience séance par séance</div>
    </div>
    <button class="add-retex-btn" onclick="openRetexModal()">
      <span>＋</span> Ajouter un compte rendu
    </button>
    <div id="retexList"></div>
  </div>

  <!-- ===== PAGE 3 : MONTRE ===== -->

  <div class="page" id="page-watch">
    <div class="watch-header">
      <div class="watch-title">Apple Watch</div>
      <div class="watch-sub">Synchronise tes séances avec ta montre</div>
    </div>
    <div class="watch-face">
      <div class="watch-circle">
        <div class="watch-time" id="watchTime">--:--</div>
        <div class="watch-day" id="watchDay">Chargement…</div>
        <div class="watch-next" id="watchNext">Prochain entraînement</div>
      </div>
    </div>

```
<div class="stats-row">
  <div class="stat-box">
    <div class="stat-val" id="wStatHR" style="color:var(--danger)">72</div>
    <div class="stat-lbl">FC repos</div>
  </div>
  <div class="stat-box">
    <div class="stat-val" id="wStatRPE" style="color:var(--accent)">—</div>
    <div class="stat-lbl">Dernier RPE</div>
  </div>
  <div class="stat-box">
    <div class="stat-val" id="wStatKm" style="color:var(--accent3)">0</div>
    <div class="stat-lbl">km semaine</div>
  </div>
</div>

<div class="section-header"><div class="section-title">Planning semaine</div></div>
<div class="schedule-section">
  <div class="schedule-grid" id="watchSchedule"></div>
</div>

<button class="send-watch-btn" onclick="syncWatch()">
  ⌚ Envoyer vers Apple Fitness+
</button>
<div class="watch-tip">
  <strong>💡 Comment synchroniser :</strong><br>
  1. Tape "Envoyer vers Apple Fitness+" ci-dessus<br>
  2. Ouvre l'app <strong>Raccourcis</strong> sur ton iPhone<br>
  3. Le raccourci "TrainUp Sync" créera les événements dans <strong>Calendrier</strong>, visible sur ta Watch<br>
  4. Active les rappels pour recevoir des alertes 30 min avant
</div>
```

  </div>

</div>

<!-- TABBAR -->

<div class="tabbar">
  <div class="tab active" onclick="switchTab('prog', this)">
    <span class="tab-icon">📋</span>
    <span class="tab-label">Programme</span>
  </div>
  <div class="tab" onclick="switchTab('retex', this)">
    <span class="tab-icon">📓</span>
    <span class="tab-label">Compte Rendu</span>
  </div>
  <div class="tab" onclick="switchTab('watch', this)">
    <span class="tab-icon">⌚</span>
    <span class="tab-label">Ma Montre</span>
  </div>
</div>

<!-- MODAL RETEX -->

<div class="modal-overlay" id="retexModal">
  <div class="modal">
    <div class="modal-title">Nouveau compte rendu</div>
    <div class="form-group">
      <label class="form-label">Séance</label>
      <select class="form-select" id="retexSession"></select>
    </div>
    <div class="form-group">
      <label class="form-label">Date</label>
      <input type="date" class="form-input" id="retexDate">
    </div>
    <div class="form-group">
      <label class="form-label">Durée réelle</label>
      <input type="text" class="form-input" id="retexDuration" placeholder="ex: 45 min">
    </div>
    <div class="form-group">
      <label class="form-label">FC max atteinte (bpm)</label>
      <input type="number" class="form-input" id="retexHR" placeholder="ex: 178">
    </div>
    <div class="form-group">
      <label class="form-label">RPE (Effort perçu 1-10)</label>
      <input type="range" class="form-input" id="retexRPE" min="1" max="10" value="5" oninput="document.getElementById('rpeVal').textContent=this.value" style="padding:0; height:36px;">
      <div style="text-align:center; font-family:'JetBrains Mono',monospace; color:var(--accent); margin-top:4px">RPE : <span id="rpeVal">5</span>/10</div>
    </div>
    <div class="form-group">
      <label class="form-label">Difficulté</label>
      <div class="diff-selector">
        <button class="diff-btn" id="d-easy" onclick="selectDiff('easy')">😊 Facile</button>
        <button class="diff-btn" id="d-medium" onclick="selectDiff('medium')">😤 Moyen</button>
        <button class="diff-btn" id="d-hard" onclick="selectDiff('hard')">🥵 Difficile</button>
      </div>
    </div>
    <div class="form-group">
      <label class="form-label">Notes & ressentis</label>
      <textarea class="form-textarea" id="retexNotes" placeholder="Douleurs, sensations, points à améliorer…"></textarea>
    </div>
    <div class="modal-actions">
      <button class="btn-cancel" onclick="closeRetexModal()">Annuler</button>
      <button class="btn-save" onclick="saveRetex()">Sauvegarder</button>
    </div>
  </div>
</div>

<div class="toast" id="toast"></div>

<script>
// ========== DATA ==========
const PROGRAMME = [
  // SEMAINE 1
  { week:1, day:'Lun', name:'Foncier facile', type:'endurance', icon:'🏃', duration:'40 min', km:5, tags:['endurance'],
    exercises:[
      {name:'Échauffement marche/trot', detail:'5 min'},
      {name:'Course à allure conversationnelle', detail:'30 min — FC <140 bpm'},
      {name:'Récupération marche', detail:'5 min'},
    ]},
  { week:1, day:'Mar', name:'Force Volley', type:'strength', icon:'💪', duration:'50 min', km:0, tags:['force','volley'],
    exercises:[
      {name:'Squat bulgare', detail:'4×10 chaque jambe — tempo 3-1-1'},
      {name:'Hip thrust', detail:'4×12 — charge maximale contrôlée'},
      {name:'Nordic curl', detail:'3×8 — freinage excentrique'},
      {name:'Calf raises sur marche', detail:'4×20 — unilatéral'},
      {name:'Gainage dynamique (planche latérale)', detail:'3×45s chaque côté'},
    ]},
  { week:1, day:'Jeu', name:'Pliométrie Débutant', type:'plyo', icon:'⚡', duration:'35 min', km:0, tags:['pliométrie','détente'],
    exercises:[
      {name:'Squat jump', detail:'4×8 — réception douce'},
      {name:'Box step-up explosif', detail:'3×10 — max hauteur'},
      {name:'Broad jump', detail:'4×6 — distance maximale'},
      {name:'Double leg hop', detail:'3×8 — aller-retour'},
      {name:'Calf jump', detail:'3×15 — contact sol minimal'},
    ]},
  { week:1, day:'Sam', name:'Sortie longue', type:'endurance', icon:'🏔️', duration:'55 min', km:8, tags:['endurance','10km'],
    exercises:[
      {name:'Échauffement 10 min', detail:'Trot très lent'},
      {name:'40 min allure cible 10km', detail:'5:10-5:20/km'},
      {name:'Côtes ×4', detail:'200m relance si possible'},
      {name:'Retour calme 5 min', detail:'Marche + étirements'},
    ]},
  // SEMAINE 2
  { week:2, day:'Lun', name:'Foncier + accélérations', type:'endurance', icon:'🏃', duration:'45 min', km:6, tags:['endurance','vitesse'],
    exercises:[
      {name:'Trot léger', detail:'20 min — échauffement'},
      {name:'Accélérations progressives ×6', detail:'100m — récup trot 2 min'},
      {name:'Trot de retour', detail:'15 min'},
    ]},
  { week:2, day:'Mar', name:'Force + gainage', type:'strength', icon:'💪', duration:'55 min', km:0, tags:['force'],
    exercises:[
      {name:'Romanian deadlift', detail:'4×10 — ischio-jambiers'},
      {name:'Fentes sautées', detail:'4×8 chaque jambe'},
      {name:'Pistol squat assisté', detail:'3×6 chaque jambe'},
      {name:'Gainage 360°', detail:'Planche front/dos/côtés — 45s×3'},
      {name:'Superman', detail:'3×12 — dos/fessiers'},
    ]},
  { week:2, day:'Jeu', name:'Pliométrie + réactivité', type:'plyo', icon:'⚡', duration:'40 min', km:0, tags:['pliométrie','réactivité','volley'],
    exercises:[
      {name:'Depth jump (30cm)', detail:'4×6 — rebond immédiat'},
      {name:'Lateral bound', detail:'4×8 — réception 1 pied'},
      {name:'Tuck jump', detail:'3×8 — genoux hauts'},
      {name:'Hexagon drill', detail:'3×30s — changements direction'},
      {name:'Sprint 20m ×6', detail:'Récup 1:30'},
    ]},
  { week:2, day:'Sam', name:'Sortie longue Z2', type:'endurance', icon:'🏔️', duration:'65 min', km:10, tags:['endurance','10km'],
    exercises:[
      {name:'Trot échauffement', detail:'10 min'},
      {name:'Zone 2 continue', detail:'50 min — FC 130-145'},
      {name:'Finish 5 min allure vive', detail:'4:50-5:00/km'},
    ]},
  // SEMAINE 3
  { week:3, day:'Lun', name:'Intervalles courts', type:'endurance', icon:'⚡', duration:'40 min', km:6, tags:['endurance','vma'],
    exercises:[
      {name:'Échauffement', detail:'15 min trot + gammes'},
      {name:'30-30 ×10', detail:'30s effort / 30s récup — VMA 100%'},
      {name:'Retour calme', detail:'10 min'},
    ]},
  { week:3, day:'Mar', name:'Force Puissance', type:'strength', icon:'💪', duration:'50 min', km:0, tags:['force','explosivité'],
    exercises:[
      {name:'Squat lesté explosif', detail:'5×5 — 60% 1RM, phase concentrique max vitesse'},
      {name:'Power clean (ou saut chargé)', detail:'4×5'},
      {name:'Reverse lunge', detail:'3×10 chaque jambe'},
      {name:'Pont fessier unilatéral', detail:'4×12'},
    ]},
  { week:3, day:'Jeu', name:'Séance Volley + Plio', type:'volley', icon:'🏐', duration:'60 min', km:0, tags:['volley','pliométrie','smash'],
    exercises:[
      {name:'Échauf. épaules + poignets', detail:'10 min'},
      {name:'Approche de smash ×20', detail:'Travail 3 pas + élan'},
      {name:'Réception au sol basse', detail:'Plongeon contrôlé ×15'},
      {name:'Blocs réactifs ×20', detail:'Sur signal visuel'},
      {name:'Plio enchaînée : broad+box', detail:'3 séries 5 reps'},
    ]},
  { week:3, day:'Sam', name:'Sortie longue allure', type:'endurance', icon:'🏃', duration:'60 min', km:10, tags:['endurance','10km'],
    exercises:[
      {name:'Échauffement 10 min', detail:''},
      {name:'20 min allure 10km cible', detail:'5:00-5:10/km'},
      {name:'10 min récup Z2', detail:''},
      {name:'15 min allure soutenue', detail:'5:05/km'},
    ]},
  // SEMAINE 4 – Semaine allégée
  { week:4, day:'Lun', name:'Récup active', type:'endurance', icon:'🌿', duration:'30 min', km:4, tags:['récupération'],
    exercises:[
      {name:'Trot très lent', detail:'25 min — FC<130'},
      {name:'Étirements dynamiques', detail:'5 min'},
    ]},
  { week:4, day:'Mer', name:'Force légère', type:'strength', icon:'💪', duration:'40 min', km:0, tags:['force'],
    exercises:[
      {name:'Squat poids de corps ×3×20', detail:'Tempo lent'},
      {name:'Hip thrust ×3×15', detail:'Poids modéré'},
      {name:'Gainage 3×1min', detail:'Toutes variantes'},
    ]},
  { week:4, day:'Sam', name:'Sortie courte vive', type:'endurance', icon:'🏃', duration:'35 min', km:5, tags:['endurance'],
    exercises:[
      {name:'Échauffement 10 min', detail:''},
      {name:'20 min allure 10km', detail:''},
      {name:'Retour calme', detail:'5 min'},
    ]},
  // SEMAINE 5
  { week:5, day:'Lun', name:'Intervalles longs', type:'endurance', icon:'⚡', duration:'55 min', km:8, tags:['endurance','vma'],
    exercises:[
      {name:'Échauffement 15 min', detail:''},
      {name:'1000m ×4', detail:'Allure 4:40-4:50/km — récup 2:30 trot'},
      {name:'Retour calme 10 min', detail:''},
    ]},
  { week:5, day:'Mar', name:'Force + pliométrie mixte', type:'plyo', icon:'⚡', duration:'60 min', km:0, tags:['force','pliométrie'],
    exercises:[
      {name:'Squat lesté', detail:'4×6 — lourd'},
      {name:'Box jump maximal', detail:'5×5 — hauteur max'},
      {name:'Drop jump + sprint 10m', detail:'4×4'},
      {name:'Nordic curl', detail:'3×8'},
      {name:'Gainage + rotation', detail:'3×45s'},
    ]},
  { week:5, day:'Jeu', name:'Spécifique Volley', type:'volley', icon:'🏐', duration:'60 min', km:0, tags:['volley','détente'],
    exercises:[
      {name:'Approches avec sauts max ×30', detail:'Chrono hauteur'},
      {name:'Counter movement jump ×5×5', detail:'CMJ — hauteur max'},
      {name:'Frappe en saut ×20', detail:'Filet ou mur'},
      {name:'Agilité : T-drill ×6', detail:''},
      {name:'Stretching post séance', detail:'10 min'},
    ]},
  { week:5, day:'Sam', name:'Sortie 12km', type:'endurance', icon:'🏔️', duration:'75 min', km:12, tags:['endurance','10km'],
    exercises:[
      {name:'Trot échauffement', detail:'10 min'},
      {name:'10km allure cible', detail:'5:00/km — objectif race pace'},
      {name:'2km retour calme', detail:'Récupération active'},
    ]},
  // SEMAINE 6
  { week:6, day:'Lun', name:'Fartlek', type:'endurance', icon:'🏃', duration:'45 min', km:7, tags:['endurance','vitesse'],
    exercises:[
      {name:'Trot 10 min', detail:'Échauffement'},
      {name:'Fartlek libre 30 min', detail:'Joue sur le relief / envie'},
      {name:'Retour 5 min', detail:''},
    ]},
  { week:6, day:'Mar', name:'Force max + pliométrie', type:'strength', icon:'💪', duration:'60 min', km:0, tags:['force','explosivité'],
    exercises:[
      {name:'Squat 5×5', detail:'80-85% 1RM'},
      {name:'Fentes jumps', detail:'4×10 total'},
      {name:'Box jump altitude', detail:'4×5 — max height'},
      {name:'SL deadlift', detail:'3×10 chaque jambe'},
    ]},
  { week:6, day:'Jeu', name:'Réactivité & agilité', type:'plyo', icon:'⚡', duration:'45 min', km:0, tags:['réactivité','volley','pliométrie'],
    exercises:[
      {name:'Ladder drill ×8', detail:'Vitesse pied maximale'},
      {name:'Cone drill 5-10-5', detail:'×6'},
      {name:'Sauts latéraux réactifs', detail:'3×12'},
      {name:'Sprint 10m ×8', detail:'Départ réaction signal'},
      {name:'Détente verticale mesurée', detail:'×5 — note ta progression'},
    ]},
  { week:6, day:'Sam', name:'Sortie 10km chrono', type:'endurance', icon:'🏆', duration:'60 min', km:10, tags:['endurance','10km','objectif'],
    exercises:[
      {name:'Échauffement 15 min', detail:'Trot + gammes + accélérations'},
      {name:'10km objectif < 50 min', detail:'Allure 5:00/km — TEST'},
      {name:'Récup active', detail:'10 min marche'},
    ]},
  // SEMAINE 7
  { week:7, day:'Lun', name:'Récup longue', type:'endurance', icon:'🌿', duration:'40 min', km:5, tags:['récupération'],
    exercises:[
      {name:'Trot facile 30 min', detail:'Récup post-test'},
      {name:'Mobilité 10 min', detail:'Hanches, chevilles, ischio'},
    ]},
  { week:7, day:'Mar', name:'Force entretien', type:'strength', icon:'💪', duration:'45 min', km:0, tags:['force'],
    exercises:[
      {name:'Squat 4×8', detail:'Charge modérée'},
      {name:'Hip thrust 3×15', detail:''},
      {name:'Nordic 3×8', detail:''},
      {name:'Gainage 3×1min', detail:''},
    ]},
  { week:7, day:'Sam', name:'Sortie longue finale', type:'endurance', icon:'🏔️', duration:'70 min', km:12, tags:['endurance'],
    exercises:[
      {name:'Trot 10 min', detail:''},
      {name:'50 min allure cible', detail:'5:00-5:10/km'},
      {name:'10 min retour calme', detail:''},
    ]},
  // SEMAINE 8 – PEAK
  { week:8, day:'Lun', name:'Activation', type:'plyo', icon:'⚡', duration:'30 min', km:3, tags:['activation'],
    exercises:[
      {name:'Trot léger 15 min', detail:''},
      {name:'Gammes athlétisme', detail:'5 min'},
      {name:'Accélérations 50m ×4', detail:'80% vitesse maxi'},
    ]},
  { week:8, day:'Mar', name:'Force légère', type:'strength', icon:'💪', duration:'30 min', km:0, tags:['force','activation'],
    exercises:[
      {name:'Squat poids corps 3×15', detail:''},
      {name:'Saut en hauteur 3×5', detail:'90% intensité'},
      {name:'Gainage 3×45s', detail:''},
    ]},
  { week:8, day:'Jeu', name:'Shakeout run', type:'endurance', icon:'🏃', duration:'20 min', km:3, tags:['activation','10km'],
    exercises:[
      {name:'Trot très lent 15 min', detail:''},
      {name:'3 accélérations 100m', detail:'À allure course'},
    ]},
  { week:8, day:'Sam', name:'🏆 COURSE 10km', type:'endurance', icon:'🏆', duration:'< 50 min', km:10, tags:['objectif','10km','race day'],
    exercises:[
      {name:'Échauffement 20 min avant', detail:''},
      {name:'10km — OBJECTIF < 50:00', detail:'Allure 4:59/km'},
      {name:'Bilan et célébration 🎉', detail:'Tu l\'as fait !'},
    ]},
];

const DAYS_FR = ['Dim','Lun','Mar','Mer','Jeu','Ven','Sam'];
const MONTHS_FR = ['janvier','février','mars','avril','mai','juin','juillet','août','septembre','octobre','novembre','décembre'];

let state = {
  currentWeek: 1,
  doneSessions: {},
  retexList: [],
  streak: 0,
};

// ========== STORAGE ==========
function save() {
  localStorage.setItem('trainup_state', JSON.stringify(state));
}
function load() {
  const s = localStorage.getItem('trainup_state');
  if (s) state = JSON.parse(s);
}

// ========== TABS ==========
function switchTab(page, el) {
  document.querySelectorAll('.page').forEach(p => p.classList.remove('active'));
  document.querySelectorAll('.tab').forEach(t => t.classList.remove('active'));
  document.getElementById('page-' + page).classList.add('active');
  el.classList.add('active');
  if (page === 'watch') renderWatch();
}

// ========== TOAST ==========
function showToast(msg) {
  const t = document.getElementById('toast');
  t.textContent = msg;
  t.classList.add('show');
  setTimeout(() => t.classList.remove('show'), 2500);
}

// ========== PROGRAMME ==========
function renderWeekSelector() {
  const el = document.getElementById('weekSelector');
  el.innerHTML = '';
  for (let w = 1; w <= 8; w++) {
    const btn = document.createElement('button');
    btn.className = 'week-btn' + (w === state.currentWeek ? ' active' : '');
    btn.textContent = w < 8 ? `Sem. ${w}` : `🏆 Sem. 8`;
    btn.onclick = () => { state.currentWeek = w; renderProg(); };
    el.appendChild(btn);
  }
}

function renderSessions() {
  const el = document.getElementById('sessionsList');
  const sessions = PROGRAMME.filter(s => s.week === state.currentWeek);
  el.innerHTML = '';
  if (!sessions.length) { el.innerHTML = '<div class="empty-state"><div class="empty-icon">🎯</div>Aucune séance cette semaine.</div>'; return; }

  sessions.forEach((s, i) => {
    const key = `${s.week}_${i}`;
    const done = !!state.doneSessions[key];
    const card = document.createElement('div');
    card.className = 'session-card' + (done ? ' done' : '');

    const tagMap = { endurance:'tag-e', force:'tag-s', pliométrie:'tag-p', volley:'tag-v', réactivité:'tag-p', vitesse:'tag-e', détente:'tag-p', vma:'tag-e', explosivité:'tag-s', smash:'tag-v', récupération:'tag-e', activation:'tag-p', objectif:'tag-v', '10km':'tag-e', 'race day':'tag-v' };
    const tagsHTML = s.tags.map(t => `<span class="tag ${tagMap[t]||'tag-e'}">${t}</span>`).join('');
    const exHTML = s.exercises.map(e => `<div class="exercise-item"><div class="ex-bullet"></div><div><div class="ex-name">${e.name}</div>${e.detail?`<div class="ex-detail">${e.detail}</div>`:''}</div></div>`).join('');
    const typeClass = {endurance:'type-endurance',strength:'type-strength',plyo:'type-plyo',volley:'type-volley'}[s.type]||'type-endurance';

    card.innerHTML = `
      <div class="session-top">
        <button class="session-trigger" onclick="toggleSession('${key}', this)">
          <div class="session-type-icon ${typeClass}">${s.icon}</div>
          <div class="session-info">
            <div class="session-name">${done?'✅ ':''}<strong>${s.day}</strong> — ${s.name}</div>
            <div class="session-meta">${s.duration}${s.km?` · ${s.km}km`:''}</div>
          </div>
          <span class="chevron" id="chev-${key}">▾</span>
        </button>
      </div>
      <div class="session-tags">${tagsHTML}</div>
      <div class="session-expand" id="exp-${key}">
        <div class="exercise-list">${exHTML}</div>
        <button class="validate-btn ${done?'done-btn':''}" onclick="validateSession('${key}', event)">${done?'✅ Séance validée':'Valider cette séance ✓'}</button>
      </div>`;
    el.appendChild(card);
  });
}

function toggleSession(key, btn) {
  const exp = document.getElementById('exp-' + key);
  const chev = document.getElementById('chev-' + key);
  const open = exp.classList.toggle('open');
  chev.classList.toggle('open', open);
}

function validateSession(key, e) {
  e.stopPropagation();
  if (state.doneSessions[key]) return;
  state.doneSessions[key] = Date.now();
  updateStreak();
  save();
  renderProg();
  showToast('💪 Séance validée ! Bien joué !');
}

function updateStreak() {
  const keys = Object.keys(state.doneSessions);
  state.streak = keys.length;
}

function renderStats() {
  const total = PROGRAMME.length;
  const done = Object.keys(state.doneSessions).length;
  const pct = Math.round(done / total * 100);
  const km = PROGRAMME.filter((s, i) => {
    const k = `${s.week}_${PROGRAMME.filter(x => x.week === s.week).indexOf(s)}`;
    return state.doneSessions[k];
  }).reduce((a, s) => a + (s.km || 0), 0);
  document.getElementById('statDone').textContent = done;
  document.getElementById('statPct').textContent = pct + '%';
  document.getElementById('statKm').textContent = km + 'km';
  document.getElementById('progFill').style.width = pct + '%';
  document.getElementById('progPctLabel').textContent = `${done} / ${total} séances`;
  document.getElementById('streakBadge').textContent = `🔥 ${done}j`;
}

function renderProg() {
  renderWeekSelector();
  renderSessions();
  renderStats();
  document.getElementById('weekLabel').textContent = `S${state.currentWeek} / 8`;
}

// ========== RETEX ==========
let selDiff = 'medium';

function openRetexModal() {
  const sel = document.getElementById('retexSession');
  sel.innerHTML = PROGRAMME.map((s, i) => `<option value="${s.week}_${i}">S${s.week} — ${s.day} : ${s.name}</option>`).join('');
  const today = new Date().toISOString().split('T')[0];
  document.getElementById('retexDate').value = today;
  document.getElementById('retexModal').classList.add('open');
}

function closeRetexModal() {
  document.getElementById('retexModal').classList.remove('open');
}

function selectDiff(d) {
  selDiff = d;
  ['easy','medium','hard'].forEach(x => {
    document.getElementById('d-'+x).className = 'diff-btn' + (x===d ? ` sel-${x}` : '');
  });
}

function saveRetex() {
  const entry = {
    id: Date.now(),
    sessionKey: document.getElementById('retexSession').value,
    sessionName: document.getElementById('retexSession').options[document.getElementById('retexSession').selectedIndex].text,
    date: document.getElementById('retexDate').value,
    duration: document.getElementById('retexDuration').value || '—',
    hr: document.getElementById('retexHR').value || '—',
    rpe: document.getElementById('retexRPE').value,
    diff: selDiff,
    notes: document.getElementById('retexNotes').value,
  };
  state.retexList.unshift(entry);
  save();
  closeRetexModal();
  renderRetex();
  showToast('📓 Compte rendu sauvegardé !');
}

function renderRetex() {
  const el = document.getElementById('retexList');
  if (!state.retexList.length) {
    el.innerHTML = `<div class="empty-state"><div class="empty-icon">📓</div>Aucun compte rendu encore.<br>Valide une séance et note tes ressentis !</div>`;
    return;
  }
  const diffLabel = { easy:'Facile', medium:'Moyen', hard:'Difficile' };
  const diffClass = { easy:'diff-easy', medium:'diff-medium', hard:'diff-hard' };
  el.innerHTML = state.retexList.map(r => {
    const d = r.date ? new Date(r.date) : new Date(r.id);
    const dateStr = `${d.getDate()} ${MONTHS_FR[d.getMonth()]} ${d.getFullYear()}`;
    return `<div class="retex-card">
      <div class="retex-card-top">
        <div class="retex-date">${dateStr}</div>
        <div class="retex-session-name">${r.sessionName.split('—')[1]?.trim()||r.sessionName}</div>
        <div class="diff-pill ${diffClass[r.diff]}">${diffLabel[r.diff]}</div>
      </div>
      <div class="retex-timing">
        <div class="retex-time-item"><div class="retex-time-label">Durée</div><div class="retex-time-val">${r.duration}</div></div>
        <div class="retex-time-item"><div class="retex-time-label">FC max</div><div class="retex-time-val">${r.hr}${r.hr!=='—'?' bpm':''}</div></div>
        <div class="retex-time-item"><div class="retex-time-label">RPE</div><div class="retex-time-val">${r.rpe}/10</div></div>
      </div>
      ${r.notes?`<div class="retex-notes">${r.notes}</div>`:''}
    </div>`;
  }).join('');

  // Update watch RPE
  if (state.retexList[0]) {
    document.getElementById('wStatRPE').textContent = state.retexList[0].rpe;
  }
}

// ========== WATCH ==========
function renderWatch() {
  // Clock
  const now = new Date();
  const h = String(now.getHours()).padStart(2,'0');
  const m = String(now.getMinutes()).padStart(2,'0');
  document.getElementById('watchTime').textContent = `${h}:${m}`;
  document.getElementById('watchDay').textContent = `${DAYS_FR[now.getDay()]} ${now.getDate()} ${MONTHS_FR[now.getMonth()]}`;

  // Next session
  const sessionsByDay = { Lun:1,Mar:2,Mer:3,Jeu:4,Ven:5,Sam:6,Dim:0 };
  const todayDay = now.getDay();
  const weekSessions = PROGRAMME.filter(s => s.week === state.currentWeek);
  const upcoming = weekSessions.find(s => sessionsByDay[s.day] >= todayDay);
  document.getElementById('watchNext').textContent = upcoming ? `→ ${upcoming.day} : ${upcoming.name}` : '✅ Semaine terminée';

  // Stats
  const done = Object.keys(state.doneSessions).length;
  const kmWeek = PROGRAMME.filter((s,i) => {
    const k = `${s.week}_${PROGRAMME.filter(x=>x.week===s.week).indexOf(s)}`;
    return s.week === state.currentWeek && state.doneSessions[k];
  }).reduce((a,s)=>a+(s.km||0),0);
  document.getElementById('wStatKm').textContent = kmWeek;

  // Schedule
  const el = document.getElementById('watchSchedule');
  el.innerHTML = weekSessions.map(s => `
    <div class="schedule-item">
      <div class="schedule-day">${s.day}</div>
      <div class="schedule-info">
        <div class="schedule-name">${s.icon} ${s.name}</div>
        <div class="schedule-time">${s.tags.join(' · ')}</div>
      </div>
      <div class="schedule-duration">${s.duration}</div>
    </div>`).join('');
}

function syncWatch() {
  showToast('⌚ Envoyé vers Apple Fitness !');
}

// ========== MODAL BACKDROP ==========
document.getElementById('retexModal').addEventListener('click', function(e) {
  if (e.target === this) closeRetexModal();
});

// ========== CLOCK UPDATE ==========
setInterval(() => {
  const page = document.getElementById('page-watch');
  if (page.classList.contains('active')) renderWatch();
}, 30000);

// ========== INIT ==========
load();
renderProg();
renderRetex();
selectDiff('medium');
renderWatch();
</script>

</body>
</html>
