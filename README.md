# LinkedInGen

LinkedIn content generation toolkit powered by Claude AI skills.

## Skills in This Repo

### [LinkedIn Creator Skill Package](./linkedin-creator-skill-package/)

A three-skill pipeline for end-to-end LinkedIn content creation:

| Skill | What it does |
|---|---|
| `linkedin-orchestrator` | Runs the full pipeline: research → calendar → 10 posts → .docx |
| `linkedin-ideation` | Web search + scored topic list (15 topics, ranked) |
| `linkedin-post` | Writes one post in Sachin Devmurari's B2B voice |

**Quick install:**
```bash
git clone https://github.com/sachdevvv87/LinkedInGen.git

# Copy skills to Claude skills directory
cp -r LinkedInGen/linkedin-creator-skill-package/linkedin-orchestrator ~/.claude/skills/
cp -r LinkedInGen/linkedin-creator-skill-package/linkedin-ideation ~/.claude/skills/
cp -r LinkedInGen/linkedin-creator-skill-package/linkedin-post ~/.claude/skills/
```

**Quick use:**
```
Plan my LinkedIn content for the next 2 weeks
```

→ Full setup and usage: [linkedin-creator-skill-package/README.md](./linkedin-creator-skill-package/README.md)

---

*Built for Sachin Devmurari's LinkedIn content operation.*
