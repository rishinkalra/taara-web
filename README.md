# taara.rishinkalra.com

Website for **Taara** (Vedic astrology app, iPhone and Android): the home page and the privacy policy.
Served by GitHub Pages from `docs/`. Plain HTML and CSS, no build step.

- `docs/index.html` is the home page. The tappable kundli in the hero is Riya's sample chart from the app; the lines
  for each house are in the script at the bottom of the page and should match the app's own wording.
- `docs/privacy/index.html` is the privacy policy linked from the stores. Update its date when it changes.
- Colours and fonts come from the app's design system (`lib/theme.dart`). Marcellus and Mukta are served from
  `docs/fonts/` as Latin-only subsets, so the site loads nothing from other servers.
- No analytics, cookies or tracking.

## When Taara reaches the stores

Taara is on the App Store since 16 December 2026; the hero and the closing block of `docs/index.html` carry the App Store
button. When Android reaches Google Play, add a Google Play button next to each App Store button, change the two
"Android ... comes to Google Play" lines, and update the "Test versions" section of the privacy page if needed. Do not use the word "free" in anything that mirrors a store
name, subtitle or screenshot.

The site is in English only. Add Hindi after the app's Hindi text has had a native review.
