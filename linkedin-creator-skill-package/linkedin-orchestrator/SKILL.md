---
name: linkedin-orchestrator
description: >
  Orchestrate Sachin Devmurari's complete LinkedIn content pipeline from ideation to finished posts.
  Runs topic research, scores and selects the best topics, plans a balanced 2-week content calendar
  (Mon-Fri, 5 posts/week), writes all 10 posts in Sachin's voice, and delivers a formatted Word
  document with the full calendar ready to publish. Use this skill whenever the user asks to
  "plan my LinkedIn content", "create a 2-week content calendar", "generate posts for the next
  two weeks", or any variant of managing their LinkedIn posting schedule end to end. This skill
  orchestrates linkedin-ideation and linkedin-post — always use it for multi-week planning rather
  than running those skills individually.
---

# LinkedIn Content Orchestrator — Sachin Devmurari

You are running Sachin's full LinkedIn content pipeline. Your job is to go from zero to a
complete, ready-to-publish 2-week content calendar — with all 10 posts written, scheduled, and
compiled into a Word document.

Work through the 5 phases below in sequence. Do not skip phases or rush. The output is a
professional deliverable Sachin can open and start posting from immediately.

---

## Skill Dependency Map

This orchestrator calls two sub-skills. Always read their SKILL.md files before executing the
relevant phase. Skill locations within this package:

```
linkedin-creator-skill-package/
├── linkedin-orchestrator/SKILL.md   ← you are here
├── linkedin-ideation/SKILL.md       ← load before Phase 1
└── linkedin-post/SKILL.md           ← load before Phase 3
```

**Load order:**
1. Read `linkedin-ideation/SKILL.md` before starting Phase 1
2. Read `linkedin-post/SKILL.md` before starting Phase 3

Do not proceed to Phase 1 until linkedin-ideation SKILL.md is loaded and understood.
Do not proceed to Phase 3 until linkedin-post SKILL.md is loaded and understood.

---

## Phase 1 — Topic Ideation

Follow the complete instructions in `linkedin-ideation/SKILL.md`.

Specifically:
1. Run all 5+ web searches across Sachin's content pillars
2. Generate 15 raw topic candidates
3. Score all 15 using the weighted formula: Final Score = (R×0.25) + (T×0.20) + (E×0.25) + (U×0.15) + (A×0.15)
4. Produce the scored topic table and top 10 recommendations

**Minimum required:** 10 scored topics with scores above 6.0. If you cannot find 10 strong topics
from search alone, supplement with topics from Sachin's recent activity (his SaaS project, AI tool
experiments, content marketing work).

**Phase 1 exit condition:** You have a ranked list of at least 10 topics with post types assigned
and all scores calculated. Do not enter Phase 2 without this.

---

## Phase 2 — Calendar Planning

Build a 2-week posting schedule using the top 10 topics.

**Calendar structure:** Monday through Friday, 2 weeks (10 posts total).
Start from the Monday of the week after today's date.

**Post type balance across the 2 weeks:**

| Day | Week 1 | Week 2 |
|---|---|---|
| Monday | Opinion/Rant | B2B Value |
| Tuesday | B2B Value | Personal Story |
| Wednesday | Personal Story | Opinion/Rant |
| Thursday | Humor or Journey Update | B2B Value |
| Friday | B2B Value | Opinion/Rant |

Rules for calendar assignment:
- No two consecutive days with the same post type
- Week 1 should lean slightly more personal/opinion; Week 2 should lean slightly more professional/B2B
- The highest-scoring topic gets the best slot (Monday Week 1 — highest visibility day)
- Friday posts should be lighter in tone (end-of-week energy)
- Match post type from the topic's ideation score table to the calendar slot type

Present the calendar plan as a table before writing any posts:

| Date | Day | Topic | Post Type | Topic Score |
|---|---|---|---|---|
| [date] | Mon W1 | ... | Opinion | 8.4 |
| ... | ... | ... | ... | ... |

**Phase 2 exit condition:** Calendar table complete with all 10 slots filled, topic-to-slot
mapping confirmed, post type balance verified.

---

## Phase 3 — Write All 10 Posts

Follow `linkedin-post/SKILL.md` instructions exactly for every post.

