<!-- ==================== PENANDA-AWAL-BAGIAN ====================
BAGIAN            : 120 dari 151
FILE-INI          : part_120_dari_151.md
KATA-GLOBAL       : #505,601 s.d. #510,191 dari 650,101 kata (4,591 kata)
SHA256-ISI        : 30799509da00
ID-MASUK          : [BATAS-119]  <-- cocokkan dengan ID-KELUAR di akhir part_119_dari_151.md
TERSAMBUNG-DARI   : part_119_dari_151.md (berakhir di kata global #505,600)
AKHIR-BAGIAN-LALU : "... root 6891 Dec 20 00:23 exports.py -rw-r--r-- 1 root root 7243 Dec 20 00:23 skills.py"
AWAL-BAGIAN-INI   : "-rw-r--r-- 1 root root 11706 Dec 20 00:23 uploads.py static/css/: total 52 drwxr-xr-x 2 evankece325 ..."
=============================================================== -->
<!-- MULAI-ISI-MURNI -->
-rw-r--r-- 1 root root 11706 Dec 20 00:23 uploads.py



static/css/:

total 52

drwxr-xr-x 2 evankece325 evankece325 4096 Dec 19 23:30 .

drwxr-xr-x 4 evankece325 evankece325 4096 Dec 19 22:48 ..

-rw-r--r-- 1 evankece325 evankece325 21367 Dec 19 22:47 base.css

-rw-r--r-- 1 evankece325 evankece325 8595 Dec 19 22:47 themes.css

-rw-r--r-- 1 root root 5940 Dec 19 23:30 wave2.css



static/js/:

total 88

drwxr-xr-x 2 evankece325 evankece325 4096 Dec 19 23:30 .

drwxr-xr-x 4 evankece325 evankece325 4096 Dec 19 22:48 ..

-rw-r--r-- 1 evankece325 evankece325 40279 Dec 20 00:25 app.js

-rw-r--r-- 1 evankece325 evankece325 13416 Dec 19 22:47 chat.js

-rw-r--r-- 1 root root 24224 Dec 19 23:30 features.js

=== CHATUI CALLS (APP & FEATURES) ===

static/js/app.js-1-(() => {

static/js/app.js:2: const { esc } = window.ChatUI;

static/js/app.js-3- const PREFS_KEY = "evai_prefs_v1";

static/js/app.js-4-

--

static/js/app.js-305- function renderCurrentMessages(scrollToBottom = false) {

static/js/app.js-306- const container = document.getElementById("messages-inner");

static/js/app.js:307: const hasMsgs = window.ChatUI.renderMessages(

static/js/app.js-308- container,

static/js/app.js-309- state.messages,

--

static/js/app.js-360-

static/js/app.js-361- function startNewChat() {

static/js/app.js:362: window.ChatUI.stopAll();

static/js/app.js-363- window.Features.resetComposerExtras();

static/js/app.js-364- updateSendButton(false);

--

static/js/app.js-430-

static/js/app.js-431- async function handleSend() {

static/js/app.js:432: if (window.ChatUI.isStreaming()) {

static/js/app.js:433: window.ChatUI.stopAll();

static/js/app.js-434- updateSendButton(false);

static/js/app.js-435- return;

--

static/js/app.js-453- const userRow = document.createElement("div");

static/js/app.js-454- userRow.className = "msg-row msg-user-wrap";

static/js/app.js:455: const attBar = typeof window.ChatUI.renderAttachmentsBar === "function" ? window.ChatUI.renderAttachmentsBar(extras.attachments) : null;

static/js/app.js-456- if (attBar) userRow.appendChild(attBar);

static/js/app.js-457- const bubble = document.createElement("div");

--

static/js/app.js-474- gridRow.className = "msg-row compare-grid";

static/js/app.js-475- container.appendChild(gridRow);

static/js/app.js:476: const slot1 = window.ChatUI.createStreamPlaceholder(gridRow, model1, true);

static/js/app.js:477: const slot2 = window.ChatUI.createStreamPlaceholder(gridRow, model2, true);

static/js/app.js-478- scroller.scrollTop = scroller.scrollHeight;

static/js/app.js-479-

static/js/app.js-480- let p2 = null;

static/js/app.js:481: const p1 = window.ChatUI.runOneStream(

static/js/app.js-482- {

static/js/app.js-483- conversation_id: state.currentConvId,

--

static/js/app.js-497- state.activeLeafId = meta.assistant_message_id;

static/js/app.js-498- if (!p2) {

static/js/app.js:499: p2 = window.ChatUI.runOneStream(

static/js/app.js-500- {

static/js/app.js-501- conversation_id: meta.conversation_id,

--

static/js/app.js-522- } else {

static/js/app.js-523- const label = state.mode === "hermes" ? "hermes-agent" : model1;

static/js/app.js:524: const slot = window.ChatUI.createStreamPlaceholder(container, label, false);

static/js/app.js-525- scroller.scrollTop = scroller.scrollHeight;

static/js/app.js:526: await window.ChatUI.runOneStream(

static/js/app.js-527- {

static/js/app.js-528- conversation_id: state.currentConvId,

--

static/js/app.js-552-

static/js/app.js-553- async function handleRegenerate(msg) {

static/js/app.js:554: if (!state.currentConvId || !msg.parent_id || window.ChatUI.isStreaming()) return;

static/js/app.js-555- const container = document.getElementById("messages-inner");

static/js/app.js-556- const mode = msg.requested_model === "hermes-agent" && state.user.role === "admin" ? "hermes" : "router";

static/js/app.js-557- const model = mode === "hermes" ? "hermes-agent" : (document.getElementById("model-select").value || "auto");

static/js/app.js:558: const slot = window.ChatUI.createStreamPlaceholder(container, model, false);

static/js/app.js-559- updateSendButton(true);

static/js/app.js:560: await window.ChatUI.runOneStream(

static/js/app.js-561- {

static/js/app.js-562- conversation_id: state.currentConvId,

--

static/js/app.js-576-

static/js/app.js-577- async function handleEditMessage(origMsg, newText) {

static/js/app.js:578: if (!state.currentConvId || window.ChatUI.isStreaming()) return;

static/js/app.js-579- const container = document.getElementById("messages-inner");

static/js/app.js-580- const model = state.mode === "hermes" ? "hermes-agent" : (document.getElementById("model-select").value || "auto");

--

static/js/app.js-587- container.appendChild(userRow);

static/js/app.js-588-

static/js/app.js:589: const slot = window.ChatUI.createStreamPlaceholder(container, model, false);

static/js/app.js-590- const scroller = document.getElementById("messages-scroll");

static/js/app.js-591- scroller.scrollTop = scroller.scrollHeight;

static/js/app.js-592-

static/js/app.js-593- updateSendButton(true);

static/js/app.js:594: await window.ChatUI.runOneStream(

static/js/app.js-595- {

static/js/app.js-596- conversation_id: state.currentConvId,

--

static/js/app.js-611-

static/js/app.js-612- async function handleSwitchBranch(newLeafId) {

static/js/app.js:613: if (!newLeafId || !state.currentConvId || window.ChatUI.isStreaming()) return;

static/js/app.js-614- state.activeLeafId = newLeafId;

static/js/app.js-615- renderCurrentMessages(false);

--

static/js/features.js-10-

static/js/features.js-11- function esc(str) {

static/js/features.js:12: return window.ChatUI.esc(str);

static/js/features.js-13- }

static/js/features.js-14-

=== CHAT.JS EXPORTS ===

375 static/js/chat.js

4: function esc(str) {

10: function renderMarkdown(targetEl, rawText, isStreaming = false) {

69: function openLivePreview(code, lang) {

83: async function parseSSE(resp, handlers) {

114: function buildAssistantCard(msg, onRegenerate) {

140: function updateMetaBar(metaEl, msg, onRegenerate) {

142: const actM = msg.actual_model || reqM;

181: function renderMessages(container, messages, onRegenerate) {

228: function createStreamPlaceholder(container, labelText, isCompare = false) {

268: async function runOneStream(payload, uiSlot, csrfToken, onMeta, onFinish) {

277: actual_model: "",

328: error: (d) => {

333: msgObj.actual_model = d.actual_model || msgObj.requested_model;

356: function stopAll() {

361: function isStreaming() {

365: window.ChatUI = {

} finally {

activeControllers = activeControllers.filter((c) => c !== controller);

}

}



function stopAll() {

activeControllers.forEach((c) => c.abort());

activeControllers = [];

}



function isStreaming() {

return activeControllers.length > 0;

}



window.ChatUI = {

esc,

renderMarkdown,

renderMessages,

createStreamPlaceholder,

runOneStream,

stopAll,

isStreaming,

openLivePreview,

};

})();

root@evknz:/home/evankece325/homelab/ai-stack/custom-chat#

Hasil inspeksi mengonfirmasi kondisinya dengan jelas:

Backend Gelombang 2 sudah terpasang — uploads.py, skills.py, exports.py, dan chat.py sudah versi terbaru (Dec 20 00:23), dan guard renderAttachmentsBar di static/js/app.js baris 455 juga sudah masuk (Dec 20 00:25).

Akar ketidakcocokan frontend ada di static/js/chat.js — file ini masih versi Gelombang 1 (375 baris, Dec 19 22:47). Karena itu, renderAttachmentsBar belum ada, renderMessages belum mengenali parameter tambahan (handleEditMessage, handleSwitchBranch, attachments), dan kartu error koneksi actual_model === "error" belum ditangani penuh.

Kontrak app.js & wave2.css perlu diambil sedikit lagi — potongan grep tadi memotong argumen renderMessages(...) di app.js:307, argumen runOneStream(...) di app.js:481–600, isi openLivePreview, serta nama class CSS di wave2.css. Tanpa melihat baris-baris itu, chat.js Gelombang 2 yang ditulis berisiko salah nama class atau urutan parameter.

(Catatan kecil: exports.py, skills.py, uploads.py, wave2.css, dan features.js tercatat milik root:root. Ini tidak mengganggu container, cukup jalankan chown -R evankece325:evankece325 nanti jika kamu ingin mengeditnya dari akun non-root/VS Code.)

Langkah Berikutnya
Pastikan build terbaru & status container aktif
Jalankan jika kamu belum melakukan rebuild setelah 00:25, sekaligus cek status semua container (termasuk apakah 9router / hermes sudah ada):

Bash
cd /home/evankece325/homelab/ai-stack
docker compose up -d --build custom-chat
sleep 4
docker ps -a --format "table {{.Names}}\t{{.Status}}\t{{.Ports}}"
curl -s -o /dev/null -w "health: %{http_code}\n" http://127.0.0.1:3000/health
curl -s -o /dev/null -w "skills: %{http_code}\n" http://127.0.0.1:3000/api/skills
curl -sI "http://127.0.0.1:3000/static/js/chat.js?v=2.1" | grep -iE 'http/|cache-control'
Verifikasi: health: 200, skills: 401 (bukan 404), dan muncul header cache-control: no-cache, must-revalidate.

Uji cepat di browser setelah hard refresh
Buka [http://127.0.0.1:3000](http://127.0.0.1:3000), tekan Ctrl + Shift + R, klik riwayat lama lalu kirim satu pesan tes.
Verifikasi: Guard sementara mencegah layar menjadi kosong melompong dan pesan error koneksi 9Router seharusnya mulai tampil. Jika masih ada pesan merah di DevTools (F12) → Console, catat baris error-nya untuk disertakan.

Ambil potongan tepat app.js, chat.js, wave2.css, dan index.html
Tempelkan hasil perintah ini agar saya bisa langsung menuliskan static/js/chat.js Gelombang 2 utuh yang 100% klop dengan frontend kamu:

Bash
cd /home/evankece325/homelab/ai-stack/custom-chat
echo "=== INDEX REFS ==="
grep -nE 'themes\.css|base\.css|wave2\.css|chat\.js|features\.js|app\.js|preview' static/index.html
echo "=== APP.JS CALLS ==="
sed -n '304,335p' static/js/app.js
echo "---"
sed -n '450,625p' static/js/app.js
echo "=== CHAT.JS WAVE1 ==="
sed -n '68,84p' static/js/chat.js
echo "---"
sed -n '114,355p' static/js/chat.js
echo "=== WAVE2.CSS ==="
cat static/css/wave2.css
Verifikasi: Output menampilkan tag <script>/<link> di index.html, blok lengkap renderCurrentMessages sampai handleSwitchBranch, fungsi inti chat.js lama, dan seluruh isi wave2.css.

Kirim hasil output langkah 1 dan 3 (plus error Console jika muncul di langkah 2). Setelah chat.js Gelombang 2 terpasang bersih, langkah berikutnya tinggal menyalakan container 9router dan hermes-agent di jaringan ai_nw.

root@evknz:/home/evankece325/homelab/ai-stack/custom-chat# cd /home/evankece325/homelab/ai-stack/custom-chat

echo "=== INDEX REFS ==="

grep -nE 'themes\.css|base\.css|wave2\.css|chat\.js|features\.js|app\.js|preview' static/index.html

echo "=== APP.JS CALLS ==="

sed -n '304,335p' static/js/app.js

echo "---"

sed -n '450,625p' static/js/app.js

echo "=== CHAT.JS WAVE1 ==="

sed -n '68,84p' static/js/chat.js

echo "---"

sed -n '114,355p' static/js/chat.js

echo "=== WAVE2.CSS ==="

cat static/css/wave2.css

=== INDEX REFS ===

20: <link rel="stylesheet" href="/static/css/themes.css?v=2.1">

21: <link rel="stylesheet" href="/static/css/base.css?v=2.1">

22: <link rel="stylesheet" href="/static/css/wave2.css?v=2.1">

27: <script defer src="/static/js/chat.js?v=2.1"></script>

28: <script defer src="/static/js/features.js?v=2.1"></script>

29: <script defer src="/static/js/app.js?v=2.1"></script>

195: <button class="wb-tab active" data-tab="preview" type="button">Preview</button>

202: <div class="wb-panel" data-panel="preview" style="display:flex;flex-direction:column;height:100%">

203: <div id="preview-empty" class="info-card">Klik tombol <strong>Preview</strong> pada blok kode <code>html</code> atau <code>svg</code> di obrolan untuk melihat hasilnya langsung di iframe terisolasi.</div>

204: <iframe id="preview-frame" class="preview-frame hidden" sandbox="allow-scripts" title="Live Preview"></iframe>

=== APP.JS CALLS ===



function renderCurrentMessages(scrollToBottom = false) {

const container = document.getElementById("messages-inner");

const hasMsgs = window.ChatUI.renderMessages(

container,

state.messages,

state.activeLeafId,

state.attachments,

msgCallbacks()

);

if (!hasMsgs) renderEmptyState();

if (scrollToBottom) {

const scroller = document.getElementById("messages-scroll");

scroller.scrollTop = scroller.scrollHeight;

}

}



async function syncCurrentConversation(scrollToBottom = false) {

if (!state.currentConvId) return;

try {

const d = await api(`/api/conversations/${state.currentConvId}`);

state.currentConv = d.conversation;

state.messages = d.messages || [];

state.attachments = d.attachments || [];

state.contextStats = d.context_stats || state.contextStats;

state.activeLeafId = d.conversation.active_leaf_id;

document.getElementById("active-title").textContent = d.conversation.title;

window.Features.updateContextMeter(state.contextStats, d.conversation.summary_context);

renderCurrentMessages(scrollToBottom);

} catch (_) {}

}



---

autoGrow(inp);

window.Features.handleComposerInput(inp);



const userRow = document.createElement("div");

userRow.className = "msg-row msg-user-wrap";

const attBar = typeof window.ChatUI.renderAttachmentsBar === "function" ? window.ChatUI.renderAttachmentsBar(extras.attachments) : null;

if (attBar) userRow.appendChild(attBar);

const bubble = document.createElement("div");

bubble.className = "msg-user";

bubble.textContent = text || "(lampiran)";

userRow.appendChild(bubble);

container.appendChild(userRow);



const personaId = document.getElementById("persona-select").value || null;

const model1 = document.getElementById("model-select").value || "auto";

const compareOn = Boolean(state.prefs.compare_enabled) && state.mode === "router";

const model2 = document.getElementById("model-select-2").value || "auto";

const cmpGroup = compareOn ? `cmp-${Date.now()}` : null;



updateSendButton(true);

const scroller = document.getElementById("messages-scroll");



if (compareOn) {

const gridRow = document.createElement("div");

gridRow.className = "msg-row compare-grid";

container.appendChild(gridRow);

const slot1 = window.ChatUI.createStreamPlaceholder(gridRow, model1, true);

const slot2 = window.ChatUI.createStreamPlaceholder(gridRow, model2, true);

scroller.scrollTop = scroller.scrollHeight;



let p2 = null;

const p1 = window.ChatUI.runOneStream(

{

conversation_id: state.currentConvId,

parent_id: state.activeLeafId,

mode: "router",

model: model1,

persona_id: personaId,

content: text,

compare_group: cmpGroup,

attachment_ids: extras.attachmentIds,

skill_ids: extras.skillIds,

},

slot1,

state.csrf,

(meta) => {

state.currentConvId = meta.conversation_id;

state.activeLeafId = meta.assistant_message_id;

if (!p2) {

p2 = window.ChatUI.runOneStream(

{

conversation_id: meta.conversation_id,

parent_id: meta.user_message_id,

mode: "router",

model: model2,

persona_id: personaId,

content: text,

skip_user_save: true,

compare_group: cmpGroup,

skill_ids: extras.skillIds,

},

slot2,

state.csrf,

null,

{ onRegen: handleRegenerate }

);

}

},

{ onRegen: handleRegenerate }

);

await p1;

if (p2) await p2;

} else {

const label = state.mode === "hermes" ? "hermes-agent" : model1;

const slot = window.ChatUI.createStreamPlaceholder(container, label, false);

scroller.scrollTop = scroller.scrollHeight;

await window.ChatUI.runOneStream(

{

conversation_id: state.currentConvId,

parent_id: state.activeLeafId,

mode: state.mode,

model: model1,

persona_id: personaId,

content: text,

attachment_ids: extras.attachmentIds,

skill_ids: extras.skillIds,

},

slot,

state.csrf,

(meta) => {

state.currentConvId = meta.conversation_id;

state.activeLeafId = meta.assistant_message_id;

},

{ onRegen: handleRegenerate }

);

}



updateSendButton(false);

if (state.currentConvId) {

await Promise.all([loadConversations(), syncCurrentConversation(false)]);

}

}



async function handleRegenerate(msg) {

if (!state.currentConvId || !msg.parent_id || window.ChatUI.isStreaming()) return;

const container = document.getElementById("messages-inner");

const mode = msg.requested_model === "hermes-agent" && state.user.role === "admin" ? "hermes" : "router";

const model = mode === "hermes" ? "hermes-agent" : (document.getElementById("model-select").value || "auto");

const slot = window.ChatUI.createStreamPlaceholder(container, model, false);

updateSendButton(true);

await window.ChatUI.runOneStream(

{

conversation_id: state.currentConvId,

parent_id: msg.parent_id,

mode,

model,

regenerate: true,

},

slot,

state.csrf,

(meta) => { state.activeLeafId = meta.assistant_message_id; },

{ onRegen: handleRegenerate }

);

updateSendButton(false);

await syncCurrentConversation(true);

}



async function handleEditMessage(origMsg, newText) {

if (!state.currentConvId || window.ChatUI.isStreaming()) return;

const container = document.getElementById("messages-inner");

const model = state.mode === "hermes" ? "hermes-agent" : (document.getElementById("model-select").value || "auto");

const userRow = document.createElement("div");

userRow.className = "msg-row msg-user-wrap";

const bubble = document.createElement("div");

bubble.className = "msg-user";

bubble.textContent = newText;

userRow.appendChild(bubble);

container.appendChild(userRow);



const slot = window.ChatUI.createStreamPlaceholder(container, model, false);

const scroller = document.getElementById("messages-scroll");

scroller.scrollTop = scroller.scrollHeight;



updateSendButton(true);

await window.ChatUI.runOneStream(

{

conversation_id: state.currentConvId,

parent_id: origMsg.parent_id || null,

mode: state.mode,

model,

persona_id: document.getElementById("persona-select").value || null,

content: newText,

},

slot,

state.csrf,

(meta) => { state.activeLeafId = meta.assistant_message_id; },

{ onRegen: handleRegenerate }

);

updateSendButton(false);

await syncCurrentConversation(true);

}



async function handleSwitchBranch(newLeafId) {

if (!newLeafId || !state.currentConvId || window.ChatUI.isStreaming()) return;

state.activeLeafId = newLeafId;

renderCurrentMessages(false);

try {

await api(`/api/conversations/${state.currentConvId}`, {

method: "PATCH",

body: JSON.stringify({ active_leaf_id: newLeafId }),

});

} catch (err) {

toast(err.message, true);

}

}



=== CHAT.JS WAVE1 ===



function openLivePreview(code, lang) {

const frame = document.getElementById("preview-frame");

const empty = document.getElementById("preview-empty");

if (!frame) return;

let doc = code;

if (lang === "svg") {

doc = `<!doctype html><html><body style="margin:0;display:flex;align-items:center;justify-content:center;min-height:100vh;background:#f8fafc">${code}</body></html>`;

}

frame.srcdoc = doc;

frame.classList.remove("hidden");

if (empty) empty.classList.add("hidden");

if (window.AppUI) window.AppUI.openWorkbench("preview");

}



async function parseSSE(resp, handlers) {

const reader = resp.body.getReader();

---

function buildAssistantCard(msg, onRegenerate) {

const body = document.createElement("div");

body.className = "msg-assistant-body";

if (msg.id) body.dataset.msgId = msg.id;



let thinkEl = null;

if (msg.thinking_steps) {

thinkEl = document.createElement("details");

thinkEl.className = "thinking-block";

thinkEl.innerHTML = `<summary>Langkah / Penalaran</summary><div class="thinking-body">${esc(msg.thinking_steps)}</div>`;

body.appendChild(thinkEl);

}



const contentEl = document.createElement("div");

contentEl.className = "msg-content";

renderMarkdown(contentEl, msg.content || "", false);

body.appendChild(contentEl);



const metaEl = document.createElement("div");

metaEl.className = "msg-meta";

updateMetaBar(metaEl, msg, onRegenerate);

body.appendChild(metaEl);



return { body, contentEl, metaEl, thinkEl };

}



function updateMetaBar(metaEl, msg, onRegenerate) {

const reqM = msg.requested_model || "";

const actM = msg.actual_model || reqM;

const fellBack = Boolean(reqM && actM && reqM !== actM);

const badgeLabel = fellBack ? `${reqM} → ${actM}` : (actM || "model");

metaEl.innerHTML = "";



const badge = document.createElement("span");

badge.className = `model-badge${fellBack ? " fallback" : ""}`;

badge.textContent = badgeLabel;

metaEl.appendChild(badge);



if (msg.tokens_est) {

const tk = document.createElement("span");

tk.textContent = `~${msg.tokens_est} tok`;

metaEl.appendChild(tk);

}



const copyBtn = document.createElement("button");

copyBtn.className = "msg-action-btn";

copyBtn.type = "button";

copyBtn.textContent = "Salin";

copyBtn.addEventListener("click", async () => {

try {

await navigator.clipboard.writeText(msg.content || "");

copyBtn.textContent = "Disalin ✓";

setTimeout(() => (copyBtn.textContent = "Salin"), 1300);

} catch (_) {}

});

metaEl.appendChild(copyBtn);



if (msg.parent_id && onRegenerate) {

const regenBtn = document.createElement("button");

regenBtn.className = "msg-action-btn";

regenBtn.type = "button";

regenBtn.textContent = "↻ Ulangi";

regenBtn.addEventListener("click", () => onRegenerate(msg));

metaEl.appendChild(regenBtn);

}

}



function renderMessages(container, messages, onRegenerate) {

container.innerHTML = "";

if (!messages.length) return false;



for (let i = 0; i < messages.length; i++) {

const m = messages[i];

if (m.role === "user") {

const row = document.createElement("div");

row.className = "msg-row";

const bubble = document.createElement("div");

bubble.className = "msg-user";

bubble.textContent = m.content;

row.appendChild(bubble);

container.appendChild(row);

continue;

}



if (m.compare_group && messages[i + 1] && messages[i + 1].compare_group === m.compare_group) {

const row = document.createElement("div");

row.className = "msg-row compare-grid";

const c1 = buildAssistantCard(m, onRegenerate);

const c2 = buildAssistantCard(messages[i + 1], onRegenerate);

const w1 = document.createElement("div"); w1.className = "compare-card"; w1.appendChild(c1.body);

const w2 = document.createElement("div"); w2.className = "compare-card"; w2.appendChild(c2.body);

row.appendChild(w1);

row.appendChild(w2);

container.appendChild(row);

i++;

continue;

}



const row = document.createElement("div");

row.className = "msg-row";

const wrap = document.createElement("div");

wrap.className = "msg-assistant-wrap";

const av = document.createElement("div");

av.className = "msg-ai-avatar";

av.textContent = m.requested_model === "hermes-agent" ? "H" : "AI";

const card = buildAssistantCard(m, onRegenerate);

wrap.appendChild(av);

wrap.appendChild(card.body);

row.appendChild(wrap);

container.appendChild(row);

}

return true;

}



function createStreamPlaceholder(container, labelText, isCompare = false) {

const body = document.createElement("div");

body.className = "msg-assistant-body";



const thinkEl = document.createElement("details");

thinkEl.className = "thinking-block hidden";

thinkEl.innerHTML = `<summary>Langkah / Penalaran</summary><div class="thinking-body"></div>`;

body.appendChild(thinkEl);



const contentEl = document.createElement("div");

contentEl.className = "msg-content streaming-cursor";

contentEl.textContent = "";

body.appendChild(contentEl);



const metaEl = document.createElement("div");

metaEl.className = "msg-meta";

metaEl.innerHTML = `<span class="model-badge">${esc(labelText)}</span><span>mengetik...</span>`;

body.appendChild(metaEl);



if (isCompare) {

const card = document.createElement("div");

card.className = "compare-card";

card.appendChild(body);

container.appendChild(card);

} else {

const row = document.createElement("div");

row.className = "msg-row";

const wrap = document.createElement("div");

wrap.className = "msg-assistant-wrap";

const av = document.createElement("div");

av.className = "msg-ai-avatar";

av.textContent = labelText === "hermes-agent" ? "H" : "AI";

wrap.appendChild(av);

wrap.appendChild(body);

row.appendChild(wrap);

container.appendChild(row);

}

return { body, thinkEl, thinkBody: thinkEl.querySelector(".thinking-body"), contentEl, metaEl };

}



async function runOneStream(payload, uiSlot, csrfToken, onMeta, onFinish) {

const controller = new AbortController();

activeControllers.push(controller);

let fullText = "";

let fullThink = "";

let msgObj = {

id: "",

parent_id: payload.parent_id || "",

requested_model: payload.mode === "hermes" ? "hermes-agent" : (payload.model || "auto"),

actual_model: "",

content: "",

tokens_est: 0,

};



try {

const resp = await fetch("/api/chat", {

method: "POST",

credentials: "same-origin",

headers: { "Content-Type": "application/json", "X-CSRF-Token": csrfToken },

body: JSON.stringify(payload),

signal: controller.signal,

});



if (!resp.ok) {

let detail = `HTTP ${resp.status}`;

try { const err = await resp.json(); detail = err.detail || detail; } catch (_) {}

uiSlot.contentEl.classList.remove("streaming-cursor");

uiSlot.contentEl.innerHTML = `<span style="color:var(--danger)">⚠ ${esc(detail)}</span>`;

return;

}



let renderTimer = null;

const scheduleRender = () => {

if (renderTimer) return;

renderTimer = setTimeout(() => {

renderTimer = null;

renderMarkdown(uiSlot.contentEl, fullText, true);

const scroller = document.getElementById("messages-scroll");

if (scroller && scroller.scrollHeight - scroller.scrollTop - scroller.clientHeight < 180) {

scroller.scrollTop = scroller.scrollHeight;

}

}, 45);

};



await parseSSE(resp, {

meta: (d) => {

msgObj.id = d.assistant_message_id;

msgObj.parent_id = d.user_message_id;

msgObj.requested_model = d.requested_model;

if (onMeta) onMeta(d);

},

thinking: (d) => {

fullThink += d.text || "";

uiSlot.thinkEl.classList.remove("hidden");

uiSlot.thinkBody.textContent = fullThink;

},

delta: (d) => {

fullText += d.text || "";

scheduleRender();

},

error: (d) => {

fullText += `\n\n> ⚠ ${d.message || "Terjadi kesalahan"}`;

scheduleRender();

},

done: (d) => {

msgObj.actual_model = d.actual_model || msgObj.requested_model;

msgObj.tokens_est = d.tokens_est || 0;

},

});



if (renderTimer) clearTimeout(renderTimer);

msgObj.content = fullText;

uiSlot.contentEl.classList.remove("streaming-cursor");

renderMarkdown(uiSlot.contentEl, fullText, false);

updateMetaBar(uiSlot.metaEl, msgObj, onFinish ? (m) => onFinish.onRegen(m) : null);

} catch (err) {

uiSlot.contentEl.classList.remove("streaming-cursor");

if (err.name === "AbortError") {

msgObj.content = fullText;

renderMarkdown(uiSlot.contentEl, fullText + (fullText ? "\n\n*(dihentikan)*" : "*(dihentikan)*"), false);

} else {

uiSlot.contentEl.innerHTML = `<span style="color:var(--danger)">⚠ Koneksi terputus</span>`;

}

} finally {

activeControllers = activeControllers.filter((c) => c !== controller);

}

}



=== WAVE2.CSS ===

.composer-box { position: relative; }

.composer-box.drag-over {

border-color: var(--accent);

box-shadow: 0 0 0 3px var(--accent-soft), var(--shadow);

}



/* Pending attachments & active skills */

.composer-extras {

display: flex;

flex-wrap: wrap;

gap: 6px;

margin-bottom: 8px;

}

.att-chip, .skill-chip {

display: inline-flex;

align-items: center;

gap: 6px;

padding: 5px 9px;

border-radius: 9px;

border: 1px solid var(--border);

background: var(--surface-strong);

font-size: 0.77rem;

max-width: 260px;

}

.att-chip .att-name, .skill-chip .sk-name {

overflow: hidden;

text-overflow: ellipsis;

white-space: nowrap;

}

.att-chip.err { border-color: var(--danger); color: var(--danger); }

.att-chip.uploading { border-color: var(--accent); }

.skill-chip {

border-color: var(--border-glow);

background: var(--accent-soft);

color: var(--accent);

font-weight: 600;

}

.chip-x {

border: none;

background: transparent;

cursor: pointer;

color: var(--text-muted);

font-size: 0.85rem;

padding: 0 2px;

line-height: 1;

}

.chip-x:hover { color: var(--danger); }

.upload-bar {

width: 48px;

height: 4px;

border-radius: 99px;

background: var(--border);

overflow: hidden;

flex-shrink: 0;

}

.upload-bar > span {

display: block;

height: 100%;

background: var(--accent-grad);

transition: width 0.12s linear;

}



/* Attachments inside user messages */

.msg-atts {

display: flex;

flex-wrap: wrap;

gap: 6px;

margin-bottom: 6px;

justify-content: flex-end;

}

.msg-att-link {

display: inline-flex;

align-items: center;

gap: 5px;

padding: 4px 9px;

border-radius: 8px;

border: 1px solid var(--border);

background: var(--surface-strong);

color: var(--text);

text-decoration: none;

font-size: 0.76rem;

}

.msg-att-link:hover { border-color: var(--border-glow); }

.msg-att-img {

max-width: 240px;

max-height: 180px;

border-radius: 10px;

border: 1px solid var(--border);

display: block;

object-fit: cover;

}



/* User message actions & inline edit */

.msg-user-wrap {

display: flex;

flex-direction: column;

align-items: flex-end;

gap: 4px;

}

.msg-user-meta {

display: flex;

align-items: center;

gap: 6px;

font-size: 0.73rem;

color: var(--text-muted);

}

.edit-box {

width: min(100%, 660px);

display: flex;

flex-direction: column;

gap: 8px;

padding: 10px 12px;

border-radius: 14px;

border: 1px solid var(--accent);

background: var(--surface-strong);

}

.edit-textarea {

width: 100%;

min-height: 76px;

max-height: 240px;

resize: vertical;

border: 1px solid var(--border);

border-radius: 9px;

background: var(--bg);

padding: 8px 10px;

font-size: 0.92rem;

line-height: 1.5;

outline: none;

}

.edit-actions { display: flex; justify-content: flex-end; gap: 6px; }



/* Branch switcher < 1 / N > */

.branch-nav {

display: inline-flex;

align-items: center;

gap: 2px;

border: 1px solid var(--border);

border-radius: 99px;

padding: 1px 4px;

background: var(--surface-strong);

font-size: 0.72rem;

color: var(--text-muted);

}

.branch-btn {

border: none;

background: transparent;

cursor: pointer;

padding: 1px 5px;

border-radius: 99px;

color: var(--text);

font-size: 0.74rem;

}

.branch-btn:disabled { opacity: 0.3; cursor: not-allowed; }

.branch-btn:hover:not(:disabled) { background: var(--surface-hover); }



/* Slash command popover */

.slash-popover {

position: absolute;

left: 10px;

right: 10px;

bottom: calc(100% + 8px);

max-height: 260px;

overflow-y: auto;

border-radius: 14px;

border: 1px solid var(--border-glow);

background: var(--surface-strong);

box-shadow: var(--shadow);

padding: 6px;

z-index: 25;

}

.slash-item {

width: 100%;

text-align: left;

border: 1px solid transparent;

background: transparent;

border-radius: 9px;

padding: 8px 10px;

cursor: pointer;

display: flex;

flex-direction: column;

gap: 2px;

}

.slash-item:hover, .slash-item.active {

background: var(--accent-soft);

border-color: var(--border-glow);

}

.slash-cmd { font-size: 0.84rem; font-weight: 700; color: var(--accent); }

.slash-desc { font-size: 0.75rem; color: var(--text-muted); }



/* Context meter inside composer hint */

.composer-hint {

display: flex;

align-items: center;

justify-content: center;

gap: 10px;

flex-wrap: wrap;

}

.ctx-meter {

display: inline-flex;

align-items: center;

gap: 5px;

padding: 2px 8px;

border-radius: 99px;

border: 1px solid var(--border);

background: var(--surface);

font-size: 0.71rem;

color: var(--text-muted);

cursor: pointer;

}

.ctx-meter:hover { border-color: var(--border-glow); color: var(--text); }

.ctx-meter.warn { border-color: var(--warn); color: var(--warn); }

.ctx-meter.high { border-color: var(--danger); color: var(--danger); }



/* Skills modal list */

.skill-list { display: flex; flex-direction: column; gap: 8px; margin-bottom: 16px; }

.skill-item {

padding: 10px 12px;

border-radius: 12px;

border: 1px solid var(--border);

background: var(--surface);

}

.skill-item-head {

display: flex;

align-items: center;

justify-content: space-between;

gap: 8px;

flex-wrap: wrap;

}

.skill-badge {

font-size: 0.69rem;

padding: 2px 6px;

border-radius: 99px;

border: 1px solid var(--border-glow);

color: var(--accent);

}



/* Export modal */

.export-grid {

display: grid;

grid-template-columns: repeat(2, minmax(0, 1fr));

gap: 8px;

margin-bottom: 12px;

}

.export-option {

text-align: left;

padding: 10px 12px;

border-radius: 12px;

border: 1.5px solid var(--border);

background: var(--surface);

cursor: pointer;

}

.export-option.active {

border-color: var(--accent);

background: var(--accent-soft);

}

.export-option strong { display: block; font-size: 0.85rem; }

.export-option span { display: block; font-size: 0.74rem; color: var(--text-muted); margin-top: 2px; }

@media (max-width: 600px) {

.export-grid { grid-template-columns: 1fr; }

}

root@evknz:/home/evankece325/homelab/ai-stack/custom-chat#

Semuanya sekarang sudah 100% jelas — kita punya kontrak lengkap dari app.js, index.html, dan wave2.css.

Ini adalah static/js/chat.js Gelombang 2 lengkap yang sudah disesuaikan persis dengan semua pemanggilan window.ChatUI.* milikmu:

renderAttachmentsBar(atts) untuk pratinjau gambar inline & link unduh dokumen (memakai class .msg-atts, .msg-att-img, .msg-att-link).

renderMessages(container, messages, activeLeafId, attachments, callbacks) lengkap dengan:

Penelusuran cabang dari activeLeafId (dan fallback aman ke pesan terakhir kalau active_leaf_id masih None seperti pada riwayat lamamu "halo, tolong jelaskan kamu berjalan menggunakan apa?").

Navigasi branch < 1 / N > (.branch-nav, .branch-btn).

Inline Edit pada pesan user (.edit-box, .edit-textarea, .edit-actions).

Kartu perbandingan berdampingan (compare_group).

Badge status error (actual_model === "error") yang jelas & tetap bertahan setelah refresh.

runOneStream yang kompatibel dengan callback { onRegen } serta penanganan AbortError dan error koneksi.

openLivePreview, renderMarkdown, esc, stopAll, isStreaming.

1. Pasang static/js/chat.js Gelombang 2
Jalankan perintah ini di terminal root@evknz:/home/evankece325/homelab/ai-stack/custom-chat#:

Bash
cat <<'EOF' > /home/evankece325/homelab/ai-stack/custom-chat/static/js/chat.js
(() => {
  let activeControllers = [];

  function esc(str) {
    return String(str ?? "")
      .replace(/&/g, "&amp;")
      .replace(/</g, "&lt;")
      .replace(/>/g, "&gt;")
      .replace(/"/g, "&quot;")
      .replace(/'/g, "&#39;");
  }

  function renderInline(raw) {
    let s = esc(raw);
    s = s.replace(/`([^`\n]+)`/g, "<code>$1</code>");
    s = s.replace(/\*\*([^*]+)\*\*/g, "<strong>$1</strong>");
    s = s.replace(/(^|[^\*])\*([^\*\n]+)\*/g, "$1<em>$2</em>");
    s = s.replace(/\[([^\]]+)\]\((https?:\/\/[^\s)]+)\)/g, '<a href="$2" target="_blank" rel="noopener noreferrer">$1</a>');
    return s;
  }

  function renderMarkdown(targetEl, rawText, isStreaming = false) {
    const text = String(rawText ?? "");
    if (!text) {
      targetEl.innerHTML = "";
      return;
    }

    const parts = [];
    const fenceRe = /```([a-zA-Z0-9_-]*)\n([\s\S]*?)```/g;
    let lastIdx = 0;
    let match;

    while ((match = fenceRe.exec(text)) !== null) {
      if (match.index > lastIdx) {
        parts.push({ type: "text", val: text.slice(lastIdx, match.index) });
      }
      parts.push({ type: "code", lang: (match[1] || "").toLowerCase(), val: match[2] });
      lastIdx = fenceRe.lastIndex;
    }
    if (lastIdx < text.length) {
      const rest = text.slice(lastIdx);
      const openFence = isStreaming ? rest.match(/```([a-zA-Z0-9_-]*)\n([\s\S]*)$/) : null;
      if (openFence) {
        if (openFence.index > 0) parts.push({ type: "text", val: rest.slice(0, openFence.index) });
        parts.push({ type: "code", lang: (openFence[1] || "").toLowerCase(), val: openFence[2], streaming: true });
      } else {
        parts.push({ type: "text", val: rest });
      }
    }

    targetEl.innerHTML = "";
    for (const part of parts) {
      if (part.type === "code") {
        const wrap = document.createElement("div");
        wrap.className = "code-block";

        const head = document.createElement("div");
        head.className = "code-head";
        const lbl = document.createElement("span");
        lbl.textContent = part.lang || "code";
        head.appendChild(lbl);

        const actions = document.createElement("div");
        actions.className = "code-actions";
        if (part.lang === "html" || part.lang === "svg") {
          const prevBtn = document.createElement("button");
          prevBtn.type = "button";
          prevBtn.className = "code-btn";
          prevBtn.textContent = "Preview";
          prevBtn.addEventListener("click", () => openLivePreview(part.val, part.lang));
          actions.appendChild(prevBtn);
        }
        const copyBtn = document.createElement("button");
        copyBtn.type = "button";
        copyBtn.className = "code-btn";
        copyBtn.textContent = "Salin";
        copyBtn.addEventListener("click", async () => {
          try {
            await navigator.clipboard.writeText(part.val);
            copyBtn.textContent = "Disalin ✓";
            setTimeout(() => (copyBtn.textContent = "Salin"), 1300);
          } catch (_) {}
        });
        actions.appendChild(copyBtn);
        head.appendChild(actions);

        const pre = document.createElement("pre");
        const code = document.createElement("code");
        code.textContent = part.val;
        pre.appendChild(code);

        wrap.appendChild(head);
        wrap.appendChild(pre);
        targetEl.appendChild(wrap);
      } else {
        const block = document.createElement("div");
        const lines = part.val.replace(/\r\n/g, "\n").split("\n");
        const htmlLines = [];
        let inUl = false;
        let inOl = false;

        const closeLists = () => {
          if (inUl) { htmlLines.push("</ul>"); inUl = false; }
          if (inOl) { htmlLines.push("</ol>"); inOl = false; }
        };

        for (const ln of lines) {
          if (/^###\s+/.test(ln)) {
            closeLists();
            htmlLines.push(`<h3>${renderInline(ln.replace(/^###\s+/, ""))}</h3>`);
          } else if (/^##\s+/.test(ln)) {
            closeLists();
            htmlLines.push(`<h2>${renderInline(ln.replace(/^##\s+/, ""))}</h2>`);
          } else if (/^#\s+/.test(ln)) {
            closeLists();
            htmlLines.push(`<h1>${renderInline(ln.replace(/^#\s+/, ""))}</h1>`);
          } else if (/^>\s?/.test(ln)) {
            closeLists();
            htmlLines.push(`<blockquote>${renderInline(ln.replace(/^>\s?/, ""))}</blockquote>`);
          } else if (/^[-*]\s+/.test(ln)) {
            if (inOl) { htmlLines.push("</ol>"); inOl = false; }
            if (!inUl) { htmlLines.push("<ul>"); inUl = true; }
            htmlLines.push(`<li>${renderInline(ln.replace(/^[-*]\s+/, ""))}</li>`);
          } else if (/^\d+\.\s+/.test(ln)) {
            if (inUl) { htmlLines.push("</ul>"); inUl = false; }
            if (!inOl) { htmlLines.push("<ol>"); inOl = true; }
            htmlLines.push(`<li>${renderInline(ln.replace(/^\d+\.\s+/, ""))}</li>`);
          } else if (ln.trim() === "") {
            closeLists();
          } else {
            closeLists();
            htmlLines.push(`<p>${renderInline(ln)}</p>`);
          }
        }
        closeLists();
        block.innerHTML = htmlLines.join("");
        targetEl.appendChild(block);
      }
    }
  }

  function openLivePreview(code, lang) {
    const frame = document.getElementById("preview-frame");
    const empty = document.getElementById("preview-empty");
    if (!frame) return;
    let doc = code;
    if (lang === "svg") {
      doc = `<!doctype html><html><body style="margin:0;display:flex;align-items:center;justify-content:center;min-height:100vh;background:#f8fafc">${code}</body></html>`;
    }
    frame.srcdoc = doc;
    frame.classList.remove("hidden");
    if (empty) empty.classList.add("hidden");
    if (window.AppUI) window.AppUI.openWorkbench("preview");
  }

  function renderAttachmentsBar(attachments) {
    if (!Array.isArray(attachments) || !attachments.length) return null;
    const bar = document.createElement("div");
    bar.className = "msg-atts";
    for (const a of attachments) {
      const mime = a.mime_type || "";
      const name = a.original_name || "lampiran";
      const dlUrl = `/api/uploads/${encodeURIComponent(a.id)}/download`;
      if (mime.startsWith("image/")) {
        const link = document.createElement("a");
        link.href = `${dlUrl}?inline=1`;
        link.target = "_blank";
        link.rel = "noopener noreferrer";
        const img = document.createElement("img");
        img.className = "msg-att-img";
        img.src = `${dlUrl}?inline=1`;
        img.alt = name;
        img.loading = "lazy";
        link.appendChild(img);
        bar.appendChild(link);
      } else {
        const link = document.createElement("a");
        link.className = "msg-att-link";
        link.href = dlUrl;
        link.target = "_blank";
        link.rel = "noopener noreferrer";
        const kb = a.size_bytes ? ` (${Math.max(1, Math.round(a.size_bytes / 1024))} KB)` : "";
        link.textContent = `📎 ${name}${kb}`;
        bar.appendChild(link);
      }
    }
    return bar;
  }

  async function parseSSE(resp, handlers) {
    const reader = resp.body.getReader();
    const decoder = new TextDecoder("utf-8");
    let buffer = "";
    while (true) {
      const { value, done } = await reader.read();
      if (done) break;
      buffer += decoder.decode(value, { stream: true });
      let sepIdx;
      while ((sepIdx = buffer.indexOf("\n\n")) !== -1) {
        const raw = buffer.slice(0, sepIdx);
        buffer = buffer.slice(sepIdx + 2);
        let eventName = "message";
        const dataLines = [];
        for (const line of raw.split(/\r?\n/)) {
          if (line.startsWith(":")) continue;
          if (line.startsWith("event:")) eventName = line.slice(6).trim();
          else if (line.startsWith("data:")) dataLines.push(line.slice(5).trim());
        }
        if (!dataLines.length) continue;
        const dataStr = dataLines.join("\n");
        let parsed = {};
        try { parsed = JSON.parse(dataStr); } catch (_) { continue; }
        if (handlers[eventName]) handlers[eventName](parsed);
      }
    }
  }

  function makeBranchNav(siblings, currentId, findLeaf, onSwitchBranch) {
    if (!siblings || siblings.length <= 1 || !onSwitchBranch) return null;
    const idx = siblings.findIndex((s) => s.id === currentId);
    if (idx === -1) return null;
    const nav = document.createElement("div");
    nav.className = "branch-nav";

    const prev = document.createElement("button");
    prev.type = "button";
    prev.className = "branch-btn";
    prev.textContent = "‹";
    prev.disabled = idx <= 0;
    prev.addEventListener("click", () => {
      const target = siblings[idx - 1];
      if (target) onSwitchBranch(findLeaf(target.id));
    });

    const label = document.createElement("span");
    label.textContent = `${idx + 1}/${siblings.length}`;

    const next = document.createElement("button");
    next.type = "button";
    next.className = "branch-btn";
    next.textContent = "›";
    next.disabled = idx >= siblings.length - 1;
    next.addEventListener("click", () => {
      const target = siblings[idx + 1];
      if (target) onSwitchBranch(findLeaf(target.id));
    });

    nav.appendChild(prev);
    nav.appendChild(label);
    nav.appendChild(next);
    return nav;
  }

  function updateMetaBar(metaEl, msg, callbacks, branchNav) {
    const onRegen = callbacks && (callbacks.onRegen || callbacks.onRegenerate);
    const reqM = msg.requested_model || "";
    const actM = msg.actual_model || reqM;
    const isErr = actM === "error";
    const fellBack = Boolean(reqM && actM && reqM !== actM);
    const badgeLabel = fellBack ? `${reqM} → ${actM}` : (actM || "model");
    metaEl.innerHTML = "";

    const badge = document.createElement("span");
    badge.className = `model-badge${fellBack ? " fallback" : ""}`;
    if (isErr) badge.style.color = "var(--danger)";
    badge.textContent = badgeLabel;
    metaEl.appendChild(badge);

    if (msg.tokens_est && !isErr) {
      const tk = document.createElement("span");
      tk.textContent = `~${msg.tokens_est} tok`;
      metaEl.appendChild(tk);
    }

    if (branchNav) metaEl.appendChild(branchNav);

    const copyBtn = document.createElement("button");
    copyBtn.className = "msg-action-btn";
    copyBtn.type = "button";
    copyBtn.textContent = "Salin";
    copyBtn.addEventListener("click", async () => {
      try {
        await navigator.clipboard.writeText(msg.content || "");
        copyBtn.textContent = "Disalin ✓";
        setTimeout(() => (copyBtn.textContent = "Salin"), 1300);
      } catch (_) {}
    });
    metaEl.appendChild(copyBtn);

    if (msg.parent_id && onRegen) {
      const regenBtn = document.createElement("button");
      regenBtn.className = "msg-action-btn";
      regenBtn.type = "button";
      regenBtn.textContent = "↻ Ulangi";
      regenBtn.addEventListener("click", () => onRegen(msg));
      metaEl.appendChild(regenBtn);
    }
  }

  function buildAssistantCard(msg, callbacks, branchNav) {
    const body = document.createElement("div");
    body.className = "msg-assistant-body";
    if (msg.id) body.dataset.msgId = msg.id;

    let thinkEl = null;
    if (msg.thinking_steps) {
      thinkEl = document.createElement("details");
      thinkEl.className = "thinking-block";
      thinkEl.innerHTML = `<summary>Langkah / Penalaran</summary><div class="thinking-body">${esc(msg.thinking_steps)}</div>`;
      body.appendChild(thinkEl);
    }

    const contentEl = document.createElement("div");
    contentEl.className = "msg-content";
    renderMarkdown(contentEl, msg.content || "", false);
    body.appendChild(contentEl);

    const metaEl = document.createElement("div");
    metaEl.className = "msg-meta";
    updateMetaBar(metaEl, msg, callbacks, branchNav);
    body.appendChild(metaEl);

    return { body, contentEl, metaEl, thinkEl };
  }

  function renderMessages(container, messages, activeLeafId, attachments, callbacks) {
    // Kompatibel jika dipanggil gaya lama (container, messages, onRegenerate)
    if (typeof activeLeafId === "function") {
      callbacks = { onRegen: activeLeafId };
      activeLeafId = null;
      attachments = [];
    }
    const cb = callbacks || {};
    const onSwitchBranch = cb.onSwitchBranch || cb.onBranch || null;
    const onEdit = cb.onEdit || cb.onEditMessage || null;

    container.innerHTML = "";
    if (!Array.isArray(messages) || !messages.length) return false;

    const byId = new Map();
    const childrenByParent = new Map();
    for (const m of messages) {
      byId.set(m.id, m);
      const pk = m.parent_id || "__root__";
      if (!childrenByParent.has(pk)) childrenByParent.set(pk, []);
      childrenByParent.get(pk).push(m);
    }

    const attsByMsg = new Map();
    if (Array.isArray(attachments)) {
      for (const a of attachments) {
        if (!a.message_id) continue;
        if (!attsByMsg.has(a.message_id)) attsByMsg.set(a.message_id, []);
        attsByMsg.get(a.message_id).push(a);
      }
    }

    const findLeaf = (startId) => {
      let curr = startId;
      const seen = new Set();
      while (curr && !seen.has(curr)) {
        seen.add(curr);
        const kids = childrenByParent.get(curr);
        if (!kids || !kids.length) return curr;
        curr = kids[kids.length - 1].id;
      }
      return curr;
    };

    const leafId = activeLeafId && byId.has(activeLeafId)
      ? activeLeafId
      : messages[messages.length - 1].id;

    const chain = [];
    const visited = new Set();
    let curr = leafId;
    while (curr && byId.has(curr) && !visited.has(curr)) {
      visited.add(curr);
      const node = byId.get(curr);
      chain.push(node);
      curr = node.parent_id;
    }
    chain.reverse();

<!-- AKHIR-ISI-MURNI -->
<!-- ==================== PENANDA-AKHIR-BAGIAN ===================
BAGIAN            : 120 dari 151
FILE-INI          : part_120_dari_151.md
KATA-GLOBAL       : #505,601 s.d. #510,191 dari 650,101 kata
SHA256-ISI        : 30799509da00
ID-KELUAR         : [BATAS-120]  --> cocokkan dengan ID-MASUK di awal part_121_dari_151.md
BERLANJUT-KE      : part_121_dari_151.md (dimulai di kata global #510,192)
ALASAN-POTONG     : batas maksimal (akhir baris sebelumnya)
BLOK-KODE-TERBUKA : YA (periksa tutup ``` di bagian berikut)
AKHIR-BAGIAN-INI  : "... byId.has(curr) && !visited.has(curr)) { visited.add(curr); const node = byId.get(curr); chain.push(node); curr = node.parent_id; } chain.reverse();"
AWAL-BAGIAN-BARU  : "for (let i = 0; i < chain.length; i++) { const m = chain[i]; const ..."
=============================================================== -->
