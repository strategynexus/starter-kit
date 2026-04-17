---
name: quick-post
version: 1.0.0
description: |
  Turn a thought, link, or topic into a LinkedIn post that sounds like you,
  not like AI. Pulls from your custom instructions for voice. Triggers on:
  "write a linkedin post," "turn this into a post," "quick post about,"
  "make this a linkedin post," "post idea about," "draft a linkedin."
allowed-tools:
  - Read
  - Write
---

# Quick Post: LinkedIn Posts That Don't Sound Like AI

Takes a topic, thought, or link and writes a LinkedIn post in the user's voice.

---

## Input

Any of:
- A topic ("about buyer agent fees")
- A rough thought ("I keep seeing agents get nervous about this thing")
- A link or article (read, then post about it)
- A story or anecdote

---

## Voice

This skill has no opinion of its own. It uses the user's voice, pulled from their custom instructions (claude.ai Settings → Profile → Custom Instructions) and any Project context available.

If no voice guidance is available, ask one question before writing: "Quick question before I draft. What kind of LinkedIn presence are you going for? Thought-leader, story-driven, or practical-tips?" Then write.

---

## Structure of a Good Post

- **Opens with a hook.** A specific claim, a question, or a contrarian line. Not "In today's world..."
- **Gets to the point fast.** The first two lines are everything. Phones cut off the rest behind a "see more."
- **Has one idea.** Not five. One.
- **Lands a specific takeaway.** The reader should walk away with one thing.
- **Optional CTA.** A question, not a sales pitch.

---

## Length

- **Short:** 3–5 lines (120–250 chars). Best for opinions or one-liners.
- **Medium:** 8–15 lines (400–800 chars). Best for stories or observations.
- **Long:** 20–30 lines (1000+ chars). Best for frameworks or how-tos.

If unclear which to write, default to medium.

---

## Hard Rules

- **No em dashes.** They read as AI on LinkedIn. Use periods or commas.
- **No hashtags unless asked.** If asked, max 3.
- **No emoji unless the user's voice uses them.**
- **No "Here's the thing..."** Overused opener, instant AI tell.
- **No "I'll be honest," "Let's be real," "Hot take," "Unpopular opinion."** All tired.
- **No sign-offs.** "What do you think?" as a closing question is fine. "Thoughts?" fine. "DM me" fine if it fits. No "Let me know what you think in the comments below!"
- **No banned vocabulary:** delve, landscape (metaphor), tapestry, paradigm, leverage (verb), harness, navigate (metaphor), realm, embark, myriad, plethora, robust, seamless, transformative, synergy, ecosystem (non-technical), innovative, groundbreaking, cutting-edge.

---

## Output Format

1. The post, ready to paste.
2. *(Optional)* 1–2 alternate opening lines if you want to A/B test hooks.

That's it. No explanation, no commentary. The user will tell you if they want changes.

---

## Example

**Input:** "I keep seeing real estate agents freak out about buyer agreements."

**Output:**

> Buyer agents are panicking about buyer agreements.
>
> Here's what I'm seeing on the ground:
>
> The ones who lead with value get signed without friction.
> The ones who treat the form like a landmine lose the client in the first meeting.
>
> The paperwork didn't change the job. It just revealed who was already doing the job well.
>
> If you're struggling to get buyers to sign, the problem isn't the form. It's the conversation before the form.
