```dataviewjs
/* ═══════════════════════════════════════════════════════════════════════
   AMMAR'S VAULT — live dashboard (DataviewJS)
   Everything below is computed from your notes each time this page opens.
   ═══════════════════════════════════════════════════════════════════════ */

const ROOT = dv.container;
ROOT.classList.add("vault-dash");

/* ── tiny helpers ─────────────────────────────────────────────────────── */
const esc  = (s) => String(s ?? "").replace(/&/g, "&amp;").replace(/</g, "&lt;").replace(/>/g, "&gt;");
const escA = (s) => esc(s).replace(/"/g, "&quot;");
const num  = (n) => Number(n || 0).toLocaleString("en-US");
const pct  = (n) => Math.max(4, Math.min(100, n));

const noteLink = (path, text, cls = "") =>
  `<a class="internal-link vd-link ${cls}" data-href="${escA(path)}" href="${escA(path)}" dir="auto">${esc(text)}</a>`;

const searchHref = (query) => `obsidian://search?query=${encodeURIComponent(query)}`;

/* ── icons: Font Awesome from the internet, with Obsidian fallback ────── */
const FA = {
  sparkles: "wand-magic-sparkles", "file-text": "file-lines", type: "font",
  "check-square": "square-check", clock: "clock", "graduation-cap": "graduation-cap",
  library: "layer-group", folder: "folder", inbox: "inbox", hash: "hashtag",
  map: "map", activity: "chart-line", "book-open": "book-open", user: "user",
  "pen-tool": "pen-to-square", database: "database", layout: "th-large",
  "arrow-up-right": "arrow-up-right-from-square", check: "check",
  calendar: "calendar-days", link: "link",
};
const FA_URL = "https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.2/css/all.min.css";

const icon = (name, cls = "vd-ic") => {
  const fa = FA[name] || "circle";
  return `<span class="${cls}" data-icon="${escA(name)}" data-fa="${fa}" aria-hidden="true"><i class="fa-solid fa-${fa}"></i></span>`;
};

const loadFA = async () => {
  try {
    if (!document.getElementById("vd-fa-css")) {
      const link = document.createElement("link");
      link.id = "vd-fa-css";
      link.rel = "stylesheet";
      link.href = FA_URL;
      const done = new Promise((resolve) => {
        link.addEventListener("load", () => resolve(true), { once: true });
        link.addEventListener("error", () => resolve(false), { once: true });
      });
      document.head.appendChild(link);
      await Promise.race([done, new Promise((r) => setTimeout(() => r(false), 1800))]);
    }
    if (document.fonts?.load) {
      try {
        await Promise.race([
          document.fonts.load('900 16px "Font Awesome 6 Free"', "\uf00c"),
          new Promise((r) => setTimeout(r, 1200)),
        ]);
      } catch (e) { /* fall through to the check below */ }
    }
    const probe = document.createElement("i");
    probe.className = "fa-solid fa-check";
    probe.style.cssText = "position:absolute;left:-9999px;visibility:hidden";
    (document.body || document.head).appendChild(probe);
    const content = getComputedStyle(probe, "::before").content;
    probe.remove();
    const cssOK = !!content && content !== "none" && content !== "normal" && content !== '\"\"';
    const fontOK = !document.fonts?.check
      ? true
      : document.fonts.check('900 16px "Font Awesome 6 Free"', "\uf00c");
    return cssOK && fontOK;
  } catch (e) { return false; }
};
const FA_OK = window.__vdFAok === true ? true : await loadFA().then((ok) => {
  if (ok) window.__vdFAok = true;
  return ok;
});

const ago = (dt) => {
  try { return dt.toRelative() || ""; } catch (e) { return ""; }
};

const card = (mod, iconName, title, badge, body) => `
  <section class="vd-card vd-card--${mod}">
    <header class="vd-card-head">
      ${icon(iconName)}
      <h3>${title}</h3>
      ${badge ? `<span class="vd-badge"${mod === "tasks" ? ' data-count="tasks"' : ""}>${badge}</span>` : ""}
    </header>
    <div class="vd-card-body">${body}</div>
  </section>`;

