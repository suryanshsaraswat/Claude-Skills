# Claude Skills

My collection of Claude Code skills.

## Install

```bash
git clone https://github.com/suryanshsaraswat/claude-skills.git
cp -r claude-skills/skills/* ~/.claude/skills/
```

Start a new Claude Code session afterwards so the skills load.

## Skills

### LinkedIn (`li-*`)

Eleven skills for writing LinkedIn posts, comments, replies, DMs and plans, plus a
humanizer (`li-human`). Copied from
[Jakeschincariol/linkedin-agent-skill](https://github.com/Jakeschincariol/linkedin-agent-skill)
under the MIT license (see `LICENSE.linkedin-agent-skill`).

| command | what it does |
| --- | --- |
| `/li-post` | One idea into a post, off 21 hook formulas |
| `/li-comment` | Comments on other people's posts |
| `/li-reply` | Replies under your own posts |
| `/li-profile` | Scores your profile out of 100 and rewrites it |
| `/li-plan` | The week's posts and who to engage with |
| `/li-human` | Strips AI tells and scores the draft |
| `/li-carousel` | Document/carousel posts |
| `/li-repurpose` | One long piece into a week of posts |
| `/li-dm` | Connection notes and follow-ups |
| `/li-inbox` | Inbox triage |
| `/li-audit` | Post-mortem on published posts |

Fill in `templates/voice.md` and save it as `~/.claude/linkedin/voice.md` before using them.
None of these post to LinkedIn: they write, you paste.
