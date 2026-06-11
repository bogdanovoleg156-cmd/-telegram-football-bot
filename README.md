import sqlite3
from telegram import Update, InlineKeyboardButton, InlineKeyboardMarkup
from telegram.ext import ApplicationBuilder, CommandHandler, CallbackQueryHandler, ContextTypes

TOKEN = "ТУТ_ТВІЙ_ТОКЕН"

conn = sqlite3.connect("db.db", check_same_thread=False)
cursor = conn.cursor()

cursor.execute("""
CREATE TABLE IF NOT EXISTS predictions (
    user TEXT,
    match TEXT,
    score TEXT
)
""")

cursor.execute("""
CREATE TABLE IF NOT EXISTS scores (
    user TEXT,
    points INTEGER
)
""")

matches = [
    "Argentina vs Brazil",
    "France vs Germany"
]

async def start(update: Update, context: ContextTypes.DEFAULT_TYPE):
    keyboard = [[InlineKeyboardButton(m, callback_data=m)] for m in matches]
    await update.message.reply_text("⚽ Обери матч:", reply_markup=InlineKeyboardMarkup(keyboard))

async def choose_match(update: Update, context: ContextTypes.DEFAULT_TYPE):
    query = update.callback_query
    await query.answer()
    context.user_data["match"] = query.data

    keyboard = [
        [InlineKeyboardButton("1:0", callback_data="1:0"), InlineKeyboardButton("2:1", callback_data="2:1")],
        [InlineKeyboardButton("2:0", callback_data="2:0"), InlineKeyboardButton("0:0", callback_data="0:0")],
        [InlineKeyboardButton("1:1", callback_data="1:1"), InlineKeyboardButton("0:1", callback_data="0:1")]
    ]

    await query.message.reply_text("Обери рахунок:", reply_markup=InlineKeyboardMarkup(keyboard))

async def save_prediction(update: Update, context: ContextTypes.DEFAULT_TYPE):
    query = update.callback_query
    await query.answer()

    user = query.from_user.username or query.from_user.first_name
    match = context.user_data.get("match")
    score = query.data

    cursor.execute("DELETE FROM predictions WHERE user=? AND match=?", (user, match))
    cursor.execute("INSERT INTO predictions VALUES (?, ?, ?)", (user, match, score))
    conn.commit()

    await query.message.reply_text(f"✅ {match} → {score}")

async def result(update: Update, context: ContextTypes.DEFAULT_TYPE):
    try:
        t1 = context.args[0]
        t2 = context.args[1]
        real_score = context.args[2]
    except:
        await update.message.reply_text("❌ /result Argentina Brazil 2:1")
        return

    match = f"{t1} vs {t2}"
    r1, r2 = map(int, real_score.split(":"))

    cursor.execute("SELECT user, score FROM predictions WHERE match=?", (match,))
    rows = cursor.fetchall()

    for user, pred in rows:
        p1, p2 = map(int, pred.split(":"))

        points = 0
        if p1 == r1 and p2 == r2:
            points = 3
        elif (p1 > p2 and r1 > r2) or (p1 < p2 and r1 < r2) or (p1 == p2 and r1 == r2):
            points = 1

        cursor.execute("SELECT points FROM scores WHERE user=?", (user,))
        row = cursor.fetchone()

        if row:
            cursor.execute("UPDATE scores SET points = points + ? WHERE user=?", (points, user))
        else:
            cursor.execute("INSERT INTO scores VALUES (?, ?)", (user, points))

    conn.commit()

    await update.message.reply_text(f"🏁 {match} → {real_score}")

async def table(update: Update, context: ContextTypes.DEFAULT_TYPE):
    cursor.execute("SELECT * FROM scores ORDER BY points DESC")
    rows = cursor.fetchall()

    if not rows:
        await update.message.reply_text("Поки немає балів")
        return

    text = "🏆 Таблиця:\n\n"
    for user, pts in rows:
        text += f"{user}: {pts}\n"

    await update.message.reply_text(text)

app = ApplicationBuilder().token(TOKEN).build()

app.add_handler(CommandHandler("start", start))
app.add_handler(CallbackQueryHandler(choose_match, pattern="vs"))
app.add_handler(CallbackQueryHandler(save_prediction))
app.add_handler(CommandHandler("result", result))
app.add_handler(CommandHandler("table", table))

app.run_polling()
