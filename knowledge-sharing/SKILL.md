---
name: knowledge-sharing
description: Make a slide deck for a knowledge sharing, team talk, meetup, conference or family presentation in Alexandre's own brand and tone - white page, serif titles, dark green and lilac, fine landscape lines, sketched diagrams that move, plain and factual words. Use when the user asks for slides, a deck, a talk or a presentation in their style, or wants an existing one restyled or rewritten in it.
---

# Knowledge sharing, in my style

One HTML file, moved with the arrow keys. Start from [template.html](template.html): a working deck with every kind of slide. Copy it, keep the parts marked "change nothing", replace the slides and the diagrams.

## 1. Before writing

Find these in the request or the material. Ask only for what is missing and would change the deck, in one message.

- **Who listens**, and what they already know.
- **How long.** About one slide for each minute and a half: 12 for 20 minutes. Fewer is better.
- **The question** the talk answers, in one sentence.
- **What must stay private.** See section 6.

Then write the list of slide titles and the one thing each slide says. Two slides that say the same thing become one.

## 2. The story

1. **Cover.** The subject, for whom, the name.
2. **The question.** Start with the problem, never with the solution. Say what has to be true at the same time, and why each part is hard.
3. **The context, in numbers.** Size, cost, time, limits. This is what makes the choice obvious later.
4. **How it works.** One diagram for the whole, then one slide for each part that deserves it.
5. **The choice.** What was chosen against what, in a table with the same rows for both.
6. **The proof.** What was measured, on what, and what still fails.
7. **Summary.** One sentence, the steps in one line, then three real questions for the room.

Detail that only some people will want goes after the summary, in slides with `data-extra`.

## 3. The tone

Calm, precise, and easy to follow. The work speaks; the words do not sell it.

- **Titles name the subject**: "Path of a request", "Results", "Cache or bigger database". No slogan, no promise, no pun, no exclamation mark.
- **Short sentences, everyday words.** One idea in each. A technical word is fine for people who use it; explain it the first time in a few words, and use the same word for the same thing all along.
- **Teach.** Go from what people know to what they don't. An example from daily life before the formula.
- **Technical when the room is.** For engineers, give the real names, sizes, formulas and limits. Simple words do not mean less detail.
- **Numbers with their origin.** Say how it was measured and on how many cases. Mark a guess as a guess, and a sample as a sample.
- **Say what is not done**: "not tested", "not built yet", "it fails on this".
- **Impersonal: no "I", no "we", no "our".** The subject is the thing explained, not who made it: "measured on 1,000 requests", "a guess", "what it is used for". This holds for titles, diagrams, tables and questions for the room: "How is it measured?". Rewrite the sentence rather than swapping the word, and keep it short: "not tested", not "it has not been tested". Only the exact words of one person keep "I": a quoted question, a search that was typed, a testimony.
- **Modest.** Experience shows in the content; do not announce titles or past roles.
- **About the audience's own work, ask, do not claim.** Turn it into a question for the discussion.
- **Never invent** a number, a quote, a customer or a result.

| Audience | Change the words | Cover |
|---|---|---|
| Work | Real names, numbers, trade-offs, what it means for the team | `data-land="work"`: a climb |
| Personal | People and moments first, almost no figures, photos welcome | `data-land="personal"`: waves |
| Public | No internal word, one daily-life example for each idea | `data-land="public"`: one summit |

Only the words and the cover's landscape change. The design stays the same: that is what makes it a brand. Write in the audience's language, and set `lang` on the page.

## 4. The design

White, quiet, a lot of empty space. If something can be removed, remove it.

| Role | Value |
|---|---|
| Page | white `#ffffff` |
| Text, lines, the key box | dark green `#10382c` |
| Second text | `#47635a` |
| Accent, second box | lilac `#c3b4ee`, light `#dcd2f7`, pale `#f5f2fd` |
| A result only | works `#1b6a4c`, fails `#b3261e` |
| Titles | Source Serif 4, regular, tight spacing |
| All other text, diagrams included | Figtree, 400 to 600 |

- **The signature is the land, as fine lines**: several on the cover, a single one at the foot of every other slide. Nothing else decorates the page: no shape, no picture in a corner, no gradient, no shadow, no logo repeated.
- **Always light**, even on a dark screen.
- **One dark box at most in a row or a diagram**: the thing to remember. One lilac box for the second. An architecture diagram may have two dark ones. All others are white.
- **Left aligned.** Three columns at most under a diagram, and three lines of text at most in each.
- No text under 16 px. No uppercase labels, no emoji.

### Which form for what

| To show | Use |
|---|---|
| Parts that add up | `.sum`, with the sign in `data-j` |
| Steps in order | `.flow` |
| Who talks to what | an svg in `.wide`, with `box`, `arrow`, `label`, `zone` |
| Two options | a table, the chosen column with `.pick` |
| A few values | `.bars`, starting at zero and true to scale, the one that counts with `.hit` |
| A formula or code | `pre` |
| A wink to something the audience already knows | a `<p class="nod">`: the light bulb comes by itself |

**The light bulb** links a new idea to a tool or a word the audience uses every day: "**This is hybrid search, as in OpenSearch:** keyword + semantic". The link in bold, then the difference, in one line. It must be true and checked, and it says nothing of how the audience works. One on a slide and two or three in a talk: more, and nobody sees them.

### Diagrams

- The lines look drawn by hand; the text never does.
- Arrows leave the edge of a box and stop 4 units before the next one. An arrow never crosses a box or a word.
- **An arrow means "goes to".** When something is blocked, stop a short line at a big red cross. Never let an arrow reach what it cannot enter.
- Icons come from the list in the template, one for each box at most. When a title is too long for its box, the template leaves the icons of that row out: shorten the title to get them back.
- Motion explains: dots follow the arrows, slides draw themselves once. It stops by itself when the computer asks for less motion.

## 5. Check, then deliver

Look at **every** slide, not only the first. A diagram takes two seconds to finish drawing.

1. At 1280 × 720 and 1920 × 1080, run `await checkDeck()` in the page's console. `tooTall` and `outside` must be empty. Too tall: cut words before making text smaller.
2. At 375 wide, `sideways` must be false.
3. No error in the console, and the arrow keys reach the last slide.
4. Read only the titles, in order: they must tell the story. Then search the text for "I", "my", "we", "our", "us" and "you": only quoted words may have them.
5. Check each number against its source, and each name against section 6.

Deliver the HTML file. Where artifacts exist, make it one and keep it private: sharing is the user's decision. Say what you did not check.

The fonts come from Google Fonts and the sketched lines from jsdelivr (rough.js 4.6.6). Without internet the deck still works, with Georgia, Arial and straight lines: say so if the room may have no network.

## 6. What stays out

- Names of relatives, friends, customers or colleagues; health, money, addresses, trips; passwords, internal addresses and how a place is protected. Use invented examples, and say on the slide that they are.
- A company, a side project or a past role the user did not ask to mention.
- The employer's logo, colours or confidential facts, unless the user says so.

When in doubt, leave it out and ask.