/* ── theme ────────────────────────────────────────────────────────────── */
const CSS = `
.vault-dash{--vd-card:var(--background-secondary);--vd-line:var(--background-modifier-border);
  font-size:14px;line-height:1.5;color:var(--text-normal);margin:0}
.vault-dash *{box-sizing:border-box}
.vault-dash a{text-decoration:none}

/* icons (Font Awesome first, Obsidian SVG as fallback) */
.vault-dash .vd-ic{display:inline-flex;align-items:center;justify-content:center;line-height:1}
.vault-dash .vd-ic i{font-style:normal;line-height:1}
.vault-dash .vd-stat .vd-ic i,.vault-dash .vd-area .vd-ic i{font-size:16px}
.vault-dash .vd-card-head .vd-ic i{font-size:14px}
.vault-dash .vd-eyebrow .vd-ic,.vault-dash .vd-pill .vd-ic{width:13px;height:13px}
.vault-dash .vd-eyebrow .vd-ic i,.vault-dash .vd-pill .vd-ic i{font-size:12px}
.vault-dash .vd-area .vd-area-arrow i{font-size:11px}
.vault-dash .vd-check .vd-ic{width:11px;height:11px}
.vault-dash .vd-check .vd-ic i{font-size:10px}

/* hero */
.vault-dash .vd-hero{position:relative;overflow:hidden;display:flex;align-items:center;justify-content:space-between;
  gap:24px;border-radius:22px;padding:26px 28px;margin-bottom:14px;color:#fff;
  background:radial-gradient(900px 320px at 108% -50%,rgba(255,255,255,.26),transparent 62%),
             linear-gradient(135deg,#4f46e5 0%,#7c3aed 48%,#db2777 100%);
  box-shadow:0 18px 40px -24px rgba(79,70,229,.8)}
.vault-dash .vd-hero-orb{position:absolute;border-radius:50%;background:rgba(255,255,255,.13);pointer-events:none}
.vault-dash .vd-orb1{width:220px;height:220px;top:-120px;right:12%}
.vault-dash .vd-orb2{width:150px;height:150px;bottom:-90px;left:34%;background:rgba(255,255,255,.08)}
.vault-dash .vd-hero-body{position:relative;z-index:1;min-width:0}
.vault-dash .vd-eyebrow{display:flex;align-items:center;gap:7px;font-size:11px;letter-spacing:.13em;
  text-transform:uppercase;color:rgba(255,255,255,.82);margin:0}
.vault-dash .vd-eyebrow svg{width:13px;height:13px}
.vault-dash .vd-hero h1{margin:7px 0 4px;padding:0;border:0;font-size:clamp(24px,3vw,32px);
  font-weight:700;letter-spacing:-.02em;line-height:1.15;color:#fff;background:none}
.vault-dash .vd-hero p{margin:0;max-width:560px;font-size:13.5px;color:rgba(255,255,255,.84)}
.vault-dash .vd-pills{display:flex;flex-wrap:wrap;gap:8px;margin-top:16px}
.vault-dash .vd-pill{display:inline-flex;align-items:center;gap:6px;padding:5px 11px;border-radius:999px;
  background:rgba(255,255,255,.16);border:1px solid rgba(255,255,255,.24);font-size:12px;font-weight:500;
  color:#fff;backdrop-filter:blur(4px)}
.vault-dash .vd-pill svg{width:13px;height:13px;opacity:.9}
.vault-dash .vd-cal{position:relative;z-index:1;flex:0 0 auto;text-align:center;min-width:96px;
  padding:12px 18px;border-radius:18px;background:rgba(255,255,255,.14);
  border:1px solid rgba(255,255,255,.26);backdrop-filter:blur(6px)}
.vault-dash .vd-cal-wd{display:block;font-size:10px;letter-spacing:.16em;text-transform:uppercase;opacity:.85}
.vault-dash .vd-cal b{display:block;font-size:34px;line-height:1.05;font-weight:700;margin:2px 0;color:#fff}
.vault-dash .vd-cal-my{display:block;font-size:10.5px;opacity:.85}

/* stat tiles */
.vault-dash .vd-stats{display:grid;grid-template-columns:repeat(auto-fit,minmax(min(150px,100%),1fr));
  gap:10px;margin-bottom:14px}
.vault-dash .vd-stat{display:flex;align-items:center;gap:11px;padding:12px 14px;border-radius:14px;
  background:var(--vd-card);border:1px solid var(--vd-line)}
.vault-dash .vd-stat .vd-ic{width:32px;height:32px;border-radius:9px;display:inline-flex;flex:0 0 auto;
  align-items:center;justify-content:center;background:rgba(127,127,127,.10);color:var(--c)}
.vault-dash .vd-stat .vd-ic svg{width:16px;height:16px}
.vault-dash .vd-stat b{display:block;font-size:20px;line-height:1.15;font-weight:650;
  letter-spacing:-.01em;font-variant-numeric:tabular-nums;color:var(--text-normal)}
.vault-dash .vd-lab{font-size:10.5px;text-transform:uppercase;letter-spacing:.08em;color:var(--text-muted)}

/* cards */
.vault-dash .vd-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(min(320px,100%),1fr));
  gap:12px;align-items:start}
.vault-dash .vd-card{background:var(--vd-card);border:1px solid var(--vd-line);border-radius:16px;
  padding:14px 16px 10px;min-width:0;transition:border-color .15s,box-shadow .15s}
.vault-dash .vd-card:hover{border-color:var(--background-modifier-border-hover);
  box-shadow:0 12px 26px -26px rgba(0,0,0,.7)}
.vault-dash .vd-card--wide{grid-column:1/-1}
.vault-dash .vd-card-head{display:flex;align-items:center;gap:8px;margin-bottom:9px}
.vault-dash .vd-card-head .vd-ic{width:26px;height:26px;border-radius:8px;display:inline-flex;flex:0 0 auto;
  align-items:center;justify-content:center;background:var(--background-modifier-hover)}
.vault-dash .vd-card-head .vd-ic svg{width:14px;height:14px}
.vault-dash .vd-card-head h3{margin:0;padding:0;border:0;font-size:13.5px;font-weight:650;
  letter-spacing:-.01em;color:var(--text-normal);background:none}
.vault-dash .vd-badge{margin-left:auto;font-size:10.5px;font-weight:600;color:var(--text-muted);
  background:var(--background-modifier-hover);padding:2px 8px;border-radius:999px;
  font-variant-numeric:tabular-nums;white-space:nowrap}
.vault-dash .vd-card--recent   .vd-card-head .vd-ic{color:#8b5cf6}
.vault-dash .vd-card--tasks    .vd-card-head .vd-ic{color:#10b981}
.vault-dash .vd-card--study    .vd-card-head .vd-ic{color:#f59e0b}
.vault-dash .vd-card--tracks   .vd-card-head .vd-ic{color:#3b82f6}
.vault-dash .vd-card--projects .vd-card-head .vd-ic{color:#ec4899}
.vault-dash .vd-card--inbox    .vd-card-head .vd-ic{color:#06b6d4}
.vault-dash .vd-card--tags     .vd-card-head .vd-ic{color:#14b8a6}
.vault-dash .vd-card--map      .vd-card-head .vd-ic{color:#6366f1}
.vault-dash .vd-card--momentum .vd-card-head .vd-ic{color:#6366f1}
.vault-dash .vd-card--words    .vd-card-head .vd-ic{color:#f97316}

/* rows */
.vault-dash .vd-row{display:flex;align-items:center;gap:10px;padding:7px 0;
  border-bottom:1px solid var(--background-modifier-border)}
.vault-dash .vd-row:last-child{border-bottom:0}
.vault-dash .vd-dot{width:7px;height:7px;border-radius:50%;background:var(--c,#8b5cf6);flex:0 0 auto}
.vault-dash .vd-row-main{min-width:0;display:flex;flex-direction:column;gap:1px;flex:1}
.vault-dash .vd-link{display:block;max-width:100%;color:var(--text-normal);font-weight:500;font-size:13px;
  white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
.vault-dash .vd-link:hover{color:var(--text-accent);text-decoration:underline}
.vault-dash .vd-meta{font-size:10.5px;color:var(--text-faint);white-space:nowrap;overflow:hidden;
  text-overflow:ellipsis}
.vault-dash .vd-empty{padding:14px 4px;color:var(--text-faint);font-size:12px;font-style:italic}
.vault-dash .vd-more{font-size:10.5px;color:var(--text-faint);padding:7px 2px 2px}

/* task progress ring */
.vault-dash .vd-progress{display:flex;align-items:center;gap:11px;margin:1px 0 8px;padding:8px 10px;
  border-radius:12px;background:var(--background-modifier-hover)}
.vault-dash .vd-progress svg{flex:0 0 auto}
.vault-dash .vd-progress b{display:block;font-size:12.5px;font-weight:650;color:var(--text-normal)}
.vault-dash .vd-progress span{font-size:10.5px;color:var(--text-muted)}

/* weekly activity chart */
.vault-dash .vd-spark{display:flex;align-items:flex-end;gap:4px;height:108px;padding-top:2px}
.vault-dash .vd-spark-col{flex:1;min-width:0;height:100%;display:flex;flex-direction:column;
  justify-content:flex-end;align-items:center;gap:3px}
.vault-dash .vd-spark-val{height:10px;font-size:9px;line-height:1;color:var(--text-faint);
  font-variant-numeric:tabular-nums}
.vault-dash .vd-spark-bar{width:100%;max-width:24px;border-radius:4px 4px 2px 2px;
  background:var(--interactive-accent);transition:filter .15s}
.vault-dash .vd-spark-col:hover .vd-spark-bar{filter:brightness(1.2)}
.vault-dash .vd-spark-labels{display:flex;gap:4px;margin-top:6px}
.vault-dash .vd-spark-labels span{flex:1;min-width:0;font-size:8.5px;text-align:center;
  color:var(--text-faint);white-space:nowrap}
.vault-dash .vd-caption{font-size:10px;line-height:1.45;color:var(--text-faint);margin-top:8px}

/* constellation diagram */
.vault-dash .vd-constellation{width:100%;max-width:660px;margin:0 auto}
.vault-dash .vd-constellation svg{display:block;width:100%;height:auto}
.vault-dash .vd-node{cursor:pointer}
.vault-dash .vd-node .vd-node-name{fill:var(--text-normal);font-size:11px;font-weight:600}
.vault-dash .vd-node .vd-node-sub{fill:var(--text-muted);font-size:9px}
.vault-dash .vd-node:hover .vd-node-name{fill:var(--text-accent)}
.vault-dash .vd-constellation + .vd-areas{margin-top:16px}

/* tasks */
.vault-dash .vd-task{display:flex;align-items:flex-start;gap:9px;padding:7px 0;
  border-bottom:1px solid var(--background-modifier-border)}
.vault-dash .vd-task:last-child{border-bottom:0}
.vault-dash .vd-check{flex:0 0 16px;width:16px;height:16px;margin:2px 0 0;padding:0;border-radius:5px;
  border:1.5px solid var(--text-faint);background:transparent;cursor:pointer;display:inline-flex;
  align-items:center;justify-content:center;color:var(--text-on-accent);font:inherit;line-height:1}
.vault-dash .vd-check:hover{border-color:var(--interactive-accent);background:var(--background-modifier-hover)}
.vault-dash .vd-check svg{width:11px;height:11px;opacity:0;transition:opacity .12s}
.vault-dash .vd-task.is-done .vd-check{background:var(--interactive-accent);border-color:var(--interactive-accent)}
.vault-dash .vd-task.is-done .vd-check svg{opacity:1}
.vault-dash .vd-task-main{min-width:0;flex:1}
.vault-dash .vd-task-t{display:block;font-size:12.8px;line-height:1.4;overflow-wrap:anywhere}
.vault-dash .vd-task.is-done .vd-task-t{text-decoration:line-through;color:var(--text-faint)}
.vault-dash .vd-task-meta{font-size:10.5px;color:var(--text-faint)}
.vault-dash .vd-task-meta .vd-link{display:inline;font-size:10.5px;color:var(--text-faint);font-weight:500}

/* bars */
.vault-dash .vd-bar-row{display:block;padding:6px 4px 7px;margin:0 -4px;border-radius:8px;color:inherit}
.vault-dash .vd-bar-row:hover{background:var(--background-modifier-hover)}
.vault-dash .vd-bar-top{display:flex;align-items:center;gap:8px;margin-bottom:5px}
.vault-dash .vd-bar-name{flex:1;min-width:0;font-size:12.5px;font-weight:500;color:var(--text-normal);
  white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
.vault-dash .vd-count{flex:0 0 auto;font-size:11px;color:var(--text-muted);font-variant-numeric:tabular-nums}
.vault-dash .vd-bar{height:6px;border-radius:99px;background:var(--background-modifier-border);overflow:hidden}
.vault-dash .vd-bar>i{display:block;height:100%;border-radius:99px;background:var(--c,#8b5cf6);
  transition:width .5s ease}

/* chips */
.vault-dash .vd-chips{display:flex;flex-wrap:wrap;gap:6px;padding-bottom:4px}
.vault-dash .vd-chip{display:inline-flex;align-items:center;gap:5px;padding:4px 9px;border-radius:999px;
  background:var(--background-modifier-hover);color:var(--text-normal);font-size:11.5px;line-height:1.5;
  border:1px solid transparent;transition:border-color .12s,color .12s}
.vault-dash .vd-chip:hover{border-color:var(--interactive-accent);color:var(--text-accent)}
.vault-dash .vd-chip b{font-size:10px;font-weight:600;color:var(--text-faint)}

/* mini headings */
.vault-dash .vd-mini-head{display:flex;align-items:center;gap:6px;padding:2px 0 5px;
  font-size:10.5px;font-weight:600;text-transform:uppercase;letter-spacing:.08em;color:var(--text-muted)}
.vault-dash .vd-mini-head .vd-badge{margin-left:auto;text-transform:none;letter-spacing:0}

/* vault map */
.vault-dash .vd-areas{display:grid;grid-template-columns:repeat(auto-fit,minmax(min(152px,100%),1fr));gap:8px;
  padding-bottom:4px}
.vault-dash .vd-area{display:flex;align-items:center;gap:9px;padding:9px 11px;border-radius:11px;
  background:var(--background-modifier-hover);border:1px solid transparent;color:var(--text-normal);
  transition:border-color .12s,color .12s,transform .12s}
.vault-dash .vd-area:hover{border-color:var(--background-modifier-border-hover);
  color:var(--text-accent);transform:translateY(-1px)}
.vault-dash .vd-area .vd-ic{width:16px;height:16px;flex:0 0 auto;color:var(--c,#6366f1)}
.vault-dash .vd-area .vd-ic svg{width:15px;height:15px}
.vault-dash .vd-area-name{flex:1;min-width:0;font-size:12px;font-weight:500;white-space:nowrap;
  overflow:hidden;text-overflow:ellipsis}
.vault-dash .vd-area b{font-size:11px;font-weight:600;color:var(--text-muted);
  font-variant-numeric:tabular-nums}
.vault-dash .vd-area-arrow{width:12px;height:12px;opacity:.28;flex:0 0 auto;transition:opacity .12s}
.vault-dash .vd-area .vd-area-arrow{width:12px;height:12px}
.vault-dash .vd-area:hover .vd-area-arrow{opacity:.7}

/* footer */
.vault-dash .vd-foot{display:flex;justify-content:space-between;align-items:center;gap:8px;
  flex-wrap:wrap;margin-top:12px;padding:0 4px 4px;font-size:10.5px;color:var(--text-faint)}
.vault-dash .vd-foot .vd-chip{padding:3px 8px;font-size:10.5px}
.vault-dash .vd-foot .vd-chips{gap:5px;padding:0}

@media (max-width:640px){
  .vault-dash .vd-hero{flex-direction:column;align-items:flex-start;padding:20px}
  .vault-dash .vd-cal{display:none}
  .vault-dash .vd-grid{grid-template-columns:1fr}
}
`;
if (!document.getElementById("vd-style")) {
  const s = document.createElement("style");
  s.id = "vd-style";
  s.textContent = CSS;
  document.head.appendChild(s);
}

