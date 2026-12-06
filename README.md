# Founder video animation kit for Claude

> Built while launching [RevyOps, the AI CRM for Claude](https://revyops.com/waitlist?utm_source=github&utm_medium=referral&utm_campaign=launch&utm_content=animation-kit-readme). **[Join the waitlist →](https://revyops.com/waitlist?utm_source=github&utm_medium=referral&utm_campaign=launch&utm_content=animation-kit-readme)**

This is the design system and animation method behind my founder-led videos. You talk to camera. Animated cards, numbers, charts and diagrams appear around you. Claude builds the pieces once, locks them, and then only fills them in for each new video. So every video looks on brand, and you never start from a blank page.

It works for any brand. Bring your own colours, fonts and logo.

## What you get

One Claude skill, `explainer-video-system`, in two forms:
- **`explainer-video-system.skill`**: one file you upload to Claude.
- **`skills/explainer-video-system/`**: the same skill as a folder, for Claude Code.

Inside the skill:
- **The five steps:** start from your brand's big idea, turn it into motion, build every piece once, put yourself in it, lock it down.
- **Brand tokens:** dark and light modes, one accent, fonts bundled so renders never change.
- **The element set (`references/elements.md`):** over 30 pieces with their size, place on screen and motion. Hook card, chapter card, name tag, captions, frosted cards, big numbers, charts, tables, flow diagrams, step rails, before and after, product screens, an AI prompt card, presenter layouts, emphasis moves, transitions and sound cues.
- **The production pipeline:** render a scene, make captions, build the video, check every template against its reference frame.
- **The gated process:** brief, visual plan, storyboard, draft, final. A reviewer agent checks each gate before you see it.
- **Pacing rules:** what changes on screen, how often, and how long text must stay up to be read.
- **The QA checklist (`references/qa-checklist.md`)** and **the mistakes we made and fixed (`references/lessons.md`)**.
- **A shot list template (`references/shotlist-template.json`).**

## What you need

- Claude (the desktop app or claude.ai) or Claude Code
- Your own footage: you, talking to camera
- Your brand colours, fonts and logo files

## Install

**Claude (desktop app or claude.ai):** download [`explainer-video-system.skill`](explainer-video-system.skill). In Claude, open Settings, find Skills, and upload the file.

**Claude Code:**

```
/plugin marketplace add revyops/founder-video-animation-kit
/plugin install explainer-video-system@founder-video-animation-kit
```

Or copy `skills/explainer-video-system` into `~/.claude/skills/`.

**Then ask for it in plain words:** "Use the explainer video system to plan the animation system for my brand."

## The five steps

| Step | What you do |
|---|---|
| 1 · Start from your big idea | Write the one idea your brand stands for. Every animation comes from it. |
| 2 · Turn it into motion | Pick two signature moves (for example, dots that come together, a scan that reveals). Every headline and number enters with one of them. |
| 3 · Build every piece once | Cards, charts, tables, diagrams, product screens, dark and light. Each one is a template that takes words and numbers. |
| 4 · Put yourself in it | Real footage of you, not stock and not AI. The animation pulls you in and out of the scene. |
| 5 · Lock it down | Lock the templates, set the pacing rules, and review every step. Each new video only fills them in. |

## Make it yours

The skill is plain Markdown. Change the elements, the timings or the rules, and Claude follows your version.

## Follow the launch

I'm sharing my whole launch, and how I do each part, in my founder diary: [revyops.com/diary](https://revyops.com/diary?utm_source=github&utm_medium=referral&utm_campaign=launch&utm_content=animation-kit-readme).

RevyOps is the AI CRM for Claude. Beta testers get access in December.

**[Join the waitlist →](https://revyops.com/waitlist?utm_source=github&utm_medium=referral&utm_campaign=launch&utm_content=animation-kit-readme)**

## Licence

MIT. Use it, change it and share it, including in paid work. Keep the copyright line. See [LICENSE](LICENSE).
