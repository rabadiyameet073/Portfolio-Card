# Meet Rabadiya · Portfolio Card

[Open the live card](https://portfolio-card-rmdu.vercel.app/) · [Full portfolio](https://meetrabadiya.dev/)

A responsive developer profile built with HTML, CSS and JavaScript. The page has no client-side dependencies, package installation, API keys or application server.

## Explore the card

- Select **RMDU** to replay the opening sequence. Click, tap or press Escape to skip. Reloading also replays it.
- Drag the slot above the contribution graph. Double-click or double-tap to centre the card. With focus on the handle, use the arrow keys to move and Home to reset.
- Inspect individual contributions with the pointer or keyboard. The three skill cards show React, FastAPI and PostgreSQL.
- Switch themes, toggle music, open the resume or download a vCard with **Save Card**. Music respects browser playback restrictions and the saved preference.

## Run locally

From a checkout, serve the repository on loopback and open [localhost](http://127.0.0.1:8000/).

```sh
python -m http.server 8000 --bind 127.0.0.1
```

## Architecture

- `index.html` contains the semantic markup, theme tokens, all styles and scripts, and ProfilePage and Person structured data. CSS transforms separate pointer movement from the measured opening animation. Reduced motion disables the full intro and video.
- `assets/` holds WOFF2 fonts, SVG artwork, portrait, poster, local MP4, audio, resume and attribution files. The browser prioritises the intro resources. The video source attaches only when playback is appropriate.
- The public [contributions service](https://github-contributions-api.jogruber.de/) supplies the last year of GitHub activity. The card renders saved or embedded data immediately, reuses valid data for 30 minutes and retries failed requests with backoff. Visitors can still use the card if the service is unavailable.
- Local storage holds preferences and the last valid calendar. Session storage controls replay. Contact export creates a vCard in the browser.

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
