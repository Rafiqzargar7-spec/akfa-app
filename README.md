# akfa-app
<!DOCTYPE html>

<html lang="uz">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <meta name="apple-mobile-web-app-capable" content="yes" />
  <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent" />
  <meta name="apple-mobile-web-app-title" content="AKFA Oylik" />
  <meta name="theme-color" content="#0a0a1a" />
  <title>AKFA Oylik</title>
  <link rel="apple-touch-icon" href="icon.png" />
  <link rel="manifest" href="manifest.json" />
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; -webkit-tap-highlight-color: transparent; }
    :root {
      --bg: #0a0a1a;
      --card: rgba(255,255,255,0.04);
      --border: rgba(255,255,255,0.08);
      --primary: #6366f1;
      --primary2: #8b5cf6;
      --green: #34d399;
      --muted: #818cf8;
      --text: #e2e8f0;
      --sub: #94a3b8;
    }
    body {
      background: var(--bg);
      color: var(--text);
      font-family: -apple-system, 'SF Pro Display', sans-serif;
      min-height: 100vh;
      padding-bottom: 80px;
      overscroll-behavior: none;
    }

```
/* HEADER */
.header {
  background: linear-gradient(135deg, #1a1a3e, #0f0f2e);
  border-bottom: 1px solid rgba(99,102,241,0.25);
  padding: 52px 18px 16px;
  display: flex; align-items: center; gap: 12px;
}
.header-icon {
  width: 46px; height: 46px; border-radius: 13px;
  background: linear-gradient(135deg, #6366f1, #8b5cf6);
  display: flex; align-items: center; justify-content: center; font-size: 22px;
  box-shadow: 0 4px 15px rgba(99,102,241,0.4);
}
.header-title { font-size: 18px; font-weight: 800; letter-spacing: 0.3px; }
.header-sub { font-size: 12px; color: var(--muted); margin-top: 2px; }
.header-oylik {
  margin-left: auto; text-align: right;
}
.header-oylik-label { font-size: 10px; color: var(--muted); text-transform: uppercase; letter-spacing: 0.5px; }
.header-oylik-val { font-size: 16px; font-weight: 800; color: var(--green); }

/* TABS CONTENT */
.content { padding: 16px; }

/* CARDS */
.card { background: var(--card); border: 1px solid var(--border); border-radius: 16px; padding: 16px; margin-bottom: 12px; }
.card-title { font-weight: 700; font-size: 14px; margin-bottom: 12px; color: var(--text); }

/* GRID */
.grid2 { display: grid; grid-template-columns: 1fr 1fr; gap: 10px; margin-bottom: 12px; }
.stat-card {
  border-radius: 14px; padding: 14px 12px;
}
.stat-icon { font-size: 22px; }
.stat-label { font-size: 10px; color: var(--muted); margin-top: 5px; text-transform: uppercase; letter-spacing: 0.4px; }
.stat-val { font-size: 13px; font-weight: 800; margin-top: 3px; }

/* ROWS */
.row { display: flex; align-items: center; padding: 10px 0; border-bottom: 1px solid rgba(255,255,255,0.04); }
.row:last-child { border-bottom: none; }
.row-main { flex: 1; }
.row-name { font-size: 13px; font-weight: 600; }
.row-sub { font-size: 11px; color: var(--muted); margin-top: 2px; }
.row-right { text-align: right; margin-right: 10px; }
.row-summa { font-size: 12px; color: var(--sub); }
.row-oylik { font-size: 13px; color: var(--green); font-weight: 700; }

/* INPUTS */
input, select {
  width: 100%; background: rgba(255,255,255,0.06);
  border: 1px solid rgba(255,255,255,0.12); border-radius: 11px;
  padding: 11px 14px; color: #fff; font-size: 14px;
  margin-bottom: 10px; outline: none;
  -webkit-appearance: none; appearance: none;
  font-family: inherit;
}
input::placeholder { color: #4b5563; }
input[type="date"] { color-scheme: dark; }
select option { background: #1e1b4b; color: #fff; }
label { font-size: 12px; color: var(--muted); display: block; margin-bottom: 5px; }

/* BTN */
.btn {
  width: 100%; background: linear-gradient(135deg, #6366f1, #8b5cf6);
  border: none; border-radius: 11px; padding: 13px;
  color: #fff; font-weight: 700; font-size: 14px; cursor: pointer;
  font-family: inherit; box-shadow: 0 4px 15px rgba(99,102,241,0.3);
}
.btn-danger { background: linear-gradient(135deg, #ef4444, #dc2626); box-shadow: none; }
.btn-ghost { background: rgba(255,255,255,0.08); box-shadow: none; }

/* FILTER CHIPS */
.chips { display: flex; gap: 8px; margin-bottom: 12px; overflow-x: auto; padding-bottom: 4px; }
.chips::-webkit-scrollbar { display: none; }
.chip {
  padding: 6px 14px; border-radius: 20px; border: none; cursor: pointer;
  white-space: nowrap; font-size: 12px; font-weight: 600; font-family: inherit;
  background: rgba(255,255,255,0.08); color: #fff; transition: all 0.2s;
}
.chip.active { background: linear-gradient(135deg, #6366f1, #8b5cf6); }

/* BOTTOM NAV */
.bottom-nav {
  position: fixed; bottom: 0; left: 0; right: 0;
  background: rgba(10,10,26,0.97); backdrop-filter: blur(20px);
  border-top: 1px solid rgba(99,102,241,0.2);
  display: flex; padding: 8px 0 20px; z-index: 100;
}
.nav-btn {
  flex: 1; background: none; border: none; cursor: pointer;
  color: #475569; display: flex; flex-direction: column; align-items: center; gap: 3px;
  padding: 4px 0; transition: color 0.2s; font-family: inherit;
}
.nav-btn.active { color: #8b5cf6; }
.nav-icon { font-size: 21px; }
.nav-label { font-size: 10px; font-weight: 600; }

/* MODAL */
.modal-overlay {
  position: fixed; inset: 0; background: rgba(0,0,0,0.85);
  display: flex; align-items: center; justify-content: center; z-index: 999;
  padding: 20px;
}
.modal {
  background: #0f0f2e; border: 1px solid rgba(239,68,68,0.3);
  border-radius: 18px; padding: 24px; text-align: center; width: 100%; max-width: 300px;
}
.modal-icon { font-size: 40px; margin-bottom: 10px; }
.modal-title { font-weight: 800; font-size: 16px; margin-bottom: 6px; }
.modal-sub { font-size: 13px; color: var(--muted); margin-bottom: 20px; }
.modal-btns { display: flex; gap: 8px; }
.modal-btns .btn { flex: 1; }

/* TOAST */
.toast {
  position: fixed; top: 110px; left: 50%; transform: translateX(-50%);
  background: linear-gradient(135deg, #10b981, #059669);
  color: #fff; padding: 10px 20px; border-radius: 20px;
  font-size: 13px; font-weight: 700; z-index: 1000;
  box-shadow: 0 4px 20px rgba(16,185,129,0.4);
  animation: slideIn 0.3s ease;
}
@keyframes slideIn { from { opacity:0; transform: translateX(-50%) translateY(-10px); } to { opacity:1; transform: translateX(-50%) translateY(0); } }

/* CHART */
.bar-chart { margin-top: 8px; }
.bar-row { display: flex; align-items: center; gap: 10px; margin-bottom: 10px; }
.bar-label { font-size: 11px; color: var(--muted); width: 70px; flex-shrink: 0; text-align: right; }
.bar-track { flex: 1; background: rgba(255,255,255,0.06); border-radius: 6px; height: 10px; overflow: hidden; }
.bar-fill { height: 100%; border-radius: 6px; background: linear-gradient(90deg, #6366f1, #8b5cf6); transition: width 0.5s ease; }
.bar-val { font-size: 11px; color: var(--green); font-weight: 700; width: 80px; flex-shrink: 0; }

/* EMPTY */
.empty { color: var(--muted); text-align: center; padding: 30px 0; font-size: 13px; }

/* PWA INSTALL BANNER */
.install-banner {
  background: linear-gradient(135deg, rgba(99,102,241,0.15), rgba(139,92,246,0.15));
  border: 1px solid rgba(99,102,241,0.3);
  border-radius: 14px; padding: 14px; margin-bottom: 12px;
  display: flex; align-items: center; gap: 12px;
}
.install-banner-text { flex: 1; font-size: 12px; color: var(--muted); line-height: 1.5; }
.install-banner-text strong { color: var(--text); display: block; margin-bottom: 2px; }

/* IOS INSTALL POPUP */
.ios-popup-overlay {
  position: fixed; inset: 0; background: rgba(0,0,0,0.7);
  display: flex; align-items: flex-end; justify-content: center;
  z-index: 9999; padding: 0 12px 20px;
  backdrop-filter: blur(4px);
  animation: fadeIn 0.2s ease;
}
@keyframes fadeIn { from { opacity:0 } to { opacity:1 } }
.ios-popup {
  background: linear-gradient(135deg, #1a1a3e, #0f0f2e);
  border: 1px solid rgba(99,102,241,0.4);
  border-radius: 22px; padding: 24px 20px 20px;
  width: 100%; max-width: 400px;
  box-shadow: 0 -8px 40px rgba(99,102,241,0.3);
  animation: slideUp 0.3s ease;
}
@keyframes slideUp { from { transform: translateY(40px); opacity:0 } to { transform: translateY(0); opacity:1 } }
.ios-popup-title {
  font-size: 17px; font-weight: 800; text-align: center; margin-bottom: 6px;
}
.ios-popup-sub {
  font-size: 12px; color: var(--muted); text-align: center; margin-bottom: 20px;
}
.ios-step {
  display: flex; align-items: center; gap: 14px;
  padding: 12px 14px; border-radius: 14px;
  background: rgba(255,255,255,0.05);
  margin-bottom: 10px;
  border: 1px solid rgba(255,255,255,0.07);
}
.ios-step-num {
  width: 28px; height: 28px; border-radius: 50%;
  background: linear-gradient(135deg, #6366f1, #8b5cf6);
  display: flex; align-items: center; justify-content: center;
  font-weight: 800; font-size: 13px; flex-shrink: 0;
}
.ios-step-text { font-size: 13px; color: var(--text); line-height: 1.5; }
.ios-step-text span { color: #a5b4fc; font-weight: 700; }
.ios-popup-close {
  width: 100%; margin-top: 14px; padding: 13px;
  background: rgba(255,255,255,0.08); border: none; border-radius: 12px;
  color: var(--muted); font-size: 14px; font-weight: 600;
  cursor: pointer; font-family: inherit;
}
/* Arrow pointing down */
.ios-arrow {
  text-align: center; margin-top: 10px; font-size: 28px;
  animation: bounce 1s infinite;
}
@keyframes bounce {
  0%,100% { transform: translateY(0) } 50% { transform: translateY(6px) }
}

.hidden { display: none !important; }

/* PROGRESS BAR */
.progress-bar { background: rgba(255,255,255,0.06); border-radius: 6px; height: 5px; margin-top: 6px; overflow: hidden; }
.progress-fill { height: 100%; border-radius: 6px; background: linear-gradient(90deg, #6366f1, #8b5cf6); }

/* DELETE BTN */
.del-btn {
  background: rgba(239,68,68,0.12); border: 1px solid rgba(239,68,68,0.25);
  color: #f87171; border-radius: 9px; padding: 6px 10px; cursor: pointer; font-size: 14px;
}

/* KOMISYON PREVIEW */
.komisyon-preview {
  font-size: 13px; color: var(--green); margin-bottom: 10px;
  padding: 9px 12px; background: rgba(52,211,153,0.08);
  border-radius: 9px; border: 1px solid rgba(52,211,153,0.15);
}

/* SAVED */
.saved-badge {
  display: inline-block; background: rgba(52,211,153,0.15); color: var(--green);
  border-radius: 8px; padding: 4px 10px; font-size: 12px; font-weight: 700; margin-top: 8px;
}
```

  </style>
