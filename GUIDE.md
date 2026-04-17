# The Starter Kit: What Each Skill Does

Four skills. One sentence each, then a walkthrough. Read this once and you'll know which one to reach for.

---

## The 10-second version

| Skill | What it does |
|---|---|
| **writer** | Makes AI writing sound human. Or polishes your own writing without changing your voice. |
| **meeting-notes** | Turns messy meeting scribbles into clean minutes with action items. |
| **quick-post** | Turns a thought into a LinkedIn post in your voice. |
| **draft-reply** | Takes an email, writes a reply in your voice. |

Everything below is the longer version with examples.

---

## 1. writer

### What it does

Two modes, one skill.

**Humanize.** You paste AI-sounding text, you get a version that sounds like a human wrote it.

**Polish.** You paste something you wrote, you get it cleaned up without anyone changing your voice.

### When to use it

- You drafted something with ChatGPT or Claude and it reads like a robot → **humanize**
- You wrote something fast and want it tightened up → **polish**
- You're about to post or send anything important → run it through first

### How to trigger it

Just talk to Claude. No slash commands required.

- *"Humanize this:"* + paste the text
- *"Polish this:"* + paste the text
- *"Make this sound human"*
- *"Edit this but keep my voice"*

### Example: Humanize mode

**Before** (AI sludge):
> Our revolutionary platform leverages cutting-edge AI technology to seamlessly transform your business workflows and drive unprecedented growth in today's competitive landscape.

**After** (humanized):
> We built AI tools that do the busywork. Less of your week gets eaten by the same 10 tasks. That's the whole pitch.

### Pro tip

Set your custom instructions in Claude first (Settings → Profile). The skill uses your voice when it's available. Without custom instructions, it picks a neutral human tone and does its best to match your input.

---

## 2. meeting-notes

### What it does

Takes a pile of raw meeting material and gives you back clean minutes anyone on your team can read in 60 seconds.

### When to use it

- Right after a Zoom call, while it's fresh in your head
- After a 1:1 where you scribbled half-notes
- When you get a transcript from Otter, Fireflies, or Google Meet
- When someone sends a wall-of-text email that was really a meeting recap

### How to trigger it

- *"Turn these meeting notes into minutes:"* + paste
- *"Summarize this call:"* + paste the transcript
- *"Give me action items from this"*
- *"Recap this meeting"*

### What you get back

- **TL;DR:** one sentence on what actually happened
- **Decisions:** only things that were actually agreed on
- **Action Items:** who does what by when
- **Follow-ups:** open questions and things pushed to next time

### Example

**Input** (what you paste):
> alex: i think we should launch by end of month. lisa wasn't sure. john said push to mid-may so QA has time. agreed. alex will send the revised timeline. need to figure out pricing. marketing wants to know by friday.

**Output** (what you get):

> **TL;DR:** Launch pushed to mid-May to give QA runway. Pricing still undecided.
>
> **Decisions:**
> - Launch date moved from end-of-month to mid-May.
>
> **Action Items:**
> - Alex, send revised launch timeline, no deadline set.
> - Team, finalize pricing, by Friday (marketing needs it).
>
> **Follow-ups:**
> - Pricing model still open.

### Pro tip

The skill won't invent things. If the notes don't mention a deadline, it says "no deadline set." That's on purpose. It forces you to call out the holes instead of guessing.

---

## 3. quick-post

### What it does

You give it a thought, a link, or a topic. It gives you back a LinkedIn post written in your voice.

### When to use it

- You had an idea in the car or the shower, turn it into a post
- You read an article and want to share your take on it
- You closed a deal and want to post about it without sounding braggy
- You want to post more often but the blank page kills you

### How to trigger it

- *"Write a LinkedIn post about [topic]"*
- *"Turn this into a post:"* + paste thought, link, or quote
- *"Quick post about my last client meeting"*
- *"Draft a LinkedIn"*

### What you get back

The post, ready to paste into LinkedIn. Sometimes one or two alternate opening lines so you can A/B test the hook.

### Example

**Input** (what you say):
> I keep noticing real estate agents panic about buyer agreements.

**Output** (what you get):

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

### Pro tip

The skill has strong opinions about what not to do. No em dashes. No "Here's the thing..." openers. No "Let's be real" fake hot takes. No emoji unless your voice uses them. This is by design. These are all tells that the post came from AI.

---

## 4. draft-reply

### What it does

You paste an email. It gives you back a reply in your voice that addresses every point the sender made.

### When to use it

- You opened an email at 8am, closed it, told yourself "I'll reply later." It's now 4pm.
- A client asked three questions and you want to make sure you answer all three.
- You're a little annoyed at the email and your first draft would be too blunt.
- English isn't your first language and getting the tone right is hard.
- You just want to get through your inbox faster.

### How to trigger it

- *"Draft a reply to this:"* + paste the email
- *"Help me respond to this email"*
- *"Write back to this"*
- *"Reply to this thread"*

Optionally tell the skill your intent, like *"I want to say yes but push the call to next week"* or *"I need to politely decline."* It will write to that.

### What you get back

A ready-to-send draft. Sometimes an alt version if there are two reasonable tones to pick from.

### Example

**Input** (the email you got):
> Hey, following up on the proposal from last week. Did you get a chance to review? Also wanted to ask if you have any bandwidth to jump on a call Thursday or Friday. No rush, just want to keep things moving.

**Your intent** (optional): *"I'm behind on review, need to push the call to next week."*

**Output** (what you get):

> Hey [name],
>
> Thanks for the nudge. Still working through the proposal. I'll have notes back to you by end of week.
>
> On the call, Thursday and Friday are tight for me this week. Can we look at early next week instead? Monday or Tuesday afternoon both work on my side.
>
> Best,
> [your sign-off]

### Pro tip

The skill matches their tone and length. Formal email gets a formal reply. Casual gets casual. Two sentences in, two sentences out. It won't pad.

---

## How they work together

Most people start with one skill and gradually use the others. A common flow:

1. **draft-reply** handles your inbox in the morning.
2. **meeting-notes** cleans up your afternoon calls.
3. **quick-post** turns an idea from your day into a LinkedIn post.
4. **writer** polishes anything you wrote by hand before it goes public.

The whole point: your work, in your voice, in half the time.

---

## Voice personalization (worth doing once)

Three of the four skills (writer, quick-post, draft-reply) sound best when Claude knows your voice. Two minutes of setup:

1. Go to **claude.ai**
2. Click your **avatar** in the top right
3. **Settings** → **Profile**
4. Fill in:
   - **What should Claude call you?** Your first name.
   - **What do you do?** Your role and company in one sentence.
   - **What traits should Claude have?** Add a short voice guide. Example:
     > *Direct, warm, no corporate filler. I don't use the word "leverage." I never use em dashes. I write like I talk: short sentences, opinions, contractions are fine.*
5. **Save**.

Every skill in this kit now uses that voice.

---

## Still stuck?

- [SETUP.md](SETUP.md) for install help.
- Open an issue on the [repo](https://github.com/strategynexus/starter-kit/issues).
- Email hello@thestrategyninjas.com.
