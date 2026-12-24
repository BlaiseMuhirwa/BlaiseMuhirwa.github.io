# blaisemuhirwa.github.io

Personal website, built with [Jekyll](https://jekyllrb.com/) and the
[al-folio](https://github.com/alshedivat/al-folio) theme.

## Where things live

| What | Where |
| --- | --- |
| Home page text, profile photo settings | `_pages/about.md`, `assets/img/prof_pic.jpg` |
| Publications | `_bibliography/papers.bib` (one BibTeX entry per paper) |
| Blog posts | `_posts/` |
| News items on the home page | `_news/` |
| Talks, reading list | `_pages/talks.md`, `_pages/reading.md` |
| Social links | `_data/socials.yml` |
| Site-wide settings | `_config.yml` |
| Slides and other downloads | `files/` |

## Preview locally

Needs Ruby 3.3 and ImageMagick (`brew install ruby@3.3 imagemagick`).

    export PATH=/opt/homebrew/opt/ruby@3.3/bin:$PATH
    bundle config set --local path vendor/bundle
    bundle install
    bundle exec jekyll serve

Then open http://localhost:4000. Restart the server after editing `_config.yml`.

## Deploying

The theme uses plugins that GitHub Pages cannot build itself, so the site is
built by the workflow in `.github/workflows/deploy.yml`. On every push to
`master` it builds the site and publishes the result to the `gh-pages` branch.

One-time setup on GitHub:

1. Settings → Actions → General → Workflow permissions: "Read and write permissions".
2. After the first successful run, Settings → Pages → Branch: `gh-pages`.