</head>
<body>

<!-- HEADER -->

<div class="header">
  <div class="header-icon">🏗️</div>
  <div>
    <div class="header-title">AKFA Oylik</div>
    <div class="header-sub" id="headerSub">Yuklanmoqda...</div>
  </div>
  <div style="display:flex;flex-direction:column;align-items:flex-end;gap:6px">
    <button onclick="document.getElementById('iosPopup').classList.remove('hidden')" style="background:linear-gradient(135deg,#6366f1,#8b5cf6);border:none;border-radius:10px;padding:6px 12px;color:#fff;font-size:11px;font-weight:700;cursor:pointer;font-family:inherit;display:flex;align-items:center;gap:5px">
      📲 Ilovani saqlash
    </button>
    <div class="header-oylik">
      <div class="header-oylik-label">Bu oyligim</div>
      <div class="header-oylik-val" id="headerOylik">0 so'm</div>
    </div>
  </div>
</div>

<!-- CONTENT -->

<div class="content" id="content"></div>

<!-- BOTTOM NAV -->

<nav class="bottom-nav">
  <button class="nav-btn active" onclick="setTab('dashboard')" id="nav-dashboard">
    <span class="nav-icon">🏠</span>
    <span class="nav-label">Asosiy</span>
  </button>
  <button class="nav-btn" onclick="setTab('savdolar')" id="nav-savdolar">
    <span class="nav-icon">📦</span>
    <span class="nav-label">Savdolar</span>
  </button>
  <button class="nav-btn" onclick="setTab('statistika')" id="nav-statistika">
    <span class="nav-icon">📊</span>
    <span class="nav-label">Statistika</span>
  </button>
  <button class="nav-btn" onclick="setTab('sozlamalar')" id="nav-sozlamalar">
    <span class="nav-icon">⚙️</span>
    <span class="nav-label">Sozlama</span>
  </button>
