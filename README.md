# p33r0x.io

The bilingual (RU/EN) landing page of the p33r0x project — a static site,
no build step.

Style: console/cyberpunk — phosphor green on near-black, scanlines, ASCII
logo.

## Structure

- `index.html` — a single page; the RU/EN blocks are toggled by the
  `html[data-lang]` attribute (`js/main.js`: on the first visit the
  browser language decides, the choice is remembered in localStorage)
- `css/style.css` — the theme
- `img/logo.svg` — the logo (onion rings + core + relay nodes); doubles
  as the favicon and the application icon
- `LICENSE` — GPL-3.0

## Logo

The ASCII version (terminals, READMEs):

```
         .-"""-.
       /   .-.   \
      |   ( o )   |      p33r0x
       \   '-'   /
         '-...-'
```

The graphic version: `img/logo.svg` (512x512, rounded — app-icon ready).

## Local preview

```sh
python3 -m http.server 8080
# open http://localhost:8080
```

## Deployment

Any static hosting: copy the directory into the nginx root
(`/var/www/p33r0x.io`) or publish via GitHub Pages. There is no
server-side logic.

The nginx site template (a server-config include with TLS, the security
headers, the CSP and the caching) lives in `nginx/p33r0x-io.conf`; the
deployment package installs it together with the site under
`/usr/share/p33r0x/site-io`.

Russian version: [README.ru.md](README.ru.md).

SPDX-License-Identifier: GPL-3.0-or-later