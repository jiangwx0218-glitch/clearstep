# Devpost submission copy — ClearStep

> Copy each section into the matching Devpost field. Replace the bracketed items
> (Submission ID, links, age division) before submitting.

---

## Project title

ClearStep

## Tagline

Turn an overwhelming assignment into one clear step at a time.

## Inspiration

Every student knows the moment: you open the assignment brief and it's a wall of
dense text — command words buried in long sentences, requirements scattered across
paragraphs, a deadline somewhere in the middle. For students with dyslexia or ADHD,
for students studying in a second language, and honestly for anyone who is tired or
anxious, that wall is where procrastination starts. The problem usually isn't the
work itself. It's not knowing what the task is really asking, or where to begin.

We wanted a tool that does the first, hardest step for you: reading the brief and
handing back a calm, honest answer to "what do I actually have to do, and what's
the smallest first step?" — without sending a student's schoolwork to yet another
cloud service.

## What it does

Paste any assignment brief, rubric, or lecture text into ClearStep and it instantly
produces:

- **"What this is really asking"** — a three-sentence summary extracted from your
  own text, plus readability metrics: reading time, Flesch score, sentence length,
  and complex-word share, so you know what you're up against.
- **Key terms** — the repeated concepts that matter, each tappable to see the exact
  sentence it came from.
- **A step-by-step plan** — ClearStep detects the actual requirements in the brief
  (command verbs like *compare*, *evaluate*, *include*, plus obligation cues like
  *must* and *due*), splits compound requirements into smaller steps, estimates
  minutes for each, and adds a practical tip. Every step is tickable, with a
  progress bar.
- **Accessible reading tools** — adjustable text size, line and letter spacing,
  dark mode, high contrast, a reading ruler that follows your pointer, a focus mask
  that dims everything except a few lines, and text-to-speech with adjustable speed.
- **Focus mode & wellbeing tools** — one step on screen at a time, a gentle
  15/25-minute focus timer with 5-minute breaks, and a guided breathing reset for
  when you're stuck.
- **Export** the plan as Markdown or print it. Progress auto-saves on the device.

Three built-in samples (history essay, science lab report, dense lecture notes)
let anyone see it work in one click.

## How we built it

ClearStep is a single self-contained HTML file — vanilla HTML, CSS, and JavaScript,
with no frameworks, no build step, no API keys, and no network requests. Double-click
it and it runs, offline, on any device including a school Chromebook.

The analysis is transparent, on-device language processing:

- Sentence segmentation and stop-word filtering
- Keyword-frequency scoring (with requirement-cue and position weighting) for
  extractive summarisation
- Repeated-term and capitalised-phrase extraction for key terms, with in-context
  sentences
- Command-verb + obligation-cue matching to detect requirements and build the
  checklist, with heuristic time estimates
- Flesch readability and syllable counting for the difficulty metrics
- The browser's built-in Web Speech API for text-to-speech
- `localStorage` for saving the plan, progress, and reading settings

We deliberately chose extractive, rule-based analysis over a cloud LLM: the summary
can never invent a requirement that isn't in the brief, it costs nothing to run,
it works with no internet, and a student's text never leaves their device.

## Challenges we ran into

- **Splitting compound requirements.** "Compare two historians and evaluate which
  argument is more convincing" is two tasks, not one. Getting the splitter to break
  these apart without mangling sentences took several iterations.
- **Honest difficulty metrics.** Readability formulas are easy to compute and easy
  to over-claim; we present them as guidance ("dense academic text — take it in
  small pieces"), not as a grade-level verdict.
- **Accessibility that actually helps.** A ruler or mask that lags behind the
  pointer is worse than none. We tuned pointer tracking, added touch support,
  keyboard focus states, ARIA labels, and reduced-motion handling.
- **Fallbacks.** Some briefs contain no explicit command verbs. Instead of showing
  an empty plan, ClearStep falls back to a sensible generic scaffold (understand →
  gather → outline → draft → check → submit).

## Accomplishments that we're proud of

- A complete, genuinely usable product in one file that works offline with zero setup.
- Privacy by architecture, not by policy: there is literally no server to send text to.
- One tool that serves all three Ryze tracks at once — AI-assisted understanding,
  accessible reading, and calmer, more productive study.
- A design that feels calm instead of gamified: warm paper tones, clear typography,
  and a first step that is deliberately tiny ("re-read and highlight — 5 minutes").

## What we learned

- The barrier for many students is task comprehension and initiation, not ability.
  Shrinking the first step matters more than adding features.
- Extractive methods have a real advantage in education: traceability. Students and
  teachers can see exactly where every requirement came from.
- Accessibility features (spacing, ruler, mask, speech) help *everyone* when text
  is dense — they shouldn't be buried in a settings menu.

## What's next for ClearStep

- PDF and photo input (OCR) so paper handouts work too
- Multi-language briefs, starting with the languages most common in our schools
- A teacher mode: check a brief's readability and requirement clarity *before*
  publishing it to students
- Optional on-device LLM summarisation where browsers support it, keeping the
  same no-upload guarantee
- Calendar export for step deadlines

## Built with

- HTML5
- CSS3 (custom properties, responsive grid, print stylesheet)
- Vanilla JavaScript (ES2020)
- Web Speech API (speechSynthesis)
- localStorage
- Flesch Reading Ease / syllable-counting heuristics
- Client-side NLP heuristics (extractive summarisation, keyword extraction,
  requirement detection)

## Submission checklist (delete before submitting)

- [ ] Ryze Submission ID: `[INSERT]`
- [ ] Age division: `[INSERT]`
- [ ] Demo video (2–3 min, YouTube/Vimeo): `[INSERT LINK]`
- [ ] Public code repository or live demo link: `[INSERT LINK]`
- [ ] Screenshots uploaded (main view, focus mode, dark/high-contrast)
