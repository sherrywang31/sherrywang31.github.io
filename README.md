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

Use `manager`, `builder`, `mom`, or `seeker` for the diary. Upload optional photos to `assets/img/`. The homepage shows the six newest posts across all diaries. Each diary has its own list. Older entries expand in place.

To add a diary, copy a file in `_diaries`, match its key to the new filename, and give it a distinct order and a short name for small screens.

## Letters from Sherry

Set `newsletter_url` in `_config.yml` to the public HTTPS share link for the Kit signup form. An empty value hides the link on the homepage and posts. Kit handles email addresses, confirmation and unsubscribe requests. Keep subscriber data and credentials out of the repository.

## Local preview

With Ruby 3.3 and Bundler installed, run `bundle install` and `bundle exec jekyll serve`. Visit http://localhost:4000.
