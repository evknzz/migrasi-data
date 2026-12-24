<!-- ==================== PENANDA-AWAL-BAGIAN ====================
BAGIAN            : 130 dari 151
FILE-INI          : part_130_dari_151.md
KATA-GLOBAL       : #551,494 s.d. #555,687 dari 650,101 kata (4,194 kata)
SHA256-ISI        : 191ce0f9bcf7
ID-MASUK          : [BATAS-129]  <-- cocokkan dengan ID-KELUAR di akhir part_129_dari_151.md
TERSAMBUNG-DARI   : part_129_dari_151.md (berakhir di kata global #551,493)
AKHIR-BAGIAN-LALU : "... sorted(Path("custom-chat/static/css").glob("*.css")): for i, line in enumerate(css.read_text(encoding="utf-8", errors="ignore").splitlines(), 1): if "@media" in line: print(f" {css.name}:L{i}: {line.strip()}")"
AWAL-BAGIAN-INI   : "print("=== GREP JS (sidebar / backdrop / workbench / msg DOM) ===") pat = re.compile( ..."
=============================================================== -->
<!-- MULAI-ISI-MURNI -->
print("=== GREP JS (sidebar / backdrop / workbench / msg DOM) ===")

pat = re.compile(

r"sidebar|backdrop|workbench|msg-assistant-wrap|code-block-wrap|msg-meta|"

r"composer-input|composer-hint|sb-open|sb-collapsed|status-dot|mobile",

re.I,

)

for js in ["custom-chat/static/js/app.js", "custom-chat/static/js/chat.js"]:

p = Path(js)

if not p.is_file():

continue

lines = p.read_text(encoding="utf-8", errors="ignore").splitlines()

print(f"-- {js} --")

for i, line in enumerate(lines, 1):

if pat.search(line):

print(f" L{i:3d}: {line[:150]}")

PY

=== custom-chat/static/index.html (total=406) ===

-- L1-L35 --

1: <!doctype html>

2: <html lang="id" data-theme="natal" data-font="sans" data-glass="medium">

3: <head>

4: <meta charset="utf-8">

5: <meta name="viewport" content="width=device-width,initial-scale=1">

6: <title>evknz AI · Workspace</title>

7: <script>

8: (function () {

9: try {

10: var raw = localStorage.getItem("evai_prefs_v1");

11: if (!raw) return;

12: var p = JSON.parse(raw);

13: var r = document.documentElement;

14: if (p.theme) r.setAttribute("data-theme", p.theme);

15: if (p.font_style) r.setAttribute("data-font", p.font_style);

16: if (p.glass_intensity) r.setAttribute("data-glass", p.glass_intensity);

17: } catch (e) {}

18: })();

19: </script>

20: <link rel="stylesheet" href="/static/css/themes.css?v=2.2">

21: <link rel="stylesheet" href="/static/css/base.css?v=2.2">

22: <link rel="stylesheet" href="/static/css/wave2.css?v=2.2">

23: <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/highlight.js/11.10.0/styles/atom-one-dark.min.css">

24: <script defer src="https://cdn.jsdelivr.net/npm/marked@14.1.2/marked.min.js"></script>

25: <script defer src="https://cdn.jsdelivr.net/npm/dompurify@3.1.7/dist/purify.min.js"></script>

26: <script defer src="https://cdnjs.cloudflare.com/ajax/libs/highlight.js/11.10.0/highlight.min.js"></script>

27: <script defer src="/static/js/chat.js?v=2.2"></script>

28: <script defer src="/static/js/features.js?v=2.2"></script>

29: <script defer src="/static/js/app.js?v=2.2"></script>

30: </head>

31: <body>

32: <div class="snow-layer" aria-hidden="true"></div>

33:

34: <!-- AUTH VIEW -->

35: <div id="auth-view" class="auth-wrap">

-- L95-L200 --

95: <div id="app-view" class="hidden" style="height:100%">

96: <div id="app-shell" class="app-shell">

97: <aside class="sidebar">

98: <div class="sb-top">

99: <div class="sb-brand">

100: <div class="brand-mark" style="width:30px;height:30px;font-size:0.86rem;border-radius:9px">ev</div>

101: <span>evknz AI</span>

102: </div>

103: <button id="btn-open-search" class="icon-btn" title="Cari (Ctrl+K)" type="button">⌕</button>

104: </div>

105:

106: <div class="sb-actions">

107: <button id="btn-new-chat" class="btn sb-new" type="button">+ Obrolan Baru</button>

108: </div>

109:

110: <div class="sb-section-title">

111: <span>Folder</span>

112: <button id="btn-new-folder" class="icon-btn" style="width:22px;height:22px;font-size:0.85rem" title="Folder baru" type="button">+</button>

113: </div>

114: <div id="folder-chips" class="folder-chips"></div>

115:

116: <div class="sb-section-title"><span>Riwayat</span></div>

117: <div id="conv-list" class="conv-list"></div>

118:

119: <div class="sb-footer">

120: <div class="user-chip">

121: <div id="user-avatar" class="avatar">U</div>

122: <div class="user-meta">

123: <div id="user-name" class="user-name">User</div>

124: <div id="user-role" class="user-role">USER</div>

125: </div>

126: </div>

127: <button id="btn-open-admin" class="icon-btn hidden" title="Panel Admin" type="button">🛡</button>

128: <button id="btn-open-settings" class="icon-btn" title="Pengaturan & Tema" type="button">⚙</button>

129: </div>

130: </aside>

131:

132: <main class="main-pane">

133: <header class="topbar">

134: <div class="topbar-left">

135: <button id="btn-toggle-sb" class="icon-btn" title="Sidebar" type="button">☰</button>

136: </div>

137: <div class="topbar-center">

138: <span id="active-title" class="active-title" title="Klik untuk ganti nama / pin / folder">Obrolan Baru</span>

139: </div>

140: <div class="topbar-right">

141: <span class="status-dot" title="Status 9Router"><span id="dot-router" class="dot"></span><span class="st-label">9Router</span></span>

142: <span id="dot-hermes-wrap" class="status-dot hidden" title="Status Hermes Agent"><span id="dot-hermes" class="dot"></span><span class="st-label">Hermes</span></span>

143: <button id="btn-open-export" class="icon-btn" title="Export Obrolan" type="button">⤓</button>

144: <button id="btn-toggle-wb" class="icon-btn" title="Workbench Drawer" type="button">◧</button>

145: </div>

146: </header>

147:

148: <div id="messages-scroll" class="messages-scroll">

149: <div id="messages-inner" class="messages-inner"></div>

150: </div>

151:

152: <div class="composer-area">

153: <div class="composer-box glass">

154: <div id="slash-popover" class="slash-popover hidden"></div>

155: <div id="composer-extras" class="composer-extras hidden"></div>

156: <input id="file-upload-input" type="file" multiple class="hidden">

157: <textarea id="composer-input" class="composer-input" rows="1" placeholder="Tulis pesan atau ketik / untuk skill... (Enter kirim, Shift+Enter baris baru)"></textarea>

158: <div class="composer-bar">

159: <div class="composer-left">

160: <div class="mode-pill">

161: <button id="btn-mode-router" class="mode-btn active" type="button">Chat Cepat</button>

162: <button id="btn-mode-hermes" class="mode-btn hidden" type="button">Agent</button>

163: </div>

164: <select id="model-select" class="mini-select" title="Model 9Router">

165: <option value="auto">auto (9Router)</option>

166: </select>

167: <span id="compare-label-vs" class="hidden" style="font-size:0.74rem;color:var(--text-muted)">vs</span>

168: <select id="model-select-2" class="mini-select hidden" title="Model ke-2 (Side-by-Side)">

169: <option value="auto">auto (9Router)</option>

170: </select>

171: <select id="persona-select" class="mini-select" title="Persona / System Prompt">

172: <option value="">Persona: Default</option>

173: </select>

174: <button id="btn-manage-persona" class="icon-btn" style="width:28px;height:28px;font-size:0.85rem" title="Buat Persona Kustom" type="button">+</button>

175: </div>

176: <div class="composer-right">

177: <button id="btn-upload" class="icon-btn" title="Upload File (chunked, dukung drag-drop & Ctrl+V)" type="button">📎</button>

178: <button id="btn-slash" class="icon-btn" title="Slash Commands & SKILL.md" type="button">/</button>

179: <button id="btn-send" class="send-btn" type="button">Kirim ↑</button>

180: </div>

181: </div>

182: </div>

183: <div class="composer-hint">

184: <span>Ctrl+K cari · ketik <code>/</code> skill</span>

185: <button id="ctx-meter-wrap" class="ctx-meter hidden" type="button" title="Klik untuk Ringkas & Lanjutkan">

186: <span id="ctx-meter-text">~0 tok</span>

187: </button>

188: <button id="btn-open-summary" class="msg-action-btn" type="button">Ringkas Konteks</button>

189: </div>

190: </div>

191: </main>

192:

193: <aside class="workbench">

194: <div class="wb-tabs">

195: <button class="wb-tab active" data-tab="preview" type="button">Preview</button>

196: <button class="wb-tab" data-tab="memori" type="button">Memori</button>

197: <button class="wb-tab" data-tab="status" type="button">Status</button>

198: <div style="flex:1"></div>

199: <button id="btn-close-wb" class="icon-btn" style="width:28px;height:28px" type="button">✕</button>

200: </div>

=== custom-chat/static/css/base.css (total=656) ===

-- L158-L185 --

158: .app-shell {

159: position: relative;

160: z-index: 1;

161: display: grid;

162: grid-template-columns: 272px minmax(0, 1fr) 0px;

163: height: 100%;

164: transition: grid-template-columns 0.2s ease;

165: }

166: .app-shell.sidebar-collapsed { grid-template-columns: 0px minmax(0, 1fr) 0px; }

167: .app-shell.workbench-open { grid-template-columns: 272px minmax(0, 1fr) 390px; }

168: .app-shell.sidebar-collapsed.workbench-open { grid-template-columns: 0px minmax(0, 1fr) 390px; }

169:

170: /* Sidebar */

171: .sidebar {

172: display: flex;

173: flex-direction: column;

174: overflow: hidden;

175: border-right: 1px solid var(--border);

176: background: var(--surface);

177: backdrop-filter: blur(var(--blur));

178: -webkit-backdrop-filter: blur(var(--blur));

179: }

180: .sb-top { padding: 14px 12px 10px; display: flex; align-items: center; justify-content: space-between; gap: 8px; }

181: .sb-brand { display: flex; align-items: center; gap: 9px; font-weight: 700; font-size: 0.96rem; white-space: nowrap; }

182: .sb-actions { padding: 0 12px 10px; display: flex; gap: 6px; }

183: .sb-new { flex: 1; justify-content: flex-start; border-color: var(--border-glow); }

184: .sb-section-title {

185: padding: 6px 14px 4px;

-- L263-L310 --

263: /* Main Column */

264: .main-pane { display: flex; flex-direction: column; height: 100%; min-width: 0; position: relative; }

265: .topbar {

266: height: 54px;

267: padding: 0 14px;

268: display: flex;

269: align-items: center;

270: justify-content: space-between;

271: gap: 10px;

272: border-bottom: 1px solid var(--border);

273: background: var(--surface);

274: backdrop-filter: blur(var(--blur));

275: -webkit-backdrop-filter: blur(var(--blur));

276: flex-shrink: 0;

277: }

278: .topbar-left, .topbar-right { display: flex; align-items: center; gap: 6px; min-width: 0; }

279: .topbar-center { display: flex; align-items: center; gap: 6px; min-width: 0; flex: 1; justify-content: center; }

280: .active-title {

281: font-size: 0.92rem;

282: font-weight: 600;

283: white-space: nowrap;

284: overflow: hidden;

285: text-overflow: ellipsis;

286: max-width: 360px;

287: cursor: pointer;

288: }

289: .status-dot {

290: display: inline-flex;

291: align-items: center;

292: gap: 5px;

293: padding: 4px 8px;

294: border-radius: 99px;

295: border: 1px solid var(--border);

296: font-size: 0.72rem;

297: color: var(--text-muted);

298: white-space: nowrap;

299: }

300: .dot { width: 7px; height: 7px; border-radius: 50%; background: var(--text-muted); }

301: .dot.on { background: var(--ok); box-shadow: 0 0 6px var(--ok); }

302: .dot.off { background: var(--danger); }

303:

304: /* Chat Messages */

305: .messages-scroll { flex: 1; overflow-y: auto; padding: 24px 18px 20px; }

306: .messages-inner { max-width: 840px; margin: 0 auto; display: flex; flex-direction: column; gap: 20px; }

307: .empty-state {

308: margin: 12vh auto 0;

309: text-align: center;

310: max-width: 520px;

-- L330-L495 --

330: .msg-row { display: flex; flex-direction: column; gap: 6px; }

331: .msg-user {

332: align-self: flex-end;

333: max-width: 82%;

334: padding: 11px 16px;

335: border-radius: 18px 18px 5px 18px;

336: background: var(--accent-soft);

337: border: 1px solid var(--border-glow);

338: font-size: 0.95rem;

339: line-height: 1.55;

340: white-space: pre-wrap;

341: word-wrap: break-word;

342: }

343: .msg-assistant-wrap { display: flex; align-items: flex-start; gap: 11px; }

344: .msg-ai-avatar {

345: width: 28px; height: 28px;

346: border-radius: 9px;

347: background: var(--accent-grad);

348: color: var(--accent-text);

349: font-size: 0.72rem;

350: font-weight: 800;

351: display: flex;

352: align-items: center;

353: justify-content: center;

354: flex-shrink: 0;

355: margin-top: 2px;

356: }

357: .msg-assistant-body { flex: 1; min-width: 0; }

358: .msg-content { font-size: 0.96rem; line-height: 1.65; word-wrap: break-word; }

359: .msg-content p { margin: 0 0 11px; }

360: .msg-content p:last-child { margin-bottom: 0; }

361: .msg-content ul, .msg-content ol { margin: 6px 0 12px; padding-left: 22px; }

362: .msg-content table { border-collapse: collapse; margin: 10px 0; width: 100%; font-size: 0.87rem; }

363: .msg-content th, .msg-content td { border: 1px solid var(--border); padding: 7px 10px; text-align: left; }

364: .msg-content th { background: var(--surface-hover); }

365: .msg-content blockquote { margin: 10px 0; padding: 6px 14px; border-left: 3px solid var(--accent); background: var(--surface-hover); border-radius: 0 8px 8px 0; }

366: .msg-content :not(pre) > code {

367: background: var(--surface-hover);

368: padding: 2px 6px;

369: border-radius: 6px;

370: font-size: 0.87em;

371: font-family: ui-monospace, SFMono-Regular, Menlo, monospace;

372: }

373:

374: .code-block-wrap {

375: margin: 12px 0;

376: border-radius: 12px;

377: overflow: hidden;

378: border: 1px solid rgba(255,255,255,0.1);

379: background: var(--code-bg);

380: }

381: .code-block-head {

382: display: flex;

383: align-items: center;

384: justify-content: space-between;

385: padding: 6px 12px;

386: background: rgba(255,255,255,0.06);

387: color: #cbd5e1;

388: font-size: 0.74rem;

389: }

390: .code-block-btns { display: flex; gap: 6px; }

391: .code-btn {

392: border: 1px solid rgba(255,255,255,0.18);

393: background: rgba(255,255,255,0.06);

394: color: #e2e8f0;

395: border-radius: 6px;

396: padding: 3px 8px;

397: font-size: 0.72rem;

398: cursor: pointer;

399: }

400: .code-btn:hover { background: rgba(255,255,255,0.16); }

401: .code-block-wrap pre { margin: 0; padding: 13px 14px; overflow-x: auto; font-size: 0.84rem; line-height: 1.5; color: #f1f5f9; }

402: .code-block-wrap pre code { font-family: "JetBrains Mono", ui-monospace, SFMono-Regular, monospace; }

403:

404: .thinking-block {

405: margin-bottom: 10px;

406: border: 1px solid var(--border);

407: border-radius: 10px;

408: background: var(--surface-hover);

409: padding: 6px 11px;

410: font-size: 0.82rem;

411: }

412: .thinking-block summary { cursor: pointer; color: var(--text-muted); font-weight: 600; }

413: .thinking-body { margin-top: 6px; white-space: pre-wrap; color: var(--text-muted); max-height: 220px; overflow-y: auto; font-size: 0.8rem; }

414:

415: .msg-meta {

416: display: flex;

417: align-items: center;

418: flex-wrap: wrap;

419: gap: 8px;

420: margin-top: 7px;

421: font-size: 0.74rem;

422: color: var(--text-muted);

423: }

424: .model-badge {

425: padding: 2px 8px;

426: border-radius: 99px;

427: border: 1px solid var(--border);

428: background: var(--surface-strong);

429: font-size: 0.71rem;

430: }

431: .model-badge.fallback { border-color: var(--warn); color: var(--warn); }

432: .msg-action-btn {

433: border: none;

434: background: transparent;

435: color: var(--text-muted);

436: cursor: pointer;

437: padding: 2px 6px;

438: border-radius: 6px;

439: font-size: 0.74rem;

440: }

441: .msg-action-btn:hover { background: var(--surface-hover); color: var(--text); }

442:

443: .compare-grid { display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 12px; }

444: .compare-card { padding: 12px 14px; border-radius: 14px; border: 1px solid var(--border); background: var(--surface); }

445: .streaming-cursor::after { content: "▍"; color: var(--accent); animation: blink 0.9s infinite; }

446: @keyframes blink { 0%, 100% { opacity: 1; } 50% { opacity: 0.15; } }

447:

448: /* Floating Composer */

449: .composer-area { padding: 10px 18px 16px; flex-shrink: 0; }

450: .composer-box {

451: max-width: 840px;

452: margin: 0 auto;

453: border-radius: 22px;

454: padding: 12px 13px 10px;

455: box-shadow: var(--shadow);

456: border-color: var(--border-glow);

457: }

458: .composer-input {

459: width: 100%;

460: border: none;

461: background: transparent;

462: resize: none;

463: outline: none;

464: font-size: 0.95rem;

465: line-height: 1.5;

466: min-height: 44px;

467: max-height: 200px;

468: padding: 2px 4px;

469: }

470: .composer-bar {

471: margin-top: 8px;

472: display: flex;

473: align-items: center;

474: justify-content: space-between;

475: gap: 8px;

476: flex-wrap: wrap;

477: }

478: .composer-left, .composer-right { display: flex; align-items: center; gap: 6px; flex-wrap: wrap; }

479: .mode-pill { display: inline-flex; padding: 3px; border-radius: 99px; border: 1px solid var(--border); background: var(--surface-hover); }

480: .mode-btn {

481: border: none;

482: background: transparent;

483: padding: 4px 10px;

484: border-radius: 99px;

485: font-size: 0.76rem;

486: font-weight: 600;

487: color: var(--text-muted);

488: cursor: pointer;

489: }

490: .mode-btn.active { background: var(--surface-strong); color: var(--accent); box-shadow: 0 2px 6px rgba(0,0,0,0.08); }

491: .mini-select {

492: padding: 5px 8px;

493: border-radius: 9px;

494: border: 1px solid var(--border);

495: background: var(--surface-strong);

-- L590-L656 --

590: .data-table th, .data-table td { border-bottom: 1px solid var(--border); padding: 8px 6px; text-align: left; }

591: .search-res-item { padding: 10px 12px; border-radius: 10px; cursor: pointer; border: 1px solid transparent; margin-bottom: 4px; }

592: .search-res-item:hover { background: var(--surface-hover); border-color: var(--border); }

593:

594: .toast-wrap { position: fixed; bottom: 20px; right: 20px; z-index: 60; display: flex; flex-direction: column; gap: 8px; }

595: .toast {

596: padding: 10px 14px;

597: border-radius: 11px;

598: background: var(--surface-strong);

599: border: 1px solid var(--border-glow);

600: box-shadow: var(--shadow);

601: font-size: 0.83rem;

602: max-width: 320px;

603: }

604: .toast.err { border-color: var(--danger); color: var(--danger); }

605:

606: @media (max-width: 960px) {

607: .app-shell, .app-shell.workbench-open, .app-shell.sidebar-collapsed { grid-template-columns: 1fr; }

608: .sidebar { position: fixed; left: 0; top: 0; bottom: 0; width: 272px; z-index: 30; transform: translateX(0); transition: transform 0.2s; }

609: .app-shell.sidebar-collapsed .sidebar { transform: translateX(-105%); }

610: .workbench { position: fixed; right: 0; top: 0; bottom: 0; width: min(92vw, 390px); z-index: 30; transform: translateX(105%); transition: transform 0.2s; }

611: .app-shell.workbench-open .workbench { transform: translateX(0); }

612: .compare-grid { grid-template-columns: 1fr; }

613: .starter-grid { grid-template-columns: 1fr; }

614: .status-dot .st-label { display: none; }

615: }

616:

617: /* === LAYOUT VIEWPORT FIX v2.2 === */

618: html, body {

619: height: 100%;

620: height: 100dvh;

621: overflow: hidden;

622: }

623: #app-view {

624: height: 100%;

625: height: 100dvh;

626: overflow: hidden;

627: }

628: .app-shell {

629: height: 100%;

630: min-height: 0;

631: grid-template-rows: minmax(0, 1fr);

632: overflow: hidden;

633: }

634: .sidebar,

635: .workbench,

636: .conv-list,

637: .wb-body {

638: min-height: 0;

639: }

640: .main-pane {

641: height: 100%;

642: min-height: 0;

643: min-width: 0;

644: overflow: hidden;

645: }

646: .topbar,

647: .composer-area,

648: .sb-footer {

649: flex-shrink: 0;

650: }

651: .messages-scroll {

652: flex: 1 1 0%;

653: min-height: 0;

654: overflow-y: auto;

655: overscroll-behavior: contain;

656: }

=== custom-chat/static/css/wave2.css (total=260) ===

-- L185-L260 --

185: border-color: var(--border-glow);

186: }

187: .slash-cmd { font-size: 0.84rem; font-weight: 700; color: var(--accent); }

188: .slash-desc { font-size: 0.75rem; color: var(--text-muted); }

189:

190: /* Context meter inside composer hint */

191: .composer-hint {

192: display: flex;

193: align-items: center;

194: justify-content: center;

195: gap: 10px;

196: flex-wrap: wrap;

197: }

198: .ctx-meter {

199: display: inline-flex;

200: align-items: center;

201: gap: 5px;

202: padding: 2px 8px;

203: border-radius: 99px;

204: border: 1px solid var(--border);

205: background: var(--surface);

206: font-size: 0.71rem;

207: color: var(--text-muted);

208: cursor: pointer;

209: }

210: .ctx-meter:hover { border-color: var(--border-glow); color: var(--text); }

211: .ctx-meter.warn { border-color: var(--warn); color: var(--warn); }

212: .ctx-meter.high { border-color: var(--danger); color: var(--danger); }

213:

214: /* Skills modal list */

215: .skill-list { display: flex; flex-direction: column; gap: 8px; margin-bottom: 16px; }

216: .skill-item {

217: padding: 10px 12px;

218: border-radius: 12px;

219: border: 1px solid var(--border);

220: background: var(--surface);

221: }

222: .skill-item-head {

223: display: flex;

224: align-items: center;

225: justify-content: space-between;

226: gap: 8px;

227: flex-wrap: wrap;

228: }

229: .skill-badge {

230: font-size: 0.69rem;

231: padding: 2px 6px;

232: border-radius: 99px;

233: border: 1px solid var(--border-glow);

234: color: var(--accent);

235: }

236:

237: /* Export modal */

238: .export-grid {

239: display: grid;

240: grid-template-columns: repeat(2, minmax(0, 1fr));

241: gap: 8px;

242: margin-bottom: 12px;

243: }

244: .export-option {

245: text-align: left;

246: padding: 10px 12px;

247: border-radius: 12px;

248: border: 1.5px solid var(--border);

249: background: var(--surface);

250: cursor: pointer;

251: }

252: .export-option.active {

253: border-color: var(--accent);

254: background: var(--accent-soft);

255: }

256: .export-option strong { display: block; font-size: 0.85rem; }

257: .export-option span { display: block; font-size: 0.74rem; color: var(--text-muted); margin-top: 2px; }

258: @media (max-width: 600px) {

259: .export-grid { grid-template-columns: 1fr; }

260: }

=== SEMUA @media DI CSS ===

base.css:L44: @media (prefers-reduced-motion: reduce) {

base.css:L606: @media (max-width: 960px) {

wave2.css:L258: @media (max-width: 600px) {

=== GREP JS (sidebar / backdrop / workbench / msg DOM) ===

-- custom-chat/static/js/app.js --

L 36: workbenchTab: "preview",

L286: if (window.innerWidth <= 960) document.getElementById("app-shell").classList.add("sidebar-collapsed");

L395: const inp = document.getElementById("composer-input");

L442: const inp = document.getElementById("composer-input");

L634: function openWorkbench(tab = "preview") {

L635: state.workbenchTab = tab;

L636: document.getElementById("app-shell").classList.add("workbench-open");

L793: document.getElementById("app-shell").classList.toggle("sidebar-collapsed");

L797: if (sh.classList.contains("workbench-open")) sh.classList.remove("workbench-open");

L798: else openWorkbench(state.workbenchTab);

L801: document.getElementById("app-shell").classList.remove("workbench-open");

L803: document.querySelectorAll(".wb-tab").forEach((t) => t.addEventListener("click", () => openWorkbench(t.dataset.tab)));

L815: const inp = document.getElementById("composer-input");

L949: document.querySelectorAll(".modal-backdrop").forEach((bd) => {

L959: document.querySelectorAll(".modal-backdrop").forEach((m) => m.classList.add("hidden"));

L964: window.AppUI = { openWorkbench, toast };

-- custom-chat/static/js/chat.js --

L154: if (window.AppUI) window.AppUI.openWorkbench("preview");

L323: metaEl.className = "msg-meta";

L479: wrap.className = "msg-assistant-wrap";

L508: metaEl.className = "msg-meta";

L521: wrap.className = "msg-assistant-wrap";

evankece325@evknz:~/homelab/ai-stack$

Dari dump kode tadi, keempat penyebab tampilan berantakan di HP sudah ketemu persis:

Blok kode & konten bisa melebar keluar layar: .messages-inner, .msg-row, .msg-assistant-wrap, .msg-content, dan .code-block-wrap di base.css belum dikunci dengan min-width: 0; max-width: 100%, sedangkan .messages-scroll belum punya overflow-x: hidden. Di layar sempit, <pre> panjang (atau tabel Markdown) melebar melewati tepi kanan dan memunculkan scroll horizontal pada area pesan.

Drawer sidebar tanpa backdrop, tanpa tombol ✕, dan terbuka saat awal: Di index.html (L96), #app-shell tidak memakai sidebar-collapsed sejak awal, tidak punya elemen backdrop gelap di bawah .sidebar (z-index: 30), dan .sb-top hanya berisi ikon ⌕ tanpa tombol tutup — padahal tombol ☰ tertutup oleh drawer yang sedang terbuka.

Topbar terlalu sesak & titik status jadi oval kosong: Pada @media (max-width: 960px) (base.css L614), .st-label disembunyikan tetapi padding dan border .status-dot tetap aktif, sehingga menyisakan dua oval kecil kosong di sebelah judul.

Composer menumpuk 3 baris & boros ruang: Placeholder panjang di index.html (L157) terbungkus menjadi 2 baris di dalam textarea (min-height: 44px), .composer-bar membungkus kontrol menjadi 3 tingkat (dengan ikon lampiran///Kirim ↑ jatuh ke kiri), dan .composer-hint tetap menampilkan pintasan desktop Ctrl+K cari · ketik / skill.

Langkah Perbaikan Mobile UI (v2.3)
Terapkan patch v2.3 ke index.html, base.css, dan app.js
Skrip ini menyimpan backup ke _backups/v2.3-<timestamp>/ (di luar static/ agar tidak ikut masuk ke image Docker), bersifat idempoten, menambahkan interactive-widget=resizes-content pada meta viewport supaya layout menyesuaikan keyboard virtual di Chrome 108+ dan Firefox 132+, merapikan CSS mobile tanpa mengubah tampilan desktop, dan menaikkan cache-buster ?v=2.2 → ?v=2.3:

Bash
cd /home/evankece325/homelab/ai-stack
python3 - <<'PY'
import re, shutil, time
from pathlib import Path

bak_dir = Path("_backups") / f"v2.3-{time.strftime('%Y%m%d%H%M%S')}"
bak_dir.mkdir(parents=True, exist_ok=True)
def backup(p: Path):
    shutil.copy2(p, bak_dir / p.name)

# 1) index.html — meta viewport, tombol tutup sidebar (✕), backdrop drawer, bump ?v=2.3
html_p = Path("custom-chat/static/index.html")
html = html_p.read_text(encoding="utf-8")
html_orig = html

if "interactive-widget=resizes-content" not in html:
    html, n = re.subn(
        r'<meta\s+name="viewport"\s+content="width=device-width,initial-scale=1">',
        '<meta name="viewport" content="width=device-width,initial-scale=1,interactive-widget=resizes-content">',
        html, count=1
    )
    print(f"[index.html] viewport meta updated: {n}")

if 'id="btn-close-sb"' not in html:
    pat_sb = re.compile(
        r'^([ \t]*)(<button id="btn-open-search"[^\n]*</button>)\r?$',
        re.M
    )
    def repl_sb(m):
        ind, btn = m.group(1), m.group(2)
        return (
            f'{ind}<div class="sb-top-actions">\n'
            f'{ind}  {btn}\n'
            f'{ind}  <button id="btn-close-sb" class="icon-btn sb-close-btn" title="Tutup sidebar" type="button">✕</button>\n'
            f'{ind}</div>'
        )
    html, n = pat_sb.subn(repl_sb, html, count=1)
    assert n == 1, "Tombol #btn-open-search tidak ditemukan di index.html"
    print("[index.html] btn-close-sb ditambahkan")

if 'id="drawer-backdrop"' not in html:
    html, n = re.subn(
        r'(</aside>\s*)(<main class="main-pane">)',
        r'\1<div id="drawer-backdrop" class="drawer-backdrop" aria-hidden="true"></div>\n\n      \2',
        html, count=1
    )
    assert n == 1, "Posisi </aside> -> <main class=\"main-pane\"> tidak ditemukan"
    print("[index.html] drawer-backdrop ditambahkan")

html, n_v = re.subn(r'\?v=2\.2(?=")', "?v=2.3", html)
if n_v:
    print(f"[index.html] cache-bust bumped: {n_v} tag -> ?v=2.3")

if html != html_orig:
    backup(html_p)
    html_p.write_text(html, encoding="utf-8")
    print("[OK] index.html tersimpan")
else:
    print("[SKIP] index.html sudah v2.3")

# 2) base.css — kunci overflow kode/tabel, backdrop & tombol tutup drawer, topbar & composer 2 baris
css_p = Path("custom-chat/static/css/base.css")
css = css_p.read_text(encoding="utf-8")
css_marker = "/* === MOBILE RESPONSIVE FIX v2.3 === */"
if css_marker not in css:
    backup(css_p)
    css_patch = """
/* === MOBILE RESPONSIVE FIX v2.3 === */
.sb-top-actions {
  display: flex;
  align-items: center;
  gap: 4px;
  flex-shrink: 0;
}
.sb-close-btn,
.drawer-backdrop {
  display: none;
}

/* Kunci lebar & overflow kode agar tidak meledakkan layar */
.messages-scroll {
  overflow-x: hidden;
}
.messages-inner,
.msg-row,
.msg-assistant-wrap,
.msg-assistant-body,
.msg-content,
.code-block-wrap {
  min-width: 0;
  max-width: 100%;
  box-sizing: border-box;
}
.msg-content {
  overflow-wrap: anywhere;
  word-break: break-word;
}
.code-block-wrap {
  width: 100%;
  overflow: hidden;
}
.code-block-wrap pre,
.msg-content pre {
  width: 100%;
  max-width: 100%;
  box-sizing: border-box;
  overflow-x: auto;
  -webkit-overflow-scrolling: touch;
}
.msg-content img,
.msg-content svg,
.msg-content video {
  max-width: 100%;
  height: auto;
}

@media (max-width: 960px) {
  .sb-close-btn {
    display: inline-flex;
  }
  .drawer-backdrop {
    display: block;
    position: fixed;
    inset: 0;
    z-index: 25;
    background: rgba(6, 5, 14, 0.58);
    backdrop-filter: blur(2px);
    -webkit-backdrop-filter: blur(2px);
    opacity: 0;
    pointer-events: none;
    transition: opacity 0.2s ease;
  }
  .app-shell:not(.sidebar-collapsed) .drawer-backdrop,
  .app-shell.workbench-open .drawer-backdrop {
    opacity: 1;
    pointer-events: auto;
  }
  .sidebar {
    width: min(82vw, 290px);
    height: 100%;
    height: 100dvh;
    background: var(--surface-strong);
    box-shadow: 8px 0 32px rgba(0, 0, 0, 0.48);
    padding-bottom: env(safe-area-inset-bottom, 0px);
  }
  .workbench {
    height: 100%;
    height: 100dvh;
    background: var(--surface-strong);
    box-shadow: -8px 0 32px rgba(0, 0, 0, 0.48);
  }
}

@media (max-width: 640px) {
  /* Topbar lebih lega & titik status bersih tanpa oval kosong */
  .topbar {
    height: 50px;
    padding: 0 8px;
    gap: 4px;
  }
  .topbar-left,
  .topbar-right {
    gap: 4px;
    flex-shrink: 0;
  }
  .topbar .icon-btn {
    width: 34px;
    height: 34px;
    font-size: 0.96rem;
  }
  .active-title {
    font-size: 0.88rem;
    max-width: 100%;
  }
  .status-dot {
    padding: 0;
    border: none;
    background: transparent;
    gap: 0;
    width: 12px;
    height: 12px;
    justify-content: center;
  }

  /* Area pesan, kode & tabel */
  .messages-scroll {
    padding: 14px 10px 12px;
  }
  .messages-inner {
    gap: 14px;
  }
  .msg-user {
    max-width: 90%;
    padding: 9px 13px;
    font-size: 0.92rem;
    line-height: 1.5;
  }
  .msg-assistant-wrap {
    gap: 8px;
  }
  .msg-ai-avatar {
    width: 24px;
    height: 24px;
    font-size: 0.65rem;
    border-radius: 7px;
  }
  .msg-content {
    font-size: 0.92rem;
    line-height: 1.58;
  }
  .msg-content ul,
  .msg-content ol {
    padding-left: 18px;
  }
  .msg-content table {
    display: block;
    width: 100%;
    max-width: 100%;
    overflow-x: auto;
    -webkit-overflow-scrolling: touch;
    font-size: 0.8rem;
  }
  .code-block-head {
    padding: 5px 10px;
    font-size: 0.7rem;
  }
  .code-btn {
    padding: 2px 7px;
    font-size: 0.68rem;
  }
  .code-block-wrap pre,
  .msg-content pre {
    padding: 10px 11px;
    font-size: 0.78rem;
    line-height: 1.48;
  }

  /* Metadata balasan rapat dalam 1 baris */
  .msg-meta {
    gap: 4px 6px;
    margin-top: 6px;
    font-size: 0.7rem;
  }
  .model-badge {
    padding: 1px 7px;
    font-size: 0.67rem;
    max-width: 100%;
    overflow: hidden;
    text-overflow: ellipsis;
    white-space: nowrap;
  }
  .msg-action-btn {
    padding: 2px 5px;
    font-size: 0.7rem;
    white-space: nowrap;
  }

  /* Composer ringkas 2 baris (tanpa potong tombol Kirim) */
  .composer-area {
    padding: 6px 8px calc(8px + env(safe-area-inset-bottom, 0px));
  }
  .composer-box {
    border-radius: 18px;
    padding: 9px 10px 8px;
  }
  .composer-input {
    font-size: 16px;
    line-height: 1.4;
    min-height: 36px;
    max-height: 140px;
    padding: 2px 3px;
  }
  .composer-bar {
    display: flex;
    flex-wrap: wrap;
    align-items: center;
    justify-content: flex-start;
    column-gap: 5px;
    row-gap: 0;
    margin-top: 6px;
  }
  .composer-bar::before {
    content: "";
    flex: 0 0 100%;
    width: 100%;
    height: 6px;
    order: 5;
  }
  .composer-left,
  .composer-right {
    display: contents;
  }
  .composer-bar .mode-pill {
    order: 1;
    flex: 0 0 auto;
    padding: 2px;
  }
  .composer-bar .mode-btn {
    padding: 4px 8px;
    font-size: 0.72rem;
    white-space: nowrap;
  }
  #model-select {
    order: 2;
    flex: 1 1 0;
    min-width: 0;
    max-width: 100%;
    font-size: 0.73rem;
    padding: 5px 6px;
    text-overflow: ellipsis;
  }
  #compare-label-vs {
    order: 3;
    flex: 0 0 auto;
  }
  #model-select-2 {
    order: 4;
    flex: 1 1 0;
    min-width: 0;
    max-width: 100%;
    font-size: 0.73rem;
    padding: 5px 6px;
    text-overflow: ellipsis;
  }
  #persona-select {
    order: 6;
    flex: 1 1 0;
    min-width: 0;
    max-width: 150px;
    font-size: 0.73rem;
    padding: 5px 6px;
    text-overflow: ellipsis;
  }
  #btn-manage-persona {
    order: 7;
    flex: 0 0 auto;
    width: 28px;
    height: 28px;
  }
  #btn-upload {
    order: 8;
    margin-left: auto;
    flex: 0 0 auto;
    width: 30px;
    height: 30px;
  }
  #btn-slash {
    order: 9;
    flex: 0 0 auto;
    width: 30px;
    height: 30px;
  }
  #btn-send {
    order: 10;
    flex: 0 0 auto;
    padding: 6px 12px;
    font-size: 0.78rem;
    white-space: nowrap;
  }

  /* Sembunyikan hint Ctrl+K desktop di layar HP */
  .composer-hint {
    margin-top: 5px;
    gap: 8px;
    font-size: 0.7rem;
  }
  .composer-hint > span:first-child {
    display: none;
  }

  .toast-wrap {
    left: 10px;
    right: 10px;
    bottom: 12px;
    align-items: stretch;
  }
  .toast {
    max-width: 100%;
  }
}
"""
    css_p.write_text(css.rstrip() + "\n" + css_patch, encoding="utf-8")
    print("[OK] base.css patched v2.3")
else:
    print("[SKIP] base.css sudah terpasang v2.3")

# 3) app.js — default tutup sidebar di mobile, klik backdrop/✕, Escape, placeholder ringkas
js_p = Path("custom-chat/static/js/app.js")
js = js_p.read_text(encoding="utf-8")
js_marker = "/* === MOBILE UX PATCH v2.3 === */"
if js_marker not in js:
    backup(js_p)
    js_patch = """
/* === MOBILE UX PATCH v2.3 === */
(function initMobileUX() {
  const setup = () => {
    const shell = document.getElementById("app-shell");
    const backdrop = document.getElementById("drawer-backdrop");
    const closeSbBtn = document.getElementById("btn-close-sb");
    const input = document.getElementById("composer-input");
    if (!shell) return;

    if (window.innerWidth <= 960) {
      shell.classList.add("sidebar-collapsed");
    }

    const closeDrawers = () => {
      shell.classList.add("sidebar-collapsed");
      shell.classList.remove("workbench-open");
    };
    if (backdrop) backdrop.addEventListener("click", closeDrawers);
    if (closeSbBtn) closeSbBtn.addEventListener("click", () => shell.classList.add("sidebar-collapsed"));

    if (input) {
      const desktopPh = input.getAttribute("placeholder") || "";
      const mobilePh = "Tulis pesan atau ketik / untuk skill...";
      const syncPh = () => {
        input.setAttribute("placeholder", window.innerWidth <= 640 ? mobilePh : desktopPh);
      };
      syncPh();
      window.addEventListener("resize", syncPh, { passive: true });
    }

    document.addEventListener("keydown", (e) => {
      if (e.key === "Escape" && window.innerWidth <= 960) closeDrawers();
    });
  };
  if (document.readyState === "loading") {
    document.addEventListener("DOMContentLoaded", setup);
  } else {
    setup();
  }
})();
"""
    js_p.write_text(js.rstrip() + "\n" + js_patch, encoding="utf-8")
    print("[OK] app.js patched v2.3")
else:
    print("[SKIP] app.js sudah terpasang v2.3")

print(f"Backup tersimpan di: {bak_dir}")
PY
Verifikasi: Output mencetak [OK] index.html tersimpan, [OK] base.css patched v2.3, dan [OK] app.js patched v2.3 tanpa AssertionError.

Rebuild & jalankan ulang custom-chat saja (tanpa mengganggu 9router / hermes / headroom)

Bash
cd /home/evankece325/homelab/ai-stack
docker compose up -d --build --no-deps custom-chat
sleep 3
docker ps --filter name=custom-chat --format "table {{.Names}}\t{{.Status}}\t{{.Ports}}"
curl -fsS "http://127.0.0.1:3000/" | grep -q "drawer-backdrop" && echo "HTML v2.3: OK" || echo "HTML v2.3: GAGAL"
curl -fsS "http://127.0.0.1:3000/static/css/base.css?v=2.3" | grep -q "MOBILE RESPONSIVE FIX v2.3" && echo "CSS v2.3: OK" || echo "CSS v2.3: GAGAL"
curl -fsS "http://127.0.0.1:3000/static/js/app.js?v=2.3" | grep -q "MOBILE UX PATCH v2.3" && echo "JS v2.3: OK" || echo "JS v2.3: GAGAL"
Verifikasi: Container custom-chat kembali Up di 127.0.0.1:3000->3000/tcp, dan ketiga baris mencetak OK.

Tes langsung di HP ([https://ai.evdev.my.id](https://ai.evdev.my.id))
Refresh penuh tab browser di HP (tutup tab lama lalu buka ulang [https://ai.evdev.my.id](https://ai.evdev.my.id) agar cache ?v=2.3 termuat bersih).
Verifikasi:

Chat langsung terbuka penuh tanpa sidebar menutupi layar; saat tombol ☰ ditekan, sidebar muncul dengan tombol ✕ dan lapisan gelap (backdrop) di belakangnya yang bisa diketuk untuk menutup.

Baris kode panjang bergulir di dalam kotak kodenya sendiri tanpa melebar keluar layar HP.

Topbar tampil lega dengan dua titik status bersih (tanpa oval kosong).

Kotak input ringkas 2 baris ([Chat Cepat | Agent] + dropdown model di baris atas, [Persona] [+] di kiri dan [📎] [/] [Kirim ↑] di kanan baris bawah), placeholder 1 baris, dan hint desktop Ctrl+K sudah disembunyikan.

Badge model, ~tok, Salin, dan ↻ Ulangi lebih rapat (dan tidak ada elemen yang terpotong).

Setelah dicoba di HP, tulis penyesuaian tambahan apa saja yang kamu mau (misalnya: susunan/label tombol composer, sembunyikan dropdown Persona ke menu pengaturan/ikon, ganti warna/tema, atau tampilkan badge model tanpa fast-respon → saat fallback combo normal) — langsung saya rapikan sekaligus dalam satu patch lanjutan.

Traceback (most recent call last):

File "<stdin>", line 5, in <module>

File "/usr/lib/python3.14/pathlib/__init__.py", line 1012, in mkdir

os.mkdir(self, mode)

~~~~~~~~^^^^^^^^^^^^

<!-- AKHIR-ISI-MURNI -->
<!-- ==================== PENANDA-AKHIR-BAGIAN ===================
BAGIAN            : 130 dari 151
FILE-INI          : part_130_dari_151.md
KATA-GLOBAL       : #551,494 s.d. #555,687 dari 650,101 kata
SHA256-ISI        : 191ce0f9bcf7
ID-KELUAR         : [BATAS-130]  --> cocokkan dengan ID-MASUK di awal part_131_dari_151.md
BERLANJUT-KE      : part_131_dari_151.md (dimulai di kata global #555,688)
ALASAN-POTONG     : baris kosong di luar blok kode (aman)
BLOK-KODE-TERBUKA : Tidak
AKHIR-BAGIAN-INI  : "... File "<stdin>", line 5, in <module> File "/usr/lib/python3.14/pathlib/__init__.py", line 1012, in mkdir os.mkdir(self, mode) ~~~~~~~~^^^^^^^^^^^^"
AWAL-BAGIAN-BARU  : "PermissionError: [Errno 13] Permission denied: '_backups/v2.3-20261220074137' Traceback (most recent call last): File "<stdin>", line 5, ..."
=============================================================== -->
