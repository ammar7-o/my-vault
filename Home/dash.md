
```dataviewjs
// ============ AUTO-INSTALL STYLES + FONTAWESOME (no extra files needed) ============
if (!document.getElementById("dash-fa")) {
  const link = document.createElement("link");
  link.id = "dash-fa"; link.rel = "stylesheet";
  link.href = "https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css";
  document.head.appendChild(link);
}
document.getElementById("dash-css")?.remove();
const styleEl = document.createElement("style");
styleEl.id = "dash-css";
styleEl.textContent = `
/* ==========================================================
   MODERN DASHBOARD — Obsidian CSS snippet
   Save as: <vault>/.obsidian/snippets/dashboard.css
   Then: Settings → Appearance → CSS snippets → enable "dashboard"
   ========================================================== */

/* FontAwesome 6 (free) — loaded from CDN (needs internet) */

/* ---------- Theme tokens (edit these to re-colour everything) ---------- */
.dashboard {
  --d-accent: #7c5cff;
  --d-accent-2: #00d4ff;
  --d-accent-3: #ff5ca8;
  --d-ok: #2ecc71;
  --d-warn: #ffb347;
  --d-radius: 18px;
  --d-card: color-mix(in srgb, var(--background-secondary) 72%, transparent);
  --d-border: color-mix(in srgb, var(--text-normal) 10%, transparent);
  --d-shadow: 0 10px 30px rgba(0, 0, 0, .18);
  --file-line-width: 1200px;
}

/* ---------- Page layout ---------- */
.markdown-preview-view.dashboard .markdown-preview-sizer {
  max-width: 1200px !important;
  margin-inline: auto;
}
.dashboard .inline-title,
.dashboard .metadata-container { display: none; }

.dashboard h2 {
  display: flex;
  align-items: center;
  gap: .6rem;
  margin: 2.2rem 0 1rem;
  font-weight: 700;
  letter-spacing: .2px;
  border: none;
}
.dashboard h2 i {
  display: inline-grid;
  place-items: center;
  width: 2rem; height: 2rem;
  font-size: .95rem;
  border-radius: 10px;
  color: #fff;
  background: linear-gradient(135deg, var(--d-accent), var(--d-accent-2));
  box-shadow: 0 6px 16px color-mix(in srgb, var(--d-accent) 45%, transparent);
}
.dashboard hr { border: none; height: 1px; background: linear-gradient(90deg, transparent, var(--d-border), transparent); margin: 2rem 0; }

/* ---------- Entrance animation ---------- */
@keyframes d-rise { from { opacity: 0; transform: translateY(14px); } to { opacity: 1; transform: none; } }
@keyframes d-kenburns { from { transform: scale(1); } to { transform: scale(1.12) translate(-1.5%, -1%); } }
@keyframes d-float { 0%,100% { transform: translateY(0); } 50% { transform: translateY(-6px); } }
@keyframes d-pulse { 0%,100% { box-shadow: 0 0 0 0 color-mix(in srgb, var(--d-ok) 60%, transparent); } 70% { box-shadow: 0 0 0 10px transparent; } }
@keyframes d-spin-border { to { --d-angle: 360deg; } }
@property --d-angle { syntax: "<angle>"; initial-value: 0deg; inherits: false; }

.dash-grid > *, .dash-stats > *, .dash-links > *, .dash-projects > * {
  animation: d-rise .6s cubic-bezier(.2,.8,.2,1) both;
}
.dash-stats > *:nth-child(1), .dash-links > *:nth-child(1), .dash-projects > *:nth-child(1) { animation-delay: .05s; }
.dash-stats > *:nth-child(2), .dash-links > *:nth-child(2), .dash-projects > *:nth-child(2) { animation-delay: .12s; }
.dash-stats > *:nth-child(3), .dash-links > *:nth-child(3), .dash-projects > *:nth-child(3) { animation-delay: .19s; }
.dash-stats > *:nth-child(4), .dash-links > *:nth-child(4), .dash-projects > *:nth-child(4) { animation-delay: .26s; }
.dash-stats > *:nth-child(5), .dash-links > *:nth-child(5) { animation-delay: .33s; }
.dash-stats > *:nth-child(6), .dash-links > *:nth-child(6) { animation-delay: .40s; }

