# tudyMate-CAPSTONE-yakuni-uch-qismli-to-liq-deploy-qilingan-loyiha
Bot va Django bir xil PostgreSQL bazasiga ulanishi uchun ikkalasi ham aynan bir xil `DATABASE_URL` orqali **bir xil jadvallarni** (masalan, `StudentProfile` / `link_code` / `telegram_chat_id` va `Task` jadvali) o‘qishi va yozishi kerak.

Quyida Django (`models.py` + `settings.py`) va Python Telegram bot (`aiogram` / `psycopg` yoki `asyncpg` / ORM) orqali `/link` va `/topshiriqlar` buyruqlarini bir xil bazaga ulab ishlash namunasi keltirilgan.

---

### 1. Django Backend (`settings.py` va `models.py`)

Django `dj-database-url` orqali `DATABASE_URL` muhit o‘zgaruvchisini o‘qiydi. Foydalanuvchini botga bog‘lash uchun unikal `link_code` va `telegram_chat_id` maydonlari saqlanadi:

```python
# settings.py
import os
import dj_database_url

DATABASES = {
    "default": dj_database_url.config(
        default=os.environ["DATABASE_URL"],
        conn_max_age=600,
        ssl_require=True,
    )
}

```

```python
# tasks/models.py
import secrets
from django.conf import settings
from django.db import models


class StudentProfile(models.Model):
    user = models.OneToOneField(settings.AUTH_USER_MODEL, on_delete=models.CASCADE)
    telegram_chat_id = models.BigIntegerField(null=True, blank=True, unique=True)
    link_code = models.CharField(max_length=32, unique=True, blank=True)

    def save(self, *args, **kwargs):
        if not self.link_code:
            self.link_code = secrets.token_urlsafe(8)
        super().save(*args, **kwargs)


class Task(models.Model):
    user = models.ForeignKey(
        settings.AUTH_USER_MODEL,
        on_delete=models.CASCADE,
        related_name="tasks",
    )
    title = models.CharField(max_length=255)
    deadline = models.DateTimeField(null=True, blank=True)
    is_completed = models.BooleanField(default=False)
    created_at = models.DateTimeField(auto_now_add=True)

    class Meta:
        db_table = "tasks_task"
        ordering = ["is_completed", "deadline", "-created_at"]

```

---

### 2. Telegram Bot — `/link` va `/topshiriqlar` (`bot.py`)

Bot alohida **Background Worker** sifatida ishga tushadi va Django bilan bir xil `DATABASE_URL` ga ulanadi. Quyidagi misolda `aiogram` v3 va `psycopg` (sinxron/oson tushunarli) ishlatilgan; `python manage.py migrate` avval bajarilgan bo‘lishi shart, chunki jadval nomlari Django migratsiyalariga mos keladi:

```python
# bot.py
import asyncio
import os
import psycopg
from psycopg.rows import dict_row
from aiogram import Bot, Dispatcher
from aiogram.filters import Command, CommandObject
from aiogram.types import Message

BOT_TOKEN = os.environ["BOT_TOKEN"]
DATABASE_URL = os.environ["DATABASE_URL"]

dp = Dispatcher()


def get_connection():
    # Production PostgreSQL ulanishi (SSL talab qilinsa sslmode="require")
    return psycopg.connect(DATABASE_URL, row_factory=dict_row)


@dp.message(Command("link"))
async def cmd_link(message: Message, command: CommandObject):
    code = (command.args or "").strip()
    if not code:
        await message.answer(
            "Foydalanish: `/link <kod>`\n"
            "Bog'lash kodi StudyMate veb-saytidagi profilingizda ko'rsatiladi.",
            parse_mode="Markdown",
        )
        return

    chat_id = message.chat.id

    with get_connection() as conn:
        with conn.cursor() as cur:
            # 1. Shu chat_id oldin boshqa profilga biriktirilgan bo'lsa tozalash (ixtiyoriy)
            cur.execute(
                """
                UPDATE tasks_studentprofile
                SET telegram_chat_id = NULL
                WHERE telegram_chat_id = %s AND link_code != %s
                """,
                (chat_id, code),
            )
            # 2. Kod bo'yicha foydalanuvchi profilini topish va chat_id ni yozish
            cur.execute(
                """
                UPDATE tasks_studentprofile
                SET telegram_chat_id = %s
                WHERE link_code = %s
                RETURNING user_id
                """,
                (chat_id, code),
            )
            updated = cur.fetchone()
            conn.commit()

    if not updated:
        await message.answer("Kod topilmadi. Saytdagi yangi bog'lash kodini tekshiring.")
        return

    await message.answer(
        "Akkauntingiz muvaffaqiyatli bog'landi! Endi `/topshiriqlar` buyrug'ini yuboring.",
        parse_mode="Markdown",
    )


@dp.message(Command("topshiriqlar"))
async def cmd_tasks(message: Message):
    chat_id = message.chat.id

    with get_connection() as conn:
        with conn.cursor() as cur:
            cur.execute(
                """
                SELECT u.username, t.title, t.is_completed, t.deadline
                FROM tasks_studentprofile p
                JOIN auth_user u ON u.id = p.user_id
                LEFT JOIN tasks_task t ON t.user_id = u.id
                WHERE p.telegram_chat_id = %s
                ORDER BY t.is_completed ASC, t.deadline ASC NULLS LAST, t.created_at DESC
                """,
                (chat_id,),
            )
            rows = cur.fetchall()

    if not rows:
        await message.answer(
            "Telegram akkauntingiz hali StudyMate saytiga bog'lanmagan.\n"
            "Avval saytdagi kod bilan `/link <kod>` yuboring.",
            parse_mode="Markdown",
        )
        return

    # Agar foydalanuvchida hali birorta ham topshiriq bo'lmasa, LEFT JOIN sabab t.title None bo'ladi
    task_rows = [r for r in rows if r["title"] is not None]
    if not task_rows:
        await message.answer("Sizda hozircha topshiriqlar yo'q. Veb-sayt orqali yangi topshiriq qo'shing.")
        return

    lines = ["*Sizning topshiriqlaringiz:*\n"]
    for idx, r in enumerate(task_rows, start=1):
        status = "✅" if r["is_completed"] else "⏳"
        deadline_str = f" — muddat: `{r['deadline']:%Y-%m-%d %H:%M}`" if r["deadline"] else ""
        lines.append(f"{idx}. {status} {r['title']}{deadline_str}")

    await message.answer("\n".join(lines), parse_mode="Markdown")


async def main():
    bot = Bot(token=BOT_TOKEN)
    # Background Worker rejimida polling ishlaydi (HTTP port ochilmaydi)
    await dp.start_polling(bot)


if __name__ == "__main__":
    asyncio.run(main())

```

---

### Tekshirishda e'tibor beriladigan 3 jihat

* **Jadval nomlari:** Django app nomi `tasks` bo‘lsa, standart jadval nomlari `tasks_studentprofile` va `tasks_task` bo‘ladi. Agar app nomingiz boshqacha bo‘lsa (masalan `core`), SQL so‘rovdagi jadval prefiksini o‘sha nomga moslang.
* **Bir xil `DATABASE_URL`:** Django Web Service va Bot Background Worker muhit o‘zgaruvchilarida `DATABASE_URL` qiymati **harf-be-harf bir xil** bo‘lishi shart.
* **Bog‘lanish ketma-ketligi:** Avval saytda foydalanuvchi yaratiladi (`StudentProfile`da `link_code` paydo bo‘ladi), keyin botda `/link <kod>` yuboriladi, shundan keyingina saytda qo‘shilgan topshiriqlar `/topshiriqlar` da ko‘rinadi.