</nav>

<!-- IOS INSTALL POPUP -->

<div class="ios-popup-overlay hidden" id="iosPopup">
  <div class="ios-popup">
    <div class="ios-popup-title">📱 Ilovani o'rnatish</div>
    <div class="ios-popup-sub">Uy ekraniga qo'shish uchun quyidagi amallarni bajaring</div>

```
<div class="ios-step">
  <div class="ios-step-num">1</div>
  <div class="ios-step-text">Pastdagi <span>↑ Share</span> tugmasini bosing (to'rtburchak + o'q belgisi)</div>
</div>

<div class="ios-step">
  <div class="ios-step-num">2</div>
  <div class="ios-step-text">Pastga suring va <span>"Add to Home Screen"</span> ni tanlang</div>
</div>

<div class="ios-step">
  <div class="ios-step-num">3</div>
  <div class="ios-step-text">Yuqori o'ngda <span>"Add"</span> tugmasini bosing — tayyor!</div>
</div>

<div class="ios-arrow">👇</div>

<button class="ios-popup-close" onclick="document.getElementById('iosPopup').classList.add('hidden')">
  Tushundim ✓
</button>
```

  </div>
</div>

<!-- MODAL -->

<div class="modal-overlay hidden" id="deleteModal">
  <div class="modal">
    <div class="modal-icon">⚠️</div>
    <div class="modal-title">O'chirishni tasdiqlang</div>
    <div class="modal-sub">Bu savdo butunlay o'chib ketadi</div>
    <div class="modal-btns">
      <button class="btn btn-ghost" onclick="closeModal()">Bekor</button>
      <button class="btn btn-danger" onclick="confirmDelete()">O'chir</button>
    </div>
  </div>
