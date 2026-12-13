# ClearStep

**Turn an overwhelming assignment into one clear step at a time.**

ClearStep takes a dense assignment brief, rubric, or lecture text and turns it into:

- a short **"what this is really asking"** summary, pulled from your own text
- the **key terms** that matter, each shown in context from the original
- a calm, **timed, tickable step-by-step plan** built from the actual requirements in the brief
- **readability metrics** (reading time, Flesch score, sentence length, complex-word share)
- a **focus mode** that shows one step at a time, a gentle Pomodoro timer, and breathing breaks

It is built for students who find walls of text hard to start: dyslexia, ADHD, anxiety,
or studying in a second language.

## Run it

There is nothing to install.

- **Double-click `index.html`** — it opens in any modern browser and works fully offline.
- Or serve the folder with any static host (GitHub Pages, Netlify, Vercel…) for a public demo link.

No build step, no dependencies, no API keys, no account.

## How to use

1. Paste an assignment brief or lecture text (or tap one of the three built-in samples).
2. Press **Make my clear plan**.
3. Read the summary and key terms, then work the checklist — or switch to **Focus mode**
   and do one step at a time with the timer.
4. Export the plan as Markdown, or print it.

## Features

**Understanding the task**
- Extractive summary: sentences are scored by keyword frequency, requirement cue words
  ("must", "include", "due"…), and position; the top three are shown in original order.
- Key-term extraction: repeated significant words and capitalised phrases, with the
  sentence they came from shown on tap.
- Requirement detection: sentences containing command verbs (compare, evaluate, analyse…)
  plus obligation cues become checklist steps; compound requirements are split into
  smaller steps, each with an estimated time and a practical tip.
- Readability: Flesch Reading Ease, approximate grade level, reading time,
  average sentence length, and complex-word percentage.

**Accessible reading**
- Adjustable text size, line spacing, and letter spacing
- Light / dark theme and a high-contrast mode
- Reading ruler that follows your pointer
- Focus mask that dims everything except a few lines
- Text-to-speech for the summary and the plan, with adjustable speed (Web Speech API)
- Keyboard friendly, visible focus outlines, ARIA labels, reduced-motion support

**Wellbeing & productivity**
- Focus mode: one step on screen, Done / Skip, progress bar
- Gentle focus timer (15 / 25 min sprints, 5 min break)
- Guided breathing break (4-4-4-4) with an animated circle
- Progress and settings auto-save in `localStorage`
- Export plan as Markdown; clean print layout

## How it works (honestly)

ClearStep uses **transparent, on-device language heuristics**, not a cloud AI model:

- sentence segmentation and stop-word filtering
- keyword-frequency scoring for summarisation and term extraction
- command-verb + obligation-cue matching for requirement detection
- standard readability formulas (Flesch / Flesch–Kincaid style syllable counting)
- the browser's built-in **Web Speech API** for text-to-speech

That is a deliberate design choice: it works offline, on a school Chromebook, with
zero cost and zero setup — and the summary can never hallucinate requirements that
aren't in the brief, because every line shown comes from the student's own text.

## Privacy

**Your text never leaves your device.** There is no server, no analytics, no tracking,
and no network request of any kind. The pasted text, plan, progress, and settings are
stored only in your browser's `localStorage`, and the Clear button wipes them.

## Ryze Hacks 2026 track fit

| Track | How ClearStep fits |
|---|---|
| **AI in Education** | On-device NLP turns briefs into structured, personalised study plans. |
| **Accessible Education** | Ruler, focus mask, spacing controls, contrast, and speech for diverse readers. |
| **Student Wellbeing & Productivity** | Small timed steps, focus sprints, breathing breaks, visible progress. |

## Tech

Single-file HTML/CSS/JavaScript (`index.html`). No frameworks, no CDNs, no fonts to
download — so it loads instantly and never breaks offline.

## Limitations & next steps

- Heuristics work best on English text with explicit requirement sentences;
  a brief with no command verbs falls back to a sensible generic scaffold.
- Next: PDF/photo input (OCR), multi-language briefs, teacher mode for checking
  brief readability before publishing, and optional on-device LLM summarisation
  where the browser supports it.

## License

MIT — free for any student or school to use and adapt.
