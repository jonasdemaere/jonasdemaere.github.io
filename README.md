# jonasdemaere.com

Personal website of Jonas De Maere — wine, supply chain, and data.

Built with [Hugo](https://gohugo.io/). The design is based on the [al-folio](https://github.com/alshedivat/al-folio) theme (MIT license, see [LICENSE](LICENSE)).

## Preview on your computer

Install Hugo once:

```powershell
winget install Hugo.Hugo.Extended
```

Then, in the VS Code terminal:

```bash
hugo server
```

Open http://localhost:1313. The page refreshes each time you save a file. Press `Ctrl+C` to stop.

## Add content

| To add | Do this |
| --- | --- |
| A blog post | Create `content/blog/2027-01-31-my-title.md`. The date and web address (`/blog/2027/my-title/`) come from the filename. `hugo new blog/2027-01-31-my-title.md` creates the file with the header filled in. |
| An appearance | Create `content/news/2027-01-31-my-title.md` |
| A winery | Add an entry to `data/wineries.yml` |
| A publication | Add an entry to `data/publications.yml` |
| Resume changes | Edit `data/cv.yml`. The PDF behind the icon is a separate file: put the new one in `assets/pdf/` and update `cv_pdf` in `content/cv.md`. |

Posts dated in the future are not published until a build runs on or after that date. To see them locally, use `hugo server --buildFuture`.

Images go in `assets/img/posts/`. Smaller versions are made automatically:

```
{{< figure path="assets/img/posts/my-photo.jpg" alt="What the photo shows" >}}
```

A YouTube video:

```
{{< video id="y49RYecdrGw" >}}
```

## Publish

Commit and push to `main`. GitHub builds the site and publishes it within a few minutes.

## Where things are

| Folder | What it holds |
| --- | --- |
| `content/` | Pages, blog posts and appearances |
| `data/` | Wineries, resume, publications, social media links |
| `assets/` | Images, PDFs, styles (`assets/css/main.css`) and scripts |
| `layouts/` | Page templates |
| `static/` | Files copied as they are, such as `robots.txt` and `llms.txt` |
| `hugo.toml` | Site settings and navigation menu |