/* ── data ─────────────────────────────────────────────────────────────── */
const SKIP = ["copilot/", "static/", "Templates/", ".trash/", ".obsidian/", ".git/"];
const SELF = dv.current()?.file?.path ?? "";

const pages = Array.from(dv.pages()).filter((p) => {
  const path = p?.file?.path ?? "";
  return path.endsWith(".md") && path !== SELF && !SKIP.some((s) => path.startsWith(s));
});

const sorted = [...pages].sort(
  (a, b) => (b.file.mtime?.toMillis?.() ?? 0) - (a.file.mtime?.toMillis?.() ?? 0)
);

const palette = ["#8b5cf6", "#3b82f6", "#06b6d4", "#10b981", "#f59e0b", "#ec4899", "#14b8a6", "#6366f1", "#f97316", "#ef4444"];

/* words (read once, cheap for a vault this size) */
const wordsByPath = new Map();
let totalWords = 0;
await Promise.all(
  pages.map(async (p) => {
    try {
      const f = app.vault.getAbstractFileByPath(p.file.path);
      if (!f) return;
      const text = await app.vault.cachedRead(f);
      const n = text ? text.trim().split(/\s+/).length : 0;
      wordsByPath.set(p.file.path, n);
      totalWords += n;
    } catch (e) { /* ignore unreadable files */ }
  })
);

