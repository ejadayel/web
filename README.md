# Daily Ring website

The support, privacy policy and account deletion pages for Daily Ring, served by GitHub Pages at https://dailyring.ca (the `CNAME` file holds the domain; DNS is at Porkbun).

Plain HTML, CSS and JavaScript — no build step. Edit a file, push to `main`, and Pages redeploys.

- `index.html` — support: features, FAQ and the contact form
- `privacy.html` — privacy policy
- `delete-account.html` — how to delete an account
- `testflight.html` and `play-testing.html` — step-by-step guides for beta testers already on the TestFlight or Play closed-test list (the Play one also puts the app on a Wear OS watch, `#watch`); the phones in them are simplified drawings (`.mock` in `styles.css`) with no store logos, beside real screenshots (`images/android-*.jpg` are cropped from the Play slides in the app repo's `store/google-play/screenshots/`)
- `howto.html` — the how-to videos, drawn by `site.js` from `howto/videos.json` (see "How-to videos" below)
- `terms.html` — terms of sale for Daily Ring Plus: renewal, refunds, and what happens if the app is discontinued
- `images/` — screenshots cropped from the App Store slides in the app repo's `store/` (`fr/` for the French captures), and `icons/`, the Plus app-icon previews from the app's `assets/images/app-icons/`, and `themes/` (with `fr/themes/`), the Today screen in each Plus theme, dark mode, captured from the iPhone simulator and cross-faded by the Plus section's theme picker in `site.js`; and `streaks/` (with `fr/streaks/`), the shared streak picture at each tier (21, 30, 50, 100 and 365 days), the app's own share images from the `tiers` scene in the app repo's `store/app-store/slides/`
- `audio/` — the Plus sound packs' fanfares, converted to MP3 from the app's `assets/audio/`, played by the Plus section's sound buttons
- `fr/` — the French versions of the seven pages, with the same file names; they load the shared assets from `../`
- `site.js` — store badges, the theme switch, scroll reveal and the contact form. The theme switch (Automatic, Light, Dark, as in the app) pins `data-theme` on `<html>` and keeps the choice in `localStorage` under `daily-ring-theme`; an inline script in each page's head applies it before first paint, so a new page needs that script too. The privacy policy mentions this, and is the place to update if anything else is ever kept. `STORE_LINKS` holds the Google Play URL for each page language, `en` and `fr`, picked from `<html lang>`: an empty one makes its badges read "Coming soon" with a neutral glyph and not link anywhere. Google Play has been live since 2026-12-17, so both are filled in (the French one with `&hl=fr`), and the HTML carries the same links and "Get it on" / "Disponible sur" wording, so the badges are right without JavaScript and in the share previews. They are still the site's own drawn badge, not Google's official artwork. The App Store has been live since 2026-11-17, so its badges are Apple's official artwork (`images/badges/app-store-en.svg` and `-fr.svg`, black, from Apple's marketing toolbox) linked straight from the HTML, the French pages with `?l=fr` for the French listing; `CONTACT_ENDPOINT` points at the Supabase `contact` Edge Function, which emails each message through Resend and stores nothing

The Edge Function itself lives in the app repo under `supabase/functions/contact/`.

The site is in English and French. Each page links to its counterpart from the `EN`/`FR` switch in the header and from the footer, and declares both with `hreflang` alternates. A change to one language's copy goes into the other in the same commit. The app is in English and French too, so the French pages name in-app labels by their French text (**Habitudes → Compte**), and show French screenshots from `images/fr/`. The English privacy policy is the one that prevails, which the French version says.

`images/og.jpg` and `images/fr/og.jpg` are the 1200 × 630 share previews: the hero rendered at 1200px wide and cropped below the header. Re-render them when the hero changes. Headless Chrome renders the page dark with a hero about 12 px short of 630, and light with a different Plus pill, so for a small change (the Play badge on 2026-12-17) patch just the changed area into the existing image.

## How-to videos

`howto/videos.json` is the one list of the how-to Shorts on YouTube. The How-to page and the app's **Settings → How-to videos** (and its "Watch how" buttons) both read it, so adding a video is an edit to this file and a push: no HTML, no app release. The app repo's `store/youtube/howto/publish_json.py` writes it from the uploaded links, but a hand edit works the same.

```json
{
  "key": "reminders",
  "group": "routine",
  "title": { "en": "Set a reminder", "fr": "Programmer un rappel" },
  "youtube": { "en": "Ue_XjSvxv0o" },
  "seconds": { "en": 38 },
  "poster": { "en": "https://dailyring.ca/images/howto/reminders.en.jpg" },
  "platforms": ["ios", "android"]
}
```

- `key`, `title` and `youtube` (the Short's id, per language) are required; a video shows only in the languages it has an id for.
- `seconds` is the length. The page shows it when present; the app lists a video only with it.
- `group` is one of the `groups` keys, in the order the page shows them; any other lands in a last "More" group.
- `poster` is optional and must be on this site (`images/howto/<key>.<lang>.jpg`, 540 × 960); without one, or if it fails to load, the page draws a card from the title.
- `platforms` is optional: where the feature exists (`ios`, `android`, `web`). The app hides a video elsewhere, and the page marks one without `android` "iPhone".
- Order in `videos` is the order on the page and in the app. Removing the file hides the app's how-to section; the page then links to the YouTube channel.
- YouTube's player loads only when a video is played, from youtube-nocookie.com, which the privacy policy describes.
