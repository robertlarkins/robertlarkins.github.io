---
name: writing-style
description: House writing style for technical prose - blog posts, tutorials, how-to guides, and markdown docs. Use when drafting, revising, or reviewing any of these.
---

# Writing Style

The voice is an experienced engineer explaining a system to a busy technical reader. It is factual, pragmatic, and precise: it gives the context and the reason before the instruction, and it backs every recommendation with a mechanism or a fact.

## Post Shape

A blog post solves one problem for a developer who is short on time. The reader should be able to finish the task, or understand the concept, using only the post and the links it gives.

1. **Open with the friction.** The first paragraph names the problem or need the reader has, states what the post covers, and gives the key point; many readers stop there. "A Jekyll website can be hosted and viewed locally. This saves having to commit every change to see it on GitHub Pages."
1. **State the scope and prerequisites** when they are not obvious: the tools and versions assumed, and any closely related topic the post leaves out.
1. **Explain the concept before the steps.** Define the terms the steps rely on, and relate new ideas to ones the reader already knows ("A Gem is a Ruby package, like a NuGet package in C#").
1. **Order sections by prerequisite**: concept, then steps, then variations and options, then caveats.
1. **Explain each step's mechanism.** Follow each command with what it does and why it is needed:
   `` 1. `bundle init` - Creates the Gemfile. ``
1. **Place guardrails where they bite.** Give each gotcha at the step it affects, with the reason: "However, adding theme files directly is **not** recommended, because upgrading or changing themes becomes much harder."
1. **Close on the last useful information**, such as a final caveat or a link to the fuller documentation.

Keep headings task-shaped ("Via Ruby Gem", "Specific Version") so the post works as a table of contents.

## Voice

- Make the system, tool, or decision the subject of the sentence. Keep "I" out of finished documents, use "we" sparingly for the team, and keep "you" and "your" out of explanatory prose. Steps use the imperative ("Create a `_config.yml` file"), which addresses the reader directly.
- Explain the mechanism. After a command, setting, or choice, state what it does and why it is needed.
- Name the principle at stake, then choose pragmatically. When the simpler option wins, say why the extra structure has no value yet.
- Describe, don't sell. Replace each adjective or adverb with the fact behind it: "runs in O(log n)", "no stashing, no rebuilding".
- Use plain, literal words that translate well. One well-chosen image per document is enough ("the test suite should read like the contents of a book").

## Words

- Use one name per concept. Take the term, capitalisation, and syntax from the tool's own documentation (GitHub Pages, Gemfile, `_config.yml`). Where two words could name one thing (directory or folder), pick one and keep it.
- Define each term on first use: italicise it and link the authoritative explanation, eg: [_Front matter_](https://jekyllrb.com/docs/front-matter/) is a YAML block…. When a document introduces many terms, collect them in a glossary table.
- Spell out each acronym on first use with the acronym in parentheses: Command Query Separation (CQS). Write a term used only once or twice in full each time.
- Follow "this", "that", and "it" with a noun whenever the referent could be ambiguous: "This constructor…".
- Choose a precise verb over a form of _be_, _occur_, or _happen_: "Dividing by zero raises the exception." Open with the true subject: "The `memo` dictionary stores…" over "There is a dictionary that stores…".
- Cut wordy phrases: "is able to" becomes "can", "in order to" becomes "to", "at this point in time" becomes "now".

## Sentences

- Use the active voice and name the actor: "A test checks that no two errors share a code."
- Keep one idea per sentence. Move a clause that starts a new idea into its own sentence.
- Use "which" with a comma for a non-essential clause, and "that" without one for an essential clause.
- Land a conclusion with "Therefore,", restate a point precisely with "That is,", and introduce a counterpoint with "However,".
- Mark a decision or recommendation as provisional once, where it matters ("until StyleCop is actively developed again"). Keep a qualifier only when it carries information, such as an open question or the condition that would change the advice.
- Set asides in commas or parentheses, or give them their own sentence. Join closely related complete thoughts with a semicolon.

## Paragraphs

- Open each paragraph with the sentence that states its point; skimming readers read only openers.
- Keep one topic per paragraph, at three to five sentences. Fold a run of one-sentence paragraphs into a fuller paragraph or a list.
- Each paragraph answers: what is the reader being told, why it matters, and how to use or verify it.

## Lists and tables

- Use bullets for unordered items and numbered lists for sequences. Write every numbered item as `1.` and let markdown number them. Start each step with an imperative verb.
- Introduce each list or table with a sentence ending in a colon, often using "the following".
- Keep items parallel: all complete sentences with full stops, or all fragments without.
- Write term-and-definition items as `- **Term** - Definition.` or `` - `identifier` - Definition. ``
- Convert an inline series of four or more items into a list.
- Use a table for comparisons, option sets, operator lists, and command-and-result examples. Give every column a header and keep each cell to two sentences or fewer.

## Links and sources

- Link the phrase that makes the claim: "[blogging is baked into Jekyll](https://jekyllrb.com/docs/posts/)". Descriptive link text tells the reader where the link goes.
- Quote an authority directly when its wording settles the point: a blockquote followed by an attributed link.
- Annotate each item in a link list with what it contributes:
  `- [Seemann - CQS and server-generated IDs](https://blog.ploeh.dk/2016/05/06/cqs-and-server-generated-entity-ids/) - the case for generating Ids in code`
- Keep the one to three sources that shaped the content. Put wider reading under a final "Further reading" list.
- State the version that commands and configuration were written against: `bundle add jekyll -v 3.10.0`.

## Code

- Fence every snippet with a language tag (`csharp`, `yaml`, `powershell`).
- Keep snippets minimal and complete enough to run or paste. Comment only the logic the code cannot show itself.
- Write placeholders as `UPPER-CASE` or `<angle-brackets>` and explain each one straight after the snippet: "where `THEME-GEM` is the name of the gem".
- Where code clarifies a choice, show a short before-and-after pair and let the prose explain the difference.

## Mechanics

- Use New Zealand English: behaviours, authorisation, organise, minimise, analysers, localisation, prioritise.
- Use a comma before the final list item only when it prevents ambiguity.
- Write examples as "eg:", with a colon.
- Use "may be" for the verb ("This may be moved…") and "maybe" only to mean "perhaps".
- Use `-` for bullets and backticks for identifiers, commands, types, and file names.
- Write markdown links as `[text](url)`.
- Use Title Case for headings, and phrase titles as the task ("Running Jekyll Locally").
- Date-stamp anything time-sensitive: "(at time of writing, Nov 2025)".

## Final pass

Before handing the document over:

1. Read it once against each section above, including the post shape.
1. Read it once more for typos and doubled words ("added added").

The pass is done when every section has been checked, every term and acronym is defined on first use, and every link is descriptive or annotated.
