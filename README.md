# mgs-knowledge

Articles for the Knowledge Hub on https://mgs-sa.com (بوابة المعرفة). The site reads this repository through `/articles.ashx`.

- `index.json`: published articles, **newest first**. To unpublish one, remove its entry; the site updates within about 30 minutes, or immediately via `https://mgs-sa.com/articles.ashx?flush=1`.
- `articles/<slug>/ar.html` and `articles/<slug>/en.html`: body fragments (no `<html>`, `<head>` or `<h1>`).
- `topics.md`: log of published topics and the planned topic rotation.
- `CLAUDE.md`: writing and publishing rules for the weekly automated run.
