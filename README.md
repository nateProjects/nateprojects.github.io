# Creative Byways

Source for https://nateprojects.github.io, built by GitHub Pages using
[Jekyll](https://jekyllrb.com) and the [Minima](https://github.com/jekyll/minima) theme.
GitHub builds the site automatically every time something is pushed to `main` (it takes a minute or two).

Posts and pages are written in the Obsidian vault at
`Writing Projects/Blogs/creativebyways/`, which mirrors this repo, and are
published with the Enveloppe plugin (see below). They can also be edited here
directly.

## Adding a post

1. Create a note in `_posts/` named `YYYY-MM-DD-short-title.md`, e.g.
   `_posts/2026-12-01-winter-update.md`. The date and name become the post's
   date and web address (`/winter-update/`).
2. Start it with this header, then write the post in Markdown underneath:

   ```markdown
   ---
   title: "Winter Update"
   tags: [Games, form/blog-post, blog/creativebyways]
   share: true
   ---

   The first paragraph is used as the preview on the home page.

   ## A heading

   Some **bold**, some *italic*, and a [link](https://example.com).

   ![Screenshot of the game](../media/posts/winter-update/screenshot.png)
   ```

3. Put any images in a folder under `media/posts/`, e.g. `media/posts/winter-update/`,
   and link them as `../media/posts/...` as shown above. That form shows the
   image in Obsidian and works on the website. Obsidian's `![[image.png]]`
   embeds also work; Enveloppe converts them when publishing.
4. Publish it: with the note open in Obsidian, run **Enveloppe: Upload single
   current active note** from the command palette (Cmd+P). **Enveloppe: Upload
   only new notes** sends every shared note not yet on GitHub. Or, without
   Obsidian, commit and push it to this repo.

### Optional header fields

| Field | What it does |
|---|---|
| `share: true` | Lets Enveloppe publish the note. Without it the note stays private to the vault. |
| `tags: [Games, Writing]` | Adds the post to tag pages. A new tag also needs a page in `tags/` (copy `tags/games.html` and change the names). Tags containing `/` (the vault's `form/blog-post`, `blog/creativebyways`) are hidden on the site. |
| `image: /media/posts/winter-update/cover.png` | A cover image shown at the top of the post. |
| `excerpt: "..."` | Custom preview text for the home page instead of the first paragraph. |
| `date: 2026-12-01 18:30:00 +0000` | Exact publish time (otherwise taken from the file name). |
| `published: false` | Keeps a draft off the live site even if it is uploaded. |

## Pages

`pages/creative-resume.md` and `pages/curriculum-vitae.md` are the pages in the
top menu. The menu order is set by `header_pages` in `_config.yml`. A new page
goes in `pages/` with `layout: page`, `title:`, `permalink:` and `share: true` in its header.

## Publishing from Obsidian (Enveloppe)

Enveloppe uploads notes marked `share: true`, plus the images they embed, from
the vault to this repo. It is set up to:

- upload to `nateProjects/nateprojects.github.io`, branch `main`
- use each note's vault path, with `Writing Projects/Blogs/creativebyways/`
  removed, so `_posts/x.md` in the vault becomes `_posts/x.md` here
- leave auto-clean **off**, so it never deletes anything from the repo. To remove
  a post, delete it here on GitHub as well as in the vault.
- ignore notes outside `Writing Projects/Blogs/creativebyways/`, even if they
  are marked `share: true`.

### Connecting Enveloppe to GitHub

This is needed once per computer, and again whenever the token expires.

1. Create a GitHub token at https://github.com/settings/personal-access-tokens/new
   (a fine-grained token):
   - **Repository access:** Only select repositories → `nateprojects.github.io`
   - **Permissions → Repository permissions:** **Contents** read and write,
     **Pull requests** read and write
   - If Enveloppe won't connect with it, use a classic token instead
     (https://github.com/settings/tokens/new?scopes=repo).
2. In Obsidian, open **Settings → Enveloppe → GitHub configuration** and paste
   the token into the token field.
3. Run **Enveloppe: Test the connection to the configured repository** from the
   command palette (Cmd+P) to confirm it connects.
4. Optional test: in **Settings → Enveloppe → GitHub configuration**, turn on
   **Test mode** (it writes to the vault folder `zz-enveloppe-dryrun` instead of
   GitHub), upload one note, check the files in that folder have the same paths
   as this repo (`_posts/...`, `media/...`), then delete the folder and turn
   **Test mode** off again. While Test mode is on, nothing reaches GitHub.

It only sends notes and images. The theme files (`_config.yml`, `_layouts/`,
`_includes/`, `assets/`, `tags/`, `feed.json`) are maintained in this repo; the
copies in the vault are for reference. If you change them here, recopy them
into the vault, and vice versa.

## Previewing locally (optional)

With Ruby installed: `bundle install` once, then `bundle exec jekyll serve`
and open http://localhost:4000.

## Layout

| Path | Contents |
|---|---|
| `_posts/` | Blog posts (Markdown). |
| `pages/` | Menu pages (Markdown). |
| `media/` | Images. |
| `_layouts/`, `_includes/`, `assets/main.scss` | Small overrides of the Minima theme (pagination, tags, previous/next links). |
| `_config.yml` | Site title, menu, posts per page. |
