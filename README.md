# Minimalistic Review Formatter for Anki

**Edit Anki cards while reviewing. Bold, colour and highlight text in Anki without opening the editor.**

A simple, free Anki add-on for fixing typos and marking key facts right on the card.

![Demo: highlight text, change its colour, fix a typo and zoom in while reviewing Anki cards](images/demo.gif)

**Install code:** `1705007196` · [View it on AnkiWeb](https://ankiweb.net/shared/info/1705007196)

## What it does

### 🖍️ Highlight, bold and colour text in Anki

Drag over any text during a review and a small toolbar appears. Bold it, colour it, highlight it, or clear the formatting. Changed your mind? Select the text again and click the rubber to remove its formatting.

![Formatting toolbar for bold, text colour and highlight on an Anki card](images/1-format.png)

### ✏️ Edit cards during review

Double-click a word and type to fix it on the card. Press Enter to save. Changes are saved to the note, and you can undo them with Edit > Undo.

![Fixing a typo directly on an Anki card during review](images/2-edit.png)

### 🧩 Edit cloze cards during review

Show the answer and double-click the sentence. The `{{c1::…}}` symbols appear in grey while you type, so you can change which words are hidden or add a hint. They disappear again when you save.

![Editing the cloze symbols directly on an Anki card during review](images/4-cloze.png)

### 🔍 Zoom in on the review screen

Click − or + in the top right corner to make cards bigger or smaller. Your zoom level is remembered.

![Zoom buttons on the Anki review screen](images/3-zoom.png)

## How to install

1. Open Anki on your computer.
2. Go to **Tools > Add-ons > Get Add-ons**.
3. Paste the code `1705007196` and click OK.
4. Restart Anki.

There's nothing to set up. Start reviewing and drag over some text.

## Shortcuts

| Action | How |
|---|---|
| Edit a word | Double-click it |
| Add text to a field | Double-click blank space next to it |
| New line while typing | Shift+Enter |
| Save | Enter, Esc or click elsewhere |
| Hide a word on a cloze card | Show the answer, double-click the word and type `{{c1::word}}` |
| Zoom in, out or reset | Ctrl and =, - or 0 (Cmd on a Mac) |

To turn off double-click typing or the zoom buttons, go to **Tools > Add-ons > Review Formatter > Config**, then restart Anki.

## Common questions

**How do I edit an Anki card while reviewing?**
Install the add-on, then double-click the word you want to change. Type the fix and press Enter.

**How do I highlight text in Anki?**
Drag over the text during a review, then click the highlighter in the toolbar. The arrow next to it changes the colour.

**Can I change a cloze deletion while reviewing?**
Yes. Show the answer, double-click the sentence and edit the `{{c1::…}}` around a word. Typing `{{c2::…}}` where there was no c2 also adds a new card, just like in Anki's editor.

**Does it work on AnkiMobile or AnkiDroid?**
No, add-ons only run on the computer version of Anki. The changes you make do sync to your phone.

**Which Anki versions does it support?**
Anki 2.1.50 and later. It has been tested on several versions from 2.1.54 to 26.11.

**What can't it do?**
You can't type on the question side of a cloze card, because that would give away the answer. Bold, colour and highlight work on both sides. Formulas and sound buttons can't be edited on the card, but the words around them can. Text that comes from the card template can't be changed on the card.

## Feedback and support

- 💬 Found a bug or got an idea? [Leave a comment on AnkiWeb](https://ankiweb.net/shared/review/1705007196).
- 🤖 Use Claude, and want to ask it about a card while you review? Have a look at my other free add-on, [Highlight & Ask](highlight-and-ask/README.md).
- ☕ This add-on is free, and I'm just happy if it makes your reviews a little easier. If you ever feel like [buying me a coffee](https://buymeacoffee.com/kennylnx), that's very kind of you, and it's completely optional. Thank you for giving it a try!
