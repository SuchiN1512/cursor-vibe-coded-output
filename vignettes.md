# Multi-Agent Design Patterns for Fostering Belonging — Source Material

Source: Suchismita Naik, PhD dissertation (Purdue, 2026), "Multi-Agent Design
Patterns for Fostering Sense of Belonging in Online Communities."

Use this file to build an interactive, Discord-style prototype that walks a
viewer through each of the four primary agent patterns as a step-by-step
scenario (vignette). The community context is a large BTS / ARMY Discord server
(~15,000 members, 8 volunteer moderators).

---

## Design principles (must be visible in every agent interaction)

1. **Support, don't displace.** Agents reduce friction, amplify signals, and
   protect conditions for connection — they never replace the human
   relationships, creative acts, or mutual care that produce belonging.
2. **Private and consent-first.** Outreach happens privately (DMs); members are
   never obligated to respond. Provide "no response needed" / "I'm okay" exits.
3. **Amplify, never generate (in fandoms).** For creative work, the agent boosts
   the signal of human-made content; it does not create the content.
4. **Human-in-the-loop.** For moderation, the agent supplies evidence and
   recommendations to human moderators; it never enforces autonomously.
5. **Transparency.** Each agent card should show a short note: what signal/data
   it used, and why the member is seeing this.
6. **Bias awareness.** Detection includes a bias check so flags don't
   disproportionately target non-native speakers or marginalized members.

---

## The four primary patterns

### Pattern 1 — Newcomer Bridge Agent
**Theme:** Lowering barriers to participation. **Accent color:** green.

**Belonging challenge.** Newcomers must learn norms, references, and who to ask
— but asking basic questions exposes their newcomer status and creates social
vulnerability.

**Core behavior.** Four coordinated sub-agents:
- **User Proxy Agent** — opens a private chat to learn the newcomer's goals,
  interests, and comfort level, so onboarding is tailored not generic.
- **Knowledge Curator** — retrieves the most relevant community knowledge
  (canonical posts, pinned threads, wikis) plus members who volunteered to mentor.
- **Guide Writer** — synthesizes it into a personalized "starter pack" with
  channel routing.
- **Contribution Coach** — points the newcomer to one low-stakes way to
  participate (it does NOT write the post for them).

**Key risk.** Pre-empting the welcome question can remove the moment of human
contact that produces belonging. Bridge to people, not just content.

---

### Pattern 2 — Support Companion Agent
**Theme:** Providing emotional and social support. **Accent color:** purple/lavender.

**Belonging challenge.** Members carry real emotional weight but hesitate to
disclose struggles publicly because of the social cost.

**Core behavior.** Low-pressure, dignity-preserving care: gentle private
check-ins, reflective prompts, optional routing to community resources. Notices
engagement-pattern changes (withdrawal, tone shifts) — NOT message content.
Consent-based escalation ("Would you like help finding a peer or resource?").
Never therapy. Can invoke a **Vulnerability-Safe Circle** for small trusted
groups / layered participation (reading without posting is participating too).

**Key risk.** Subtle care can feel like surveillance; false positives erode
trust fast. Autonomy is a precondition for belonging — support is offered,
never imposed.

---

### Pattern 3 — Creative Signal Booster Agent
**Theme:** Facilitating expression and collective sense-making. **Accent color:** orange/peach.

**Belonging challenge.** Creative work builds belonging but gets drowned out or
under-recognized.

**Core behavior.** Helps members share and be seen in community-native formats:
captioning, translation, alt-text (on by default), hashtag suggestions, and
**targeted amplification** to members likely to appreciate the work. In fandoms
it BOOSTS signal and never generates the creative content (belonging depends on
knowing a real person made it). In communities of practice it may take a more
generative role (e.g., turning dense text into an infographic), calibrated to
the community's authorship norms.

**Key risk.** Can homogenize style, reinforce popularity hierarchies, or shift
motivation from intrinsic expression to algorithmic validation.

---

### Pattern 4 — Boundary & Integrity Agent
**Theme:** Protecting community integrity (cross-cutting). **Accent color:** red.

**Belonging challenge.** Belonging needs protection from harassment, scams,
brigading, and coercion — without making the space feel surveilled.

**Core behavior.** Quiet boundary work via sub-agents:
- **Detector Agent** — spots coordinated patterns across thousands of messages.
- **Threat Intelligence Agent** — compiles a structured evidence brief for the
  mod team (accounts, timing, message-similarity, the rule violated, precedent).
- **Bias Check** — flags cases needing individual human review so detection
  isn't based on linguistic style.
- **Explainer / Writer** — drafts a behavior-focused (not blame-focused) notice
  and a community advisory framed as care, never spectacle.
It supports human moderators; it never acts autonomously. It learns from mod
decisions (a feedback loop) so its boundaries evolve with the community.

**Key risk.** False positives disproportionately hit non-native speakers;
visible surveillance chills participation.

---

## The vignettes (use these as the step-by-step prototype flows)

Each step is one entry in the chat log. Types: **SYSTEM** (centered narration),
**MEMBER** (avatar + name + message), **AGENT** (colored card, "AGENT" badge,
sub-agent name, optional options/evidence/attachment/transparency note).

### Vignette 1 — "Finding her way in" (Newcomer Bridge Agent)
Character: **Jane**, 22, new to BTS, uses a wheelchair. Channel: a DM with the agent.

1. SYSTEM — Jane joins her first large ARMY Discord: dozens of channels, years
   of inside jokes, norms she doesn't know.
2. MEMBER (Jane) — hesitates; worried a basic question will mark her as an outsider.
3. AGENT (User Proxy) — private welcome: "I can help you find your way around.
   What brought you here, and what are you most interested in?" Transparency note:
   private so she controls when her identity becomes visible.
