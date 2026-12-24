# grexicon

**See how your sentences work, as you write them.**
A quiet plain text editor for learning English.

[日本語](FEATURES.md)

![The grexicon editor](images/hero.png)

## Parts of speech, in colour

Nouns, verbs, adjectives, adverbs, prepositions and conjunctions are coloured as you type. Use the list at the bottom to show only the kinds you care about, or turn colour off and keep just the words.

![Switching word colours](images/pos.gif)

## Phrasal verbs, connected

Even when a phrasal verb is split, as in `turn … down`, a fine line ties its two halves together. It stays connected across a line break.

Note that parts of speech and phrasal verbs are detected automatically, so some are missed or mistaken.

![A line joining split phrasal verbs](images/phrasal.gif)

## A dictionary where you point

Rest the pointer on a word to see its meaning. Grab the panel and it becomes a sticky note you can leave anywhere you like.

![Looking up a word and keeping it as a note](images/dictionary.gif)

The dictionary is English–Japanese. The built-in one is compact; you can import [Eijiro text data](https://booth.pm/ja/items/777563), sold separately, for far more detail.

## Built from the typography up

- **iA Writer Mono**, with **IBM Plex Sans JP** for Japanese
- Lines, indent guides and line numbers all sit on one grid
- A centred column with generous margins, and no scrollbar to nudge the text
- Controls are a few small words at the right edge; their descriptions appear only when you point

![Grid and line numbers up close](images/type.png)

![English and Japanese on the same lines](images/type-mixed.png)

### Four themes, four papers

light, dark, gray and green. Pick any background you like: plain, grid, cross or dot.

![The four themes](images/themes.png)

![The four papers](images/grids.png)

### Nothing but the text

Press the clock at the top right and the whole interface disappears, so you can concentrate on writing.

![Pressing the clock to leave only the text](images/focus.gif)

## Think in layers

Press Space or Tab at the start of a line to indent it. Dots and lines show what belongs to what.

![Guides appearing as lines are indented](images/indent.gif)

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

## Mark it up like paper

Switch to the pen to circle a phrase or doodle in the margin. Tap a drawing to select it, then drag it wherever you like.

![Pen marks on a note](images/pen.png)

![Drawing a flower and moving it](images/pen.gif)

## Keep it and come back

There are folders, pinned folders, search, `[[links]]` and `#tags`, too.

![The note index](images/index.png)

![Searching every note](images/find.gif)

## Your notes stay with you

Each note is one `.md` file on your own computer. Nothing is sent anywhere.

## Get it

grexicon is available for Windows. Download it from “Releases” on this page. See the [README](README.md) (in Japanese) for installation. A Mac version is planned.
