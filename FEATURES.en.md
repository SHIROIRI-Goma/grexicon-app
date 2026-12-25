# grexicon

**See how your sentences work, as you write them.**
A plain text editor for learning English.

[日本語](FEATURES.md)

![The grexicon editor](images/hero.png)

## Parts of speech, in colour

Nouns, verbs, adjectives, adverbs, prepositions and conjunctions are coloured as you type. Use the list at the bottom to show only the kinds you care about, or turn colour off and keep just the words.

![Switching word colours](images/pos.gif)

## Phrasal verbs, connected

Even when a phrasal verb is split, as in `turn … down`, a fine line ties its two halves together. It stays connected across a line break.

![A line joining split phrasal verbs](images/phrasal.gif)

Parts of speech and phrasal verbs are detected automatically, so some are missed or mistaken.

## A dictionary at hand

Rest the pointer on a word to see its meaning. Grab the panel and it becomes a sticky note you can leave anywhere on the page.

![Looking up a word and keeping it as a note](images/dictionary.gif)

The dictionary is English–Japanese. The built-in one is compact; you can import [Eijiro text data](https://booth.pm/ja/items/777563), sold separately, for far more detail.

## Writing hints

Turn on `hint` at the right edge, and when you pause at the end of a line, a likely word appears in faint letters. There is no key to accept it: it is a cue for you to type yourself. Hints are off until you turn them on.

![Typing out a faintly suggested word](images/hints.gif)

## A beautiful, simple interface

grexicon aims for a simple interface with careful typography. The text sits in the middle with plenty of space around it. The controls are a few small words at the right edge, and their descriptions appear only when you point.

![Grid and line numbers up close](images/type.png)

![English and Japanese on the same lines](images/type-mixed.png)

### Text size and line length

In Preferences, choose from four text sizes and three line lengths.

![Switching text size and line length](images/length.gif)

### Four themes, four papers

light, gray, green and dark. Pick any background you like: plain, grid, cross or dot.

![The four themes](images/themes.png)

![The four papers](images/grids.png)

### Concentrate on writing

Press the clock at the top right and the whole interface disappears, so you can concentrate on writing.

![Pressing the clock to hide the interface](images/focus.gif)

## Think in layers

Press Space or Tab at the start of a line to indent it. Dots and lines show what belongs to what.

![Guides appearing as lines are indented](images/indent.gif)

## Templates with `/`

Type `/` at the start of a line to list your templates. `daily` comes ready-made and lays out today’s date and a few headings. Put a note in the `templates` folder to add your own.

![Calling up the daily template with / and starting to write](images/template.gif)

## Plain Markdown underneath

The layers you make with Space or Tab are how grexicon shows your text. Underneath, they are saved as ordinary Markdown lists, so the file opens as it is in other editors and Markdown apps. Quotes, code blocks, bold and italic are standard Markdown too.

**What you write**

```text
look into
  We will look into it.
    investigate
    examine
  Ask before you decide.
```

**The saved `.md`**

```markdown
look into
- We will look into it.
    - investigate
    - examine
- Ask before you decide.
```

Other apps may show `[[links]]` and `#tags` as plain text, depending on what they support. Pen marks are not part of the `.md` file.

## Jot and doodle

Switch to the pen to circle a phrase or doodle in the margin. Tap a drawing to select it, then drag it wherever you like. Drawings are there to tie a word to a picture.

![Pen marks on a note](images/pen.png)

![Drawing a flower and moving it](images/pen.gif)

## Save a note as an image

Press `image` at the right edge to turn the whole note into a PNG. Long notes are split into several pictures. They are saved in the `images` folder inside your notes folder, which then opens. Handy for keeping your own record.

![Saving a note as an image and viewing it](images/image.gif)

## Files

There are folders, pinned folders, search, `[[links]]` and `#tags`, too.

![The note index](images/index.png)

![Searching every note](images/find.gif)

## Everything stays local

Each note is one `.md` file on your own computer. Nothing is sent anywhere. Development will stay local-first.

## Install

grexicon is available for Windows. Download it from “Releases” on this page. See the [README](README.md) (in Japanese) for installation. A Mac version is planned.