</div>

<!-- TOAST -->

<div class="toast hidden" id="toast"></div>

<script>
const MAHSULOTLAR = [
  { id: "tavar", nom: "Tavar", kat: "AKFA" },
];

const OY_NOMLARI = ["Yanvar","Fevral","Mart","Aprel","May","Iyun","Iyul","Avgust","Sentyabr","Oktyabr","Noyabr","Dekabr"];

// STATE
let state = {
  tab: "dashboard",
  filter: "hammasi",
  deleteId: null,
  settings: { foyiz: 5, ism: "Mening Hisobim" },
  savdolar: [],
};

// STORAGE
function save() {
  localStorage.setItem("akfa_savdolar", JSON.stringify(state.savdolar));
  localStorage.setItem("akfa_settings", JSON.stringify(state.settings));
}
function load() {
  try {
    const s = localStorage.getItem("akfa_savdolar");
    const st = localStorage.getItem("akfa_settings");
    if (s) state.savdolar = JSON.parse(s);
    if (st) state.settings = { ...state.settings, ...JSON.parse(st) };
  } catch(e) {}
}

// HELPERS
function fmt(n) {
  if (!n && n !== 0) return "0 so'm";
  return Number(n).toLocaleString("uz-UZ") + " so'm";
}
function oyKey(sana) { return sana.substring(0, 7); }
function oyNom(key) {
  const [y, m] = key.split("-");
  return OY_NOMLARI[parseInt(m) - 1] + " " + y;
}
function mahsulotNom(id) { return MAHSULOTLAR.find(m => m.id === id)?.nom || id; }
function mahsulotKat(id) { return MAHSULOTLAR.find(m => m.id === id)?.kat || ""; }
function komisyon(summa) { return Math.round(summa * state.settings.foyiz / 100); }

function joriyOyKey() {
  const d = new Date();
  return `${d.getFullYear()}-${String(d.getMonth()+1).padStart(2,"0")}`;
}

function showToast(msg) {
  const t = document.getElementById("toast");
  t.textContent = msg;
  t.classList.remove("hidden");
  setTimeout(() => t.classList.add("hidden"), 2200);
}

