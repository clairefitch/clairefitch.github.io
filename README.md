# clairefitch.github.io

Personal and creative site for **Claire Fitch** — composer, sound designer, electroacoustic artist, cellist, and lecturer. Built as a static site and served via GitHub Pages at [clairefitch.github.io](https://clairefitch.github.io). The older [fitchsounds.com](https://fitchsounds.com) address simply redirects here.

The site brings together academic work, sonic art, electronic literature, game scores, publications, and production music — a working portfolio rather than a fixed showcase, updated as new projects and research take shape.

## Structure

- `index.html` — homepage, including the hero section and "now playing" feature
- `site.jsx` — shared components and styles used across pages (navigation, section heroes, work entries, footer)
- `sonic-art.html`, `electronic-literature.html`, `game-scores.html`, `publications.html`, `production-music.html` — section pages
- `teaching-research.html` — teaching, supervision, qualifications, leadership, conferences
- `contact.html` — contact page
- `images/` — shared images for work cards and heroes

## Individual works

### Sonic art and game scores

Each of these folders contains a sonic art web page, usually paired with a Unity player for the associated game score:

- `3DIM/` — *3 Days In May*
- `ATBS/` — *And The Birds Sang*
- `FFDEAD/` — *FFDEAD*
- `Look/` — *Look*
- `QTE/` — *QTE* (Questioning The Elements)
- `Serration/` — *Serration*
- `TGS/` — *Tale Of A Great Sham(e)Text*
- `UnityBeeps/` — *UnityBeeps*
- `ValenT/` — *ValenT*
- `WCID/` — *We Called It Dirt*

### Electronic literature and browser works

- `JSONBASH/` — *JSON B(ourne)AS(soon)H*, a browser-based artwork encoding bassoon lines from the five Bourne film scores as executable JSON
- `MDAP/` — *Music During the Australian Period*, an interactive HTML text adventure. It is the sound design for a production of E.M. Forster's *The Machine Stops*, built with Reaper and Wwise. Every sound is synthesised from white noise by a custom 30-preset JSFX plugin, `MachineStops_NoiseDesigner`.

### Tools and open-source projects

- [**Ableton MCP**](https://github.com/clairefitch/ableton-mcp) — an open-source (MIT) Model Context Protocol server for Ableton Live 12, letting AI assistants such as Claude build and control sessions: tracks, devices, effects, sends, tempo and colours (including the full Ableton palette). It combines a Max for Live WebSocket bridge, a Python Remote Script and a TypeScript MCP server. Developed in its own repository.

## Notes

- Pages are built with React (JSX) and Babel loaded directly in the browser — no build step, no backend, no PHP.
- Typography: DM Sans for headings and body text, IBM Plex Mono for labels.
- Mobile layout is handled via CSS media queries in `site.jsx`; the homepage hero has its own responsive rules in `index.html`.
- `fitchsounds.com` is managed through Cloudflare and redirects (301) to `clairefitch.github.io`.

## Related projects

- [StreetScéal](https://streetsceal.ie) — AR-based GPS audio walking trail project for Drogheda, built separately
- [Ableton MCP](https://github.com/clairefitch/ableton-mcp) — see above
