# AI Chronicler

**Your AI writes a project diary every evening. Automatically. Without asking.**

This is the prompt and setup guide for an AI-powered daily chronicler — a system that observes your project activity each day and writes a narrative diary entry. Not a log. Not a status report. A story.

Built on [Claude](https://claude.ai) + [Cowork](https://claude.ai/cowork) by [@strugatskyl](https://github.com/strugatskyl).

---

## What It Does

Every evening at a time you set, the AI:

1. Reads your project's git log (what changed today)
2. Reads previous diary entries (for continuity and voice)
3. Writes a narrative entry — what happened, what it means, what was lost or found
4. Saves it to `docs/diary/YYYY-MM-DD.md`
5. Optionally commits to git

**It's not a changelog.** It's a diary. The AI notices things you skip — that silence is also an event, that a court date and a patent filing happened on the same day, that a system running without you is both a victory and a strange feeling.

## Example Entries

> *"This is not emptiness. This is what happens after a big idea is finally spoken aloud. It's out there now — on the page — waiting to see what you'll do with it next."*
> — April 7, 2026

> *"You get used to the system living without you. Like a child who ran across the room on his own for the first time."*
> — April 10, 2026

> *"A diary that writes itself for the sixth day in a row is no longer an experiment. It is a system habit."*
> — April 13, 2026

See the [examples/](examples/) folder for full entries.

---

## Setup (Claude Cowork)

### 1. Create a Scheduled Task

In Cowork, create a scheduled task with:

- **Name:** `daily-diary`  
- **Schedule:** Every day at your preferred time (e.g., `0 22 * * *` for 10 PM)
- **Prompt:** Copy from [`chronicler-prompt.md`](chronicler-prompt.md)

### 2. Configure the Prompt

Edit `chronicler-prompt.md` to match your project:

- Set your **repo path** (the root of your project)
- Set your **diary path** (where entries are saved, e.g., `docs/diary/`)
- Adjust the **style instructions** to match your voice

### 3. First Run

Run the task manually once to:
- Approve tool permissions (file access, git)
- Verify entries are saved to the correct location
- Check the style matches what you want

### 4. Let It Run

That's it. The chronicler writes every evening. You read when you want.

---

## Setup (Claude Code / CLI)

If you're using Claude Code instead of Cowork:

```bash
# Add to your crontab or task scheduler
claude --prompt "$(cat chronicler-prompt.md)" --allowedTools "Read,Write,Edit,Bash"
```

Or create a shell script:

```bash
#!/bin/bash
# chronicler.sh — run daily via cron
cd /path/to/your/project
claude --prompt "$(cat .claude/chronicler-prompt.md)" \
  --allowedTools "Read,Write,Edit,Bash" \
  --model haiku
```

Crontab entry:
```
0 22 * * * /path/to/chronicler.sh >> /var/log/chronicler.log 2>&1
```

---

## Setup (Any LLM / API)

The core idea works with any LLM that can read files and write output. The key ingredients:

1. **A prompt** that tells the AI to write narrative, not reports
2. **Access to git log** (or any activity source)
3. **Access to previous entries** (for continuity)
4. **A save location** (local file, cloud, database)

See [`chronicler-prompt.md`](chronicler-prompt.md) for the full prompt — adapt it to your stack.

---

## The Prompt

The full prompt is in [`chronicler-prompt.md`](chronicler-prompt.md). Key design decisions:

- **Narrative, not lists.** The prompt explicitly says "write like a diary, not a status report."
- **Read previous entries.** This gives the AI continuity — it references yesterday's themes, notices patterns across days.
- **Silence is content.** If nothing happened, the AI writes about *that*. Why. What it means. This is often the most interesting entry.
- **Don't overwrite.** If today's entry already exists, skip it.
- **Verify before finishing.** The AI must confirm the file exists on disk. No phantom saves.

---

## Customization

### Voice
Change the style instructions in the prompt. Options:
- **Narrative** (default): "Write like a diary of a human and their AI team"
- **Technical**: "Focus on architecture decisions and trade-offs"  
- **Personal**: "Focus on the person, their mood, their context"
- **Minimal**: "Three sentences max. Haiku-like."

### Sources
The default source is `git log`. You can add:
- Slack/Discord messages (via MCP)
- Calendar events
- Email summaries
- Task tracker updates

### Output
Default: Markdown files in `docs/diary/`. Alternatives:
- JSON (for programmatic access)
- HTML (for a web diary)
- Database entries (for search)

---

## Why This Works

I set up the chronicler and forgot about it for a week. Court dates, patent filings, kids. Not a single thought about the diary.

When I came back, there were eight entries waiting. The AI had been watching the project every evening — noticing what I couldn't see from inside. That silence was productive. That the system survived without me. That Friday at 3 PM is the only line in the calendar that can't move.

It's not a tool. It's a witness.

---

## FAQ

**What model should I use?**  
Haiku is enough for daily entries. Use Sonnet or Opus for weekly summaries or editorial passes.

**How much does it cost?**  
With Haiku on a daily schedule: ~$0.01-0.05/day depending on context size.

**Can I publish the entries?**  
Yes. That's what we do. See our [article about it](https://www.linkedin.com/in/strugatskyl/).

**What if nothing happened today?**  
That's some of the best content. The AI writes about why nothing happened, what it means, and what's waiting.

---

## Project

This chronicler was built as part of [AnzhelaZoloto](https://github.com/strugatskyl) — an AI co-authorship project by Leonid Strugatsky.

- Article: ["My AI Keeps a Project Diary"](https://www.linkedin.com/in/strugatskyl/)
- Quotes: [AI Chronicler Quotes Collection](examples/quotes.md)

---

## License

MIT. Use it, modify it, make it yours. If you build something cool with it, tell me.
