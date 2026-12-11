---
name: paper-handout-study-site
description: Build a question-first study guide website (diagnostic, skill map, hint-then-explain question cards, visuals, final mixed check) in the warm cream "paper handout" theme. Use when the user asks for a study guide site, learning or concept website, exam prep site, or a "teach me" page from notes, slides, a syllabus or a topic.
---

# Paper handout study site

Build one self-contained HTML page that teaches a topic by asking before telling, in a fixed warm cream theme. Start from `assets/template.html`. It holds the theme, every component and the question engine. You supply the content and the visuals.

## Workflow

1. **Read the source material first.** Open every file the user points to (prep sheet, slides, notes, old exams, solutions). Extract text from PDFs with a tool; do not guess their contents. With no material, work from the topic the user names. Note what is in scope, what is explicitly excluded, logistics (date, room, format), the course's own notation and its worked examples.
2. **Split the topic into 4 to 8 subskills.** Each becomes one skill-map row and one module. Follow the emphasis the source gives.
3. **Name the chat after the topic.** As soon as the topic is known, rename this chat or session to the topic name: the same two to four words as the site title (for example "Binary Search Trees"), with no prefix such as "Study guide:". Use the session's rename tool (in Claude Code desktop, `set_session_title` with `session_id: "self"`; load it first if it is deferred). If the session has no rename tool, skip this step without comment.
4. **Copy `assets/template.html`** to a working file and fill it top to bottom: header, skill map rows, diagnostic, modules, final check, widget code.
5. **Check it** against the list at the end.
6. **Publish** the page as an artifact (a hosted page), unless the user asked for the .html file. Say in two or three sentences what it covers, which sources you read closely, and which parts came from general knowledge.

## Teaching principles

These come from Socratic tutoring and are the point of the site. Hold to them.

- **Ask before telling.** Every module opens with a question the reader answers cold. Explanations sit behind an answer.
- **Diagnostic first.** 3 to 5 questions spanning easy to hard, one per area, before any teaching content.
- **A miss gets a narrower question, not the answer.** Each multiple-choice hint starts "Narrower question:" and points at the contradiction in the likely wrong reasoning. It never states the answer. The explanation appears only after the second attempt.
- **Question types that force reasoning:** predict an outcome, trace by hand, find the flaw in a plausible wrong claim, apply an idea to a new case, defend a correct answer, connect two ideas. Avoid pure recall of definitions.
- **Wrong options are real misconceptions,** each one a mistake a student would make for a reason. The explanation says why the tempting one fails.
- **Short teaching blocks.** Use `.teach` only for material the reader could not derive: a few sentences, followed at once by a question that uses it.
- **Produce, don't just recognize.** Each module ends with a "Write it on paper" self-graded question with a model answer, what to check for, and the common wrong answer.
- **Levels are earned.** The skill map (0 to 5 per subskill) counts first-try answers only. Do not change that rule. Do not flatter in feedback text.
- **Spaced review.** The final mixed check has one new question per subskill plus one integrative problem that crosses several subskills. Tell the reader to take it on a different day.

Aim for 4 to 6 questions per module, and include at least one edge case per module.

## Visuals

Every module has at least one figure in a `.fig`, placed after the opening question so it does not give that answer away. Pick the form the idea needs:

- an annotated table (truth tables, before and after, side-by-side comparison)
- a pipeline or sequence of steps as flex boxes
- an inline SVG diagram (structures, trees, graphs, flows), with `role="img"` and an `aria-label`
- one or two small interactive widgets for the whole site where the idea has moving parts (a simulator with a few buttons, a calculator that prints its steps). Open them in a working state with real example data.

Draw with the theme tokens only (`var(--ink)`, `var(--accent)`, `var(--surface)`, and so on) so both themes work. Wrap anything wide in `<div class="scroll">`. Each figure gets a caption that states the rule to take from it. No remote images and no emoji.

## Theme: do not change

The template's `:root` tokens and font link are the theme. Keep them exactly.

- Light: off-white cream page, slightly lighter cream cards, soft brown text, one muted clay accent for links, buttons and skill-map bars. Sage green for right, dusty red for wrong. Code blocks on a darker parchment tone (`--code`).
- Dark: warm espresso brown, cream text, peach accent.
- Type: Archivo for headings, Source Sans 3 for body, JetBrains Mono for code and tables.

Rules: style new elements only through the tokens, never with literal colors. Add no second accent color, gradients or shadows. Put each section's extra CSS in a small `<style>` just above that section, as the template does.

## Markup contract

The engine finds questions by class, so keep these shapes exactly.

Multiple choice:

```html
<div class="q" data-skill="SKILL" data-a="b"><span class="tag">Predict</span>
<p>Question</p>
<div class="opts"><button data-o="a">…</button><button data-o="b">…</button><button data-o="c">…</button></div>
<p class="hint" hidden>Narrower question: …</p>
<div class="why" hidden><p>Answer, reason, general rule.</p></div></div>
```

Self-graded:

```html
<div class="q self" data-skill="SKILL"><span class="tag">Write it on paper</span>
<p>Task</p>
<div class="act"><button class="btn reveal" type="button">Show model answer</button></div>
<div class="why" hidden>…model answer…
<div class="grade"><button class="btn" data-g="1" type="button">I had all of it</button><button class="btn alt" data-g="0" type="button">I missed something</button></div></div></div>
```

- `data-skill` must equal the `data-skill` of a row in `#maprows`.
- `data-a` is the letter of the correct option. Vary its position across questions.
- Escape `<`, `>` and `&` in code and prose.
- Set `KEY` in the script to a unique string for this site.
- Widget code goes below the marked line in the script. Leave the engine as it is.
- Page rules: one HTML file, CSS and JS inline, fonts from Google Fonts only, no alert/confirm/prompt, localStorage only inside try/catch.

## Writing

- Use the source's own terms, notation and example data, and name the source files at the bottom.
- Only real logistics and scope. Delete the facts strip or scope boxes if the source gives none.
- Short, direct sentences. Explanations give the answer first, then the reason.
- Title: a short name of two to four words that identifies the subject.

## Before publishing

- Every `data-a` points at the option that is actually correct. Rework each computed answer once.
- Every skill-map row has questions, and every question's skill has a row.
- No REPLACE text or template comments remain.
- Every module has a visual and a write-it question, and the final check has no repeated questions.
- Nav links match section ids.
- Look at the rendered page once if the session offers a way, in light and dark.
