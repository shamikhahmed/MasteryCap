<!-- capricorn:top (written by capricorn-lab/scripts/sync-docs.mjs) -->
# MasteryCap

**Learn it properly, one step at a time.** Learn trading and software step by step, in English or Roman Urdu.

![A stack of cloth-bound books with a brass coin](assets/pitch/object.webp)

**Version:** 51.11.1 · [Open MasteryCap](https://shamikhahmed.github.io/MasteryCap/) · [Presentation](https://shamikhahmed.github.io/MasteryCap/pitch.html) · [Example days](https://shamikhahmed.github.io/apps/masterycap/)

<p><img src="assets/pitch/1.webp" alt="A campus, not a feed." width="200"> <img src="assets/pitch/2.webp" alt="A campus, not a feed." width="200"> <img src="assets/pitch/3.webp" alt="English or Roman Urdu." width="200"> <img src="assets/pitch/4.webp" alt="Practise before it costs you." width="200"></p>

Pictures show made-up sample data.

MasteryCap is educational. Nothing here is financial advice. Certificates are self-issued and not accredited.

<!-- /capricorn:top -->

## School path
1. **Learn** — Craft courses + Markets tracks; quizzes unlock weeks; exams local-only.
2. **Practice** — paper trade sim + HTTP Lab / editor + Charts / Daily review / Hasil.
3. **Graduate** — process gates (exam + sim process / project checklist). Cert = self-issued, not accredited.
4. **How-to hub** — after ready: open a real account, start micro size (checklists, not tips).

## Tabs
- **Today** — continue + guided session + study due
- **Campus** — Software Craft / Markets / Money enroll
- **Practice** — study desk, HTTP Lab, Charts, review, Hasil, paper sim
- **Records** — profile, transcript/projects, certificates, backup

## Honest claim
Literacy + risk frameworks + process reps. Completing the school ≠ salary from charts.
Closest long-horizon path = Investing → Spot compounding. See [CONTENT-GAPS.md](CONTENT-GAPS.md).

## Run locally
```
npx serve .
# or
python3 -m http.server 8080
```
Open on phone (same Wi-Fi) or desktop. Hard-reload after SW cache bumps.

## Deploy to GitHub Pages
1. Push this folder to a GitHub repo.
2. **Settings → Pages → Deploy from a branch** → `main` / root.
3. Open `https://<user>.github.io/<repo>/`.
4. Phone: **Share → Add to Home Screen**.

`.nojekyll` included so Pages serves files as-is.

## Data & privacy
- `localStorage` namespace `masterycap:` only. Nothing leaves the device.
- Backup: Home avatar → Settings → Export / Import JSON.
- Additive keys only. Old data keeps working; no migrations.

## Structure
```
index.html · manifest.webmanifest · sw.js · .nojekyll
VERSION · CHANGELOG · GUIDE · PRESENTATION · README · ROADMAP · URDU-REVIEW
css/app.css                 design system (terminal/editorial)
fonts/                      Geist + Geist Mono (woff2)
js/store.js                 localStorage (masterycap:)
js/i18n.js                  EN / Roman Urdu UI strings
js/sim/                     paper engine · scenarios · portfolio
js/views/                   home · course · journal · progress · sim · …
js/data/                    track lesson modules + glossary
scripts/                    audit-*.mjs (income-promise lint)
icons/                      PWA icons (+ generate_icons.py)
```

## Maintenance
- Bump `CACHE` in `sw.js` on any cached-asset change; add new files to `ASSETS`.
- Keep `VERSION`, settings `APP_VERSION`, and CHANGELOG in sync.
- Content policy: frameworks + risk control only — no tips, signals, or win promises.
- Urdu copy QA: [URDU-REVIEW.md](URDU-REVIEW.md) (human).

## Example stories

Illustrative day-in-the-life stories (fictional personas) with screenshots and captions:

- App stories: https://shamikhahmed.github.io/apps/masterycap/
- All Cap stories: https://shamikhahmed.github.io/stories/

