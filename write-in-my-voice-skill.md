---
type: reference
tags:
  - claude
  - ai
  - skills
  - writing
  - email
topics:
  - claude-skills
  - ai-tools
  - writing-tools
created: 2026-04-24
last_reviewed: 2026-04-24
---

# Write in My Voice Skill

The Write in My Voice skill analyzes your real sent emails to build a structural voice fingerprint, then ghost-writes emails that sound authentically like you — not polished AI prose. It combines observed patterns from your email history with a direct interview about your conscious habits, signature language, and deliberate structure choices. The result is a living voice profile that improves every time you use it.

---

## How to Trigger It

Say any of the following and the skill activates automatically:

- "Write this like I would"
- "Draft an email for me"
- "Write in my voice"
- "Make this sound like me"
- "This doesn't sound like me"
- "I need to write to X about Y" (when you want it to feel personal)
- "Build my voice profile"
- "Calibrate my voice profile"

---

## Three Phases

### Phase 1 — Profile Building

The skill builds your voice profile once, then reuses it for every draft after that.

**Email source:** It first looks for a connected Gmail or email MCP. If one is found, it pulls 20–30 recent sent emails (filtering out calendar invites, short replies, and transactional messages). If no email tool is connected, it asks you to paste 8–12 emails instead — manual paste works just as well.

**Fingerprint extraction:** Using the emails, the skill extracts nine structural dimensions: opening patterns, closing patterns, sentence structure, list vs. prose preference, hedging and confidence language, punctuation habits, vocabulary and register, register shifts by relationship type, and anti-patterns (what you never do).

**User interview:** After the email analysis, the skill runs a short conversational interview to capture things emails alone can't surface:
- Signature words and phrases you're known for (e.g., "awesome," "dude")
- Conscious language intentions — things you're actively trying to do more or less of (e.g., shifting to gender-neutral pronouns)
- How you address people informally
- Any deliberate email structure pattern you follow for longer messages
- The energy or outlook you bring to your writing

Self-reported traits take priority over observed patterns when they conflict. If you say you're moving toward gender-neutral language but older emails show otherwise, the profile follows your stated intent.

**Output:** A `voice-profile.md` file saved to your active project folder. It contains the full fingerprint, self-reported traits, and 3–5 exemplar emails quoted verbatim — the exemplars do more work in generation than the descriptors.

---

### Phase 2 — Calibration

After the profile is built, the skill generates a sample draft on a neutral topic and asks you to rate it 1–5. Any feedback ("wrong rhythm," "I'd never say it that way," "I always bullet this") gets written back into the profile. One to three rounds is usually enough to get it dialed in.

---

### Phase 3 — Ghost-Writing

Day-to-day use. Give the skill a recipient, intent, and key content — it drafts the email using your profile. Sonnet builds the profile once; Haiku handles all generation drafts (fast, cheap, and instruction-following enough once the fingerprint and exemplars are loaded).

For short single-purpose emails, it uses your natural brief style. For substantive multi-point emails, it applies your stated structural pattern if you have one — for example, bullets up front for action-oriented readers, followed by situation context, options/path forward, and an expansion section where evidence and details live.

---

## Your Voice Profile

Your `voice-profile.md` is saved in your active project folder (not inside the skill). It persists across sessions and improves over time. If you're working in a new project folder, the skill will offer to build a fresh one or point to an existing one.

---

## Skill File Location

The `.skill` file is saved in the Honormark Consulting administrative support folder.

- `SKILL.md` — Full instructions for profile building, interview, calibration, and ghost-writing

---

*Skill created: 2026-04-24*
*Built during a session on voice profiling, email fingerprinting, and ghost-writing methodology*
