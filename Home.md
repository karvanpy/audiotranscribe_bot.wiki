# What have I learned?
A quick note reference for building a telegram bot with `python-telegram-bot`.

## Logger
This part is really helpful for monitoring each process bot running.
```python
logging.basicConfig(format='%(asctime)s - %(name)s - %(levelname)s - %(message)s',
                    level=logging.INFO)

logger = logging.getLogger(__name__)

logger.info("User %s started the conversation.", user.first_name)
```

## Store Temporary Data
We can use context, for example, we want to save how much time the user ran the bot.
```python
context.user_data['total_usages'] = total_usages
```

## InlineKeyboardMarkup
```python
await update.message.reply_text(
        f"Hi {user.first_name}! \n"
        f"I can transcribe audio for you. Which language do you want me to transcribe to?",
        reply_markup=InlineKeyboardMarkup([[
            InlineKeyboardButton("🇮🇩 INDONESIA", callback_data='id-ID'),
            InlineKeyboardButton("🇺🇸 ENGLISH", callback_data='en-US')
        ]])
    )
```

## Callback Query
Here's how we can grab the data that the user chooses from InlineKeyboardButton
```python
# Save the language selection and ask the user to send an audio file or record a sound
async def language_selected(update: Update, context: ContextTypes.DEFAULT_TYPE):
    query = update.callback_query                # Grab the data, then store to variable `query`
    await query.answer()                         # 
    lang = query.data                            # Access the data
    context.user_data['language'] = lang
    logger.info("Language %s selected.", lang)
```

## Send a File
### Voice Recorded
The output of voice recording in the telegram app is in *.ogg* format, to grab this kind of file we can use `update.message.voice`:
```python
async def grab_the_voice(update: Update, context: ContextTypes.DEFAULT_TYPE) -> None:
    file_obj = update.message.voice
```

### Document
We can use `update.message.document` to detect user sent the documents.
```python
async def grab_the_file(update: Update, context: ContextTypes.DEFAULT_TYPE) -> None:
    file_obj = update.message.document
```

## Formatting Text
We can use formatting in text just like telegram has through markdown mode with `parse_mode="MARKDOWN"` when `.reply_text(...)`, `.edit_message_text(...)`, ...
```python
async def author(update: Update, context: ContextTypes.DEFAULT_TYPE) -> None:
    """ Display the author of the message """
    await update.message.reply_text(
        text="*Author*:\n"
             "↳ GitHub  : [karvanpy](https://github.com/karvanpy)\n"
             "↳ Telegram: @DensenBrad\n"
             "↳ Twitter : @DensenBrad\n\n"
             "***Contact me at @DensenBrad to request a feature or bug report***",
        parse_mode="MARKDOWN",
    )
```