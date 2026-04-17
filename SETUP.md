# Setup Guide: Strategy Ninjas Starter Kit

Three ways to install. Pick the one that matches how you're using Claude.

Looking for *what each skill does*? See **[GUIDE.md](GUIDE.md)**.

---

## Option 1: Claude Cowork (most people)

**You need:** Claude Desktop app + Pro or higher plan.

1. Open **Claude Desktop**.
2. Click the **Cowork** tab at the top.
3. Open **Plugins** (left sidebar or top menu, look for the puzzle piece icon).
4. Click **"Add Marketplace"** or the **+** button.
5. Paste this:
   ```
   strategynexus/starter-kit
   ```
6. Hit **Add**. The marketplace appears in your plugin list.
7. Click **Install** on each of the four skills:
   - writer
   - meeting-notes
   - quick-post
   - draft-reply
8. Done. Start a new conversation and try one:
   > "Humanize this: Our revolutionary platform leverages cutting-edge AI to seamlessly transform your workflow."

---

## Option 2: Claude Code (developers)

**You need:** Claude Code CLI installed. If you don't have it, run `npm install -g @anthropic-ai/claude-code` first.

1. Open your terminal.
2. Start Claude Code:
   ```bash
   claude
   ```
3. Add the marketplace:
   ```
   /plugin marketplace add strategynexus/starter-kit
   ```
4. Install each skill:
   ```
   /plugin install writer@strategy-ninjas-starter-kit
   /plugin install meeting-notes@strategy-ninjas-starter-kit
   /plugin install quick-post@strategy-ninjas-starter-kit
   /plugin install draft-reply@strategy-ninjas-starter-kit
   ```
5. Done. Try it:
   ```
   "Write a quick linkedin post about the shift to AI-augmented real estate teams."
   ```

---

## Option 3: Manual install (fallback)

Use this if the marketplace flow fails or you don't have Cowork/Code.

1. Download the latest release zip from the [Releases page](https://github.com/strategynexus/starter-kit/releases).
2. Unzip it.
3. Copy each `plugins/<skill-name>/skills/<skill-name>/` folder into your local skills directory:
   - **Mac:** `~/.claude/skills/`
   - **Windows:** `C:\Users\<you>\.claude\skills\`
4. Restart Claude.
5. The skills are now available.

---

## Turn on voice personalization (2 minutes)

Three of the four skills (writer, quick-post, draft-reply) sound best when Claude knows your voice. Full step-by-step in [GUIDE.md](GUIDE.md#voice-personalization-worth-doing-once). The short version:

1. Go to **claude.ai** → your **avatar** (top right) → **Settings** → **Profile**.
2. Fill in "What should Claude call you?", "What do you do?", and "What traits should Claude have?"
3. In traits, add a short voice guide (tone, phrases to avoid, phrases you use).
4. Save.

Every skill in this kit will now match that voice.

---

## Troubleshooting

**"Marketplace not found"**
- Check spelling: `strategynexus/starter-kit` (no `github.com/` prefix needed in Cowork or Code).
- Make sure you're signed in to Claude.

**"Plugin installed but not working"**
- Restart Claude Desktop or exit/re-enter Claude Code.
- Try starting a new conversation.

**"Output doesn't sound like me"**
- Fill in custom instructions (see voice personalization above).
- Tell Claude "that doesn't sound like me, try again" and it will adjust.

**Still stuck?**
- Open an issue at [github.com/strategynexus/starter-kit/issues](https://github.com/strategynexus/starter-kit/issues).
- Or email hello@thestrategyninjas.com.

---

## Update the kit

When we ship an update:

**Cowork:** click Plugins → your marketplace → **Update**.

**Code:**
```
/plugin marketplace update strategy-ninjas-starter-kit
```

**Manual:** re-download the zip and replace the folders.
