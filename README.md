# PlainTalk AI

**Free, privacy-first health literacy tool. Upload a medical document, get plain English back.**

→ [plaintalkai.netlify.app](https://plaintalkai.netlify.app)

---

## The problem

9 in 10 Americans struggle to understand standard medical information. Patients leave appointments with discharge summaries, lab results, and prescription instructions written for clinicians — not people. The result is missed medications, skipped follow-ups, and preventable hospital readmissions.

## What PlainTalk does

Upload a photo or PDF of any medical document. PlainTalk anonymizes it on your device, sends it to Claude, and returns:

- **Plain-English summary** of your diagnosis and care plan
- **Glossary** of medical terms in language you can actually use
- **Medication schedule** laid out by time of day
- **Lab result explanations** with normal-range context
- **Questions to ask your doctor** at your next visit

Supports 10 languages and three reading levels (6th grade, general adult, health professional).

## Privacy

All anonymization happens in your browser before anything leaves your device. Names, dates of birth, MRNs, SSNs, phone numbers, emails, and addresses are stripped client-side. Nothing is stored. No account required. Every session is ephemeral.

## Tech

Single-file HTML/CSS/JS app. No framework, no build step, no backend, no database.

- PDF text extraction via [pdf.js](https://mozilla.github.io/pdf.js/)
- Medical document translation via [Anthropic Claude API](https://www.anthropic.com)
- Deployed on [Netlify](https://netlify.com)

## Run it locally

Download `index.html` and open it in any browser. You'll need an [Anthropic API key](https://console.anthropic.com) to run translations.

## Why open source

PlainTalk is built for patients who can't afford health navigators or medical interpreters. Making the code open means anyone — a clinic, an NGO, a student developer — can deploy their own version for their community.

## Contributing

Issues and PRs welcome. Especially interested in:
- Additional language support
- Improved anonymization coverage
- Accessibility improvements

## License

MIT
