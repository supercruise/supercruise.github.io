# supercruise.github.io

Personal website of Hanjin Hu, Ph.D., P.E., live at https://www.hanjinhu.com.

A single page site for DOTs, research partners and builders working on digital delivery (IFC, IDS, openBIM) and AI in AEC. The design is an engineering drawing sheet: paper and blueprint themes, a bridge elevation in the hero, and numbered sections.

## Files

| Path | Purpose |
|---|---|
| `index.html` | The whole site: styles, markup, JSON-LD `Person` data and a little JavaScript. No build step. |
| `llms.txt` | Plain text profile for AI readers. Keep it in sync with `index.html`. |
| `resume/hanjin-hu-resume.pdf` | Resume linked from the hero. The phone number is removed. |
| `images/hanjin-hu.jpg` | Headshot, used by the page, `og:image` and JSON-LD. |
| `images/headshot.jpg` | Not used. Safe to delete. |
| `CNAME` | Custom domain for GitHub Pages. Do not delete. |

## Preview locally

Open `index.html` in a browser. Fonts load from Google Fonts, so an internet connection is needed for the intended look.

## Update content

When a fact changes, update all of these so humans and AI readers see the same thing:

1. The visible text in `index.html`.
2. The JSON-LD block in the `<head>` of `index.html`.
3. `llms.txt`.
4. The resume PDF, if it is affected.

Also check the footer revision date ("Rev.") by hand.

## Deploy

GitHub Pages serves the `main` branch of `supercruise/supercruise.github.io` at www.hanjinhu.com. Merging to `main` publishes within about a minute.

This repo is usually worked on through a fork (`hanjinhu/supercruise.github.io`), so open pull requests against `supercruise/supercruise.github.io`.

1. Create a branch and make the change.
2. Push it to the fork and open a pull request to `supercruise/supercruise.github.io`.
3. Merge, then check the live site, `/llms.txt` and the resume link.

## Privacy rules

This repo is public and everything in it is served on the web.

- No phone number, license numbers or other personal identifiers.
- Keep employer and client work generic. Describe the AI plan to IFC work as a prototype and vision, not a product.
- No talk slides or photos until Michael Baker approves them.
- Scratch files and source documents go in `temp/`, which is gitignored. Never commit it.
- Old versions of a file stay in git history after deletion. Check a file before committing it.