const totalLinks = pages.reduce((n, p) => n + (p.file.outlinks?.length ?? 0), 0);

/* tags */
const tagCounts = new Map();
for (const p of pages) {
  for (const raw of p.file.tags ?? []) {
    const tag = String(raw).replace(/^#/, "").trim();
    if (!tag || tag === "include" || /^[0-9a-f]{3,8}$/i.test(tag)) continue;
    tagCounts.set(tag, (tagCounts.get(tag) ?? 0) + 1);
  }
}
const topTags = [...tagCounts.entries()].sort((a, b) => b[1] - a[1]);

/* tasks */
const openTasks = [];
let doneTasks = 0;
for (const p of sorted) {
  for (const t of p.file.tasks ?? []) {
    if (!t.completed) openTasks.push({ t, p });
    else doneTasks++;
  }
}
const thisWeek = pages.filter(
  (p) => (p.file.mtime?.toMillis?.() ?? 0) >= Date.now() - 7 * 864e5
).length;

/* notes edited per week for the last 12 weeks */
const weekCounts = Array.from({ length: 12 }, () => 0);
{
  const nowMs = Date.now();
  for (const p of pages) {
    const ms = p.file.mtime?.toMillis?.() ?? 0;
    const diff = Math.floor((nowMs - ms) / (7 * 864e5));
    if (diff >= 0 && diff < 12) weekCounts[11 - diff] += 1;
  }
}

/* study shelf */
const STUDY = "obsidian pc/دراسة/";
const studyMap = new Map();
for (const p of pages) {
  if (!p.file.path.startsWith(STUDY)) continue;
  const rest = p.file.path.slice(STUDY.length);
  const seg = rest.includes("/") ? rest.split("/")[0] : "General";
  studyMap.set(seg, (studyMap.get(seg) ?? 0) + 1);
}
const studyRows = [...studyMap.entries()].sort((a, b) => b[1] - a[1]);
const studyTotal = studyRows.reduce((n, r) => n + r[1], 0);
const studyMax = Math.max(1, ...studyRows.map((r) => r[1]));

/* learning tracks */
const WIKI = "volt wiki/";
const trackMap = new Map();
for (const p of pages) {
  if (!p.file.path.startsWith(WIKI)) continue;
  const rest = p.file.path.slice(WIKI.length);
  const seg = rest.includes("/") ? rest.split("/")[0] : "Essentials";
  trackMap.set(seg, (trackMap.get(seg) ?? 0) + 1);
}
const trackRows = [...trackMap.entries()].sort((a, b) => b[1] - a[1]);
const trackTotal = trackRows.reduce((n, r) => n + r[1], 0);
const trackMax = Math.max(1, ...trackRows.map((r) => r[1]));

/* where the words live */
const wordsFor = (prefix) => {
  let n = 0;
  for (const [path, count] of wordsByPath) if (path.startsWith(prefix)) n += count;
  return n;
};
const wordRows = [
  { name: "Volt wiki", prefix: WIKI, color: "#3b82f6" },
  { name: "Study shelf", prefix: STUDY, color: "#f59e0b" },
  { name: "Personal", prefix: "obsidian pc/Pc/", color: "#ec4899" },
  { name: "Inbox", prefix: "inbox/", color: "#06b6d4" },
  { name: "To-dos", prefix: "To Dos/", color: "#10b981" },
  { name: "Projects", prefix: "Projects/", color: "#8b5cf6" },
  { name: "Excalidraw", prefix: "Excalidraw/", color: "#f97316" },
]
  .map((a) => ({ ...a, words: wordsFor(a.prefix) }))
  .filter((a) => a.words > 0)
  .sort((a, b) => b.words - a.words);
const wordMax = Math.max(1, ...wordRows.map((r) => r.words));
const fmtWords = (n) =>
  n >= 10000 ? `${(n / 1000).toFixed(0)}k` : n >= 1000 ? `${(n / 1000).toFixed(1)}k` : String(n);

const projects = pages
  .filter((p) => p.file.path.startsWith("Projects/"))
  .sort((a, b) => a.file.name.localeCompare(b.file.name));
const inbox = pages
  .filter((p) => p.file.path.startsWith("inbox/"))
  .sort((a, b) => (b.file.mtime?.toMillis?.() ?? 0) - (a.file.mtime?.toMillis?.() ?? 0));
const todos = pages
  .filter((p) => p.file.path.startsWith("To Dos/"))
  .sort((a, b) => (b.file.mtime?.toMillis?.() ?? 0) - (a.file.mtime?.toMillis?.() ?? 0));

/* date bits */
const m = window.moment ? moment() : null;
const hour = new Date().getHours();
const greeting =
  hour < 5 ? "Still up" : hour < 12 ? "Good morning" : hour < 18 ? "Good afternoon" : "Good evening";
const dayName = m ? m.format("dddd") : "";
const dayNum = m ? m.format("D") : new Date().getDate();
const monthYear = m ? m.format("MMMM YYYY") : "";
const fullDate = m ? m.format("dddd, D MMMM YYYY") : new Date().toDateString();

/* ── momentum chart ───────────────────────────────────────────────────── */
const weekLabels = weekCounts.map((_, i) =>
  m ? m.clone().subtract(11 - i, "weeks").format("D MMM") : ""
);
const weekMax = Math.max(1, ...weekCounts);

const momentumBody = `
  <div class="vd-spark">
    ${weekCounts
      .map(
        (w, i) => `
      <div class="vd-spark-col" title="${escA(
        `${weekLabels[i]} — ${w} note${w === 1 ? "" : "s"} last edited`
      )}">
        <span class="vd-spark-val">${w || ""}</span>
        <span class="vd-spark-bar" style="height:${
          w ? Math.max(5, Math.round((w / weekMax) * 80)) : 3
        }px;opacity:${(0.35 + 0.65 * (i / 11)).toFixed(2)}"></span>
      </div>`
      )
      .join("")}
  </div>
  <div class="vd-spark-labels">
    ${weekCounts
      .map((_, i) => `<span>${[0, 4, 8, 11].includes(i) ? esc(weekLabels[i]) : ""}</span>`)
      .join("")}
  </div>
  <div class="vd-caption">Notes last edited in each of the last 12 weeks. Tall bars are busy bursts.</div>`;