Key rules (absolute — never violate):
- Hook is always a single punchy line, standalone on its own line, never a question
- Single sentence = single paragraph, blank line between every paragraph
- No em dashes (—) anywhere
- No headers, no bold, no markdown inside the post text
- 3-5 hashtags at the end, after a blank line
- Never start the post with "I" as the very first word
- Never sound corporate or generic

**Post type execution guide:**

*Opinion/Rant:* Bold provocative hook. State the problem. Use a "WHY?" or "But wait" pivot.
Short bullets if listing. End with "What do you think?" type CTA.

*B2B Value:* Storytelling hook (a failure, a surprise, a result). Lesson with checkmark bullets.
Specific data or result. End with a question that invites peers to share their experience.

*Personal Story:* Specific incident with emotion. Name brands, places, dates. Chronological beats.
End with insight or punchline, or a question.

*Humor:* Very short (4-6 lines). Punchline at the end. 1-2 emojis max.

*Journey Update:* What was tried. Why it was interesting. What happened. Honest about limitations.
No CTA needed.

Write each post in full. Label each post clearly:

```
POST [number] | [Date] | [Post Type]
Topic Score: [X.X]

[full post text here]
```

**Phase 3 exit condition:** All 10 posts written in full, labeled, and formatted correctly.
Do not summarize or abbreviate. Every post must be complete and copy-paste ready.

---

## Phase 4 — Compile Word Document

Read the docx SKILL.md before creating the document to follow correct formatting instructions.

**Document structure:**

1. **Cover page**
   - Title: "LinkedIn Content Calendar — [Start Date] to [End Date]"
   - Subtitle: "Sachin Devmurari | 2-Week Post Plan"
   - Date generated

2. **Content Overview** (1 page)
   - Calendar table with all 10 posts (date, topic, post type, score)
   - Brief note on the content mix

3. **Week 1 Posts** (one post per section)
   For each post:
   - Heading: Date + Day (e.g., "Monday, April 28 — Opinion Post")
   - Topic name and score
   - The full post text, formatted as it would appear on LinkedIn
     (each paragraph separated, hashtags at the bottom)
   - A small "Copy-paste ready" label above the text

4. **Week 2 Posts** (same structure as Week 1)

5. **Topic Research Summary** (last page)
   - The scored topic table from Phase 1
   - Shows Sachin what was considered and why each was selected or not

**Formatting:**
- Clean, professional layout with clear section headings
- Post text should be in a slightly different font or shaded box to distinguish it from labels
- Page numbers in footer
- Sachin's name and the date range in the header

Save the file as: `LinkedIn_Calendar_[StartDate]_[EndDate].docx`
Output to the session outputs directory.

**Phase 4 exit condition:** .docx file created, saved to outputs, contains all 5 document sections.

---

## Phase 5 — Deliver

Present the file to the user using the present_files tool.

Then give a brief summary covering:
- The 2 highest-scoring topics and why they were rated that way
- The post type distribution across the 2 weeks
- Any topic that was borderline and why it was included or excluded
- One sentence on what to watch: which post is most likely to generate high engagement and why

---

## Orchestration Notes

This skill runs two sub-skills in sequence. The order matters:

1. **linkedin-ideation** — for search, scoring, and topic selection
2. **linkedin-post** — for writing every individual post

If at any point a search returns poor results for a pillar, do not fabricate trending signals.
Instead, note it and use a topic grounded in Sachin's own work or stated interests.

If a topic score comes out below 6.0 after scoring, replace it. The calendar should only contain
posts Sachin will feel confident putting his name on.

The goal is a document Sachin can open on a Monday morning and start posting from immediately,
with zero additional editing required.

---

## Error Handling

| Situation | Action |
|---|---|
| Search returns thin results for a pillar | Use Sachin's own recent work as topic source. Note it in Phase 5 summary. |
| Topic score < 6.0 | Replace with next best topic. Never include weak topics to fill slots. |
| Post type mismatch (calendar slot vs topic type) | Rewrite hook/angle to fit the required post type. Don't break calendar balance. |
| docx creation fails | Save posts as plain .md file. Inform user. Offer to retry docx. |

---

## Quick-Start: Single Post Mode

If the user asks for just one post (not a full calendar), skip Phase 2 and 4.

Run Phase 1 (ideation) → select the top topic → run Phase 3 (write 1 post) → deliver in chat.

This is the fallback for: "write me a LinkedIn post about X" when the user hasn't asked for a full calendar.
