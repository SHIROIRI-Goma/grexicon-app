# grexicon features

[README](README.md) / [日本語](FEATURES.md)

grexicon is a local-first plain-text editor for English study. On Mac, use ⌘ instead of Ctrl.

## Parts of speech

Nouns, verbs, adjectives, adverbs, and prepositions and conjunctions are coloured. Toggle each from the list at the bottom.

![Toggle word colours](images/pos.gif)

## Phrasal verbs

Separated phrasal verbs such as `turn … down` are joined with a line.

![A line joins a separated phrasal verb](images/phrasal.gif)

Parts of speech and phrasal verbs are estimated automatically and can be wrong.

## Dictionary

Turn on `hover` in the right-hand menu (no strikethrough) and point at a word to see its meaning. Drag the box to keep it as a sticky note.

![Looking up a word, saving a meaning, and pinning a Japanese-to-English panel](images/dictionary.gif)

The built-in dictionary is a simple one. **We strongly recommend importing dictionary data.** These text datasets (sold separately, in Japanese stores) work:

| Use | Data |
| --- | --- |
| English to Japanese | [Eijiro](https://booth.pm/ja/items/777563) |
| Japanese to English | [Waeijiro](https://booth.pm/ja/items/2066537) |
| Abbreviations | [Ryakugoro](https://booth.pm/ja/items/1547490) |
| Example sentences | [Reijiro](https://booth.pm/ja/items/2092290) |

Unzip, then import the `.TXT` file with `Import Eijiro text` in Preferences. The files are large, so importing can take a few minutes.

With imported data, the panel shows:

- **English to Japanese:** pronunciation, word level and meanings by part of speech. Press `例` beside a meaning to open its examples from Eijiro, where it has any.
- **With Reijiro too:** dots mark the meanings likely to fit your sentence, and the `例文` tab shows the word in use.
- **Japanese to English:** English candidates with usage notes, and common phrases (such as 対策を講じる). Examples appear if Reijiro is imported.
- **Abbreviations:** full names written in your note, and matches in the same letter case, come first.

`すべて表示` shows everything else. The dots and the order are automatic guesses and can be wrong.

### Word notes

Press a meaning in the dictionary panel to save it. In the Japanese-to-English panel, press an English candidate or phrase. Saved lines are marked `✓ 保存済` (saved).

Notes are made in the `Words` folder, one a month for each direction (`2027-01 EN`, `2027-01 JA`). The answer is hidden, and the sentence you were pointing at goes below it. Saving the same word again adds the new meaning and sentence.

![A saved word note, with one answer shown and one hidden](images/words.png)

### Look up by typing

`lookup` in the right-hand menu searches the dictionary for the English or Japanese you type, listing words that begin with it. `open beside` keeps the entry next to your note while you write.

![Typing a word and opening it beside the note](images/lookup.gif)

`open beside` needs a wide window. Words saved from here have no sentence.

## Read a PDF

Drag a PDF onto the window, or pick one with `pdf` in the right menu, and it opens beside your note. You can look up words on the PDF too.

![Drag a PDF in and look up a word](images/pdf-open.gif)

Select text and right-click to quote it into your note. Right-click the quote and choose `open in PDF` to return to the page; the passage lights up briefly. Move a zoomed page by dragging with the middle button, or while holding Space.

![Quote a passage and return to its page](images/pdf-quote.gif)

A copy of each PDF is kept in `PDFs` inside your notes folder. Text cannot be selected in scanned, image-only PDFs.

## Split view

Right-click a note in the list or search results and choose `open in split view`. Both sides are editable. `⇄` swaps them.

![A text and its translation side by side](images/split.gif)

## Writing hints

Pause at the end of a line and a likely next word appears faintly. No key accepts it; you type it yourself. Turn it on in Preferences.

![Typing along a faint hint](images/hints.gif)

## Indent

Press Tab or space at the start of a line to indent. Dots and lines show the levels.

![Indented levels](images/indent.gif)

## `/` commands

Type `/` at the start of a line for tables, code, quotes, dates, templates and more. Notes in the `templates` folder appear in the list too.

![Making a table with /table](images/slash.gif)

## Check spelling and grammar

Press `check` to underline possible mistakes. Press an underline to see why and a suggested fix. It can miss tense and article errors.

![Reading why a phrase is marked](images/check.gif)

## Hide words

Select words and press `hide` (Ctrl+Shift+H). With nothing selected, it reveals all hidden words, and pressing it again hides them.

![Revealing hidden words](images/hidden.gif)

## Pen

Switch to `pen` to draw circles and arrows. Drawings can be selected and moved.

![Drawing with the pen](images/pen.gif)

## Graph map

See notes connected by `[[links]]` as a map. Click a name to open that note.

![Moving the graph map](images/graph.gif)

## Themes and paper

Themes: light, dark, gray and green. Paper: plain, grid, crosses or dots.

![Four themes](images/themes.png)

## More

| Action | What it does |
| --- | --- |
| `find` | Search notes and lines |
| index | Notes and folders; `+ today` makes today's note |
| `#tag` | Tag a note |
| `~~text~~` | Strikethrough (Ctrl+Shift+X) |
| Clock | Hide the menus and show only your text |
| `copy` | Copy the whole note as Markdown |
| `image` | Save the whole note as an image in `images` |
| Ctrl+/ | List of shortcuts |
| Ctrl+, | Preferences: notes folder, text size, line width and more |
