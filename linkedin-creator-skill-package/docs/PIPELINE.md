# Pipeline Architecture — LinkedIn Creator Skill Package

## Data Flow

### Phase 1: Ideation Output Contract

linkedin-ideation returns to orchestrator:

```json
{
  "ideation_complete": true,
  "topic_count": 10,
  "topics": [
    {
      "rank": 1,
      "topic": "SaaS content attribution is broken",
      "angle": "56% of B2B teams can't tie content to pipeline — tracking pageviews instead of revenue",
      "post_type": "Opinion",
      "score": 8.7,
      "source_signal": "Forrester 2026 B2B Content ROI report",
      "pillar": "Content ROI & Attribution"
    },
    ...
  ]
}
```

### Phase 2: Calendar Assignment Contract

Orchestrator maps topics to slots:

```json
{
  "calendar": [
    {
      "slot": 1,
      "date": "2026-04-28",
      "day_label": "Monday W1",
      "required_post_type": "Opinion",
      "topic_rank": 1,
      "topic": "SaaS content attribution is broken",
      "angle": "...",
      "score": 8.7
    },
    ...
  ]
}
```

### Phase 3: Post Input Contract

Orchestrator passes to linkedin-post for each slot:

```json
{
  "topic": "SaaS content attribution is broken",
  "angle": "56% of B2B teams can't tie content to pipeline",
  "post_type": "Opinion",
  "score": 8.7,
  "calendar_slot": {
    "date": "2026-04-28",
    "day": "Monday W1"
  }
}
```

### Phase 3: Post Output Contract

linkedin-post returns:

```
POST 1 | 2026-04-28 | Opinion
Topic Score: 8.7

[full post text, plain, copy-paste ready]
```

---

## Failure Modes and Recovery

### Search returns thin results
- Condition: Fewer than 3 results for a content pillar
- Recovery: Use Sachin's own recent work/experiments as topic source
- Log: Note in Phase 5 delivery summary which topics came from memory vs search

### Topic score below threshold
- Condition: Scored topic < 6.0
- Recovery: Drop, pull next candidate from raw list, re-score if needed
- Log: Mention dropped topics in Phase 5 summary

### Post type mismatch
- Condition: Top topic is "Humor" but Monday W1 slot requires "Opinion"
- Recovery: Use second-ranked topic for that slot, assign humor topic to Thursday
- Rule: Never break calendar post-type balance for score optimization

### docx creation fails
- Condition: Python-docx or skill unavailable
- Recovery: Export all posts as `LinkedIn_Calendar_[dates].md`
- Inform user of fallback, offer to retry docx separately

---

## Skill File Locations (Package-Relative)

```
linkedin-creator-skill-package/
├── README.md                        # Overview and quick-start
├── docs/
│   └── PIPELINE.md                  # This file — architecture and contracts
├── linkedin-orchestrator/
│   └── SKILL.md                     # Master controller
├── linkedin-ideation/
│   └── SKILL.md                     # Research + scoring engine
└── linkedin-post/
    └── SKILL.md                     # Post writer
```

---

## Testing the Pipeline

To verify all three skills work together:

1. Invoke `linkedin-orchestrator`
2. Confirm Phase 1 produces a scored topic table (15 topics, sorted by score)
3. Confirm Phase 2 produces a 10-slot calendar table (all dates, post types filled)
4. Confirm Phase 3 produces 10 labeled posts (each with POST # | date | type header)
5. Confirm Phase 4 produces a .docx file with all 5 sections
6. Confirm Phase 5 delivers the file with a 4-point summary

If any phase fails, check the relevant sub-skill SKILL.md for the contract it expects.

---

## Extending the Pipeline

To add a new post type (e.g., "Case Study"):

1. Add it to `linkedin-ideation/SKILL.md` Step 2 under "Post type" options
2. Add execution rules to `linkedin-post/SKILL.md` under "The Body" section
3. Add it to `linkedin-orchestrator/SKILL.md` Phase 2 calendar pattern and Phase 3 execution guide

To change the calendar duration (e.g., 4 weeks instead of 2):

1. Update Phase 1 minimum topic count (currently 10, change to 20)
2. Update Phase 2 calendar structure table
3. Update document structure in Phase 4 (add Week 3 and Week 4 sections)
