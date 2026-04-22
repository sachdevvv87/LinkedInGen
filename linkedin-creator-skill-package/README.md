# LinkedIn Creator Skill Package

Three Claude skills that work as one integrated pipeline for Sachin Devmurari's LinkedIn content operation.

## Skills in This Package

```
linkedin-creator-skill-package/
├── linkedin-orchestrator/   — Master controller. Runs the full pipeline end-to-end.
├── linkedin-ideation/       — Research engine. Searches web, scores topics, returns ranked list.
└── linkedin-post/           — Post writer. Writes in Sachin's voice from a topic + angle.
```

## How They Work Together

```
User: "Plan my LinkedIn content"
        |
        v
[linkedin-orchestrator]
        |
        |-- Phase 1 --> [linkedin-ideation]
        |                  - 5+ web searches
        |                  - 15 raw topics
        |                  - Weighted scoring (R/T/E/U/A)
        |                  - Returns top 10 topics
        |
        |-- Phase 2 --> Calendar planning (orchestrator does this internally)
        |                  - Maps topics to Mon-Fri slots x 2 weeks
        |                  - Enforces post type balance
        |
        |-- Phase 3 --> [linkedin-post] x 10
        |                  - Writes each post in Sachin's voice
        |                  - Correct hook formula per post type
        |                  - No em dashes, no corporate language
        |
        |-- Phase 4 --> .docx compilation
        |                  - Cover + overview + all 10 posts + research summary
        |
        v
  LinkedIn_Calendar_[dates].docx
```

## When to Use Which Skill

| Goal | Skill to invoke |
|---|---|
| Full 2-week calendar, all posts, .docx output | `linkedin-orchestrator` |
| Just topic ideas + scored list, no posts | `linkedin-ideation` |
| Write 1 specific post from a known topic | `linkedin-post` |

## Installation

Copy all three skill folders into your Claude skills directory:

```
~/.claude/skills/
├── linkedin-orchestrator/SKILL.md
├── linkedin-ideation/SKILL.md
└── linkedin-post/SKILL.md
```

Or install as a plugin bundle if your Cowork setup supports it.

## Scoring Formula

linkedin-ideation uses this weighted formula for all topics:

```
Final Score = (R × 0.25) + (T × 0.20) + (E × 0.25) + (U × 0.15) + (A × 0.15)
```

Where:
- R = Relevance to Sachin's pillars (0-10)
- T = Trend strength right now (0-10)
- E = Engagement potential on LinkedIn (0-10)
- U = Uniqueness of angle (0-10)
- A = Audience fit for Sachin's followers (0-10)

Topics below 6.0 are dropped. Calendar only contains posts worth posting.

## Post Type Calendar Pattern

| Day | Week 1 | Week 2 |
|---|---|---|
| Monday | Opinion/Rant | B2B Value |
| Tuesday | B2B Value | Personal Story |
| Wednesday | Personal Story | Opinion/Rant |
| Thursday | Humor or Journey Update | B2B Value |
| Friday | B2B Value | Opinion/Rant |

## Hard Rules (Never Break)

- Hook = single punchy statement, never a question, always standalone
- No em dashes anywhere in any post
- No post starts with "I" as the first word
- 3-5 hashtags max
- Every post: one idea per paragraph, blank line between paragraphs
- No markdown, no bold, no headers inside post text
- Post length: 100-250 words typical, never over 300

## Voice Check

Before every post, ask: "Would Sachin say this to a CTO at a global tech conference?"

If it sounds like a press release or motivational poster — rewrite.
