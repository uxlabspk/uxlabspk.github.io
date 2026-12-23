## Code Hunt's Journal

A light, responsive personal blog for AI experiments, explanations, and tutorials. The public site is built with Jekyll and Markdown, so it can be hosted on GitHub Pages without PHP, a database, or a paid CMS.

## Publish on GitHub Pages

1. To publish at `https://uxlabspk.github.io/`, name the repository `uxlabspk.github.io` and push it to the `main` branch. Alternatively, configure a custom domain in GitHub Pages and update `url` in `_config.yml`.
2. In the repository, open **Settings → Pages** and set the build and deployment source to **GitHub Actions**.
3. The workflow at `.github/workflows/pages.yml` builds the Jekyll site and deploys it after pushes to `main`.
4. Update the title, author, description, and URL in `_config.yml` to match your blog. `baseurl` is empty so pages and assets are served from the domain root. GitHub Pages only serves the root URL for a user-site repository named `<username>.github.io` or a custom domain; a regular project repository is served under `/<repository>/`.

The legacy PHP application and admin interface have been removed. The site is published as static files, so it needs no PHP runtime or database. Files in `uploads/` are included in the generated site and can be referenced from posts.

## Push your changes

This checkout is already on the `main` branch and has an `origin` remote. From the repository directory, review and push your changes with:

```sh
git status
git add -A
git commit -m "Update blog"
git push -u origin main
```

The current remote is `https://github.com/uxlabspk/research.git`. Since `baseurl` is empty, publish at the domain root by renaming the GitHub repository to `uxlabspk.github.io` (or configuring a custom domain). If you rename it, update the local remote before pushing:

```sh
git remote set-url origin https://github.com/uxlabspk/uxlabspk.github.io.git
```

No changes are staged or pushed automatically; review `git status` and commit when you are ready.

## Write a post

Create a Markdown file in `_posts/` named `YYYY-MM-DD-your-post-title.md`:

```markdown
---
title: "A useful title"
excerpt: "A short summary for the article card and page description."
category: "AI Experiments"
author: "Your Name"
reading_time: "5 min read"
featured_image: "/uploads/your-image.jpg"
---
```

Write your post in Markdown. Code fences, lists, links, tables, and blockquotes are supported. Add an image inside the article with Markdown:

```markdown
![A short description of the image](/uploads/your-image.jpg)
```

Copy image files into `uploads/` (create a subfolder there if you like), then use a site-root path such as `/uploads/your-image.jpg` in Markdown or the `featured_image` field. The latter displays the image on the homepage and article cards; Markdown embeds it in the article body. Keep the leading `/` so the URL works from nested post pages. For each new post, use its publication date in the filename and adjust the example metadata to suit the article. The six sample articles in `_posts/` are ready to edit.

## Preview locally

Install Ruby, Jekyll, and the pagination plugin, then run:

```sh
gem install jekyll bundler jekyll-paginate
jekyll serve
```

Open the local address printed by Jekyll. The homepage shows 12 posts per page with Older/Newer navigation; the latest-article feature appears on the first page only. The empty `baseurl` means local preview URLs do not include an extra path.

## Design and structure

- `_config.yml` — site identity, GitHub Pages URL, and Jekyll settings
- `_layouts/` — shared site shell and article layout
- `_posts/` — editable Markdown articles
- `assets/css/input.css` — Tailwind source (theme tokens, hero decoration, Markdown typography)
- `assets/css/4k.css` — layout and typography adjustments for 4K-wide screens
- `assets/css/tailwind.css` — compiled stylesheet, regenerate with `./scripts/tailwindcss -i assets/css/input.css -o assets/css/tailwind.css --minify`
- `.github/workflows/deploy.yml` — GitHub Pages build and deploy workflow
- `about.md` — editable introduction page

The repository contains only the static Jekyll blog and its source content; GitHub Pages does not run server-side PHP or database code.
