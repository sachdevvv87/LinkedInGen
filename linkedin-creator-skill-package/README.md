# LinkedIn Creator Skill Package

A three-skill Claude AI pipeline for end-to-end LinkedIn content creation — from topic research to finished posts to a copy-paste-ready Word document.

Built for **Sachin Devmurari's** content workflow. Works with Claude's Cowork mode and Claude Code CLI.

---

## What's Inside

```
linkedin-creator-skill-package/
├── README.md                          ← you are here
├── docs/
│   └── PIPELINE.md                    ← data contracts + architecture
├── linkedin-orchestrator/
│   └── SKILL.md                       ← master controller (runs full pipeline)
├── linkedin-ideation/
│   └── SKILL.md                       ← web research + topic scoring engine
└── linkedin-post/
    └── SKILL.md                       ← post writer (Sachin's voice)
```

### The Three Skills

| Skill | Role | Use it when... |
|---|---|---|
| `linkedin-orchestrator` | Master controller. Runs ideation → calendar → all 10 posts → .docx | You want a full 2-week content calendar |
| `linkedin-ideation` | Searches web, scores 15 topics, returns ranked top 10 | You want topic ideas only, no posts yet |
| `linkedin-post` | Writes one LinkedIn post in Sachin's voice from a topic + angle | You want a single post written now |

---

## Installation

### Option 1 — Claude Cowork (Desktop App)

1. Download or clone this repo:
   ```bash
   git clone https://github.com/sachdevvv87/LinkedInGen.git
   ```

2. Copy the three skill folders into your Claude skills directory:

   **Windows:**
   ```
   C:\Users\<YourName>\AppData\Roaming\Claude\skills\
   ```

   **macOS:**
   ```
   ~/Library\Application Support/Claude/skills/
   ```

   Copy these three folders:
   ```
   linkedin-orchestrator/
   linkedin-ideation/
   linkedin-post/
   ```

3. Restart Claude Cowork. Skills appear automatically.

---

### Option 2 — Claude Code CLI

1. Clone the repo:
   ```bash
   git clone https://github.com/sachdevvv87/LinkedInGen.git
   ```

2. Copy skills to your Claude Code skills directory:
   ```bash
   cp -r LinkedInGen/linkedin-creator-skill-package/linkedin-orchestrator ~/.claude/skills/
   cp -r LinkedInGen/linkedin-creator-skill-package/linkedin-ideation ~/.claude/skills/
   cp -r LinkedInGen/linkedin-creator-skill-package/linkedin-post ~/.claude/skills/
   ```

3. Verify:
   ```bash
   ls ~/.claude/skills/
   # Should show: linkedin-orchestrator  linkedin-ideation  linkedin-post
   ```

---

### Option 3 — Install as Plugin Bundle (Cowork)

If your Cowork setup supports `.plugin` bundles:

1. Zip the `linkedin-creator-skill-package` folder
2. Rename to `linkedin-creator.plugin`
3. Double-click to install in Cowork

---

## Usage

### Run the Full Pipeline (Recommended)

In Claude chat, say:

```
Plan my LinkedIn content for the next 2 weeks
```

or

```
Create a 2-week LinkedIn content calendar
```

Claude invokes `linkedin-orchestrator` automatically. It will:

1. **Search the web** for trending B2B SaaS and enterprise tech topics
2. **Score 15 topics** using the weighted formula (R/T/E/U/A)
3. **Build a calendar** — Mon-Fri × 2 weeks, balanced post types
4. **Write all 10 posts** in Sachin's voice
5. **Export a Word document** — ready to open and start posting

Output: `LinkedIn_Calendar_[StartDate]_[EndDate].docx`

---

### Get Topic Id