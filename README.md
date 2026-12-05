# cahyowl.github.io

Personal academic homepage of Cahyo Widoko Laksono, served by GitHub Pages at <https://cahyowl.github.io>.

GitHub Pages builds the site with Jekyll on every push to `main`; no build step is needed locally.

## Where things are

| What | File |
| --- | --- |
| Header (name, role, links, navigation) and footer | `_layouts/default.html` |
| Profile links (Scholar, ORCID, GitHub, LinkedIn, Medium) and CV path | `_config.yml` |
| Home page: bio, news, publications, presentations, projects, education, honours | `index.md` |
| Blog index and media features | `blog.md` |
| Blog posts | `posts/*.md` (layout `post`) |
| News archive | `posts/news.md` |
| Styles (light/dark colours at the top) | `assets/css/style.css` |
| Profile photo | `assets/img/profile.jpg` (square, 600 px) |
| CV | `CAHYO_LAKSONO_CV_2026.pdf` |

## Content still to come

Boxes for content that is not yet available use `class="soon-block"` (search the repository for `soon-block`). Replace or remove them as the content is published.

## Adding a blog post

Create a Markdown file in `posts/` with `layout: post`, a `title`, a `date` and a `description` in the header, then add an entry for it under "Posts" in `blog.md`. Media features go under "Featured in media" in the same file.

## Credits

Layout adapted from [Eugenie Y. Lai's homepage](https://github.com/eugenielai/eugenielai.github.io), itself adapted from [Pingchuan Ma's homepage](https://github.com/PingchuanMa/PingchuanMa.github.io). Previous theme by [orderedlist](https://github.com/orderedlist).
