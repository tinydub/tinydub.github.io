# tinydub-site

Static landing page for tinydub. No build step: run `node tools/serve.mjs` and open http://localhost:8791 (Python's http.server cannot seek media, so the language switch restarts there).

- `config.js`: put the Google Analytics 4 ID here. Empty means no analytics and no consent banner. With an ID, nothing loads until the visitor allows it. Events: `demo_play`, `demo_language`, `film_play`, `contact_x`, `contact_linkedin`, `coffee`.
- `assets/demo/`: 18 s clip, one audio file per language, `data.js` (subtitles and waveforms). `assets/relay.mp4`: the film.
- `tools/`: scripts that made the media, data and font subsets from the scratch renders.
- Only voices with a clear licence are used here; see "Credits and licences" on the page. Fonts: Anek (OFL, `assets/OFL-NOTICE.txt`).

The `og:` tags and canonical link in `index.html` point to https://tinydub.github.io/. Change them if the address changes.
