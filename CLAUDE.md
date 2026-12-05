# Youssef Korny — personal research website

Jekyll site published with GitHub Pages at https://youssef-korny.github.io/
(the repo must be named `youssef-korny.github.io` under the `youssef-korny` account).
Built from the CC0-licensed minimal-light template (github.com/yaoyao-liu/minimal-light).
It is a local copy, not a `remote_theme`, so the files here fully control the design.

## Where things live

| What | File |
|---|---|
| Name, position, affiliation, email, profile links, avatar, dark mode, font | `_config.yml` |
| About, internship note, interests, education, news, experience | `index.md` (dates: put `<span class="when">…</span>` at the start of the list item so they stay top-right when the line wraps) |
| Publications (title, authors, venue, links, teaser image, notes) | `_data/publications.yml` |
| How a publication entry is rendered | `_includes/publications.md` |
| Page structure (header, links, footer) | `_layouts/homepage.html` |
| Colors (light + dark mode) | `_sass/minimal-light-variables.scss` |
| Main styles / publication styles | `_sass/minimal-light.scss`, `_sass/minimal-light-publications.scss` |
| Images (avatar.jpg, paper teasers) | `assets/img/` |
| Favicon: "YK" in light indigo `#91a7ff` on a `#18181b` circle, Georgia font | `favicon.ico`, `assets/img/favicon-32.png`, `favicon-192.png`, `apple-touch-icon.png` (full square, no transparency) |
| CV PDF (replace this file to update the CV button) | `assets/files/Youssef_Korny_CV.pdf` |

## Conventions

- The name on the site is **Youssef Korny** (the name used on papers). Bold it in author lists: `<strong>Youssef Korny</strong>`.
- Publications: newest first. `conference_short` is the badge text (e.g. `CVPR`); `conference` is the full venue + year.
- News items: newest first, format `- **[Mon. YYYY]** text`.
- Paper teasers: `assets/img/teasers/<name>.jpg`, about 2.2:1 (e.g. 720×327), white padding rather than cropping; usually built from the paper's Figure 1. The conference badge covers the top-left corner.
- Extra paper buttons (e.g. CVF, DOI) go in a publication's `others` field as `<a ... class="btn btn-sm z-depth-0">`.
- Positioning: Youssef is looking for research internships, so lead with the AI methods (diffusion models, 3D vision, multimodal learning), but describe the work honestly: say exactly what was done (e.g. 3D building point clouds from a single aerial image) and never generalize beyond the papers or claim links that aren't documented. The internship badge is `open_to` in `_config.yml`, and the note is the `callout` box in `index.md`.
- Source of truth for experience, dates and skills: the resume Youssef provides. Keep the phone number and work-authorization status off the site unless he asks.
- The page is not a copy of the resume: About Me stays high-level (field, methods, partners), Education sits near the top as three short lines, Experience is one line per role, and there are no Skills or Awards sections. Full details live in the CV PDF.
- Papers under double-blind review must not appear on the site until they are public (arXiv) or accepted.
- Color scheme is "Royal indigo". Every color is a variable in `_sass/minimal-light-variables.scss` (light and dark); use those variables instead of hard-coding hex values in the styles.
- `_config.yml` changes need the dev server restarted; other edits rebuild live.

## Local preview

Needs Homebrew Ruby (system Ruby 2.6 is too old); gems are installed in `vendor/bundle`.

```bash
/opt/homebrew/opt/ruby/bin/bundle exec jekyll serve --livereload
```

Then open http://localhost:4000. `.claude/launch.json` has the same command as the `site` preview.

## Publishing

Push to `main` on GitHub; GitHub Pages rebuilds the live site in about a minute.
Check the page in the local preview before pushing.
