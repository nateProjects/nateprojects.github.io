# Creative Byways

Source for https://nateprojects.github.io, built by GitHub Pages using
[Jekyll](https://jekyllrb.com) and the [Minima](https://github.com/jekyll/minima) theme.
GitHub builds the site automatically every time you push to `main` (it takes a minute or two).

## Adding a post

1. Create a file in `_posts/` named `YYYY-MM-DD-short-title.md`, e.g.
   `_posts/2026-12-01-winter-update.md`. The date and name become the post's
   date and web address (`/winter-update/`).
2. Start it with this header, then write the post in Markdown underneath:

   ```markdown
   ---
   title: "Winter Update"
   tags: [Games]
   ---

   The first paragraph is used as the preview on the home page.

   ## A heading

   Some **bold**, some *italic*, and a [link](https://example.com).

   ![Screenshot of the game](/media/posts/winter-update/screenshot.png)
   ```

3. Put any images in a folder under `media/posts/`, e.g. `media/posts/winter-update/`,
   and reference them as shown above.
4. Commit and push:

   ```sh
   git add .
   git commit -m "Add winter update post"
   git push
   ```

You can also do all of this in the browser on github.com: open the `_posts`
folder, choose **Add file → Create new file**, and commit. Images can be
added with **Add file → Upload files**.

### Optional header fields

| Field | What it does |
|---|---|
| `tags: [Games, Writing]` | Adds the post to tag pages. A new tag also needs a page in `tags/` (copy `tags/games.html` and change the names). |
| `image: /media/posts/winter-update/cover.png` | A cover image shown at the top of the post. |
| `excerpt: "..."` | Custom preview text for the home page instead of the first paragraph. |
| `date: 2026-12-01 18:30:00 +0000` | Exact publish time (otherwise taken from the file name). |
| `published: false` | Keeps a draft out of the live site. |

## Pages

`creative-resume.html` and `curriculum-vitae.html` are the pages in the top
menu. The menu order is set by `header_pages` in `_config.yml`. A new page can
be a Markdown file with `layout: page`, `title:` and `permalink:` in its header.

## Previewing locally (optional)

With Ruby installed: `bundle install` once, then `bundle exec jekyll serve`
and open http://localhost:4000.

## Layout

| Path | Contents |
|---|---|
| `_posts/` | Blog posts. Older posts imported from WordPress/Publii are `.html`; new ones can be `.md`. |
| `media/` | Images. |
| `_layouts/`, `_includes/`, `assets/main.scss` | Small overrides of the Minima theme (pagination, tags, previous/next links). |
| `_config.yml` | Site title, menu, posts per page. |
