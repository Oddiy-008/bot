import asyncio
import hashlib
import importlib
import logging
import os
import random
import re
import sqlite3
import subprocess
import sys
import tempfile
import time
import unicodedata
from datetime import datetime, timezone
from io import BytesIO
from pathlib import Path

REQUIRED_PACKAGES: list[tuple[str, str]] = [
    ("telethon", "telethon"),
    ("pypdfium2", "pypdfium2"),
    ("PIL", "Pillow"),
    ("google.genai", "google-genai"),
    ("reportlab", "reportlab"),
]


def ensure_requirements_file() -> None:
    req_path = Path(__file__).resolve().parent / "requirements.txt"
    pip_names = [pip_name for _, pip_name in REQUIRED_PACKAGES]
    if not req_path.exists():
        try:
            req_path.write_text("\n".join(pip_names) + "\n", encoding="utf-8")
        except OSError:
            pass


def ensure_package(import_name: str, pip_name: str | None = None) -> None:
    try:
        importlib.import_module(import_name)
    except ImportError:
        pkg = pip_name or import_name
        print(f"MISSING PACKAGE: {pkg} — installing via pip...")
        cmds = [
            [sys.executable, "-m", "pip", "install", "--no-cache-dir", "--break-system-packages", "-q", pkg],
            [sys.executable, "-m", "pip", "install", "--no-cache-dir", "-q", pkg],
        ]
        for cmd in cmds:
            try:
                subprocess.check_call(cmd)
                break
            except Exception:
                continue


def bootstrap_dependencies() -> None:
    ensure_requirements_file()
    for import_name, pip_name in REQUIRED_PACKAGES:
        ensure_package(import_name, pip_name)


bootstrap_dependencies()

import pypdfium2 as pdfium
from google import genai
from google.genai import types
from PIL import Image
from telethon import Button, TelegramClient, events
from telethon.errors import MessageNotModifiedError
from telethon.tl.types import DocumentAttributeFilename

logging.basicConfig(
    level=logging.INFO,
    format="%(asctime)s [%(levelname)s] %(message)s",
)
logger = logging.getLogger("manga_tarjima_uz")

# ==========================================
# ASOSIY SOZLAMALAR
# ==========================================
API_ID = int(os.environ.get("API_ID", "38442404"))
API_HASH = os.environ.get("API_HASH", "0d2b70d879b0d598104cd809a1d78621").strip()
BOT_TOKEN = os.environ.get("BOT_TOKEN", "8785300367:AAHFNXzsFzQmmrgAC2LyNqjYf0DlUMIjcL0").strip()

ADMIN_ID = int(os.environ.get("ADMIN_ID", "8824238939"))
ADMIN_USERNAME = os.environ.get("ADMIN_USERNAME", "Oddiy_008").lstrip("@").strip()

DEFAULT_GEMINI_KEYS = [
    "AQ.Ab8RN6L5CFDcYr7ta3ZRe1rsJay2DzgeJYhYXtVm7TFk0bSM4Q",
]

BLOCKED_MODELS = {"gemini-2.5-flash", "models/gemini-2.5-flash"}


def _normalize_model_name(name: str) -> str:
    m = (name or "").strip()
    if m.startswith("models/"):
        m = m.split("/", 1)[1]
    return m


def _build_model_candidates() -> list[str]:
    raw_env = os.environ.get("GEMINI_MODEL", "").strip()
    parts = [p.strip() for p in raw_env.split(",") if p.strip()]
    result: list[str] = []
    for p in parts:
        norm = _normalize_model_name(p)
        if not norm or norm in BLOCKED_MODELS or f"models/{norm}" in BLOCKED_MODELS:
            continue
        if norm not in result:
            result.append(norm)
    return result or ["gemini-3.5-flash"]


GEMINI_MODEL_CANDIDATES: list[str] = _build_model_candidates()
_active_model_idx = 0
GEMINI_MODEL = GEMINI_MODEL_CANDIDATES[0]


def current_gemini_model() -> str:
    return GEMINI_MODEL_CANDIDATES[_active_model_idx]


def switch_gemini_model() -> bool:
    global _active_model_idx, GEMINI_MODEL, _DEAD_API_UNTIL
    if _active_model_idx + 1 < len(GEMINI_MODEL_CANDIDATES):
        _active_model_idx += 1
        GEMINI_MODEL = GEMINI_MODEL_CANDIDATES[_active_model_idx]
        _DEAD_API_UNTIL = 0.0
        logger.warning("GEMINI MODEL SWITCHED -> %s", GEMINI_MODEL)
        return True
    return False


OWNER_CARD = os.environ.get("OWNER_CARD", "4067 0700 0031 5163").strip()
OWNER_NAME = os.environ.get("OWNER_NAME", "Oʻ.M").strip()
OWNER_USERNAME = os.environ.get("OWNER_USERNAME", ADMIN_USERNAME).lstrip("@").strip()

FREE_LIMIT_MB = 30
VIP_LIMIT_MB = 150
VIP_TRIAL_DAYS = 30
VIP_DAILY_CHAPTERS = 50
FREE_DAILY_CHAPTERS = 20
MAX_BATCH_CHAPTERS = 50
MAX_JOB_SECONDS = int(os.environ.get("MAX_JOB_SECONDS", "300"))
THREE_DAYS_SECONDS = 3 * 86400
DB_PATH = os.environ.get("BOT_DB_PATH", "manga_bot.db")
SESSION_NAME = os.environ.get("SESSION_NAME", "manga_tarjima_uz_bot").strip()

LANGUAGES = {
    "en": ("Ingliz", "ingliz"),
    "ru": ("Rus", "rus"),
    "ja": ("Yapon", "yapon"),
    "ko": ("Koreys", "koreys"),
}

AD_PATTERNS = re.compile(
    r"(asurascans|asura\.gg|discord|manhwa\s*garden|nightowls|join\s+our\s+discord|patreon|ko-fi|scanlation)",
    re.IGNORECASE,
)

