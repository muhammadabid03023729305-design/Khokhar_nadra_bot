# Khokhar_nadra_bot
NADRADATA BASE 
import os
from telegram import Update
from telegram.ext import ApplicationBuilder, CommandHandler, MessageHandler, filters, ContextTypes

# Token configured from your input
TOKEN = "8848516648:AAHiid3Bh32pHJWAk1pzrhJ8_fWBTXHDSkY"

async def start(update: Update, context: ContextTypes.DEFAULT_TYPE):
    await update.message.reply_text("Hello! I am your 24/7 Telegram Bot. How can I help you today?")

async def echo(update: Update, context: ContextTypes.DEFAULT_TYPE):
    # Auto-reply to incoming text messages
    await update.message.reply_text(f"You said: {update.message.text}")

if __name__ == '__main__':
    app = ApplicationBuilder().token(TOKEN).build()
    
    app.add_handler(CommandHandler("start", start))
    app.add_handler(MessageHandler(filters.TEXT & ~filters.COMMAND, echo))
    
    print("Bot is starting...")
    app.run_polling()
    