4. MEMBER (Jane) — loves lyrics about resilience, wants to attend a concert, has
   accessibility needs (wheelchair).
5. AGENT (Knowledge Curator) — finds: pinned venue-accessibility thread, lyric
   channel, and two volunteer mentors who shared their own accessibility
   experiences. (Show as a small evidence list.)
6. AGENT (Guide Writer) — delivers a personal "starter pack" (attachment: channel
   map, accessibility thread, fan-art credit norms, ticket-exchange norms, intro
   to 2 mentors).
7. AGENT (Contribution Coach) — suggests one low-stakes thread ("which BTS song
   first resonated with you?"). Note: it points to the moment; it doesn't write
   the reply.
8. SYSTEM — Two weeks later: Jane has posted in three threads, connected with a
   mentor, and shares her own accessibility tips. The agent removed barriers; the
   belonging was human.

### Vignette 2 (part 1) — "Quiet Comfort" (Support Companion Agent)
Character: **Mina**, 38, nurse, mother of two, 3-year member. Channel: lyric-analysis / DM.

1. SYSTEM — Mina faced a personal loss. She keeps a surface presence but stopped
   joining army-moms, stopped posting art, and her lyric replies went flat. She
   told no one.
2. AGENT (Support Companion) — gentle private check-in: "I noticed you've been
   quieter lately. No need to share anything. The community is here if you need it.
   Would any of these help?" Options: [comfort & healing playlist] [peer-support
   channel] [I'm okay, thanks ✓]. Note: signal used is engagement-pattern change
   only (opted in), not message content.
3. SYSTEM — Mina taps the playlist and nothing else. The agent does not push.
4. MEMBER (Mina) — weeks later, quietly opens the peer-support channel; reads
   without posting.
5. AGENT (Vulnerability-Safe Circle) — "You can just read here as long as you
   like. Post only if and when you want." Note: layered participation; exit
   without owing an explanation.
6. MEMBER (Mina) — posts: "Going through a loss. The music helps. Grateful for
   this space."
7. MEMBER (army-moms) — responds with "me too 🫂 / here for you / whenever you're ready."
8. SYSTEM — A private, consent-first pathway brought her back at her own pace,
   without the cost of public disclosure.

### Vignette 2 (part 2) — "Visible Art" (Creative Signal Booster Agent)
Same Mina. Channel: fan-art-gallery.

1. SYSTEM — As she re-engages, Mina channels grief into digital art: a series
   inspired by "00:00 (Zero O'Clock)" — midnight as a threshold between grief and
   renewal. She posts the first piece with a short English caption.
2. MEMBER (Mina) — posts the artwork (attachment) with caption.
3. AGENT (Creative Signal Booster) — "I won't change your art or write for you,
   but I can help it travel." Options: [bilingual caption KO/ES] [suggest hashtags]
   [add alt-text — on by default].
4. AGENT (Creative Signal Booster) — surfaces the piece to members who engaged
   with "00:00"-themed work before. Evidence: boost type = amplify not generate;
   audience = prior engagers; authorship = 100% human. Note: in fandoms belonging
   depends on a real person having made it.
5. MEMBER (community) — "this made me cry / sharing with credit? / the lighting 😭".
6. MEMBER (army-mom, DM) — "I've been going through something similar. Your art
   said it for me. Thank you."
7. SYSTEM — Companion + Booster ran in sequence: private re-entry, then amplified
   expression. The creative act became a bridge back into connection.

### Vignette 3 — "Protecting the space" (Boundary & Integrity Agent)
Channel: mod-only (private). 15k members, 8 volunteer mods, surge before a tour announcement.

1. SYSTEM — A wave of fraudulent ticket-resale accounts that joined in the last
   48 hours, coordinated, hard to spot at scale.
2. AGENT (Detector) — flag: detected coordinated activity. Evidence: 17 accounts
   created in a narrow window; near-identical ticket posts across channels; DMs to
   members seeking tickets.
3. AGENT (Threat Intelligence) — delivers a structured evidence brief to mod-only
   (attachment: accounts, timing pattern, message-similarity scores, the rule
   violated = no unauthorized resale, precedent from a similar incident 6 months ago).
   Note: not acting on its own.
4. AGENT (Bias Check) — "3 of 17 accounts use non-English language patterns.
   Review individually; base flags on behavior (timing, templates, DM escalation),
   not linguistic style." Show as a distinct bias-check callout.
5. MEMBER (Mod team) — "Reviewed. Removing 14 unambiguous, flagging 3 for observation."
6. AGENT (Explainer / Writer) — drafts (for mods to edit): a behavior-focused
   private notice (no blame) + a community advisory framed as care ("how to
   exchange tickets safely"), no named accounts, no spectacle.
7. SYSTEM — Follow-up: the agent privately warns the 12 members who got scam DMs,
   and updates its detection from the mods' judgment (a learning loop). Order:
   evidence first, human judgment second, community-framed response last.

---

## Build instructions for the prototype

- One self-contained `index.html` (inline CSS + vanilla JS, no frameworks, no build).
- Discord-style UI: left server/channel rail, main chat panel with a channel header.
- Four tabs (one per pattern) using the accent colors above.
- "Next step →" reveals the next entry; "Restart" resets the active scenario.
- Agent cards: colored left border, "AGENT" badge, sub-agent name, body, and the
  optional options / evidence list / attachment / transparency note.
- Dark Discord-like palette; make it feel like a real product mock.
- Build the Newcomer Bridge tab fully first, then stop for review.
