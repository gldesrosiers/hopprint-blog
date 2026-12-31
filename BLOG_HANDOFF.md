# BLOG_HANDOFF.md: Hopprint blog, first build and launch

**Status:** Live at `https://blog.hopprint.app` but not launched (`launched: false`). Parts 3 and 4 are done, except that a save from Pages CMS has not been confirmed (Part 4, step 8). Part 5 is next. Any session can begin cold from this document.
**Date:** December 31, 2026
**Goal:** A working blog at `https://blog.hopprint.app`, hosted on GitHub Pages and edited in Pages CMS.
**Separate from the app:** This is its own repo. Do not change anything in `hopprint`.

## Part 1: Decisions

**Greg's calls**

| # | Decision |
|---|---|
| BL1 | GitHub Pages plus Pages CMS, to keep costs minimal. |
| BL2 | Look follows the approved preview: charcoal and orange, large lead post, illustrated covers. |
| BL3 | Full Hopprint wordmark in the header. Clicking it goes to all posts. There is no "All posts" link. |
| BL4 | Menu: Beer, How to, Building Hopprint, About. Topics must be easy to change later. |
| BL5 | Claude Code runs and tests Jekyll locally before anything is pushed. |

**Claude's calls while building (Greg can overrule any of these)**

| # | Decision | Why |
|---|---|---|
| BL6 | Each topic is one file in `_topics`. It creates the page, the menu link and the editor option. | One list to maintain. Renaming a topic's title does not touch old posts, because posts store the file name. |
| BL7 | Jekyll 4 built by GitHub Actions, not the older branch build. | GitHub recommends Actions, and local and live builds use the same gems. |
| BL8 | Fonts are self-hosted. No analytics or third-party requests. | Matches the app's privacy stance. |
| BL9 | Article text is Barlow. Labels are Archivo Narrow, standing in for the app's Arial Narrow. | Barlow reads better at length. Archivo Narrow is openly licensed. |
| BL10 | `launched: false` asks search engines to skip the site until launch. | The posts are samples. |
| BL11 | Post URLs are `/posts/title/`, with no date. | Changing a date never breaks a link. |

## Part 2: What has and hasn't been checked

Checked with a stand-in template renderer, not Jekyll: 9 pages render, internal links and images resolve, no sideways scroll at 390px or 1100px, no external requests, YAML parses.

**Not checked:** a real Jekyll build, the feed and sitemap, the GitHub workflow, and `.pages.yml` inside Pages CMS.

## Part 3: Local build (Claude Code)

1. Check for Ruby 3.x (`ruby -v`). The Ruby that ships with macOS is too old. Ask Greg before installing anything.
2. `bundle install`
3. `bundle lock --add-platform x86_64-linux`, so GitHub's Linux builders can use the lockfile. Commit `Gemfile.lock`.
4. `bundle exec jekyll build --strict_front_matter --trace`. Fix every error and warning.
5. `bundle exec jekyll serve`, then have Greg look at `http://localhost:4000`.

**Tests to pass** (all passed December 31, 2026, Jekyll 4.4.1 on Ruby 3.3.14)

- [x] `/`, `/beer/`, `/how-to/`, `/building/`, `/about/`, `/404.html` and all three posts exist in `_site`.
- [x] Each topic page lists only its own posts. The current topic is underlined in the menu.
- [x] `feed.xml` and `sitemap.xml` exist, parse as XML and use `https://blog.hopprint.app`.
- [x] README, CLAUDE.md, this file and the Gemfiles are not in `_site`.
- [x] Every internal `href` and `src` in `_site` resolves.
- [x] Every page has `noindex` while `launched: false`, and none do when it is `true`. Set it back to `false`.
- [x] A temporary topic file adds a page and a menu link with no other edits. Remove it after.
- [x] A temporary post with `published: false` does not appear. Remove it after.
- [x] A temporary post with no cover uses the default cover. Remove it after.
- [x] No sideways scroll at 360px, 390px and 1100px.
- [x] No requests leave the site when a page loads.

Report the results to Greg before pushing.

## Part 4: Go live (Greg, with Claude Code's help)

1. Create a **public** GitHub repo named `hopprint-blog`. GitHub's free plan needs it public for Pages. Everything in it can be read by anyone, including unpublished drafts and this file.
2. In **Settings → Pages**, set the source to **GitHub Actions**.
3. Push to `main` and watch the **Actions** tab. If an action version is reported as outdated, update it in `.github/workflows/pages.yml`.
4. In **Settings → Pages**, set the custom domain to `blog.hopprint.app`. With Actions, this setting is what counts; no CNAME file is needed.
5. In WordPress.com, open the DNS records for `hopprint.app` and add a `CNAME` with name `blog` pointing to `gldesrosiers.github.io`. Leave every other record alone. They run the app and its login emails.
6. When GitHub's DNS check passes, turn on **Enforce HTTPS**. The certificate can take up to a day, and `.app` addresses will not load without it.
7. Sign in at `app.pagescms.org` with GitHub. Install its GitHub App for **only** the `hopprint-blog` repo.
8. Test the editor: open each section, edit a sample post, upload an image, save, and confirm the change goes live. Check that the topic picker shows names and saves the file name (such as `how-to`).

## Part 5: Before launch

- [ ] Greg rewrites or deletes the three sample posts.
- [ ] Greg rewrites the About page in his own voice.
- [ ] Set `launched: true` in `_config.yml`.
- [ ] Optional: swap `assets/brand/icon.png` for the app's own icon.

## Known limits

- A future-dated post appears at the first build on or after its date. Nothing triggers that build on its own. To force one, use **Actions → Build and deploy blog → Run workflow**.
- Shared links show the general Hopprint image when a cover is an SVG, because social sites don't accept SVG. JPG and PNG covers are used as they are.
- Images added inside a post will look broken at the temporary `github.io` address. They work once the custom domain is connected.
- The home page lists every post. Add paging when it gets long.
