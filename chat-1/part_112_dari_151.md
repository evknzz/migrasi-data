<!-- ==================== PENANDA-AWAL-BAGIAN ====================
BAGIAN            : 112 dari 151
FILE-INI          : part_112_dari_151.md
KATA-GLOBAL       : #468,840 s.d. #473,434 dari 650,101 kata (4,595 kata)
SHA256-ISI        : 2ace30ccfa2c
ID-MASUK          : [BATAS-111]  <-- cocokkan dengan ID-KELUAR di akhir part_111_dari_151.md
TERSAMBUNG-DARI   : part_111_dari_151.md (berakhir di kata global #468,839)
AKHIR-BAGIAN-LALU : "... state["error"] = True await queue.put(_sse_event("error", {"message": f"Upstream {resp.status_code}: {raw_err}"})) return async for line in resp.aiter_lines():"
AWAL-BAGIAN-INI   : "if not line or not line.startswith("data:"): continue raw_data = line[5:].strip() if raw_data == "[DONE]": break ..."
=============================================================== -->
<!-- MULAI-ISI-MURNI -->
                            if not line or not line.startswith("data:"):
                                continue
                            raw_data = line[5:].strip()
                            if raw_data == "[DONE]":
                                break
                            try:
                                parsed = json.loads(raw_data)
                            except json.JSONDecodeError:
                                continue

                            if parsed.get("model") and not state["actual_model"]:
                                state["actual_model"] = str(parsed["model"])

                            choices = parsed.get("choices") or []
                            if not choices:
                                continue
                            delta = choices[0].get("delta") or {}
                            reasoning = delta.get("reasoning_content") or delta.get("reasoning")
                            if reasoning:
                                state["thinking"] += reasoning
                                await queue.put(_sse_event("thinking", {"text": reasoning}))
                            chunk = delta.get("content")
                            if chunk:
                                state["content"] += chunk
                                await queue.put(_sse_event("delta", {"text": chunk}))
            except httpx.ConnectError:
                state["error"] = True
                target = "Hermes Agent" if mode == "hermes" else "9Router"
                await queue.put(_sse_event("error", {"message": f"Tidak bisa terhubung ke {target} ({url})"}))
            except asyncio.CancelledError:
                raise
            except Exception as exc:
                state["error"] = True
                await queue.put(_sse_event("error", {"message": f"Stream terputus: {str(exc)[:200]}"}))
            finally:
                await queue.put(None)

        producer = asyncio.create_task(_producer())
        try:
            while True:
                try:
                    item = await asyncio.wait_for(queue.get(), timeout=15.0)
                except asyncio.TimeoutError:
                    yield ": ping\n\n"
                    continue
                if item is None:
                    break
                yield item
            if not state["error"]:
                yield _sse_event(
                    "done",
                    {
                        "assistant_message_id": assistant_msg_id,
                        "actual_model": state["actual_model"] or requested_model,
                        "tokens_est": _estimate_tokens(state["content"]),
                    },
                )
        finally:
            if not producer.done():
                producer.cancel()
            task = asyncio.create_task(
                _finalize_message(
                    assistant_msg_id,
                    conv_id,
                    user["id"],
                    state["content"],
                    state["thinking"],
                    state["actual_model"] or requested_model,
                    update_leaf=not req.skip_user_save,
                    had_error=state["error"],
                )
            )
            _bg_tasks.add(task)
            task.add_done_callback(_bg_tasks.discard)

    return StreamingResponse(
        event_generator(),
        media_type="text/event-stream",
        headers={
            "Cache-Control": "no-cache",
            "Connection": "keep-alive",
            "X-Accel-Buffering": "no",
        },
    )
EOF
main.py (Entry FastAPI + Security Headers + /health)
Bash
cat <<'EOF' > /home/evankece325/homelab/ai-stack/custom-chat/main.py
from contextlib import asynccontextmanager
from pathlib import Path

from dotenv import load_dotenv
from fastapi import FastAPI, Request
from fastapi.responses import FileResponse, JSONResponse
from fastapi.staticfiles import StaticFiles

load_dotenv()

from app import auth, chat
from app.db import get_db, init_db

STATIC_DIR = Path(__file__).parent / "static"


@asynccontextmanager
async def lifespan(_app: FastAPI):
    await init_db()
    yield


app = FastAPI(title="evknz AI Chat", lifespan=lifespan, docs_url=None, redoc_url=None)


@app.middleware("http")
async def security_headers(request: Request, call_next):
    resp = await call_next(request)
    resp.headers["X-Content-Type-Options"] = "nosniff"
    resp.headers["X-Frame-Options"] = "DENY"
    resp.headers["Referrer-Policy"] = "strict-origin-when-cross-origin"
    return resp


app.include_router(auth.router)
app.include_router(chat.router)

if STATIC_DIR.is_dir():
    app.mount("/static", StaticFiles(directory=str(STATIC_DIR)), name="static")


@app.get("/health")
async def health():
    async with get_db() as conn:
        await conn.execute("SELECT 1")
    return {"status": "ok"}


@app.get("/")
async def index():
    idx = STATIC_DIR / "index.html"
    if idx.is_file():
        return FileResponse(str(idx))
    return JSONResponse({"status": "backend_ready", "message": "Frontend index.html belum dipasang."})
EOF
4. Build & Smoke Test Backend
Jalankan di terminal evknz untuk memastikan container custom-chat dan SQLite WAL berjalan bersih sebelum kita pasang tampilan frontend:

Bash
cd /home/evankece325/homelab/ai-stack
docker compose up -d --build custom-chat
sleep 2
docker ps --filter name=custom-chat
curl -s http://127.0.0.1:3000/health; echo
curl -s http://127.0.0.1:3000/api/auth/config; echo
Verifikasi: Output harus menampilkan container custom-chat berstatus Up, /health mengembalikan {"status":"ok"}, dan /api/auth/config menampilkan "needs_bootstrap":true (tandanya akun pertama yang mendaftar nanti otomatis menjadi admin).

Kirimkan hasil smoke test di atas plus output free -h, df -h /, docker ps, ps aux | grep '[c]loudflared', dan ls -la 9router hermes-agent dari Langkah 1—begitu masuk, saya langsung kirim Gelombang 1 — Bagian B (Frontend Lengkap: 11 Tema Liquid Glass, Layout ala Claude + Improvisasi, Auth + Google Login, Streaming SSE, Markdown/Preview HTML-SVG, Search Ctrl+K, & Toggle Side-by-Side) beserta penyesuaian docker-compose.yml untuk 9router & hermes-agent.

root@evknz:/home/evankece325/homelab/ai-stack# cd /home/evankece325/homelab/ai-stack

docker compose up -d --build custom-chat

sleep 2

docker ps --filter name=custom-chat

curl -s http://127.0.0.1:3000/health; echo

curl -s http://127.0.0.1:3000/api/auth/config; echo

[+] Building 52.5s (15/15) FINISHED

=> [internal] load local bake definitions 0.0s

=> => reading from stdin 566B 0.0s

=> [internal] load build definition from Dockerfile 0.8s

=> => transferring dockerfile: 454B 0.0s

=> [internal] load metadata for docker.io/library/python:3.12-slim 3.8s

=> [internal] load .dockerignore 0.6s

=> => transferring context: 2B 0.0s

=> [1/8] FROM docker.io/library/python:3.12-slim@sha256:d348349087e79cfc52b4a3eda389c62ff9cee8f71f01cafb9e0f4e3e 7.2s

=> => resolve docker.io/library/python:3.12-slim@sha256:d348349087e79cfc52b4a3eda389c62ff9cee8f71f01cafb9e0f4e3e 0.2s

=> => sha256:7e491ac8ab84d7386bdafa69ec97ad3503f4e0f958386f3b4174afb4d3ed9158 248B / 248B 0.5s

=> => sha256:00bfd61f23e6dc859d54b11457108667a7c8e9714bb6d694d7b09b95d9da4964 12.13MB / 12.13MB 0.9s

=> => sha256:a60f705b6f2be224b2b7e953f0ca53465e9738ff1e549a65b77864c3252bdfcd 1.25MB / 1.25MB 1.0s

=> => sha256:95e67d9a68c49a4851abf3fb57c4ce47e2062edebb16dd0a4bd711b40f37a13b 29.93MB / 29.93MB 1.6s

=> => extracting sha256:95e67d9a68c49a4851abf3fb57c4ce47e2062edebb16dd0a4bd711b40f37a13b 1.0s

=> => extracting sha256:a60f705b6f2be224b2b7e953f0ca53465e9738ff1e549a65b77864c3252bdfcd 0.5s

=> => extracting sha256:00bfd61f23e6dc859d54b11457108667a7c8e9714bb6d694d7b09b95d9da4964 0.6s

=> => extracting sha256:7e491ac8ab84d7386bdafa69ec97ad3503f4e0f958386f3b4174afb4d3ed9158 0.3s

=> [internal] load build context 1.6s

=> => transferring context: 62.24kB 0.0s

=> [2/8] WORKDIR /app 3.2s

=> [3/8] COPY requirements.txt . 0.9s

=> [4/8] RUN pip install --no-cache-dir -r requirements.txt 17.9s

=> [5/8] COPY main.py . 1.1s

=> [6/8] COPY app ./app 1.2s

=> [7/8] COPY static ./static 1.0s

=> [8/8] RUN mkdir -p /app/data/uploads 2.0s

=> exporting to image 10.0s

=> => exporting layers 7.0s

=> => exporting manifest sha256:85f74ca9ce87327428b79f98385ec75a52f25c7ae650121561a906854a656b6a 0.2s

=> => exporting config sha256:130578ca5316d52559dfdcb5c0bf664fad7183a36fe9c7a36e12e9fbf7160ec6 0.2s

=> => exporting attestation manifest sha256:9c525b097bfc3cb1b7d11242e062fac336ef3a583c489e4f06f1c7e6ea74db2b 0.3s

=> => exporting manifest list sha256:e811a4de523bfde0b23bceb920f2ef286077d09f078804e6c03512f74a65adbf 0.2s

=> => naming to docker.io/library/ai-stack-custom-chat:latest 0.0s

=> => unpacking to docker.io/library/ai-stack-custom-chat:latest 1.7s

=> resolving provenance for metadata file 0.0s

[+] up 3/3

✔ Image ai-stack-custom-chat Built 52.9s

✔ Network ai_nw Created 0.3s

✔ Container custom-chat Started 3.8s

CONTAINER ID IMAGE COMMAND CREATED STATUS PORTS NAMES

cd09f37d5d16 ai-stack-custom-chat "uvicorn main:app --…" 6 seconds ago Up 2 seconds 127.0.0.1:3000->3000/tcp custom-chat





root@evknz:/home/evankece325/homelab/ai-stack#

Build custom-chat dan jaringan ai_nw sudah sukses dibuat (Up 2 seconds di 127.0.0.1:3000). Kedua baris curl tadi kosong kemungkinan besar karena jeda sleep 2 terlalu singkat untuk cold-start Python/Uvicorn di HDD 500 GB—atau ada error saat startup yang langsung terlihat lewat log container.

Sekalian agar kamu cukup satu kali rebuild langsung dengan tampilan penuh, di bawah ini Gelombang 1 — Bagian B (Frontend Lengkap: themes.css, base.css, chat.js, app.js, dan index.html).

1. Cek Log & Pastikan Backend Sehat Dulu
Jalankan cepat di terminal evknz:

Bash
docker logs custom-chat --tail 40
curl -s http://127.0.0.1:3000/health; echo
curl -s http://127.0.0.1:3000/api/auth/config; echo
(Kalau /health mengembalikan {"status":"ok"}, berarti backend aman dan sebelumnya hanya kurang waktu tunggu startup. Kalau ada traceback Python, tempelkan ke sini.)

2. Pasang Frontend Lengkap (static/)
A. /static/css/themes.css (11 Tema + Font & Intensitas Kaca)
Bash
cat <<'EOF' > /home/evankece325/homelab/ai-stack/custom-chat/static/css/themes.css
:root,
[data-theme="natal"] {
  --bg: #fdf6ef;
  --bg-mesh: radial-gradient(circle at 12% 14%, rgba(196, 44, 58, 0.14), transparent 42%),
             radial-gradient(circle at 86% 18%, rgba(28, 107, 74, 0.12), transparent 40%),
             radial-gradient(circle at 50% 95%, rgba(212, 162, 76, 0.13), transparent 45%);
  --surface: rgba(255, 250, 245, 0.76);
  --surface-strong: rgba(255, 252, 248, 0.92);
  --surface-hover: rgba(185, 42, 54, 0.08);
  --border: rgba(145, 44, 52, 0.16);
  --border-glow: rgba(212, 162, 76, 0.42);
  --text: #2c191a;
  --text-muted: #765254;
  --accent: #b82936;
  --accent-soft: rgba(184, 41, 54, 0.12);
  --accent-text: #ffffff;
  --accent-grad: linear-gradient(135deg, #b82936, #1d6b4c);
  --danger: #b91c1c;
  --ok: #1d6b4c;
  --warn: #b45309;
  --code-bg: #1e1819;
  --shadow: 0 12px 34px rgba(74, 20, 24, 0.11);
  --snow-opacity: 0.78;
}

[data-theme="gelap"] {
  --bg: #0b0d12;
  --bg-mesh: radial-gradient(circle at 18% 12%, rgba(99, 102, 241, 0.14), transparent 40%),
             radial-gradient(circle at 84% 82%, rgba(56, 189, 248, 0.10), transparent 42%);
  --surface: rgba(20, 24, 33, 0.72);
  --surface-strong: rgba(24, 29, 40, 0.92);
  --surface-hover: rgba(255, 255, 255, 0.07);
  --border: rgba(255, 255, 255, 0.11);
  --border-glow: rgba(148, 163, 184, 0.28);
  --text: #edf2f7;
  --text-muted: #94a3b8;
  --accent: #818cf8;
  --accent-soft: rgba(129, 140, 248, 0.16);
  --accent-text: #0b0d12;
  --accent-grad: linear-gradient(135deg, #818cf8, #38bdf8);
  --danger: #f87171;
  --ok: #34d399;
  --warn: #fbbf24;
  --code-bg: #0f131b;
  --shadow: 0 16px 40px rgba(0, 0, 0, 0.45);
  --snow-opacity: 0;
}

[data-theme="biru-muda"] {
  --bg: #eef7ff;
  --bg-mesh: radial-gradient(circle at 15% 15%, rgba(56, 189, 248, 0.22), transparent 44%),
             radial-gradient(circle at 88% 78%, rgba(99, 102, 241, 0.14), transparent 44%);
  --surface: rgba(255, 255, 255, 0.68);
  --surface-strong: rgba(255, 255, 255, 0.9);
  --surface-hover: rgba(14, 165, 233, 0.1);
  --border: rgba(14, 116, 144, 0.15);
  --border-glow: rgba(56, 189, 248, 0.42);
  --text: #0f273d;
  --text-muted: #4b6b84;
  --accent: #0284c7;
  --accent-soft: rgba(2, 132, 199, 0.12);
  --accent-text: #ffffff;
  --accent-grad: linear-gradient(135deg, #0284c7, #38bdf8);
  --danger: #dc2626;
  --ok: #059669;
  --warn: #d97706;
  --code-bg: #132030;
  --shadow: 0 12px 32px rgba(2, 82, 128, 0.11);
  --snow-opacity: 0;
}

[data-theme="claude"] {
  --bg: #f5f2eb;
  --bg-mesh: radial-gradient(circle at 80% 10%, rgba(201, 100, 66, 0.08), transparent 42%);
  --surface: rgba(250, 248, 243, 0.85);
  --surface-strong: rgba(255, 254, 250, 0.96);
  --surface-hover: rgba(48, 42, 36, 0.06);
  --border: rgba(66, 56, 46, 0.14);
  --border-glow: rgba(201, 100, 66, 0.34);
  --text: #2a2622;
  --text-muted: #6e655c;
  --accent: #c96442;
  --accent-soft: rgba(201, 100, 66, 0.13);
  --accent-text: #ffffff;
  --accent-grad: linear-gradient(135deg, #c96442, #a84e30);
  --danger: #b91c1c;
  --ok: #2f7d57;
  --warn: #b45309;
  --code-bg: #22201d;
  --shadow: 0 10px 28px rgba(42, 38, 34, 0.08);
  --snow-opacity: 0;
}

[data-theme="chatgpt-light"] {
  --bg: #ffffff;
  --bg-mesh: none;
  --surface: rgba(247, 247, 248, 0.88);
  --surface-strong: #ffffff;
  --surface-hover: rgba(0, 0, 0, 0.05);
  --border: rgba(0, 0, 0, 0.11);
  --border-glow: rgba(16, 163, 127, 0.35);
  --text: #0d0d0d;
  --text-muted: #666666;
  --accent: #10a37f;
  --accent-soft: rgba(16, 163, 127, 0.12);
  --accent-text: #ffffff;
  --accent-grad: linear-gradient(135deg, #10a37f, #0d8a6b);
  --danger: #dc2626;
  --ok: #10a37f;
  --warn: #d97706;
  --code-bg: #171717;
  --shadow: 0 8px 24px rgba(0, 0, 0, 0.07);
  --snow-opacity: 0;
}

[data-theme="chatgpt-dark"] {
  --bg: #212121;
  --bg-mesh: none;
  --surface: rgba(23, 23, 23, 0.88);
  --surface-strong: #2b2b2b;
  --surface-hover: rgba(255, 255, 255, 0.08);
  --border: rgba(255, 255, 255, 0.12);
  --border-glow: rgba(255, 255, 255, 0.25);
  --text: #ececec;
  --text-muted: #a1a1a1;
  --accent: #10a37f;
  --accent-soft: rgba(16, 163, 127, 0.18);
  --accent-text: #ffffff;
  --accent-grad: linear-gradient(135deg, #10a37f, #1a7f64);
  --danger: #f87171;
  --ok: #34d399;
  --warn: #fbbf24;
  --code-bg: #0f0f0f;
  --shadow: 0 12px 30px rgba(0, 0, 0, 0.4);
  --snow-opacity: 0;
}

[data-theme="gemini"] {
  --bg: #f0f4f9;
  --bg-mesh: radial-gradient(circle at 12% 10%, rgba(66, 133, 244, 0.14), transparent 42%),
             radial-gradient(circle at 86% 20%, rgba(155, 114, 203, 0.14), transparent 42%);
  --surface: rgba(255, 255, 255, 0.78);
  --surface-strong: rgba(255, 255, 255, 0.94);
  --surface-hover: rgba(66, 133, 244, 0.08);
  --border: rgba(60, 64, 67, 0.13);
  --border-glow: rgba(66, 133, 244, 0.36);
  --text: #1f1f1f;
  --text-muted: #5f6368;
  --accent: #3b78e7;
  --accent-soft: rgba(66, 133, 244, 0.12);
  --accent-text: #ffffff;
  --accent-grad: linear-gradient(135deg, #4285f4, #9b72cb);
  --danger: #d93025;
  --ok: #188038;
  --warn: #e37400;
  --code-bg: #1a202c;
  --shadow: 0 10px 30px rgba(32, 33, 36, 0.09);
  --snow-opacity: 0;
}

[data-theme="midnight-cyan"] {
  --bg: #050b18;
  --bg-mesh: radial-gradient(circle at 15% 15%, rgba(34, 211, 238, 0.16), transparent 42%),
             radial-gradient(circle at 85% 80%, rgba(14, 165, 233, 0.14), transparent 42%);
  --surface: rgba(10, 21, 42, 0.74);
  --surface-strong: rgba(12, 27, 54, 0.92);
  --surface-hover: rgba(34, 211, 238, 0.1);
  --border: rgba(34, 211, 238, 0.22);
  --border-glow: rgba(34, 211, 238, 0.5);
  --text: #e6f7ff;
  --text-muted: #7aa3c4;
  --accent: #22d3ee;
  --accent-soft: rgba(34, 211, 238, 0.16);
  --accent-text: #04101f;
  --accent-grad: linear-gradient(135deg, #22d3ee, #3b82f6);
  --danger: #fb7185;
  --ok: #2dd4bf;
  --warn: #fbbf24;
  --code-bg: #030914;
  --shadow: 0 14px 40px rgba(0, 12, 32, 0.55);
  --snow-opacity: 0;
}

[data-theme="matcha-sage"] {
  --bg: #eff4ec;
  --bg-mesh: radial-gradient(circle at 20% 15%, rgba(122, 163, 114, 0.18), transparent 45%),
             radial-gradient(circle at 82% 86%, rgba(188, 174, 130, 0.15), transparent 45%);
  --surface: rgba(250, 253, 248, 0.78);
  --surface-strong: rgba(252, 254, 250, 0.94);
  --surface-hover: rgba(90, 127, 86, 0.1);
  --border: rgba(65, 92, 62, 0.16);
  --border-glow: rgba(90, 127, 86, 0.36);
  --text: #223020;
  --text-muted: #586e54;
  --accent: #4e7849;
  --accent-soft: rgba(78, 120, 73, 0.14);
  --accent-text: #ffffff;
  --accent-grad: linear-gradient(135deg, #4e7849, #7ca173);
  --danger: #b91c1c;
  --ok: #2f7d57;
  --warn: #a16207;
  --code-bg: #1c241b;
  --shadow: 0 10px 28px rgba(38, 60, 34, 0.09);
  --snow-opacity: 0;
}

[data-theme="mocha-dark"] {
  --bg: #1e1e2e;
  --bg-mesh: radial-gradient(circle at 18% 12%, rgba(203, 166, 247, 0.15), transparent 42%),
             radial-gradient(circle at 86% 85%, rgba(245, 194, 231, 0.10), transparent 44%);
  --surface: rgba(30, 30, 46, 0.78);
  --surface-strong: rgba(40, 40, 60, 0.94);
  --surface-hover: rgba(203, 166, 247, 0.12);
  --border: rgba(205, 214, 244, 0.14);
  --border-glow: rgba(203, 166, 247, 0.42);
  --text: #cdd6f4;
  --text-muted: #9399b2;
  --accent: #cba6f7;
  --accent-soft: rgba(203, 166, 247, 0.18);
  --accent-text: #1e1e2e;
  --accent-grad: linear-gradient(135deg, #cba6f7, #f5c2e7);
  --danger: #f38ba8;
  --ok: #a6e3a1;
  --warn: #f9e2af;
  --code-bg: #11111b;
  --shadow: 0 16px 40px rgba(0, 0, 0, 0.45);
  --snow-opacity: 0;
}

[data-theme="sepia-paper"] {
  --bg: #f4ecd8;
  --bg-mesh: radial-gradient(circle at 75% 15%, rgba(168, 128, 72, 0.12), transparent 45%);
  --surface: rgba(251, 245, 230, 0.84);
  --surface-strong: rgba(253, 249, 238, 0.95);
  --surface-hover: rgba(91, 70, 54, 0.08);
  --border: rgba(91, 70, 54, 0.18);
  --border-glow: rgba(154, 98, 42, 0.35);
  --text: #3d2e22;
  --text-muted: #76604d;
  --accent: #8f5425;
  --accent-soft: rgba(143, 84, 37, 0.14);
  --accent-text: #fff8ef;
  --accent-grad: linear-gradient(135deg, #8f5425, #b4753a);
  --danger: #a62b2b;
  --ok: #3a6b48;
  --warn: #9a5c0f;
  --code-bg: #261e18;
  --shadow: 0 10px 26px rgba(61, 46, 34, 0.1);
  --snow-opacity: 0;
}

/* Font style */
[data-font="sans"] { --font-body: system-ui, -apple-system, "Segoe UI", Roboto, sans-serif; }
[data-font="serif"] { --font-body: "Iowan Old Style", "Palatino Linotype", Georgia, serif; }
[data-font="mono"] { --font-body: "JetBrains Mono", "Fira Code", ui-monospace, SFMono-Regular, monospace; }

/* Glass blur intensity */
[data-glass="low"] { --blur: 4px; }
[data-glass="medium"] { --blur: 14px; }
[data-glass="high"] { --blur: 24px; }
EOF
B. /static/css/base.css (Layout ala Claude + Liquid Glass + Salju Natal + Workbench Drawer)
Bash
cat <<'EOF' > /home/evankece325/homelab/ai-stack/custom-chat/static/css/base.css
*, *::before, *::after { box-sizing: border-box; }
html, body { height: 100%; margin: 0; padding: 0; }
body {
  font-family: var(--font-body);
  background: var(--bg);
  background-image: var(--bg-mesh);
  background-attachment: fixed;
  color: var(--text);
  overflow: hidden;
  -webkit-font-smoothing: antialiased;
}
button, input, select, textarea { font-family: inherit; color: inherit; }
.hidden { display: none !important; }

/* Scrollbars */
::-webkit-scrollbar { width: 7px; height: 7px; }
::-webkit-scrollbar-track { background: transparent; }
::-webkit-scrollbar-thumb { background: var(--border); border-radius: 99px; }
::-webkit-scrollbar-thumb:hover { background: var(--text-muted); }

/* Snowfall for Natal theme */
.snow-layer {
  position: fixed;
  inset: 0;
  pointer-events: none;
  z-index: 0;
  opacity: var(--snow-opacity, 0);
  transition: opacity 0.4s ease;
  background-image:
    radial-gradient(2px 2px at 10% 15%, rgba(255,255,255,0.95) 60%, transparent 100%),
    radial-gradient(2.5px 2.5px at 28% 42%, rgba(255,255,255,0.85) 60%, transparent 100%),
    radial-gradient(1.8px 1.8px at 52% 22%, rgba(255,255,255,0.9) 60%, transparent 100%),
    radial-gradient(2.2px 2.2px at 74% 60%, rgba(255,255,255,0.8) 60%, transparent 100%),
    radial-gradient(2px 2px at 90% 30%, rgba(255,255,255,0.9) 60%, transparent 100%),
    radial-gradient(3px 3px at 40% 78%, rgba(255,244,244,0.8) 60%, transparent 100%),
    radial-gradient(2px 2px at 66% 85%, rgba(255,255,255,0.75) 60%, transparent 100%);
  background-size: 360px 360px;
  animation: snowFall 22s linear infinite;
}
@keyframes snowFall {
  from { background-position: 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0; }
  to { background-position: 0 360px, 40px 360px, -30px 360px, 25px 360px, -20px 360px, 15px 360px, -35px 360px; }
}
@media (prefers-reduced-motion: reduce) {
  .snow-layer { animation: none; }
}

/* Shared Glass & Buttons */
.glass {
  background: var(--surface);
  backdrop-filter: blur(var(--blur));
  -webkit-backdrop-filter: blur(var(--blur));
  border: 1px solid var(--border);
}
.btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 6px;
  padding: 8px 13px;
  border-radius: 10px;
  border: 1px solid var(--border);
  background: var(--surface-strong);
  font-size: 0.87rem;
  font-weight: 500;
  cursor: pointer;
  transition: background 0.15s, border-color 0.15s, transform 0.1s;
}
.btn:hover:not(:disabled) { background: var(--surface-hover); border-color: var(--border-glow); }
.btn:disabled { opacity: 0.45; cursor: not-allowed; }
.btn-primary {
  background: var(--accent-grad);
  border-color: transparent;
  color: var(--accent-text);
}
.btn-primary:hover:not(:disabled) { filter: brightness(1.06); }
.btn-danger { color: var(--danger); border-color: rgba(220, 38, 38, 0.35); }
.btn-sm { padding: 5px 9px; font-size: 0.78rem; border-radius: 8px; }
.icon-btn {
  width: 34px; height: 34px;
  border-radius: 9px;
  border: 1px solid transparent;
  background: transparent;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  cursor: pointer;
  font-size: 1rem;
  color: var(--text-muted);
  transition: background 0.15s, color 0.15s, border-color 0.15s;
}
.icon-btn:hover { background: var(--surface-hover); color: var(--text); border-color: var(--border); }
.icon-btn.active { background: var(--accent-soft); color: var(--accent); border-color: var(--border-glow); }
.field {
  width: 100%;
  padding: 9px 12px;
  border-radius: 10px;
  border: 1px solid var(--border);
  background: var(--surface-strong);
  font-size: 0.9rem;
  outline: none;
}
.field:focus { border-color: var(--accent); box-shadow: 0 0 0 3px var(--accent-soft); }

/* Auth Screen */
.auth-wrap {
  position: relative;
  z-index: 1;
  height: 100%;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 20px;
  overflow-y: auto;
}
.auth-theme-btn { position: fixed; top: 16px; right: 16px; z-index: 5; }
.auth-card {
  width: 100%;
  max-width: 420px;
  padding: 28px 26px;
  border-radius: 22px;
  box-shadow: var(--shadow);
  border-color: var(--border-glow);
}
.brand-mark {
  width: 40px; height: 40px;
  border-radius: 12px;
  background: var(--accent-grad);
  color: var(--accent-text);
  display: inline-flex;
  align-items: center;
  justify-content: center;
  font-weight: 800;
  font-size: 1.05rem;
}
.auth-header { display: flex; align-items: center; gap: 12px; margin-bottom: 18px; }
.auth-header h1 { margin: 0; font-size: 1.3rem; }
.auth-header p { margin: 2px 0 0; font-size: 0.82rem; color: var(--text-muted); }
.auth-tabs { display: grid; grid-template-columns: 1fr 1fr; gap: 6px; padding: 4px; border-radius: 12px; background: var(--surface-hover); margin-bottom: 16px; }
.auth-tab { border: none; background: transparent; padding: 8px; border-radius: 9px; font-weight: 600; font-size: 0.86rem; cursor: pointer; color: var(--text-muted); }
.auth-tab.active { background: var(--surface-strong); color: var(--text); box-shadow: 0 2px 8px rgba(0,0,0,0.08); }
.form-group { margin-bottom: 12px; }
.form-group label { display: block; font-size: 0.78rem; color: var(--text-muted); margin-bottom: 4px; font-weight: 500; }
.banner {
  padding: 9px 12px;
  border-radius: 10px;
  font-size: 0.82rem;
  margin-bottom: 12px;
  border: 1px solid var(--border);
  background: var(--accent-soft);
}
.banner.err { background: rgba(220,38,38,0.12); border-color: rgba(220,38,38,0.35); color: var(--danger); }
.banner.ok { background: rgba(16,185,129,0.12); border-color: rgba(16,185,129,0.35); color: var(--ok); }
.divider { display: flex; align-items: center; gap: 10px; margin: 14px 0; color: var(--text-muted); font-size: 0.76rem; }
.divider::before, .divider::after { content: ""; flex: 1; height: 1px; background: var(--border); }

/* App Shell */
.app-shell {
  position: relative;
  z-index: 1;
  display: grid;
  grid-template-columns: 272px minmax(0, 1fr) 0px;
  height: 100%;
  transition: grid-template-columns 0.2s ease;
}
.app-shell.sidebar-collapsed { grid-template-columns: 0px minmax(0, 1fr) 0px; }
.app-shell.workbench-open { grid-template-columns: 272px minmax(0, 1fr) 390px; }
.app-shell.sidebar-collapsed.workbench-open { grid-template-columns: 0px minmax(0, 1fr) 390px; }

/* Sidebar */
.sidebar {
  display: flex;
  flex-direction: column;
  overflow: hidden;
  border-right: 1px solid var(--border);
  background: var(--surface);
  backdrop-filter: blur(var(--blur));
  -webkit-backdrop-filter: blur(var(--blur));
}
.sb-top { padding: 14px 12px 10px; display: flex; align-items: center; justify-content: space-between; gap: 8px; }
.sb-brand { display: flex; align-items: center; gap: 9px; font-weight: 700; font-size: 0.96rem; white-space: nowrap; }
.sb-actions { padding: 0 12px 10px; display: flex; gap: 6px; }
.sb-new { flex: 1; justify-content: flex-start; border-color: var(--border-glow); }
.sb-section-title {
  padding: 6px 14px 4px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  font-size: 0.72rem;
  letter-spacing: 0.04em;
  text-transform: uppercase;
  color: var(--text-muted);
  font-weight: 600;
}
.folder-chips { display: flex; flex-wrap: wrap; gap: 5px; padding: 0 12px 8px; }
.chip {
  padding: 4px 9px;
  border-radius: 99px;
  border: 1px solid var(--border);
  background: transparent;
  font-size: 0.75rem;
  color: var(--text-muted);
  cursor: pointer;
  white-space: nowrap;
}
.chip:hover { background: var(--surface-hover); color: var(--text); }
.chip.active { background: var(--accent-soft); border-color: var(--accent); color: var(--accent); font-weight: 600; }

.conv-list { flex: 1; overflow-y: auto; padding: 4px 8px 10px; }
.conv-item {
  display: flex;
  align-items: center;
  gap: 6px;
  padding: 8px 10px;
  border-radius: 10px;
  cursor: pointer;
  font-size: 0.85rem;
  border: 1px solid transparent;
  margin-bottom: 2px;
}
.conv-item:hover { background: var(--surface-hover); }
.conv-item.active { background: var(--accent-soft); border-color: var(--border-glow); }
.conv-title { flex: 1; overflow: hidden; text-overflow: ellipsis; white-space: nowrap; }
.conv-pin { font-size: 0.72rem; opacity: 0.8; }
.conv-more {
  opacity: 0;
  border: none;
  background: transparent;
  cursor: pointer;
  color: var(--text-muted);
  padding: 2px 5px;
  border-radius: 6px;
  font-size: 0.9rem;
}
.conv-item:hover .conv-more, .conv-item.active .conv-more { opacity: 1; }
.conv-more:hover { background: var(--surface-strong); color: var(--text); }

.sb-footer {
  border-top: 1px solid var(--border);
  padding: 10px 12px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 8px;
}
.user-chip { display: flex; align-items: center; gap: 8px; min-width: 0; flex: 1; }
.avatar {
  width: 32px; height: 32px;
  border-radius: 50%;
  background: var(--accent-grad);
  color: var(--accent-text);
  display: flex;
  align-items: center;
  justify-content: center;
  font-weight: 700;
  font-size: 0.84rem;
  flex-shrink: 0;
}
.user-meta { min-width: 0; }
.user-name { font-size: 0.83rem; font-weight: 600; white-space: nowrap; overflow: hidden; text-overflow: ellipsis; }
.user-role { font-size: 0.7rem; color: var(--text-muted); text-transform: uppercase; letter-spacing: 0.03em; }

/* Main Column */
.main-pane { display: flex; flex-direction: column; height: 100%; min-width: 0; position: relative; }
.topbar {
  height: 54px;
  padding: 0 14px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 10px;
  border-bottom: 1px solid var(--border);
  background: var(--surface);
  backdrop-filter: blur(var(--blur));
  -webkit-backdrop-filter: blur(var(--blur));
  flex-shrink: 0;
}
.topbar-left, .topbar-right { display: flex; align-items: center; gap: 6px; min-width: 0; }
.topbar-center { display: flex; align-items: center; gap: 6px; min-width: 0; flex: 1; justify-content: center; }
.active-title {
  font-size: 0.92rem;
  font-weight: 600;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
  max-width: 360px;
  cursor: pointer;
}
.status-dot {
  display: inline-flex;
  align-items: center;
  gap: 5px;
  padding: 4px 8px;
  border-radius: 99px;
  border: 1px solid var(--border);
  font-size: 0.72rem;
  color: var(--text-muted);
  white-space: nowrap;
}
.dot { width: 7px; height: 7px; border-radius: 50%; background: var(--text-muted); }
.dot.on { background: var(--ok); box-shadow: 0 0 6px var(--ok); }
.dot.off { background: var(--danger); }

/* Chat Messages */
.messages-scroll { flex: 1; overflow-y: auto; padding: 24px 18px 20px; }
.messages-inner { max-width: 840px; margin: 0 auto; display: flex; flex-direction: column; gap: 20px; }
.empty-state {
  margin: 12vh auto 0;
  text-align: center;
  max-width: 520px;
  padding: 28px 22px;
  border-radius: 22px;
}
.empty-state h2 { margin: 12px 0 6px; font-size: 1.5rem; font-weight: 650; }
.empty-state p { margin: 0 0 18px; color: var(--text-muted); font-size: 0.92rem; line-height: 1.55; }
.starter-grid { display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 8px; }
.starter-card {
  text-align: left;
  padding: 11px 13px;
  border-radius: 13px;
  border: 1px solid var(--border);
  background: var(--surface-strong);
  font-size: 0.82rem;
  color: var(--text);
  cursor: pointer;
  transition: border-color 0.15s, transform 0.1s;
}
.starter-card:hover { border-color: var(--border-glow); transform: translateY(-1px); }

.msg-row { display: flex; flex-direction: column; gap: 6px; }
.msg-user {
  align-self: flex-end;
  max-width: 82%;
  padding: 11px 16px;
  border-radius: 18px 18px 5px 18px;
  background: var(--accent-soft);
  border: 1px solid var(--border-glow);
  font-size: 0.95rem;
  line-height: 1.55;
  white-space: pre-wrap;
  word-wrap: break-word;
}
.msg-assistant-wrap { display: flex; align-items: flex-start; gap: 11px; }
.msg-ai-avatar {
  width: 28px; height: 28px;
  border-radius: 9px;
  background: var(--accent-grad);
  color: var(--accent-text);
  font-size: 0.72rem;
  font-weight: 800;
  display: flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
  margin-top: 2px;
}
.msg-assistant-body { flex: 1; min-width: 0; }
.msg-content { font-size: 0.96rem; line-height: 1.65; word-wrap: break-word; }
.msg-content p { margin: 0 0 11px; }
.msg-content p:last-child { margin-bottom: 0; }
.msg-content ul, .msg-content ol { margin: 6px 0 12px; padding-left: 22px; }
.msg-content table { border-collapse: collapse; margin: 10px 0; width: 100%; font-size: 0.87rem; }
.msg-content th, .msg-content td { border: 1px solid var(--border); padding: 7px 10px; text-align: left; }
.msg-content th { background: var(--surface-hover); }
.msg-content blockquote { margin: 10px 0; padding: 6px 14px; border-left: 3px solid var(--accent); background: var(--surface-hover); border-radius: 0 8px 8px 0; }
.msg-content :not(pre) > code {
  background: var(--surface-hover);
  padding: 2px 6px;
  border-radius: 6px;
  font-size: 0.87em;
  font-family: ui-monospace, SFMono-Regular, Menlo, monospace;
}

.code-block-wrap {
  margin: 12px 0;
  border-radius: 12px;
  overflow: hidden;
  border: 1px solid rgba(255,255,255,0.1);
  background: var(--code-bg);
}
.code-block-head {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 6px 12px;
  background: rgba(255,255,255,0.06);
  color: #cbd5e1;
  font-size: 0.74rem;
}
.code-block-btns { display: flex; gap: 6px; }
.code-btn {
  border: 1px solid rgba(255,255,255,0.18);
  background: rgba(255,255,255,0.06);
  color: #e2e8f0;
  border-radius: 6px;
  padding: 3px 8px;
  font-size: 0.72rem;
  cursor: pointer;
}
.code-btn:hover { background: rgba(255,255,255,0.16); }
.code-block-wrap pre { margin: 0; padding: 13px 14px; overflow-x: auto; font-size: 0.84rem; line-height: 1.5; color: #f1f5f9; }
.code-block-wrap pre code { font-family: "JetBrains Mono", ui-monospace, SFMono-Regular, monospace; }

.thinking-block {
  margin-bottom: 10px;
  border: 1px solid var(--border);
  border-radius: 10px;
  background: var(--surface-hover);
  padding: 6px 11px;
  font-size: 0.82rem;
}
.thinking-block summary { cursor: pointer; color: var(--text-muted); font-weight: 600; }
.thinking-body { margin-top: 6px; white-space: pre-wrap; color: var(--text-muted); max-height: 220px; overflow-y: auto; font-size: 0.8rem; }

.msg-meta {
  display: flex;
  align-items: center;
  flex-wrap: wrap;
  gap: 8px;
  margin-top: 7px;
  font-size: 0.74rem;
  color: var(--text-muted);
}
.model-badge {
  padding: 2px 8px;
  border-radius: 99px;
  border: 1px solid var(--border);
  background: var(--surface-strong);
  font-size: 0.71rem;
}
.model-badge.fallback { border-color: var(--warn); color: var(--warn); }
.msg-action-btn {
  border: none;
  background: transparent;
  color: var(--text-muted);
  cursor: pointer;
  padding: 2px 6px;
  border-radius: 6px;
  font-size: 0.74rem;
}
.msg-action-btn:hover { background: var(--surface-hover); color: var(--text); }

.compare-grid { display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 12px; }
.compare-card { padding: 12px 14px; border-radius: 14px; border: 1px solid var(--border); background: var(--surface); }
.streaming-cursor::after { content: "▍"; color: var(--accent); animation: blink 0.9s infinite; }
@keyframes blink { 0%, 100% { opacity: 1; } 50% { opacity: 0.15; } }

/* Floating Composer */
.composer-area { padding: 10px 18px 16px; flex-shrink: 0; }
.composer-box {
  max-width: 840px;
  margin: 0 auto;
  border-radius: 22px;
  padding: 12px 13px 10px;
  box-shadow: var(--shadow);
  border-color: var(--border-glow);
}
.composer-input {
  width: 100%;
  border: none;
  background: transparent;
  resize: none;
  outline: none;
  font-size: 0.95rem;
  line-height: 1.5;
  min-height: 44px;
  max-height: 200px;
  padding: 2px 4px;
}
.composer-bar {
  margin-top: 8px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 8px;
  flex-wrap: wrap;
}
.composer-left, .composer-right { display: flex; align-items: center; gap: 6px; flex-wrap: wrap; }
.mode-pill { display: inline-flex; padding: 3px; border-radius: 99px; border: 1px solid var(--border); background: var(--surface-hover); }
.mode-btn {
  border: none;
  background: transparent;
  padding: 4px 10px;
  border-radius: 99px;
  font-size: 0.76rem;
  font-weight: 600;
  color: var(--text-muted);
  cursor: pointer;
}
.mode-btn.active { background: var(--surface-strong); color: var(--accent); box-shadow: 0 2px 6px rgba(0,0,0,0.08); }
.mini-select {
  padding: 5px 8px;
  border-radius: 9px;
  border: 1px solid var(--border);
  background: var(--surface-strong);
  font-size: 0.77rem;
  max-width: 185px;
  outline: none;
}
.send-btn {
  min-width: 36px; height: 36px;
  border-radius: 12px;
  border: none;
  background: var(--accent-grad);
  color: var(--accent-text);
  font-weight: 700;
  padding: 0 12px;
  cursor: pointer;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 5px;
}
.send-btn.stop { background: var(--danger); color: #fff; }
.composer-hint { max-width: 840px; margin: 5px auto 0; text-align: center; font-size: 0.7rem; color: var(--text-muted); }

/* Right Workbench Drawer */
.workbench {
  display: flex;
  flex-direction: column;
  overflow: hidden;
  border-left: 1px solid var(--border);
  background: var(--surface);
  backdrop-filter: blur(var(--blur));
  -webkit-backdrop-filter: blur(var(--blur));
}
.wb-tabs { display: flex; align-items: center; gap: 4px; padding: 10px 10px 8px; border-bottom: 1px solid var(--border); }
.wb-tab {
  padding: 6px 10px;
  border-radius: 8px;
  border: 1px solid transparent;
  background: transparent;
  font-size: 0.78rem;
  font-weight: 600;
  color: var(--text-muted);
  cursor: pointer;
}
.wb-tab.active { background: var(--accent-soft); color: var(--accent); border-color: var(--border-glow); }
.wb-body { flex: 1; overflow-y: auto; padding: 12px; display: flex; flex-direction: column; gap: 10px; }
.preview-frame { width: 100%; flex: 1; min-height: 420px; border: 1px solid var(--border); border-radius: 12px; background: #fff; }
.info-card { padding: 12px; border-radius: 12px; border: 1px solid var(--border); background: var(--surface-strong); font-size: 0.83rem; line-height: 1.5; }

/* Modals & Toasts */
.modal-backdrop {
  position: fixed;
  inset: 0;
  z-index: 40;
  background: rgba(8, 12, 20, 0.52);
  backdrop-filter: blur(6px);
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 18px;
}
.modal-card {
  width: 100%;
  max-width: 600px;
  max-height: 86vh;
  display: flex;
  flex-direction: column;
  border-radius: 20px;
  border: 1px solid var(--border-glow);
  background: var(--surface-strong);
  box-shadow: var(--shadow);
  overflow: hidden;
}
.modal-head { padding: 15px 18px; display: flex; align-items: center; justify-content: space-between; border-bottom: 1px solid var(--border); }
.modal-head h3 { margin: 0; font-size: 1rem; }
.modal-body { padding: 16px 18px; overflow-y: auto; }
.theme-grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(126px, 1fr)); gap: 8px; }
.theme-card {
  padding: 9px 10px;
  border-radius: 11px;
  border: 1.5px solid var(--border);
  background: var(--surface);
  cursor: pointer;
  display: flex;
  align-items: center;
  gap: 8px;
  font-size: 0.8rem;
  font-weight: 500;
}
.theme-card.active { border-color: var(--accent); background: var(--accent-soft); }
.theme-swatch { width: 18px; height: 18px; border-radius: 50%; border: 1px solid rgba(0,0,0,0.16); flex-shrink: 0; }
.pref-row { display: flex; align-items: center; justify-content: space-between; gap: 12px; padding: 11px 0; border-bottom: 1px solid var(--border); }
.pref-row:last-child { border-bottom: none; }
.pref-title { font-size: 0.88rem; font-weight: 600; }
.pref-desc { font-size: 0.76rem; color: var(--text-muted); margin-top: 2px; }
.data-table { width: 100%; border-collapse: collapse; font-size: 0.8rem; }
.data-table th, .data-table td { border-bottom: 1px solid var(--border); padding: 8px 6px; text-align: left; }
.search-res-item { padding: 10px 12px; border-radius: 10px; cursor: pointer; border: 1px solid transparent; margin-bottom: 4px; }
.search-res-item:hover { background: var(--surface-hover); border-color: var(--border); }

.toast-wrap { position: fixed; bottom: 20px; right: 20px; z-index: 60; display: flex; flex-direction: column; gap: 8px; }
.toast {
  padding: 10px 14px;
  border-radius: 11px;
  background: var(--surface-strong);
  border: 1px solid var(--border-glow);
  box-shadow: var(--shadow);
  font-size: 0.83rem;
  max-width: 320px;
}
.toast.err { border-color: var(--danger); color: var(--danger); }

@media (max-width: 960px) {
  .app-shell, .app-shell.workbench-open, .app-shell.sidebar-collapsed { grid-template-columns: 1fr; }
  .sidebar { position: fixed; left: 0; top: 0; bottom: 0; width: 272px; z-index: 30; transform: translateX(0); transition: transform 0.2s; }
  .app-shell.sidebar-collapsed .sidebar { transform: translateX(-105%); }
  .workbench { position: fixed; right: 0; top: 0; bottom: 0; width: min(92vw, 390px); z-index: 30; transform: translateX(105%); transition: transform 0.2s; }
  .app-shell.workbench-open .workbench { transform: translateX(0); }
  .compare-grid { grid-template-columns: 1fr; }
  .starter-grid { grid-template-columns: 1fr; }
  .status-dot .st-label { display: none; }
}
EOF
C. /static/js/chat.js (Streaming SSE, Stop/Regen, Compare 2 Model, Markdown + Preview HTML/SVG)
Bash
cat <<'EOF' > /home/evankece325/homelab/ai-stack/custom-chat/static/js/chat.js
(() => {
  let activeControllers = [];

  function esc(str) {
    return String(str ?? "").replace(/[&<>"']/g, (c) => ({
      "&": "&amp;", "<": "&lt;", ">": "&gt;", '"': "&quot;", "'": "&#39;"
    }[c]));
  }

  function renderMarkdown(targetEl, rawText, isStreaming = false) {
    const text = rawText || "";
    if (window.marked && window.DOMPurify) {
      const parsed = window.marked.parse(text, { breaks: true, gfm: true });
      targetEl.innerHTML = window.DOMPurify.sanitize(parsed);
    } else {
      targetEl.innerHTML = `<pre style="white-space:pre-wrap;margin:0">${esc(text)}</pre>`;
    }

    targetEl.querySelectorAll("pre").forEach((pre) => {
      if (pre.parentElement && pre.parentElement.classList.contains("code-block-wrap")) return;
      const codeEl = pre.querySelector("code");
      const rawCode = codeEl ? codeEl.textContent : pre.textContent;
      const match = codeEl ? (codeEl.className || "").match(/language-([\w+-]+)/) : null;
      const lang = match ? match[1].toLowerCase() : "text";
      const canPreview = lang === "html" || lang === "htm" || lang === "svg";

      if (codeEl && window.hljs && !isStreaming) {
        try { window.hljs.highlightElement(codeEl); } catch (_) {}
      }

      const wrap = document.createElement("div");
      wrap.className = "code-block-wrap";

      const head = document.createElement("div");
      head.className = "code-block-head";
      head.innerHTML = `<span>${esc(lang)}</span><div class="code-block-btns"></div>`;
      const btnBox = head.querySelector(".code-block-btns");

      if (canPreview) {
        const pvBtn = document.createElement("button");
        pvBtn.className = "code-btn";
        pvBtn.type = "button";
        pvBtn.textContent = "Preview";
        pvBtn.addEventListener("click", () => openLivePreview(rawCode, lang));
        btnBox.appendChild(pvBtn);
      }

      const copyBtn = document.createElement("button");
      copyBtn.className = "code-btn";
      copyBtn.type = "button";
      copyBtn.textContent = "Salin";
      copyBtn.addEventListener("click", async () => {
        try {
          await navigator.clipboard.writeText(rawCode);
          copyBtn.textContent = "Disalin ✓";
          setTimeout(() => (copyBtn.textContent = "Salin"), 1400);
        } catch (_) {
          copyBtn.textContent = "Gagal";
        }
      });
      btnBox.appendChild(copyBtn);

      pre.parentNode.insertBefore(wrap, pre);
      wrap.appendChild(head);
      wrap.appendChild(pre);
    });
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

  async function parseSSE(resp, handlers) {
    const reader = resp.body.getReader();
    const decoder = new TextDecoder();
    let buffer = "";

    while (true) {
      const { done, value } = await reader.read();
      if (done) break;
      buffer += decoder.decode(value, { stream: true });
      const blocks = buffer.split("\n\n");
      buffer = blocks.pop() || "";

<!-- AKHIR-ISI-MURNI -->
<!-- ==================== PENANDA-AKHIR-BAGIAN ===================
BAGIAN            : 112 dari 151
FILE-INI          : part_112_dari_151.md
KATA-GLOBAL       : #468,840 s.d. #473,434 dari 650,101 kata
SHA256-ISI        : 2ace30ccfa2c
ID-KELUAR         : [BATAS-112]  --> cocokkan dengan ID-MASUK di awal part_113_dari_151.md
BERLANJUT-KE      : part_113_dari_151.md (dimulai di kata global #473,435)
ALASAN-POTONG     : batas maksimal (akhir baris sebelumnya)
BLOK-KODE-TERBUKA : YA (periksa tutup ``` di bagian berikut)
AKHIR-BAGIAN-INI  : "... += decoder.decode(value, { stream: true }); const blocks = buffer.split("\n\n"); buffer = blocks.pop() || "";"
AWAL-BAGIAN-BARU  : "for (const block of blocks) { if (!block.trim() || block.trim().startsWith(":")) continue; let evName = "message"; ..."
=============================================================== -->