/* ---------- Hero banner ---------- */
.dash-hero {
  position: relative;
  min-height: 300px;
  border-radius: 26px;
  overflow: hidden;
  display: flex;
  align-items: flex-end;
  box-shadow: 0 20px 50px rgba(0,0,0,.35);
  isolation: isolate;
}
.dash-hero-bg {
  position: absolute; inset: 0;
  background-size: cover; background-position: center;
  animation: d-kenburns 30s ease-in-out infinite alternate;
  z-index: -2;
}
.dash-hero::before {
  content: ""; position: absolute; inset: 0; z-index: -1;
  background:
    linear-gradient(to top, rgba(8,8,20,.88) 0%, rgba(8,8,20,.35) 55%, rgba(8,8,20,.1) 100%),
    linear-gradient(120deg, color-mix(in srgb, var(--d-accent) 35%, transparent), transparent 60%);
}
.dash-hero-content {
  width: 100%;
  padding: 2rem 2.2rem;
  display: flex; justify-content: space-between; align-items: flex-end; gap: 1.5rem; flex-wrap: wrap;
  color: #fff;
}
.dash-hero-title { font-size: 2.3rem; font-weight: 800; line-height: 1.1; text-shadow: 0 4px 20px rgba(0,0,0,.5); }
.dash-hero-title i { margin-right: .6rem; color: var(--d-warn); animation: d-float 4s ease-in-out infinite; }
.dash-hero-sub { margin-top: .5rem; opacity: .85; font-size: 1rem; }
.dash-hero-quote { margin-top: .9rem; max-width: 560px; font-style: italic; opacity: .8; font-size: .92rem; }
.dash-hero-clock {
  text-align: right;
  padding: .9rem 1.4rem;
  border-radius: 16px;
  background: rgba(255,255,255,.12);
  backdrop-filter: blur(14px) saturate(160%);
  -webkit-backdrop-filter: blur(14px) saturate(160%);
  border: 1px solid rgba(255,255,255,.22);
}
.dash-hero-clock .time { font-size: 2.2rem; font-weight: 700; font-variant-numeric: tabular-nums; letter-spacing: 1px; }
.dash-hero-clock .date { font-size: .85rem; opacity: .8; }

