# Handoff: Publish Blog Post to GitHub

## Goal

Publish the blog post **"How we turned a syllabus into a cyberpunk heist — and what we learned"** to a GitHub repository so it can be served as a static page (GitHub Pages) or embedded in an existing site/blog.

The post is **finished content, not a design reference.** Unlike most handoffs in this folder convention, the HTML here is the deliverable — it is meant to be shipped as-is, not recreated in another framework. Your job is to get it into a repo and onto the web with as few edits as possible.

## What's in this bundle

```
design_handoff_blog_post/
├── README.md              ← you are here
├── BLOG_POST.html         ← the article, single self-contained HTML file
└── screenshots/           ← 6 referenced figures (PNG)
    ├── 02-briefing.png
    ├── 04-board.png
    ├── 06-droppacket.png
    ├── 07-tweaks.png
    ├── 08-instructor.png
    └── 10-triage.png
```

`BLOG_POST.html` has all CSS inlined and loads Google Fonts (Orbitron, Source Serif 4, JetBrains Mono) from `fonts.googleapis.com`. No build step, no bundler, no JS dependencies. Open it in a browser and it works.

The six PNGs are referenced via relative `src="screenshots/…"` paths and must stay alongside the HTML.

## Publish flow

Ask the user **which repo and which mode** before pushing anything. Three common shapes:

### Option A — New standalone repo with GitHub Pages
1. Create a new public repo (e.g. `syllabus-override-writeup`).
2. Commit `BLOG_POST.html` (consider renaming to `index.html` so Pages serves it at the root) plus the `screenshots/` folder.
3. Enable GitHub Pages: Settings → Pages → Source: `main` branch, root.
4. Share the resulting `https://<user>.github.io/<repo>/` URL.

### Option B — Add to an existing blog/site repo
1. Drop `BLOG_POST.html` (renamed to fit the site's slug convention, e.g. `posts/2026-05-syllabus-override.html`) into the repo.
2. Place the screenshots wherever the site expects assets and update the `<img src>` paths in the HTML to match.
3. If the site uses a templating layer (Jekyll, Astro, Next.js, Hugo, etc.), extract the body content out of the `<article>` element and port the styles either into a scoped block or the site's stylesheet. Hero/article/footer markup is self-contained and can be lifted whole.

### Option C — Just a Gist / preview branch
For a quick share link, push the HTML + images to a Gist or a branch and serve via `htmlpreview.github.io` or similar. Lowest-effort option if the user just wants a URL.

## Things to double-check before pushing

- **Image paths resolve.** Open the HTML locally first; if any figure is broken, the relative path needs adjusting.
- **Google Fonts load.** If the target host blocks third-party fonts (some intranets do), self-host the three families or fall back to the stack already declared in CSS (`Georgia, serif` etc.) — fonts are decorative, not load-bearing.
- **The bio link.** `<a href="Syllabus Override.html">Launch the game →</a>` near the bottom points to a sibling file that is **not** in this bundle. Either remove the link, point it at the deployed game URL, or include `Syllabus Override.html` if the user wants the game published alongside the post (ask first — it's a separate artifact).
- **Footer links.** Same caveat: `SUMMARY.html` and `FACILITATOR_GUIDE.html` are referenced in the footer and not bundled here. Update or strip.
- **Meta tags.** The `<head>` has `<title>` set but no `<meta name="description">`, no Open Graph tags, and no Twitter card tags. If this is going on a public URL, add them so link previews look right. Suggested description: the article's deck line — *"Nobody reads the syllabus. So we made students decode it under a 15-minute firewall instead."*

## Suggested commit message

```
Add SYLLABUS://OVERRIDE design-notes post

Single-file HTML article with 6 figure screenshots.
Covers the design rationale, accessibility rebuild, and
post-mortem for the INFO-I 399 syllabus game.
```

## If anything is unclear

Ask the user which repo to target and what URL/path convention the surrounding site uses before making structural changes. The HTML is conservative on purpose — preserve the markup and styles unless the host requires otherwise.