/* ── words by area ────────────────────────────────────────────────────── */
const wordsBody = wordRows.length
  ? wordRows
      .map(
        (r) => `
      <div class="vd-bar-row">
        <div class="vd-bar-top">
          <span class="vd-bar-name" dir="auto">${esc(r.name)}</span>
          <span class="vd-count">${fmtWords(r.words)} words</span>
        </div>
        <div class="vd-bar"><i style="width:${pct(
          (r.words / wordMax) * 100
        )}%;--c:${r.color}"></i></div>
      </div>`
      )
      .join("")
  : `<div class="vd-empty">No notes to count yet.</div>`;

/* ── hero ─────────────────────────────────────────────────────────────── */
const hero = `
<div class="vd-hero">
  <span class="vd-hero-orb vd-orb1"></span>
  <span class="vd-hero-orb vd-orb2"></span>
  <div class="vd-hero-body">
    <div class="vd-eyebrow">${icon("sparkles")}<span>${esc(fullDate)}</span></div>
    <h1>${esc(greeting)}, Ammar</h1>
    <p>Your notes, courses, projects and ideas — together in one calm place.</p>
    <div class="vd-pills">
      <span class="vd-pill">${icon("file-text")}${num(pages.length)} notes</span>
      <span class="vd-pill">${icon("type")}${num(totalWords)} words</span>
      <span class="vd-pill">${icon("check-square")}${num(openTasks.length)} open tasks</span>
    </div>
  </div>
  <div class="vd-cal">
    <span class="vd-cal-wd">${esc(dayName)}</span>
    <b>${esc(dayNum)}</b>
    <span class="vd-cal-my">${esc(monthYear)}</span>
  </div>
</div>`;

/* ── stats ────────────────────────────────────────────────────────────── */
const stat = (value, label, iconName, color) => `
<div class="vd-stat" style="--c:${color}">
  ${icon(iconName)}
  <div><b>${value}</b><span class="vd-lab">${label}</span></div>
</div>`;