/* ---------- Stat cards ---------- */
.dash-stats {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(170px, 1fr));
  gap: 1rem;
}
.dash-stat {
  position: relative;
  padding: 1.2rem 1.2rem 1.1rem;
  border-radius: var(--d-radius);
  background: var(--d-card);
  border: 1px solid var(--d-border);
  backdrop-filter: blur(10px);
  box-shadow: var(--d-shadow);
  overflow: hidden;
  transition: transform .3s cubic-bezier(.2,.8,.2,1), box-shadow .3s;
}
.dash-stat::after {                /* glow blob */
  content: ""; position: absolute; width: 120px; height: 120px; right: -35px; top: -35px;
  background: radial-gradient(circle, var(--c, var(--d-accent)) 0%, transparent 70%);
  opacity: .35; transition: opacity .3s, transform .4s;
}
.dash-stat:hover { transform: translateY(-6px); box-shadow: 0 18px 40px rgba(0,0,0,.28); }
.dash-stat:hover::after { opacity: .7; transform: scale(1.3); }
.dash-stat .icon {
  display: grid; place-items: center; width: 2.6rem; height: 2.6rem;
  border-radius: 13px; color: #fff; font-size: 1.1rem; margin-bottom: .8rem;
  background: linear-gradient(135deg, var(--c, var(--d-accent)), color-mix(in srgb, var(--c, var(--d-accent)) 50%, #fff));
}
.dash-stat .num { font-size: 2rem; font-weight: 800; line-height: 1; font-variant-numeric: tabular-nums; }
.dash-stat .lbl { margin-top: .3rem; font-size: .8rem; text-transform: uppercase; letter-spacing: 1px; color: var(--text-muted); }

/* completion ring */
.dash-ring {
  --p: 0;
  width: 78px; height: 78px; border-radius: 50%;
  display: grid; place-items: center;
  background: conic-gradient(var(--d-ok) calc(var(--p) * 1%), color-mix(in srgb, var(--text-normal) 12%, transparent) 0);
  -webkit-mask: radial-gradient(farthest-side, transparent 68%, #000 70%);
          mask: radial-gradient(farthest-side, transparent 68%, #000 70%);
}
.dash-ring-wrap { position: relative; width: 78px; height: 78px; margin-bottom: .4rem; }
.dash-ring-wrap span { position: absolute; inset: 0; display: grid; place-items: center; font-weight: 800; font-size: 1rem; }

/* ---------- Quick links ---------- */
.dash-links { display: grid; grid-template-columns: repeat(auto-fit, minmax(150px, 1fr)); gap: .9rem; }
.dash-links a.internal-link {
  position: relative;
  display: flex; flex-direction: column; align-items: center; gap: .6rem;
  padding: 1.2rem .8rem;
  border-radius: var(--d-radius);
  text-decoration: none !important;
  color: var(--text-normal);
  background: var(--d-card);
  border: 1px solid var(--d-border);
  font-weight: 600;
  overflow: hidden;
  transition: transform .25s, color .25s, border-color .25s;
}
.dash-links a.internal-link i { font-size: 1.6rem; color: var(--c, var(--d-accent)); transition: transform .35s cubic-bezier(.3,1.6,.5,1), color .25s; }
.dash-links a.internal-link::before {
  content: ""; position: absolute; inset: 0; z-index: 0; opacity: 0;
  background: linear-gradient(135deg, var(--c, var(--d-accent)), color-mix(in srgb, var(--c, var(--d-accent)) 40%, var(--d-accent-2)));
  transition: opacity .3s;
}
.dash-links a.internal-link > * { position: relative; z-index: 1; }
.dash-links a.internal-link:hover { transform: translateY(-5px) scale(1.02); color: #fff; border-color: transparent; }
.dash-links a.internal-link:hover::before { opacity: 1; }
.dash-links a.internal-link:hover i { color: #fff; transform: scale(1.35) rotate(-8deg); }

/* ---------- Panels ---------- */
.dash-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(340px, 1fr)); gap: 1.1rem; }
.dash-panel {
  padding: 1.2rem 1.3rem;
  border-radius: var(--d-radius);
  background: var(--d-card);
  border: 1px solid var(--d-border);
  box-shadow: var(--d-shadow);
  backdrop-filter: blur(10px);
}
.dash-panel-title { display: flex; align-items: center; gap: .6rem; font-weight: 700; margin-bottom: .8rem; }
.dash-panel-title i { color: var(--d-accent); }
.dash-panel-title .count {
  margin-left: auto; font-size: .75rem; padding: .1rem .6rem; border-radius: 99px;
  background: color-mix(in srgb, var(--d-accent) 18%, transparent); color: var(--d-accent);
}
.dash-list { list-style: none; margin: 0; padding: 0; }
.dash-list li {
  display: flex; align-items: center; gap: .7rem;
  padding: .55rem .6rem; border-radius: 10px;
  transition: background .2s, transform .2s;
}
.dash-list li:hover { background: color-mix(in srgb, var(--d-accent) 12%, transparent); transform: translateX(4px); }
.dash-list li i { width: 1.1rem; text-align: center; color: var(--text-faint); }
.dash-list li:hover i { color: var(--d-accent); }
.dash-list li .meta { margin-left: auto; font-size: .75rem; color: var(--text-faint); white-space: nowrap; }
.dash-list li .src { font-size: .72rem; color: var(--text-faint); display: block; }
.dash-empty { padding: 1.2rem; text-align: center; color: var(--text-faint); }
.dash-empty i { display: block; font-size: 1.8rem; margin-bottom: .5rem; opacity: .6; }

/* ---------- Tag cloud ---------- */
.dash-tags { display: flex; flex-wrap: wrap; gap: .5rem; }
.dash-tags a.tag {
  padding: .25rem .8rem; border-radius: 99px; text-decoration: none;
  background: color-mix(in srgb, var(--d-accent) 14%, transparent);
  border: 1px solid color-mix(in srgb, var(--d-accent) 30%, transparent);
  color: var(--text-normal); transition: all .25s;
}
.dash-tags a.tag:hover { background: var(--d-accent); color: #fff; transform: translateY(-2px) rotate(-2deg); }
.dash-tags a.tag small { opacity: .6; margin-left: .3rem; }

/* ---------- Project cards ---------- */
.dash-projects { display: grid; grid-template-columns: repeat(auto-fill, minmax(260px, 1fr)); gap: 1.1rem; }
.dash-project {
  position: relative; border-radius: var(--d-radius); overflow: hidden;
  background: var(--d-card); border: 1px solid var(--d-border); box-shadow: var(--d-shadow);
  transition: transform .35s cubic-bezier(.2,.8,.2,1), box-shadow .35s;
}
.dash-project:hover { transform: translateY(-8px) rotateX(2deg); box-shadow: 0 24px 50px rgba(0,0,0,.35); }
.dash-project .cover { height: 130px; background-size: cover; background-position: center; position: relative; overflow: hidden; }
.dash-project .cover-img { position: absolute; inset: 0; background-size: cover; background-position: center; transition: transform .6s; }
.dash-project:hover .cover-img { transform: scale(1.12); }
.dash-project .cover::after { content: ""; position: absolute; inset: 0; background: linear-gradient(to top, rgba(0,0,0,.55), transparent 60%); }
.dash-project .status {
  position: absolute; top: .7rem; right: .7rem; z-index: 2;
  padding: .15rem .7rem; border-radius: 99px; font-size: .72rem; font-weight: 700; color: #fff;
  background: rgba(255,255,255,.2); backdrop-filter: blur(8px); border: 1px solid rgba(255,255,255,.35);
}
.dash-project .body { padding: 1rem 1.1rem 1.15rem; }
.dash-project .name { font-weight: 700; font-size: 1.05rem; margin-bottom: .6rem; }
.dash-project .name a { text-decoration: none; }
.dash-project .row { display: flex; justify-content: space-between; font-size: .78rem; color: var(--text-muted); margin-top: .5rem; }
.dash-bar { height: 8px; border-radius: 99px; background: color-mix(in srgb, var(--text-normal) 10%, transparent); overflow: hidden; }
.dash-bar > span {
  display: block; height: 100%; border-radius: inherit;
  background: linear-gradient(90deg, var(--d-accent), var(--d-accent-2), var(--d-accent-3));
  background-size: 200% 100%; animation: d-shimmer 3s linear infinite;
}
@keyframes d-shimmer { to { background-position: -200% 0; } }

/* ---------- Activity heatmap ---------- */
.dash-heat { display: grid; grid-template-rows: repeat(7, 1fr); grid-auto-flow: column; gap: 5px; overflow-x: auto; padding-bottom: .3rem; }
.dash-heat .cell {
  width: 100%; min-width: 14px; aspect-ratio: 1; border-radius: 4px;
  background: color-mix(in srgb, var(--text-normal) 8%, transparent);
  transition: transform .2s, box-shadow .2s;
}
.dash-heat .cell:hover { transform: scale(1.5); z-index: 5; box-shadow: 0 0 10px var(--d-accent); }
.dash-heat .cell.l1 { background: color-mix(in srgb, var(--d-accent) 30%, transparent); }
.dash-heat .cell.l2 { background: color-mix(in srgb, var(--d-accent) 55%, transparent); }
.dash-heat .cell.l3 { background: color-mix(in srgb, var(--d-accent) 80%, transparent); }
.dash-heat .cell.l4 { background: var(--d-accent-2); box-shadow: 0 0 8px var(--d-accent-2); }
.dash-heat .cell.future { visibility: hidden; }
.dash-legend { display: flex; align-items: center; gap: 4px; justify-content: flex-end; font-size: .72rem; color: var(--text-faint); margin-top: .6rem; }
.dash-legend .cell { width: 12px; height: 12px; border-radius: 3px; }

/* ---------- Glass wrapper for native dataview/mermaid blocks ---------- */
.dashboard .block-language-dataview table,
.dashboard .block-language-dataviewjs .mermaid { border-radius: var(--d-radius); }
.dashboard .block-language-dataview table { overflow: hidden; box-shadow: var(--d-shadow); }
.dashboard .block-language-dataview th { background: color-mix(in srgb, var(--d-accent) 15%, transparent); }
.dashboard .block-language-dataview tr { transition: background .2s; }
.dashboard .block-language-dataview tbody tr:hover { background: color-mix(in srgb, var(--d-accent) 10%, transparent); }
.dashboard .mermaid {
  padding: 1rem; border-radius: var(--d-radius);
  background: var(--d-card); border: 1px solid var(--d-border); box-shadow: var(--d-shadow);
}
.dashboard .callout {
  border-radius: var(--d-radius); border: 1px solid var(--d-border);
  backdrop-filter: blur(10px); box-shadow: var(--d-shadow);
}

/* ---------- Animated gradient border helper (use class "dash-glow") ---------- */
.dash-glow { position: relative; }
.dash-glow::before {
  content: ""; position: absolute; inset: -2px; z-index: -1; border-radius: calc(var(--d-radius) + 2px);
  background: conic-gradient(from var(--d-angle), var(--d-accent), var(--d-accent-2), var(--d-accent-3), var(--d-accent));
  animation: d-spin-border 6s linear infinite; filter: blur(6px); opacity: .7;
}

/* ---------- Mobile ---------- */
@media (max-width: 600px) {
  .dash-hero { min-height: 240px; }
  .dash-hero-title { font-size: 1.6rem; }
  .dash-hero-content { padding: 1.3rem; }
  .dash-hero-clock { text-align: left; }
}

/* Respect reduced-motion preferences */
@media (prefers-reduced-motion: reduce) {
  .dashboard * { animation: none !important; transition: none !important; }
}
`;
document.head.appendChild(styleEl);
// ====================================================================================

// ===================== CONFIG — edit me =====================
const CONFIG = {
  name: "Ammar",
  banner: "https://images.unsplash.com/photo-1519681393784-d120267933ba?auto=format&fit=crop&w=1600&q=80",
  quotes: [
    "Small steps every day build big things.",
    "Write it down. Your future self will thank you.",
    "Connected ideas are the seeds of insight.",
    "Done is better than perfect.",
    "Clarity comes from action, not thought.",
    "Make something today you'd be proud of."
  ]
};
// ============================================================

const h = new Date().getHours();
const greet = h < 5 ? "Good night" : h < 12 ? "Good morning" : h < 18 ? "Good afternoon" : "Good evening";
const icon  = h < 6 ? "fa-moon" : h < 18 ? "fa-sun" : "fa-cloud-moon";
const dayOfYear = Math.floor((new Date() - new Date(new Date().getFullYear(), 0, 0)) / 864e5);
const quote = CONFIG.quotes[dayOfYear % CONFIG.quotes.length];

const root = dv.container.createDiv({ cls: "dash-hero" });
root.innerHTML = `
  <div class="dash-hero-bg" style="background-image:url('${CONFIG.banner}')"></div>
  <div class="dash-hero-content">
    <div>
      <div class="dash-hero-title"><i class="fa-solid ${icon}"></i>${greet}, ${CONFIG.name}</div>
      <div class="dash-hero-sub"><i class="fa-regular fa-calendar"></i> Week ${window.moment().isoWeek()} · Day ${dayOfYear} of the year</div>
      <div class="dash-hero-quote"><i class="fa-solid fa-quote-left"></i> ${quote}</div>
    </div>
    <div class="dash-hero-clock">
      <div class="time">--:--:--</div>
      <div class="date">${window.moment().format("dddd, D MMMM YYYY")}</div>
    </div>
  </div>`;

// live clock (stops itself when the note is closed / re-rendered)
const timeEl = root.querySelector(".time");
const tick = () => {
  if (!timeEl.isConnected) return clearInterval(timer);
  timeEl.textContent = window.moment().format("HH:mm:ss");
};
const timer = setInterval(tick, 1000);
tick();
```

## <i class="fa-solid fa-chart-simple"></i> Vault Overview

```dataviewjs
const pages = dv.pages('""');
const tasks = pages.file.tasks;
const open = tasks.where(t => !t.completed).length;
const done = tasks.where(t => t.completed).length;
const total = open + done;
const pct = total ? Math.round(done / total * 100) : 0;
const links = pages.file.outlinks.length;
const tags = new Set(pages.file.etags.array().flat()).size;

const cards = [
  { icon: "fa-file-lines",   label: "Notes",       value: pages.length, color: "#7c5cff" },
  { icon: "fa-list-check",   label: "Open tasks",  value: open,         color: "#ffb347" },
  { icon: "fa-circle-check", label: "Completed",   value: done,         color: "#2ecc71" },
  { icon: "fa-link",         label: "Links",       value: links,        color: "#00d4ff" },
  { icon: "fa-hashtag",      label: "Tags",        value: tags,         color: "#ff5ca8" },
];

const root = dv.container.createDiv({ cls: "dash-stats" });
root.innerHTML = cards.map(c => `
  <div class="dash-stat" style="--c:${c.color}">
    <div class="icon"><i class="fa-solid ${c.icon}"></i></div>
    <div class="num" data-count="${c.value}">0</div>
    <div class="lbl">${c.label}</div>
  </div>`).join("") + `
  <div class="dash-stat" style="--c:#2ecc71">
    <div class="dash-ring-wrap"><div class="dash-ring" style="--p:${pct}"></div><span>${pct}%</span></div>
    <div class="lbl">Task completion</div>
  </div>`;

// count-up animation
root.querySelectorAll("[data-count]").forEach(el => {
  const to = +el.dataset.count; let start = null;
  const step = t => {
    start ??= t;
    const k = Math.min((t - start) / 900, 1);
    el.textContent = Math.round(to * (1 - Math.pow(1 - k, 3))).toLocaleString();
    if (k < 1) requestAnimationFrame(step);
  };
  requestAnimationFrame(step);
});
```

## <i class="fa-solid fa-bolt"></i> Quick Actions

<div class="dash-links"> <a class="internal-link" data-href="Inbox" href="Inbox" style="--c:#7c5cff"><i class="fa-solid fa-inbox"></i><span>Inbox</span></a> <a class="internal-link" data-href="Projects" href="Projects" style="--c:#00d4ff"><i class="fa-solid fa-rocket"></i><span>Projects</span></a> <a class="internal-link" data-href="Journal" href="Journal" style="--c:#ff5ca8"><i class="fa-solid fa-book-open"></i><span>Journal</span></a> <a class="internal-link" data-href="Ideas" href="Ideas" style="--c:#ffb347"><i class="fa-solid fa-lightbulb"></i><span>Ideas</span></a> <a class="internal-link" data-href="Resources" href="Resources" style="--c:#2ecc71"><i class="fa-solid fa-bookmark"></i><span>Resources</span></a> <a class="internal-link" data-href="Archive" href="Archive" style="--c:#8e9aaf"><i class="fa-solid fa-box-archive"></i><span>Archive</span></a> </div>

> [!tip] Tip Links above point to notes named _Inbox, Projects, Journal…_ — rename them to match your own vault (Ctrl/Cmd+E to edit this note).

## <i class="fa-solid fa-table-columns"></i> At a Glance

```dataviewjs
const esc = s => String(s).replace(/&/g, "&amp;").replace(/</g, "&lt;");
const link = (path, text) => `<a class="internal-link" data-href="${esc(path)}" href="${esc(path)}">${esc(text)}</a>`;
const pages = dv.pages('""');

// ---- Recently modified ----
const recent = pages.sort(p => p.file.mtime, "desc").slice(0, 8).array();
const recentHTML = recent.map(p => `
  <li><i class="fa-regular fa-file-lines"></i>
      <span>${link(p.file.path, p.file.name)}<span class="src">${esc(p.file.folder || "Root")}</span></span>
      <span class="meta">${p.file.mtime.toRelative()}</span></li>`).join("");

// ---- Open tasks ----
const openTasks = pages.file.tasks.where(t => !t.completed).array().slice(0, 8);
const taskHTML = openTasks.length ? openTasks.map(t => `
  <li><i class="fa-regular fa-circle"></i>
      <span>${esc(t.text)}<span class="src">${link(t.path, t.path.split("/").pop().replace(".md", ""))}</span></span></li>`).join("")
  : `<div class="dash-empty"><i class="fa-solid fa-champagne-glasses"></i>No open tasks — enjoy the calm!</div>`;

// ---- Tags ----
const tagCounts = {};
pages.file.etags.array().flat().forEach(t => tagCounts[t] = (tagCounts[t] || 0) + 1);
const tagHTML = Object.entries(tagCounts).sort((a, b) => b[1] - a[1]).slice(0, 16)
  .map(([t, n]) => `<a class="tag" href="${t}">${esc(t)}<small>${n}</small></a>`).join("")
  || `<div class="dash-empty"><i class="fa-solid fa-tags"></i>Add #tags to your notes and they appear here.</div>`;

const root = dv.container.createDiv({ cls: "dash-grid" });
root.innerHTML = `
  <div class="dash-panel">
    <div class="dash-panel-title"><i class="fa-solid fa-clock-rotate-left"></i> Recently modified <span class="count">${recent.length}</span></div>
    <ul class="dash-list">${recentHTML}</ul>
  </div>
  <div class="dash-panel">
    <div class="dash-panel-title"><i class="fa-solid fa-list-check"></i> Open tasks <span class="count">${openTasks.length}</span></div>
    <ul class="dash-list">${taskHTML}</ul>
  </div>
  <div class="dash-panel">
    <div class="dash-panel-title"><i class="fa-solid fa-tags"></i> Top tags</div>
    <div class="dash-tags">${tagHTML}</div>
  </div>`;
```

## <i class="fa-solid fa-diagram-project"></i> Projects

> [!info] How it works Notes inside a `Projects` folder with `status`, `progress` (0–100), `due`, `start` and `cover` (image URL) in their frontmatter show up as cards below.

```dataviewjs
const esc = s => String(s).replace(/&/g, "&amp;").replace(/</g, "&lt;");
const fallbackCovers = [
  "https://images.unsplash.com/photo-1498050108023-c5249f4df085?auto=format&fit=crop&w=800&q=70",
  "https://images.unsplash.com/photo-1451187580459-43490279c0fa?auto=format&fit=crop&w=800&q=70",
  "https://images.unsplash.com/photo-1518770660439-4636190af475?auto=format&fit=crop&w=800&q=70",
  "https://images.unsplash.com/photo-1470071459604-3b5ec3a7fe05?auto=format&fit=crop&w=800&q=70"
];
const statusColor = { active: "#2ecc71", planning: "#ffb347", paused: "#8e9aaf", done: "#00d4ff" };

const projects = dv.pages('"Projects"').where(p => p.status).array();
const root = dv.container.createDiv({ cls: "dash-projects" });

if (!projects.length) {
  root.innerHTML = `<div class="dash-panel dash-empty" style="grid-column:1/-1">
    <i class="fa-solid fa-folder-plus"></i>
    No projects yet. Create a note in <b>Projects/</b> with frontmatter:<br>
    <code>status: active · progress: 40 · due: 2026-12-31 · cover: https://...</code></div>`;
} else {
  root.innerHTML = projects.map((p, i) => {
    const prog = Math.max(0, Math.min(100, Number(p.progress ?? 0)));
    const st = String(p.status).toLowerCase();
    const cover = p.cover || fallbackCovers[i % fallbackCovers.length];
    const due = p.due ? dv.date(p.due).toFormat("dd LLL yyyy") : "—";
    return `
    <div class="dash-project">
      <div class="cover"><div class="cover-img" style="background-image:url('${esc(cover)}')"></div>
        <span class="status" style="background:${statusColor[st] || "#7c5cff"}99">${esc(p.status)}</span></div>
      <div class="body">
        <div class="name"><a class="internal-link" data-href="${esc(p.file.path)}" href="${esc(p.file.path)}">${esc(p.file.name)}</a></div>
        <div class="dash-bar"><span style="width:${prog}%"></span></div>
        <div class="row"><span><i class="fa-solid fa-gauge-high"></i> ${prog}%</span><span><i class="fa-regular fa-calendar-check"></i> ${due}</span></div>
      </div>
    </div>`;
  }).join("");
}
```

## <i class="fa-solid fa-fire"></i> Activity

```dataviewjs
const WEEKS = 20;
const pages = dv.pages('""');
const counts = {};
pages.forEach(p => {
  [p.file.cday, p.file.mday].forEach(d => {
    const k = d.toFormat("yyyy-LL-dd");
    counts[k] = (counts[k] || 0) + 1;
  });
});

const m = window.moment;
const start = m().startOf("isoWeek").subtract(WEEKS - 1, "weeks");
const todayKey = m().format("YYYY-MM-DD");
let cells = "", total = 0;
for (let i = 0; i < WEEKS * 7; i++) {
  const d = start.clone().add(i, "days");
  const k = d.format("YYYY-MM-DD");
  const n = counts[k] || 0;
  total += n;
  const lvl = n === 0 ? 0 : n < 2 ? 1 : n < 4 ? 2 : n < 7 ? 3 : 4;
  const future = k > todayKey ? " future" : "";
  cells += `<div class="cell l${lvl}${future}" title="${d.format("ddd, D MMM YYYY")} — ${n} edits"></div>`;
}

const root = dv.container.createDiv({ cls: "dash-panel" });
root.innerHTML = `
  <div class="dash-panel-title"><i class="fa-solid fa-calendar-days"></i> Last ${WEEKS} weeks <span class="count">${total} edits</span></div>
  <div class="dash-heat">${cells}</div>
  <div class="dash-legend">Less
    <div class="cell"></div><div class="cell l1"></div><div class="cell l2"></div><div class="cell l3"></div><div class="cell l4"></div> More</div>`;
```

## <i class="fa-solid fa-chart-pie"></i> Diagrams

### Notes by folder (live)

```dataviewjs
const pages = dv.pages('""');
const byFolder = {};
pages.forEach(p => {
  const f = p.file.folder.split("/")[0] || "Root";
  byFolder[f] = (byFolder[f] || 0) + 1;
});
const rows = Object.entries(byFolder).map(([k, v]) => `    "${k.replace(/"/g, "")}" : ${v}`).join("\n");
const fence = "`".repeat(3);
dv.paragraph(`${fence}mermaid\npie showData\n    title Notes by top-level folder\n${rows}\n${fence}`);
```

### Project timeline (live)

```dataviewjs
const fence = "`".repeat(3);
const projects = dv.pages('"Projects"').where(p => p.start && p.due).array();
let body;
if (projects.length) {
  body = projects.map((p, i) => {
    const s = dv.date(p.start).toFormat("yyyy-LL-dd");
    const e = dv.date(p.due).toFormat("yyyy-LL-dd");
    const tag = String(p.status).toLowerCase() === "done" ? "done" : "active";
    return `    ${p.file.name.replace(/[:#]/g, "")} :${tag}, p${i}, ${s}, ${e}`;
  }).join("\n");
} else {
  // sample data shown until you add `start` + `due` to your projects
  body = `    Research :done, a1, 2026-11-01, 2026-11-15
    Build prototype :active, a2, 2026-11-16, 2026-12-20
    Launch : a3, 2026-12-21, 2027-01-10`;
}
dv.paragraph(`${fence}mermaid\ngantt\n    title Project timeline\n    dateFormat YYYY-MM-DD\n    section Projects\n${body}\n${fence}`);
```

### Knowledge workflow

```mermaid
flowchart LR
    A([<i class="fa fa-inbox"></i> Capture]) --> B[Organize]
    B --> C{Useful?}
    C -- Yes --> D[Connect notes]
    C -- No --> X[(Archive)]
    D --> E[Create / Write]
    E --> F[[Publish & Share]]
    F --> G((Review))
    G -.-> A

    classDef start fill:#7c5cff,stroke:#5b3fe0,color:#fff;
    classDef end1 fill:#00d4ff,stroke:#00a6c9,color:#003;
    classDef muted fill:#8e9aaf,stroke:#6b7690,color:#fff;
    class A,B start
    class E,F,G end1
    class X muted
```

### Second-brain map

```mermaid
mindmap
  root((Second Brain))
    Capture
      Inbox
      Web clipper
      Voice notes
    Organize
      Projects
      Areas
      Resources
      Archive
    Connect
      Links
      Tags
      Graph view
    Create
      Writing
      Code
      Design
```

## <i class="fa-solid fa-database"></i> Native Dataview Queries

> [!example]- Recently modified notes (table)
> 
> ```dataview
> TABLE WITHOUT ID
>   file.link AS "Note",
>   file.folder AS "Folder",
>   dateformat(file.mtime, "dd MMM, HH:mm") AS "Modified"
> FROM ""
> SORT file.mtime DESC
> LIMIT 10
> ```

> [!todo]- All open tasks grouped by note
> 
> ```dataview
> TASK
> WHERE !completed
> GROUP BY file.link
> LIMIT 20
> ```

> [!success]- Recently created notes (list)
> 
> ```dataview
> LIST file.ctime
> FROM ""
> SORT file.ctime DESC
> LIMIT 8
> ```

---

<center><small><i class="fa-solid fa-heart" style="color:#ff5ca8"></i> Built with Dataview · Mermaid · FontAwesome</small></center>