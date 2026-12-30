# Highlight & Ask: ask AI about your Anki cards while reviewing

**Highlight text or part of an image on an Anki card, type a question and get an explanation from Claude while you review.**

🤖 **It currently only supports Claude**, so you need a Claude account. Would you like it to work with another AI? I'm happy to support others depending on demand, so let me know [in the comments](https://ankiweb.net/shared/review/2021437803).

A simple, free Anki add-on for the cards that make you go "but why?". It works with the Claude app and with claude.ai, and you don't need an API key.

![Demo: highlight text on an Anki card, ask Claude AI about it, then draw a box on an image and ask about that](images/demo.gif)

**Install code:** `2021437803` · [View it on AnkiWeb](https://ankiweb.net/shared/info/2021437803)

*The chat window in the pictures is a simplified drawing of Claude, with example answers.*

## What it does

### 🖍️ Ask about text, or 🖼️ part of an image

<img src="images/ask-text.png" alt="Highlighting text on an Anki card and asking Claude about it" width="49%"> <img src="images/ask-image.png" alt="Dragging a box over part of an image on an Anki card to ask about it" width="49%">

**Text:** drag over any words, or double-click one. **Images:** drag a box over just the part you mean, on a diagram, X-ray, graph or histology slide. A small type bar appears right there, so type your question and press Enter. Changed your mind? Press Esc or click ✕.

### 👀 Claude sees the card, not just the words

Your question goes over with a picture of the card, and the part you marked stands out. Press Ctrl+V (Cmd+V on a Mac), then Enter, and read the answer. In a new chat in the Claude app, your question is already typed in for you.

![Picture of the Anki card with the highlight, and an AI explanation below it](images/3-answer.png)

### 📚 Ask in your own Claude projects

Click the name in the type bar to choose a new chat, a project or one ongoing chat. In a project, Claude can use the lecture slides and notes you uploaded there.

![Choosing which Claude project gets the question](images/4-project.png)

## How to install

1. Open Anki on your computer.
2. Go to **Tools > Add-ons > Get Add-ons**.
3. Paste the code `2021437803` and click OK.
4. Restart Anki.

Then start reviewing and highlight something. The first time you ask, it wants to know if you use the Claude app or your browser. That's all the setup there is.

## Shortcuts

| Action | How |
|---|---|
| Ask about the highlighted text | Highlight it, type, press Enter |
| Ask about part of an image | Drag a box over it, type, press Enter |
| Ask about the whole card | C |
| Bring back your last question | ↑ in the empty type bar |
| Close the type bar | Esc |

To change the key, your projects or where Claude opens, go to **Tools > Highlight & Ask settings**.

## Common questions

**Does it work with ChatGPT, Gemini or other AIs?**
Not yet. It currently only supports Claude, and I'm happy to support others depending on demand. If you'd like that, tell me which one [in the comments](https://ankiweb.net/shared/review/2021437803).

**How do I ask Claude about an Anki card?**
Install the add-on, highlight the part you don't understand during a review, type your question and press Enter. Claude opens, and you paste the picture of your card there.

**Do I need an API key?**
No. You need a Claude account, and the add-on opens the Claude app or website you already use.

**Does it send my cards anywhere?**
Not by itself. It puts a picture of the card on your clipboard and opens Claude. In a new chat in the Claude app, it also fills in your question. Nothing is sent until you press Enter there.

**How do I use it with a Claude project?**
Click the name in the type bar, choose **Add a Claude project or chat**, then drag the project from Claude onto the window or paste its link.

**Can I ask about images and image occlusion cards?**
Yes. Drag a box over the part you mean.

**Does it work on AnkiMobile or AnkiDroid?**
No, add-ons only run on the computer version of Anki.

**Which Anki versions does it support?**
Anki 23.10 and later. It has been tested on 23.12, 24.11, 25.09 and 26.11.

**Is it made by Anthropic?**
No. It's an independent add-on that isn't made or endorsed by Anthropic, the company behind Claude. Claude can also get things wrong, so check anything important against your notes.

## Feedback and support

- 💬 Found a bug or got an idea? [Leave a comment on AnkiWeb](https://ankiweb.net/shared/review/2021437803).
- 🖍️ Want to fix and format cards while you review too? Have a look at [Minimalistic Review Formatter](../README.md).
- ☕ This add-on is free, and I'm just happy if it helps a tricky card finally make sense. If you ever feel like [buying me a coffee](https://buymeacoffee.com/kennylnx), that's very kind of you, and it's completely optional. Thank you for giving it a try!
