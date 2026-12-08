<p align="center">
  <img src="assets/logo-512.png" alt="LeXplume Semantic Fold logo" width="88">
</p>

<h1 align="center">LeXplume</h1>

<p align="center"><strong>Turn the words you come across into words you remember.</strong></p>

<p align="center">
  Found an unfamiliar word in a paper or article? Save it with its sentence.<br>
  LeXplume streams an explanation for your field and lets FSRS schedule the reviews. For English and French.
</p>

<p align="center">
  <a href="https://lexplume.com/#early-access"><img src="https://img.shields.io/static/v1?label=Early%20Access&message=Invite-only&color=584E43&labelColor=F5F0EA&style=flat-square" alt="Early Access: Invite-only"></a>
  <img src="https://img.shields.io/static/v1?label=Storage&message=Local-first&color=2C2925&labelColor=F5F0EA&style=flat-square" alt="Local-first storage">
  <img src="https://img.shields.io/static/v1?label=Review&message=FSRS&color=2C2925&labelColor=F5F0EA&style=flat-square" alt="FSRS spaced repetition">
  <a href="https://lexplume.com"><img src="https://img.shields.io/static/v1?label=Web%20%2F%20PWA&message=EN%20%C2%B7%20FR&color=2C2925&labelColor=F5F0EA&style=flat-square" alt="Web and PWA for English and French"></a>
</p>

<p align="center">
  <a href="https://lexplume.com/capture"><strong>Open the web app</strong></a> ·
  <a href="https://lexplume.com/">Website</a> ·
  <a href="https://lexplume.com/#early-access">Request Early Access</a> ·
  <a href="PRODUCT.md">Product logic</a> ·
  <a href="FAQ.md">FAQ</a> ·
  <a href="README.md">简体中文</a> ·
  <a href="README.fr.md">Français</a>
</p>

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/readme/en/hero-dark.webp">
    <img src="assets/readme/en/hero-light.webp" alt="Capture on a computer: a sentence from a paper with alignment selected. Review on a phone: the flipped card shows the meaning and the original sentence.">
  </picture>
</div>

<p align="center"><sub>Real interface screenshots · demo data</sub></p>

## Why LeXplume

| Common friction | How LeXplume solves it |
| --- | --- |
| **Lookups vanish and manual flashcards break reading flow** | Paste text or capture from a screenshot/photo, preview a quick full-sentence translation when helpful, tap a word for instant meaning and IPA, save it with its sentence, and move to the next sentence in one click. |
| **Generic dictionary entries miss field-specific meaning** | Stream a domain-aware explanation tailored to your field and source sentence, ask follow-ups, and keep the saved explanation locally for offline reading. |
| **Static word lists fade without real recall** | FSRS schedules flashcards, spelling, dictation and fill-in exercises right before you forget, paired with library-aware word recommendations across separate English and French vocabularies. |

## Three-step interactive demo

### 1. Capture: quick sentence preview, instant meaning and IPA

Paste English or French text, add a screenshot or take a photo. Preview a full-sentence translation when needed, tap a word for instant meaning, part of speech and IPA (supported for both English and French), then save with its sentence and jump straight to the next sentence in one click.

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/readme/en/demo-capture-dark.gif">
    <img src="assets/readme/en/demo-capture-light.gif" alt="Capture demo: paste a sentence from a paper, tap alignment, save it with its sentence and fill in IPA and meaning" width="540">
  </picture>
</div>

### 2. Understand: streaming domain explanation

Beyond dictionary definitions, AI streams an explanation anchored to your field and the original sentence so you see what the word means in your material. Ask follow-up questions anytime; once generated, the explanation stays saved locally.

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/readme/en/demo-understand-dark.gif">
    <img src="assets/readme/en/demo-understand-light.gif" alt="Understand demo: open alignment and stream an explanation tailored to bioinformatics" width="540">
  </picture>
</div>

### 3. Review: active recall with FSRS

FSRS schedules each review around your memory curve: the better you remember a word, the longer the interval. Practice with flashcards, spelling, dictation and fill-in exercises, and move straight to the next card after rating.

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/readme/en/demo-review-dark.gif">
    <img src="assets/readme/en/demo-review-light.gif" alt="Review demo: reveal a review card with meaning and sentence, rate recall and advance to the next card" width="540">
  </picture>
</div>

<details>
<summary>View static three-step overview (Capture · Understand · Review)</summary>

<img src="assets/readme/en/steps.webp" alt="The real Capture, Understand and Review screens: saving alignment, a bioinformatics explanation, and a review card with rating buttons">

