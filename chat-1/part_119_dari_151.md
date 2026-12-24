<!-- ==================== PENANDA-AWAL-BAGIAN ====================
BAGIAN            : 119 dari 151
FILE-INI          : part_119_dari_151.md
KATA-GLOBAL       : #501,008 s.d. #505,600 dari 650,101 kata (4,593 kata)
SHA256-ISI        : 8d9b64cd295d
ID-MASUK          : [BATAS-118]  <-- cocokkan dengan ID-KELUAR di akhir part_118_dari_151.md
TERSAMBUNG-DARI   : part_118_dari_151.md (berakhir di kata global #501,007)
AKHIR-BAGIAN-LALU : "... headers = {"Content-Disposition": f'attachment; filename="{slug}.md"'} if download else {} return PlainTextResponse("\n".join(lines), media_type="text/markdown; charset=utf-8", headers=headers) EOF"
AWAL-BAGIAN-INI   : "cat <<'EOF' > /home/evankece325/homelab/ai-stack/custom-chat/app/chat.py import asyncio import base64 import json import os import uuid from ..."
=============================================================== -->
<!-- MULAI-ISI-MURNI -->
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
    cur = await conn.execute("SELECT * FROM conversations WHERE id = ? AND user_id = ?", (conv_id, user_id))
    row = await cur.fetchone()
    if not row:
        raise HTTPException(status_code=404, detail="Percakapan tidak ditemukan")
    return dict(row)


async def _build_history(conn, conv_id: str, leaf_id: str | None, max_messages: int = 40) -> list[dict]:
    if not leaf_id:
        return []
    cur = await conn.execute(
        "SELECT id, parent_id, role, content, actual_model FROM messages WHERE conversation_id = ?",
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
        if node.get("actual_model") == "error":
            curr = node["parent_id"]
            continue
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
                    image_blocks.append({"type": "image_url", "image_url": {"url": f"data:{a['mime_type']};base64,{b64}"}})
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
    delete_empty: bool,
) -> None:
    try:
        async with get_db() as conn:
            if delete_empty and not content:
                await conn.execute("DELETE FROM messages WHERE id = ?", (msg_id,))
            else:
                tokens = 0 if actual_model == "error" else _estimate_tokens(content)
                await conn.execute(
                    "UPDATE messages SET content = ?, thinking_steps = ?, actual_model = ?, tokens_est = ? WHERE id = ?",
                    (content, thinking, actual_model, tokens, msg_id),
                )
                await conn.execute("DELETE FROM messages_fts WHERE message_id = ?", (msg_id,))
                if content and actual_model != "error":
                    await conn.execute(
                        "INSERT INTO messages_fts (message_id, conversation_id, user_id, content) VALUES (?, ?, ?, ?)",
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

    msg_tokens = sum(m.get("tokens_est") or (0 if m.get("actual_model") == "error" else _estimate_tokens(m.get("content", ""))) for m in msgs)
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

    return {"summary_context": summary, "est_tokens_before": est_before, "est_tokens_after": _estimate_tokens(summary)}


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
                "INSERT INTO messages (id, conversation_id, parent_id, role, content, tokens_est, created_at) VALUES (?, ?, ?, 'user', ?, ?, ?)",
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
                    f"SELECT * FROM attachments WHERE id IN ({ph}) AND user_id = ? AND upload_status = 'complete'",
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
            "INSERT INTO messages (id, conversation_id, parent_id, role, content, requested_model, compare_group, created_at) VALUES (?, ?, ?, 'assistant', '', ?, ?, ?)",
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
        state = {"content": "", "thinking": "", "actual_model": "", "error": False, "error_msg": ""}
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
                            msg_e = f"Upstream {resp.status_code}: {raw_err}"
                            state["error"] = True
                            state["error_msg"] = msg_e
                            await queue.put(_sse_event("error", {"message": msg_e}))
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
                target = "Hermes Agent" if mode == "hermes" else "9Router"
                msg_e = f"Tidak bisa terhubung ke {target} ({url})"
                state["error"] = True
                state["error_msg"] = msg_e
                await queue.put(_sse_event("error", {"message": msg_e}))
            except asyncio.CancelledError:
                raise
            except Exception as exc:
                msg_e = f"Stream terputus: {str(exc)[:200]}"
                state["error"] = True
                state["error_msg"] = msg_e
                await queue.put(_sse_event("error", {"message": msg_e}))
            finally:
                await queue.put(None)

        def _build_final():
            final_text = state["content"]
            actual_m = state["actual_model"] or requested_model
            if state["error"] and state["error_msg"]:
                if not final_text:
                    final_text = f"> ⚠ {state['error_msg']}"
                    actual_m = "error"
                else:
                    final_text = f"{final_text}\n\n> ⚠ {state['error_msg']}"
            return final_text, actual_m

        producer = asyncio.create_task(_producer())
        finalized = False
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
            final_text, actual_m = _build_final()
            await _finalize_message(
                assistant_msg_id,
                conv_id,
                user["id"],
                final_text,
                state["thinking"],
                actual_m,
                update_leaf=not req.skip_user_save,
                delete_empty=not final_text,
            )
            finalized = True
            yield _sse_event(
                "done",
                {
                    "assistant_message_id": assistant_msg_id,
                    "actual_model": actual_m,
                    "tokens_est": 0 if actual_m == "error" else _estimate_tokens(final_text),
                },
            )
        finally:
            if not producer.done():
                producer.cancel()
            if not finalized:
                final_text, actual_m = _build_final()
                task = asyncio.create_task(
                    _finalize_message(
                        assistant_msg_id,
                        conv_id,
                        user["id"],
                        final_text,
                        state["thinking"],
                        actual_m,
                        update_leaf=not req.skip_user_save,
                        delete_empty=not final_text,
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
    if request.url.path == "/" or request.url.path.startswith("/static/"):
        resp.headers["Cache-Control"] = "no-cache, must-revalidate"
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
Verifikasi: Cek kelima file backend sudah ada: ls -l /home/evankece325/homelab/ai-stack/custom-chat/app/{uploads,skills,exports,chat}.py /home/evankece325/homelab/ai-stack/custom-chat/main.py — semua tampil tanpa No such file or directory.

Pastikan chat.js di disk sudah versi Gelombang 2 & pasang cache-busting
Jalankan pemeriksaan renderAttachmentsBar sekaligus menambahkan ?v=2.1 pada index.html:

Bash
python3 - <<'PYEOF'
from pathlib import Path

BASE = Path("/home/evankece325/homelab/ai-stack/custom-chat/static")

chat_js = (BASE / "js/chat.js").read_text()
assert "renderAttachmentsBar" in chat_js, (
    "static/js/chat.js di disk masih versi Gelombang 1! "
    "Jalankan ulang blok 'C. /static/js/chat.js' dari balasan Gelombang 2 dulu."
)

idx_p = BASE / "index.html"
idx_src = idx_p.read_text()
for path in [
    "/static/css/themes.css",
    "/static/css/base.css",
    "/static/css/wave2.css",
    "/static/js/chat.js",
    "/static/js/features.js",
    "/static/js/app.js",
]:
    idx_src = idx_src.replace(f'"{path}"', f'"{path}?v=2.1"')
idx_p.write_text(idx_src)
print("FRONTEND CHECK & CACHE-BUST OK")
PYEOF
Verifikasi: Terminal mencetak FRONTEND CHECK & CACHE-BUST OK. (Kalau muncul AssertionError: static/js/chat.js di disk masih versi Gelombang 1!, salin ulang blok C. /static/js/chat.js dari balasan Gelombang 2 lalu ulangi langkah 2.)

Rebuild custom-chat dan pastikan endpoint tidak lagi 404

Bash
cd /home/evankece325/homelab/ai-stack
docker compose up -d --build custom-chat
sleep 5
docker logs custom-chat --tail 15
curl -s -o /dev/null -w "health: %{http_code}\n" http://127.0.0.1:3000/health
curl -s -o /dev/null -w "skills: %{http_code}\n" http://127.0.0.1:3000/api/skills
curl -sI http://127.0.0.1:3000/static/js/chat.js?v=2.1 | grep -iE 'http/|cache-control'
Verifikasi: Log Uvicorn bersih tanpa traceback, health: 200, skills: 401 (bukan 404 lagi — artinya rute ada dan terlindungi auth), serta header cache-control: no-cache, must-revalidate tampil.

Hard refresh browser & tes kirim pesan
Di tab [http://127.0.0.1:3000](http://127.0.0.1:3000), tekan Ctrl + Shift + R, klik riwayat lama "halo, tolong jelaskan kamu berjalan menggunakan apa?" lalu kirim satu pesan tes baru.

Verifikasi: Pesanmu tidak hilang dan layar tidak lagi kosong melompong. Di riwayat lama pesan user muncul; pada pesan baru, selama 9Router masih merah, muncul kartu balasan berisi ⚠ Tidak bisa terhubung ke 9Router ([http://9](http://9)router:20128/v1/chat/completions) dengan badge auto → error yang tetap bertahan setelah refresh (F5).

Supaya 9Router & Hermes Langsung Hijau (AI Benar-Benar Menjawab)
Setelah langkah 4 normal, kirimkan output perintah inspeksi kedua repo ini agar saya langsung menuliskan docker-compose.yml lengkap untuk menyalakan 9router dan hermes-agent di jaringan ai_nw:

Bash
cd /home/evankece325/homelab/ai-stack
echo "=== 9ROUTER COMPOSE ==="; cat 9router/docker-compose.yml
echo "=== 9ROUTER ENV ==="; cat 9router/.env.example
echo "=== 9ROUTER API ROUTES ==="; find 9router/src/app/api -maxdepth 3 -type f 2>/dev/null | sort | head -n 60
echo "=== HERMES COMPOSE ==="; cat hermes-agent/docker-compose.yml
echo "=== HERMES ENV KEYS ==="; grep -nE '^(# *)?(API_SERVER|OPENAI|HERMES_HOME|WEBAPP|DASHBOARD|CRON|GATEWAY|AUTH|TELEGRAM|DISCORD)' hermes-agent/.env.example | head -n 60
echo "=== HERMES DOCKERFILE TAIL ==="; tail -n 55 hermes-agent/Dockerfile
echo "=== HERMES GATEWAY FILES ==="; find hermes-agent/gateway -maxdepth 2 -name '*.py' 2>/dev/null | sort | head -n 40
Traceback (most recent call last):

File "<stdin>", line 6, in <module>

AssertionError: static/js/chat.js di disk masih versi Gelombang 1! Jalankan ulang blok 'C. /static/js/chat.js' dari balasan Gelombang 2 dulu.

root@evknz:/home/evankece325/homelab/ai-stack#

Pengecekan berhasil menangkap masalahnya: static/js/chat.js di disk memang masih Gelombang 1, sehingga skrip sengaja berhenti sebelum sempat memasang cache-busting (?v=2.1) di index.html.

Supaya chat langsung bisa dikirim lagi tanpa layar kosong sekarang juga, jangan timpa chat.js secara asal dulu (karena tanda tangan fungsi window.ChatUI.* antara chat.js lama dan app.js/features.js baru harus klop). Pasang dulu guard di app.js, aktifkan cache-busting di index.html, rebuild backend Gelombang 2 yang sudah kamu tulis tadi, lalu ambil daftar pemanggilan window.ChatUI agar saya bisa menuliskan static/js/chat.js Gelombang 2 utuh yang 100% cocok dengan file di servermu.

Langkah Perbaikan
Pasang guard sementara di app.js dan cache-busting di index.html
Perintah ini mencegah handleSend() crash saat renderAttachmentsBar belum ada, sekaligus menaikkan versi query statis ke ?v=2.1 (aman dijalankan ulang, tidak akan menduplikasi ?v=2.1):

Bash
python3 - <<'PYEOF'
from pathlib import Path

BASE = Path("/home/evankece325/homelab/ai-stack/custom-chat/static")

# 1. Guard renderAttachmentsBar di app.js
app_p = BASE / "js/app.js"
app_src = app_p.read_text()
a_old = "const attBar = window.ChatUI.renderAttachmentsBar(extras.attachments);"
a_new = 'const attBar = typeof window.ChatUI.renderAttachmentsBar === "function" ? window.ChatUI.renderAttachmentsBar(extras.attachments) : null;'
if a_old in app_src:
    app_p.write_text(app_src.replace(a_old, a_new, 1))
    print("app.js guard: PATCHED")
elif a_new in app_src:
    print("app.js guard: ALREADY PATCHED")
else:
    print("app.js guard: BARIS TARGET TIDAK DITEMUKAN (cek hasil grep di langkah 4)")

updated_app = app_p.read_text()
hits = [f"L{i}: {ln.strip()}" for i, ln in enumerate(updated_app.splitlines(), 1) if "renderAttachmentsBar" in ln]
if hits:
    print("Referensi renderAttachmentsBar di app.js:\n  " + "\n  ".join(hits))

# 2. Cache-busting CSS & JS di index.html
idx_p = BASE / "index.html"
idx_src = idx_p.read_text()
for path in [
    "/static/css/themes.css",
    "/static/css/base.css",
    "/static/css/wave2.css",
    "/static/js/chat.js",
    "/static/js/features.js",
    "/static/js/app.js",
]:
    idx_src = idx_src.replace(f'"{path}"', f'"{path}?v=2.1"')
idx_p.write_text(idx_src)
print("index.html cache-bust: OK")
PYEOF
Verifikasi: Terminal menampilkan app.js guard: PATCHED (atau ALREADY PATCHED) dan index.html cache-bust: OK tanpa traceback.

Rebuild custom-chat dan pastikan backend Gelombang 2 aktif

Bash
cd /home/evankece325/homelab/ai-stack
docker compose up -d --build custom-chat
sleep 5
docker logs custom-chat --tail 15
curl -s -o /dev/null -w "health: %{http_code}\n" http://127.0.0.1:3000/health
curl -s -o /dev/null -w "skills: %{http_code}\n" http://127.0.0.1:3000/api/skills
curl -sI "http://127.0.0.1:3000/static/js/chat.js?v=2.1" | grep -iE 'http/|cache-control'
Verifikasi: Log Uvicorn bersih tanpa traceback, health: 200, skills: 401 (berarti rute Gelombang 2 sudah hidup, bukan 404 lagi), dan header cache-control: no-cache, must-revalidate muncul.

Hard refresh browser & tes kirim pesan
Buka [http://127.0.0.1:3000](http://127.0.0.1:3000), tekan Ctrl + Shift + R, klik riwayat lama ("halo, tolong jelaskan kamu berjalan menggunakan apa?"), lalu kirim 1 pesan tes.

Verifikasi: Pesan tidak lagi menghilang ke layar kosong. Selama 9Router masih merah, muncul kartu balasan berisi ⚠ Tidak bisa terhubung ke 9Router ([http://9](http://9)router:20128/v1/chat/completions) yang tetap tersimpan setelah F5. Jika masih ada error di DevTools (F12) → Console, catat pesan merahnya.

Ambil kontrak window.ChatUI agar chat.js Gelombang 2 bisa ditulis utuh
Jalankan perintah inspeksi ini dan tempelkan hasilnya ke balasan berikutnya:

Bash
cd /home/evankece325/homelab/ai-stack/custom-chat
echo "=== FILES ==="
ls -la app/ static/js/ static/css/
echo "=== CHATUI CALLS (APP & FEATURES) ==="
grep -nC 2 "ChatUI" static/js/app.js static/js/features.js
echo "=== CHAT.JS EXPORTS ==="
wc -l static/js/chat.js
grep -nE "window\.ChatUI|function |actual_model|error" static/js/chat.js | head -n 60
tail -n 25 static/js/chat.js
Verifikasi: Output menampilkan daftar file, seluruh baris pemanggilan ChatUI.* beserta konteksnya, dan struktur ekspor static/js/chat.js.

Setelah kamu tempelkan output langkah 4 (dan error Console jika masih muncul di langkah 3), saya langsung buatkan static/js/chat.js Gelombang 2 lengkap (termasuk pratinjau lampiran gambar/dokumen di renderAttachmentsBar dan kartu status error) yang persis cocok dengan app.js dan features.js milikmu—setelah itu kita tinggal lanjut menyalakan 9router dan hermes-agent.

root@evknz:/home/evankece325/homelab/ai-stack# cd /home/evankece325/homelab/ai-stack/custom-chat

echo "=== FILES ==="

ls -la app/ static/js/ static/css/

echo "=== CHATUI CALLS (APP & FEATURES) ==="

grep -nC 2 "ChatUI" static/js/app.js static/js/features.js

echo "=== CHAT.JS EXPORTS ==="

wc -l static/js/chat.js

grep -nE "window\.ChatUI|function |actual_model|error" static/js/chat.js | head -n 60

tail -n 25 static/js/chat.js

=== FILES ===

app/:

total 108

drwxr-xr-x 2 evankece325 evankece325 4096 Dec 20 00:23 .

drwxr-xr-x 4 evankece325 evankece325 4096 Dec 19 23:27 ..

-rw-r--r-- 1 evankece325 evankece325 0 Dec 19 22:15 __init__.py

-rw-r--r-- 1 evankece325 evankece325 23394 Dec 19 22:15 auth.py

-rw-r--r-- 1 evankece325 evankece325 36389 Dec 20 00:23 chat.py

-rw-r--r-- 1 evankece325 evankece325 9214 Dec 19 22:15 db.py

-rw-r--r-- 1 root root 6891 Dec 20 00:23 exports.py

-rw-r--r-- 1 root root 7243 Dec 20 00:23 skills.py

<!-- AKHIR-ISI-MURNI -->
<!-- ==================== PENANDA-AKHIR-BAGIAN ===================
BAGIAN            : 119 dari 151
FILE-INI          : part_119_dari_151.md
KATA-GLOBAL       : #501,008 s.d. #505,600 dari 650,101 kata
SHA256-ISI        : 8d9b64cd295d
ID-KELUAR         : [BATAS-119]  --> cocokkan dengan ID-MASUK di awal part_120_dari_151.md
BERLANJUT-KE      : part_120_dari_151.md (dimulai di kata global #505,601)
ALASAN-POTONG     : batas maksimal (akhir baris sebelumnya)
BLOK-KODE-TERBUKA : YA (periksa tutup ``` di bagian berikut)
AKHIR-BAGIAN-INI  : "... root 6891 Dec 20 00:23 exports.py -rw-r--r-- 1 root root 7243 Dec 20 00:23 skills.py"
AWAL-BAGIAN-BARU  : "-rw-r--r-- 1 root root 11706 Dec 20 00:23 uploads.py static/css/: total 52 drwxr-xr-x 2 evankece325 ..."
=============================================================== -->
