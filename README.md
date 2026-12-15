# tech-news-coverage

A Claude skill that turns event or announcement materials (transcripts, emails, press releases, photos, interview audio) into a fact-checked, newsroom-style tech news article. It walks Claude through setup, building a source brief, verifying facts against primary sources, writing to journalistic standards (accuracy, attribution, fairness, independence, disclosure), a review loop with the user, and optional packaging for a CMS or social platforms.

The skill is brand-neutral and works for any outlet. It never publishes anything on the user's behalf.

## Contents

- `tech-news-coverage/SKILL.md`: the skill itself.

## How to use

1. Copy the `tech-news-coverage` folder into a Claude skills directory, for example:
   - Claude Code (personal): `~/.claude/skills/tech-news-coverage/`
   - Claude Code (project): `.claude/skills/tech-news-coverage/` in your repository
   - Claude apps: zip the folder and upload it as a custom skill in your settings.
2. Start a conversation with your event materials and ask for a news article. Claude loads the skill when the task matches its description, or you can ask for it by name.
