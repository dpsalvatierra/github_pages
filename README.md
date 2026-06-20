# GitHub Pages Starter

A simple forkable starter repo for anyone who wants to launch a personal GitHub Pages site with Jekyll.

This repo is intentionally lightweight. Fork it, rename it, personalize it, and publish. No twelve-hour framework ceremony required.

## What this gives you

- A working Jekyll GitHub Pages starter
- A homepage
- An about page
- A blog index
- One sample blog post
- A simple theme setup
- A theme chooser section
- Beginner-friendly publishing instructions

## How to use this repo

### Option 1: Personal GitHub Pages site

Use this if you want your site to live at:

`https://YOUR-USERNAME.github.io`

1. Fork this repo.
2. Rename the fork to:

   `YOUR-USERNAME.github.io`

3. Go to **Settings**.
4. Open **Pages** from the sidebar.
5. Under **Build and deployment**, set:
   - Source: **Deploy from a branch**
   - Branch: **main**
   - Folder: **/(root)**
6. Save.
7. Visit:

   `https://YOUR-USERNAME.github.io`

GitHub says Pages changes can take a few minutes to publish, so do not panic-refresh like the site owes you money.

### Option 2: Project GitHub Pages site

Use this if you want your site to live at:

`https://YOUR-USERNAME.github.io/github_pages`

1. Fork this repo.
2. Keep the repo name as `github_pages`, or rename it to anything you want.
3. In `_config.yml`, set:

   `baseurl: "/github_pages"`

   Replace `github_pages` if you renamed the repo.
4. Go to **Settings**.
5. Open **Pages** from the sidebar.
6. Under **Build and deployment**, set:
   - Source: **Deploy from a branch**
   - Branch: **main**
   - Folder: **/(root)**
7. Save.
8. Visit:

   `https://YOUR-USERNAME.github.io/github_pages`

## Editing your site

Start with these files:

- `index.md`: your homepage
- `about.md`: your about page
- `blog.md`: your blog index
- `_posts/`: your blog posts
- `_config.yml`: site settings and theme

Blog posts should use this filename format:

`YYYY-MM-DD-post-title.md`

Example:

`2026-06-19-welcome.md`

## Theme chooser

GitHub Pages supports several built-in Jekyll themes.

To change the theme, open `_config.yml` and replace the `theme:` line with one of these:

| Theme | Use this in `_config.yml` |
|---|---|
| Minimal | `theme: jekyll-theme-minimal` |
| Cayman | `theme: jekyll-theme-cayman` |
| Hacker | `theme: jekyll-theme-hacker` |
| Midnight | `theme: jekyll-theme-midnight` |
| Slate | `theme: jekyll-theme-slate` |
| Architect | `theme: jekyll-theme-architect` |
| Dinky | `theme: jekyll-theme-dinky` |
| Leap Day | `theme: jekyll-theme-leap-day` |
| Merlot | `theme: jekyll-theme-merlot` |
| Modernist | `theme: jekyll-theme-modernist` |
| Tactile | `theme: jekyll-theme-tactile` |
| Time Machine | `theme: jekyll-theme-time-machine` |

Recommended starting themes:

- **Minimal**: clean portfolio
- **Cayman**: polished landing page
- **Hacker**: terminal/tech vibe
- **Midnight**: dark and dramatic
- **Slate**: solid documentation style

## Quick personalization checklist

Update `_config.yml`:

- `title`
- `description`
- `author`
- `baseurl`
- `url`
- `theme`

Update `index.md`:

- Your name
- Your short intro
- Your skills
- Your project links

Update `about.md`:

- Who you are
- What you build
- What you are learning
- How people can reach you

## Notes

For personal sites named `YOUR-USERNAME.github.io`, set:

`baseurl: ""`

For project sites like `github_pages`, set:

`baseurl: "/github_pages"`

That little slash has ruined enough afternoons to deserve its own villain origin story.
