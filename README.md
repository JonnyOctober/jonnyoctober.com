# jonnyoctober.com

The personal landing site for Jonny October, a single hand-built page linking
out to music, videos and streaming platforms.

No framework and no build step: one `index.html` with all CSS and a few KB of
vanilla JS inlined. The design is a gig poster that came alive: big Sora type
over a burnt-orange sun that sets behind a Brooklyn skyline as you scroll.
Everything works with JavaScript off, and motion respects reduced-motion
settings.

## Layout

- `index.html`: the whole site
- `img/covers/`, `img/video/`: cover art and video stills, self-hosted
- `fonts/`: Sora (variable), self-hosted, no Google Fonts
- `audio/`: Happy Homie, the web exclusive
- `design/`: every design round, newest first in `design/index.html`. Not
  deployed (see `.assetsignore`).

## Develop & deploy

```bash
npx wrangler dev      # local preview
npx wrangler deploy   # publish
```

## License

MIT. See [LICENSE](LICENSE).
