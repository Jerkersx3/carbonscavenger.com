# carbonscavenger.com

A static site built with plain HTML and CSS, using [Jekyll](https://jekyllrb.com/) for templating. GitHub Pages runs Jekyll automatically, so you don't need to install anything to deploy it.

## Layout

| Path | What it is |
|---|---|
| `index.html` | Home page |
| `about/index.html` | About us |
| `contact/index.html` | Contact us |
| `blog/index.html` | Blog index. Lists every post automatically, newest first |
| `_posts/` | **Blog posts go here** |
| `_layouts/default.html` | Shared navbar and footer used by every page |
| `_layouts/post.html` | Template for a single blog post |
| `assets/css/style.css` | All styles |

## Writing a blog post

1. Create a file in `_posts/` named `YYYY-MM-DD-short-title.md`, for example `2026-12-01-our-first-pilot.md`.
2. Start the file with this header, then write the post in Markdown below it:

   ```markdown
   ---
   layout: post
   title: "Our first pilot"
   author: "Your Name"
   ---

   The post text goes here...
   ```

3. Commit and push. The post shows up on `/blog/` with its date and title, and links to its own page.

You can do this directly on github.com: open the `_posts` folder, then choose **Add file → Create new file**.

## Deploying on GitHub Pages

Go to Settings → Pages → Source and choose "Deploy from a branch", with branch `main` and folder `/ (root)`. To use the custom domain, enter `carbonscavenger.com` under Custom domain.

## Previewing locally (optional)

You need Docker installed. From the repo folder:

```bash
docker compose up -d      # start (first run downloads the image)
docker compose logs -f    # watch build output / errors
docker compose down       # stop
```

Then open http://localhost:4000. Edits are picked up automatically; just refresh the page.
