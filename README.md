# yahya-shihabe.pages.dev

Personal site for Yahya Shihabe, AI consultant in Sweden. One static page, bilingual
(Swedish by default, English at `/?lang=en`), positioned at small Swedish businesses that lose enquiries and do
their admin by hand.

Live site: [yahya-shihabe.pages.dev](https://yahya-shihabe.pages.dev)

---

## What is on the page

| Section | Swedish | English |
|---|---|---|
| Hero | Svarar dina kunder när du inte kan, tar hand om pappersarbetet | Answers your customers when you can't, takes the admin off your desk |
| Correction | Tre saker dina kunder ska slippa höra | Three things your customers shouldn't have to hear |
| Work | Två demos att testa | Two demos to try |
| The call | Ett påhittat kvällssamtal, tydligt märkt som exempel | A scripted evening call, labelled as an example |
| Services | Fyra saker jag kan ta över | Four things I can take off your hands |
| How I work | Fyra steg, alla synliga | Four steps, all visible |
| About | Hej, jag heter Yahya | Hi, I'm Yahya |
| Contact + booking | En halvtimme, gratis + Cal.com | Half an hour, free + Cal.com |

A language toggle (SV / EN) crossfades the sections and swaps the nav labels, CTAs and the
page metadata. English is reachable directly at `/?lang=en`, which the canonical and
`hreflang` tags point at. Old `/?lang=sv` links still open the Swedish page.

The page has its own dark mode (`prefers-color-scheme`) and asks browsers and Dark Reader
not to recolour it. Motion respects `prefers-reduced-motion`.

## Files

```
index.html      the whole site: markup, styles, i18n, Cal.com embed
404.html        error page
robots.txt      allow all, absolute sitemap URL
sitemap.xml     both language URLs, with hreflang alternates
og.png          1200x630 social card
favicon.svg     Y mark
assets/         portrait, two demo screenshots, contours-*.svg (the map-line background),
                the font, and tailwind.css (generated, see below)
tailwind.*      config and input for tailwind.css
_headers        cache times for Cloudflare Pages
```

No framework. Styling is a small block of custom CSS in `index.html` plus the Tailwind
classes the page uses, compiled to `assets/tailwind.css`. Familjen Grotesk is self-hosted.

**After adding or changing a Tailwind class in `index.html`, rebuild and commit the CSS.**
A new class has no effect until you do:

```bash
npx tailwindcss@3 -i tailwind.input.css -o assets/tailwind.css --minify
```

## Featured projects

| Project | Live | Source |
|---|---|---|
| AI Receptionist & Lead Capture | [demo](https://ai-receptionist-demo.yahya-shehabi01.workers.dev) | [repo](https://github.com/Yahya-Shihabe/ai-receptionist-demo) |
| Agent Workflow Playground | [demo](https://agent-workflow-playground.yahya-shehabi01.workers.dev) | [repo](https://github.com/Yahya-Shihabe/agent-workflow-playground) |

Card screenshots are loaded from each repo's `docs/screenshots/` directory.

Vox (macOS dictation) and Brains (agent workspace) are mentioned in a short note. Neither
is public, so neither is presented as proof and neither has a link.

## Local development

```bash
python3 -m http.server 8000     # a static server, so the Cal.com embed can load
```

## Deployment

Cloudflare Pages, auto-deployed from `main`.

```bash
git add -A
git commit -m "update: reposition as AI consultant"
git push origin main
```

Live within about a minute.

## Checks that should pass

1. `GET /` returns 200 `text/html`; the English page renders with no console errors.
2. `GET /robots.txt` returns 200 `text/plain`; `/sitemap.xml` returns 200 `application/xml`.
3. `GET /og.png` returns 200 `image/png` and the artwork is legible at 1200x630.
4. An unknown path returns 404 (serves `404.html`, not the homepage).
5. `SV` toggle: Swedish sections show, English hides, `html lang` becomes `sv`, the title
   and description swap, and every booking CTA lands on the Cal.com widget.
6. At 390px width there is no horizontal overflow and the sticky "Book" bar is visible.
7. External links resolve: both demo sites, both demo repos, the GitHub profile, Cal.com.

## License

MIT


---
**Connected:** [[references/INDEX.md]]


---
**Connected:** [[README]] _— possible duplicate_
