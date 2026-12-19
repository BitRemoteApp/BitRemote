# Translations

This folder holds the text of the BitRemote app, one file per language, named by the language id: `de.xliff`, `pt-BR.xliff`, `zh-Hans.xliff` and so on. Each file is XLIFF 1.2, a plain text format that translation editors read. English is the source text and has no file here. If you spot a typo in the English, please open an issue.

A language that has no file is not open for translation yet. To ask for a new language, open an issue.

## What to edit

- Edit only the text inside `<target>`. Do not change `<source>`, `<note>`, `id`, attributes, or the order of the units. Changes to `<source>`, `<note>`, `resname`, or unit order are ignored (with edits to `<source>`, `<note>`, and `resname` listed in the report), and changing a unit's `id` makes it an unknown unit that is listed and ignored. Changing `target-language` so it no longer matches the filename, or changing `original` so it no longer matches one of the app's catalogs, is not ignored: it causes the whole file to be refused.
- A unit with no `<target>` is not translated yet. Add a `<target>` after its `<source>`, or let your editor do it.
- A unit whose `<target>` has `state="needs-review-translation"` is a draft. Correct it where you can; leaving a draft unchanged does not count as your text. For an entry with multiple forms (plural, device-specific, or substitution), correcting one draft form is not enough: the entry is refused until every remaining draft or untranslated form has its own text in your file.
- Plural forms are separate units, one per form your language uses. The note under each says which form it is and gives sample numbers for it. Some languages need more forms than English, so the English text of a form can repeat.
- Keep every placeholder exactly as the English has it, in the same count and type: `%lld`, `%@`, `%1$lld`, `%1$#@total@`, `${applicationName}` and the like. You may move a placeholder to where your language needs it, and with numbered placeholders such as `%2$@` you may change the order.
- Keep leading and trailing spaces of a text as they are (a few texts are only a separator such as ` : `).
- Avoid invisible or control characters (such as tabs, line breaks not in the English, zero-width spaces, soft hyphens, or stray direction marks in left-to-right languages), and keep each text to 2,000 characters or fewer; texts that break these rules are refused.
- Save the file as UTF-8 with LF line ends, and keep the units one per line as they are, so that your pull request shows only the lines you changed.

## Editors that keep the file intact

- Tools built on translate-toolkit read and write the file without reformatting it.
- Poedit 3.10 or later keeps the markup it did not change (checked by reading its source code, not by a full session).
- Any plain text editor that saves UTF-8 with LF line ends, for example VS Code without an XLIFF extension.
- GitHub's web editor opens and saves the file without reformatting it, and works well for a few edits at a time. Because the file is large, use the editor's search to find the English text, the unit's `id`, or its `resname` (such as `S0001`). In right-to-left languages, where each line mixes right-to-left text with Latin markup, typing over a highlighted match can replace only part of the text; use the search panel's Replace field instead, and check the line before committing.

## Editors to avoid

- VS Code extensions made for XLIFF files: they format the whole file on save, so the pull request shows thousands of changed lines.
- Any editor that rewrites the file's layout. If your pull request changes lines you did not edit, the maintainers will cut it down to your real changes, but a small diff is quicker to review.

## What happens next

Send your changes as a pull request. The maintainers check the placeholders and the plural forms with their own tools, read the new text against the glossary and the voice of the app, and merge what passes. The review, the credit and the reward are described in [CONTRIBUTING.md](/CONTRIBUTING.md).