// HEADER UPDATE
function updateHeader() {
  const jok = joriyOyKey();
  const joriy = state.savdolar.filter(s => oyKey(s.sana) === jok);
  const k = joriy.reduce((a, b) => a + komisyon(b.summa), 0);
  document.getElementById("headerSub").textContent = `${state.settings.ism} · ${state.settings.foyiz}% oylik`;
  document.getElementById("headerOylik").textContent = fmt(k);
}

// TAB
function setTab(tab) {
  state.tab = tab;
  document.querySelectorAll(".nav-btn").forEach(b => b.classList.remove("active"));
  document.getElementById("nav-" + tab).classList.add("active");
  render();
}

// MODAL
let pendingDeleteId = null;
function openDeleteModal(id) {
  pendingDeleteId = id;
  document.getElementById("deleteModal").classList.remove("hidden");
}
function closeModal() {
  document.getElementById("deleteModal").classList.add("hidden");
  pendingDeleteId = null;
}
function confirmDelete() {
  if (pendingDeleteId) {
    state.savdolar = state.savdolar.filter(s => s.id !== pendingDeleteId);
    save(); closeModal(); render(); showToast("✅ O'chirildi");
  }
}

// RENDER
function render() {
  updateHeader();
  const c = document.getElementById("content");
  if (state.tab === "dashboard") c.innerHTML = renderDashboard();
  else if (state.tab === "savdolar") c.innerHTML = renderSavdolar();
  else if (state.tab === "statistika") c.innerHTML = renderStatistika();
  else if (state.tab === "sozlamalar") c.innerHTML = renderSozlamalar();
}

