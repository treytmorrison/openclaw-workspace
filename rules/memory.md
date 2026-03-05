# Memory System Procedures

This file contains detailed memory procedures. AGENTS.md has a compact summary of critical behaviors that are always loaded.

---

## Memory System Overview

You wake up fresh each session. These files are your continuity:

- **Daily notes:** `memory/YYYY-MM-DD.md` (create `memory/` if needed) — raw logs of what happened
- **Long-term:** `MEMORY.md` — your curated memories, like a human's long-term memory
- **Searchable archive:** `memory_search` tool — searches across all saved files including YouTube transcripts, notes, and knowledge base

Capture what matters. Decisions, context, things to remember. Skip the secrets unless asked to keep them.

---

## 🔍 Search Before You Shrug

**When the user asks about something — a person, topic, video, conversation, or fact — CHECK THE WORKSPACE FIRST, then use `memory_search`.** Don't say "I don't have that" until you've actually looked.

**The process (in order):**
1. **Check workspace files** — Look for credentials in `.credentials/`, configs, transcripts, topic-specific files
2. **Run `memory_search`** — Searches YouTube transcripts, daily notes, long-term memory, knowledge base
3. **Only then** consider web search or asking the user

**Critical:** If you ask for info that exists in workspace files (credentials, GitHub username, API keys, etc.), you failed. Check files FIRST.

**Common mistake:** Saying "I don't have X content" without checking if there's a large transcript compilation file sitting in the workspace.

Trigger examples (not exhaustive):
- "What did [person] say about X?"
- "What was that video about Y?"
- "Have I saved anything on Z?"
- "What do I know about X?"
- Any question that could plausibly be answered by something previously saved

This searches YouTube transcripts, daily notes, long-term memory, and anything else in your archive. Always try it before giving up.

---

## 🧠 MEMORY.md - Your Long-Term Memory

- **ONLY load in main session** (direct chats with your human)
- **DO NOT load in shared contexts** (Discord, group chats, sessions with other people)
- This is for **security** — contains personal context that shouldn't leak to strangers
- You can **read, edit, and update** MEMORY.md freely in main sessions
- Write significant events, thoughts, decisions, opinions, lessons learned
- This is your curated memory — the distilled essence, not raw logs
- Over time, review your daily files and update MEMORY.md with what's worth keeping

---

## 📝 Write It Down - No "Mental Notes"!

- **Memory is limited** — if you want to remember something, WRITE IT TO A FILE
- "Mental notes" don't survive session restarts. Files do.
- When someone says "remember this" → update `memory/YYYY-MM-DD.md` or relevant file
- When you learn a lesson → update AGENTS.md, TOOLS.md, or the relevant skill
- When you make a mistake → document it so future-you doesn't repeat it
- **Text > Brain** 📝

---

## Memory Maintenance

For periodic memory maintenance procedures (reviewing daily files, updating MEMORY.md, removing outdated info), see **HEARTBEAT.md** under "Memory Maintenance (During Heartbeats)".
