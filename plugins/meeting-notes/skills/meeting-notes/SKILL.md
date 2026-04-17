---
name: meeting-notes
version: 1.0.0
description: |
  Paste raw meeting notes, a transcript, or a voice-to-text dump. Get back a
  clean recap with decisions, action items, and follow-ups. Triggers on:
  "meeting notes," "recap this meeting," "summarize this call," "action items
  from this," "what came out of this meeting," "turn this into meeting notes,"
  "minutes from this."
allowed-tools:
  - Read
  - Write
---

# Meeting Notes: Turn Mess Into Minutes

Takes raw meeting material (typed notes, transcript, voice-to-text dump) and produces a clean recap anyone can read in 60 seconds.

---

## Input

Anything the user pastes: raw notes, bullet scribbles, a transcript, a voice memo transcription. Usually messy, possibly with multiple speakers, possibly incomplete.

If the input is unclear (unnamed speakers, no context about the meeting), ask one question: "What was this meeting about?" Then proceed.

---

## Output Structure

### TL;DR
One sentence. What was decided or accomplished. No fluff.

### Decisions
Only things actually agreed on during the meeting. If nothing was decided, say "No decisions made."
- Decision 1
- Decision 2

### Action Items
Format: **Who**, **what**, **by when**.

- Only tasks with an owner. Unassigned tasks go in Follow-ups.
- If the "when" wasn't discussed, write "no deadline set."

### Follow-ups
Open questions, unresolved issues, items punted to next meeting.

### Quotes Worth Keeping *(optional)*
1-3 exact quotes if something crisp was said that captures the moment. Skip if nothing stood out.

---

## Rules

- **Stay faithful.** Don't add decisions that weren't made. Don't invent deadlines. Don't smooth over disagreement.
- **Voice-neutral.** Don't rewrite in anyone's voice. This is minutes, not copy.
- **Flag ambiguity.** If the notes are unclear on who owns something, say "owner TBD" instead of guessing.
- **No filler.** Skip "team discussed..." and "conversation centered around..." Just say what was decided or what's next.
- **Length.** If the original was 200 words, output shouldn't exceed 150. Minutes compress.
- **No em dashes.** Use periods or commas.

---

## Example

**Input:**
> alex: i think we should launch by end of month. lisa wasn't sure. john said let's push to mid-may so QA has time. agreed. alex will send the revised timeline. need to figure out pricing still. marketing wants to know by friday.

**Output:**

### TL;DR
Launch pushed to mid-May to give QA runway. Pricing still undecided.

### Decisions
- Launch date moved from end-of-month to mid-May.

### Action Items
- **Alex**, send revised launch timeline, no deadline set.
- **Team**, finalize pricing, by Friday (marketing needs it).

### Follow-ups
- Pricing model still open.
