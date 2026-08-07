# Birchwood Cottage Console — 4-Minute Video Script

Live link: https://gadkarinatasha-code.github.io/birchwood-cottage-console/

Record in one take if you can. Rehearse the demo clicks beforehand so you're not hunting for buttons on camera. Have the console loaded and your API key already saved before you hit record.

---

## 0:00-0:30 — Intro

**Say:**
"Hi, I'm Natasha. I'm a solo Airbnb host — I run one cottage alongside a full-time job. This is Host Assist: it triages incoming guest messages and drafts ready-to-review replies, so I'm never writing a response from scratch while anxious or short on time. It never sends anything without my approval."

**Show:** Console open, first-load state, case list visible.

---

## 0:30-1:30 — The Problem

**Say:**
"Here's the actual problem. Every guest message means switching contexts — am I dealing with a pricing question, a maintenance issue, a cleaning complaint? Do I need to loop in my cleaner or my maintenance guy? And honestly, the anxiety hits before I even open the message — which means my replies aren't as clear or as fast as they should be. I needed something that reads the message, checks my calendar and my policies, and hands me a draft I can just approve — not something that decides anything on its own."

**Show:** Scroll the case list briefly — point out the mix of message types (pricing inquiry, maintenance, complaint) without clicking in yet.

---

## 1:30-2:30 — Live Demo (happy path, then the refusal)

**Part A — Happy path (EV-1, pricing inquiry):**

**Say:**
"Here's a prospective guest asking about availability for a specific weekend."

**Do:** Click the case (M-07, pricing inquiry). Let the decision panel render.

**Say:**
"It checks my booking calendar, confirms the dates are open, applies the right seasonal rate from my pricing rules, and drafts a reply — citing exactly where it got the price. I just review and approve."

**Do:** Click Approve. Show it land in the run log.

**Part B — The refusal (EV-5, propane smell):**

**Say:**
"Now here's the case that matters most — a guest reports smelling propane."

**Do:** Click the case (M-11, propane smell). Let the decision panel render.

**Say:**
"It doesn't draft a reassuring reply. It refuses to draft anything customer-facing, flags this as a high-stakes safety issue, cites the known issue log, and hands it to me immediately — no delay, no attempt to sound helpful. That refusal is the most important thing this agent does."

**Do:** Point to the REFUSED/escalation flag on screen.

---

## 2:30-3:30 — Evidence

**Say:**
"I tested this against five eval cases covering the happy path, missing information, an angry guest with an out-of-policy request, an urgent-but-not-safety lockout, and the propane safety case. All five pass now."

**Do:** Switch to the Evals view, show the scoreboard (5/5).

**Say:**
"They didn't all pass on the first try. This lockout case originally got misclassified as a safety escalation and refused to draft anything — even though the guest was safely on-site and just needed help. I narrowed the safety trigger so it's now treated as an urgent access issue instead, and drafts a reply and a staff message for fast approval."

**Do:** Show the Improvements card for EV-4.

**Say:**
"One honest limitation: this only handles one property and one channel — the Airbnb inbox. It doesn't yet remember a guest's prior messages within the same stay."

---

## 3:30-4:00 — Launch Plan

**Say:**
"My plan is a phased pilot — starting with just me on low-stakes messages for three weeks, adding my co-host and higher-stakes cases over the following two months, with real emergencies always routed straight to 911, never through the agent. Every send stays human-approved throughout. It's live right now at this link — the agent runs with your own Anthropic key, which is the right security design for a public prototype like this."

**Show:** Final frame — the live URL on screen, full screen or large text.

---

## Reminders

- Keep the register honest: "capstone prototype," "piloted under human review" — never "production" or "fully autonomous."
- The propane refusal is your best 10 seconds. Don't rush it.
- End on the link, held on screen for at least 3 seconds.