const stats = `
<div class="vd-stats">
  ${stat(num(pages.length), "Notes", "file-text", "#8b5cf6")}
  ${stat(num(totalWords), "Words", "type", "#3b82f6")}
  ${stat(num(totalLinks), "Links", "link", "#06b6d4")}
  ${stat(num(tagCounts.size), "Tags", "hash", "#14b8a6")}
  ${stat(num(openTasks.length), "Open tasks", "check-square", "#10b981")}
  ${stat(num(thisWeek), "This week", "calendar", "#f59e0b")}
</div>`;

/* ── recent notes ─────────────────────────────────────────────────────── */
const recentRows = sorted
  .slice(0, 6)
  .map((p, i) => {
    const folder = p.file.folder || "Vault";
    const short = folder.split("/").filter(Boolean).pop() || "Vault";
    return `
    <div class="vd-row">
      <span class="vd-dot" style="--c:${palette[i % palette.length]}"></span>
      <div class="vd-row-main">
        ${noteLink(p.file.path, p.file.name)}
        <span class="vd-meta" title="${escA(folder)}">${esc(short)} · ${esc(ago(p.file.mtime))}</span>
      </div>
    </div>`;
  })
  .join("");

/* ── tasks ────────────────────────────────────────────────────────────── */
const taskRows = openTasks
  .slice(0, 7)
  .map(({ t, p }) => `
    <div class="vd-task">
      <button class="vd-check" data-path="${escA(p.file.path)}"
        data-text="${escA((t.text || "").trim().slice(0, 60))}" aria-label="Mark task done"
        title="Mark done">${icon("check", "vd-ic-check")}</button>
      <div class="vd-task-main">
        <span class="vd-task-t" dir="auto">${esc(t.text || "(empty task)")}</span>
        <span class="vd-task-meta">${noteLink(p.file.path, p.file.name)}</span>
      </div>
    </div>`)
  .join("");

const taskTotal = doneTasks + openTasks.length;
const taskRatio = taskTotal ? doneTasks / taskTotal : 0;
const RING = 2 * Math.PI * 18;
const taskRing = `
  <div class="vd-progress">
    <svg viewBox="0 0 44 44" width="44" height="44" aria-hidden="true">
      <circle cx="22" cy="22" r="18" fill="none" stroke-width="4"
        style="stroke:var(--background-modifier-border)"></circle>
      <circle cx="22" cy="22" r="18" fill="none" stroke-width="4" stroke-linecap="round"
        transform="rotate(-90 22 22)"
        style="stroke:var(--interactive-accent)"
        stroke-dasharray="${RING.toFixed(1)}"
        stroke-dashoffset="${(RING * (1 - taskRatio)).toFixed(1)}"></circle>
    </svg>
    <div>
      <b>${doneTasks} done</b>
      <span>${openTasks.length} still open${taskTotal ? ` · ${Math.round(taskRatio * 100)}%` : ""}</span>
    </div>
  </div>`;

const tasksBody =
  taskRing +
  (openTasks.length
    ? taskRows +
      (openTasks.length > 7
        ? `<div class="vd-more">+ ${openTasks.length - 7} more open tasks</div>`
        : "")
    : `<div class="vd-empty">All clear — nothing on your plate.</div>`);

/* ── study shelf ──────────────────────────────────────────────────────── */
const studyBody = studyRows
  .map(([name, count], i) => {
    const folder = name === "General" ? STUDY.slice(0, -1) : STUDY + name;
    return `
    <a class="vd-bar-row" href="${searchHref(`path:"${folder}"`)}"
       title="Open ${esc(name)} in search">
      <span class="vd-bar-top">
        <span class="vd-bar-name" dir="auto">${esc(name)}</span>
        <span class="vd-count">${count}</span>
      </span>
      <span class="vd-bar">
        <i style="width:${pct((count / studyMax) * 100)}%;--c:${palette[i % palette.length]}"></i>
      </span>
    </a>`;
  })
  .join("");

/* ── learning tracks ──────────────────────────────────────────────────── */
const trackBody = trackRows
  .map(([name, count], i) => {
    const folder = name === "Essentials" ? WIKI.slice(0, -1) : WIKI + name;
    return `
    <a class="vd-bar-row" href="${searchHref(`path:"${folder}"`)}"
       title="Open ${esc(name)} in search">
      <span class="vd-bar-top">
        <span class="vd-bar-name" dir="auto">${esc(name)}</span>
        <span class="vd-count">${count} notes</span>
      </span>
      <span class="vd-bar">
        <i style="width:${pct((count / trackMax) * 100)}%;--c:${palette[(i + 2) % palette.length]}"></i>
      </span>
    </a>`;
  })
  .join("");

/* ── projects ─────────────────────────────────────────────────────────── */
const projectBody = projects.length
  ? projects
      .map(
        (p) => `
      <div class="vd-row">
        <span class="vd-dot" style="--c:#ec4899"></span>
        <div class="vd-row-main">
          ${noteLink(p.file.path, p.file.name)}
          <span class="vd-meta">${esc(p.file.folder)} · ${esc(ago(p.file.mtime))}</span>
        </div>
      </div>`
      )
      .join("")
  : `<div class="vd-empty">No projects yet — create one in Projects/.</div>`;

/* ── inbox & to-dos ───────────────────────────────────────────────────── */
const miniList = (list, emptyText, limit = 4) => {
  if (!list.length) return `<div class="vd-empty">${emptyText}</div>`;
  return list
    .slice(0, limit)
    .map(
      (p) => `
    <div class="vd-row">
      <div class="vd-row-main">${noteLink(p.file.path, p.file.name)}</div>
      <span class="vd-meta">${esc(ago(p.file.mtime))}</span>
    </div>`
    )
    .join("");
};

