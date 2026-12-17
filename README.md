# Sherry’s Soliloquies

GitHub Pages deploys this Jekyll blog on every push to main.

## Write an entry

Create a Markdown file in `_posts` named `YYYY-MM-DD-short-title.md`. Use the Chicago publication date. Start with this front matter and leave a blank line before the entry.

```markdown
---
title: "Title of the entry"
diary: builder
---

First paragraph.

## A heading

![Description of the photo](/assets/img/example.jpg)
```

Use `manager`, `builder`, `mom`, or `seeker` for the diary. Upload optional photos to `assets/img/`. The homepage lists the latest three entries in each diary and links to its archive.

To add a diary, copy a file in `_diaries`, match its key to the new filename, and give it a distinct order.

## Local preview

With Ruby 3.3 and Bundler installed, run `bundle install` and `bundle exec jekyll serve`. Visit http://localhost:4000.