# ==========================================
# GEMINI API KEY, KESH VA CIRCUIT BREAKER
# ==========================================
GEMINI_KEYS: list[str] = []
_gemini_clients: list[genai.Client] = []
_gemini_key_idx = 0
_key_alert_sent: set[int] = set()
_all_keys_alert_ts = 0.0
_key_lock = asyncio.Lock()
gemini_init_error = ""
gemini_client: genai.Client | None = None

_OCR_CACHE: dict[str, str] = {}
_OCR_CACHE_MAX = 4000
_DEAD_API_UNTIL = 0.0


def _img_cache_key(img_bytes: bytes, lang_code: str) -> str:
    h = hashlib.sha256(img_bytes).hexdigest()[:24]
    return f"{lang_code}:{current_gemini_model()}:{h}"


def _cache_put(key: str, value: str) -> None:
    if len(_OCR_CACHE) >= _OCR_CACHE_MAX:
        for k in list(_OCR_CACHE.keys())[: _OCR_CACHE_MAX // 4]:
            _OCR_CACHE.pop(k, None)
    _OCR_CACHE[key] = value


def _is_fatal_model_or_auth_error(err_text: str) -> bool:
    s = (err_text or "").lower()
    return any(tok in s for tok in ("api_key_invalid", "api key not valid", "permission_denied"))


def _is_model_not_found_error(err_text: str) -> bool:
    s = (err_text or "").lower()
    return any(tok in s for tok in ("404", "not_found", "no longer available"))


def _is_retryable_api_error(err_text: str) -> bool:
    s = (err_text or "").lower()
    return any(
        tok in s
        for tok in (
            "429",
            "500",
            "502",
            "503",
            "504",
            "resource_exhausted",
            "deadline",
            "timeout",
            "unavailable",
            "connection",
        )
    )


def rebuild_gemini_clients(keys: list[str]) -> None:
    global GEMINI_KEYS, _gemini_clients, _gemini_key_idx, _key_alert_sent, gemini_init_error, gemini_client, _DEAD_API_UNTIL, _active_model_idx, GEMINI_MODEL
    GEMINI_KEYS = [k.strip() for k in keys if k.strip()]
    _gemini_clients = []
    _gemini_key_idx = 0
    _active_model_idx = 0
    GEMINI_MODEL = GEMINI_MODEL_CANDIDATES[0]
    _key_alert_sent = set()
    _DEAD_API_UNTIL = 0.0
    gemini_init_error = ""

    for k in GEMINI_KEYS:
        try:
            _gemini_clients.append(genai.Client(api_key=k))
        except Exception as exc:
            gemini_init_error = str(exc)
            logger.warning("GEMINI INIT WARNING: %s", exc)

    gemini_client = _gemini_clients[0] if _gemini_clients else None
    if not _gemini_clients and not gemini_init_error:
        gemini_init_error = "Gemini API kalit topilmadi"


_env_keys_raw = os.environ.get("GEMINI_API_KEYS") or os.environ.get("GEMINI_API_KEY", "")
_initial_keys = [k.strip() for k in _env_keys_raw.split(",") if k.strip()] or DEFAULT_GEMINI_KEYS
rebuild_gemini_clients(_initial_keys)


def _build_telegram_client() -> TelegramClient:
    sess_file = Path(f"{SESSION_NAME}.session")
    if os.environ.get("RESET_SESSION_ON_START", "").strip() == "1" and sess_file.exists():
        try:
            sess_file.unlink()
        except OSError:
            pass
    return TelegramClient(
        SESSION_NAME,
        API_ID,
        API_HASH,
        connection_retries=5,
        retry_delay=1,
        auto_reconnect=True,
    )


client = _build_telegram_client()

_recent_events: dict[tuple[int, int], float] = {}
_recent_docs: dict[tuple[int, int], float] = {}
_user_lang_choice: dict[int, str] = {}
_user_queues: dict[int, asyncio.Queue] = {}
_user_workers: dict[int, asyncio.Task] = {}


async def safe_edit_message(msg, text: str, buttons=None) -> None:
    try:
        if buttons is None:
            await msg.edit(text)
        else:
            await msg.edit(text, buttons=buttons)
    except MessageNotModifiedError:
        pass
    except Exception:
        pass


def _is_quota_or_key_error(err_text: str) -> bool:
    s = (err_text or "").lower()
    return any(
        tok in s
        for tok in (
            "429",
            "resource_exhausted",
            "quota",
            "rate limit",
            "api_key_invalid",
            "permission_denied",
            "403",
            "expired",
        )
    )


async def notify_admin_key_switch(new_index: int, reason: str) -> None:
    if not ADMIN_ID or new_index in _key_alert_sent:
        return
    _key_alert_sent.add(new_index)
    try:
        await client.send_message(
            ADMIN_ID,
            f"⚠️ **{new_index + 1}-Gemini API key ishga tushdi!**\nSabab: `{reason[:140]}`",
        )
    except Exception:
        pass


async def notify_admin_all_keys_exhausted(reason: str) -> None:
    global _all_keys_alert_ts
    now = time.monotonic()
    if not ADMIN_ID or (now - _all_keys_alert_ts) < 600:
        return
    _all_keys_alert_ts = now
    try:
        await client.send_message(
            ADMIN_ID,
            f"🛑 **Barcha Gemini API kalitlar limitga tushdi!**\nXato: `{reason[:160]}`",
        )
    except Exception:
        pass


async def switch_to_next_gemini_key(reason: str) -> bool:
    global _gemini_key_idx, gemini_client
    async with _key_lock:
        if len(_gemini_clients) <= 1 or _gemini_key_idx + 1 >= len(_gemini_clients):
            await notify_admin_all_keys_exhausted(reason)
            return False
        _gemini_key_idx += 1
        gemini_client = _gemini_clients[_gemini_key_idx]
        await notify_admin_key_switch(_gemini_key_idx, reason)
        return True


def get_db() -> sqlite3.Connection:
    conn = sqlite3.connect(DB_PATH, timeout=30.0)
    conn.row_factory = sqlite3.Row
    conn.execute("PRAGMA journal_mode=WAL;")
    conn.execute("PRAGMA synchronous=NORMAL;")
    return conn


def init_db() -> None:
    with get_db() as conn:
        conn.execute(
            """
            CREATE TABLE IF NOT EXISTS users (
                user_id INTEGER PRIMARY KEY,
                username TEXT DEFAULT '',
                first_seen_ts INTEGER NOT NULL,
                vip_until_ts INTEGER NOT NULL,
                reminded_3d INTEGER NOT NULL DEFAULT 0,
                daily_date TEXT NOT NULL,
                daily_count INTEGER NOT NULL DEFAULT 0,
                last_vip_job_ts INTEGER NOT NULL DEFAULT 0,
                lang_code TEXT NOT NULL DEFAULT 'en'
            )
            """
        )
        cols = {r[1] for r in conn.execute("PRAGMA table_info(users)").fetchall()}
        if "reminded_3d" not in cols:
            conn.execute("ALTER TABLE users ADD COLUMN reminded_3d INTEGER NOT NULL DEFAULT 0")
        conn.commit()


def _today_str() -> str:
    return datetime.now(timezone.utc).strftime("%Y-%m-%d")


def is_owner(user_id: int, username: str | None) -> bool:
    uname = (username or "").lstrip("@").lower()
    if ADMIN_ID and user_id == ADMIN_ID:
        return True
    if ADMIN_USERNAME and uname and uname == ADMIN_USERNAME.lower():
        return True
    return False


def _is_duplicate_msg(chat_id: int, msg_id: int, ttl: float = 120.0) -> bool:
    now = time.monotonic()
    for k in [k for k, ts in _recent_events.items() if now - ts > ttl]:
        _recent_events.pop(k, None)
    key = (chat_id, msg_id)
    if key in _recent_events:
        return True
    _recent_events[key] = now
    return False


def _is_duplicate_doc(user_id: int, doc_id: int, ttl: float = 300.0) -> bool:
    now = time.monotonic()
    for k in [k for k, ts in _recent_docs.items() if now - ts > ttl]:
        _recent_docs.pop(k, None)
    key = (user_id, doc_id)
    if key in _recent_docs:
        return True
    _recent_docs[key] = now
    return False


def get_or_create_user(user_id: int, username: str | None) -> dict:
    now_ts = int(datetime.now(timezone.utc).timestamp())
    today = _today_str()
    uname = (username or "").lstrip("@")

    with get_db() as conn:
        row = conn.execute("SELECT * FROM users WHERE user_id = ?", (user_id,)).fetchone()
        if row is None:
            vip_until = now_ts + VIP_TRIAL_DAYS * 86400
            conn.execute(
                """
                INSERT INTO users (
                    user_id, username, first_seen_ts, vip_until_ts, reminded_3d,
                    daily_date, daily_count, last_vip_job_ts, lang_code
                )
                VALUES (?, ?, ?, ?, 0, ?, 0, 0, 'en')
                """,
                (user_id, uname, now_ts, vip_until, today),
            )
            conn.commit()
            row = conn.execute("SELECT * FROM users WHERE user_id = ?", (user_id,)).fetchone()
        else:
            daily_count = row["daily_count"] if row["daily_date"] == today else 0
            if row["daily_date"] != today or (uname and uname != row["username"]):
                conn.execute(
                    "UPDATE users SET username = ?, daily_date = ?, daily_count = ? WHERE user_id = ?",
                    (uname or row["username"], today, daily_count, user_id),
                )
                conn.commit()
                row = conn.execute("SELECT * FROM users WHERE user_id = ?", (user_id,)).fetchone()
        return dict(row)


def get_user_policy(user_id: int, username: str | None) -> dict:
    user = get_or_create_user(user_id, username)
    now_ts = int(datetime.now(timezone.utc).timestamp())
    owner = is_owner(user_id, username)
    is_vip = owner or (now_ts < user["vip_until_ts"])

    if is_vip:
        return {
            "user": user,
            "owner": owner,
            "is_vip": True,
            "tier_label": "👑 Ega / VIP" if owner else "💎 VIP (Pro)",
            "limit_mb": VIP_LIMIT_MB,
            "daily_limit": VIP_DAILY_CHAPTERS,
            "allowed_langs": ["en", "ru", "ja", "ko"],
            "concurrency": 6,
            "vip_until_ts": user["vip_until_ts"],
        }

    return {
        "user": user,
        "owner": False,
        "is_vip": False,
        "tier_label": "🌱 Oddiy (Limit)",
        "limit_mb": FREE_LIMIT_MB,
        "daily_limit": FREE_DAILY_CHAPTERS,
        "allowed_langs": ["en"],
        "concurrency": 3,
        "vip_until_ts": user["vip_until_ts"],
    }


def try_consume_daily_quota(user_id: int, daily_limit: int, owner: bool) -> bool:
    today = _today_str()
    now_ts = int(datetime.now(timezone.utc).timestamp())
    with get_db() as conn:
        conn.execute("BEGIN IMMEDIATE")
        row = conn.execute(
            "SELECT daily_date, daily_count FROM users WHERE user_id = ?",
            (user_id,),
        ).fetchone()
        current = row["daily_count"] if (row and row["daily_date"] == today) else 0
        if not owner and current >= daily_limit:
            conn.rollback()
            return False
        conn.execute(
            """
            UPDATE users
            SET daily_date = ?, daily_count = ?, last_vip_job_ts = ?
            WHERE user_id = ?
            """,
            (today, current + 1, now_ts, user_id),
        )
        conn.commit()
        return True


def pro_message_text() -> str:
    return (
        "✨ **PRO / VIP — MANGANI TEZ VA CHIROYLI O‘QING!** ✨\n"
        "━━━━━━━━━━━━━━━━━━━━\n"
        f"💳 Karta: `{OWNER_CARD}` — **1 oylik: 20 000 so‘m**\n"
        f"👤 Egasi: **{OWNER_NAME}**\n"
        f"📚 Kunlik limit: **{VIP_DAILY_CHAPTERS} ta bob / PDF**\n"
        "🌍 4 ta til: **Ingliz, Rus, Yapon, Koreys → O‘zbekcha PDF**\n"
        f"📦 Fayl hajmi: **{VIP_LIMIT_MB} MB gacha**\n"
        "🖼️ Format: **~720p tiniq rasm + aniq o‘zbekcha tarjima**\n"
        "━━━━━━━━━━━━━━━━━━━━\n"
        f"📩 Admin: @{OWNER_USERNAME}\n\n"
        f"To‘lov chekini @{OWNER_USERNAME} ga yuboring!"
    )


def lang_keyboard(allowed_langs: list[str], selected: str) -> list[list]:
    labels = {
        "en": "1. 🇬🇧 Ingliz",
        "ru": "2. 🇷🇺 Rus",
        "ja": "3. 🇯🇵 Yapon",
        "ko": "4. 🇰🇷 Koreys",
    }
    row1, row2 = [], []
    for idx, code in enumerate(["en", "ru", "ja", "ko"]):
        mark = "✓ " if code == selected else ""
        lock = "" if code in allowed_langs else " 🔒"
        btn = Button.inline(f"{mark}{labels[code]}{lock}", data=f"lang:{code}".encode())
        (row1 if idx < 2 else row2).append(btn)
    return [
        row1,
        row2,
        [
            Button.inline("💎 Pro", data=b"pro:open"),
            Button.inline("📊 Holatim", data=b"status:open"),
        ],
    ]


def _is_ad_page(text: str, page_idx: int, total_pages: int) -> bool:
    cleaned = (text or "").strip()
    if AD_PATTERNS.search(cleaned):
        return True
    if page_idx == total_pages - 1 and len(cleaned) > 260 and "bob" not in cleaned.lower():
        return True
    return False


def _clean_uz_line(text: str) -> str:
    cleaned = unicodedata.normalize("NFC", (text or "").strip())
    cleaned = re.sub(r"^\s*(?:[-•*—]+|\d+[.)])\s*", "", cleaned)
    cleaned = re.sub(r"\s+", " ", cleaned).strip()
    if not cleaned or AD_PATTERNS.search(cleaned):
        return ""
    return cleaned


def _wrap_text_by_width(text: str, font_name: str, font_size: float, max_width: float) -> list[str]:
    from reportlab.pdfbase import pdfmetrics

    words = text.split()
    if not words:
        return []

    lines: list[str] = []
    current = ""
    for word in words:
        candidate = word if not current else f"{current} {word}"
        if pdfmetrics.stringWidth(candidate, font_name, font_size) <= max_width:
            current = candidate
        else:
            if current:
                lines.append(current)
            if pdfmetrics.stringWidth(word, font_name, font_size) <= max_width:
                current = word
            else:
                chunk = ""
                for ch in word:
                    c2 = chunk + ch
                    if pdfmetrics.stringWidth(c2, font_name, font_size) <= max_width:
                        chunk = c2
                    else:
                        if chunk:
                            lines.append(chunk)
                        chunk = ch
                current = chunk
    if current:
        lines.append(current)
    return lines


def _find_font_path() -> str | None:
    candidates = [
        "/usr/share/fonts/truetype/dejavu/DejaVuSans.ttf",
        "/usr/share/fonts/truetype/noto/NotoSans-Regular.ttf",
        "C:\\Windows\\Fonts\\arial.ttf",
        "C:\\Windows\\Fonts\\segoeui.ttf",
    ]
    for p in candidates:
        if os.path.exists(p):
            return p
    return None


def render_pdf_pages_fast(
    pdf_path: str,
    target_max_side: int = 1280,
    ocr_max_side: int = 720,
) -> list[tuple[int, bytes, bytes, int, int, str]]:
    pdf = pdfium.PdfDocument(pdf_path)
    pages: list[tuple[int, bytes, bytes, int, int, str]] = []
    total = len(pdf)
    resample = getattr(getattr(Image, "Resampling", Image), "BILINEAR", 2)
    lanczos = getattr(getattr(Image, "Resampling", Image), "LANCZOS", 1)

    try:
        for i in range(total):
            page = pdf[i]
            textpage = page.get_textpage()
            raw_text = (textpage.get_text_range() or "").strip()
            textpage.close()

            if _is_ad_page(raw_text, i, total):
                page.close()
                continue

            w, h = page.get_size()
            longest = max(w, h, 1.0)

            pdf_scale = min(1.85, max(1.0, target_max_side / longest))
            bitmap_hi = page.render(scale=pdf_scale)
            pil_hi = bitmap_hi.to_pil().convert("RGB")
            iw, ih = pil_hi.size

            buf_hi = BytesIO()
            pil_hi.save(buf_hi, format="JPEG", quality=80, optimize=False, subsampling=2)

            if max(iw, ih) > ocr_max_side:
                s = ocr_max_side / max(iw, ih)
                pil_ocr = pil_hi.resize(
                    (max(1, int(iw * s)), max(1, int(ih * s))),
                    resample=lanczos if s > 0.5 else resample,
                )
                buf_ocr = BytesIO()
                pil_ocr.save(buf_ocr, format="JPEG", quality=68, optimize=False, subsampling=2)
                ocr_bytes = buf_ocr.getvalue()
                pil_ocr.close()
            else:
                ocr_bytes = buf_hi.getvalue()

            pages.append((i + 1, buf_hi.getvalue(), ocr_bytes, iw, ih, raw_text))
            pil_hi.close()
            bitmap_hi.close()
            page.close()
    finally:
        pdf.close()
    return pages


async def translate_page_worker(
    sem: asyncio.Semaphore,
    img_bytes: bytes,
    page_num: int,
    lang_code: str,
    err_box: list[str],
) -> tuple[int, str]:
    if not _gemini_clients:
        if not err_box:
            err_box.append(gemini_init_error or "Gemini API kalit topilmadi")
        return page_num, ""

    _, lang_uz = LANGUAGES.get(lang_code, LANGUAGES["en"])
    prompt = (
        f"Sen tajribali manga/manhwa tarjimonisan. {page_num}-sahifadagi {lang_uz} "
        "tilidagi barcha dialog, fikr va yozuvlarni tabiiy, ravon va adabiy o'zbek tiliga tarjima qil.\n"
        "Talablar:\n"
        "- So'zma-so'z emas, ma'nosini saqlagan holda chiroyli yoz.\n"
        "- Har bir balon yoki blokni yangi qatorda '— ' bilan boshla.\n"
        "- Reklama, sayt, Discord, skan-guruh yozuvlarini chiqarma.\n"
        "- Ortiqcha kirish gap yozma."
    )

    async with sem:
        max_attempts = max(len(_gemini_clients) * 2 + len(GEMINI_MODEL_CANDIDATES), 6)
        for attempt in range(max_attempts):
            active_client = _gemini_clients[_gemini_key_idx]
            active_model = current_gemini_model()

            def _call_gemini(c_obj: genai.Client, m_name: str) -> str:
                resp = c_obj.models.generate_content(
                    model=m_name,
                    contents=[
                        prompt,
                        types.Part.from_bytes(data=img_bytes, mime_type="image/jpeg"),
                    ],
                    config=types.GenerateContentConfig(temperature=0.2),
                )
                raw = (resp.text or "").strip()
                lines = [_clean_uz_line(ln) for ln in raw.splitlines()]
                cleaned = [f"— {x}" for x in lines if x]
                return "\n".join(cleaned)

            try:
                out = await asyncio.wait_for(
                    asyncio.to_thread(_call_gemini, active_client, active_model),
                    timeout=22,
                )
                return page_num, out
            except Exception as exc:
                err_str = str(exc)
                msg = f"p{page_num} ({active_model}): {err_str}"
                logger.warning("GEMINI TRANSLATE ERR (key #%d, try %d): %s", _gemini_key_idx + 1, attempt + 1, msg)
                if not err_box:
                    err_box.append(msg)
                if _is_model_not_found_error(err_str):
                    if switch_gemini_model():
                        continue
                    return page_num, ""
                if _is_fatal_model_or_auth_error(err_str):
                    if await switch_to_next_gemini_key(err_str):
                        continue
                    return page_num, ""
                if _is_quota_or_key_error(err_str):
                    await switch_to_next_gemini_key(err_str)
                if _is_retryable_api_error(err_str) and attempt + 1 < max_attempts:
                    await asyncio.sleep(min(4.0, 0.6 * (2 ** attempt)) + random.uniform(0, 0.4))
                    continue
                return page_num, ""
        return page_num, ""


async def translate_pdf_pages_fast(
    pdf_path: str,
    status_msg,
    lang_code: str,
    concurrency: int,
) -> tuple[list[tuple[int, bytes, int, int, str]], str, bool]:
    global _DEAD_API_UNTIL

    rendered = await asyncio.to_thread(render_pdf_pages_fast, pdf_path)
    total = len(rendered)
    if total == 0:
        return [], "PDF ichida sahifa topilmadi", False

    translations: dict[int, str] = {}
    err_box: list[str] = []
    start_ts = time.monotonic()
    last_edit = start_ts
    last_text = ""
    done_count = 0
    timed_out = False

    work_q: asyncio.Queue[tuple[int, bytes, str] | None] = asyncio.Queue()
    for p_num, _, ocr_b, _, _, _ in rendered:
        ck = _img_cache_key(ocr_b, lang_code)
        if ck in _OCR_CACHE:
            translations[p_num] = _OCR_CACHE[ck]
            done_count += 1
        else:
            work_q.put_nowait((p_num, ocr_b, ck))

    workers_n = min(max(concurrency + 2, 6), 10)
    sem = asyncio.Semaphore(workers_n)

    async def _worker() -> None:
        nonlocal done_count, timed_out
        global _DEAD_API_UNTIL
        while True:
            item = await work_q.get()
            if item is None:
                work_q.task_done()
                return
            p_num, ocr_b, ck = item
            try:
                if time.monotonic() - start_ts >= MAX_JOB_SECONDS:
                    timed_out = True
                    return
                if time.monotonic() < _DEAD_API_UNTIL:
                    return
                _, tr = await translate_page_worker(sem, ocr_b, p_num, lang_code, err_box)
                if tr:
                    translations[p_num] = tr
                    _cache_put(_img_cache_key(ocr_b, lang_code), tr)
                elif err_box and _is_fatal_model_or_auth_error(err_box[-1]):
                    _DEAD_API_UNTIL = time.monotonic() + 120.0
            finally:
                done_count += 1
                work_q.task_done()

    async def _progress_ticker() -> None:
        nonlocal last_edit, last_text, timed_out
        while done_count < total:
            await asyncio.sleep(3.0)
            elapsed = time.monotonic() - start_ts
            if elapsed >= MAX_JOB_SECONDS:
                timed_out = True
                break
            now = time.monotonic()
            if now - last_edit >= 3.0:
                pct = int(done_count * 100 / max(total, 1))
                rem = max(0, int(MAX_JOB_SECONDS - elapsed))
                txt = f"⚡ Tarjima: **{done_count}/{total}** sahifa (**{pct}%**) · ~{rem}s"
                if txt != last_text:
                    await safe_edit_message(status_msg, txt)
                    last_text = txt
                last_edit = now

    tasks = [asyncio.create_task(_worker()) for _ in range(workers_n)]
    ticker = asyncio.create_task(_progress_ticker())

    await work_q.join()
    for _ in range(workers_n):
        work_q.put_nowait(None)
    await asyncio.gather(*tasks, return_exceptions=True)
    ticker.cancel()

    merged: list[tuple[int, bytes, int, int, str]] = []
    for p_num, hi_b, _, iw, ih, raw_text in rendered:
        tr = translations.get(p_num, "").strip()
        if not tr and raw_text and not AD_PATTERNS.search(raw_text):
            tr = f"— {_clean_uz_line(raw_text)}"
        merged.append((p_num, hi_b, iw, ih, tr))

    err_msg = err_box[0] if err_box else (gemini_init_error if not translations else "")
    return merged, err_msg, timed_out


def build_clean_hd_pdf(
    title: str,
    pages: list[tuple[int, bytes, int, int, str]],
    out_pdf_path: str,
) -> None:
    from reportlab.lib.utils import ImageReader
    from reportlab.pdfbase import pdfmetrics
    from reportlab.pdfbase.ttfonts import TTFont
    from reportlab.pdfgen import canvas

    font_name = "Helvetica"
    font_path = _find_font_path()
    if font_path:
        try:
            pdfmetrics.registerFont(TTFont("UzFont", font_path))
            font_name = "UzFont"
        except Exception:
            font_name = "Helvetica"

    page_w = 720.0
    pad_x = 18.0
    pad_y = 18.0
    usable_w = page_w - 2 * pad_x
    font_size = 12.5
    line_h = 19.0
    text_max_w = usable_w - 30.0

    c = canvas.Canvas(out_pdf_path, pagesize=(page_w, 1000.0))
    c.setTitle(title)

    for p_num, img_bytes, iw, ih, tr_text in pages:
        aspect = ih / max(iw, 1)
        img_h = usable_w * aspect

        lines: list[str] = []
        if tr_text:
            lines.append(f"{p_num}-sahifa — O'zbekcha tarjima")
            for raw_ln in tr_text.splitlines():
                lines.extend(_wrap_text_by_width(raw_ln, font_name, font_size, text_max_w))
        else:
            lines.append(f"{p_num}-sahifa — Matn topilmadi")

        box_h = len(lines) * line_h + 24.0
        total_h = pad_y + img_h + 12.0 + box_h + pad_y

        c.setPageSize((page_w, total_h))
        c.setFillColorRGB(0.06, 0.07, 0.09)
        c.rect(0, 0, page_w, total_h, fill=1, stroke=0)

        img_y = total_h - pad_y - img_h
        c.drawImage(
            ImageReader(BytesIO(img_bytes)),
            pad_x,
            img_y,
            width=usable_w,
            height=img_h,
            preserveAspectRatio=True,
            mask="auto",
        )

        box_y = pad_y
        c.setFillColorRGB(0.12, 0.14, 0.18)
        c.roundRect(pad_x, box_y, usable_w, box_h, radius=10, fill=1, stroke=0)

        c.setFont(font_name, font_size)
        ty = box_y + box_h - 22.0
        for idx, ln in enumerate(lines):
            c.setFillColorRGB(0.55, 0.86, 1.0) if idx == 0 else c.setFillColorRGB(0.96, 0.97, 0.99)
            c.drawString(pad_x + 15.0, ty, ln)
            ty -= line_h

        c.showPage()

    c.save()


async def _download_pdf_safely(event, doc, out_path: str) -> None:
    last_exc: Exception | None = None
    for attempt in range(3):
        try:
            if not client.is_connected():
                await client.connect()
            if attempt == 0:
                await asyncio.wait_for(event.download_media(file=out_path), timeout=120)
            else:
                await asyncio.wait_for(client.download_file(doc, file=out_path), timeout=120)
            if os.path.exists(out_path) and os.path.getsize(out_path) > 0:
                return
        except Exception as exc:
            last_exc = exc
            logger.warning("DOWNLOAD RETRY %d: %s", attempt + 1, exc)
            await asyncio.sleep(1.5 * (attempt + 1))
    if last_exc:
        raise last_exc


async def _send_pdf_safely(chat_id: int, out_pdf: str, out_name: str, caption: str, reply_to: int) -> None:
    last_exc: Exception | None = None
    for attempt in range(3):
        try:
            if not client.is_connected():
                await client.connect()
            await asyncio.wait_for(
                client.send_file(
                    chat_id,
                    out_pdf,
                    attributes=[DocumentAttributeFilename(out_name)],
                    force_document=True,
                    caption=caption,
                    reply_to=reply_to,
                ),
                timeout=180,
            )
            return
        except Exception as exc:
            last_exc = exc
            logger.warning("SEND RETRY %d: %s", attempt + 1, exc)
            await asyncio.sleep(2.0 * (attempt + 1))
    if last_exc:
        raise last_exc


async def process_single_pdf_job(job: dict) -> None:
    event = job["event"]
    doc = job["doc"]
    file_name = job["file_name"]
    user_id = job["user_id"]
    username = job["username"]

    policy = get_user_policy(user_id, username)
    size_mb = (doc.size or 0) / (1024 * 1024)

    if size_mb > policy["limit_mb"]:
        await event.respond(
            f"⚠️ **{file_name}** ({size_mb:.1f} MB) limitingizdan (**{policy['limit_mb']} MB**) katta.",
            buttons=[[Button.inline("💎 Pro", data=b"pro:open")]],
        )
        return

    lang_code = _user_lang_choice.get(user_id) or policy["user"]["lang_code"] or "en"
    if lang_code not in policy["allowed_langs"]:
        lang_code = "en"

    status_msg = await event.respond(
        f"📥 **{file_name}** ({size_mb:.1f} MB) — max 5 daqiqa ichida ~720p + o‘zbekcha PDF..."
    )

    tmp_pdf = None
    out_pdf = None
    try:
        with tempfile.NamedTemporaryFile(delete=False, suffix=".pdf") as tmp:
            tmp_pdf = tmp.name
        await _download_pdf_safely(event, doc, tmp_pdf)

        if not try_consume_daily_quota(user_id, policy["daily_limit"], policy["owner"]):
            await safe_edit_message(status_msg, f"🛑 Bugungi limit tugadi (**{policy['daily_limit']} bob/kun**).")
            return

        pages, err_msg, timed_out = await translate_pdf_pages_fast(
            tmp_pdf,
            status_msg,
            lang_code=lang_code,
            concurrency=policy["concurrency"],
        )
        if not pages:
            await safe_edit_message(status_msg, f"⚠️ **{file_name}**: sahifalar topilmadi.")
            return

        safe_stem = re.sub(r"[^\w\s\-\[\]]", "_", Path(file_name).stem).strip() or "bob"
        out_name = f"{safe_stem}_uz.pdf"
        out_pdf = os.path.join(tempfile.gettempdir(), f"{user_id}_{int(time.time() * 1000)}.pdf")

        await safe_edit_message(status_msg, f"📄 **{out_name}** yig‘ilmoqda...")
        await asyncio.to_thread(build_clean_hd_pdf, safe_stem, pages, out_pdf)

        translated_count = sum(1 for p in pages if bool((p[4] or "").strip()))
        caption = (
            f"✅ Tayyor: **{out_name}** (~720p + o‘zbekcha tarjima)\n"
            f"🌐 Tarjima qilingan sahifalar: **{translated_count}/{len(pages)}**"
        )
        if timed_out:
            caption += f"\n⏳ {MAX_JOB_SECONDS // 60} daqiqalik limit sabab qisman yakunlandi."
        if translated_count == 0 and err_msg:
            caption += f"\n⚠️ Tarjima xatosi: `{err_msg[:180]}`"

        await _send_pdf_safely(event.chat_id, out_pdf, out_name, caption, event.id)
        try:
            await status_msg.delete()
        except Exception:
            pass
    except Exception as exc:
        logger.exception("JOB FAILED for %s: %s", file_name, exc)
        await safe_edit_message(status_msg, f"❌ **{file_name}** xatolik: {str(exc)[:180]}")
    finally:
        for p in (tmp_pdf, out_pdf):
            if p and os.path.exists(p):
                try:
                    os.remove(p)
                except OSError:
                    pass


async def user_queue_worker(user_id: int) -> None:
    q = _user_queues[user_id]
    try:
        while True:
            job = await q.get()
            try:
                await process_single_pdf_job(job)
            finally:
                q.task_done()
    finally:
        _user_workers.pop(user_id, None)


async def reminder_loop() -> None:
    await asyncio.sleep(10)
    while True:
        try:
            now_ts = int(datetime.now(timezone.utc).timestamp())
            with get_db() as conn:
                rows = conn.execute(
                    """
                    SELECT user_id, username, vip_until_ts
                    FROM users
                    WHERE reminded_3d = 0
                      AND vip_until_ts > ?
                      AND (vip_until_ts - ?) <= ?
                    """,
                    (now_ts, now_ts, THREE_DAYS_SECONDS),
                ).fetchall()

            for row in rows:
                uid = row["user_id"]
                if is_owner(uid, row["username"]):
                    continue
                try:
                    await client.send_message(
                        uid,
                        "⏳ **VIP tugashiga 3 kun qoldi!**\n"
                        f"Keyin limit rejimiga o‘tasiz ({FREE_DAILY_CHAPTERS} bob/kun, faqat Ingliz, {FREE_LIMIT_MB} MB).\n"
                        f"Pro rejimda **{VIP_LIMIT_MB} MB** gacha o‘qish mumkin.",
                        buttons=[[Button.inline("💎 Pro", data=b"pro:open")]],
                    )
                    with get_db() as conn:
                        conn.execute("UPDATE users SET reminded_3d = 1 WHERE user_id = ?", (uid,))
                        conn.commit()
                except Exception:
                    pass
        except Exception as exc:
            logger.exception("REMINDER LOOP ERROR: %s", exc)

        await asyncio.sleep(6 * 3600)


def build_status_text(policy: dict) -> str:
    used = policy["user"]["daily_count"]
    vip_exp = datetime.fromtimestamp(policy["vip_until_ts"], tz=timezone.utc).strftime("%Y-%m-%d")
    active_key_num = (_gemini_key_idx + 1) if _gemini_clients else 0
    return (
        "📊 **Sizning profilingiz**\n"
        f"• Holat: {policy['tier_label']}\n"
        f"• Bugun: **{used} / {policy['daily_limit']}** bob\n"
        f"• Hajm limiti: **{policy['limit_mb']} MB**\n"
        f"• Muddat: **{vip_exp}**\n"
        f"• Limit: **{MAX_JOB_SECONDS // 60} daqiqa / bob**\n"
        f"• Model: `{current_gemini_model()}`\n"
        f"• API kalit: **{active_key_num}/{len(_gemini_clients)}** faol"
    )


@client.on(events.NewMessage(pattern=r"^/start$"))
async def start_handler(event):
    if _is_duplicate_msg(event.chat_id, event.id):
        return
    sender = await event.get_sender()
    user_id = sender.id if sender else event.chat_id
    username = getattr(sender, "username", None)

    policy = get_user_policy(user_id, username)
    selected = _user_lang_choice.get(user_id) or policy["user"]["lang_code"] or "en"
    if selected not in policy["allowed_langs"]:
        selected = "en"
    _user_lang_choice[user_id] = selected

    vip_exp = datetime.fromtimestamp(policy["vip_until_ts"], tz=timezone.utc).strftime("%Y-%m-%d")
    await event.respond(
        "🌸 **MangaTarjimaUzBot** — ~720p tiniq rasm + aniq o‘zbekcha PDF!\n"
        f"• Holat: {policy['tier_label']} (tugash: {vip_exp})\n"
        f"• Limit: **{policy['limit_mb']} MB** | **{policy['daily_limit']} bob/kun**\n\n"
        "Tilni tanlang va PDF bob(lar)ni yuboring:",
        buttons=lang_keyboard(policy["allowed_langs"], selected),
    )


@client.on(events.NewMessage(pattern=r"^/setvip(?:\s+(-?\d+)\s+(\d+))?$"))
async def setvip_handler(event):
    if _is_duplicate_msg(event.chat_id, event.id):
        return
    sender = await event.get_sender()
    user_id = sender.id if sender else event.chat_id
    username = getattr(sender, "username", None)
    if not is_owner(user_id, username):
        return

    target_id_str = event.pattern_match.group(1)
    days_str = event.pattern_match.group(2)
    if not target_id_str or not days_str:
        await event.respond("Foydalanish: `/setvip <user_id> <kun>` (0 = VIPni o‘chirish)")
        return

    target_id = int(target_id_str)
    days = int(days_str)
    get_or_create_user(target_id, None)
    now_ts = int(datetime.now(timezone.utc).timestamp())
    vip_until = 0 if days <= 0 else now_ts + days * 86400

    with get_db() as conn:
        conn.execute(
            "UPDATE users SET vip_until_ts = ?, reminded_3d = 0 WHERE user_id = ?",
            (vip_until, target_id),
        )
        conn.commit()

    exp_str = "o‘chirildi (30 MB limit)" if vip_until == 0 else datetime.fromtimestamp(vip_until, tz=timezone.utc).strftime("%Y-%m-%d")
    await event.respond(f"✅ `{target_id}` uchun VIP: **{exp_str}**.")


@client.on(events.NewMessage(pattern=r"^/setkeys(?:\s+(.+))?$"))
async def setkeys_handler(event):
    if _is_duplicate_msg(event.chat_id, event.id):
        return
    sender = await event.get_sender()
    user_id = sender.id if sender else event.chat_id
    username = getattr(sender, "username", None)
    if not is_owner(user_id, username):
        return

    raw = (event.pattern_match.group(1) or "").strip()
    if not raw:
        await event.respond("Foydalanish: `/setkeys kalit1,kalit2`")
        return

    keys = [k.strip() for k in raw.split(",") if k.strip()]
    rebuild_gemini_clients(keys)
    await event.respond(f"✅ Yangilandi: **{len(_gemini_clients)}** ta Gemini API key faol.")


@client.on(events.NewMessage(pattern=r"^/pro$"))
async def pro_command_handler(event):
    if _is_duplicate_msg(event.chat_id, event.id):
        return
    await event.respond(pro_message_text())


@client.on(events.CallbackQuery(pattern=r"^pro:open$"))
async def pro_cb_handler(event):
    await event.respond(pro_message_text())
    await event.answer()


@client.on(events.CallbackQuery(pattern=r"^status:open$"))
async def status_cb_handler(event):
    sender = await event.get_sender()
    user_id = sender.id if sender else event.chat_id
    username = getattr(sender, "username", None)
    policy = get_user_policy(user_id, username)
    await event.respond(build_status_text(policy))
    await event.answer()


@client.on(events.CallbackQuery(pattern=r"^lang:(en|ru|ja|ko)$"))
async def lang_cb_handler(event):
    code = event.data.decode().split(":", 1)[1]
    sender = await event.get_sender()
    user_id = sender.id if sender else event.chat_id
    username = getattr(sender, "username", None)
    policy = get_user_policy(user_id, username)

    if code not in policy["allowed_langs"]:
        await event.answer(f"Limit rejimda faqat Ingliz. Pro uchun @{OWNER_USERNAME}.", alert=True)
        return

    _user_lang_choice[user_id] = code
    with get_db() as conn:
        conn.execute("UPDATE users SET lang_code = ? WHERE user_id = ?", (code, user_id))
        conn.commit()

    try:
        await event.edit(buttons=lang_keyboard(policy["allowed_langs"], code))
    except MessageNotModifiedError:
        pass
    await event.answer(f"Til tanlandi: {LANGUAGES[code][0]}")


@client.on(events.NewMessage(pattern=r"^/status$"))
async def status_handler(event):
    if _is_duplicate_msg(event.chat_id, event.id):
        return
    sender = await event.get_sender()
    user_id = sender.id if sender else event.chat_id
    username = getattr(sender, "username", None)
    policy = get_user_policy(user_id, username)
    await event.respond(build_status_text(policy))


@client.on(events.NewMessage(func=lambda e: bool(e.document)))
async def pdf_handler(event):
    if _is_duplicate_msg(event.chat_id, event.id):
        return

    doc = event.document
    mime = (doc.mime_type or "").lower()
    file_name = "manga.pdf"
    for attr in doc.attributes:
        if isinstance(attr, DocumentAttributeFilename) and attr.file_name:
            file_name = attr.file_name
            break

    if "pdf" not in mime and not file_name.lower().endswith(".pdf"):
        return
    if file_name.lower().endswith("_uz.pdf"):
        return

    sender = await event.get_sender()
    user_id = sender.id if sender else event.chat_id
    username = getattr(sender, "username", None)

    if _is_duplicate_doc(user_id, doc.id):
        return

    q = _user_queues.setdefault(user_id, asyncio.Queue())
    if q.qsize() >= MAX_BATCH_CHAPTERS:
        await event.respond(f"⚠️ Navbat to‘ldi (maksimum {MAX_BATCH_CHAPTERS} bob).")
        return

    await q.put(
        {
            "event": event,
            "doc": doc,
            "file_name": file_name,
            "user_id": user_id,
            "username": username,
        }
    )

    if user_id not in _user_workers or _user_workers[user_id].done():
        _user_workers[user_id] = asyncio.create_task(user_queue_worker(user_id))


async def main():
    init_db()
    await client.start(bot_token=BOT_TOKEN)
    asyncio.create_task(reminder_loop())
    me = await client.get_me()
    logger.info(
        "BOT STARTED: @%s (%s) | models=%s | keys=%d | max_job=%ds",
        me.username,
        me.id,
        GEMINI_MODEL_CANDIDATES,
        len(_gemini_clients),
        MAX_JOB_SECONDS,
    )
    await client.run_until_disconnected()


if __name__ == "__main__":
    asyncio.run(main())