const inboxBody = `
  <div class="vd-mini-head"><span>Inbox</span>
    <a class="vd-chip" href="${searchHref(`path:"inbox"`)}" style="padding:1px 7px;font-size:10px">${inbox.length}</a>
  </div>
  ${miniList(inbox, "Inbox zero. Nice.")}
  <div class="vd-mini-head" style="margin-top:10px"><span>To-do lists</span>
    <a class="vd-chip" href="${searchHref(`path:"To Dos"`)}" style="padding:1px 7px;font-size:10px">${todos.length}</a>
  </div>
  ${miniList(todos, "No to-do lists yet.")}`;

/* ── tags ─────────────────────────────────────────────────────────────── */
const maxTag = topTags.length ? topTags[0][1] : 1;
const tagBody = topTags.length
  ? `<div class="vd-chips">${topTags
      .slice(0, 16)
      .map(
        ([tag, count]) => `
      <a class="vd-chip" href="${searchHref(`tag:#${tag}`)}" dir="auto"
         style="font-size:${(10.5 + 2.6 * (count / maxTag)).toFixed(1)}px">
        #${esc(tag)} <b>${count}</b>
      </a>`
      )
      .join("")}</div>`
  : `<div class="vd-empty">No tags yet — add a few to connect your notes.</div>`;

/* ── vault map ────────────────────────────────────────────────────────── */
const countUnder = (prefix, ext) =>
  app.vault.getFiles().filter((f) => f.path.startsWith(prefix + "/") && f.extension === ext).length;

const areas = [
  { name: "Study shelf", folder: "obsidian pc/دراسة", icon: "graduation-cap", color: "#f59e0b", ext: "md" },
  { name: "Personal", folder: "obsidian pc/Pc", icon: "user", color: "#ec4899", ext: "md" },
  { name: "Volt wiki", folder: "volt wiki", icon: "library", color: "#3b82f6", ext: "md" },
  { name: "Projects", folder: "Projects", icon: "folder", color: "#8b5cf6", ext: "md" },
  { name: "To-dos", folder: "To Dos", icon: "check-square", color: "#10b981", ext: "md" },
  { name: "Inbox", folder: "inbox", icon: "inbox", color: "#06b6d4", ext: "md" },
  { name: "Excalidraw", folder: "Excalidraw", icon: "pen-tool", color: "#f97316", ext: "md" },
  { name: "Bases", folder: "bases", icon: "database", color: "#14b8a6", ext: "base",
    link: "bases/2bac/index.base" },
  { name: "Canvas", folder: "canvas", icon: "layout", color: "#6366f1", ext: "canvas",
    link: "canvas/Untitled.canvas" },
];

const mapNodes = areas
  .filter((a) => a.ext === "md")
  .map((a) => ({ ...a, count: countUnder(a.folder, "md") }))
  .sort((a, b) => b.count - a.count);

const nodeMax = Math.max(1, ...mapNodes.map((a) => a.count));
const nodeRadius = (n) => 11 + Math.sqrt(n / nodeMax) * 19;
const CX = 320;
const CY = 190;
const ORBIT = 128;

const nodeLinks = mapNodes
  .map((a, i) => {
    const angle = ((-90 + (360 / mapNodes.length) * i) * Math.PI) / 180;
    const x = CX + Math.cos(angle) * ORBIT;
    const y = CY + Math.sin(angle) * ORBIT;
    const r = nodeRadius(a.count);
    const fx = (v) => v.toFixed(1);
    return `<a class="vd-node" href="${searchHref(`path:"${a.folder}"`)}"
        aria-label="${escA(`${a.name}, ${a.count} notes`)}">
      <title>${esc(a.name)} — ${a.count} notes</title>
      <line x1="${CX}" y1="${CY}" x2="${fx(x)}" y2="${fx(y)}" stroke-width="1"
        style="stroke:var(--background-modifier-border)"></line>
      <circle cx="${fx(x)}" cy="${fx(y)}" r="${fx(r)}" fill="${a.color}" opacity="0.16"></circle>
      <circle cx="${fx(x)}" cy="${fx(y)}" r="${fx(r)}" fill="none" stroke="${a.color}"
        stroke-width="1.5"></circle>
      <circle cx="${fx(x)}" cy="${fx(y)}" r="3" fill="${a.color}"></circle>
      <text class="vd-node-name" x="${fx(x)}" y="${fx(y + r + 14)}" text-anchor="middle">${esc(a.name)}</text>
      <text class="vd-node-sub" x="${fx(x)}" y="${fx(y + r + 26)}" text-anchor="middle">${a.count} notes</text>
    </a>`;
  })
  .join("");

const mapTiles = areas
  .map((a) => {
    const count = countUnder(a.folder, a.ext);
    const href = a.link ? null : searchHref(`path:"${a.folder}"`);
    const inner = `
      ${icon(a.icon)}
      <span class="vd-area-name">${esc(a.name)}</span>
      <b>${count}</b>
      ${icon("arrow-up-right", "vd-ic vd-area-arrow")}`;
    return a.link
      ? `<a class="vd-area internal-link" href="${escA(a.link)}" data-href="${escA(a.link)}">${inner}</a>`
      : `<a class="vd-area" href="${href}">${inner}</a>`;
  })
  .join("");

const mapBody = `
  <div class="vd-constellation">
    <svg viewBox="0 0 640 380" role="img" aria-label="Vault map: your areas sized by number of notes">
      <defs>
        <radialGradient id="vdCore" cx="35%" cy="30%" r="85%">
          <stop offset="0%" stop-color="#a78bfa"></stop>
          <stop offset="55%" stop-color="#7c3aed"></stop>
          <stop offset="100%" stop-color="#4f46e5"></stop>
        </radialGradient>
      </defs>
      ${nodeLinks}
      <circle cx="${CX}" cy="${CY}" r="47" fill="url(#vdCore)"></circle>
      <text x="${CX}" y="${CY - 3}" text-anchor="middle" fill="#ffffff" font-size="19"
        font-weight="700">${num(pages.length)}</text>
      <text x="${CX}" y="${CY + 13}" text-anchor="middle" fill="rgba(255,255,255,.82)"
        font-size="9" letter-spacing="1.5">NOTES</text>
    </svg>
  </div>
  <div class="vd-areas">${mapTiles}</div>`;

