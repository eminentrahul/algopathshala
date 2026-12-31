# AlgoPathshala 📚

**Learn DSA in your own language — Listen, Watch, Read, Code.**

## ▶️ Live demo

**[algopathshala.netlify.app](https://algopathshala.netlify.app/)**
(also on GitHub Pages:
[eminentrahul.github.io/algopathshala](https://eminentrahul.github.io/algopathshala/))

Free to use, no sign-up.

AlgoPathshala is a free, interactive website for learning Data Structures & Algorithms:

- **19 concepts** with interactive animations you can play, pause, step and scrub
- **Listen / Watch / Read** modes for every concept, with captions and transcripts
- **Local languages** — English and Hindi fully built in, UI in India's scheduled languages
- **114 coding tests** at Beginner / Intermediate / Advanced levels (JavaScript and Python runnable in the browser; Swift, Java and C++ templates)
- **190 objective questions** — a 10-question quiz for every concept, with instant results, correct answers and explanations (English + Hindi), saved best scores and XP
- **Topic-wise mixed tests** — 15 shuffled questions per topic (4 topics), drawn across all its concepts, 15-minute timer with auto-submit, fresh set on every attempt
- **Full mock test** — 30 questions across all 19 concepts, interview-style, 30-minute timer with auto-submit, fresh set on every attempt
- **Real-time use cases** with hands-on live simulations
- **Profile, 24 milestone badges**, and downloadable topic-wise **PDF certificates**

## How it works

This repository is the static build: a single self-contained `index.html`
(markup, styles and scripts inline) plus this README. There is no build
step and no server — Netlify publishes the repository root as configured in
`netlify.toml`, and GitHub Pages serves the same files.

Motion uses [transitions.dev](https://transitions.dev) free recipes (button press and hover, panel reveal, text states swap, texts reveal, success check, toast entrance) adapted as CSS motion tokens, with full `prefers-reduced-motion` support.

Progress, badges and profile details are saved in your browser
(local storage), so they stay on the device and browser where you earned
them — they do not sync across devices, and clearing site data resets them.

## Run it locally

Clone the repo and open `index.html` in a browser, or serve the folder:

```bash
git clone https://github.com/eminentrahul/algopathshala.git
cd algopathshala
python3 -m http.server 8000
# then open http://localhost:8000
```

Serving over HTTP (rather than `file://`) is recommended so browser storage
and media features behave the same as on the live site.

## Contributing

Issues and pull requests are welcome — bug reports, wording or translation
fixes, and accessibility improvements especially. Because the app ships as
one file, please keep changes focused and check them in a browser at both
desktop and mobile widths, in light and dark mode, before opening a PR.
