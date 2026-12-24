<!-- ==================== PENANDA-AWAL-BAGIAN ====================
BAGIAN            : 111 dari 151
FILE-INI          : part_111_dari_151.md
KATA-GLOBAL       : #464,245 s.d. #468,839 dari 650,101 kata (4,595 kata)
SHA256-ISI        : e063d972ddc9
ID-MASUK          : [BATAS-110]  <-- cocokkan dengan ID-KELUAR di akhir part_110_dari_151.md
TERSAMBUNG-DARI   : part_110_dari_151.md (berakhir di kata global #464,244)
AKHIR-BAGIAN-LALU : "... NOT NULL DEFAULT '', upload_status TEXT NOT NULL DEFAULT 'complete', created_at TEXT NOT NULL );"
AWAL-BAGIAN-INI   : "CREATE TABLE IF NOT EXISTS skills ( id TEXT PRIMARY KEY, user_id TEXT REFERENCES users(id) ..."
=============================================================== -->
<!-- MULAI-ISI-MURNI -->
            CREATE TABLE IF NOT EXISTS skills (
                id TEXT PRIMARY KEY,
                user_id TEXT REFERENCES users(id) ON DELETE CASCADE,
                slug TEXT NOT NULL,
                name TEXT NOT NULL,
                description TEXT NOT NULL DEFAULT '',
                triggers TEXT NOT NULL DEFAULT '',
                content_md TEXT NOT NULL,
                is_global INTEGER NOT NULL DEFAULT 0,
                created_at TEXT NOT NULL,
                updated_at TEXT NOT NULL
            );
            CREATE UNIQUE INDEX IF NOT EXISTS idx_skills_user_slug
                ON skills(COALESCE(user_id, '__global__'), slug);

            CREATE TABLE IF NOT EXISTS api_keys (
                id TEXT PRIMARY KEY,
                user_id TEXT NOT NULL REFERENCES users(id) ON DELETE CASCADE,
                name TEXT NOT NULL,
                key_prefix TEXT NOT NULL,
                key_hash TEXT NOT NULL UNIQUE,
                rate_limit_rpm INTEGER NOT NULL DEFAULT 30,
                is_active INTEGER NOT NULL DEFAULT 1,
                last_used_at TEXT,
                created_at TEXT NOT NULL
            );
            """
        )

        now = utc_now()
        for pid, pname, pprompt in DEFAULT_PERSONAS:
            await conn.execute(
                """
                INSERT OR IGNORE INTO personas (id, user_id, name, system_prompt, is_global, created_at)
                VALUES (?, NULL, ?, ?, 1, ?)
                """,
                (pid, pname, pprompt, now),
            )
        await conn.commit()
EOF
app/auth.py (Register/Login Argon2id, Google OAuth 2.0 PKCE, Invite Code, Session Cookie + CSRF, Admin API)
Bash
cat <<'EOF' > /home/evankece325/homelab/ai-stack/custom-chat/app/auth.py
import asyncio
import base64
from collections import defaultdict
from datetime import datetime, timedelta, timezone
import hashlib
import hmac
import os
import re
import secrets
import time
from urllib.parse import urlencode
import uuid

from argon2 import PasswordHasher
from argon2.exceptions import InvalidHashError, VerifyMismatchError
from fastapi import APIRouter, Depends, HTTPException, Request, Response
from fastapi.responses import RedirectResponse
import httpx
from pydantic import BaseModel, Field

from app.db import get_db, utc_now

router = APIRouter()
ph = PasswordHasher()

SESSION_COOKIE = "evai_session"
OAUTH_STATE_COOKIE = "evai_oauth_state"
SESSION_DAYS = 14
PUBLIC_BASE_URL = os.getenv("PUBLIC_BASE_URL", "https://ai.evdev.my.id").rstrip("/")
COOKIE_SECURE = os.getenv("COOKIE_SECURE", "true").lower() == "true"
TRUST_CF_HEADERS = os.getenv("TRUST_CF_HEADERS", "true").lower() == "true"
INVITE_ONLY = os.getenv("INVITE_ONLY", "true").lower() == "true"
ALLOW_PENDING_REGISTRATION = os.getenv("ALLOW_PENDING_REGISTRATION", "true").lower() == "true"
GOOGLE_CLIENT_ID = os.getenv("GOOGLE_CLIENT_ID", "").strip()
GOOGLE_CLIENT_SECRET = os.getenv("GOOGLE_CLIENT_SECRET", "").strip()

USERNAME_RE = re.compile(r"^[a-zA-Z0-9_.-]{3,32}$")
EMAIL_RE = re.compile(r"^[^@\s]+@[^@\s]+\.[^@\s]+$")

_login_attempts: dict[str, list[float]] = defaultdict(list)


def _client_ip(request: Request) -> str:
    if TRUST_CF_HEADERS:
        cf_ip = request.headers.get("CF-Connecting-IP")
        if cf_ip:
            return cf_ip.strip()
    return request.client.host if request.client else "unknown"


def _check_rate_limit(ip: str, limit: int = 10, window_s: int = 300) -> None:
    now = time.monotonic()
    if len(_login_attempts) > 1000:
        stale = [k for k, v in _login_attempts.items() if not v or now - v[-1] > window_s]
        for k in stale:
            _login_attempts.pop(k, None)
    recent = [t for t in _login_attempts[ip] if now - t <= window_s]
    _login_attempts[ip] = recent
    if len(recent) >= limit:
        raise HTTPException(status_code=429, detail="Terlalu banyak percobaan login. Coba lagi nanti.")


def _record_failure(ip: str) -> None:
    _login_attempts[ip].append(time.monotonic())


def _hash_token(token: str) -> str:
    return hashlib.sha256(token.encode("utf-8")).hexdigest()


def _public_user(row: dict) -> dict:
    return {
        "id": row["id"],
        "username": row["username"],
        "email": row["email"],
        "display_name": row["display_name"],
        "role": row["role"],
        "is_active": bool(row["is_active"]),
        "has_google": bool(row.get("google_sub")),
        "created_at": row["created_at"],
    }


def _set_session_cookie(response: Response, token: str) -> None:
    response.set_cookie(
        key=SESSION_COOKIE,
        value=token,
        max_age=SESSION_DAYS * 86400,
        httponly=True,
        secure=COOKIE_SECURE,
        samesite="lax",
        path="/",
    )


async def _create_session(conn, user_id: str) -> tuple[str, str]:
    token = secrets.token_urlsafe(32)
    csrf = secrets.token_urlsafe(24)
    now = datetime.now(timezone.utc)
    expires = (now + timedelta(days=SESSION_DAYS)).isoformat()
    await conn.execute(
        """
        INSERT INTO sessions (token_hash, user_id, csrf_token, expires_at, created_at)
        VALUES (?, ?, ?, ?, ?)
        """,
        (_hash_token(token), user_id, csrf, expires, now.isoformat()),
    )
    return token, csrf


async def _ensure_preferences(conn, user_id: str) -> None:
    await conn.execute(
        """
        INSERT OR IGNORE INTO user_preferences (user_id, theme, font_style, glass_intensity, compare_enabled, default_model, updated_at)
        VALUES (?, 'natal', 'sans', 'medium', 0, '', ?)
        """,
        (user_id, utc_now()),
    )


async def _validate_and_consume_invite(conn, invite_code: str | None) -> bool:
    if not invite_code:
        return False
    code = invite_code.strip()
    cur = await conn.execute(
        "SELECT code, max_uses, used_count, expires_at, is_active FROM invite_codes WHERE code = ?",
        (code,),
    )
    inv = await cur.fetchone()
    if not inv or not inv["is_active"]:
        return False
    if inv["expires_at"]:
        try:
            exp = datetime.fromisoformat(inv["expires_at"])
            if exp < datetime.now(timezone.utc):
                return False
        except ValueError:
            return False
    upd = await conn.execute(
        """
        UPDATE invite_codes
        SET used_count = used_count + 1
        WHERE code = ? AND is_active = 1 AND used_count < max_uses
        """,
        (code,),
    )
    return upd.rowcount == 1


async def require_user(request: Request) -> dict:
    raw = request.cookies.get(SESSION_COOKIE)
    if not raw:
        raise HTTPException(status_code=401, detail="Belum login")
    token_hash = _hash_token(raw)
    async with get_db() as conn:
        cur = await conn.execute(
            """
            SELECT u.*, s.csrf_token, s.expires_at, s.token_hash
            FROM sessions s
            JOIN users u ON u.id = s.user_id
            WHERE s.token_hash = ?
            """,
            (token_hash,),
        )
        row = await cur.fetchone()
        if not row:
            raise HTTPException(status_code=401, detail="Sesi tidak valid")
        if datetime.fromisoformat(row["expires_at"]) < datetime.now(timezone.utc):
            await conn.execute("DELETE FROM sessions WHERE token_hash = ?", (token_hash,))
            await conn.commit()
            raise HTTPException(status_code=401, detail="Sesi telah kedaluwarsa")
        if not row["is_active"]:
            raise HTTPException(status_code=403, detail="Akun sedang dinonaktifkan atau menunggu persetujuan")
        return dict(row)


async def require_user_csrf(request: Request, user: dict = Depends(require_user)) -> dict:
    header_csrf = request.headers.get("X-CSRF-Token", "")
    if not header_csrf or not hmac.compare_digest(header_csrf, user["csrf_token"]):
        raise HTTPException(status_code=403, detail="CSRF token tidak valid")
    return user


async def require_admin(user: dict = Depends(require_user)) -> dict:
    if user["role"] != "admin":
        raise HTTPException(status_code=403, detail="Akses khusus admin")
    return user


async def require_admin_csrf(user: dict = Depends(require_user_csrf)) -> dict:
    if user["role"] != "admin":
        raise HTTPException(status_code=403, detail="Akses khusus admin")
    return user


class RegisterRequest(BaseModel):
    username: str = Field(min_length=3, max_length=32)
    email: str = Field(min_length=5, max_length=160)
    password: str = Field(min_length=8, max_length=128)
    display_name: str = Field(default="", max_length=64)
    invite_code: str = Field(default="", max_length=64)


class LoginRequest(BaseModel):
    identifier: str = Field(min_length=1, max_length=160)
    password: str = Field(min_length=1, max_length=128)


class InviteCreateRequest(BaseModel):
    max_uses: int = Field(default=1, ge=1, le=50)
    expires_days: int = Field(default=7, ge=1, le=365)


class AdminUserUpdateRequest(BaseModel):
    is_active: bool | None = None
    role: str | None = None


@router.get("/api/auth/config")
async def auth_config():
    async with get_db() as conn:
        cur = await conn.execute("SELECT COUNT(*) AS cnt FROM users")
        count = (await cur.fetchone())["cnt"]
    return {
        "needs_bootstrap": count == 0,
        "google_enabled": bool(GOOGLE_CLIENT_ID and GOOGLE_CLIENT_SECRET),
        "invite_only": INVITE_ONLY,
        "allow_pending": ALLOW_PENDING_REGISTRATION,
    }


@router.get("/api/auth/me")
async def auth_me(user: dict = Depends(require_user)):
    return {"user": _public_user(user), "csrf_token": user["csrf_token"]}


@router.post("/api/auth/register")
async def register(req: RegisterRequest, request: Request, response: Response):
    ip = _client_ip(request)
    _check_rate_limit(ip, limit=15, window_s=600)

    username = req.username.strip()
    email = req.email.strip().lower()
    display_name = req.display_name.strip() or username

    if not USERNAME_RE.match(username):
        raise HTTPException(status_code=400, detail="Username hanya boleh huruf, angka, _, ., - (3-32 karakter)")
    if not EMAIL_RE.match(email):
        raise HTTPException(status_code=400, detail="Format email tidak valid")

    pw_hash = await asyncio.to_thread(ph.hash, req.password)

    async with get_db(manual_tx=True) as conn:
        try:
            await conn.execute("BEGIN IMMEDIATE")
            cur = await conn.execute("SELECT COUNT(*) AS cnt FROM users")
            user_count = (await cur.fetchone())["cnt"]

            dup = await conn.execute(
                "SELECT id FROM users WHERE LOWER(username) = LOWER(?) OR LOWER(email) = LOWER(?)",
                (username, email),
            )
            if await dup.fetchone():
                await conn.execute("ROLLBACK")
                raise HTTPException(status_code=409, detail="Username atau email sudah terdaftar")

            if user_count == 0:
                role = "admin"
                is_active = 1
            else:
                role = "user"
                if req.invite_code.strip():
                    ok = await _validate_and_consume_invite(conn, req.invite_code)
                    if not ok:
                        await conn.execute("ROLLBACK")
                        raise HTTPException(status_code=403, detail="Kode undangan tidak valid atau sudah habis")
                    is_active = 1
                elif not INVITE_ONLY:
                    is_active = 1
                elif ALLOW_PENDING_REGISTRATION:
                    is_active = 0
                else:
                    await conn.execute("ROLLBACK")
                    raise HTTPException(status_code=403, detail="Registrasi membutuhkan kode undangan")

            uid = uuid.uuid4().hex
            now = utc_now()
            await conn.execute(
                """
                INSERT INTO users (id, username, email, password_hash, display_name, role, is_active, created_at)
                VALUES (?, ?, ?, ?, ?, ?, ?, ?)
                """,
                (uid, username, email, pw_hash, display_name, role, is_active, now),
            )
            await _ensure_preferences(conn, uid)

            token = ""
            csrf = ""
            if is_active:
                token, csrf = await _create_session(conn, uid)

            await conn.execute("COMMIT")
        except HTTPException:
            raise
        except Exception as exc:
            await conn.execute("ROLLBACK")
            raise HTTPException(status_code=500, detail="Gagal membuat akun") from exc

    if not is_active:
        response.status_code = 202
        return {"pending": True, "message": "Akun berhasil dibuat dan menunggu persetujuan admin."}

    _set_session_cookie(response, token)
    return {
        "pending": False,
        "user": {
            "id": uid,
            "username": username,
            "email": email,
            "display_name": display_name,
            "role": role,
            "is_active": True,
            "has_google": False,
            "created_at": now,
        },
        "csrf_token": csrf,
    }


@router.post("/api/auth/login")
async def login(req: LoginRequest, request: Request, response: Response):
    ip = _client_ip(request)
    _check_rate_limit(ip)
    ident = req.identifier.strip()

    async with get_db() as conn:
        cur = await conn.execute(
            "SELECT * FROM users WHERE LOWER(email) = LOWER(?) OR LOWER(username) = LOWER(?)",
            (ident, ident),
        )
        row = await cur.fetchone()
        if not row or not row["password_hash"]:
            _record_failure(ip)
            raise HTTPException(status_code=401, detail="Email/username atau password salah")

        def _verify():
            try:
                return ph.verify(row["password_hash"], req.password)
            except (VerifyMismatchError, InvalidHashError):
                return False

        valid = await asyncio.to_thread(_verify)
        if not valid:
            _record_failure(ip)
            raise HTTPException(status_code=401, detail="Email/username atau password salah")

        if not row["is_active"]:
            raise HTTPException(status_code=403, detail="Akun menunggu persetujuan admin atau sedang dinonaktifkan")

        if ph.check_needs_rehash(row["password_hash"]):
            new_hash = await asyncio.to_thread(ph.hash, req.password)
            await conn.execute("UPDATE users SET password_hash = ? WHERE id = ?", (new_hash, row["id"]))

        await _ensure_preferences(conn, row["id"])
        token, csrf = await _create_session(conn, row["id"])
        await conn.commit()

    _login_attempts.pop(ip, None)
    _set_session_cookie(response, token)
    return {"user": _public_user(dict(row)), "csrf_token": csrf}


@router.post("/api/auth/logout")
async def logout(request: Request, response: Response, user: dict = Depends(require_user_csrf)):
    async with get_db() as conn:
        await conn.execute("DELETE FROM sessions WHERE token_hash = ?", (user["token_hash"],))
        await conn.commit()
    response.delete_cookie(key=SESSION_COOKIE, path="/", httponly=True, secure=COOKIE_SECURE, samesite="lax")
    return {"ok": True}


@router.get("/auth/google/login")
async def google_login(invite: str = ""):
    if not (GOOGLE_CLIENT_ID and GOOGLE_CLIENT_SECRET):
        raise HTTPException(status_code=503, detail="Google OAuth belum dikonfigurasi")

    state = secrets.token_urlsafe(24)
    verifier = secrets.token_urlsafe(48)
    challenge = base64.urlsafe_b64encode(hashlib.sha256(verifier.encode()).digest()).decode().rstrip("=")

    async with get_db() as conn:
        cutoff = (datetime.now(timezone.utc) - timedelta(minutes=15)).isoformat()
        await conn.execute("DELETE FROM oauth_states WHERE created_at < ?", (cutoff,))
        await conn.execute(
            "INSERT INTO oauth_states (state, verifier, invite_code, created_at) VALUES (?, ?, ?, ?)",
            (state, verifier, invite.strip() or None, utc_now()),
        )
        await conn.commit()

    params = urlencode(
        {
            "client_id": GOOGLE_CLIENT_ID,
            "redirect_uri": f"{PUBLIC_BASE_URL}/auth/google/callback",
            "response_type": "code",
            "scope": "openid email profile",
            "state": state,
            "code_challenge": challenge,
            "code_challenge_method": "S256",
            "prompt": "select_account",
        }
    )
    resp = RedirectResponse(url=f"https://accounts.google.com/o/oauth2/v2/auth?{params}", status_code=302)
    resp.set_cookie(
        key=OAUTH_STATE_COOKIE,
        value=state,
        max_age=600,
        httponly=True,
        secure=COOKIE_SECURE,
        samesite="lax",
        path="/",
    )
    return resp


@router.get("/auth/google/callback")
async def google_callback(request: Request, code: str = "", state: str = "", error: str = ""):
    def _fail(reason: str) -> RedirectResponse:
        r = RedirectResponse(url=f"/?auth_error={reason}", status_code=302)
        r.delete_cookie(key=OAUTH_STATE_COOKIE, path="/", httponly=True, secure=COOKIE_SECURE, samesite="lax")
        return r

    if error or not code or not state:
        return _fail("google_cancelled")
    cookie_state = request.cookies.get(OAUTH_STATE_COOKIE, "")
    if not cookie_state or not hmac.compare_digest(cookie_state, state):
        return _fail("invalid_state")

    async with get_db() as conn:
        cur = await conn.execute("SELECT * FROM oauth_states WHERE state = ?", (state,))
        st = await cur.fetchone()
        if st:
            await conn.execute("DELETE FROM oauth_states WHERE state = ?", (state,))
            await conn.commit()
    if not st:
        return _fail("expired_state")
    if datetime.fromisoformat(st["created_at"]) < datetime.now(timezone.utc) - timedelta(minutes=10):
        return _fail("expired_state")

    async with httpx.AsyncClient(timeout=15.0) as client:
        tok_resp = await client.post(
            "https://oauth2.googleapis.com/token",
            data={
                "code": code,
                "client_id": GOOGLE_CLIENT_ID,
                "client_secret": GOOGLE_CLIENT_SECRET,
                "redirect_uri": f"{PUBLIC_BASE_URL}/auth/google/callback",
                "grant_type": "authorization_code",
                "code_verifier": st["verifier"],
            },
        )
        if tok_resp.status_code != 200:
            return _fail("token_exchange_failed")
        access_token = tok_resp.json().get("access_token", "")
        ui_resp = await client.get(
            "https://openidconnect.googleapis.com/v1/userinfo",
            headers={"Authorization": f"Bearer {access_token}"},
        )
        if ui_resp.status_code != 200:
            return _fail("userinfo_failed")
        profile = ui_resp.json()

    if not profile.get("email_verified") or not profile.get("sub") or not profile.get("email"):
        return _fail("email_unverified")

    google_sub = profile["sub"]
    email = profile["email"].lower()
    display_name = (profile.get("name") or email.split("@")[0])[:64]

    async with get_db(manual_tx=True) as conn:
        try:
            await conn.execute("BEGIN IMMEDIATE")
            cur = await conn.execute("SELECT * FROM users WHERE google_sub = ?", (google_sub,))
            row = await cur.fetchone()
            if not row:
                cur = await conn.execute("SELECT * FROM users WHERE LOWER(email) = LOWER(?)", (email,))
                row = await cur.fetchone()
                if row:
                    await conn.execute("UPDATE users SET google_sub = ? WHERE id = ?", (google_sub, row["id"]))

            if row:
                uid = row["id"]
                is_active = bool(row["is_active"])
            else:
                cnt_cur = await conn.execute("SELECT COUNT(*) AS cnt FROM users")
                user_count = (await cnt_cur.fetchone())["cnt"]
                if user_count == 0:
                    role = "admin"
                    is_active = True
                elif st["invite_code"]:
                    ok = await _validate_and_consume_invite(conn, st["invite_code"])
                    if not ok:
                        await conn.execute("ROLLBACK")
                        return _fail("invalid_invite")
                    role = "user"
                    is_active = True
                elif not INVITE_ONLY:
                    role = "user"
                    is_active = True
                elif ALLOW_PENDING_REGISTRATION:
                    role = "user"
                    is_active = False
                else:
                    await conn.execute("ROLLBACK")
                    return _fail("invite_required")

                base_un = re.sub(r"[^a-zA-Z0-9_.-]", "", email.split("@")[0])[:24] or "user"
                if len(base_un) < 3:
                    base_un = f"{base_un}_usr"
                username = base_un
                for _ in range(10):
                    chk = await conn.execute("SELECT id FROM users WHERE LOWER(username) = LOWER(?)", (username,))
                    if not await chk.fetchone():
                        break
                    username = f"{base_un[:24]}_{secrets.token_hex(2)}"

                uid = uuid.uuid4().hex
                await conn.execute(
                    """
                    INSERT INTO users (id, username, email, password_hash, google_sub, display_name, role, is_active, created_at)
                    VALUES (?, ?, ?, NULL, ?, ?, ?, ?, ?)
                    """,
                    (uid, username, email, google_sub, display_name, role, 1 if is_active else 0, utc_now()),
                )
                await _ensure_preferences(conn, uid)

            token = ""
            if is_active:
                token, _ = await _create_session(conn, uid)
            await conn.execute("COMMIT")
        except Exception:
            await conn.execute("ROLLBACK")
            return _fail("server_error")

    if not is_active:
        return _fail("pending_approval")

    resp = RedirectResponse(url="/", status_code=302)
    resp.delete_cookie(key=OAUTH_STATE_COOKIE, path="/", httponly=True, secure=COOKIE_SECURE, samesite="lax")
    _set_session_cookie(resp, token)
    return resp


@router.get("/api/admin/users")
async def admin_list_users(_admin: dict = Depends(require_admin)):
    async with get_db() as conn:
        cur = await conn.execute("SELECT * FROM users ORDER BY created_at DESC")
        rows = await cur.fetchall()
    return {"users": [_public_user(dict(r)) for r in rows]}


@router.patch("/api/admin/users/{user_id}")
async def admin_update_user(user_id: str, req: AdminUserUpdateRequest, admin: dict = Depends(require_admin_csrf)):
    if user_id == admin["id"]:
        if req.is_active is False or (req.role is not None and req.role != "admin"):
            raise HTTPException(status_code=400, detail="Tidak bisa menonaktifkan atau menurunkan role akun sendiri")
    async with get_db() as conn:
        cur = await conn.execute("SELECT * FROM users WHERE id = ?", (user_id,))
        row = await cur.fetchone()
        if not row:
            raise HTTPException(status_code=404, detail="User tidak ditemukan")
        new_active = row["is_active"] if req.is_active is None else (1 if req.is_active else 0)
        new_role = row["role"] if req.role is None else req.role
        if new_role not in ("admin", "user"):
            raise HTTPException(status_code=400, detail="Role tidak valid")
        await conn.execute(
            "UPDATE users SET is_active = ?, role = ? WHERE id = ?",
            (new_active, new_role, user_id),
        )
        if not new_active:
            await conn.execute("DELETE FROM sessions WHERE user_id = ?", (user_id,))
        await conn.commit()
    return {"ok": True}


@router.get("/api/admin/invites")
async def admin_list_invites(_admin: dict = Depends(require_admin)):
    async with get_db() as conn:
        cur = await conn.execute("SELECT * FROM invite_codes ORDER BY created_at DESC")
        rows = await cur.fetchall()
    return {"invites": [dict(r) for r in rows]}


@router.post("/api/admin/invites")
async def admin_create_invite(req: InviteCreateRequest, admin: dict = Depends(require_admin_csrf)):
    code = f"EV-{secrets.token_urlsafe(6).upper()}"
    now = datetime.now(timezone.utc)
    expires = (now + timedelta(days=req.expires_days)).isoformat()
    async with get_db() as conn:
        await conn.execute(
            """
            INSERT INTO invite_codes (code, created_by, max_uses, used_count, expires_at, is_active, created_at)
            VALUES (?, ?, ?, 0, ?, 1, ?)
            """,
            (code, admin["id"], req.max_uses, expires, now.isoformat()),
        )
        await conn.commit()
    return {"code": code, "max_uses": req.max_uses, "expires_at": expires}


@router.delete("/api/admin/invites/{code}")
async def admin_revoke_invite(code: str, _admin: dict = Depends(require_admin_csrf)):
    async with get_db() as conn:
        await conn.execute("UPDATE invite_codes SET is_active = 0 WHERE code = ?", (code,))
        await conn.commit()
    return {"ok": True}
EOF
app/chat.py (Preferensi, Folder, Persona, Obrolan/Search FTS5, & SSE Streaming Ber-Heartbeat 15 Detik)
Bash
cat <<'EOF' > /home/evankece325/homelab/ai-stack/custom-chat/app/chat.py
import asyncio
import json
import os
import uuid

from fastapi import APIRouter, Depends, HTTPException, Query
from fastapi.responses import StreamingResponse
import httpx
from pydantic import BaseModel, Field

from app.auth import require_user, require_user_csrf
from app.db import ALLOWED_THEMES, get_db, utc_now

router = APIRouter()

ROUTER_URL = os.getenv("ROUTER_URL", "http://9router:20128/v1").rstrip("/")
ROUTER_KEY = os.getenv("ROUTER_KEY", "")
HERMES_URL = os.getenv("HERMES_URL", "http://hermes:8642/v1").rstrip("/")
HERMES_KEY = os.getenv("HERMES_KEY", "")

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
    chain = []
    visited = set()
    curr = leaf_id
    while curr and curr in by_id and curr not in visited:
        visited.add(curr)
        node = by_id[curr]
        chain.append({"role": node["role"], "content": node["content"]})
        curr = node["parent_id"]
    chain.reverse()
    return chain[-max_messages:]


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


@router.get("/api/preferences")
async def get_preferences(user: dict = Depends(require_user)):
    async with get_db() as conn:
        cur = await conn.execute("SELECT * FROM user_preferences WHERE user_id = ?", (user["id"],))
        row = await cur.fetchone()
    if not row:
        return {
            "theme": "natal",
            "font_style": "sans",
            "glass_intensity": "medium",
            "compare_enabled": False,
            "default_model": "",
        }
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
    return {
        "theme": theme,
        "font_style": font_style,
        "glass_intensity": glass,
        "compare_enabled": bool(compare),
        "default_model": default_model,
    }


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

    return {
        "router_online": router_online,
        "router_models": router_models,
        "hermes_available": user["role"] == "admin",
        "error": error,
    }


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

    router_ok = await _probe(ROUTER_URL, ROUTER_KEY)
    out = {"router_online": router_ok}
    if user["role"] == "admin":
        out["hermes_online"] = await _probe(HERMES_URL, HERMES_KEY)
    return out


@router.get("/api/folders")
async def list_folders(user: dict = Depends(require_user)):
    async with get_db() as conn:
        cur = await conn.execute(
            "SELECT * FROM folders WHERE user_id = ? ORDER BY sort_order ASC, created_at ASC",
            (user["id"],),
        )
        return {"folders": [dict(r) for r in await cur.fetchall()]}


@router.post("/api/folders")
async def create_folder(req: FolderCreate, user: dict = Depends(require_user_csrf)):
    fid = uuid.uuid4().hex
    now = utc_now()
    async with get_db() as conn:
        await conn.execute(
            "INSERT INTO folders (id, user_id, name, sort_order, created_at) VALUES (?, ?, ?, 0, ?)",
            (fid, user["id"], req.name.strip(), now),
        )
        await conn.commit()
    return {"id": fid, "name": req.name.strip(), "created_at": now}


@router.patch("/api/folders/{folder_id}")
async def rename_folder(folder_id: str, req: FolderCreate, user: dict = Depends(require_user_csrf)):
    async with get_db() as conn:
        upd = await conn.execute(
            "UPDATE folders SET name = ? WHERE id = ? AND user_id = ?",
            (req.name.strip(), folder_id, user["id"]),
        )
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
        cur = await conn.execute(
            "SELECT * FROM personas WHERE is_global = 1 OR user_id = ? ORDER BY is_global DESC, created_at ASC",
            (user["id"],),
        )
        return {"personas": [dict(r) for r in await cur.fetchall()]}


@router.post("/api/personas")
async def create_persona(req: PersonaCreate, user: dict = Depends(require_user_csrf)):
    pid = uuid.uuid4().hex
    now = utc_now()
    async with get_db() as conn:
        await conn.execute(
            """
            INSERT INTO personas (id, user_id, name, system_prompt, is_global, created_at)
            VALUES (?, ?, ?, ?, 0, ?)
            """,
            (pid, user["id"], req.name.strip(), req.system_prompt.strip(), now),
        )
        await conn.commit()
    return {"id": pid, "name": req.name.strip(), "system_prompt": req.system_prompt.strip(), "is_global": 0}


@router.delete("/api/personas/{persona_id}")
async def delete_persona(persona_id: str, user: dict = Depends(require_user_csrf)):
    async with get_db() as conn:
        upd = await conn.execute(
            "DELETE FROM personas WHERE id = ? AND user_id = ? AND is_global = 0",
            (persona_id, user["id"]),
        )
        if upd.rowcount == 0:
            raise HTTPException(status_code=404, detail="Persona tidak ditemukan atau bawaan sistem")
        await conn.commit()
    return {"ok": True}


@router.get("/api/conversations")
async def list_conversations(
    folder_id: str | None = None,
    q: str = Query(default="", max_length=120),
    user: dict = Depends(require_user),
):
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
            cur_t = await conn.execute(
                "SELECT id FROM conversations WHERE user_id = ? AND title LIKE ? LIMIT 50",
                (user["id"], f"%{q_clean}%"),
            )
            matched_ids |= {r["id"] for r in await cur_t.fetchall()}
            if not matched_ids:
                return {"conversations": []}
            placeholders = ",".join("?" for _ in matched_ids)
            cur = await conn.execute(
                f"""
                SELECT * FROM conversations
                WHERE user_id = ? AND id IN ({placeholders})
                ORDER BY is_pinned DESC, updated_at DESC
                """,
                (user["id"], *matched_ids),
            )
        elif folder_id:
            cur = await conn.execute(
                """
                SELECT * FROM conversations
                WHERE user_id = ? AND folder_id = ?
                ORDER BY is_pinned DESC, updated_at DESC
                """,
                (user["id"], folder_id),
            )
        else:
            cur = await conn.execute(
                "SELECT * FROM conversations WHERE user_id = ? ORDER BY is_pinned DESC, updated_at DESC LIMIT 200",
                (user["id"],),
            )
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
        cur = await conn.execute(
            "SELECT * FROM messages WHERE conversation_id = ? ORDER BY created_at ASC",
            (conv_id,),
        )
        msgs = [dict(r) for r in await cur.fetchall()]
    return {"conversation": conv, "messages": msgs}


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

        if mode not in ("router", "hermes"):
            raise HTTPException(status_code=400, detail="Mode tidak valid")
        if mode == "hermes" and user["role"] != "admin":
            raise HTTPException(status_code=403, detail="Agent Mode khusus admin")

        await conn.execute(
            """
            UPDATE conversations
            SET title = ?, folder_id = ?, persona_id = ?, is_pinned = ?, model = ?, mode = ?, active_leaf_id = ?, updated_at = ?
            WHERE id = ? AND user_id = ?
            """,
            (title, folder_id, persona_id, is_pinned, model, mode, leaf, utc_now(), conv_id, user["id"]),
        )
        await conn.commit()
    return {"ok": True}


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

    if not req.regenerate and not req.content.strip():
        raise HTTPException(status_code=400, detail="Pesan tidak boleh kosong")

    now = utc_now()
    user_msg_id = req.parent_id or ""
    assistant_msg_id = uuid.uuid4().hex
    upstream_messages: list[dict] = []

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

        if conv.get("summary_context"):
            upstream_messages.append(
                {"role": "system", "content": f"Ringkasan konteks sebelumnya:\n{conv['summary_context']}"}
            )

        if req.regenerate or req.skip_user_save:
            if not req.parent_id:
                raise HTTPException(status_code=400, detail="parent_id wajib untuk regenerate/compare")
            chk = await conn.execute(
                "SELECT id FROM messages WHERE id = ? AND conversation_id = ?",
                (req.parent_id, conv_id),
            )
            if not await chk.fetchone():
                raise HTTPException(status_code=404, detail="Pesan acuan tidak ditemukan")
            user_msg_id = req.parent_id
        else:
            user_msg_id = uuid.uuid4().hex
            user_text = req.content.strip()
            await conn.execute(
                """
                INSERT INTO messages (id, conversation_id, parent_id, role, content, tokens_est, created_at)
                VALUES (?, ?, ?, 'user', ?, ?, ?)
                """,
                (user_msg_id, conv_id, req.parent_id, user_text, _estimate_tokens(user_text), now),
            )
            await conn.execute(
                "INSERT INTO messages_fts (message_id, conversation_id, user_id, content) VALUES (?, ?, ?, ?)",
                (user_msg_id, conv_id, user["id"], user_text),
            )

        history = await _build_history(conn, conv_id, user_msg_id)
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
<!-- AKHIR-ISI-MURNI -->
<!-- ==================== PENANDA-AKHIR-BAGIAN ===================
BAGIAN            : 111 dari 151
FILE-INI          : part_111_dari_151.md
KATA-GLOBAL       : #464,245 s.d. #468,839 dari 650,101 kata
SHA256-ISI        : e063d972ddc9
ID-KELUAR         : [BATAS-111]  --> cocokkan dengan ID-MASUK di awal part_112_dari_151.md
BERLANJUT-KE      : part_112_dari_151.md (dimulai di kata global #468,840)
ALASAN-POTONG     : batas maksimal (akhir baris sebelumnya)
BLOK-KODE-TERBUKA : YA (periksa tutup ``` di bagian berikut)
AKHIR-BAGIAN-INI  : "... state["error"] = True await queue.put(_sse_event("error", {"message": f"Upstream {resp.status_code}: {raw_err}"})) return async for line in resp.aiter_lines():"
AWAL-BAGIAN-BARU  : "if not line or not line.startswith("data:"): continue raw_data = line[5:].strip() if raw_data == "[DONE]": break ..."
=============================================================== -->
