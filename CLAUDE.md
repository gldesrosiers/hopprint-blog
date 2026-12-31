# Hopprint blog

Jekyll site for `blog.hopprint.app`. Start with `BLOG_HANDOFF.md` for decisions, tests and launch steps.

- This repo is public. Never commit secrets, private plans or unannounced news.
- Greg writes the posts. Don't add or rewrite published copy unless he asks.
- Flag open questions and let Greg decide before you build.
- Topics live only in `_topics`. Don't hard-code them in templates or `.pages.yml`.
- Colors match the app's tokens. Keep them as variables at the top of `assets/css/style.css`.
- No analytics, trackers, or fonts and scripts from other sites.
- If you add or rename a front matter field, update `.pages.yml` too.
- Run `bundle exec jekyll build --strict_front_matter` before every commit.