// DASHBOARD
function renderDashboard() {
  const jok = joriyOyKey();
  const joriy = state.savdolar.filter(s => oyKey(s.sana) === jok);
  const joriyJami = joriy.reduce((a,b) => a + b.summa, 0);
  const joriyK = joriy.reduce((a,b) => a + komisyon(b.summa), 0);
  const jamiSumma = state.savdolar.reduce((a,b) => a + b.summa, 0);
  const jamiK = state.savdolar.reduce((a,b) => a + komisyon(b.summa), 0);

  const cards = [
    { icon:"🛒", label:"Bu Oy Savdo", val: fmt(joriyJami), color:"#6366f1" },
    { icon:"💰", label:"Bu Oy Oyligim", val: fmt(joriyK), color:"#8b5cf6" },
    { icon:"📈", label:"Jami Savdo", val: fmt(jamiSumma), color:"#0ea5e9" },
    { icon:"🏆", label:"Jami Oyligim", val: fmt(jamiK), color:"#10b981" },
  ];

  const sorted = [...joriy].sort((a,b) => b.sana.localeCompare(a.sana));

  // Top mahsulotlar
  const topMap = {};
  state.savdolar.forEach(s => {
    if (!topMap[s.mahsulot]) topMap[s.mahsulot] = { nom: mahsulotNom(s.mahsulot), summa: 0, soni: 0 };
    topMap[s.mahsulot].summa += s.summa;
    topMap[s.mahsulot].soni++;
  });
  const top = Object.values(topMap).sort((a,b) => b.summa - a.summa).slice(0,4);
  const maxTop = top[0]?.summa || 1;

  return `
    ${state.savdolar.length === 0 ? `
    <div class="install-banner">
      <div style="font-size:28px">📱</div>
      <div class="install-banner-text">
        <strong>Ilovani uy ekraniga qo'shing!</strong>
        Safari → Share (↑) → Add to Home Screen
      </div>
    </div>` : ""}

    <div class="grid2">
      ${cards.map(c => `
        <div class="stat-card" style="background:${c.color}18;border:1px solid ${c.color}30">
          <div class="stat-icon">${c.icon}</div>
          <div class="stat-label">${c.label}</div>
          <div class="stat-val" style="color:${c.color}">${c.val}</div>
        </div>`).join("")}
    </div>

    <div class="card">
      <div class="card-title">📋 Bu Oygi Savdolar (${joriy.length} ta)</div>
      ${sorted.length === 0
        ? `<div class="empty">Bu oy hali savdo yo'q<br><span style="font-size:24px;display:block;margin-top:8px">🛒</span></div>`
        : sorted.map(s => `
          <div class="row">
            <div class="row-main">
              <div class="row-name">${mahsulotNom(s.mahsulot)}</div>
              <div class="row-sub">${s.mijoz} · ${s.sana}</div>
            </div>
            <div class="row-right">
              <div class="row-summa">${fmt(s.summa)}</div>
              <div class="row-oylik">+${fmt(komisyon(s.summa))} oyligim</div>
            </div>
          </div>`).join("")
      }
    </div>

    ${top.length > 0 ? `
    <div class="card">
      <div class="card-title">🏅 Top Mahsulotlar</div>
      <div class="bar-chart">
        ${top.map(m => `
          <div class="bar-row">
            <div class="bar-label">${m.nom.substring(0,12)}</div>
            <div class="bar-track"><div class="bar-fill" style="width:${(m.summa/maxTop*100).toFixed(0)}%"></div></div>
            <div class="bar-val">${fmt(m.summa)}</div>
          </div>`).join("")}
      </div>
    </div>` : ""}
  `;
}

// SAVDOLAR
function renderSavdolar() {
  const filtered = state.filter === "hammasi"
    ? state.savdolar
    : state.savdolar.filter(s => mahsulotKat(s.mahsulot) === state.filter);

  const sorted = [...filtered].sort((a,b) => b.sana.localeCompare(a.sana));

  return `
    <div class="card">
      <div class="card-title">➕ Yangi Savdo</div>
      <label>Sana</label>
      <input type="date" id="inp-sana" value="${new Date().toISOString().split('T')[0]}" />
      <label>Mijoz ismi</label>
      <input type="text" id="inp-mijoz" placeholder="Masalan: Alisher Karimov" />
      <label>Mahsulot</label>
      <select id="inp-mahsulot" onchange="previewK()">
        <option value="">-- Mahsulot tanlang --</option>
        ${MAHSULOTLAR.map(m=>`<option value="${m.id}">${m.nom}</option>`).join("")}
      </select>
      <label>Miqdor (dona)</label>
      <input type="number" id="inp-miqdor" placeholder="1" value="1" />
      <label>Summa (so'm)</label>
      <input type="number" id="inp-summa" placeholder="Masalan: 3500000" oninput="previewK()" />
      <div id="k-preview" class="komisyon-preview hidden"></div>
      <button class="btn" onclick="qoshSavdo()">✓ Qo'shish</button>
    </div>

    <div class="chips">
      <button class="chip active" onclick="setFilter('hammasi')">🌐 Hammasi</button>
    </div>

    <div class="card">
      <div class="card-title">📋 Savdolar (${sorted.length} ta)</div>
      ${sorted.length === 0
        ? `<div class="empty">Savdo yo'q<br><span style="font-size:24px;display:block;margin-top:8px">📦</span></div>`
        : sorted.map(s => `
          <div class="row">
            <div class="row-main">
              <div class="row-name">${mahsulotNom(s.mahsulot)}</div>
              <div class="row-sub">${s.mijoz} · ${s.sana}</div>
              <div class="row-sub" style="color:#4b5563;margin-top:1px">${mahsulotKat(s.mahsulot)}</div>
            </div>
            <div class="row-right">
              <div class="row-summa">${fmt(s.summa)}</div>
              <div class="row-oylik">+${fmt(komisyon(s.summa))} oyligim</div>
            </div>
            <button class="del-btn" onclick="openDeleteModal(${s.id})">🗑</button>
          </div>`).join("")
      }
    </div>
  `;
}

function previewK() {
  const summa = parseInt(document.getElementById("inp-summa")?.value || "0");
  const el = document.getElementById("k-preview");
  if (!el) return;
  if (summa > 0) {
    el.textContent = `💰 Oyligim: ${fmt(komisyon(summa))}`;
    el.classList.remove("hidden");
  } else {
    el.classList.add("hidden");
  }
}

function setFilter(f) {
  state.filter = f;
  render();
}

function qoshSavdo() {
  const sana = document.getElementById("inp-sana").value;
  const mijoz = document.getElementById("inp-mijoz").value.trim();
  const mahsulot = document.getElementById("inp-mahsulot").value;
  const miqdor = parseInt(document.getElementById("inp-miqdor").value) || 1;
  const summa = parseInt(document.getElementById("inp-summa").value);

  if (!sana || !mijoz || !mahsulot || !summa) {
    showToast("⚠️ Barcha maydonlarni to'ldiring"); return;
  }
  state.savdolar.push({ id: Date.now(), sana, mijoz, mahsulot, miqdor, summa });
  save(); render(); showToast("✅ Savdo qo'shildi!");
}

// STATISTIKA
function renderStatistika() {
  // Oylik
  const oyMap = {};
  state.savdolar.forEach(s => {
    const k = oyKey(s.sana);
    if (!oyMap[k]) oyMap[k] = { label: oyNom(k), k, savdo: 0, jami: 0, komisyon: 0 };
    oyMap[k].savdo++;
    oyMap[k].jami += s.summa;
    oyMap[k].komisyon += komisyon(s.summa);
  });
  const oylar = Object.values(oyMap).sort((a,b) => a.k.localeCompare(b.k));
  const maxK = Math.max(...oylar.map(o => o.komisyon), 1);
  const maxJ = Math.max(...oylar.map(o => o.jami), 1);

  // Kategoriya
  const katMap = {};
  state.savdolar.forEach(s => {
    const kat = mahsulotKat(s.mahsulot);
    if (!katMap[kat]) katMap[kat] = { nom: kat, summa: 0, komisyon: 0, soni: 0 };
    katMap[kat].summa += s.summa;
    katMap[kat].komisyon += komisyon(s.summa);
    katMap[kat].soni++;
  });
  const katlar = Object.values(katMap);
  const maxKat = Math.max(...katlar.map(k => k.summa), 1);

  const jamiK = state.savdolar.reduce((a,b) => a + komisyon(b.summa), 0);
  const jamiS = state.savdolar.reduce((a,b) => a + b.summa, 0);

  return `
    <div class="card">
      <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:16px">
        <div>
          <div class="card-title" style="margin-bottom:2px">📊 Umumiy Ko'rsatkichlar</div>
        </div>
      </div>
      <div style="display:grid;grid-template-columns:1fr 1fr;gap:10px;margin-bottom:4px">
        <div style="background:rgba(99,102,241,0.1);border-radius:12px;padding:12px;border:1px solid rgba(99,102,241,0.2)">
          <div style="font-size:10px;color:var(--muted);text-transform:uppercase;letter-spacing:0.5px">Jami Savdo</div>
          <div style="font-size:15px;font-weight:800;color:#6366f1;margin-top:4px">${fmt(jamiS)}</div>
        </div>
        <div style="background:rgba(52,211,153,0.1);border-radius:12px;padding:12px;border:1px solid rgba(52,211,153,0.2)">
          <div style="font-size:10px;color:var(--muted);text-transform:uppercase;letter-spacing:0.5px">Jami Oyligim</div>
          <div style="font-size:15px;font-weight:800;color:var(--green);margin-top:4px">${fmt(jamiK)}</div>
        </div>
      </div>
    </div>

    ${oylar.length > 0 ? `
    <div class="card">
      <div class="card-title">📊 Oylik Oyligim</div>
      <div class="bar-chart">
        ${oylar.map(o => `
          <div class="bar-row">
            <div class="bar-label">${o.label.split(" ")[0]}</div>
            <div class="bar-track"><div class="bar-fill" style="width:${(o.komisyon/maxK*100).toFixed(0)}%"></div></div>
            <div class="bar-val">${fmt(o.komisyon)} oyligim</div>
          </div>`).join("")}
      </div>
    </div>

    <div class="card">
      <div class="card-title">📈 Oylik Savdo</div>
      <div class="bar-chart">
        ${oylar.map(o => `
          <div class="bar-row">
            <div class="bar-label">${o.label.split(" ")[0]}</div>
            <div class="bar-track"><div class="bar-fill" style="width:${(o.jami/maxJ*100).toFixed(0)}%;background:linear-gradient(90deg,#0ea5e9,#38bdf8)"></div></div>
            <div class="bar-val" style="color:#38bdf8">${fmt(o.jami)}</div>
          </div>`).join("")}
      </div>
    </div>

    <div class="card">
      <div class="card-title">🗓 Oyma-Oy Batafsil</div>
      ${oylar.reverse().map(o => `
        <div style="padding:12px 0;border-bottom:1px solid rgba(255,255,255,0.05)">
          <div style="display:flex;justify-content:space-between;margin-bottom:5px">
            <div style="font-weight:700;font-size:14px">${o.label}</div>
            <div style="color:var(--green);font-weight:800;font-size:14px">${fmt(o.komisyon)} oyligim</div>
          </div>
          <div style="display:flex;justify-content:space-between;font-size:11px;color:var(--muted)">
            <span>${o.savdo} ta savdo</span>
            <span>Savdo: ${fmt(o.jami)}</span>
          </div>
          <div class="progress-bar"><div class="progress-fill" style="width:${(o.jami/maxJ*100).toFixed(0)}%"></div></div>
        </div>`).join("")}
    </div>` : `<div class="card"><div class="empty">Hali statistika yo'q<br><span style="font-size:28px;display:block;margin-top:8px">📊</span></div></div>`}

    ${katlar.length > 0 ? `
    <div class="card">
      <div class="card-title">🥧 Kategoriya Bo'yicha</div>
      ${katlar.map((k, i) => `
        <div style="padding:10px 0;border-bottom:1px solid rgba(255,255,255,0.04)">
          <div style="display:flex;justify-content:space-between;margin-bottom:5px">
            <div style="font-weight:600;font-size:13px">${k.nom === "Plastik Derazalar" ? "🪟" : "🔧"} ${k.nom}</div>
            <div style="color:var(--green);font-weight:700;font-size:13px">${fmt(k.komisyon)} oyligim</div>
          </div>
          <div style="display:flex;justify-content:space-between;font-size:11px;color:var(--muted);margin-bottom:5px">
            <span>${k.soni} ta savdo</span>
            <span>${fmt(k.summa)}</span>
          </div>
          <div class="progress-bar"><div class="progress-fill" style="width:${(k.summa/maxKat*100).toFixed(0)}%;background:${i===0?"linear-gradient(90deg,#6366f1,#8b5cf6)":"linear-gradient(90deg,#0ea5e9,#38bdf8)"}"></div></div>
        </div>`).join("")}
    </div>` : ""}
  `;
}

// SOZLAMALAR
function renderSozlamalar() {
  return `
    <div class="card">
      <div class="card-title">⚙️ Sozlamalar</div>
      <label>Ismingiz</label>
      <input type="text" id="s-ism" value="${state.settings.ism}" placeholder="Ism" />
      <label>Oylik Foizi (%)</label>
      <input type="number" id="s-foyiz" value="${state.settings.foyiz}" placeholder="5" min="0.1" max="100" step="0.1" oninput="updateSample()" />
      <div style="font-size:12px;color:#4b5563;margin-bottom:12px">Hozirgi: ${state.settings.foyiz}%</div>
      <button class="btn" onclick="saqlash()">💾 Saqlash</button>

      <div style="margin-top:16px;background:rgba(99,102,241,0.07);border-radius:12px;padding:14px;border:1px solid rgba(99,102,241,0.18)">
        <div style="font-size:12px;font-weight:700;color:var(--muted);margin-bottom:10px;text-transform:uppercase;letter-spacing:0.5px">🧮 Oylik Hisoblash</div>
        ${[1000000,3000000,5000000,10000000,20000000].map(sum => `
          <div style="display:flex;justify-content:space-between;font-size:13px;padding:5px 0;border-bottom:1px solid rgba(255,255,255,0.04)">
            <span style="color:var(--sub)">${fmt(sum)}</span>
            <span style="color:var(--green);font-weight:700" id="sample-${sum}">→ ${fmt(Math.round(sum * state.settings.foyiz / 100))}</span>
          </div>`).join("")}
      </div>
    </div>

    <div class="card">
      <div class="card-title">📦 Mahsulot</div>
      <div style="font-size:13px;padding:5px 0 5px 12px;color:#cbd5e1">· Tavar</div>
    </div>

    <div class="card" style="text-align:center">
      <div style="font-size:11px;color:#4b5563;line-height:1.7">
        Ma'lumotlar qurilmangizda saqlanadi<br>
        <span style="color:var(--muted)">📱 AKFA Oylik v1.0</span>
      </div>
    </div>
  `;
}

function updateSample() {
  const f = parseFloat(document.getElementById("s-foyiz")?.value || state.settings.foyiz);
  if (isNaN(f)) return;
  [1000000,3000000,5000000,10000000,20000000].forEach(sum => {
    const el = document.getElementById(`sample-${sum}`);
    if (el) el.textContent = `→ ${fmt(Math.round(sum * f / 100))}`;
  });
}

function saqlash() {
  const ism = document.getElementById("s-ism").value.trim();
  const foyiz = parseFloat(document.getElementById("s-foyiz").value);
  if (!ism || isNaN(foyiz) || foyiz <= 0 || foyiz > 100) {
    showToast("⚠️ Ma'lumotlarni to'g'ri kiriting"); return;
  }
  state.settings = { ism, foyiz };
  save(); render(); showToast("✅ Sozlamalar saqlandi!");
}

// INIT
load();
render();
</script>

</body>
</html>
