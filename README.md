# paper-handout-study-site

A Claude skill that builds a question-first study guide website from notes, slides, a syllabus or just a topic name.

The page it produces is one self-contained HTML file in a warm cream "paper handout" theme, with:

- a short diagnostic before any teaching
- a skill map with levels 0 to 5 per subskill, earned on first-try answers
- question cards that give a narrower hint on a miss and the explanation only after the second attempt
- a figure in every module and a "write it on paper" self-graded question
- a final mixed check meant for a different day

The skill also renames the chat to the topic name, so study sessions are easy to find later.

## Layout

```
.claude-plugin/plugin.json                         plugin manifest
skills/paper-handout-study-site/SKILL.md           the skill
skills/paper-handout-study-site/assets/template.html   theme, components and question engine
```

## Install

As a personal skill in Claude Code:

```bash
git clone https://github.com/NKonganda/paper-handout-study-site.git
cp -R paper-handout-study-site/skills/paper-handout-study-site ~/.claude/skills/
```

Or load the whole repo as a plugin for one session:

```bash
claude --plugin-dir ./paper-handout-study-site
```

## Use

Ask for a study guide site, a learning website, an exam prep site, or a "teach me" page, and point Claude at your material if you have any.
