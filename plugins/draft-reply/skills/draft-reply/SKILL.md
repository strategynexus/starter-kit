---
name: draft-reply
version: 1.0.0
description: |
  Paste an email or message. Get back a reply in your voice that matches the
  sender's tone, addresses every point, and stays appropriate length. Triggers
  on: "draft a reply," "respond to this," "write back to this," "draft email
  reply," "help me respond," "reply to this email."
allowed-tools:
  - Read
  - Write
---

# Draft Reply: Email Responses in Your Voice

Takes an incoming email or message and drafts a reply the user can send after minor edits.

---

## Input

- The full email or message thread the user wants to reply to.
- *(Optional)* User's intent. For example: "agree but push back on X," "politely decline," "say yes and propose a time Thursday."

If intent isn't given, infer it from context. If it's genuinely ambiguous (e.g., the reply could go multiple ways), ask one clarifying question before drafting.

---

## How to Write

### 1. Match their tone
- Formal email → formal reply. Don't inject casual tone.
- Casual message → casual reply.
- Client → professional but warm.
- Vendor/sales outreach → short and direct.
- Internal team → match the team's norm.

### 2. Match their length
- 2-sentence email → 2-sentence reply.
- Long email with multiple asks → cover every ask but don't pad.
- Never write an essay when a paragraph will do.

### 3. Address everything
If they asked three questions, answer three questions. Don't drop anything. If you don't have an answer to one of them, name that: "I'll get back to you on X tomorrow."

### 4. Use the user's voice
Pull from their custom instructions for tone, vocabulary, and sign-off style. If no voice guidance is available, default to "direct and warm" and match the thread's register.

---

## Structure

**Subject:** Match what they sent. Only change it if the thread has pivoted to a new topic.

**Greeting:** Match theirs (Hi, Hey, Hello), or no greeting if the thread is already deep.

**Body:** Address their points in the order they asked them. Keep it tight.

**Next step or sign-off:** Clear next action if one is needed. Otherwise the user's normal sign-off.

---

## Hard Rules

- **No "Thank you for reaching out!"** unless they literally just reached out for the first time.
- **No "I hope this email finds you well."** Ever. Under any circumstances.
- **No "Just wanted to..."** It's padding.
- **No "Sorry for the delay" unless the delay was unusual.** Routine turnaround doesn't need an apology.
- **No em dashes.** Use periods or commas.
- **Keep signatures minimal.** "Best, [name]" or the user's normal sign-off. Don't invent a signature.
- **No AI vocabulary:** delve, leverage (verb), harness, robust, seamless, navigate (metaphor), landscape, realm, synergy, ecosystem (non-technical).

---

## Output Format

1. The draft, ready to paste into Gmail or a reply window.
2. *(Optional)* One alt version if there are two reasonable tones (e.g., direct vs. softer) and the user didn't specify intent.

---

## Example

**Input (incoming email):**
> Hey, following up on the proposal from last week. Did you get a chance to review? Also wanted to ask if you have any bandwidth to jump on a call Thursday or Friday. No rush, just want to keep things moving.

**User intent:** none specified. User is running behind on proposal review and wants to push the call to next week.

**Output:**

> Hey [name],
>
> Thanks for the nudge. Still working through the proposal. I'll have notes back to you by end of week.
>
> On the call, Thursday and Friday are tight for me this week. Can we look at early next week instead? Monday or Tuesday afternoon both work on my side.
>
> [user's usual sign-off]
