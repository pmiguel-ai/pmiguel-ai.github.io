# Pedro Miguel Pereira — Executive AI Portfolio (V3.2)

Single-file website (`index.html`), no build step, ready for GitHub Pages.

## Publish on GitHub Pages

1. Sign in to GitHub as `pmiguel-ai`.
2. Create a public repository named exactly `pmiguel-ai.github.io`.
3. Upload `index.html`, `og-image.png` (and this README) to the repository root and commit to `main`. The preview image must sit next to `index.html` for LinkedIn previews to work.
4. Settings → Pages → Source: "Deploy from a branch", Branch: `main` / `(root)` → Save.
5. Wait 1–3 minutes, then open https://pmiguel-ai.github.io/
6. Check the preview at https://www.linkedin.com/post-inspector/ (paste the URL).
7. On LinkedIn: Profile → Edit intro → Custom button / Website → paste the URL.

To update later: edit `index.html` in the repository and commit; Pages redeploys automatically.

## Validation checklist

### Content — confirm before publishing
- [ ] Master's in Artificial Intelligence, Universidade Nova de Lisboa (degree name and year)
- [ ] Official job titles (Blockchain.com: Principal AI Architect & Engineering Lead; titles for NTT DATA, Dell and Eldorado are shown as leadership scope, not titles)
- [ ] Authorisation to name each client and show each metric publicly (Anatel, Feedzai/Santander, Zurich UK, ClipboardHealth, Banco Generali, BNP Paribas, Banco do Brasil, Credibom, Crédit Agricole, Abercrombie & Fitch, Avis Global, Dell SingleScore, CashMe)
- [ ] Líder do Futuro — institution and year intentionally omitted until confirmed
- [ ] Thought Leadership — replace "publication to verify" / "Scheduled" with "Published" and add the direct LinkedIn article URL as each article goes live (edit the `road` array in the script)
- [ ] No references to PicPay or HubAI (verified at build time)

### Functional — tested in Chromium at 1280px and 375px
- [x] No JavaScript errors
- [x] Case-study filters (All / 4 domains) — 14 cases, Modernisation filter shows 3
- [x] Expandable "Detailed view" on every case (native `<details>`, keyboard accessible)
- [x] Smart Routing calculator — defaults give US$ 5,000 → US$ 1,200, 76%, US$ 45,600/yr; updates on input
- [x] Calculator edge cases — economical price above frontier shows "cost increase" / "annual extra cost" with a warning; 0% routed shows 0%
- [x] No horizontal overflow on a 375px screen
- [x] Section navigation highlights the current section
- [ ] Copy-email button — verify on the live HTTPS site (clipboard needs a secure context)
- [ ] Check once in Safari (iOS) and Firefox after publishing

### Accessibility & SEO
- [x] Skip-to-content link, visible focus states, 44px touch targets
- [x] Respects reduced-motion preference
- [x] Meta description, canonical URL, Open Graph tags, JSON-LD Person
- [x] 1200×630 `og-image.png` with og:image and Twitter large-card tags
- [x] Colour theming without `light-dark()` — works in older Safari/Chrome/Firefox; follows system dark mode
