---
name: ste-tech-guide
description: Write a how-to guide, explainer or runbook for engineers about a feature, setting, config option or code change, in simple English (ASD-STE100), as a clean HTML page that you preview and then export to PDF. Use it whenever the user asks for a guide, how-to, manual, training doc, technical instructions, onboarding or wiki page, or a doc for junior engineers or the team, in any project, even if they do not say STE or PDF. Also use it to rewrite a technical doc in simpler English.
license: MIT. See LICENSE at the repository root.
---

# STE tech guide

Make a guide that helps the intended reader explain a feature, carry out their task and
recognize the result. Add detail wherever the reader would otherwise have to guess. Stop when
they can use the guide. The output is a single self-contained HTML page. By
default, it uses the recommended clean, wiki-style look in `assets/template.html`. If the user asks
for their own styling, use it instead. The user reviews the page in a preview, and then you export
it to PDF.

Do not use this skill for README files or reference docs that stay as Markdown inside a codebase,
unless the user asks for this style.

The value of this skill is four things together:

1. **Facts from the source.** Every claim comes from the code, the docs or the tests, not from memory.
2. **Simple language.** ASD-STE100 rules make the guide easy for junior and non-native readers.
3. **Enough detail for the task.** A setting change can take a snippet and a result check.
   A recovery procedure can take several sections if each failure calls for a different action.
4. **A clean page.** There is nothing on it except the content: no fake branding, breadcrumbs, dates
   or decorations. It prints well.

Choose length from the reader's task. Apply a word, page or step limit only when the user
requests one. If a requested limit would hide an essential decision, discuss that tradeoff
in the HTML review. Split a guide when readers can complete its tasks independently. Keep the
steps of one procedure together, including the branches that affect its outcome.

## Workflow

### 1. Find the facts

Before you write, read the implementation of the feature, its config model, its docs and its tests.
Find the answers to these questions:

- What does the feature do, and in which order relative to the other steps? The order is often
  the main thing a junior engineer gets wrong.
- Where does the setting go (the exact path in the config), what type does it take, and what is
  the default?
- What error occurs when someone uses it incorrectly? Copy the real error message from the code.
- Which version of the library or service first has the feature? Compare it with the version that
  the target project pins.
- If the user names a target file, read it. Use its real keys, indentation and neighbours in the
  procedure.

Keep a list of things that you could not verify, for example a version number that you inferred
from a branch name. Try to verify each one, or ask the user. If a fact is still not verified when
you show the page, mark it on the page with a red "To be confirmed" lozenge, and list it in your
reply. Do not present a guess as a fact. `references/callouts-and-caveats.md` (section 4) tells
you where each kind of caveat goes.

### 2. Choose the scope, then plan the sections

**Write about the user's case.** Include each condition that changes what the reader does next.
Link to separate docs for unrelated modes or formats.

**Show an outline first when the request is broad.** Do this when the user asks for a "manual",
"onboarding guide" or "all the steps to…", when the request covers more than one task, or when you
need to agree on which paths the guide covers. Show the proposed sections, decisions and
outcomes in a brief outline. Wait for the user's OK
before you write the page. For a narrow request (one setting, one change), do not show an outline.

Choose the sections the reader needs. The following structure suits a configuration change.
Combine or omit sections for a small change. Give a recovery path its own section when the
reader needs instructions to follow it.

| # | Section | Contents |
|---|---|---|
| 1 | Purpose | What the page tells you, in 2–3 sentences. When to use the feature. A "Term / Meaning on this page" table, if the reader needs it. |
| 2 | The problem | The real situation that needs the feature, with a short piece of the real config or code. One **warn** panel for the most likely mistake and its error message. If Purpose and The problem are both short, merge them. |
| 3 | How it works | Choose an example or diagram that explains the behavior. Use a summary panel if there is a rule to remember. |
| 4 | Rules | Short bullet list: where the setting goes, its type, its default, its limits. Put a version requirement in a **note** panel. Leave this section out if there are fewer than three rules, and put them in the procedure. |
| 5 | Procedure | "Before you start" bullets, then numbered steps (`ol.steps`) with one action each. Show the change as a short code block with the new lines in green (`.ln.add`). |
| 6 | Check the result | A before/after table, or 2–3 "Make sure that…" bullets that the reader can do. |

Add a small footer with references to the source docs, if there are any. The footer is also the
place for "For other file formats, see …" links.

Before you add a panel (warning, note, summary, info or error), read
`references/callouts-and-caveats.md`. It tells you which panel to use, or if the text belongs in a
Rules bullet or a step. It has good and bad wording for each panel.

### 3. Choose how to explain the behavior

What must the reader be able to trace?

- For a value change, a before/after example can explain the whole change. Omit the diagram in that case.
- For a sequence, use the template's vertical flow. Explain why order matters at the relevant step.
- For a decision, label each branch with the condition and show where it leads. For a retry,
  show where execution resumes, when it stops and what happens after the last attempt.
- For a large process, use an overview and a second view of a difficult part if that helps the
  reader follow it. Use the same step names in the overview, detail and procedure.

Use as many steps as the behavior needs. Use static HTML or inline SVG for a custom diagram.
Keep labels readable on screen and in print. Include a text equivalent for an SVG.

### 4. Write in STE

Read `references/ste-writing-rules.md` before you write the text. The short version:

- Use short sentences: 20 words or fewer in steps, 25 or fewer in descriptions. Put one topic in
  each sentence.
