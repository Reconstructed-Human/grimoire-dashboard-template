---
tags: [dashboard, grimoire, template]
cssclasses: [grimoire-cmd]
---

```dataviewjs
// ============================================================================
//  THE BLACK GRIMOIRE — Command Interface  (TEMPLATE)
//  Self-contained: injects its own CSS, no snippet/reload required.
//
//  HOW TO USE:
//  1. Copy this file into your Obsidian vault
//  2. Install the Dataview plugin (enable DataviewJS in its settings)
//  3. Edit the CONFIG section below to match your vault's folder structure
//  4. Customize DOMAINS, QUICK_LAUNCH, and CREATIVE_OP to fit your workflow
// ============================================================================
try {

// ── CONFIG — Edit these to match your vault ──────────────────────────────────

// Dashboard title & branding
const DASH_TITLE    = 'THE BLACK GRIMOIRE';
const DASH_SUBTITLE = 'Command Interface';
const SEAL_ICON     = '✶';                 // center icon in the seal circle

// Semester / Quarter / Sprint tracker (set to your current cycle)
const CYCLE = {
  label: 'Q3 2026',
  start: '2026-07-01',
  end:   '2026-09-30',
  // These are fallback values — the dashboard tries to read them live first
  creditsDone: 0,        // or tasks done, modules complete, etc.
  creditsTotal: 10,      // total goal for the cycle
};

// Hardcoded metrics (replace with live data or remove if not needed)
const METRICS = {
  focusScore: 7,         // shown in Today's Priorities panel (1-10)
};

// Footer quote fallback (used if Quotes file is empty or missing)
const FOOTER_QUOTE = { text: 'Not all those who wander are lost.', author: 'J.R.R. Tolkien' };

// Path to a quotes file (one quote per bullet line: "- Quote text -- Author")
// Set to null to skip live quotes
const QUOTES_FILE = null;   // e.g. 'Resources/Quotes.md'

// Folders the dashboard scans for projects (Dataview source syntax)
// Wrap each folder path in double quotes inside the string
const PROJECT_FOLDERS = '"Projects"';
// e.g. '"Work/Projects" OR "Personal/Projects"'

// Inbox / unprocessed notes query
const INBOX_FOLDER  = '00 - Inbox';
const INBOX_FILE    = '00 - Inbox/Inbox';       // file opened when clicking Inbox count

// AI Session Logs (set to null to hide)
const AI_LOG_FOLDER = null;   // e.g. 'AI Session Logs'
const AI_LOG_HUB    = null;   // e.g. 'AI Session Logs/AI Sessions'

// Degree / credit tracker note (set to null to skip live pull)
// If set, the note should have `creditsDone` and `creditsTotal` in frontmatter
const DEGREE_NOTE = null;     // e.g. 'School/Degree Progress'

// Domains — the 8-card grid. Customize names, icons, folders, and hub files.
// dot colors: green, cyan, amber, red, purple, muted
const DOMAINS = [
  { ico:'📥', name:'Inbox',      desc:'Capture & Triage',     dot:'amber',  folder:'00 - Inbox',   file:'00 - Inbox/Inbox' },
  { ico:'💼', name:'Work',        desc:'Tasks & Deliverables', dot:'green',  folder:'Work',         file:'Work/Work Hub' },
  { ico:'📁', name:'Projects',    desc:'Active & Planned',     dot:'cyan',   folder:'Projects',     file:'Projects/Projects Hub' },
  { ico:'📚', name:'Learning',    desc:'Courses & Notes',      dot:'cyan',   folder:'Learning',     file:'Learning/Learning Hub' },
  { ico:'💡', name:'Ideas',       desc:'Brainstorms & Seeds',  dot:'purple', folder:'Ideas',        file:'Ideas/Ideas Hub' },
  { ico:'🎯', name:'Goals',       desc:'OKRs & Milestones',    dot:'green',  folder:'Goals',        file:'Goals/Goals Hub' },
  { ico:'🔧', name:'Systems',     desc:'SOPs & Templates',     dot:'muted',  folder:'Systems',      file:'Systems/Systems Hub' },
  { ico:'🗺️', name:'Atlas', desc:'Maps & Indexes',       dot:'muted',  folder:'Atlas',        file:'Atlas/Atlas' },
];

// Quick Launch buttons (3 slots in the right rail)
const QUICK_LAUNCH = [
  { ico:'⚡', label:'Quick Capture', file:'00 - Inbox/Quick Capture' },
  { ico:'📦', label:'Archive',      file:'Archive/Archive Hub' },
  { ico:'🔬', label:'Research',     file:'Research/Research Hub' },
];

// Weekly Review config
const WEEKLY_REVIEW_FOLDER = 'Weekly Reviews';           // folder with review notes
const WEEKLY_REVIEW_HUB    = 'Weekly Reviews/Weekly Reviews Hub';

// Current Creative Operation — a featured project panel (top row, right).
// Set CREATIVE_OP_ENABLED = false to replace with a simple "Recent Activity" panel.
const CREATIVE_OP_ENABLED = false;
const CREATIVE_OP = {
  title: 'Product Launch',
  series: 'Phase 2 - Beta',
  rootFolder: 'Projects/Product Launch',   // scanned for progress
  hubFile: 'Projects/Product Launch/Hub',
  icon: '🚀',                   // fallback if no cover image found
};


// ============================================================================
//  END CONFIG — Everything below is the engine. Edit at your own risk.
// ============================================================================

// ── Inject styles (scoped to .gc-root) ──────────────────────────────────────
const CSS = `
.gc-root{--gc-bg:#0b0a0d;--gc-panel:#131119;--gc-panel-2:#17141e;--gc-gold:#c9a44c;--gc-gold-2:#e7cd84;--gc-gold-soft:rgba(201,164,76,.32);--gc-gold-line:rgba(201,164,76,.18);--gc-cyan:#5fd0c5;--gc-green:#6fcf97;--gc-amber:#e0b15a;--gc-red:#d96a6a;--gc-purple:#b08fd6;--gc-text:#ddd6c8;--gc-muted:#8c8678;--gc-faint:#5e594f;color:var(--gc-text);font-size:13px;line-height:1.4;}
.gc-root *{box-sizing:border-box;}
.gc-panel{position:relative;background:linear-gradient(180deg,var(--gc-panel-2),var(--gc-panel));border:1px solid var(--gc-gold-line);border-radius:10px;padding:14px 16px;box-shadow:inset 0 1px 0 rgba(255,255,255,.025),0 6px 18px rgba(0,0,0,.32);}
.gc-panel--glow{border-color:var(--gc-gold-soft);box-shadow:inset 0 1px 0 rgba(255,255,255,.04),0 0 0 1px rgba(201,164,76,.08),0 0 22px rgba(201,164,76,.06),0 6px 18px rgba(0,0,0,.38);}
.gc-panel-title{font-size:9.5px;letter-spacing:.20em;text-transform:uppercase;color:var(--gc-gold);margin:0 0 12px;display:flex;align-items:center;gap:8px;}
.gc-panel-title::after{content:"";flex:1;height:1px;background:linear-gradient(90deg,var(--gc-gold-line),transparent);}
.gc-empty{font-size:11.5px;color:var(--gc-faint);font-style:italic;padding:4px 2px;}
.gc-dot{width:7px;height:7px;border-radius:50%;display:inline-block;flex-shrink:0;}
.gc-dot--green{background:var(--gc-green);box-shadow:0 0 7px var(--gc-green);}
.gc-dot--cyan{background:var(--gc-cyan);box-shadow:0 0 7px var(--gc-cyan);}
.gc-dot--amber{background:var(--gc-amber);box-shadow:0 0 7px var(--gc-amber);}
.gc-dot--red{background:var(--gc-red);box-shadow:0 0 7px var(--gc-red);}
.gc-dot--purple{background:var(--gc-purple);box-shadow:0 0 7px var(--gc-purple);}
.gc-dot--muted{background:var(--gc-faint);}
.gc-dot--pulse{animation:gc-pulse 2.4s ease-in-out infinite;}
@keyframes gc-pulse{0%,100%{opacity:1;}50%{opacity:.35;}}
.gc-shell{display:grid;grid-template-columns:minmax(0,1fr) 248px;gap:14px;align-items:start;}
.gc-left{display:flex;flex-direction:column;gap:14px;min-width:0;}
.gc-rail{display:flex;flex-direction:column;gap:14px;}
@media(max-width:1000px){.gc-shell{grid-template-columns:1fr;}}
.gc-hero{position:relative;display:flex;justify-content:space-between;align-items:flex-start;gap:20px;padding:18px 24px;margin-bottom:14px;border:1px solid var(--gc-gold-soft);border-radius:12px;background:radial-gradient(560px 200px at 16% -20%,rgba(201,164,76,.12),transparent 70%),linear-gradient(180deg,var(--gc-panel-2),var(--gc-bg));box-shadow:0 0 28px rgba(201,164,76,.05),0 8px 26px rgba(0,0,0,.4);overflow:hidden;}
.gc-hero::before{content:"";position:absolute;inset:5px;border:1px solid var(--gc-gold-line);border-radius:9px;pointer-events:none;}
.gc-hero-left{display:flex;align-items:center;gap:18px;}
.gc-seal{width:76px;height:76px;border-radius:50%;flex-shrink:0;border:1px solid var(--gc-gold-soft);display:flex;align-items:center;justify-content:center;font-size:34px;color:var(--gc-gold);background:radial-gradient(circle,rgba(201,164,76,.10),transparent 70%);box-shadow:0 0 18px rgba(201,164,76,.12),inset 0 0 14px rgba(201,164,76,.06);}
.gc-title{font-family:Georgia,"Times New Roman",serif;font-size:38px;font-weight:600;letter-spacing:.10em;line-height:1;background:linear-gradient(180deg,var(--gc-gold-2),var(--gc-gold));-webkit-background-clip:text;background-clip:text;-webkit-text-fill-color:transparent;}
.gc-subtitle{font-size:11px;letter-spacing:.36em;text-transform:uppercase;color:var(--gc-gold);margin-top:6px;}
.gc-sysstatus{margin-top:11px;display:inline-flex;align-items:center;gap:7px;font-size:10px;letter-spacing:.10em;text-transform:uppercase;color:var(--gc-muted);}
.gc-sysstatus b{color:var(--gc-green);font-weight:600;letter-spacing:.12em;}
.gc-hero-right{text-align:right;flex-shrink:0;}
.gc-clock-day{font-size:11px;letter-spacing:.22em;text-transform:uppercase;color:var(--gc-gold);}
.gc-clock-date{font-size:13px;color:var(--gc-text);margin-top:4px;}
.gc-clock-time{font-size:13px;color:var(--gc-muted);margin-top:2px;font-variant-numeric:tabular-nums;}
.gc-toprow{display:grid;grid-template-columns:1fr 1fr 1.3fr 1.45fr;gap:12px;}
@media(max-width:1240px){.gc-toprow{grid-template-columns:1fr 1fr;}}
@media(max-width:640px){.gc-toprow{grid-template-columns:1fr;}}
.gc-mission-row{display:flex;align-items:center;gap:10px;padding:6px 2px;cursor:pointer;}
.gc-mission-row+.gc-mission-row{border-top:1px solid rgba(201,164,76,.08);}
.gc-mission-ico{font-size:14px;opacity:.7;width:18px;}
.gc-mission-name{font-size:12px;letter-spacing:.08em;text-transform:uppercase;color:var(--gc-muted);}
.gc-mission-val{margin-left:auto;font-size:19px;font-weight:700;color:var(--gc-text);}
.gc-mission-row:hover .gc-mission-name{color:var(--gc-cyan);}
.gc-quote{margin-top:12px;padding-top:12px;border-top:1px solid rgba(201,164,76,.10);font-style:italic;font-size:12px;color:var(--gc-muted);line-height:1.5;text-align:center;}
.gc-quote-auth{display:block;margin-top:6px;font-style:normal;font-size:10.5px;color:var(--gc-faint);}
.gc-prio{display:flex;align-items:center;gap:9px;padding:6px 2px;cursor:pointer;font-size:12.5px;color:var(--gc-text);}
.gc-prio:hover{color:var(--gc-cyan);}
.gc-prio-box{width:14px;height:14px;border-radius:3px;flex-shrink:0;border:1.5px solid var(--gc-gold-soft);}
.gc-prio-txt{overflow:hidden;text-overflow:ellipsis;white-space:nowrap;}
.gc-prio-date{margin-left:auto;font-size:9.5px;color:var(--gc-muted);white-space:nowrap;}
.gc-prio-date.is-due{color:var(--gc-amber);}
.gc-prio-date.is-late{color:var(--gc-red);}
.gc-focus{margin-top:12px;display:flex;align-items:center;gap:12px;padding:10px 12px;border-radius:8px;border:1px solid var(--gc-gold-line);background:rgba(201,164,76,.05);}
.gc-focus-label{font-size:9px;letter-spacing:.16em;text-transform:uppercase;color:var(--gc-muted);}
.gc-focus-val{font-size:24px;font-weight:700;color:var(--gc-gold);}
.gc-focus-val span{font-size:12px;color:var(--gc-muted);font-weight:400;}
.gc-sem{display:grid;grid-template-columns:auto 1fr;gap:16px;align-items:center;}
.gc-ring{position:relative;flex-shrink:0;}
.gc-ring-center{position:absolute;inset:0;display:flex;flex-direction:column;align-items:center;justify-content:center;}
.gc-ring-pct{font-size:24px;font-weight:700;color:var(--gc-text);line-height:1;}
.gc-ring-sub{font-size:8px;letter-spacing:.16em;text-transform:uppercase;color:var(--gc-muted);margin-top:3px;}
.gc-sem-stat{padding:4px 0;border-bottom:1px solid rgba(201,164,76,.08);}
.gc-sem-stat:last-child{border-bottom:none;}
.gc-sem-stat-label{font-size:8.5px;letter-spacing:.12em;text-transform:uppercase;color:var(--gc-muted);}
.gc-sem-stat-val{font-size:14px;font-weight:600;color:var(--gc-text);}
.gc-sem-foot{margin-top:12px;display:flex;justify-content:space-between;font-size:9px;letter-spacing:.1em;text-transform:uppercase;color:var(--gc-faint);}
.gc-op-title{font-size:15px;font-weight:600;color:var(--gc-text);}
.gc-op-series{font-size:10.5px;color:var(--gc-muted);margin-top:1px;}
.gc-op-thumb{height:118px;border-radius:8px;margin:10px 0;border:1px solid var(--gc-gold-line);background:radial-gradient(circle at 35% 30%,#2a2433,#14111b 72%);background-size:cover;background-position:center;display:flex;align-items:center;justify-content:center;font-size:38px;color:var(--gc-gold);box-shadow:inset 0 0 34px rgba(0,0,0,.55);}
.gc-op-meta{display:flex;flex-direction:column;gap:5px;font-size:11px;}
.gc-op-meta-row{display:flex;justify-content:space-between;color:var(--gc-muted);}
.gc-op-meta-row b{color:var(--gc-text);font-weight:600;}
.gc-bar{height:6px;border-radius:4px;overflow:hidden;background:rgba(201,164,76,.12);}
.gc-bar-fill{height:100%;border-radius:4px;background:linear-gradient(90deg,var(--gc-gold),var(--gc-gold-2));box-shadow:0 0 7px rgba(201,164,76,.4);}
.gc-domains{display:grid;grid-template-columns:repeat(${DOMAINS.length > 6 ? 8 : DOMAINS.length},1fr);gap:9px;}
@media(max-width:1100px){.gc-domains{grid-template-columns:repeat(4,1fr);}}
@media(max-width:560px){.gc-domains{grid-template-columns:repeat(2,1fr);}}
.gc-domain{background:linear-gradient(180deg,var(--gc-panel-2),var(--gc-panel));border:1px solid var(--gc-gold-line);border-radius:9px;padding:12px 11px;cursor:pointer;text-decoration:none!important;color:inherit!important;transition:transform .15s,border-color .15s,box-shadow .15s;}
.gc-domain:hover{transform:translateY(-2px);border-color:var(--gc-gold-soft);box-shadow:0 0 18px rgba(201,164,76,.10);}
.gc-domain-ico{font-size:19px;}
.gc-domain-name{font-size:11.5px;font-weight:700;letter-spacing:.06em;text-transform:uppercase;color:var(--gc-text);margin-top:8px;}
.gc-domain-desc{font-size:9.5px;color:var(--gc-muted);margin-top:2px;}
.gc-domain-foot{display:flex;align-items:center;gap:6px;margin-top:9px;font-size:9.5px;color:var(--gc-muted);}
.gc-ptable{display:flex;flex-direction:column;}
.gc-prow{display:grid;grid-template-columns:1fr 110px 150px 110px 28px;align-items:center;gap:14px;padding:9px 6px;border-bottom:1px solid rgba(201,164,76,.08);}
.gc-prow:last-child{border-bottom:none;}
.gc-prow--head{padding:2px 6px 8px;border-bottom:1px solid var(--gc-gold-line);}
.gc-prow--head span{font-size:8.5px;letter-spacing:.14em;text-transform:uppercase;color:var(--gc-muted);}
.gc-prow:not(.gc-prow--head):hover{background:rgba(201,164,76,.035);}
.gc-pname{font-size:12.5px;color:var(--gc-text);cursor:pointer;white-space:nowrap;overflow:hidden;text-overflow:ellipsis;text-decoration:none!important;}
.gc-pname:hover{color:var(--gc-cyan);}
.gc-pstatus{font-size:11.5px;}
.gc-pstatus--notstarted{color:var(--gc-faint);}
.gc-pstatus--working{color:var(--gc-cyan);}
.gc-pstatus--completed{color:var(--gc-green);}
.gc-pstatus--late{color:var(--gc-red);}
.gc-pmini{display:flex;align-items:center;gap:9px;}
.gc-pmini .gc-bar{flex:1;}
.gc-pmini span{font-size:10px;color:var(--gc-muted);min-width:30px;}
.gc-pdue{font-size:11px;color:var(--gc-muted);white-space:nowrap;}
.gc-popen{text-align:center;cursor:pointer;color:var(--gc-gold);font-size:13px;text-decoration:none!important;}
.gc-popen:hover{color:var(--gc-cyan);}
.gc-sm-item{display:flex;align-items:center;gap:12px;padding:11px 0;border-bottom:1px solid rgba(201,164,76,.09);}
.gc-sm-item:last-child{border-bottom:none;}
.gc-gauge{position:relative;flex-shrink:0;display:flex;align-items:center;justify-content:center;}
.gc-gauge-text{position:absolute;inset:0;display:flex;align-items:center;justify-content:center;font-size:13px;font-weight:700;color:var(--gc-text);}
.gc-sm-right{flex:1;min-width:0;}
.gc-sm-label{font-size:9px;letter-spacing:.12em;text-transform:uppercase;color:var(--gc-muted);}
.gc-sm-unit{font-size:11px;color:var(--gc-text);margin-top:1px;}
.gc-spark{margin-top:4px;opacity:.8;}
.gc-deadline{display:flex;align-items:baseline;justify-content:space-between;gap:9px;padding:8px 0;border-bottom:1px solid rgba(201,164,76,.09);cursor:pointer;}
.gc-deadline:last-child{border-bottom:none;}
.gc-deadline-main{min-width:0;}
.gc-deadline-name{font-size:11.5px;color:var(--gc-text);overflow:hidden;text-overflow:ellipsis;white-space:nowrap;}
.gc-deadline-date{font-size:9.5px;color:var(--gc-muted);margin-top:2px;}
.gc-deadline:hover .gc-deadline-name{color:var(--gc-cyan);}
.gc-deadline-cd{font-size:11px;color:var(--gc-amber);font-weight:600;white-space:nowrap;}
.gc-deadline-cd.is-soon{color:var(--gc-red);}
.gc-kv{display:flex;justify-content:space-between;padding:7px 0;border-bottom:1px solid rgba(201,164,76,.09);font-size:11px;color:var(--gc-muted);}
.gc-kv:last-of-type{border-bottom:none;}
.gc-kv b{color:var(--gc-text);font-weight:600;}
.gc-rail-btn{display:block;text-align:center;margin-top:10px;padding:8px;border-radius:7px;border:1px solid var(--gc-gold-line);background:rgba(201,164,76,.05);color:var(--gc-gold);font-size:9.5px;letter-spacing:.12em;text-transform:uppercase;cursor:pointer;text-decoration:none!important;transition:all .15s;}
.gc-rail-btn:hover{border-color:var(--gc-gold-soft);background:rgba(201,164,76,.12);}
.gc-launch{display:grid;grid-template-columns:repeat(3,1fr);gap:8px;}
.gc-launch-btn{display:flex;flex-direction:column;align-items:center;gap:6px;padding:12px 6px;border-radius:8px;border:1px solid var(--gc-gold-line);background:rgba(201,164,76,.05);color:var(--gc-text);font-size:9px;text-align:center;cursor:pointer;text-decoration:none!important;transition:all .15s;}
.gc-launch-btn span:first-child{font-size:17px;color:var(--gc-gold);}
.gc-launch-btn:hover{border-color:var(--gc-gold-soft);background:rgba(201,164,76,.12);}
.gc-footer{margin-top:18px;padding:14px 8px 4px;border-top:1px solid var(--gc-gold-line);display:flex;align-items:center;justify-content:space-between;gap:16px;}
.gc-footer-quote{flex:1;text-align:center;font-size:11px;letter-spacing:.16em;text-transform:uppercase;color:var(--gc-faint);}
.gc-footer-quote b{color:var(--gc-muted);font-weight:500;}
.gc-footer-sys{font-size:9.5px;letter-spacing:.1em;text-transform:uppercase;color:var(--gc-muted);display:flex;align-items:center;gap:7px;white-space:nowrap;}
.gc-footer-sys b{color:var(--gc-green);font-weight:600;}
`;
document.getElementById('gc-inline-styles')?.remove();
const styleEl = document.head.createEl('style');
styleEl.id = 'gc-inline-styles';
styleEl.textContent = CSS;

// ── Helpers ─────────────────────────────────────────────────────────────────
const now = new Date();
const todayISO = now.getFullYear()+'-'+String(now.getMonth()+1).padStart(2,'0')+'-'+String(now.getDate()).padStart(2,'0');
const toISO = (v) => {
  if (!v) return null;
  if (typeof v === 'string') return v.slice(0,10);
  if (v.toISODate) return v.toISODate();
  const d = new Date(v); return isNaN(d) ? null : d.getFullYear()+'-'+String(d.getMonth()+1).padStart(2,'0')+'-'+String(d.getDate()).padStart(2,'0');
};
const fmtDate = (iso) => iso ? new Date(iso+'T00:00').toLocaleDateString('en-US',{month:'short',day:'numeric',year:'numeric'}) : '—';
const open = (path) => app.workspace.openLinkText(path, '', false);
function ring(parent, pct, size, sw, color) {
  const r = (size/2)-sw-1, c = 2*Math.PI*r, off = c*(1-Math.max(0,Math.min(100,pct))/100);
  const w = parent.createEl('div', { cls: 'gc-ring' });
  w.style.width = size+'px'; w.style.height = size+'px';
  w.innerHTML = '<svg width="'+size+'" height="'+size+'" viewBox="0 0 '+size+' '+size+'">' +
    '<circle cx="'+(size/2)+'" cy="'+(size/2)+'" r="'+r+'" fill="none" stroke="rgba(201,164,76,0.14)" stroke-width="'+sw+'"/>' +
    '<circle cx="'+(size/2)+'" cy="'+(size/2)+'" r="'+r+'" fill="none" stroke="'+color+'" stroke-width="'+sw+'" stroke-linecap="round" stroke-dasharray="'+c+'" stroke-dashoffset="'+off+'" transform="rotate(-90 '+(size/2)+' '+(size/2)+')" style="filter:drop-shadow(0 0 4px '+color+'99)"/></svg>';
  return w;
}
function gauge(parent, pct, centerText, color) {
  const g = ring(parent, pct, 50, 4, color);
  g.classList.add('gc-gauge'); g.classList.remove('gc-ring');
  g.createEl('div', { cls: 'gc-gauge-text', text: centerText });
}
function spark(parent, color) {
  const w=68,h=18,n=11,pts=[];
  for (let i=0;i<n;i++) pts.push(4+Math.random()*10);
  const path = pts.map((v,i)=>((i/(n-1))*w).toFixed(1)+','+(h-v).toFixed(1)).join(' ');
  const el = parent.createEl('div', { cls: 'gc-spark' });
  el.innerHTML = '<svg width="'+w+'" height="'+h+'" viewBox="0 0 '+w+' '+h+'" preserveAspectRatio="none"><polyline points="'+path+'" fill="none" stroke="'+color+'" stroke-width="1.3"/></svg>';
}

// ── Data ────────────────────────────────────────────────────────────────────
const totalNotes  = dv.pages('!"Templates"').length;
const unprocessed = dv.pages('"'+INBOX_FOLDER+'"').where(p => p.status === 'unprocessed').length;
const aiSessions  = AI_LOG_FOLDER ? dv.pages('"'+AI_LOG_FOLDER+'"').where(p => !p.file.name.includes('Hub') && !p.file.name.includes('Sessions')).length : 0;

// Degree / cycle tracker
const deg = DEGREE_NOTE ? dv.page(DEGREE_NOTE) : null;
const creditsDone  = (deg && deg.creditsDone  != null) ? deg.creditsDone  : CYCLE.creditsDone;
const creditsTotal = (deg && deg.creditsTotal != null) ? deg.creditsTotal : CYCLE.creditsTotal;

const projects = dv.pages(PROJECT_FOLDERS).where(p => p.dashboard === true && !p.file.name.includes('Hub') && p.status !== 'on-hold').sort(p => p.deadline, 'asc');

const root = dv.container.createEl('div', { cls: 'gc-root' });

// Force full width + dark bg on ancestors
let node = root.parentElement;
while (node) {
  const cl = node.classList;
  if (cl && (cl.contains('markdown-preview-sizer') || cl.contains('cm-sizer') || cl.contains('cm-contentContainer'))) { node.style.maxWidth='none'; node.style.width='100%'; }
  if (cl && (cl.contains('markdown-preview-view') || cl.contains('markdown-source-view') || cl.contains('view-content'))) { node.style.backgroundColor='#0b0a0d'; }
  node = node.parentElement;
}

// ── HERO ────────────────────────────────────────────────────────────────────
const hero = root.createEl('div', { cls: 'gc-hero' });
const hL = hero.createEl('div', { cls: 'gc-hero-left' });
hL.createEl('div', { cls: 'gc-seal', text: SEAL_ICON });
const hLt = hL.createEl('div');
hLt.createEl('div', { cls: 'gc-title', text: DASH_TITLE });
hLt.createEl('div', { cls: 'gc-subtitle', text: DASH_SUBTITLE });
const ss = hLt.createEl('div', { cls: 'gc-sysstatus' });
ss.createEl('span', { cls: 'gc-dot gc-dot--green gc-dot--pulse' });
ss.createSpan({ text: 'System Status: ' });
ss.createEl('b', { text: 'Operational' });
const hR = hero.createEl('div', { cls: 'gc-hero-right' });
const cDay = hR.createEl('div', { cls: 'gc-clock-day' });
const cDate = hR.createEl('div', { cls: 'gc-clock-date' });
const cTime = hR.createEl('div', { cls: 'gc-clock-time' });
const tick = () => { const t = new Date();
  cDay.setText(t.toLocaleDateString('en-US',{weekday:'long'}));
  cDate.setText(t.toLocaleDateString('en-US',{month:'long',day:'numeric',year:'numeric'}));
  cTime.setText(t.toLocaleTimeString('en-US',{hour:'2-digit',minute:'2-digit',second:'2-digit'})); };
tick(); const timer = setInterval(tick, 1000);
if (this.registerInterval) this.registerInterval(timer);

// ── SHELL ───────────────────────────────────────────────────────────────────
const shell = root.createEl('div', { cls: 'gc-shell' });
const left = shell.createEl('div', { cls: 'gc-left' });
const rail = shell.createEl('div', { cls: 'gc-rail' });
const top = left.createEl('div', { cls: 'gc-toprow' });

// Mission Overview
const mission = top.createEl('div', { cls: 'gc-panel gc-panel--glow' });
mission.createEl('div', { cls: 'gc-panel-title', text: 'Mission Overview' });
const missionRows = [
  { ico:'📖', name:'Notes', v:totalNotes, file:null },
  { ico:'📥', name:'Inbox', v:unprocessed, file:INBOX_FILE },
  { ico:'🗂️', name:'Projects', v:projects.length, file:null },
];
if (AI_LOG_FOLDER) missionRows.push({ ico:'🤖', name:'AI Sessions', v:aiSessions, file:AI_LOG_HUB });
for (const m of missionRows) {
  const r = mission.createEl('div', { cls: 'gc-mission-row' });
  r.createEl('span', { cls: 'gc-mission-ico', text: m.ico });
  r.createEl('span', { cls: 'gc-mission-name', text: m.name });
  r.createEl('span', { cls: 'gc-mission-val', text: String(m.v) });
  if (m.file) r.addEventListener('click', () => open(m.file));
}

// Quote of the day
let qText='', qAuth='';
if (QUOTES_FILE) {
  const qFile = app.vault.getAbstractFileByPath(QUOTES_FILE);
  if (qFile) {
    const c = await app.vault.read(qFile);
    const lines = c.split('\n').filter(l=>/^\s*-\s+\S/.test(l)).map(l=>l.replace(/^\s*-\s+/,'').trim());
    if (lines.length) {
      const start = new Date(now.getFullYear(),0,0), doy = Math.floor((now-start)/86400000);
      const pick = lines[doy % lines.length], mm = pick.split(/\s+[—–]\s+/);
      qText = mm[0].replace(/^[“”""]|[“”""]$/g,'').trim(); qAuth = mm[1]||'';
    }
  }
}
if (!qText) { qText = FOOTER_QUOTE.text; qAuth = FOOTER_QUOTE.author; }
const q = mission.createEl('div', { cls: 'gc-quote' });
q.createSpan({ text: '“'+qText+'”' });
if (qAuth) q.createEl('span', { cls: 'gc-quote-auth', text: '— '+qAuth });

// Today's Priorities
const prio = top.createEl('div', { cls: 'gc-panel' });
prio.createEl('div', { cls: 'gc-panel-title', text: "Today's Priorities" });
const prios = [];
for (const p of projects) {
  if (!p.file.tasks) continue;
  for (const t of p.file.tasks) {
    if (t.completed) continue;
    const m = (t.text||'').match(/\[\[(\d{4}-\d{2}-\d{2})\]\]/);
    const body = (t.text||'').replace(/\[\[[^\]]+\]\]/g,'').replace(/\s+/g,' ').trim();
    if (body) prios.push({ date:m?m[1]:null, body, path:p.file.path });
  }
}
prios.sort((a,b)=>(a.date||'9999').localeCompare(b.date||'9999'));
if (prios.length===0) prio.createEl('div', { cls:'gc-empty', text:'No open tasks in active projects.' });
else for (const p of prios.slice(0,5)) {
  const r = prio.createEl('div', { cls:'gc-prio' });
  r.createEl('span', { cls:'gc-prio-box' });
  r.createEl('span', { cls:'gc-prio-txt', text:p.body });
  if (p.date) { const cls = p.date<todayISO?' is-late':(p.date===todayISO?' is-due':''); r.createEl('span', { cls:'gc-prio-date'+cls, text:p.date.slice(5) }); }
  r.addEventListener('click', () => open(p.path));
}
const focus = prio.createEl('div', { cls:'gc-focus' });
const fl = focus.createEl('div');
fl.createEl('div', { cls:'gc-focus-label', text:'Focus Score' });
const fv = focus.createEl('div', { cls:'gc-focus-val' });
fv.createSpan({ text:String(METRICS.focusScore) }); fv.createEl('span', { text:' /10' });
spark(focus, '#5fd0c5');

// Cycle Progress (Semester / Quarter / Sprint)
const sem = top.createEl('div', { cls:'gc-panel' });
sem.createEl('div', { cls:'gc-panel-title', text:'Cycle Progress' });
const semWrap = sem.createEl('div', { cls:'gc-sem' });
const sStart = new Date(CYCLE.start), sEnd = new Date(CYCLE.end);
const semPct = Math.max(0,Math.min(100,Math.round((now-sStart)/(sEnd-sStart)*100)));
const rw = ring(semWrap, semPct, 116, 9, '#5fd0c5');
const ctr = rw.createEl('div', { cls:'gc-ring-center' });
ctr.createEl('div', { cls:'gc-ring-pct', text:semPct+'%' });
ctr.createEl('div', { cls:'gc-ring-sub', text:'Complete' });
const semStats = semWrap.createEl('div');
for (const s of [
  { label:'Milestones Hit', val:creditsDone+' / '+creditsTotal },
  { label:'Active Projects', val:projects.length },
]) {
  const r = semStats.createEl('div', { cls:'gc-sem-stat' });
  r.createEl('div', { cls:'gc-sem-stat-label', text:s.label });
  r.createEl('div', { cls:'gc-sem-stat-val', text:String(s.val) });
}
const semFoot = sem.createEl('div', { cls:'gc-sem-foot' });
semFoot.createSpan({ text:fmtDate(CYCLE.start) }); semFoot.createSpan({ text:fmtDate(CYCLE.end) });

// 4th panel: Creative Operation OR Recent Activity
const op = top.createEl('div', { cls:'gc-panel gc-panel--glow' });
if (CREATIVE_OP_ENABLED) {
  op.createEl('div', { cls:'gc-panel-title', text:'Current Creative Operation' });
  const coFiles = app.vault.getFiles().filter(f=>f.path.startsWith(CREATIVE_OP.rootFolder+'/'));
  let newest = 0;
  for (const f of coFiles) if (f.stat && f.stat.mtime>newest) newest = f.stat.mtime;
  const coPct = coFiles.length ? Math.round(coFiles.filter(f=>f.extension==='pdf'||f.extension==='md').length / Math.max(1,coFiles.length) * 100) : 0;
  op.createEl('div', { cls:'gc-op-title', text:CREATIVE_OP.title });
  op.createEl('div', { cls:'gc-op-series', text:CREATIVE_OP.series });
  const thumb = op.createEl('div', { cls:'gc-op-thumb' });
  thumb.setText(CREATIVE_OP.icon);
  const opMeta = op.createEl('div', { cls:'gc-op-meta' });
  opMeta.createEl('div', { cls:'gc-bar' }).createEl('div', { cls:'gc-bar-fill' }).style.width = coPct+'%';
  const mkMeta = (k,v)=>{ const r=opMeta.createEl('div',{cls:'gc-op-meta-row'}); r.createSpan({text:k}); r.createEl('b',{text:v}); };
  mkMeta('Progress', coPct+'%');
  mkMeta('Files', String(coFiles.length));
  mkMeta('Last Session', newest ? fmtDate(toISO(newest)) : '—');
  op.style.cursor='pointer';
  op.addEventListener('click', () => open(CREATIVE_OP.hubFile));
} else {
  // Fallback: Recent Activity panel
  op.createEl('div', { cls:'gc-panel-title', text:'Recent Activity' });
  const recent = dv.pages('!"Templates"').sort(p=>p.file.mtime,'desc').slice(0,6);
  for (const p of recent) {
    const r = op.createEl('div', { cls:'gc-prio' });
    r.createEl('span', { cls:'gc-dot gc-dot--cyan' });
    r.createEl('span', { cls:'gc-prio-txt', text:p.file.name });
    r.createEl('span', { cls:'gc-prio-date', text:fmtDate(toISO(p.file.mtime)) });
    r.addEventListener('click', () => open(p.file.path));
  }
}

// Domains
const domPanel = left.createEl('div', { cls:'gc-panel' });
domPanel.createEl('div', { cls:'gc-panel-title', text:'Domains' });
const dgrid = domPanel.createEl('div', { cls:'gc-domains' });
for (const d of DOMAINS) {
  const count = dv.pages('"'+d.folder+'"').length;
  const card = dgrid.createEl('a', { cls:'gc-domain' });
  card.createEl('div', { cls:'gc-domain-ico', text:d.ico });
  card.createEl('div', { cls:'gc-domain-name', text:d.name });
  card.createEl('div', { cls:'gc-domain-desc', text:d.desc });
  const foot = card.createEl('div', { cls:'gc-domain-foot' });
  foot.createEl('span', { cls:'gc-dot gc-dot--'+(d.dot||'muted') });
  foot.createSpan({ text:count+' notes' });
  card.addEventListener('click', (e)=>{ e.preventDefault(); open(d.file); });
}

// Active Projects
const projPanel = left.createEl('div', { cls:'gc-panel' });
projPanel.createEl('div', { cls:'gc-panel-title', text:'Active Projects' });
const ptable = projPanel.createEl('div', { cls:'gc-ptable' });
const head = ptable.createEl('div', { cls:'gc-prow gc-prow--head' });
['Project','Status','Progress','Due Date',''].forEach(h=>head.createEl('span',{text:h}));
const statusLabels = { 'not-started':'Not Started','working':'Working','completed':'Completed','late':'Late' };
const PROJ_LIMIT = 10;
const shownProjects = projects.slice(0, PROJ_LIMIT);
for (const p of shownProjects) {
  const row = ptable.createEl('div', { cls:'gc-prow' });
  const nm = row.createEl('a', { cls:'gc-pname', text:p.file.name });
  nm.addEventListener('click', (e)=>{ e.preventDefault(); open(p.file.path); });
  const pastDue = p.deadline && new Date(p.deadline) < new Date(new Date().toDateString());
  let st = (p.status && statusLabels[p.status]) ? p.status : 'not-started';
  if (pastDue && st!=='completed') st = 'late';
  row.createEl('span', { cls:'gc-pstatus gc-pstatus--'+st.replace('-',''), text:statusLabels[st] });
  const total = p.file.tasks ? p.file.tasks.length : 0;
  const done = p.file.tasks ? p.file.tasks.filter(t=>t.completed).length : 0;
  const pct = total ? Math.round(done/total*100) : 0;
  const mini = row.createEl('div', { cls:'gc-pmini' });
  mini.createEl('div', { cls:'gc-bar' }).createEl('div', { cls:'gc-bar-fill' }).style.width = pct+'%';
  mini.createEl('span', { text: total ? pct+'%' : '—' });
  row.createEl('span', { cls:'gc-pdue', text: p.deadline ? fmtDate(toISO(p.deadline)) : '—' });
  const ob = row.createEl('a', { cls:'gc-popen', text:'⬈' });
  ob.addEventListener('click', (e)=>{ e.preventDefault(); open(p.file.path); });
}
if (projects.length===0) ptable.createEl('div', { cls:'gc-empty', text:'No active projects.' });
else if (projects.length > PROJ_LIMIT) ptable.createEl('div', { cls:'gc-empty', text:'+ '+(projects.length-PROJ_LIMIT)+' more — showing soonest '+PROJ_LIMIT });

// ── RIGHT RAIL ──────────────────────────────────────────────────────────────
const _wd = now.getDay();
const _sun = new Date(now); _sun.setDate(now.getDate() - _wd);
const _sat = new Date(_sun); _sat.setDate(_sun.getDate() + 6);
const weekStart = toISO(_sun), weekEnd = toISO(_sat);
let winsCount = 0, openLoops = 0;
for (const page of dv.pages('!"Templates"')) {
  if (!page.file.tasks) continue;
  for (const t of page.file.tasks) {
    const raw = t.text || '';
    const lm = raw.match(/\[\[(\d{4}-\d{2}-\d{2})\]\]/);
    if (t.completed) {
      const cm = raw.match(/✅\s*(\d{4}-\d{2}-\d{2})/);
      const d = cm ? cm[1] : (lm ? lm[1] : null);
      if (d && d >= weekStart && d <= weekEnd) winsCount++;
    } else if (lm && lm[1] <= weekEnd) {
      openLoops++;
    }
  }
}
const dueThisWeek = projects.where(p => { const d = toISO(p.deadline); return d && d >= weekStart && d <= weekEnd; }).length;

const sm = rail.createEl('div', { cls:'gc-panel' });
sm.createEl('div', { cls:'gc-panel-title', text:'System Metrics' });
for (const g of [
  { count:winsCount,       target:20, color:'#6fcf97', label:'Wins',            unit:'this week' },
  { count:dueThisWeek,     target:8,  color:'#e0b15a', label:'Due This Week',    unit:'deadlines' },
  { count:projects.length, target:12, color:'#5fd0c5', label:'Active Projects',  unit:'tracked' },
  { count:unprocessed,     target:10, color:'#e0b15a', label:'Inbox Queue',      unit:'unprocessed' },
]) {
  const item = sm.createEl('div', { cls:'gc-sm-item' });
  gauge(item, Math.min(100, g.target ? g.count/g.target*100 : 0), String(g.count), g.color);
  const r = item.createEl('div', { cls:'gc-sm-right' });
  r.createEl('div', { cls:'gc-sm-label', text:g.label });
  if (g.unit) r.createEl('div', { cls:'gc-sm-unit', text:g.unit });
  spark(r, g.color);
}

const wr = rail.createEl('div', { cls:'gc-panel' });
wr.createEl('div', { cls:'gc-panel-title', text:'Weekly Review' });
const wrFiles = dv.pages('"'+WEEKLY_REVIEW_FOLDER+'"').where(p=>/\d{4}-\d{2}-\d{2}/.test(p.file.name)).sort(p=>p.file.name,'desc');
let lastReview = '—';
if (wrFiles.length) { const m = wrFiles[0].file.name.match(/(\d{4}-\d{2}-\d{2})/); if (m) { const d = Math.floor((new Date(todayISO)-new Date(m[1]))/86400000); lastReview = d<=0?'Today':(d===1?'Yesterday':d+' days ago'); } }
const kv1 = wr.createEl('div', { cls:'gc-kv' }); kv1.createSpan({ text:'Last Review' }); kv1.createEl('b', { text:lastReview });
const kv2 = wr.createEl('div', { cls:'gc-kv' }); kv2.createSpan({ text:'Open Loops' }); kv2.createEl('b', { text:String(openLoops) });
const wrBtn = wr.createEl('a', { cls:'gc-rail-btn', text:'Open Review Note' });
wrBtn.addEventListener('click', (e)=>{ e.preventDefault(); open(WEEKLY_REVIEW_HUB); });

const ql = rail.createEl('div', { cls:'gc-panel' });
ql.createEl('div', { cls:'gc-panel-title', text:'Quick Launch' });
const launch = ql.createEl('div', { cls:'gc-launch' });
for (const b of QUICK_LAUNCH) {
  const el = launch.createEl('a', { cls:'gc-launch-btn' });
  el.createEl('span', { text:b.ico }); el.createEl('span', { text:b.label });
  el.addEventListener('click', (e)=>{ e.preventDefault(); open(b.file); });
}

// Footer
const footer = root.createEl('div', { cls:'gc-footer' });
const fq = footer.createEl('div', { cls:'gc-footer-quote' });
fq.createSpan({ text:'— ' }); fq.createEl('b', { text:FOOTER_QUOTE.text }); fq.createSpan({ text:' —  '+FOOTER_QUOTE.author });
const fs = footer.createEl('div', { cls:'gc-footer-sys' });
fs.createSpan({ text:'Vault Status:' }); fs.createEl('b', { text:'Healthy' }); fs.createEl('span', { cls:'gc-dot gc-dot--green' });

} catch (err) {
  dv.paragraph('⚠️ Grimoire Command Interface error: ' + err.message);
  console.error(err);
}
```
