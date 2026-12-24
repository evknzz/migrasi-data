<!-- ==================== PENANDA-AWAL-BAGIAN ====================
BAGIAN            : 115 dari 151
FILE-INI          : part_115_dari_151.md
KATA-GLOBAL       : #482,632 s.d. #487,216 dari 650,101 kata (4,585 kata)
SHA256-ISI        : f10f4221d221
ID-MASUK          : [BATAS-114]  <-- cocokkan dengan ID-KELUAR di akhir part_114_dari_151.md
TERSAMBUNG-DARI   : part_114_dari_151.md (berakhir di kata global #482,631)
AKHIR-BAGIAN-LALU : "... name} @router.delete("/api/skills/{skill_id}") async def delete_skill(skill_id: str, user: dict = Depends(require_user_csrf)): async with get_db() as conn:"
AWAL-BAGIAN-INI   : "cur = await conn.execute("SELECT user_id, is_global FROM skills WHERE id = ?", (skill_id,)) row = ..."
=============================================================== -->
<!-- MULAI-ISI-MURNI -->
        cur = await conn.execute("SELECT user_id, is_global FROM skills WHERE id = ?", (skill_id,))
        row = await cur.fetchone()
        if not row:
            raise HTTPException(status_code=404, detail="Skill tidak ditemukan")
        if row["is_global"] and user["role"] != "admin":
            raise HTTPException(status_code=403, detail="Skill Global hanya bisa dihapus admin")
        if not row["is_global"] and row["user_id"] != user["id"]:
            raise HTTPException(status_code=403, detail="Bukan pemilik skill ini")
        await conn.execute("DELETE FROM skills WHERE id = ?", (skill_id,))
        await conn.commit()
    return {"ok": True}


@router.get("/api/skills/{skill_id}/download")
async def download_skill(skill_id: str, user: dict = Depends(require_user)):
    async with get_db() as conn:
        cur = await conn.execute(
            "SELECT slug, content_md FROM skills WHERE id = ? AND (is_global = 1 OR user_id = ?)",
            (skill_id, user["id"]),
        )
        row = await cur.fetchone()
    if not row:
        raise HTTPException(status_code=404, detail="Skill tidak ditemukan")
    return PlainTextResponse(
        row["content_md"],
        media_type="text/markdown; charset=utf-8",
        headers={"Content-Disposition": f'attachment; filename="{row["slug"]}.md"'},
    )
EOF
C. app/exports.py (#7 Export Multi-Gaya: Dibaca .md, AI Handoff Pack, HTML Siap Cetak/PDF, & Backup .json)
Bash
cat <<'EOF' > /home/evankece325/homelab/ai-stack/custom-chat/app/exports.py
import html
import json
import re

from fastapi import APIRouter, Depends, HTTPException, Query
from fastapi.responses import HTMLResponse, PlainTextResponse

from app.auth import require_user
from app.db import get_db

router = APIRouter()


def _safe_slug(title: str) -> str:
    s = re.sub(r"[^a-zA-Z0-9_-]+", "-", title.lower()).strip("-")
    return (s[:48] or "obrolan")


async def _get_conv_and_messages(conn, conv_id: str, user_id: str, branch: str):
    cur = await conn.execute(
        "SELECT * FROM conversations WHERE id = ? AND user_id = ?",
        (conv_id, user_id),
    )
    conv = await cur.fetchone()
    if not conv:
        raise HTTPException(status_code=404, detail="Percakapan tidak ditemukan")
    conv = dict(conv)

    cur_m = await conn.execute(
        "SELECT * FROM messages WHERE conversation_id = ? ORDER BY created_at ASC",
        (conv_id,),
    )
    all_msgs = [dict(r) for r in await cur_m.fetchall()]

    if branch == "all" or not conv.get("active_leaf_id"):
        return conv, all_msgs

    by_id = {m["id"]: m for m in all_msgs}
    chain = []
    visited = set()
    curr = conv["active_leaf_id"]
    while curr and curr in by_id and curr not in visited:
        visited.add(curr)
        chain.append(by_id[curr])
        curr = by_id[curr].get("parent_id")
    chain.reverse()
    return conv, chain


@router.get("/api/conversations/{conv_id}/export")
async def export_conversation(
    conv_id: str,
    style: str = Query(default="human", pattern="^(human|ai|html|json)$"),
    branch: str = Query(default="active", pattern="^(active|all)$"),
    download: int = Query(default=1),
    user: dict = Depends(require_user),
):
    async with get_db() as conn:
        conv, msgs = await _get_conv_and_messages(conn, conv_id, user["id"], branch)
        cur_a = await conn.execute(
            "SELECT id, message_id, original_name, mime_type, size_bytes FROM attachments WHERE conversation_id = ? AND user_id = ? AND upload_status = 'complete'",
            (conv_id, user["id"]),
        )
        attachments = [dict(r) for r in await cur_a.fetchall()]

    slug = _safe_slug(conv["title"])
    atts_by_msg: dict[str, list[dict]] = {}
    for a in attachments:
        if a.get("message_id"):
            atts_by_msg.setdefault(a["message_id"], []).append(a)

    if style == "json":
        payload = json.dumps(
            {
                "format": "evknz-ai-export-v1",
                "conversation": conv,
                "branch": branch,
                "messages": msgs,
                "attachments": attachments,
            },
            ensure_ascii=False,
            indent=2,
        )
        headers = {"Content-Disposition": f'attachment; filename="{slug}.json"'} if download else {}
        return PlainTextResponse(payload, media_type="application/json; charset=utf-8", headers=headers)

    if style == "ai":
        lines = [
            f"Lanjutkan percakapan berikut secara alami tanpa mengatakan 'berdasarkan handoff'.",
            f"",
            f'<conversation_handoff title="{html.escape(conv["title"], quote=True)}" mode="{conv["mode"]}">',
        ]
        if conv.get("summary_context"):
            lines.append("<summary>")
            lines.append(conv["summary_context"].strip())
            lines.append("</summary>")
        for m in msgs:
            model_attr = f' model="{html.escape(m.get("actual_model") or m.get("requested_model") or "", quote=True)}"' if m["role"] == "assistant" else ""
            lines.append(f'<turn role="{m["role"]}"{model_attr}>')
            for a in atts_by_msg.get(m["id"], []):
                lines.append(f'[Lampiran: {a["original_name"]} ({a["size_bytes"]} byte)]')
            lines.append(m["content"].strip())
            lines.append("</turn>")
        lines.append("</conversation_handoff>")
        body = "\n".join(lines) + "\n"
        headers = {"Content-Disposition": f'attachment; filename="{slug}-ai-handoff.md"'} if download else {}
        return PlainTextResponse(body, media_type="text/markdown; charset=utf-8", headers=headers)

    if style == "html":
        blocks = []
        if conv.get("summary_context"):
            blocks.append(f'<section class="summary"><strong>Ringkasan Konteks</strong><p>{html.escape(conv["summary_context"])}</p></section>')
        for m in msgs:
            role_label = "Kamu" if m["role"] == "user" else f"AI ({m.get('actual_model') or m.get('requested_model') or 'model'})"
            cls = "user" if m["role"] == "user" else "ai"
            att_html = "".join(
                f'<div class="att">📎 {html.escape(a["original_name"])} ({a["size_bytes"]} byte)</div>'
                for a in atts_by_msg.get(m["id"], [])
            )
            blocks.append(
                f'<article class="msg {cls}"><div class="role">{html.escape(role_label)}</div>{att_html}<div class="body">{html.escape(m["content"])}</div></article>'
            )
        doc = f"""<!doctype html>
<html lang="id"><head><meta charset="utf-8"><title>{html.escape(conv["title"])}</title>
<style>
  body {{ font-family: system-ui, -apple-system, sans-serif; max-width: 820px; margin: 32px auto; padding: 0 20px; color: #1f2937; line-height: 1.6; }}
  h1 {{ margin-bottom: 4px; font-size: 1.5rem; }} .meta {{ color: #6b7280; font-size: 0.85rem; margin-bottom: 24px; }}
  .summary {{ background: #f3f4f6; padding: 12px 16px; border-radius: 10px; margin-bottom: 18px; white-space: pre-wrap; }}
  .msg {{ padding: 14px 16px; border-radius: 12px; margin-bottom: 14px; border: 1px solid #e5e7eb; }}
  .msg.user {{ background: #eff6ff; border-color: #bfdbfe; }}
  .role {{ font-size: 0.78rem; font-weight: 700; text-transform: uppercase; color: #4b5563; margin-bottom: 6px; }}
  .att {{ font-size: 0.8rem; color: #374151; margin-bottom: 6px; }}
  .body {{ white-space: pre-wrap; word-wrap: break-word; font-size: 0.94rem; }}
  @media print {{ body {{ margin: 0; }} .msg {{ break-inside: avoid; }} }}
</style></head><body>
<h1>{html.escape(conv["title"])}</h1>
<div class="meta">Diekspor dari evknz AI · Diperbarui: {html.escape(conv["updated_at"])}</div>
{"".join(blocks)}
</body></html>"""
        headers = {"Content-Disposition": f'attachment; filename="{slug}.html"'} if download else {}
        return HTMLResponse(doc, headers=headers)

    # style == "human"
    lines = [
        f"# {conv['title']}",
        "",
        f"- **Diperbarui:** {conv['updated_at']}",
        f"- **Mode:** {conv['mode']}",
        "",
    ]
    if conv.get("summary_context"):
        lines += ["## Ringkasan Konteks", "", conv["summary_context"].strip(), ""]
    for m in msgs:
        heading = "### Kamu" if m["role"] == "user" else f"### AI · `{m.get('actual_model') or m.get('requested_model') or 'model'}`"
        lines += [heading, ""]
        for a in atts_by_msg.get(m["id"], []):
            lines.append(f"> 📎 Lampiran: `{a['original_name']}` ({a['size_bytes']} byte)")
        if atts_by_msg.get(m["id"]):
            lines.append("")
        lines += [m["content"].strip(), ""]
    body = "\n".join(lines)
    headers = {"Content-Disposition": f'attachment; filename="{slug}.md"'} if download else {}
    return PlainTextResponse(body, media_type="text/markdown; charset=utf-8", headers=headers)
EOF
D. Perbarui app/chat.py (Suntik Lampiran/Gambar + Skill / + Statistik Konteks + POST /summarize) & main.py
Bash
cat <<'EOF' > /home/evankece325/homelab/ai-stack/custom-chat/app/chat.py
import asyncio
import base64
import json
import os
import uuid

from fastapi import APIRouter, Depends, HTTPException, Query
from fastapi.responses import StreamingResponse
import httpx
from pydantic import BaseModel, Field

from app.auth import require_user, require_user_csrf
from app.db import ALLOWED_THEMES, get_db, utc_now
from app.uploads import INLINE_IMAGE_MIMES, _safe_path

router = APIRouter()

ROUTER_URL = os.getenv("ROUTER_URL", "http://9router:20128/v1").rstrip("/")
ROUTER_KEY = os.getenv("ROUTER_KEY", "")
HERMES_URL = os.getenv("HERMES_URL", "http://hermes:8642/v1").rstrip("/")
HERMES_KEY = os.getenv("HERMES_KEY", "")

MAX_ATTACH_CONTEXT_CHARS = 12000
MAX_TOTAL_ATTACH_CHARS = 28000
MAX_INLINE_IMG_BYTES = 6 * 1024 * 1024

_bg_tasks: set[asyncio.Task] = set()


def _sse_event(event: str, data: dict) -> str:
    return f"event: {event}\ndata: {json.dumps(data, ensure_ascii=False)}\n\n"


def _fts_query(raw: str) -> str:
    tokens = [t.strip() for t in raw.split() if t.strip()]
    if not tokens:
        return ""
    safe = ['"' + t.replace('"', '""') + '"*' for t in tokens[:8]]
    return " AND ".join(safe)


def _estimate_tokens(text: str) -> int:
    return max(1, len(text) // 4) if text else 0


async def _get_owned_conv(conn, conv_id: str, user_id: str) -> dict:
    cur = await conn.execute(
        "SELECT * FROM conversations WHERE id = ? AND user_id = ?",
        (conv_id, user_id),
    )
    row = await cur.fetchone()
    if not row:
        raise HTTPException(status_code=404, detail="Percakapan tidak ditemukan")
    return dict(row)


async def _build_history(conn, conv_id: str, leaf_id: str | None, max_messages: int = 40) -> list[dict]:
    if not leaf_id:
        return []
    cur = await conn.execute(
        "SELECT id, parent_id, role, content FROM messages WHERE conversation_id = ?",
        (conv_id,),
    )
    by_id = {r["id"]: dict(r) for r in await cur.fetchall()}

    cur_a = await conn.execute(
        """
        SELECT message_id, original_name, extracted_text, size_bytes
        FROM attachments
        WHERE conversation_id = ? AND message_id IS NOT NULL AND upload_status = 'complete'
        """,
        (conv_id,),
    )
    atts_by_msg: dict[str, list[dict]] = {}
    for a in await cur_a.fetchall():
        atts_by_msg.setdefault(a["message_id"], []).append(dict(a))

    chain = []
    visited = set()
    curr = leaf_id
    while curr and curr in by_id and curr not in visited:
        visited.add(curr)
        node = by_id[curr]
        content = node["content"]
        if curr != leaf_id and node["role"] == "user":
            msg_atts = atts_by_msg.get(curr, [])
            if msg_atts:
                notes = []
                for a in msg_atts:
                    if a["extracted_text"]:
                        notes.append(f'<attachment name="{a["original_name"]}">\n{a["extracted_text"][:4000]}\n</attachment>')
                    else:
                        notes.append(f'[Lampiran: {a["original_name"]} ({a["size_bytes"]} byte)]')
                content = content + "\n\n" + "\n\n".join(notes)
        chain.append({"role": node["role"], "content": content})
        curr = node["parent_id"]
    chain.reverse()
    return chain[-max_messages:]


def _build_current_user_payload(text: str, attachments: list[dict]) -> str | list[dict]:
    if not attachments:
        return text
    total_chars = 0
    text_blocks = [text] if text else []
    image_blocks: list[dict] = []

    for a in attachments:
        if a.get("extracted_text") and total_chars < MAX_TOTAL_ATTACH_CHARS:
            allow = min(MAX_ATTACH_CONTEXT_CHARS, MAX_TOTAL_ATTACH_CHARS - total_chars)
            excerpt = a["extracted_text"][:allow]
            total_chars += len(excerpt)
            text_blocks.append(f'<attachment name="{a["original_name"]}">\n{excerpt}\n</attachment>')
        elif a["mime_type"] in INLINE_IMAGE_MIMES and a["size_bytes"] <= MAX_INLINE_IMG_BYTES:
            try:
                p = _safe_path(a["stored_path"])
                if p.is_file():
                    b64 = base64.b64encode(p.read_bytes()).decode("ascii")
                    image_blocks.append(
                        {"type": "image_url", "image_url": {"url": f"data:{a['mime_type']};base64,{b64}"}}
                    )
            except Exception:
                text_blocks.append(f'[Gambar terlampir: {a["original_name"]}]')
        else:
            text_blocks.append(f'[Lampiran file: {a["original_name"]} ({a["size_bytes"]} byte, {a["mime_type"]})]')

    combined_text = "\n\n".join(text_blocks)
    if not image_blocks:
        return combined_text
    return [{"type": "text", "text": combined_text}, *image_blocks]


async def _finalize_message(
    msg_id: str,
    conv_id: str,
    user_id: str,
    content: str,
    thinking: str,
    actual_model: str,
    update_leaf: bool,
    had_error: bool,
) -> None:
    try:
        async with get_db() as conn:
            if had_error and not content:
                await conn.execute("DELETE FROM messages WHERE id = ?", (msg_id,))
            else:
                tokens = _estimate_tokens(content)
                await conn.execute(
                    """
                    UPDATE messages
                    SET content = ?, thinking_steps = ?, actual_model = ?, tokens_est = ?
                    WHERE id = ?
                    """,
                    (content, thinking, actual_model, tokens, msg_id),
                )
                await conn.execute("DELETE FROM messages_fts WHERE message_id = ?", (msg_id,))
                if content:
                    await conn.execute(
                        """
                        INSERT INTO messages_fts (message_id, conversation_id, user_id, content)
                        VALUES (?, ?, ?, ?)
                        """,
                        (msg_id, conv_id, user_id, content),
                    )
                if update_leaf:
                    await conn.execute(
                        "UPDATE conversations SET active_leaf_id = ?, updated_at = ? WHERE id = ?",
                        (msg_id, utc_now(), conv_id),
                    )
            await conn.commit()
    except Exception:
        pass


class PreferencesUpdate(BaseModel):
    theme: str | None = None
    font_style: str | None = None
    glass_intensity: str | None = None
    compare_enabled: bool | None = None
    default_model: str | None = None


class FolderCreate(BaseModel):
    name: str = Field(min_length=1, max_length=48)


class PersonaCreate(BaseModel):
    name: str = Field(min_length=1, max_length=48)
    system_prompt: str = Field(min_length=1, max_length=4000)


class ConversationCreate(BaseModel):
    title: str = Field(default="Obrolan Baru", max_length=120)
    folder_id: str | None = None
    persona_id: str | None = None
    mode: str = "router"
    model: str = ""


class ConversationUpdate(BaseModel):
    title: str | None = Field(default=None, max_length=120)
    folder_id: str | None = None
    clear_folder: bool = False
    persona_id: str | None = None
    clear_persona: bool = False
    is_pinned: bool | None = None
    model: str | None = None
    mode: str | None = None
    active_leaf_id: str | None = None
    summary_context: str | None = None


class SummarizeRequest(BaseModel):
    model: str = ""


class ChatStreamRequest(BaseModel):
    conversation_id: str | None = None
    parent_id: str | None = None
    mode: str = "router"
    model: str = ""
    persona_id: str | None = None
    content: str = ""
    regenerate: bool = False
    compare_group: str | None = None
    skip_user_save: bool = False
    attachment_ids: list[str] = Field(default_factory=list, max_length=20)
    skill_ids: list[str] = Field(default_factory=list, max_length=10)


@router.get("/api/preferences")
async def get_preferences(user: dict = Depends(require_user)):
    async with get_db() as conn:
        cur = await conn.execute("SELECT * FROM user_preferences WHERE user_id = ?", (user["id"],))
        row = await cur.fetchone()
    if not row:
        return {"theme": "natal", "font_style": "sans", "glass_intensity": "medium", "compare_enabled": False, "default_model": ""}
    return {
        "theme": row["theme"],
        "font_style": row["font_style"],
        "glass_intensity": row["glass_intensity"],
        "compare_enabled": bool(row["compare_enabled"]),
        "default_model": row["default_model"],
    }


@router.put("/api/preferences")
async def update_preferences(req: PreferencesUpdate, user: dict = Depends(require_user_csrf)):
    async with get_db() as conn:
        cur = await conn.execute("SELECT * FROM user_preferences WHERE user_id = ?", (user["id"],))
        row = await cur.fetchone()
        theme = row["theme"] if row else "natal"
        font_style = row["font_style"] if row else "sans"
        glass = row["glass_intensity"] if row else "medium"
        compare = row["compare_enabled"] if row else 0
        default_model = row["default_model"] if row else ""

        if req.theme is not None:
            if req.theme not in ALLOWED_THEMES:
                raise HTTPException(status_code=400, detail="Tema tidak dikenali")
            theme = req.theme
        if req.font_style is not None:
            if req.font_style not in ("sans", "serif", "mono"):
                raise HTTPException(status_code=400, detail="Gaya font tidak valid")
            font_style = req.font_style
        if req.glass_intensity is not None:
            if req.glass_intensity not in ("low", "medium", "high"):
                raise HTTPException(status_code=400, detail="Intensitas kaca tidak valid")
            glass = req.glass_intensity
        if req.compare_enabled is not None:
            compare = 1 if req.compare_enabled else 0
        if req.default_model is not None:
            default_model = req.default_model[:120]

        await conn.execute(
            """
            INSERT INTO user_preferences (user_id, theme, font_style, glass_intensity, compare_enabled, default_model, updated_at)
            VALUES (?, ?, ?, ?, ?, ?, ?)
            ON CONFLICT(user_id) DO UPDATE SET
                theme = excluded.theme,
                font_style = excluded.font_style,
                glass_intensity = excluded.glass_intensity,
                compare_enabled = excluded.compare_enabled,
                default_model = excluded.default_model,
                updated_at = excluded.updated_at
            """,
            (user["id"], theme, font_style, glass, compare, default_model, utc_now()),
        )
        await conn.commit()
    return {"theme": theme, "font_style": font_style, "glass_intensity": glass, "compare_enabled": bool(compare), "default_model": default_model}


@router.get("/api/models")
async def list_models(user: dict = Depends(require_user)):
    router_models: list[str] = []
    router_online = False
    error = ""
    headers = {"Authorization": f"Bearer {ROUTER_KEY}"} if ROUTER_KEY else {}
    try:
        async with httpx.AsyncClient(timeout=8.0) as client:
            resp = await client.get(f"{ROUTER_URL}/models", headers=headers)
            if resp.status_code == 200:
                router_online = True
                data = resp.json().get("data", [])
                router_models = [m["id"] for m in data if isinstance(m, dict) and m.get("id")]
            else:
                error = f"9Router HTTP {resp.status_code}"
    except Exception:
        error = "9Router belum terhubung"

    return {"router_online": router_online, "router_models": router_models, "hermes_available": user["role"] == "admin", "error": error}


@router.get("/api/status")
async def service_status(user: dict = Depends(require_user)):
    async def _probe(url: str, key: str) -> bool:
        headers = {"Authorization": f"Bearer {key}"} if key else {}
        try:
            async with httpx.AsyncClient(timeout=3.0) as client:
                r = await client.get(f"{url}/models", headers=headers)
                return r.status_code < 500
        except Exception:
            return False

    out = {"router_online": await _probe(ROUTER_URL, ROUTER_KEY)}
    if user["role"] == "admin":
        out["hermes_online"] = await _probe(HERMES_URL, HERMES_KEY)
    return out


@router.get("/api/folders")
async def list_folders(user: dict = Depends(require_user)):
    async with get_db() as conn:
        cur = await conn.execute("SELECT * FROM folders WHERE user_id = ? ORDER BY sort_order ASC, created_at ASC", (user["id"],))
        return {"folders": [dict(r) for r in await cur.fetchall()]}


@router.post("/api/folders")
async def create_folder(req: FolderCreate, user: dict = Depends(require_user_csrf)):
    fid = uuid.uuid4().hex
    now = utc_now()
    async with get_db() as conn:
        await conn.execute("INSERT INTO folders (id, user_id, name, sort_order, created_at) VALUES (?, ?, ?, 0, ?)", (fid, user["id"], req.name.strip(), now))
        await conn.commit()
    return {"id": fid, "name": req.name.strip(), "created_at": now}


@router.patch("/api/folders/{folder_id}")
async def rename_folder(folder_id: str, req: FolderCreate, user: dict = Depends(require_user_csrf)):
    async with get_db() as conn:
        upd = await conn.execute("UPDATE folders SET name = ? WHERE id = ? AND user_id = ?", (req.name.strip(), folder_id, user["id"]))
        if upd.rowcount == 0:
            raise HTTPException(status_code=404, detail="Folder tidak ditemukan")
        await conn.commit()
    return {"ok": True}


@router.delete("/api/folders/{folder_id}")
async def delete_folder(folder_id: str, user: dict = Depends(require_user_csrf)):
    async with get_db() as conn:
        await conn.execute("DELETE FROM folders WHERE id = ? AND user_id = ?", (folder_id, user["id"]))
        await conn.commit()
    return {"ok": True}


@router.get("/api/personas")
async def list_personas(user: dict = Depends(require_user)):
    async with get_db() as conn:
        cur = await conn.execute("SELECT * FROM personas WHERE is_global = 1 OR user_id = ? ORDER BY is_global DESC, created_at ASC", (user["id"],))
        return {"personas": [dict(r) for r in await cur.fetchall()]}


@router.post("/api/personas")
async def create_persona(req: PersonaCreate, user: dict = Depends(require_user_csrf)):
    pid = uuid.uuid4().hex
    now = utc_now()
    async with get_db() as conn:
        await conn.execute(
            "INSERT INTO personas (id, user_id, name, system_prompt, is_global, created_at) VALUES (?, ?, ?, ?, 0, ?)",
            (pid, user["id"], req.name.strip(), req.system_prompt.strip(), now),
        )
        await conn.commit()
    return {"id": pid, "name": req.name.strip(), "system_prompt": req.system_prompt.strip(), "is_global": 0}


@router.delete("/api/personas/{persona_id}")
async def delete_persona(persona_id: str, user: dict = Depends(require_user_csrf)):
    async with get_db() as conn:
        upd = await conn.execute("DELETE FROM personas WHERE id = ? AND user_id = ? AND is_global = 0", (persona_id, user["id"]))
        if upd.rowcount == 0:
            raise HTTPException(status_code=404, detail="Persona tidak ditemukan atau bawaan sistem")
        await conn.commit()
    return {"ok": True}


@router.get("/api/conversations")
async def list_conversations(folder_id: str | None = None, q: str = Query(default="", max_length=120), user: dict = Depends(require_user)):
    async with get_db() as conn:
        q_clean = q.strip()
        if q_clean:
            fts_q = _fts_query(q_clean)
            matched_ids: set[str] = set()
            if fts_q:
                try:
                    cur_f = await conn.execute(
                        "SELECT DISTINCT conversation_id FROM messages_fts WHERE user_id = ? AND messages_fts MATCH ? LIMIT 50",
                        (user["id"], fts_q),
                    )
                    matched_ids = {r["conversation_id"] for r in await cur_f.fetchall()}
                except Exception:
                    matched_ids = set()
            cur_t = await conn.execute("SELECT id FROM conversations WHERE user_id = ? AND title LIKE ? LIMIT 50", (user["id"], f"%{q_clean}%"))
            matched_ids |= {r["id"] for r in await cur_t.fetchall()}
            if not matched_ids:
                return {"conversations": []}
            placeholders = ",".join("?" for _ in matched_ids)
            cur = await conn.execute(
                f"SELECT * FROM conversations WHERE user_id = ? AND id IN ({placeholders}) ORDER BY is_pinned DESC, updated_at DESC",
                (user["id"], *matched_ids),
            )
        elif folder_id:
            cur = await conn.execute(
                "SELECT * FROM conversations WHERE user_id = ? AND folder_id = ? ORDER BY is_pinned DESC, updated_at DESC",
                (user["id"], folder_id),
            )
        else:
            cur = await conn.execute("SELECT * FROM conversations WHERE user_id = ? ORDER BY is_pinned DESC, updated_at DESC LIMIT 200", (user["id"],))
        return {"conversations": [dict(r) for r in await cur.fetchall()]}


@router.post("/api/conversations")
async def create_conversation(req: ConversationCreate, user: dict = Depends(require_user_csrf)):
    if req.mode not in ("router", "hermes"):
        raise HTTPException(status_code=400, detail="Mode tidak valid")
    if req.mode == "hermes" and user["role"] != "admin":
        raise HTTPException(status_code=403, detail="Agent Mode khusus admin")
    cid = uuid.uuid4().hex
    now = utc_now()
    async with get_db() as conn:
        await conn.execute(
            """
            INSERT INTO conversations (id, user_id, folder_id, persona_id, title, mode, model, is_pinned, created_at, updated_at)
            VALUES (?, ?, ?, ?, ?, ?, ?, 0, ?, ?)
            """,
            (cid, user["id"], req.folder_id, req.persona_id, req.title.strip() or "Obrolan Baru", req.mode, req.model, now, now),
        )
        await conn.commit()
    return {"id": cid, "title": req.title.strip() or "Obrolan Baru", "mode": req.mode, "model": req.model}


@router.get("/api/conversations/{conv_id}")
async def get_conversation(conv_id: str, user: dict = Depends(require_user)):
    async with get_db() as conn:
        conv = await _get_owned_conv(conn, conv_id, user["id"])
        cur = await conn.execute("SELECT * FROM messages WHERE conversation_id = ? ORDER BY created_at ASC", (conv_id,))
        msgs = [dict(r) for r in await cur.fetchall()]
        cur_a = await conn.execute(
            """
            SELECT id, conversation_id, message_id, original_name, mime_type, size_bytes, (extracted_text != '') AS has_text, LENGTH(extracted_text) AS text_len
            FROM attachments
            WHERE conversation_id = ? AND user_id = ? AND upload_status = 'complete'
            ORDER BY created_at ASC
            """,
            (conv_id, user["id"]),
        )
        atts = [dict(r) for r in await cur_a.fetchall()]

    msg_tokens = sum(m.get("tokens_est") or _estimate_tokens(m.get("content", "")) for m in msgs)
    summary_tokens = _estimate_tokens(conv.get("summary_context", ""))
    att_tokens = sum((a.get("text_len") or 0) // 4 for a in atts)
    return {
        "conversation": conv,
        "messages": msgs,
        "attachments": atts,
        "context_stats": {
            "messages_tokens": msg_tokens,
            "summary_tokens": summary_tokens,
            "attachment_tokens": att_tokens,
            "total_tokens": msg_tokens + summary_tokens + att_tokens,
        },
    }


@router.patch("/api/conversations/{conv_id}")
async def update_conversation(conv_id: str, req: ConversationUpdate, user: dict = Depends(require_user_csrf)):
    async with get_db() as conn:
        conv = await _get_owned_conv(conn, conv_id, user["id"])
        title = conv["title"] if req.title is None else (req.title.strip() or conv["title"])
        folder_id = None if req.clear_folder else (conv["folder_id"] if req.folder_id is None else req.folder_id)
        persona_id = None if req.clear_persona else (conv["persona_id"] if req.persona_id is None else req.persona_id)
        is_pinned = conv["is_pinned"] if req.is_pinned is None else (1 if req.is_pinned else 0)
        model = conv["model"] if req.model is None else req.model[:120]
        mode = conv["mode"] if req.mode is None else req.mode
        leaf = conv["active_leaf_id"] if req.active_leaf_id is None else req.active_leaf_id
        summary_ctx = conv["summary_context"] if req.summary_context is None else req.summary_context[:16000]

        if mode not in ("router", "hermes"):
            raise HTTPException(status_code=400, detail="Mode tidak valid")
        if mode == "hermes" and user["role"] != "admin":
            raise HTTPException(status_code=403, detail="Agent Mode khusus admin")

        await conn.execute(
            """
            UPDATE conversations
            SET title = ?, folder_id = ?, persona_id = ?, is_pinned = ?, model = ?, mode = ?, active_leaf_id = ?, summary_context = ?, updated_at = ?
            WHERE id = ? AND user_id = ?
            """,
            (title, folder_id, persona_id, is_pinned, model, mode, leaf, summary_ctx, utc_now(), conv_id, user["id"]),
        )
        await conn.commit()
    return {"ok": True}


@router.post("/api/conversations/{conv_id}/summarize")
async def summarize_conversation(conv_id: str, req: SummarizeRequest, user: dict = Depends(require_user_csrf)):
    async with get_db() as conn:
        conv = await _get_owned_conv(conn, conv_id, user["id"])
        chain = await _build_history(conn, conv_id, conv.get("active_leaf_id"), max_messages=80)

    if not chain:
        raise HTTPException(status_code=400, detail="Belum ada pesan untuk diringkas")

    transcript_lines = []
    if conv.get("summary_context"):
        transcript_lines.append(f"[Ringkasan sebelumnya]\n{conv['summary_context']}")
    for m in chain:
        role_lbl = "User" if m["role"] == "user" else "Assistant"
        transcript_lines.append(f"{role_lbl}: {m['content']}")
    transcript = "\n\n".join(transcript_lines)
    est_before = _estimate_tokens(transcript)

    model_name = req.model.strip() or conv.get("model") or "auto"
    headers = {"Content-Type": "application/json"}
    if ROUTER_KEY:
        headers["Authorization"] = f"Bearer {ROUTER_KEY}"
    payload = {
        "model": model_name,
        "stream": False,
        "messages": [
            {
                "role": "system",
                "content": (
                    "Buat ringkasan konteks percakapan yang padat, faktual, dan terstruktur dalam Bahasa Indonesia "
                    "agar sesi bisa dilanjutkan tanpa kehilangan keputusan penting, nama file/kode, angka, dan tugas terbuka. "
                    "Maksimal 350 kata."
                ),
            },
            {"role": "user", "content": transcript[:48000]},
        ],
    }

    try:
        async with httpx.AsyncClient(timeout=90.0) as client:
            resp = await client.post(f"{ROUTER_URL}/chat/completions", json=payload, headers=headers)
            if resp.status_code != 200:
                raise HTTPException(status_code=502, detail=f"Gagal meringkas (9Router HTTP {resp.status_code})")
            summary = resp.json()["choices"][0]["message"]["content"].strip()
    except HTTPException:
        raise
    except Exception as exc:
        raise HTTPException(status_code=502, detail=f"9Router tidak dapat dihubungi: {str(exc)[:140]}")

    async with get_db() as conn:
        await conn.execute(
            "UPDATE conversations SET summary_context = ?, updated_at = ? WHERE id = ? AND user_id = ?",
            (summary[:16000], utc_now(), conv_id, user["id"]),
        )
        await conn.commit()

    return {
        "summary_context": summary,
        "est_tokens_before": est_before,
        "est_tokens_after": _estimate_tokens(summary),
    }


@router.delete("/api/conversations/{conv_id}")
async def delete_conversation(conv_id: str, user: dict = Depends(require_user_csrf)):
    async with get_db() as conn:
        await _get_owned_conv(conn, conv_id, user["id"])
        await conn.execute("DELETE FROM messages_fts WHERE conversation_id = ? AND user_id = ?", (conv_id, user["id"]))
        await conn.execute("DELETE FROM conversations WHERE id = ? AND user_id = ?", (conv_id, user["id"]))
        await conn.commit()
    return {"ok": True}


@router.post("/api/chat")
async def chat_stream(req: ChatStreamRequest, user: dict = Depends(require_user_csrf)):
    mode = req.mode if req.mode in ("router", "hermes") else "router"
    if mode == "hermes" and user["role"] != "admin":
        raise HTTPException(status_code=403, detail="Agent Mode (Hermes) hanya untuk akun admin")

    if not req.regenerate and not req.content.strip() and not req.attachment_ids:
        raise HTTPException(status_code=400, detail="Pesan atau lampiran tidak boleh kosong")

    now = utc_now()
    parent_id = req.parent_id or None
    user_msg_id = parent_id or ""
    assistant_msg_id = uuid.uuid4().hex
    upstream_messages: list[dict] = []
    linked_attachments: list[dict] = []

    async with get_db() as conn:
        if req.conversation_id:
            conv = await _get_owned_conv(conn, req.conversation_id, user["id"])
            conv_id = conv["id"]
        else:
            conv_id = uuid.uuid4().hex
            title = (req.content.strip().replace("\n", " ")[:60] or "Obrolan Baru")
            await conn.execute(
                """
                INSERT INTO conversations (id, user_id, folder_id, persona_id, title, mode, model, is_pinned, created_at, updated_at)
                VALUES (?, ?, NULL, ?, ?, ?, ?, 0, ?, ?)
                """,
                (conv_id, user["id"], req.persona_id, title, mode, req.model[:120], now, now),
            )
            conv = {"persona_id": req.persona_id, "summary_context": "", "model": req.model[:120]}

        effective_persona_id = req.persona_id or conv.get("persona_id")
        if effective_persona_id:
            cur_p = await conn.execute(
                "SELECT system_prompt FROM personas WHERE id = ? AND (is_global = 1 OR user_id = ?)",
                (effective_persona_id, user["id"]),
            )
            prow = await cur_p.fetchone()
            if prow:
                upstream_messages.append({"role": "system", "content": prow["system_prompt"]})

        if req.skill_ids:
            ph = ",".join("?" for _ in req.skill_ids)
            cur_s = await conn.execute(
                f"SELECT name, content_md FROM skills WHERE id IN ({ph}) AND (is_global = 1 OR user_id = ?)",
                (*req.skill_ids, user["id"]),
            )
            srows = await cur_s.fetchall()
            if srows:
                combined_skills = "\n\n---\n\n".join(f"### Skill: {s['name']}\n{s['content_md']}" for s in srows)
                upstream_messages.append({"role": "system", "content": f"Ikuti instruksi skill berikut:\n\n{combined_skills}"})

        if conv.get("summary_context"):
            upstream_messages.append({"role": "system", "content": f"Ringkasan konteks sebelumnya:\n{conv['summary_context']}"})

        if req.regenerate or req.skip_user_save:
            if not parent_id:
                raise HTTPException(status_code=400, detail="parent_id wajib untuk regenerate/compare")
            chk = await conn.execute("SELECT id FROM messages WHERE id = ? AND conversation_id = ?", (parent_id, conv_id))
            if not await chk.fetchone():
                raise HTTPException(status_code=404, detail="Pesan acuan tidak ditemukan")
            user_msg_id = parent_id
        else:
            user_msg_id = uuid.uuid4().hex
            user_text = req.content.strip()
            await conn.execute(
                """
                INSERT INTO messages (id, conversation_id, parent_id, role, content, tokens_est, created_at)
                VALUES (?, ?, ?, 'user', ?, ?, ?)
                """,
                (user_msg_id, conv_id, parent_id, user_text, _estimate_tokens(user_text), now),
            )
            if user_text:
                await conn.execute(
                    "INSERT INTO messages_fts (message_id, conversation_id, user_id, content) VALUES (?, ?, ?, ?)",
                    (user_msg_id, conv_id, user["id"], user_text),
                )
            if req.attachment_ids:
                ph = ",".join("?" for _ in req.attachment_ids)
                cur_a = await conn.execute(
                    f"""
                    SELECT * FROM attachments
                    WHERE id IN ({ph}) AND user_id = ? AND upload_status = 'complete'
                    """,
                    (*req.attachment_ids, user["id"]),
                )
                linked_attachments = [dict(r) for r in await cur_a.fetchall()]
                for a in linked_attachments:
                    await conn.execute(
                        "UPDATE attachments SET conversation_id = ?, message_id = ? WHERE id = ? AND user_id = ?",
                        (conv_id, user_msg_id, a["id"], user["id"]),
                    )

        history = await _build_history(conn, conv_id, user_msg_id)
        if linked_attachments and history and history[-1]["role"] == "user":
            history[-1]["content"] = _build_current_user_payload(history[-1]["content"], linked_attachments)
        upstream_messages.extend(history)

        requested_model = "hermes-agent" if mode == "hermes" else (req.model.strip() or conv.get("model") or "auto")
        await conn.execute(
            """
            INSERT INTO messages (id, conversation_id, parent_id, role, content, requested_model, compare_group, created_at)
            VALUES (?, ?, ?, 'assistant', '', ?, ?, ?)
            """,
            (assistant_msg_id, conv_id, user_msg_id, requested_model, req.compare_group, utc_now()),
        )
        await conn.execute(
            "UPDATE conversations SET updated_at = ?, mode = ?, model = ? WHERE id = ?",
            (utc_now(), mode, requested_model if mode == "router" else conv.get("model", ""), conv_id),
        )
        await conn.commit()

    url = f"{HERMES_URL}/chat/completions" if mode == "hermes" else f"{ROUTER_URL}/chat/completions"
    api_key = HERMES_KEY if mode == "hermes" else ROUTER_KEY
    headers = {"Content-Type": "application/json"}
    if api_key:
        headers["Authorization"] = f"Bearer {api_key}"
    payload = {"model": requested_model, "messages": upstream_messages, "stream": True}

    async def event_generator():
        state = {"content": "", "thinking": "", "actual_model": "", "error": False}
        queue: asyncio.Queue[str | None] = asyncio.Queue()

        yield _sse_event(
            "meta",
            {
                "conversation_id": conv_id,
                "user_message_id": user_msg_id,
                "assistant_message_id": assistant_msg_id,
                "requested_model": requested_model,
                "mode": mode,
                "attachments": [{"id": a["id"], "original_name": a["original_name"], "size_bytes": a["size_bytes"]} for a in linked_attachments],
            },
        )

        async def _producer():
            try:
                timeout = httpx.Timeout(240.0, connect=10.0)
                async with httpx.AsyncClient(timeout=timeout) as client:
                    async with client.stream("POST", url, json=payload, headers=headers) as resp:
                        if resp.status_code != 200:
                            raw_err = (await resp.aread()).decode("utf-8", errors="ignore")[:300]
                            state["error"] = True
                            await queue.put(_sse_event("error", {"message": f"Upstream {resp.status_code}: {raw_err}"}))
                            return
                        async for line in resp.aiter_lines():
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
        headers={"Cache-Control": "no-cache", "Connection": "keep-alive", "X-Accel-Buffering": "no"},
    )
EOF

cat <<'EOF' > /home/evankece325/homelab/ai-stack/custom-chat/main.py
from contextlib import asynccontextmanager
from pathlib import Path

from dotenv import load_dotenv
from fastapi import FastAPI, Request
from fastapi.responses import FileResponse, JSONResponse
from fastapi.staticfiles import StaticFiles

load_dotenv()

from app import auth, chat, exports, skills, uploads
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
app.include_router(uploads.router)
app.include_router(skills.router)
app.include_router(exports.router)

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
E. Rebuild & Uji Cepat Gelombang 2
Bash
cd /home/evankece325/homelab/ai-stack
docker compose up -d --build custom-chat
sleep 4
docker logs custom-chat --tail 15
curl -s http://127.0.0.1:3000/health; echo
curl -s -o /dev/null -w "UI HTTP: %{http_code}\n" http://127.0.0.1:3000/
Verifikasi: Log Uvicorn bersih tanpa traceback, /health mengembalikan {"status":"ok"}, dan UI HTTP: 200 (jika frontend Gelombang 1 sudah dipasang).

Balas dengan:

Hasil curl -s [https://ai.evdev.my.id/health](https://ai.evdev.my.id/health) setelah hostname ai.evdev.my.id ditambahkan di Cloudflare.

Output perintah inspeksi 9router & hermes-agent dari Bagian 3.

Konfirmasi hasil rebuild & docker logs custom-chat.

Begitu tiga data itu masuk, di giliran berikutnya saya langsung susun docker-compose.yml final lengkap (9router + hermes-agent + custom-chat) sekaligus UI Frontend Gelombang 2 (features.js untuk chunked upload + Ctrl+V, edit pesan & navigasi < 1 / N > branching, modal export 4 gaya, autocomplete / & upload SKILL.md, serta meter konteks + tombol "Ringkas & Lanjutkan").

tunggu dulu, saya baru selesai menjalankan kode frontend, belum "Langkah Lanjut Sekarang (Tutup Gelombang 1)". tolong lanjutkan dari situ atau itu sebenarnya tidak diperlukan?

Langkah 1 dan 2 tetap diperlukan sebelum lanjut ke Gelombang 2 maupun membuka domain publik ai.evdev.my.id. Langkah 3 tidak perlu diulang karena output free -h, df -h, docker ps, cloudflared, dan ls -la sudah masuk di pesan sebelumnya.

Ringkasan alasannya:

Bagian "Tutup Gelombang 1"	Status	Alasan
Rebuild (--build)	Wajib	Dockerfile menyalin frontend saat build (COPY static ./static), jadi file yang baru kamu buat belum masuk ke container yang sedang jalan.
COOKIE_SECURE=false sementara	Perlu untuk tes HTTP lokal	Mencegah browser menahan cookie sesi saat diakses lewat [http://127.0.0.1:3000](http://127.0.0.1:3000). Nanti wajib dikembalikan ke true saat [https://ai.evdev.my.id](https://ai.evdev.my.id) aktif.
Daftar akun pertama via SSH tunnel	Penting untuk keamanan	Status "needs_bootstrap":true membuat pendaftar pertama otomatis menjadi admin. Amankan akun ini secara lokal dulu sebelum domain terekspos ke internet.
Langkah 3 (audit server)	Lewati	Datanya sudah lengkap.
Kode Gelombang 2 (pesan sebelumnya)	Tunda dulu	Jangan dijalankan dulu sampai login dan UI Gelombang 1 bersih, supaya kalau ada error tidak tercampur.
Lanjutkan dari Sini
Set COOKIE_SECURE=false sementara, rebuild custom-chat, lalu cek HTTP
Jalankan di terminal evknz (pakai sudo untuk sed karena folder dibuat saat kamu di prompt root):

Bash
cd /home/evankece325/homelab/ai-stack
sudo sed -i 's/^COOKIE_SECURE=true/COOKIE_SECURE=false/' custom-chat/.env
grep '^COOKIE_SECURE=' custom-chat/.env
docker compose up -d --build custom-chat
sleep 5
curl -s -o /dev/null -w "UI: %{http_code}\n" http://127.0.0.1:3000/
curl -s -o /dev/null -w "CSS: %{http_code}\n" http://127.0.0.1:3000/static/css/themes.css
curl -s -o /dev/null -w "JS: %{http_code}\n" http://127.0.0.1:3000/static/js/app.js
<!-- AKHIR-ISI-MURNI -->
<!-- ==================== PENANDA-AKHIR-BAGIAN ===================
BAGIAN            : 115 dari 151
FILE-INI          : part_115_dari_151.md
KATA-GLOBAL       : #482,632 s.d. #487,216 dari 650,101 kata
SHA256-ISI        : f10f4221d221
ID-KELUAR         : [BATAS-115]  --> cocokkan dengan ID-MASUK di awal part_116_dari_151.md
BERLANJUT-KE      : part_116_dari_151.md (dimulai di kata global #487,217)
ALASAN-POTONG     : batas maksimal (akhir baris sebelumnya)
BLOK-KODE-TERBUKA : YA (periksa tutup ``` di bagian berikut)
AKHIR-BAGIAN-INI  : "... -s -o /dev/null -w "CSS: %{http_code}\n" http://127.0.0.1:3000/static/css/themes.css curl -s -o /dev/null -w "JS: %{http_code}\n" http://127.0.0.1:3000/static/js/app.js"
AWAL-BAGIAN-BARU  : "Verifikasi: Terminal menampilkan COOKIE_SECURE=false, lalu UI: 200, CSS: 200, dan JS: 200. (Kalau CSS atau ..."
=============================================================== -->
