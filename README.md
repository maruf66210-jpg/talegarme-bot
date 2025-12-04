import asyncio
import logging
import json
import requests
import nest_asyncio
from telegram import Update
from telegram.ext import ApplicationBuilder, CommandHandler, ContextTypes

# ------------ PATCH FOR PYDROID 3 ------------
nest_asyncio.apply()

# ---------------- CONFIG ----------------
TELEGRAM_BOT_TOKEN = "8278788813:AAG6OYCzfCJ2K9yd1FNMnDY5hhqSc_YekeE"
AVIATOR_API_URL = "https://gist.githubusercontent.com/cbmgit/a99b00d7f63bc04e5157891e986400fe/raw/HashSample.txt"
AVIATOR_KEY = "b2e64e99f497f6247cadf6993a912b9c3e45b2e4926b225fd687243a5b849ee2a1b5eeb99546f65ca1a6d8ab07beb283aece17a02b42d92b3448d2acc05bc823"

GPT_API_KEY = "e44710fabf4e840af7594495970ff237"
GPT_MODEL = "gpt-4o-mini"

# last 20 rounds memory
round_buffer = []

# --------------- LOGGING ---------------
logging.basicConfig(level=logging.INFO)
logger = logging.getLogger(__name__)

# ---------------- GPT ANALYSIS ----------------
async def analyze_with_gpt(data_list):
    try:
        headers = {"Authorization": f"Bearer {GPT_API_KEY}", "Content-Type": "application/json"}
        body = {
            "model": GPT_MODEL,
            "messages": [
                {
                    "role": "user",
                    "content": (
                        "তুমি শুধুমাত্র পরিসংখ্যান ভিত্তিক বিশ্লেষক। "
                        "এটি aviator game-এর ইতোমধ্যে ঘটে যাওয়া ২০টি রেজাল্ট। "
                        "ভবিষ্যত prediction করবে না। "
                        "কেবল pattern, change rate, volatility, high/low streak বিশ্লেষণ করে "
                        "৫–৬ লাইনে বাংলা রিপোর্ট দাও।\n\n"
                        f"Data: {data_list}"
                    )
                }
            ],
            "max_tokens": 300
        }
        response = requests.post("https://api.openai.com/v1/chat/completions",
                                 headers=headers,
                                 data=json.dumps(body))
        rj = response.json()
        return rj["choices"][0]["message"]["content"]
    except Exception as e:
        return f"GPT error: {e}"

# ---------------- FETCH AVIATOR API ----------------
def fetch_latest():
    headers = {}
    if AVIATOR_KEY:
        headers["Authorization"] = f"Bearer {AVIATOR_KEY}"

    try:
        r = requests.get(AVIATOR_API_URL, headers=headers, timeout=10)
        r.raise_for_status()
        return r.json()
    except Exception as e:
        return {"error": str(e)}

# ---------------- BACKGROUND WORKER ----------------
async def background_worker():
    global round_buffer

    while True:
        data = fetch_latest()
        if "error" not in data:

            payout = data.get("result") or data.get("payout") or data.get("multiplier")

            if payout:
                round_buffer.append(payout)

                if len(round_buffer) > 20:
                    round_buffer = round_buffer[-20:]

        await asyncio.sleep(5)

# ---------------- TELEGRAM COMMANDS ----------------
async def start(update: Update, context: ContextTypes.DEFAULT_TYPE):
    await update.message.reply_text(
        "👋 Aviator AI Analyzer Bot\n"
        "আমি ব্যাকগ্রাউন্ডে Aviator API monitor করছি।\n\n"
        "Commands:\n"
        "/history → শেষ ২০ রেজাল্ট + GPT বিশ্লেষণ\n"
        "/state → API এবং bot স্ট্যাটাস\n"
        "\nবট ২৪/৭ শেখা ও বিশ্লেষণ করছে…"
    )

async def state(update: Update, context: ContextTypes.DEFAULT_TYPE):
    await update.message.reply_text(
        f"📌 Bot Status:\n"
        f"• API URL: {AVIATOR_API_URL}\n"
        f"• Stored rounds: {len(round_buffer)}\n"
        f"• GPT model: {GPT_MODEL}\n"
        "Bot is running..."
    )

async def history(update: Update, context: ContextTypes.DEFAULT_TYPE):
    if len(round_buffer) == 0:
        await update.message.reply_text("No data collected yet.")
        return

    gpt_summary = await analyze_with_gpt(round_buffer)

    text = "📊 Last 20 Results:\n" + ", ".join(str(x) for x in round_buffer)
    text += "\n\n🤖 AI Summary:\n" + gpt_summary

    await update.message.reply_text(text)

# ---------------- MAIN ----------------
async def main():
    app = ApplicationBuilder().token(TELEGRAM_BOT_TOKEN).build()

    app.add_handler(CommandHandler("start", start))
    app.add_handler(CommandHandler("state", state))
    app.add_handler(CommandHandler("history", history))

    asyncio.create_task(background_worker())

    await app.run_polling()

# ----------- PYDROID 3 SAFE RUN LOOP -----------
if __name__ == "__main__":
    loop = asyncio.get_event_loop()
    loop.run_until_complete(main())