- Use the active voice. Write instructions in the imperative ("Open the file."), with one action
  per sentence.
- Use one term for each thing on the whole page. Keep the technical names in `code` format exactly
  as the reader must type them.
- Use simple words: "make sure" not "ensure", "use" not "utilize", "before" not "prior to".
- Always state the "why", especially for order and for "Do not" instructions.

### 5. Build the page

`assets/template.html` is the **recommended style**: a clean, wiki-style page. Use it unless the
user asks for a different look. Copy the template and replace the sample content. The template
contains all the components: title and byline, table of contents, panels, code blocks with a title
bar and green/dim lines, tables, numbered steps, the flow diagram, lozenges and the footer. Delete
the components that you do not use. Keep the template styling for existing components. Add
scoped styles when a custom diagram needs them.

If the user gives their own styling (colors, font, logo, or a full template), use it. Read
`references/page-style.md` first. It tells you how to change the style safely, which components to
use for what, and which print rules every style must keep.

**Keep code blocks short.** Never paste a full config file. Show the lines that the reader adds
(green), and 2–3 grey lines around them so that the reader can find the place. Put
`# ... (other settings do not change)` where you skip lines. If a long value is not the point of a
snippet, shorten it with `…`. Code blocks wrap long lines, so nothing is cut off in the PDF.

**Keep the header clean.** This rule applies to every style, because users removed each of these
items by hand in the session that made this skill:

- The header is the **title** and **"Created By <name>"** only, with a small initials avatar.
  Get the name from `git config user.name`, or ask the user.
- Do not add a product or logo bar (for example "Wiki · Spaces · Team"), breadcrumbs, a "Last
  updated" date, audience or type lozenges, or an "About this page" panel. Do not add links that go
  nowhere. The table of contents links to sections on the same page, so it can stay.
- Add a header item only when the user asks for it, for example their own logo.
- Do not use scripts, animations, hover effects or external resources. The page is made for print.

Save the page where the user can open it. Inside the project, a `docs/guides/<topic>-guide.html`
path is a good default. Tell the user that the file is not committed.

### 6. Check completeness and cut repetition

Walk through the draft as a new reader. At each decision, check that the reader can identify
their condition, choose the next action and recognize the outcome. Fill gaps where they would
have to guess. Cut repeated explanations and background that does not help them do the task.
Keep text that makes a diagram accessible.

Then run the check:

```bash
python scripts/ste_check.py <page.html>
```

Fix each long sentence and each flagged word, or keep it on purpose (for example, a name that the
reader must type). The size report describes the draft. Check any limit the user requested separately.

### 7. Preview, then iterate

Open the HTML page in a preview, for example the browser pane or a local browser. Check that:

- No element scrolls sideways: the page `scrollWidth` is not more than the window width, and no
  `pre` element has `scrollWidth > clientWidth`. If the preview pane is hidden, it can report a
  window width of 0. Set a window size first (for example 1000 × 900), then measure.
- The reader can trace each relevant path from its starting condition to its outcome.

Show the HTML and ask a question about this feature. For a retry procedure, ask "Can you tell
when the job retries and what to do when it runs out of attempts?" For a setting, ask "Can you
find the line to change and tell whether it worked?" Invite the user to identify missing or
unnecessary detail. Revise the HTML and get approval of the explanation before exporting it.

### 8. Export to PDF

When the user approves the page, run:

```bash
python scripts/html_to_pdf.py <page.html> [<out.pdf>]
```

The script finds Chrome, Edge or Chromium. It prints the page headless with no browser header or
footer, waits until the file is fully written, and reports the page count for reference.

The print CSS lets the sections run on, one after the other, so the PDF has no half-empty pages.
Panels, tables, code blocks and the `.keep` block around the diagram do not split across pages. A
long procedure step can split, but its code block stays whole. If the user wants each section to
start on a new page, `references/page-style.md` (section 4) has the rule to add.

**Look at every page of the PDF before you send it.** Look for empty pages, a heading at the bottom
of a page, and split tables or code blocks. To see the pages:

- Read the PDF with a tool that renders pages to images, if you have one. With the Read tool, read
  the whole file and do not give a `pages` range: the `pages` option needs `pdftoppm`, but a read
  of the whole file of a short PDF does not.
- If that fails (for example, the Read tool says that `pdftoppm` is not installed), open the PDF in
  the browser preview with a `file:///` URL. Scroll through it, or use the page thumbnails.
- If you cannot see the pages in any way, say so in your reply.

Before you make the final PDF, look for every "To be confirmed" mark. Remove the marks that the
user confirmed, and correct the text if the user gave a different value. Keep a mark only if the
user asks to keep it.

Send the PDF to the user. In your reply, list the facts that are still not verified.

## Bundled files

- `assets/template.html`: the recommended style, with every component and sample content.
- `references/page-style.md`: the recommended style, how to use each component, how to use the
  user's own style, and the print rules for every style.
- `references/callouts-and-caveats.md`: which panel to use, good and bad wording for all five
  panels, and where each kind of caveat goes.
- `references/ste-writing-rules.md`: the writing rules, word swaps and a self-check. Read it before
  you write.
- `scripts/html_to_pdf.py`: HTML to PDF with headless Chrome or Edge. It uses only the Python
  standard library.
- `scripts/ste_check.py`: a quick check of the page. It reports long sentences, likely passive
  voice, words to replace, and descriptive size statistics. It is a helper, not a full STE
  checker: use your judgment on each item.
