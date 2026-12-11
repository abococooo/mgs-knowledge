# Weekly article run: rules

Audience: quality, compliance and management professionals and decision makers in Saudi Arabia, Egypt and the GCC.
Owner: MGS — Modern International Solutions (الحلول الدولية الحديثة), https://mgs-sa.com.

## Each week
1. Read `topics.md`. Pick the next pillar and a topic not covered before. Never repeat a topic or angle.
2. Research with WebSearch/WebFetch. Verify every clause number, edition year, date, figure and regulation name against an authoritative source (iso.org, the official regulator site, the standard's published abstract). If you cannot verify a fact, leave it out. Never invent statistics, quotes, case studies or client names. Paraphrase sources; at most one quote under 15 words per source.
3. Write `articles/<slug>/ar.html` (Modern Standard Arabic, 900–1300 words) and `articles/<slug>/en.html` (the same content in natural English, not a literal translation).
   - Slug: lowercase English words and hyphens.
   - Structure: an intro (problem and why it matters), 5–8 `<h2>` sections with practical examples, at least one `<table>` or `<blockquote>` worked example, a `<div class="box"><strong>…</strong> …</div>` takeaway, and `<div class="refs"><strong>…</strong><ul>…</ul></div>` with 2–5 references and links.
   - End every article with this byline as the very last element (after the references):
     Arabic: `<p class="byline"><strong>إعداد الفريق الاستشاري لشركة MGS</strong><br><a href="mailto:info@mgs-sa.com">info@mgs-sa.com</a></p>`
     English: `<p class="byline"><strong>Prepared by the MGS consulting team</strong><br><a href="mailto:info@mgs-sa.com">info@mgs-sa.com</a></p>`
   - Allowed tags: p, h2, h3, ul, ol, li, strong, em, table, tr, th, td, blockquote, div.box, div.refs, a (external links with target="_blank" rel="noopener"; mailto:info@mgs-sa.com in the byline), br (byline only). No scripts, styles, images or h1.
   - Tone: practical and specific, no marketing fluff, no political, religious or nationality topics.
4. Self-check before publishing: facts verified, links open (HTTP 200), no repeated text, the Arabic reads naturally, and the HTML is well-formed.
5. Add the entry at the TOP of `index.json` (slug, date YYYY-MM-DD, cat, minutes = words/180 rounded, ar{title, summary ≤ 200 chars}, en{title, summary}). Validate the JSON. Add a row at the top of `topics.md` and update "Next pillar".
6. Commit ("Article: <slug>") and push to `main`. Then open `https://mgs-sa.com/articles.ashx?flush=1&l=ar` and confirm that the new article appears in the list, and that `https://mgs-sa.com/articles.ashx?s=<slug>&l=ar` and `&l=en` both load.
