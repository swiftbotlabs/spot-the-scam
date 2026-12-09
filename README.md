# Spot the Scam

**A fast, mobile-first game that trains your eye for modern scams and AI-powered deception.**

Phishing emails, smishing texts, lookalike URLs, crypto giveaways, deepfake livestreams, AI voice-clone
"family emergency" calls, QR phishing, romance / pig-butchering, fake tech support, too-good job offers,
invoice-change fraud (BEC), one-time-code interception, marketplace overpayment — plus a few genuinely
**safe** messages, because real life isn't always a trap.

You don't just guess "scam or safe." You **tap the exact words** that give a scam away — the fake deadline,
the lookalike domain, the gift-card demand — and you're scored on both your verdict *and* how many red flags
you actually caught.

![Spotting red flags on mobile](shots/mobile-2-inprogress.png)

## How to run

It's a single self-contained static page. No build step, no backend, no network calls, no tracking.

- **Open it:** double-click `index.html`, or open it in any modern browser.
- **Serve it:** drop the folder on any static host, or locally:
  ```
  python3 -m http.server 8000     # then visit http://localhost:8000
  ```

Works fully offline — all styles, logic and art are inline.

## How to play

1. Read the message.
2. **Tap the suspicious phrases** (keyboard: focus a highlighted phrase and press Enter/Space).
3. Call it **Safe** or **Scam** (keyboard: `S` for Safe, `K` for Scam).
4. Get a plain-English breakdown, build a streak, and download a shareable result card.

## Scam types covered (13 + safe)

| # | Type | What it teaches |
|---|------|-----------------|
| 1 | Phishing email | Off-brand domains, manufactured urgency |
| 2 | Smishing (SMS) | Tiny-fee traps, carrier impersonation |
| 3 | Lookalike / typosquat URL | Reading a domain right-to-left, `1`-for-`l` tricks |
| 4 | Crypto giveaway | "Double your money" is never real |
| 5 | Deepfake video giveaway | AI-cloned faces, looping "live" footage |
| 6 | AI voice-clone emergency | Cloned voices, gift-card demands, a family safe word |
| 7 | QR phishing (quishing) | Stickers over real signage, hidden URLs |
| 8 | Romance / pig-butchering | Love-bombing, secret platforms, "don't tell your bank" |
| 9 | Fake tech support | Web pages can't scan your PC; no real alert has a phone number |
| 10 | Too-good job offer | Fake-check / money-mule setups |
| 11 | Invoice / payment-change (BEC) | Sudden bank-detail changes, verify by phone |
| 12 | Bank / OTP interception | Never read out a one-time code; no "safe account" |
| 13 | Marketplace overpayment | "Accidental" overpayment + refund-the-difference |
| — | Legit messages | What a *real* delivery note, bank alert and password reset look like |

## Accessibility

- WCAG-AA contrast, bright marks on a dark ground.
- Full keyboard operation (flag phrases, choose a verdict, advance).
- ARIA roles/labels on interactive phrases and live regions for feedback.
- Respects `prefers-reduced-motion`.
- Mobile-first, responsive from ~320px up.

## Privacy

No accounts, no analytics, no trackers, no external fonts or CDNs, no data stored or transmitted.
The result-card image is generated in your browser and saved only when you choose to download it.

---

Built by **Swift Bot Labs**. The scenarios are simulated and safe; the lessons are real. MIT licensed — see `LICENSE`.
