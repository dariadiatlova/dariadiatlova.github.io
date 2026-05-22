# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this site is

A GitHub Pages research demo site for the paper ["EmoSpeech: guiding FastSpeech2 towards Emotional Text to Speech"](https://openreview.net/pdf?id=LYgrzXwVsm). It hosts audio samples comparing five TTS model variants across five speakers and five emotions.

## Stack

- **Jekyll** with the `pages-themes/cayman@v0.2.0` remote theme, built and served automatically by GitHub Pages on push to `main`
- No Gemfile — the build runs entirely on GitHub's Pages infrastructure
- There is no local build command; to preview locally you would need `bundle exec jekyll serve` with a Gemfile, but this is not currently set up

## Local preview (if needed)

To preview locally, create a `Gemfile` with:
```
source "https://rubygems.org"
gem "github-pages", group: :jekyll_plugins
```
Then run:
```
bundle install
bundle exec jekyll serve
```

## Architecture

The site has two content pages:
- `index.md` — landing page, links to the EmoSpeech demo
- `emospeech.md` — the main demo page; contains the abstract, model notation table, and per-speaker audio comparison tables

Styling flows as: `assets/css/style.scss` imports the remote Cayman theme, then `_sass/custom.scss` overrides it (centering the header, changing the font).

`_layouts/default.html` overrides the Cayman theme's default layout. It injects the `Paper` and `Code` header buttons using `site.links.paper` and `site.links.code` from `_config.yml`.

## Audio samples

All `.wav` files live in `wavs/` under six subdirectories: `original`, `baseline`, `model1`, `model2`, `model3`, `emospeech`. Every subdirectory has the same 25 files.

File naming: `{speaker_id}_{sentence_id}_{emotion_id}.wav`
- Speaker IDs map to speakers 0011→`1`, 0012→`2`, 0014→`4`, 0015→`5`, 0017→`7`
- Emotion IDs: `0`=Neutral, `1`=Angry, `2`=Happy, `3`=Sad, `4`=Surprise

Audio files are referenced with absolute paths (e.g. `/wavs/emospeech/1_6_0.wav`) in `<audio>` HTML tags embedded directly in `emospeech.md`.

## Key conventions

- New research demo pages should follow the pattern in `emospeech.md`: YAML front matter with `layout: default`, `title`, `description`, and `link`; inline HTML `<audio>` tags for samples; Markdown tables for comparison grids
- External links (paper PDF, code repo) go in `_config.yml` under `links:` and are referenced in `_layouts/default.html`
- Custom CSS overrides belong in `_sass/custom.scss`, not inline styles
