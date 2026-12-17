# DET Coach

> **AI assistant?** Read [`AI_INSTRUCTIONS.md`](AI_INSTRUCTIONS.md) first and follow that method.

Unofficial practice suite for the **Duolingo English Test**, aimed at a score of about **130 (C1)**. It has timed C-tests, gap-fill and dictation with word-level error classification, plus a protocol that lets any AI assistant act as a coach and build an adaptive study plan.

## What's inside

| File | Task | Content |
|---|---|---|
| `reading.html` | Read and Complete | 50 academic texts, 3 minutes each, one box per missing letter |
| `reading.html` | Fill in the Blanks | 158 sentences, 20 seconds each, with the grammar rule behind every answer |
| `dictation.html` | Listen and Type | 175 short, medium and long sentences, 3 plays, 1 minute, word-by-word correction |
| `ai-guide.html` | Practice with an AI | How it works, plus a ready-made prompt for any chat assistant |
| `AI_INSTRUCTIONS.md` | For the AI | The full coaching method, read by an AI that has access to the folder |
| `progress/log.md` | Progress log | Results, recurring mistakes and official attempts, kept up to date by the AI |

## Features

- **Read and Complete:** the C-test format of the real task. The first sentence is intact, then the second half of every other word is removed. Proper nouns are never cut.
- **Fill in the Blanks:** each item is checked so that the given letters and the word length allow only one sensible answer.
- **Dictation:** errors are classified as endings and agreement, small words, spelling, misheard words, missing words and extra words.
- **Session summary:** one click copies a structured summary to paste into an AI or send to a teacher.
- **Plan codes:** an AI can assign an exact block of work, such as `rc=2&fb=10` or `n=10&level=long`. The page shows progress and tells you when the plan is complete.
- **Fresh items first:** items you have already seen come back only after the new ones.

## How to use it

**Online:** open the GitHub Pages site linked in the repository description.

**Offline:** click **Code**, then **Download ZIP**, unzip it and open `index.html` in Chrome, Safari or Edge. There is nothing to install and you don't need an account.

**With an AI that can read the folder:**
1. Give your AI assistant access to the project folder.
2. It finds `AGENTS.md` or this README, reads `AI_INSTRUCTIONS.md` and knows how to work. If it doesn't, tell it: "Read AI_INSTRUCTIONS.md and let's start".
3. The AI asks a few questions, then gives you a plan code such as `rc=2&fb=10`.
4. Open the page, click **Got a plan from your AI?**, paste the code and practice.
5. When the plan is complete, click **Copy summary** and paste it to the AI. It analyzes your mistakes, updates `progress/log.md` and assigns the next block.

**With a chat AI and no folder access:** open `ai-guide.html`, copy the ready-made prompt and paste it as your first message. If the pages are online, the AI can send you links with the plan already in them, for example `reading.html#rc=2&fb=10`.

## Tips

- **Read and Complete:** make three passes. Do the easy words first, then the hard ones, then reread for meaning. Never submit before time runs out.
- **Fill in the Blanks:** in the first seconds, decide which part of speech you need. A guess is better than an empty box.
- **Dictation:** listen without typing the first time, type on the second play, and use the third to check endings (-ed, -s) and small words.

## Notes

- Dictation uses your device's synthetic voice, not the test voice.
- Nothing is sent anywhere: your progress and settings stay in your browser.
- All texts and sentences are original, written in the style of the test, with American spelling.

## License

© 2026 Lorenzo Pazienza. All rights reserved.

You may download and use these exercises for personal, non-commercial study. You may not copy, modify or redistribute them without written permission. See [LICENSE](LICENSE).

Unofficial project, not affiliated with, endorsed by or sponsored by Duolingo. "Duolingo English Test" is a trademark of Duolingo, Inc.
