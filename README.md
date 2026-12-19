# Meet Rabadiya · Portfolio Card

[Open the live card](https://portfoliocard-rmdu.vercel.app/) · [Full portfolio](https://meetrabadiya.dev/)

A personal profile and browser-based card builder in vanilla HTML, CSS and JavaScript. The page needs no package installation, API keys, accounts or application server.

## Explore the card

- Select **RMDU** to replay the opening sequence. Click, tap or press Escape to skip. Reloading also replays it.
- Drag the slot above the contribution graph. Double-click or double-tap to centre the card. With focus on the handle, use the arrow keys to move and Home to reset.
- Inspect individual contributions with the pointer or keyboard. The three skill cards show React, FastAPI and PostgreSQL.
- New visitors start in light mode. Switch themes to remember a preference on this browser. Music respects browser playback restrictions and the saved preference.

## Create a card

1. Open **Customise Card** with the pencil in the header. New cards start with blank personal fields and three editable skills. The drawer updates the real card. On a phone, use **Preview** to move the sheet out of the way.
2. Set a name, portrait crop, badge, timezone, skills, contact details and appearance. Search 39 local technology marks or type a custom skill. Use the arrow keys and Enter to select a result. Up to nine distinct skills can appear on a card. Entering a GitHub handle with activity enabled requests the public calendar for that username.
3. **Apply** validates and saves the draft in this browser. **Cancel** restores the previous profile and audio settings. **Reset** clears the draft after confirmation. **Save Card → Save My Card** also saves the current card.
4. **Export Configuration** creates portable JSON with embedded uploads. Import opens a preview before applying. The unmodified portfolio exports a reference to the original preset. **Reset to Default** removes the saved profile after confirmation.

**Download Contact** creates a vCard. **Download Card** renders a high-resolution PNG without editor controls. **Download HTML** embeds that image, the vCard and clickable links in a static page. The interactive editor, motion, live data and playback remain on the hosted site.

Choose local photos, skill icons, backgrounds and music in the editor. Each upload lists accepted formats and size limits. The last background uploaded takes priority. When both are attached, use **Use image instead of video** to switch between them. Resumes accept a PDF upload or a public URL, including shared Google Drive links. Previously saved external resources still depend on host permissions and browser support. Local uploads stay in the browser. Configuration files can contain private contact details and media, so share them deliberately.

## Run locally

From a checkout, serve the repository on loopback and open [localhost](http://127.0.0.1:8000/).

```sh
python -m http.server 8000 --bind 127.0.0.1
```

## Architecture

- `index.html` contains the semantic markup, theme tokens, all styles and scripts, and ProfilePage and Person structured data. CSS transforms separate pointer movement from the measured opening animation. Reduced motion disables the full intro and video.
- `assets/` holds WOFF2 fonts, SVG artwork, portrait, poster, local MP4, audio, resume and attribution files. The browser prioritises the intro resources. The video source attaches only when playback is appropriate.
- The public [contributions service](https://github-contributions-api.jogruber.de/) supplies the last year of GitHub activity. The card renders saved or embedded data immediately, reuses valid data for 30 minutes and retries failed requests with backoff. Visitors can still use the card if the service is unavailable.
- IndexedDB stores the saved profile and uploaded media. Local storage holds lightweight preferences and cached calendars by username. Session storage controls intro replay. Clearing site data removes local changes. Export JSON first to keep a backup.
- The technology marks come from [Devicon](https://github.com/devicons/devicon) and the Spring Boot mark comes from [Simple Icons](https://simpleicons.org/). The Devicon MIT notice is in `assets/images/devicon-license.txt`. Unknown technologies use initials or an uploaded icon.

## Deployment

Vercel tracks [the repository](https://github.com/rabadiyameet073/Portfolio-Card) with `main` as production. Work on a branch, inspect the preview, then merge to release. The project root uses the Other preset. The command in `vercel.json` copies the HTML and public assets to `dist/`. No build dependencies or environment variables are required.

HTML and the resume revalidate on use. Other assets have a one-day browser lifetime with background revalidation. Use a new filename for an immediately visible replacement. When changing domains, update the canonical, social and structured-data URLs together.

The content security policy allows the exact inline script and style blocks. After editing one, regenerate the hashes below from the repository root with Node.js, replace the corresponding directives in `vercel.json` and commit both files together.

```js
const html = require('node:fs').readFileSync('index.html', 'utf8').replace(/\r\n?/g, '\n')
for (const tag of ['script', 'style']) {
  const blocks = html.matchAll(new RegExp('<' + tag + '(?: [^>]*)?>(.*?)</' + tag + '>', 'gs'))
  const hashes = Array.from(blocks, ([, body]) =>
    "'sha256-" + require('node:crypto').createHash('sha256').update(body).digest('base64') + "'")
  console.log(tag + '-src ' + hashes.join(' '))
}
```

Before releasing, check the deployed page on a cold cache and repeat visit. Test both themes, narrow screens, keyboard controls, reduced motion, playback, feed failure and downloaded files. Check the console for policy violations and run Lighthouse against the public production URL. For rollback, restore the last verified deployment in Vercel and revert the corresponding change on GitHub.
