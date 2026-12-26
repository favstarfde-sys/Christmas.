# Free Presents, Free Forever

A static Christmas-style repository showcase for the 11 repositories under `favstarfde-sys`. The page presents each repository's purpose, use cases, contents, and notes in a responsive, accessible gift-shelf layout.

## Repository catalogue

### Active repositories (7)

1. **FavstarChristmas-** (`favstarfde-sys/FavstarChristmas-`) - Catalogue README and MIT licence for the showcase.
2. **MUKT** (`favstarfde-sys/mukt`) - 6 open Agent Skills (Rust stdlib) and 5 standalone offline apps with reproducible ZIPs and checksums.
3. **RANG** (`favstarfde-sys/ffs`) - Design-system skills (FDS, HEX, TTKL) with 147 Python 3 stdlib tests.
4. **NODO** (`favstarfde-sys/knotmemo`) - Fictional-contact scanning, review, QR/vCard export, Rust converter, MCP widget, and Rust skill.
5. **RITI** (`favstarfde-sys/raicut-skills`) - 10 dependency-free plain-text Agent Skills for morning triage, house rules, decks, brand routing, low-usage mode, and letters.
6. **favstar-christmas** (`favstarfde-sys/favstar-christmas`) - Complete static FREE FOREVER presents page hosting `apps/` and `nodo-demo/`.
7. **Socratic Tutor** (`favstarfde-sys/agent_skills_arbx10`) - Fork of Agent skills from Jane Street containing the `socratic-tutor` skill (default branch: `master`).

### Placeholder repositories (4)

8. **TapeDeck** (`favstarfde-sys/tapedeck`) - Reserved placeholder under MIT; no code ships yet.
9. **raj-skills** (`favstarfde-sys/raj-skills`) - Reserved placeholder pointing to RANG and RITI.
10. **RAI CUT Labs** (`favstarfde-sys/raicutlabs`) - Reserved placeholder pointing to RITI.
11. **TARA** (`favstarfde-sys/favstar`) - Reserved placeholder pointing to RANG and RITI.

## Features

- Responsive layout for mobile and desktop
- Accessible skip link and keyboard focus states
- Reduced-motion support
- Print-friendly styling
- Strict Content-Security-Policy with zero JavaScript, cookies, or trackers
- Self-hosted Ubuntu fonts

## Run locally

Open `index.html` directly in a browser or serve the folder locally:

```powershell
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Publish with GitHub Pages

1. Push this folder to the `main` branch of `favstarfde-sys/favstar-christmas`.
2. Open the repository's **Settings > Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Select `main` and `/ (root)`, then save.

The public URL will be `https://favstarfde-sys.github.io/favstar-christmas/`. The
`.nojekyll` file keeps GitHub Pages from filtering static files, and `404.html`
provides a styled not-found page.

## Project files

- `index.html` - 11-repository showcase page
- `styles.css` - layout, typography, colours, animations, and print styles
- `star-gold.svg` - gold star icon
- `favstar-logo-white.svg` - white Favstar logo
- `favstarFDE.jpeg` - Favstar FDE image
- `fonts/` - self-hosted Ubuntu TTF fonts and `UBUNTU-LICENCE.txt`
- `LICENSE.txt` - MIT licence

## Credits

Created by Raj Basu (Aparajit Basu). Independent project, not affiliated with, endorsed by, or sponsored by OpenAI or Anthropic. ChatGPT and OpenAI are trade marks of OpenAI. Claude is a trade mark of Anthropic.

## Licence

MIT Licence. See [LICENSE.txt](LICENSE.txt) and `fonts/UBUNTU-LICENCE.txt`.
