# Editing guide

A quick reference for updating richardfreedman.github.io. This file is not part of the website.

## What to edit, and what to leave alone

| Edit freely | Replace, don't hand-edit | Leave alone |
|---|---|---|
| `_pages/*.md`: home, CV, supplements list | Interactive `.html` files in supplement folders (re-export from the notebook) | `_layouts/`, `_includes/`, `_sass/`, `assets/` (theme) |
| `_pages/publications.md`: all publications<br>`_pages/presentations.md`: lectures and presentations | Figures (`.svg`, `.jpg`) in supplement folders | `_pages/*.html` (list templates for projects, courses, public lectures) |
| `_portfolio/*.md`: one per project | | `.github/workflows/`, `Gemfile` |
| `<folder>/README.md`: each supplement guide | | `_site/`, `vendor/` (generated) |
| `_config.yml`: name, sidebar profile, links | | |
| `_data/navigation.yml`: header menu | | |
| `_data/courses.yml`: courses, syllabus links, and workshops | | |
| `_data/public_lectures.yml`: pre-concert talks, outreach | | |

**Rule of thumb:** if it ends in `.md` or `.yml`, it's content. Folders starting with `_` (other than `_pages`, `_portfolio` and `_data`) hold the theme.

## How a Markdown file is laid out

Every page starts with a **front matter** block between two `---` lines, written in YAML (`key: value`). Ordinary Markdown follows.

```markdown
---
title: "Page Title"
permalink: /some-address/
---

Ordinary **Markdown** goes here: paragraphs, [links](/supplements/), lists, images.
```

YAML tips:
- Put any value containing a colon, `#` or quotation marks in quotes: `title: "Lasso: A Second Look"`.
- Inside 'single quotes', write an apostrophe twice: `'Palestrina''s Mass'`.
- Indent with spaces, never tabs.
- A `#` starts a comment, so `date: 2026-01-01 # TODO` is fine.

## Publications: `_pages/publications.md`

All publications are in this one Markdown file, under the headings Books, Articles, Reviews and Dictionary Articles. Each entry is one paragraph, with a blank line between entries. Add new items at the top of their section.

```markdown
“Article Title,” *Journal Name* 12 (2026), 1–20. **[Digital Supplement]({{ "/folder_name/" | relative_url }})**
```

- `*asterisks*` give italics, and `[link text](https://...)` makes a link, e.g. to a DOI.
- Add the **Digital Supplement** link only for articles that have a supplement folder. Copy it from an existing entry and change the folder name.

## Projects: `_portfolio/`

```markdown
---
title: "Project Name"
excerpt: "One or two sentences for the Projects list. [Link](https://...)"
collection: portfolio
order: 4                      # position on the Projects page
---

Longer description, shown on the project's own page.
```

## Lectures and presentations: `_pages/presentations.md`

One Markdown file, Scholarly Presentations, newest first, one paragraph per entry. (Teaching workshops with their own materials, such as Melbourne, Heidelberg and AMS–NEH, go under "Workshops" in `_data/courses.yml` instead.)

```markdown
(with Co-presenter), “Title.” Paper presented at *Conference Name*, Host Institution, City, Month Day, Year. [Video](https://...)
```

Public lectures and pre-concert talks go in `_data/public_lectures.yml` instead (see below).

## Courses: `_data/courses.yml`

All courses live in this one YAML file, grouped by institution. Edit it, not `_pages/courses.html`. Institutions appear on the page in the order listed.

```yaml
- institution: "Haverford College"
  url: "https://www.haverford.edu/music"     # optional
  courses:
    - title: "Course Title"                   # required
      category: "Introductory Courses"        # optional: groups courses under a subheading
      number: "MUSC 220"                      # optional
      terms: "Fall 2024, Spring 2026"         # optional
      description: "One sentence."            # optional
      syllabus: "/files/syllabi/musc220.pdf"  # optional: a PDF in files/syllabi/, or a full https:// link
      url: "https://..."                      # optional: course website
    - title: "Another Course"

- institution: "Another University"
  courses:
    - title: "..."
```

The dash (`-`) starts each new institution or course, and the indentation shows what belongs to what (two spaces per level).

## Public lectures: `_data/public_lectures.yml`

Pre-concert talks and outreach, grouped into sections. Edit it, not `_pages/public.html`. List newest first within each section.

```yaml
- section: "Pre-Concert Talks: Philadelphia Chamber Music Society"
  host_url: "https://www.pcmsconcerts.org"        # optional: links the heading
  items:
    - title: "Haydn’s Op. 33 in Context"         # required; *asterisks* for italics
      performers: "Brentano Quartet"              # optional
      date: "May 4, 2025"                         # optional, shown as written
      note: "Recorded lecture"                    # optional
      url: "https://..."                          # optional
```

To add a talk, copy an existing item (the lines from `- title:` down to the next `- title:`), paste it at the top of its section, and change the values.

## Digital supplements: one folder per article

Each folder (e.g. `daser_lasso/`) holds a `README.md` guide plus its figures and interactive HTML files. The guide begins with:

```markdown
---
title: "Short Article Title: Digital Supplement"
permalink: /daser_lasso/      # must be exactly /<folder name>/
---
```

The permalink must match the folder name, because the guide links its figures with paths relative to the folder:

```markdown
<img src="SVG/Figure_1.svg" width="800">
[Interactive version](notebook_output.html)
```

### Adding a new supplement

1. Create the folder, e.g. `new_article/`, and put the figures and HTML exports in it.
2. Write `new_article/README.md` with the front matter above (`permalink: /new_article/`).
3. Add an entry to `_pages/supplements.md`, following the existing ones.
4. In `_pages/publications.md`, add a **Digital Supplement** link to the article's entry.
5. Optional: to give the guide a wide layout with no sidebar, copy one of the supplement-folder blocks under `defaults:` in `_config.yml` and change the `path`.

## Other common changes

- **Home page / research profile:** `_pages/about.md`
- **CV:** `_pages/cv.md`. Its Publications, Scholarly Presentations, Public Lectures and Teaching sections link to their own pages, so update those lists there. The links at the top point to the Google Doc CV, which must be shared as "Anyone with the link can view."
- **Sidebar** (photo, bio, ORCID, Scholar): `author:` in `_config.yml`. The photo goes in `images/`.
- **Header menu:** `_data/navigation.yml`

## Preview, then publish

```zsh
conda activate jekyll
bundle exec jekyll serve -l     # open http://localhost:4000
```

Saved changes appear in the browser automatically, except changes to `_config.yml`, which need a restart (Ctrl-C, then run it again). When the preview looks right, commit and push to `main`. GitHub rebuilds the live site in a minute or two; progress is shown on the repo's **Actions** tab.