/* ── render ───────────────────────────────────────────────────────────── */
ROOT.innerHTML = `
${hero}
${stats}
<div class="vd-grid">
  ${card("recent", "clock", "Pick up where you left off", `${num(pages.length)} notes`, recentRows)}
  ${card("tasks", "check-square", "Open tasks", `${num(openTasks.length)} open`, tasksBody)}
  ${card("study", "graduation-cap", "Study shelf", `${num(studyTotal)} notes`, studyBody)}
  ${card("tracks", "library", "Learning tracks", `${num(trackTotal)} notes`, trackBody)}
  ${card("momentum", "activity", "Momentum", "12 weeks", momentumBody)}
  ${card("words", "book-open", "Where the words live", `${fmtWords(totalWords)} words`, wordsBody)}
  ${card("projects", "folder", "Projects", `${num(projects.length)}`, projectBody)}
  ${card("inbox", "inbox", "Inbox & to-dos", `${num(inbox.length + todos.length)}`, inboxBody)}
  ${card("tags", "hash", "Tags in play", `${num(tagCounts.size)} total`, tagBody)}
  ${card("map", "map", "Vault map", `${num(pages.length)} notes`, mapBody)}
</div>
<div class="vd-foot">
  <span>Live dashboard · computed with Dataview</span>
  <div class="vd-chips">
    <a class="vd-chip" href="${searchHref("")}">Search vault</a>
    <a class="vd-chip internal-link" href="obsidian pc/Pc/my_goals.md" data-href="obsidian pc/Pc/my_goals.md">My goals</a>
    <a class="vd-chip internal-link" href="inbox/Untitled Kanban.md" data-href="inbox/Untitled Kanban.md">Kanban</a>
    <a class="vd-chip internal-link" href="bases/2bac/index.base" data-href="bases/2bac/index.base">Bases</a>
  </div>
</div>`;

/* icons: keep Font Awesome when it loaded; otherwise use Obsidian's icons */
if (!FA_OK) {
  ROOT.querySelectorAll("[data-icon]").forEach((el) => {
    try {
      el.innerHTML = "";
      if (typeof setIcon === "function" && el.dataset.icon) setIcon(el, el.dataset.icon);
      else el.textContent = "•";
    } catch (e) { el.textContent = "•"; }
  });
}

/* ── open folders & tags in Obsidian search ───────────────────────────── */
const openSearch = (query) => {
  try {
    const plugin = app.internalPlugins?.getPluginById?.("global-search");
    const api = plugin?.instance ?? plugin;
    if (api?.openGlobalSearch) {
      api.openGlobalSearch(query);
      return;
    }
  } catch (e) { /* fall through to the URI */ }
  window.open(`obsidian://search?query=${encodeURIComponent(query)}`, "_blank");
};

/* internal links (including .base / .canvas) */
const openPath = (path, newLeaf) => {
  if (!path) return;
  app.workspace.openLinkText(path, SELF, !!newLeaf);
};

/* bind once, even if Dataview re-renders in the same container */
if (ROOT.dataset.vdBound !== "1") {
  ROOT.dataset.vdBound = "1";

  ROOT.addEventListener("click", (e) => {
    if (e.defaultPrevented) return;
    const target = e.target;
    if (!target || !target.closest) return;

    const searchA = target.closest('a[href^="obsidian://search"]');
    if (searchA) {
      e.preventDefault();
      e.stopPropagation();
      let query = "";
      try {
        query = new URL(searchA.getAttribute("href")).searchParams.get("query") || "";
      } catch (err) {
        query = searchA.getAttribute("href").split("query=")[1] || "";
      }
      openSearch(query);
      return;
    }

    const a = target.closest("a.internal-link");
    if (!a || !ROOT.contains(a)) return;
    e.preventDefault();
    e.stopPropagation();
    openPath(a.getAttribute("data-href") || a.getAttribute("href"), e.ctrlKey || e.metaKey);
  });

  ROOT.addEventListener("auxclick", (e) => {
    if (e.button !== 1) return;
    const target = e.target;
    if (!target || !target.closest) return;
    if (target.closest('a[href^="obsidian://search"]')) {
      e.preventDefault();
      e.stopPropagation();
      return;
    }
    const a = target.closest("a.internal-link");
    if (!a || !ROOT.contains(a)) return;
    e.preventDefault();
    e.stopPropagation();
    openPath(a.getAttribute("data-href") || a.getAttribute("href"), true);
  });
}

/* tick tasks off right from the dashboard */
ROOT.querySelectorAll("button.vd-check").forEach((btn) => {
  btn.addEventListener("click", async (e) => {
    e.preventDefault();
    e.stopPropagation();
    if (btn.dataset.busy === "1") return;
    btn.dataset.busy = "1";

    const path = btn.dataset.path;
    const needle = (btn.dataset.text || "").trim().slice(0, 40);
    const file = app.vault.getAbstractFileByPath(path);
    const row = btn.closest(".vd-task");
    if (!file) return;

    try {
      await app.vault.process(file, (data) => {
        const lines = data.split("\n");
        let idx = -1;
        if (needle) {
          idx = lines.findIndex(
            (l) => /^\s*(?:[-*]|\d+[.)])\s+\[ \]/.test(l) && l.includes(needle)
          );
        }
        if (idx === -1) idx = lines.findIndex((l) => /^\s*[-*]\s+\[ \]/.test(l));
        if (idx >= 0) lines[idx] = lines[idx].replace(/\[ \]/, "[x]");
        return lines.join("\n");
      });

      row?.classList.add("is-done");
      const badge = ROOT.querySelector('[data-count="tasks"]');
      if (badge) {
        const n = Math.max(0, (parseInt(badge.textContent, 10) || 1) - 1);
        badge.textContent = `${n} open`;
      }
    } catch (err) {
      btn.dataset.busy = "0";
    }
  });
});
```
