# Contributing translations

The text of the BitRemote app is translated by volunteers, and English is the source. Thank you for helping. This page says how to send a translation, what the maintainers check, and how you are credited.

## How to send a translation

1. Fork this repository and open the [Translations](/Translations) folder. It holds one file per language, named by the language id: `de.xliff`, `pt-BR.xliff`, `zh-Hans.xliff` and so on.
2. Edit the `<target>` text of your language's file with one of the editors below. The [folder's own page](/Translations/README.md) lists what to edit and what to leave alone.
3. Open a pull request. Send one language per pull request, and start from the current file on the branch you send to. If you start from an older copy, any unit whose English has changed or been removed since then is listed one by one and skipped, whether or not you edited it. If more than a quarter of the units from your starting file that are still in the app have different English today, the whole file is flagged as based on an older copy.

A language that has no file is not open for translation yet. To ask for a new one, open an issue: adding a language needs changes in the app as well as a file, so the maintainers decide.

## Editors that keep the file intact

- Tools built on translate-toolkit read and write the file without reformatting it.
- Poedit 3.10 or later keeps the markup it did not change (checked by reading its source code, not by a full session).
- Any plain text editor that saves UTF-8 with LF line ends, for example VS Code without an XLIFF extension.
- GitHub's web editor opens and saves the file without reformatting it, and works well for a few edits at a time. Because the file is large, use the editor's search to find the English text, the unit's `id`, or its `resname` (such as `S0001`). In right-to-left languages, where each line mixes right-to-left text with Latin markup, typing over a highlighted match can replace only part of the text; use the search panel's Replace field instead, and check the line before committing.

## Editors to avoid

- VS Code extensions made for XLIFF files: they format the whole file on save, so the pull request shows thousands of changed lines.
- Any editor that rewrites the file's layout. If your pull request changes lines you did not edit, the maintainers will cut it down to your real changes, but a small diff is quicker to review.

## Plural forms

Every form your language needs is its own unit, and the note under it names the form and gives sample numbers for it. Translate each form, even where the English text of two forms is the same: some languages have more forms than English. Do not add a unit for a form the file does not list, because it is ignored. If any form of an entry does not already have a reviewed translation in the app, the entry cannot be accepted until every such form has a translation in your file. Forms that are missing, new, untranslated, machine-translated, or draft (`state="needs-review-translation"`) count as not yet translated, and a draft form is confirmed only when you send changed text for it. The tool checks each form's status in the app rather than its wording, so a reviewed form whose text matches English (such as "OK") already counts as translated. Forms that already have a reviewed translation in the app can be left as they are.

## Placeholders

Keep every placeholder as the English has it, in the same count and type: `%lld`, `%@`, `%1$lld`, `%1$#@total@`, `${applicationName}` and the like. You may move a placeholder to where your language needs it, and with numbered placeholders such as `%2$@` you may also change their order. The file shows the count of a plural form as `%1$lld`; type it the same way. A text is refused if its placeholders differ from the English in count, type, or argument number. A plain (single-form) text is also refused unless its leading and trailing spaces as a pair match either the English or the app's existing translation for that language (not one side from each). For a plural or device-specific form, any leading or trailing space is refused. In right-to-left languages, the maintainers' tool adds the invisible direction marks around BitRemote+ automatically, so leave them out.

## What gets checked

The maintainers import every pull request with their own tools before anything is merged. The import compares your file with the copy you started from and with the app's current text. Units you left unchanged or whose text already matches the app's current text are only counted, not listed individually. Refused, conflicting, removed, unknown, and same-as-English units are listed individually, along with units whose English changed and cleared units that had text in the starting copy. Units missing from your file are counted in the summary and listed individually only in the maintainers' detailed report.

- Only the `<target>` text you changed counts. A unit you left as it was is not touched.
- A unit whose English has changed since your copy is skipped and listed, because your text translates the old English.
- A unit whose app text has changed since your copy, and differs from yours, is a conflict: it is listed and not written.
- An emptied `<target>` is never written, and it is listed as cleared only when the copy you started from had text there. Edits to `<source>`, `<note>`, or `resname` are listed and ignored. Changing a unit's `id` is not reported as an `id` edit: the edited unit shows up as unknown (listed and ignored), and the original unit shows up as missing from the file. State attributes (`state`, `state-qualifier`, `approved`) are never read or listed; they are silently ignored.
- A unit that is not in the current file is listed and ignored.
- Each unit is checked for placeholders, plural forms, leading or trailing spaces, and direction-control characters. A failing unit is listed with its reason. For an entry with multiple forms (plural, substitution, or device-specific), all forms are accepted or refused together: if one form fails, the whole entry is refused and the reason names that form. Other entries in your pull request still go through by default, though the maintainers can also run the import so that any refusal writes nothing.
- A text containing an invisible or control character is refused with the character named. This includes tabs, carriage returns or line feeds not in the English for that form, zero-width spaces, soft hyphens, stray direction marks (`U+200E`, `U+200F`, `U+061C`) in left-to-right languages, and unpaired direction isolates (`U+2068`, `U+2069`). Zero-width joiners, zero-width non-joiners, and paired isolates are allowed. A text longer than 2,000 characters is also refused.
- A file is refused as a whole if its language does not match its filename, if it is for a language with no translator file yet (such as English or an unsupported language), if a catalog path (`original`) is not one of the app's catalogs, or if it is not valid UTF-8. It is also refused as a whole if it exceeds the file limits (over 4 MB, more than 20,000 units, or more than 20 notes on a unit) or comes from a copy of the repository older than these translator files.

Every text that is accepted becomes a translated text of the app. Your wording stays as it is until its English changes.

## Review

After the tools, the maintainers read every accepted text against the app's voice and its glossary. Text that has little room on the screen also gets a look in the app. Before merging, the maintainers may trim and tidy your branch to the accepted lines so the diff shows only the lines that changed. If GitHub does not let the maintainers edit your branch, nothing tidies the file: after checking what else would be published, they merge your pull request exactly as you sent it (including any extra edits or layout changes), and the next update of the translation files overwrites it with a fresh export from the app. Either way, your pull request is merged under your name.

## Credit

On your first accepted contribution you get a row in the Contributors table of the README, in every language of the README. The About screen of the app lists the five translators with the most accepted lines in the app. The commit that brings your text into the app names you as co-author.

## Reward

<!-- reward:start -->
Contributors who meet both requirements below can request up to 3 redeem codes each year for a BitRemote+ yearly membership:

- At least one contribution has been included in a public BitRemote release within the past year.
- Total contributions exceed 300 lines.

If redeem codes are temporarily unavailable, eligible contributors will need to wait until they are restocked. You are welcome to ask how many codes remain before you start.
<!-- reward:end -->

## Terms

<!-- terms:start -->
By submitting a translation to this repository through a pull request, you confirm that you have the right to contribute it. You also grant Ark Studios LLC permission to use, adapt, publish, and distribute your translation in BitRemote and its documentation across releases, worldwide and without royalty or further obligation.
<!-- terms:end -->
