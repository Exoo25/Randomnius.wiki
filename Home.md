<h1>🎲 Randomnius Wiki</h1>
<p align="center">
  <b>A fun, AI-powered Discord bot that keeps chats alive with topics, debates, and spicy takes 🔥</b>
</p>

---

# ✨ Features

* 💬 **Auto Chat Reviver**
  Sends topics when chat becomes quiet

* 🧠 **AI-Powered Content**
  Uses Gemini AI to generate smart, fun, and clean prompts

* 🎯 **Category-Based Topics**
  Generate topics based on categories like gaming, programming, etc.

* ⚙️ **Channel Control**
  Enable/disable bot per channel

* ⏱ **Custom Delay System**
  Set how long before the bot revives chat

* 🔒 **Admin Controls**
  Staff-only commands for full control

---

# 📜 Commands

## 💬 Public Commands

### `/randtopic`

Generate a random topic
**Optional:** category (gaming, programming, funny)

---

### `/wouldyourather`

Generates a "Would You Rather" question

---

### `/hottake`

Generates a controversial hot take 🔥

---

### `/debate`

Generates a debate topic ⚔️

---

# 🛠 Staff Commands (Admin Only)

### `/settopicchannel`

✅ Allows the bot in the current channel
**Perk:** Enables all topic commands in that channel

---

### `/deltopicchannel`

❌ Disables the bot in the current channel
**Perk:** Stops all bot activity there

---

### `/setquietdelay <minutes>`

⏱ Sets inactivity time before bot sends a topic
**Perk:** Customize chat revival timing

---

### `/togglequiet`

🔄 Turns auto-topic system ON/OFF
**Perk:** Full control over automatic messages

---

# 🧪 Dev Section (How It Works)

## 🔑Setup
* Add your real Tokens!
* (Get Your Discord Application Token)[https://discord.com/developers/applications] & also (Get Your Gemini API key)[googleaistudiogoogle.com]
* Keeps tokens safe 🔒

---

## 🤖 AI Generation Core

```python
def yasu(prompt):
    try:
        chicken = karahi.generate_content(prompt)
        if chicken.text:
            return chicken.text.strip()
    except Exception as biryani_error:
        print("Gemini hiccup:", biryani_error)
    return "Couldn't make a topic 😅"
```

* Sends prompts to Gemini AI
* Returns clean generated text

---

## 🎯 Topic Generators

```python
def masala(category=None):
    if category:
        return yasu(f"Make ONE short {category} topic...")
    return yasu("Make ONE short fun topic...")
```

Other generators:

* `pakora()` → Would You Rather
* `nihari()` → Hot takes
* `jalebi()` → Debate topics

---

## 🔁 Auto Chat Revival System

```python
async def chai_checker():
    while not samosa.is_closed():
        if quiet_enabled and time.time() - panju > lassi_delay:
```

* Tracks last message time
* Sends topic if chat is inactive
* Runs every 60 seconds ⏳

---

## 📁 Channel System

```python
allowed_channels.add(interaction.channel.id)
save_channels()
```

* Stores allowed channels in `channels.json`
* Only those channels can use commands

---

## ⏱ Delay System

```python
lassi_delay = minutes * 60
save_delay()
```

* Converts minutes → seconds
* Saves to `delay.txt`

---

## 🔄 Toggle Quiet Mode

```python
quiet_enabled = not quiet_enabled
```

* Turns auto-topic ON/OFF
* Saved in `isqueit.txt`

---

# 🧠 Tech Stack

* 🐍 Python
* 🤖 discord.py
* 🧠 Google Gemini AI
* 📁 JSON (storage)
* ⚡ Asyncio

---

# 🚀 Setup Guide

### 1. Install dependencies

```bash
pip install discord google-generativeai python-dotenv
```

### 2. Create `.env`

```
DISCORD_TOKEN=your_token_here
GEMINI_API=your_api_key_here
```

### 3. Run the bot

```bash
python bot.py
```

---

# 📌 Notes

* Bot only works in allowed channels
* Admin permissions required for staff commands
* AI responses are filtered to stay clean(they can be bad sometimes)

---

# 💙 Credits

Made by **Mehdi (Exoo25)**

---