</details>

## One word, two fields, two meanings

Set your field in Settings and domain explanations follow it. The same `alignment` is **sequence alignment** in bioinformatics and **model alignment** in machine learning. An explanation is saved once generated, so you can read it again offline.

<img src="assets/readme/en/domain.webp" alt="Two domain explanations of alignment: sequence alignment for bioinformatics, model alignment for machine learning">

## What you save shapes what you learn next

- **Next words, picked from your library.** Based on your field, the words you’ve saved and the ones you keep forgetting, LeXplume suggests 5 words you don’t have yet, at a basic, intermediate or advanced level. Nothing is added until you tap Add.
- **English and French, kept apart.** Turn on French in Settings and each language gets its own library, review queue and automatic meaning/IPA lookup; recommendations follow the language you’re studying. A review session covers one language, and turning French off only hides French words — it never deletes them.

<img src="assets/readme/en/grow.webp" alt="Three phone screens: words picked from your library, the English library, and the French library with FR markers">

## Quickstart & boundaries

<details>
<summary>30-second quickstart</summary>

1. Open [lexplume.com](https://lexplume.com) — no account is required for local use, and you can install it as an app (PWA) on desktop or phone.
2. Paste text or add a screenshot/photo in Capture, optionally preview a full-sentence translation, tap a word for instant meaning and IPA, save it, and continue to the next sentence in one click.
3. Set your field in Settings to get streaming domain explanations, then review due cards offline or online with FSRS.

</details>

<details>
<summary>Cloud AI vs. BYOK</summary>

- **AI is optional**: capture, your local library, JSON export and FSRS review all work without AI.
- **Cloud AI (Early Access accounts)**: Cloud AI is enabled separately for authorized accounts (quick sentence translation, streaming domain explanations, follow-up chat, word enrichment and recommendations) and has a daily usage limit.
- **Bring your own API key (BYOK)**: enter a compatible API key in Settings and verify it with the built-in connection test. Your key stays strictly on your device, is never synced or exported, and in browser-direct mode is sent only to the provider you choose.

</details>

<details>
<summary>Local-first & privacy boundaries</summary>

- **Stored on your device by default**: LeXplume is local-first — your vocabulary and review state live in browser storage on your device, and you can export or restore a JSON backup at any time.
- **Review offline**: once installed, capture from text, your library and review work offline. AI, cloud sync, online dictionary lookups and the first download of image-recognition files need a connection.
- **Optional cloud sync**: Early Access accounts can mirror supported records across computers and phones; local data and cloud accounts remain distinct choices.
- **Minimum data sent**: read the [privacy policy](https://lexplume.com/privacy) before turning on AI features. AI receives only what the current action requires.

</details>

## Early Access

Use it now. It’s free during Early Access. Local features work without an account. Invited accounts can turn on cloud sync. Cloud AI is enabled separately and has a daily usage limit.

- Accounts are currently invite-only and open to adults (18+) learning on their own.
- Request access by leaving your email on the [website](https://lexplume.com/#early-access). Applying doesn’t create an account or trigger a confirmation email.
- There are no paid plans yet. Pricing after Early Access has not been decided, so we don’t promise free forever.

## Where things stand

- The [web app](https://lexplume.com/capture) (1.0.0) is ready to use and can be installed like an app, featuring quick full-sentence translation preview, streaming domain explanations, instant meaning and IPA on word selection (English and French), and one-click next-sentence capture.
- The Android app is still in progress and not in the store yet. Public registration and payment are not open.
- LeXplume is not currently promoted in, or supported for, mainland China.
- See [ROADMAP.md](ROADMAP.md) for what’s next and [RELEASE_NOTES.md](RELEASE_NOTES.md) for releases.

## More

[Product and design logic](PRODUCT.md) · [FAQ](FAQ.md) · [Privacy](https://lexplume.com/privacy) · [Support](SUPPORT.md) · [Security](SECURITY.md) · [Feedback](CONTRIBUTING.md)

## About this repository

This is LeXplume’s public product-information repository: product notes, release notes, support material and approved screenshots. It does not contain the application source code, which stays private. Publishing these files grants no licence to the LeXplume app, name, visual identity or source code; see [NOTICE.md](NOTICE.md).

Use the issue forms for product suggestions that contain no personal data. Account questions go to [support@lexplume.com](mailto:support@lexplume.com), and security issues must be reported privately as described in [SECURITY.md](SECURITY.md).
