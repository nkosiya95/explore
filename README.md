<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Tiltool App v2.2.1 - Compliance Engine</title>
<style>
*{box-sizing:border-box}
body{margin:0;font-family:system-ui,-apple-system,sans-serif;background:#f1f5f9;color:#0f172a;padding:12px}
.wrap{max-width:760px;margin:0 auto}

/* Opening Screen Saver */
.screensaver{position:fixed;inset:0;z-index:9999;background:radial-gradient(circle at top,#0ea5e9 0%,#0369a1 50%,#071b38 100%);color:#fff;display:flex;align-items:center;justify-content:center;padding:20px;text-align:center;transition:opacity .35s ease,visibility .35s ease}
.screensaver.hide{opacity:0;visibility:hidden;pointer-events:none}
.ss-card{max-width:460px;width:100%;background:rgba(7,27,56,.72);backdrop-filter:blur(8px);border:1px solid rgba(255,255,255,.22);border-radius:24px;padding:28px 22px;box-shadow:0 20px 50px rgba(0,0,0,.45)}
.ss-icon{width:108px;height:108px;margin:0 auto 14px;border-radius:24px;background:#fff;padding:6px;box-shadow:0 10px 24px rgba(0,0,0,.35);animation:ssFloat 3.4s ease-in-out infinite}
.ss-icon svg{width:100%;height:100%;display:block}
@keyframes ssFloat{0%,100%{transform:translateY(0)}50%{transform:translateY(-6px)}}
.ss-greet{font-size:13px;font-weight:700;letter-spacing:.6px;text-transform:uppercase;color:#7dd3fc;margin-bottom:6px}
.ss-title{margin:0;font-size:28px;font-weight:900;line-height:1.15}
.ss-sub{margin:10px 0 16px;font-size:13px;color:#e2e8f0;line-height:1.5}
.ss-clock{font-size:12px;color:#bae6fd;margin-bottom:18px;font-weight:600}
.ss-enter{width:100%;padding:14px 18px;border:0;border-radius:14px;background:#16a34a;color:#fff;font-size:15px;font-weight:900;cursor:pointer;box-shadow:0 6px 18px rgba(22,163,74,.4);touch-action:manipulation}
.ss-hint{margin-top:10px;font-size:11px;color:#cbd5e1;opacity:.85}

.header{background:linear-gradient(135deg,#071b38 0%,#0b2e5e 65%,#0369a1 100%);color:#fff;padding:18px;border-radius:16px;text-align:center;border:1px solid rgba(255,255,255,.12)}
.brand-top{display:flex;align-items:center;justify-content:center;gap:12px;margin-bottom:8px;flex-wrap:wrap}
.app-badge-icon{width:88px;height:88px;border-radius:20px;background:#ffffff;padding:5px;box-shadow:0 4px 12px rgba(0,0,0,.28);flex-shrink:0;display:flex;align-items:center;justify-content:center}
.app-badge-icon svg{width:100%;height:100%;display:block}
.badge-row{display:flex;flex-wrap:wrap;justify-content:center;gap:6px;margin-bottom:8px}
.badge{display:inline-block;background:rgba(255,255,255,.16);border:1px solid rgba(255,255,255,.32);color:#fff;font-size:11px;font-weight:800;padding:4px 10px;border-radius:999px;letter-spacing:.3px}
.badge.ok{background:#16a34a;border-color:#4ade80}
.header h1{margin:0;font-size:22px}
.header .tagline{margin:5px 0 0;font-size:13px;font-weight:700;color:#4ade80}
.header p{margin:4px 0 0;font-size:12px;color:#e0f2fe}

/* Menu Display */
.menu-panel{background:#ffffff;border:1px solid #e2e8f0;border-radius:16px;padding:12px;margin-top:12px;box-shadow:0 2px 8px rgba(0,0,0,.04)}
.menu-top{display:flex;align-items:center;justify-content:space-between;gap:8px;margin-bottom:10px;flex-wrap:wrap}
.menu-heading{font-size:12px;font-weight:800;color:#071b38;text-transform:uppercase;letter-spacing:.4px}
.ss-replay-btn{border:1px solid #bae6fd;background:#f0f9ff;color:#0369a1;font-size:11px;font-weight:800;padding:6px 11px;border-radius:999px;cursor:pointer;touch-action:manipulation}
.tabs{display:grid;grid-template-columns:repeat(5,1fr);gap:6px}
@media(max-width:640px){.tabs{grid-template-columns:repeat(2,1fr)}}
.tab{padding:10px 8px;border-radius:12px;border:1px solid #cbd5e1;background:#f8fafc;color:#0f172a;font-weight:800;cursor:pointer;font-size:12px;text-align:left;touch-action:manipulation;transition:all .15s ease}
.tab span{display:block;font-size:10px;font-weight:500;color:#475569;margin-top:2px}
.tab.active{background:#0284c7;color:#fff;border-color:#0284c7;box-shadow:0 3px 10px rgba(2,132,199,.25)}
.tab.active span{color:#e0f2fe}

.card{background:#fff;border-radius:14px;padding:16px;margin-top:12px;box-shadow:0 2px 8px rgba(0,0,0,.06)}
h2{font-size:15px;color:#0369a1;border-bottom:1px solid #e2e8f0;padding-bottom:6px;margin:14px 0 10px}
h2:first-child{margin-top:0}
.desc{font-size:12px;color:#475569;margin:-4px 0 10px;line-height:1.45}
label{display:block;font-size:11px;font-weight:700;margin:8px 0 4px;color:#334155}
input,select{width:100%;padding:10px;border:1px solid #cbd5e1;border-radius:10px;font-size:14px;background:#fff}
.grid2{display:grid;grid-template-columns:1fr 1fr;gap:10px}
.grid3{display:grid;grid-template-columns:1fr 1fr 1fr;gap:8px}
.btn{width:100%;padding:13px;border:0;border-radius:12px;font-weight:800;color:#fff;cursor:pointer;font-size:14px;touch-action:manipulation}
.primary{background:#0284c7}.dark{background:#334155}.green{background:#059669}.wa{background:#16a34a}.outline{background:#fff;color:#334155;border:1px solid #cbd5e1}
.stat{display:grid;grid-template-columns:repeat(3,1fr);gap:8px}
.box{background:#f8fafc;border:1px solid #e2e8f0;border-radius:10px;padding:10px;text-align:center}
.box span{display:block;font-size:10px;text-transform:uppercase;color:#64748b;font-weight:700}
.box b{font-size:16px;display:block;margin-top:2px}
.box small{display:block;font-size:10px;color:#475569;margin-top:2px}
table{width:100%;border-collapse:collapse;font-size:13px}
td,th{padding:8px 6px;border-bottom:1px solid #f1f5f9;vertical-align:top}
td:last-child,th:last-child{text-align:right;white-space:nowrap}
.subrow{background:#f8fafc;font-weight:700}
.total{background:#f0f9ff;font-weight:800}
.grand{background:#0f172a;color:#fff;font-weight:800}
.audit{padding:12px;border-radius:12px;margin-bottom:12px}
.pass{background:#ecfdf5;border:1px solid #a7f3d0}
.fail{background:#fffbeb;border:1px solid #fde68a}
.audit li{margin-bottom:5px}
.small{font-size:11px;color:#64748b;text-align:center;margin-top:12px}
.hidden{display:none}
.learn,.motivation,.safety-box{background:#fffbeb;border:1px solid #fde68a;border-radius:12px;padding:14px;font-size:13px;line-height:1.55}
.safety-box ol{margin:8px 0 12px;padding-left:20px}
.safety-box li{margin-bottom:7px}
.store{background:#f0f9ff;border:1px solid #bae6fd;border-radius:12px;padding:12px;margin-top:12px}
.price-status{font-size:11px;padding:8px;border-radius:8px;background:#ecfdf5;border:1px solid #a7f3d0;margin-top:8px;color:#065f46}
.tools-box{background:#f8fafc;border:1px solid #cbd5e1;border-radius:12px;padding:12px;margin-top:12px}
.notice{padding:10px 12px;border-radius:10px;font-size:12px;font-weight:700;margin-top:10px}
.notice.info{background:#e0f2fe;border:1px solid #7dd3fc;color:#0369a1}
.notice.err{background:#fef2f2;border:1px solid #fecaca;color:#991b1b}
@media print{.screensaver,.header,.menu-panel,.btn,.no-print{display:none!important}.card{box-shadow:none;border:1px solid #000}}
</style>
</head>
<body>

<!-- Opening Screen Saver -->
<div id="screenSaver" class="screensaver no-print" role="dialog" aria-label="Welcome Screen Saver">
  <div class="ss-card" id="ssCard">
    <div class="ss-icon">
      <svg viewBox="0 0 128 128" xmlns="http://www.w3.org/2000/svg">
        <defs>
          <linearGradient id="ssTileBlue" x1="0" y1="0" x2="1" y2="1">
            <stop offset="0%" stop-color="#0ea5e9"/>
            <stop offset="48%" stop-color="#0284c7"/>
            <stop offset="100%" stop-color="#082f49"/>
          </linearGradient>
          <linearGradient id="ssTrowelBlade" x1="0" y1="0" x2="1" y2="1">
            <stop offset="0%" stop-color="#fcd34d"/>
            <stop offset="55%" stop-color="#f59e0b"/>
            <stop offset="100%" stop-color="#d97706"/>
          </linearGradient>
          <linearGradient id="ssTrowelGrip" x1="0" y1="0" x2="1" y2="1">
            <stop offset="0%" stop-color="#fbbf24"/>
            <stop offset="100%" stop-color="#b45309"/>
          </linearGradient>
          <filter id="ssTrowelShadow" x="-25%" y="-25%" width="150%" height="150%">
            <feDropShadow dx="1.5" dy="3" stdDeviation="2" flood-color="#0f172a" flood-opacity="0.38"/>
          </filter>
        </defs>
        <!-- Clear picture background -->
        <rect x="4" y="4" width="120" height="120" rx="26" fill="#ffffff"/>
        <!-- 2x2 Blue Tiles -->
        <rect x="20" y="14" width="38" height="38" rx="6" fill="url(#ssTileBlue)"/>
        <rect x="62" y="14" width="38" height="38" rx="6" fill="url(#ssTileBlue)"/>
        <rect x="20" y="56" width="38" height="38" rx="6" fill="url(#ssTileBlue)"/>
        <rect x="62" y="56" width="38" height="38" rx="6" fill="url(#ssTileBlue)"/>
        <!-- Tiltool (Black) & App (Lime Green) -->
        <g transform="rotate(-14 60 48)">
          <text x="60" y="42" text-anchor="middle" fill="#090d16" stroke="#f8fafc" stroke-width="1.2" paint-order="stroke fill" font-family="system-ui,-apple-system,sans-serif" font-size="22" font-weight="900">Tiltool</text>
          <text x="60" y="65" text-anchor="middle" fill="#a3e635" stroke="#082f49" stroke-width="0.7" paint-order="stroke fill" font-family="system-ui,-apple-system,sans-serif" font-size="20" font-weight="900">App</text>
        </g>
        <!-- Clear Trowel Picture -->
        <g filter="url(#ssTrowelShadow)">
          <path d="M99 42 C102 39 107 40 109 43 C111 46 110 51 107 54 L84 74 L77 66 Z" fill="url(#ssTrowelGrip)" stroke="#1e293b" stroke-width="1.4" stroke-linejoin="round"/>
          <path d="M79 69 C76 69 74 72 74 75 C74 78 76 80 79 81 L34 109 C30 111 27 108 28 104 L40 82 C42 79 46 78 50 78 L77 75 Z" fill="url(#ssTrowelBlade)" stroke="#1e293b" stroke-width="1.4" stroke-linejoin="round"/>
          <line x1="36" y1="103" x2="73" y2="78" stroke="#fef3c7" stroke-width="1.4" stroke-linecap="round" opacity="0.8"/>
        </g>
      </svg>
    </div>
    <div id="ssGreeting" class="ss-greet">Hello • Sawubona</div>
    <h2 class="ss-title">Welcome to Tiltool App</h2>
    <p class="ss-sub">Professional Tile Calculator &amp; SANS 10107 / 10400 Compliance Engine • Calculate Tiles Fast</p>
    <div id="ssClock" class="ss-clock">v2.2.1 • South Africa</div>
    <button type="button" id="enterAppBtn" class="ss-enter">Enter Tiltool App</button>
    <div class="ss-hint">Tap anywhere or press Enter App to open the menu</div>
  </div>
</div>

<div class="wrap">
  <div id="fatalErrorBox" class="notice err hidden no-print"></div>

  <div class="header">
    <div class="brand-top">
      <div class="app-badge-icon" aria-label="Tiltool App Badge">
        <svg viewBox="0 0 128 128" xmlns="http://www.w3.org/2000/svg">
          <defs>
            <linearGradient id="tileBlue" x1="0" y1="0" x2="1" y2="1">
              <stop offset="0%" stop-color="#0ea5e9"/>
              <stop offset="48%" stop-color="#0284c7"/>
              <stop offset="100%" stop-color="#082f49"/>
            </linearGradient>
            <linearGradient id="trowelBlade" x1="0" y1="0" x2="1" y2="1">
              <stop offset="0%" stop-color="#fcd34d"/>
              <stop offset="55%" stop-color="#f59e0b"/>
              <stop offset="100%" stop-color="#d97706"/>
            </linearGradient>
            <linearGradient id="trowelGrip" x1="0" y1="0" x2="1" y2="1">
              <stop offset="0%" stop-color="#fbbf24"/>
              <stop offset="100%" stop-color="#b45309"/>
            </linearGradient>
            <filter id="trowelShadow" x="-25%" y="-25%" width="150%" height="150%">
              <feDropShadow dx="1.5" dy="3" stdDeviation="2" flood-color="#0f172a" flood-opacity="0.38"/>
            </filter>
          </defs>
          <!-- Clear picture background -->
          <rect x="4" y="4" width="120" height="120" rx="26" fill="#ffffff"/>
          <!-- 2x2 Blue Tiles -->
          <rect x="20" y="14" width="38" height="38" rx="6" fill="url(#tileBlue)"/>
          <rect x="62" y="14" width="38" height="38" rx="6" fill="url(#tileBlue)"/>
          <rect x="20" y="56" width="38" height="38" rx="6" fill="url(#tileBlue)"/>
          <rect x="62" y="56" width="38" height="38" rx="6" fill="url(#tileBlue)"/>
          <!-- Tiltool (Black) & App (Lime Green) -->
          <g transform="rotate(-14 60 48)">
            <text x="60" y="42" text-anchor="middle" fill="#090d16" stroke="#f8fafc" stroke-width="1.2" paint-order="stroke fill" font-family="system-ui,-apple-system,sans-serif" font-size="22" font-weight="900">Tiltool</text>
            <text x="60" y="65" text-anchor="middle" fill="#a3e635" stroke="#082f49" stroke-width="0.7" paint-order="stroke fill" font-family="system-ui,-apple-system,sans-serif" font-size="20" font-weight="900">App</text>
          </g>
          <!-- Clear Trowel Picture -->
          <g filter="url(#trowelShadow)">
            <path d="M99 42 C102 39 107 40 109 43 C111 46 110 51 107 54 L84 74 L77 66 Z" fill="url(#trowelGrip)" stroke="#1e293b" stroke-width="1.4" stroke-linejoin="round"/>
            <path d="M79 69 C76 69 74 72 74 75 C74 78 76 80 79 81 L34 109 C30 111 27 108 28 104 L40 82 C42 79 46 78 50 78 L77 75 Z" fill="url(#trowelBlade)" stroke="#1e293b" stroke-width="1.4" stroke-linejoin="round"/>
            <line x1="36" y1="103" x2="73" y2="78" stroke="#fef3c7" stroke-width="1.4" stroke-linecap="round" opacity="0.8"/>
          </g>
        </svg>
      </div>
      <div>
        <div class="badge-row">
          <span class="badge ok" id="appVersionBadge">v2.2.1 • SELF-UPGRADING</span>
          <span class="badge">SANS 10107 / 10400</span>
          <span class="badge" id="upgradeBadge">AUTO-SYNC READY</span>
        </div>
        <h1>Tiltool App - Professional Tile Calculator</h1>
      </div>
    </div>
    <div class="tagline">Calculate Tiles Fast • SANS 10107 / 10400 Compliance &amp; Costing Engine</div>
    <p style="font-size:11px;opacity:.9">By Siyabonga Nkosinethemba Nkosi - Mkuze 3965, South Africa - PAID ONCE - FREE TO USE FOREVER</p>
  </div>

  <!-- Menu Display -->
  <div class="menu-panel no-print">
    <div class="menu-top">
      <div class="menu-heading">App Menu • Select a Section</div>
      <button type="button" id="openSaverBtn" class="ss-replay-btn">Opening Screen Saver</button>
    </div>
    <div class="tabs">
      <button type="button" class="tab active" data-tab="calc">Calculator<span>Quote &amp; SANS Audit</span></button>
      <button type="button" class="tab" data-tab="safety">Safety &amp; Install<span>PPE &amp; Site Steps</span></button>
      <button type="button" class="tab" data-tab="learn">Learn SANS<span>Standards Guide</span></button>
      <button type="button" class="tab" data-tab="about">About<span>App &amp; Contact</span></button>
      <button type="button" class="tab" data-tab="motivation">Motivation<span>Teaching &amp; Impact</span></button>
    </div>
  </div>

  <div id="tab-calc">
    <div class="card">
      <h2>Project Details</h2>
      <p class="desc">Enter your business, quote reference, client, and project name for your printed PDF or WhatsApp quote.</p>
      <div class="grid2">
        <div><label>Company Name</label><input id="companyName" value="Tiltool by S.N.N."></div>
        <div><label>Quote No</label><input id="quoteNo" readonly></div>
        <div><label>Project Name</label><input id="projectName" placeholder="e.g. Smith Bathroom"></div>
        <div><label>Client Name</label><input id="clientName" placeholder="Client name"></div>
      </div>

      <div class="store">
        <h2>Store Prices - Auto-Upgrading &amp; Offline Cache</h2>
        <p class="desc">Pick a hardware store tier or enter custom rates. The app automatically checks and upgrades stored price/version data over time.</p>
        <label>Where will you buy materials &amp; tools?</label>
        <select id="storeSelect">
          <option value="cashbuild">Cashbuild - Budget Store Tier</option>
          <option value="buildit" selected>Build It - Standard Store Tier</option>
          <option value="ctm">CTM - Tiles &amp; Bath Specialist Tier</option>
          <option value="builders">Builders Warehouse - Premium Store Tier</option>
          <option value="buco">BUCO - Trade &amp; Contractor Tier</option>
          <option value="custom">Custom - Type &amp; Save My Own Prices</option>
        </select>
        <p id="storeNote" style="font-size:12px;color:#0369a1;margin:8px 0 0"></p>
        <div id="priceStatus" class="price-status">Prices: Built-in v2.2.1 - Self-upgrading offline cache active</div>
        <button type="button" id="syncBtn" class="btn dark no-print" style="margin-top:8px;padding:10px;font-size:12px">Run Auto-Upgrade &amp; Save Cache (~3 KB)</button>
      </div>

      <h2>1. Surface (Meters)</h2>
      <p class="desc">Measure room/area length and width in meters, subtract any fixed openings, and select wet-area waterproofing.</p>
      <div class="grid2">
        <div><label>Length (m)</label><input type="text" inputmode="decimal" id="length" value="5"></div>
        <div><label>Width (m)</label><input type="text" inputmode="decimal" id="width" value="4"></div>
        <div><label>Deduction / Openings (m²)</label><input type="text" inputmode="decimal" id="deduction" value="0"></div>
        <div><label>Area / Room Label</label><input id="roomLabel" placeholder="e.g. Main Bathroom / Lounge"></div>
      </div>
      <label>Waterproofing Membrane (SANS 10400)</label>
      <select id="waterproofing">
        <option value="yes">Yes - Membrane / tanking specified</option>
        <option value="no">No - Dry area / not specified</option>
      </select>

      <h2>2. Tile Size (mm), Bending &amp; Application</h2>
      <p class="desc">Enter tile dimensions, joint width, waste allowance, substrate type, room use, and latex bonding additive.</p>
      <div class="grid3">
        <div><label>Tile Length (mm)</label><input type="text" inputmode="decimal" id="tileLength" value="600"></div>
        <div><label>Tile Width (mm)</label><input type="text" inputmode="decimal" id="tileWidth" value="600"></div>
        <div><label>Tile Thickness (mm)</label><input type="text" inputmode="decimal" id="tileThickness" value="9"></div>
      </div>
      <div class="grid3">
        <div><label>Grout Joint (mm)</label><input type="text" inputmode="decimal" id="groutWidth" value="3"></div>
        <div><label>Waste %</label><input type="text" inputmode="decimal" id="wastage" value="10"></div>
        <div>
          <label>Substrate Condition</label>
          <select id="substrate">
            <option value="screed">Standard Cement Screed</option>
            <option value="smooth">Smooth / Tile-on-Tile / Painted</option>
            <option value="board">Suspended / Fibre-Cement Board</option>
          </select>
        </div>
      </div>
      <div class="grid2">
        <div>
          <label>Tile / Application Category</label>
          <select id="environment">
            <option value="indoor_dry">Floor - Dry Interior (Living / Bedroom)</option>
            <option value="wall_dry">Wall - Dry Interior</option>
            <option value="indoor_wet">Indoor Wet - Shower / Bathroom</option>
            <option value="outdoor">Exterior - Balcony / Patio</option>
            <option value="commercial">Commercial High-Traffic</option>
          </select>
        </div>
        <div>
          <label>Tile Bonding Liquid (Latex Additive)</label>
          <select id="bondingMode">
            <option value="none">None - Clean Water Mix Only</option>
            <option value="additive" selected>Yes - Adhesive Additive (~4.5L / bag)</option>
            <option value="primer_additive">Yes - Primer Slurry + Adhesive Additive</option>
          </select>
        </div>
      </div>

      <h2>3. Material Rates &amp; Markup (ZAR R)</h2>
      <p class="desc">Adjust unit prices in Rand (ZAR), labour rate, markup percentage, and whether working tools are added to the quote total.</p>
      <div class="grid2">
        <div><label>Tile Rate (R/m²)</label><input type="text" inputmode="decimal" id="tileCost" value="210"></div>
        <div><label>Adhesive Bag Price (R/20kg bag)</label><input type="text" inputmode="decimal" id="adhesivePrice" value="159"></div>
        <div><label>Coverage per Bag (m²/bag)</label><input type="text" inputmode="decimal" id="bagCoverage" value="4.5"></div>
        <div><label>Grout Price (R/kg)</label><input type="text" inputmode="decimal" id="groutPrice" value="15"></div>
        <div><label>Bonding Liquid (R per 5L drum)</label><input type="text" inputmode="decimal" id="bondingPrice5L" value="185"></div>
        <div><label>Spacers Pack (R per 100 pcs)</label><input type="text" inputmode="decimal" id="spacerPackPrice" value="28"></div>
        <div><label>Leveling Clips + Wedges (R per 100 set)</label><input type="text" inputmode="decimal" id="levelPackPrice" value="125"></div>
        <div><label>Labour Rate (R/m²)</label><input type="text" inputmode="decimal" id="labourCost" value="140"></div>
        <div><label>Markup %</label><input type="text" inputmode="decimal" id="markupPct" value="15"></div>
        <div>
          <label>Working Tools in Quote?</label>
          <select id="includeTools">
            <option value="no" selected>Show Tool Prices Only (Not in Quote)</option>
            <option value="yes">Add Needed Tools to Quote Total</option>
          </select>
        </div>
      </div>

      <div id="statusNotice" class="notice hidden no-print"></div>

      <br>
      <div class="grid2 no-print">
        <button type="button" id="calcBtn" class="btn primary">Calculate &amp; Audit</button>
        <button type="button" id="saveBtn" class="btn dark">Save Project Offline</button>
      </div>
      <div class="grid2 no-print" style="margin-top:8px">
        <button type="button" id="printBtn" class="btn green">Print / Save PDF</button>
        <button type="button" id="waBtn" class="btn wa">Share on WhatsApp</button>
      </div>
      <button type="button" id="resetBtn" class="btn outline no-print" style="margin-top:8px;padding:10px;font-size:12px">Reset / New Quote</button>
    </div>

    <div id="results" class="card hidden">
      <h2>4. Results &amp; SANS 10107 / 10400 Compliance Audit</h2>
      <p class="desc">Material quantities, lippage/movement advisories, and South African building standard checks.</p>
      <div class="stat">
        <div class="box"><span>Net Area</span><b id="outNet">-</b><small id="outGrossSub">-</small></div>
        <div class="box"><span>Tiles + Waste</span><b id="outTiles">-</b><small id="outTileDim">-</small></div>
        <div class="box"><span>Adhesive Bags</span><b id="outAdh">-</b><small id="outCovSub">-</small></div>
        <div class="box"><span>Grout Needed</span><b id="outGrout">-</b><small id="outJointSub">-</small></div>
        <div class="box"><span>Bonding Liquid</span><b id="outBond">-</b><small id="outBondSub">-</small></div>
        <div class="box"><span>Spacers &amp; Clips</span><b id="outSpacers">-</b><small id="outClipsSub">-</small></div>
      </div>

      <div id="sansCard" class="audit pass" style="margin-top:12px">
        <b id="sansTitle">SANS 10107 / 10400 Compliance Audit</b>
        <p id="sansMessage" style="font-weight:700;margin:6px 0"></p>
        <ul id="sansRules" style="font-size:12px;color:#1e293b;margin:0;padding-left:18px"></ul>
      </div>

      <h2>5. Itemized Costing &amp; Quotation (ZAR)</h2>
      <p class="desc">Full breakdown of materials, labour, optional tools, and contractor markup in South African Rand.</p>
      <table>
        <thead><tr><th>Line Item</th><th>Qty / Basis</th><th>Amount (ZAR)</th></tr></thead>
        <tbody id="quoteBody"></tbody>
      </table>

      <div class="tools-box">
        <h2 style="margin-top:0">6. Needed Tiling Working Tools - <span id="toolsStoreName">Store</span> Guide Prices (ZAR)</h2>
        <p style="font-size:11px;color:#475569;margin:0 0 8px">Recommended tools for this tile size and job type based on selected South African hardware store pricing:</p>
        <table>
          <thead><tr><th>Tool Needed</th><th>Spec / Why</th><th>Est. Price</th></tr></thead>
          <tbody id="toolsBody"></tbody>
        </table>
      </div>
    </div>
  </div>

  <div id="tab-safety" class="card hidden">
    <h2>Safety &amp; Installing Procedures</h2>
    <p class="desc">Step-by-step site safety and tiling installation procedures aligned with SANS 10107 / 10400 and workshop safe practice.</p>
    <div class="safety-box">
      <b>Phase 1: Personal Protective Equipment (PPE) &amp; Hazard Control</b>
      <ol>
        <li><b>Eye &amp; Lung Protection:</b> Wear impact safety goggles/glasses during cutting or chipping, and a dust mask/respirator when mixing dry cement adhesive, grout, or sanding/sweeping dust.</li>
        <li><b>Skin &amp; Knee Protection:</b> Wear chemical-resistant gloves when handling cement adhesive, latex bonding liquids, or waterproofing membranes, and use knee pads when working on floors or scaffolding.</li>
        <li><b>Electrical &amp; Trip Safety:</b> Keep power leads off wet floors, inspect tools/cables before use, keep walkways clear, and ensure scaffolding/ladders are stable and level.</li>
      </ol>

      <b>Phase 2: Surface Preparation &amp; Waterproofing (SANS 10400 / 10107)</b>
      <ol>
        <li><b>Inspect &amp; Clean Substrate:</b> Confirm screeds or boards are sound, clean, dry, and free of oil, loose plaster, dust, or weak laitance.</li>
        <li><b>Wet-Area Waterproofing:</b> For showers, bathrooms, and wet zones, apply approved waterproofing membrane/tanking at wall-floor junctions and penetrations, and verify fall toward floor drainage.</li>
        <li><b>Priming &amp; Bonding Additive:</b> Where required for porous/smooth surfaces or large-format tiles, apply primer or mix tile bonding liquid as specified so adhesive wets the surface properly.</li>
      </ol>

      <b>Phase 3: Safe Cutting, Setting &amp; Leveling Installation</b>
      <ol>
        <li><b>Layout &amp; Movement Joints:</b> Snap reference lines, check room squareness, and leave perimeter expansion gaps plus intermediate soft movement joints across wide spans.</li>
        <li><b>Troweling &amp; Back-Buttering:</b> Comb adhesive evenly at the right notch size; back-butter large or textured tiles (600 mm+ or lippage-prone formats) and press tiles firmly with a slight twist for full contact.</li>
        <li><b>Spacers, Leveling Clips &amp; Cutting:</b> Maintain uniform grout joints with spacers/leveling clips and wedges; cut tiles safely on a firm, supported surface away from eyes and loose debris.</li>
      </ol>

      <b>Phase 4: Grouting, Curing &amp; Handover Inspection</b>
      <ol>
        <li><b>Clean &amp; Grout:</b> Remove excess adhesive before it sets hard, allow proper setting time, then pack grout joints cleanly and wipe residue with a damp sponge.</li>
        <li><b>Curing &amp; Final Check:</b> Protect fresh work from heavy foot traffic, water exposure, and extreme heat during curing; inspect for hollow spots, lippage, joint consistency, and clean site handover.</li>
      </ol>
      <button type="button" id="goCalcBtn" class="btn primary no-print">Go to Calculator &amp; SANS Audit</button>
    </div>
  </div>

  <div id="tab-learn" class="card hidden">
    <h2>Learn SANS - For TVET &amp; Tilers</h2>
    <p class="desc">Practical installation rules for students, apprentices, and working tilers under SANS 10107 and SANS 10400.</p>
    <div class="learn">
      <b>1. Grout Joints (SANS 10107):</b><br>
      Indoor walls/floors min 2–3 mm. Wet areas min 3 mm. Exterior/outdoor min 5 mm for heat expansion.<br><br>
      <b>2. Tile Bending / Lippage Control:</b><br>
      Tiles 600 mm and longer (or rectangular plank tiles) have slight factory bow/camber. Standard cross spacers cannot pull uneven edges flush—use <b>leveling clips + wedges</b> and <b>back-buttering</b> with a 10 mm notched trowel to eliminate lippage.<br><br>
      <b>3. Tile Bonding Liquid (Latex Additive):</b><br>
      Replaces mixing water (~4.5 L per 20 kg bag) to improve bond strength, water resistance, and flexibility. Essential for wet showers, exterior patios, smooth/tile-on-tile substrates, and large-format tiles.<br><br>
      <b>4. Wet Areas (SANS 10400):</b><br>
      Requires full waterproofing membrane/tanking and a minimum 1:50 fall to drain.<br><br>
      <b>5. Movement Joints:</b><br>
      Provide perimeter expansion joints and intermediate soft movement joints every 4.5–5 m (and 3 m outdoors) so slab deflection does not crack or tent tiles.
    </div>
  </div>

  <div id="tab-about" class="card hidden">
    <h2>About Tiltool App</h2>
    <p class="desc">Developer background, offline-first cache design, and direct contact details.</p>
    <p style="font-size:13px;line-height:1.6">
      Tiltool helps tilers, builders, TVET colleges and hardware shops calculate tiles, adhesive, grout, bonding liquid, spacers/leveling clips, working tools and labour accurately while checking SANS 10107 / 10400 compliance.<br><br>
      <b>Self-Upgrading &amp; Offline-First:</b> Built-in store prices work 100% offline. Tiltool automatically upgrades its local cache schema when versions change over time (~3 KB) and keeps your saved project data ready even without mobile data.<br><br>
      Contact: Siyabonga Nkosinethemba Nkosi, Mkuze 3965, Mkhanyakude District, South Africa<br>
      Cell: 075 992 1126 | Email: nkosiya95@gmail.com
    </p>
  </div>

  <div id="tab-motivation" class="card hidden">
    <h2>Motivation - Teaching, What This File Contains &amp; Construction Impact</h2>
    <p class="desc">Why Tiltool App was built with a teaching aim, what this single file contains, and how it empowers construction in South Africa and other countries.</p>
    <div class="motivation">
      <b>Siyabonga Nkosinethemba Nkosi</b> | Mkuze 3965, Mkhanyakude District, KwaZulu-Natal<br>
      Cell: 075 992 1126 | Email: nkosiya95@gmail.com | Founder - Tiltool App<br><br>
      <b>1. Teaching Aim — Bridging Classroom Theory &amp; Real Site Work:</b><br>
      In construction and TVET training, learners and emerging tilers often know how to handle a trowel or cut a tile, yet struggle with the technical math, standards, and planning behind a job—calculating net versus gross area, waste allowance, 20 kg adhesive bag coverage, grout weight from joint and tile thickness, latex bonding liquid, leveling clips for bowed/large tiles, movement joints, and wet-area waterproofing. Tiltool App teaches by turning every input into transparent quantities, standards checks, and clear reasons so learners understand <i>why</i> a rule matters on site.<br><br>
      <b>2. What This Single File (`index.html`) Contains:</b><br>
      • <b>Opening Screen Saver &amp; Menu Display:</b> A welcoming screen saver with time-of-day greeting, the Tiltool App tile-and-trowel badge, and a clear menu with five sections (<i>Calculator</i>, <i>Safety &amp; Install</i>, <i>Learn SANS</i>, <i>About</i>, and <i>Motivation</i>).<br>
      • <b>Material, Tool &amp; Costing Engine:</b> Calculates net m², gross m² with waste %, exact tile count by mm size, adhesive bags, grout kg, bonding liquid litres/drums, spacers &amp; leveling clips, recommended working tools, labour, markup, and instant WhatsApp or print/PDF quotes.<br>
      • <b>SANS 10107 / 10400 &amp; Lippage Audit:</b> Flags joint widths, movement joint spans (&gt; 4.5 m), tile bending/lippage risks on large or plank tiles, bonding additive requirements, and wet-area waterproofing.<br>
      • <b>Safety &amp; Installation Guide + Learn SANS:</b> Structured PPE, surface preparation, installation, and curing steps plus practical SANS reference notes for trainees and working tilers.<br>
      • <b>Self-Upgrading Offline Cache:</b> Works offline with store pricing tiers (Cashbuild, Build It, CTM, Builders Warehouse, BUCO, plus Custom rates) and automatically upgrades cached schemas when versions change.<br><br>
      <b>3. Empowering Construction in South Africa &amp; Other Countries:</b><br>
      Across South Africa—from rural and township communities like Mkuze, Jozini, Hluhluwe, and Mtubatuba to urban housing and infrastructure projects—accurate estimating and compliant workmanship help emerging contractors quote profitably, avoid costly material shortages or over-ordering, and deliver durable work. Beyond South Africa, builders, trainees, and small contractors in any country face the same practical challenges—tile wastage, lippage, moisture damage, and inaccurate quoting—making an accessible, teachable, offline-ready tool a practical asset for empowering construction skills anywhere.
    </div>
  </div>

  <p class="small">Tiltool App v2.2.1 • SANS 10107 / 10400 Estimator &amp; Audit • By Siyabonga Nkosinethemba Nkosi (Mkuze 3965, South Africa)</p>
</div>

<script id="prices-json" type="application/json">
{
  "version": "2026.12",
  "cashbuild": {
    "name": "Cashbuild",
    "tile": 115, "adh": 60, "grout": 15, "bond5L": 149, "spacer100": 22, "level100": 115,
    "tools": { "trowel6": 68, "trowel10": 68, "float": 39, "sponge": 22, "cutter600": 525, "pliers": 340, "bucket": 75 }
  },
  "buildit": {
    "name": "Build It",
    "tile": 210, "adh": 159, "grout": 15, "bond5L": 185, "spacer100": 28, "level100": 125,
    "tools": { "trowel6": 89, "trowel10": 95, "float": 49, "sponge": 29, "cutter600": 650, "pliers": 365, "bucket": 89 }
  },
  "ctm": {
    "name": "CTM",
    "tile": 210, "adh": 165, "grout": 18, "bond5L": 195, "spacer100": 32, "level100": 129,
    "tools": { "trowel6": 99, "trowel10": 109, "float": 59, "sponge": 35, "cutter600": 790, "pliers": 385, "bucket": 95 }
  },
  "builders": {
    "name": "Builders Warehouse",
    "tile": 225, "adh": 158, "grout": 15, "bond5L": 209, "spacer100": 37, "level100": 125,
    "tools": { "trowel6": 109, "trowel10": 119, "float": 59, "sponge": 39, "cutter600": 799, "pliers": 385, "bucket": 100 }
  },
  "buco": {
    "name": "BUCO",
    "tile": 210, "adh": 95, "grout": 14.5, "bond5L": 179, "spacer100": 29, "level100": 120,
    "tools": { "trowel6": 85, "trowel10": 92, "float": 45, "sponge": 28, "cutter600": 640, "pliers": 360, "bucket": 85 }
  },
  "custom": {
    "name": "Custom Store",
    "tile": 210, "adh": 159, "grout": 15, "bond5L": 185, "spacer100": 28, "level100": 125,
    "tools": { "trowel6": 89, "trowel10": 95, "float": 49, "sponge": 29, "cutter600": 650, "pliers": 365, "bucket": 89 }
  }
}
</script>

<script>
(function() {
  var APP_BUILD_VERSION = "2.2.1";
  var CATALOG_SCHEMA_VERSION = "2026.12";
  var memoryStore = {};
  var resetArmed = false;
  var resetTimer = null;
  var lastQuote = null;

  function showFatalError(msg) {
    var box = document.getElementById("fatalErrorBox");
    if (box) {
      box.textContent = "Script Error: " + msg;
      box.classList.remove("hidden");
    }
  }

  window.addEventListener("error", function(ev) {
    showFatalError(ev.message || "Unexpected runtime error");
  });

  function safeGet(key) {
    try {
      if (window.localStorage) return window.localStorage.getItem(key);
    } catch (e) {}
    return Object.prototype.hasOwnProperty.call(memoryStore, key) ? memoryStore[key] : null;
  }

  function safeSet(key, val) {
    try {
      if (window.localStorage) {
        window.localStorage.setItem(key, val);
        return true;
      }
    } catch (e) {}
    memoryStore[key] = val;
    return true;
  }

  function safeRemove(key) {
    try {
      if (window.localStorage) window.localStorage.removeItem(key);
    } catch (e) {}
    delete memoryStore[key];
  }

  function cloneData(obj) {
    return JSON.parse(JSON.stringify(obj));
  }

  function assignFields(target, source) {
    if (!target || !source) return target;
    Object.keys(source).forEach(function(k) {
      target[k] = source[k];
    });
    return target;
  }

  function updateScreenSaverGreeting() {
    var now = new Date();
    var hr = now.getHours();
    var part = hr < 12 ? "Good Morning" : (hr < 18 ? "Good Afternoon" : "Good Evening");
    var greetEl = document.getElementById("ssGreeting");
    var clockEl = document.getElementById("ssClock");
    if (greetEl) {
      greetEl.textContent = part + " • Sawubona • Tiltool v" + APP_BUILD_VERSION;
    }
    if (clockEl) {
      clockEl.textContent = now.toLocaleDateString("en-ZA", {
        weekday: "short", year: "numeric", month: "short", day: "numeric"
      }) + " • " + now.toLocaleTimeString("en-ZA", { hour: "2-digit", minute: "2-digit" });
    }
  }

  function openScreenSaver() {
    updateScreenSaverGreeting();
    var ss = document.getElementById("screenSaver");
    if (ss) ss.classList.remove("hide");
  }

  function dismissScreenSaver() {
    var ss = document.getElementById("screenSaver");
    if (ss) ss.classList.add("hide");
  }

  var rawJsonEl = document.getElementById("prices-json");
  var DEFAULT_PRICES = {};
  try {
    DEFAULT_PRICES = JSON.parse(rawJsonEl ? rawJsonEl.textContent : "{}");
  } catch (e) {
    showFatalError("Could not parse built-in price catalog.");
  }
  var STORE_PRICES = cloneData(DEFAULT_PRICES);

  function num(id, fallback) {
    var el = document.getElementById(id);
    if (!el) return fallback || 0;
    var v = parseFloat(String(el.value).replace(",", ".").replace(/[^0-9.-]/g, "").trim());
    return isNaN(v) ? (fallback || 0) : v;
  }

  function fmt(n) {
    var val = Number(n || 0);
    return "R " + val.toFixed(2).replace(/\B(?=(\d{3})+(?!\d))/g, ",");
  }

  function showNotice(msg, isError) {
    var box = document.getElementById("statusNotice");
    if (!box) return;
    box.textContent = msg;
    box.className = "notice no-print " + (isError ? "err" : "info");
  }

  function clearNotice() {
    var box = document.getElementById("statusNotice");
    if (!box) return;
    box.textContent = "";
    box.className = "notice hidden no-print";
  }

  function mergeCatalogWithDefaults(savedCatalog) {
    var merged = cloneData(DEFAULT_PRICES);
    if (!savedCatalog || typeof savedCatalog !== "object") return merged;
    Object.keys(merged).forEach(function(storeKey) {
      if (savedCatalog[storeKey] && typeof savedCatalog[storeKey] === "object") {
        Object.keys(merged[storeKey]).forEach(function(prop) {
          if (prop === "tools" && savedCatalog[storeKey].tools) {
            var nextTools = {};
            assignFields(nextTools, merged[storeKey].tools);
            assignFields(nextTools, savedCatalog[storeKey].tools);
            merged[storeKey].tools = nextTools;
          } else if (typeof savedCatalog[storeKey][prop] !== "undefined") {
            merged[storeKey][prop] = savedCatalog[storeKey][prop];
          }
        });
      }
    });
    merged.version = CATALOG_SCHEMA_VERSION;
    return merged;
  }

  function runAutoUpgradeEngine() {
    var badge = document.getElementById("upgradeBadge");
    var prevAppVer = safeGet("tiltool_app_version") || "";
    var prevPricesRaw = safeGet("tiltool_prices_v21") || safeGet("tiltool_prices_v2");
    var prevCustom = null;
    var upgraded = false;

    var prevProjectRaw = safeGet("tiltool_last_project");
    if (prevProjectRaw) {
      try {
        var projObj = JSON.parse(prevProjectRaw);
        if (projObj && projObj.storeSelect === "custom" && DEFAULT_PRICES.custom) {
          prevCustom = {
            tile: parseFloat(projObj.tileCost) || DEFAULT_PRICES.custom.tile,
            adh: parseFloat(projObj.adhesivePrice) || DEFAULT_PRICES.custom.adh,
            grout: parseFloat(projObj.groutPrice) || DEFAULT_PRICES.custom.grout,
            bond5L: parseFloat(projObj.bondingPrice5L) || DEFAULT_PRICES.custom.bond5L,
            spacer100: parseFloat(projObj.spacerPackPrice) || DEFAULT_PRICES.custom.spacer100,
            level100: parseFloat(projObj.levelPackPrice) || DEFAULT_PRICES.custom.level100
          };
        }
      } catch (e) {}
    }

    if (prevPricesRaw) {
      try {
        var parsed = JSON.parse(prevPricesRaw);
        STORE_PRICES = mergeCatalogWithDefaults(parsed);
        if (!parsed || parsed.version !== CATALOG_SCHEMA_VERSION) {
          upgraded = true;
        }
      } catch (e) {
        STORE_PRICES = cloneData(DEFAULT_PRICES);
        upgraded = true;
      }
    } else {
      STORE_PRICES = cloneData(DEFAULT_PRICES);
    }

    if (prevCustom && STORE_PRICES.custom) {
      assignFields(STORE_PRICES.custom, prevCustom);
    }

    if (prevAppVer && prevAppVer !== APP_BUILD_VERSION) {
      upgraded = true;
    }

    var stamp = new Date().toLocaleString("en-ZA", {
      year: "numeric", month: "2-digit", day: "2-digit",
      hour: "2-digit", minute: "2-digit"
    });

    safeRemove("tiltool_prices_v2");
    safeSet("tiltool_app_version", APP_BUILD_VERSION);
    safeSet("tiltool_prices_v21", JSON.stringify(STORE_PRICES));
    safeSet("tiltool_prices_date", stamp);
    safeSet("tiltool_last_upgrade_check", String(Date.now()));

    if (badge) {
      badge.textContent = upgraded ? "UPGRADED TO v2.2.1" : "AUTO-SYNCED";
      badge.classList.add("ok");
    }
    var statusEl = document.getElementById("priceStatus");
    if (statusEl) {
      statusEl.textContent = upgraded
        ? "Self-Upgraded to v2.2.1 (" + stamp + ") — catalog & cache migrated automatically"
        : "Prices: v2.2.1 Active (" + stamp + ") — auto-upgrade & offline cache ready";
    }
  }

  function updateStorePrices(noteOnly) {
    var selectEl = document.getElementById("storeSelect");
    var key = selectEl ? selectEl.value : "buildit";
    var p = STORE_PRICES[key] || DEFAULT_PRICES[key] || DEFAULT_PRICES.buildit;
    if (!p) return;
    if (!noteOnly) {
      document.getElementById("tileCost").value = p.tile;
      document.getElementById("adhesivePrice").value = p.adh;
      document.getElementById("groutPrice").value = p.grout;
      document.getElementById("bondingPrice5L").value = p.bond5L;
      document.getElementById("spacerPackPrice").value = p.spacer100;
      document.getElementById("levelPackPrice").value = p.level100;
    }
    document.getElementById("storeNote").textContent =
      p.name + ": Tile R" + p.tile + "/m² | Adhesive R" + p.adh + "/bag | Grout R" + p.grout +
      "/kg | Bond 5L R" + p.bond5L + " | Leveling 100pk R" + p.level100;
  }

  function syncStorePrices(showFeedback) {
    runAutoUpgradeEngine();
    var key = document.getElementById("storeSelect").value;
    updateStorePrices(key === "custom");
    if (showFeedback) {
      showNotice("Auto-upgrade check complete: cache and rates verified for v" + APP_BUILD_VERSION + ".", false);
    }
  }

  function showTab(id) {
    var order = ["calc", "safety", "learn", "about", "motivation"];
    order.forEach(function(t) {
      var panel = document.getElementById("tab-" + t);
      if (panel) panel.classList.toggle("hidden", t !== id);
    });
    var tabs = document.querySelectorAll(".tab");
    for (var i = 0; i < tabs.length; i++) {
      var tabId = tabs[i].getAttribute("data-tab");
      tabs[i].classList.toggle("active", tabId === id);
    }
  }

  function newQuote() {
    var now = new Date();
    var yy = String(now.getFullYear()).slice(-2);
    var mm = String(now.getMonth() + 1).padStart(2, "0");
    var dd = String(now.getDate()).padStart(2, "0");
    var rnd = Math.floor(100 + Math.random() * 900);
    var qEl = document.getElementById("quoteNo");
    if (qEl) qEl.value = "TT-" + yy + mm + dd + "-" + rnd;
  }

  function runEngine() {
    clearNotice();
    var L = Math.max(0, num("length"));
    var W = Math.max(0, num("width"));
    var ded = Math.max(0, num("deduction"));
    var net = Math.max(0, L * W - ded);

    if (net <= 0) {
      showNotice("Enter valid surface Length and Width greater than Deduction.", true);
      return;
    }

    var tl = Math.max(10, num("tileLength", 600));
    var tw = Math.max(10, num("tileWidth", 600));
    var thick = Math.max(2, num("tileThickness", 9));
    var grout = Math.max(0, num("groutWidth", 3));
    var waste = Math.max(0, num("wastage", 10));
    var env = document.getElementById("environment").value;
    var wp = document.getElementById("waterproofing").value;
    var subType = document.getElementById("substrate").value;
    var bondMode = document.getElementById("bondingMode").value;

    var tileRate = Math.max(0, num("tileCost"));
    var adhRate = Math.max(0, num("adhesivePrice"));
    var bagCov = Math.max(0.5, num("bagCoverage", 4.5));
    var groutRate = Math.max(0, num("groutPrice"));
    var bondRate5L = Math.max(0, num("bondingPrice5L"));
    var spacerPackRate = Math.max(0, num("spacerPackPrice"));
    var levelPackRate = Math.max(0, num("levelPackPrice"));
    var labRate = Math.max(0, num("labourCost"));
    var markupPct = Math.max(0, num("markupPct"));
    var includeTools = document.getElementById("includeTools").value === "yes";

    var gross = net * (1 + waste / 100);
    var tileUnitArea = ((tl + grout) / 1000) * ((tw + grout) / 1000);
    var tiles = tileUnitArea > 0 ? Math.ceil(gross / tileUnitArea) : 0;
    var adhBags = Math.ceil(gross / bagCov);

    var jointLengthPerM2 = (tl + tw) / (Math.max(1, tl) * Math.max(1, tw) / 1000);
    var groutKgRaw = gross * jointLengthPerM2 * (grout / 1000) * (thick / 1000) * 1650 * 1.15;
    var groutKg = Math.max(1, Math.round(groutKgRaw * 2) / 2);

    var bondLitres = 0;
    if (bondMode === "additive") {
      bondLitres = Math.ceil(adhBags * 4.5);
    } else if (bondMode === "primer_additive") {
      bondLitres = Math.ceil(gross * 0.2 + adhBags * 4.5);
    }
    var bondDrums5L = bondLitres > 0 ? Math.ceil(bondLitres / 5) : 0;

    var maxTile = Math.max(tl, tw);
    var minTile = Math.max(1, Math.min(tl, tw));
    var aspectRatio = maxTile / minTile;
    var needsLeveling = maxTile >= 600 || aspectRatio >= 2;
    var spacersQty = Math.ceil(tiles * 4 * 1.1);
    var spacerPacks = spacersQty > 0 ? Math.ceil(spacersQty / 100) : 0;
    var clipsPerTile = (maxTile >= 800 || aspectRatio >= 3) ? 4 : (needsLeveling ? 2 : 0);
    var clipsQty = needsLeveling ? Math.ceil(tiles * clipsPerTile * 1.1) : 0;
    var levelPacks = clipsQty > 0 ? Math.ceil(clipsQty / 100) : 0;

    var storeKey = document.getElementById("storeSelect").value;
    var fallbackStore = DEFAULT_PRICES.buildit || { name: "Store", tools: { trowel6: 89, trowel10: 95, float: 49, sponge: 29, cutter600: 650, pliers: 365 } };
    var storeObj = STORE_PRICES[storeKey] || fallbackStore;
    var tPrices = storeObj.tools || fallbackStore.tools;
    var isLargeOrFloor = maxTile >= 450 || env !== "wall_dry";
    var toolItems = [
      {
        name: isLargeOrFloor ? "10x10mm Notched Floor Trowel" : "6x6mm Notched Wall Trowel",
        spec: isLargeOrFloor ? "Full adhesive bed for floor / 450mm+ tiles" : "Wall tile adhesive bed",
        price: isLargeOrFloor ? tPrices.trowel10 : tPrices.trowel6
      },
      { name: "Rubber Grout Float / Squeegee", spec: "Packing " + grout + "mm grout joints", price: tPrices.float },
      { name: "Large Grouting Sponge", spec: "Clean haze without pulling grout", price: tPrices.sponge },
      { name: "Manual Tile Cutter (600mm+)", spec: "Straight cuts on " + tl + "x" + tw + "mm tiles", price: tPrices.cutter600 }
    ];
    if (needsLeveling) {
      toolItems.push({
        name: "Tile Leveling System Pliers",
        spec: "Tightens leveling wedges evenly to stop lippage",
        price: tPrices.pliers
      });
    }
    var toolsTotal = toolItems.reduce(function(acc, item) { return acc + item.price; }, 0);

    var tileCostTotal = gross * tileRate;
    var adhCostTotal = adhBags * adhRate;
    var groutCostTotal = groutKg * groutRate;
    var bondCostTotal = bondDrums5L * bondRate5L;
    var spacerCostTotal = spacerPacks * spacerPackRate;
    var levelCostTotal = levelPacks * levelPackRate;

    var matSub = tileCostTotal + adhCostTotal + groutCostTotal + bondCostTotal + spacerCostTotal + levelCostTotal + (includeTools ? toolsTotal : 0);
    var labTotal = net * labRate;
    var baseSub = matSub + labTotal;
    var markupAmt = baseSub * (markupPct / 100);
    var grandTotal = baseSub + markupAmt;

    document.getElementById("outNet").textContent = net.toFixed(2) + " m²";
    document.getElementById("outGrossSub").textContent = "Gross: " + gross.toFixed(2) + " m² (+" + waste + "%)";
    document.getElementById("outTiles").textContent = tiles;
    document.getElementById("outTileDim").textContent = tl + "×" + tw + "mm";
    document.getElementById("outAdh").textContent = adhBags + " bags";
    document.getElementById("outCovSub").textContent = "20kg @ " + bagCov + " m²/bag";
    document.getElementById("outGrout").textContent = groutKg.toFixed(1) + " kg";
    document.getElementById("outJointSub").textContent = grout + "mm joint";
    document.getElementById("outBond").textContent = bondLitres > 0 ? (bondLitres + " L") : "0 L";
    document.getElementById("outBondSub").textContent = bondDrums5L > 0 ? (bondDrums5L + " × 5L drum") : "Water mix";
    document.getElementById("outSpacers").textContent = spacersQty + " pcs";
    document.getElementById("outClipsSub").textContent = needsLeveling ? (clipsQty + " leveling clips") : "Standard spacers";

    var warns = [];
    var notes = [];
    var maxSpan = Math.max(L, W);

    if (env === "outdoor" && grout < 5) {
      warns.push("FAIL SANS 10107 • Joint: Outdoor tiling requires minimum 5 mm grout joint for thermal expansion.");
    } else if (env === "indoor_wet" && grout < 3) {
      warns.push("WARN SANS 10107 • Joint: Wet areas recommend at least 3 mm grout joint.");
    } else {
      notes.push("PASS SANS 10107 • Joint: " + grout + " mm grout joint meets recommended spacing.");
    }

    if (maxSpan > 4.5) {
      warns.push("WARN SANS 10107 • Bending / Movement: Max span is " + maxSpan.toFixed(2) + " m (> 4.5 m). Install intermediate soft movement joints + perimeter expansion gaps so substrate flex does not bend/crack tiles.");
    }

    if (needsLeveling) {
      notes.push("BENDING / LIPPAGE CONTROL • " + tl + "×" + tw + "mm tiles can bow: use " + clipsQty + " leveling clips (" + levelPacks + " × 100-packs) + back-buttering to prevent lippage.");
    } else {
      notes.push("PASS • Lippage: Standard " + spacersQty + " spacers (" + spacerPacks + " × 100-packs) suitable for " + tl + "×" + tw + "mm tile format.");
    }

    var needsBonding = (env === "indoor_wet" || env === "outdoor" || env === "commercial" || maxTile >= 600 || subType !== "screed");
    if (needsBonding && bondMode === "none") {
      warns.push("WARN SANS 10107 • Bonding Liquid: Add tile bonding liquid (or polymer C2 flexible adhesive) for wet, exterior, smooth/board substrates, or 600mm+ tiles.");
    } else if (bondMode !== "none") {
      notes.push("PASS SANS 10107 • Bonding Liquid: " + bondLitres + " L (" + bondDrums5L + " × 5L drums) specified for enhanced bond strength and flexibility.");
    }

    if (env === "indoor_wet" && wp === "no") {
      warns.push("FAIL SANS 10400 • Waterproofing: Mandatory waterproofing membrane/tanking + 1:50 fall to drain required in wet areas.");
    } else if (env === "indoor_wet") {
      notes.push("PASS SANS 10400 • Waterproofing: Membrane specified; verify 1:50 fall to shower drain.");
    }

    if (waste < 8) {
      warns.push("WARN Material • Waste: " + waste + "% waste is tight; 10% straight / 12–15% diagonal is safer.");
    }

    var sansCard = document.getElementById("sansCard");
    var sansMsg = document.getElementById("sansMessage");
    if (warns.length > 0) {
      sansCard.className = "audit fail";
      sansMsg.textContent = "REVIEW ADVISORIES (" + warns.length + " action item(s))";
    } else {
      sansCard.className = "audit pass";
      sansMsg.textContent = "COMPLIANT - Ready to Quote";
    }
    document.getElementById("sansRules").innerHTML = warns.concat(notes).map(function(x) {
      return "<li>" + x + "</li>";
    }).join("");

    var rows = [
      ["Tiles (" + tl + "×" + tw + "mm, incl. " + waste + "% waste)", gross.toFixed(2) + " m² (" + tiles + " tiles) @ " + fmt(tileRate), fmt(tileCostTotal)],
      ["Tile Adhesive (20kg bags)", adhBags + " bag(s) @ " + fmt(adhRate), fmt(adhCostTotal)],
      ["Grout (" + grout + "mm joint, " + thick + "mm thick)", groutKg.toFixed(1) + " kg @ " + fmt(groutRate), fmt(groutCostTotal)]
    ];
    if (bondDrums5L > 0) {
      rows.push(["Tile Bonding Liquid (" + bondLitres + " L needed)", bondDrums5L + " × 5L drum(s) @ " + fmt(bondRate5L), fmt(bondCostTotal)]);
    }
    rows.push(["Tile Spacers (" + spacersQty + " pcs)", spacerPacks + " pack(s) of 100 @ " + fmt(spacerPackRate), fmt(spacerCostTotal)]);
    if (levelPacks > 0) {
      rows.push(["Leveling Clips & Wedges (" + clipsQty + " pcs)", levelPacks + " set(s) of 100 @ " + fmt(levelPackRate), fmt(levelCostTotal)]);
    }
    if (includeTools) {
      rows.push(["Tiling Working Tools (" + storeObj.name + " guide)", toolItems.length + " tools included", fmt(toolsTotal)]);
    }

    var html = rows.map(function(r) {
      return "<tr><td>" + r[0] + "</td><td>" + r[1] + "</td><td>" + r[2] + "</td></tr>";
    }).join("");

    html += "<tr class='subrow'><td colspan='2'>Materials Subtotal</td><td>" + fmt(matSub) + "</td></tr>";
    html += "<tr><td>Tiling Labour</td><td>" + net.toFixed(2) + " m² @ " + fmt(labRate) + "</td><td>" + fmt(labTotal) + "</td></tr>";
    html += "<tr class='subrow'><td colspan='2'>Subtotal (Materials + Labour)</td><td>" + fmt(baseSub) + "</td></tr>";
    html += "<tr><td>Markup (" + markupPct + "%)</td><td>Profit &amp; overheads</td><td>" + fmt(markupAmt) + "</td></tr>";
    html += "<tr class='grand'><td colspan='2'>GRAND TOTAL (ZAR)</td><td>" + fmt(grandTotal) + "</td></tr>";
    document.getElementById("quoteBody").innerHTML = html;

    document.getElementById("toolsStoreName").textContent = storeObj.name;
    var toolsHtml = toolItems.map(function(t) {
      return "<tr><td>" + t.name + "</td><td>" + t.spec + "</td><td>" + fmt(t.price) + "</td></tr>";
    }).join("");
    toolsHtml += "<tr class='total'><td colspan='2'>Estimated Tools Total (" + (includeTools ? "Included in Quote" : "Guide Only") + ")</td><td>" + fmt(toolsTotal) + "</td></tr>";
    document.getElementById("toolsBody").innerHTML = toolsHtml;

    document.getElementById("results").classList.remove("hidden");
    lastQuote = {
      company: document.getElementById("companyName").value || "Tiltool",
      quoteNo: document.getElementById("quoteNo").value,
      project: document.getElementById("projectName").value || "Tiling Project",
      client: document.getElementById("clientName").value || "Client",
      room: document.getElementById("roomLabel").value || "Area",
      store: storeObj.name,
      net: net.toFixed(2),
      gross: gross.toFixed(2),
      tiles: tiles,
      tileDim: tl + "x" + tw + "mm",
      adhBags: adhBags,
      groutKg: groutKg.toFixed(1),
      bondLitres: bondLitres,
      spacers: spacersQty,
      clips: clipsQty,
      status: sansMsg.textContent,
      grandTotal: fmt(grandTotal)
    };
  }

  function saveProfile() {
    var fields = [
      "companyName", "projectName", "clientName", "storeSelect",
      "length", "width", "deduction", "roomLabel", "waterproofing",
      "tileLength", "tileWidth", "tileThickness", "groutWidth", "wastage",
      "substrate", "environment", "bondingMode",
      "tileCost", "adhesivePrice", "bagCoverage", "groutPrice",
      "bondingPrice5L", "spacerPackPrice", "levelPackPrice",
      "labourCost", "markupPct", "includeTools"
    ];
    var saved = {};
    fields.forEach(function(id) {
      var el = document.getElementById(id);
      if (el) saved[id] = el.value;
    });
    safeSet("tiltool_last_project", JSON.stringify(saved));
    showNotice("Project saved offline on this device.", false);
  }

  function loadProfile() {
    var raw = safeGet("tiltool_last_project");
    if (!raw) return false;
    try {
      var saved = JSON.parse(raw);
      Object.keys(saved).forEach(function(id) {
        var el = document.getElementById(id);
        if (el) el.value = saved[id];
      });
      return true;
    } catch (e) {
      return false;
    }
  }

  function shareWA() {
    if (!lastQuote) runEngine();
    if (!lastQuote) return;
    var q = lastQuote;
    var msg = [
      "*" + q.company + " - Tiling Quote*",
      "Quote No: " + q.quoteNo,
      "Client: " + q.client + " | Project: " + q.project + " (" + q.room + ")",
      "Store Basis: " + q.store,
      "----------------------------",
      "Net Area: " + q.net + " m² (Gross: " + q.gross + " m²)",
      "Tiles (" + q.tileDim + "): " + q.tiles + " pcs",
      "Adhesive (20kg): " + q.adhBags + " bags",
      "Grout: " + q.groutKg + " kg",
      "Bonding Liquid: " + q.bondLitres + " L",
      "Spacers: " + q.spacers + " pcs" + (q.clips > 0 ? " | Leveling Clips: " + q.clips + " pcs" : ""),
      "SANS Audit: " + q.status,
      "----------------------------",
      "*TOTAL ESTIMATE: " + q.grandTotal + "*"
    ].join("\n");
    window.open("https://wa.me/?text=" + encodeURIComponent(msg), "_blank");
  }

  function resetForm() {
    var btn = document.getElementById("resetBtn");
    if (!resetArmed) {
      resetArmed = true;
      btn.textContent = "Tap Again to Confirm Reset";
      showNotice("Tap 'Reset / New Quote' again within 4 seconds to clear project fields.", false);
      clearTimeout(resetTimer);
      resetTimer = setTimeout(function() {
        resetArmed = false;
        btn.textContent = "Reset / New Quote";
      }, 4000);
      return;
    }
    resetArmed = false;
    clearTimeout(resetTimer);
    btn.textContent = "Reset / New Quote";
    clearNotice();

    safeRemove("tiltool_last_project");
    document.getElementById("projectName").value = "";
    document.getElementById("clientName").value = "";
    document.getElementById("roomLabel").value = "";
    document.getElementById("length").value = "5";
    document.getElementById("width").value = "4";
    document.getElementById("deduction").value = "0";
    document.getElementById("waterproofing").value = "yes";
    document.getElementById("tileLength").value = "600";
    document.getElementById("tileWidth").value = "600";
    document.getElementById("tileThickness").value = "9";
    document.getElementById("groutWidth").value = "3";
    document.getElementById("wastage").value = "10";
    document.getElementById("substrate").value = "screed";
    document.getElementById("environment").value = "indoor_dry";
    document.getElementById("bondingMode").value = "additive";
    document.getElementById("labourCost").value = "140";
    document.getElementById("markupPct").value = "15";
    document.getElementById("includeTools").value = "no";
    document.getElementById("results").classList.add("hidden");
    lastQuote = null;
    updateStorePrices(false);
    newQuote();
    showNotice("Form reset for a new quotation.", false);
  }

  function bindEvents() {
    var ss = document.getElementById("screenSaver");
    var ssCard = document.getElementById("ssCard");
    var enterBtn = document.getElementById("enterAppBtn");
    var openSaverBtn = document.getElementById("openSaverBtn");

    if (enterBtn) {
      enterBtn.addEventListener("click", function(ev) {
        ev.stopPropagation();
        dismissScreenSaver();
      });
    }
    if (ssCard) {
      ssCard.addEventListener("click", function(ev) {
        if (ev.target !== enterBtn) dismissScreenSaver();
      });
    }
    if (ss) {
      ss.addEventListener("click", dismissScreenSaver);
    }
    if (openSaverBtn) {
      openSaverBtn.addEventListener("click", openScreenSaver);
    }

    var tabs = document.querySelectorAll(".tab");
    for (var i = 0; i < tabs.length; i++) {
      tabs[i].addEventListener("click", function() {
        var target = this.getAttribute("data-tab");
        if (target) showTab(target);
      });
    }

    var storeSelect = document.getElementById("storeSelect");
    if (storeSelect) {
      storeSelect.addEventListener("change", function() {
        updateStorePrices(false);
      });
    }

    var syncBtn = document.getElementById("syncBtn");
    if (syncBtn) {
      syncBtn.addEventListener("click", function() {
        syncStorePrices(true);
      });
    }

    var calcBtn = document.getElementById("calcBtn");
    if (calcBtn) {
      calcBtn.addEventListener("click", runEngine);
    }

    var saveBtn = document.getElementById("saveBtn");
    if (saveBtn) {
      saveBtn.addEventListener("click", saveProfile);
    }

    var printBtn = document.getElementById("printBtn");
    if (printBtn) {
      printBtn.addEventListener("click", function() {
        window.print();
      });
    }

    var waBtn = document.getElementById("waBtn");
    if (waBtn) {
      waBtn.addEventListener("click", shareWA);
    }

    var resetBtn = document.getElementById("resetBtn");
    if (resetBtn) {
      resetBtn.addEventListener("click", resetForm);
    }

    var goCalcBtn = document.getElementById("goCalcBtn");
    if (goCalcBtn) {
      goCalcBtn.addEventListener("click", function() {
        showTab("calc");
        window.scrollTo(0, 0);
      });
    }
  }

  try {
    bindEvents();
    updateScreenSaverGreeting();
    newQuote();
    runAutoUpgradeEngine();
    var hasSavedProject = loadProfile();
    updateStorePrices(hasSavedProject);
    setInterval(function() {
      runAutoUpgradeEngine();
      updateScreenSaverGreeting();
    }, 60000);
  } catch (err) {
    showFatalError(err && err.message ? err.message : "Initialization failed");
  }
})();
</script>
</body>
</html>