# richardfreedman.github.io

Source for [richardfreedman.github.io](https://richardfreedman.github.io), the personal site of Richard Freedman (Haverford College): research profile, CV, publications, projects, and digital supplements for publications.

Built with the [Academic Pages](https://github.com/academicpages/academicpages.github.io) Jekyll template and deployed to GitHub Pages by the workflow in `.github/workflows/jekyll.yml` on each push to `main`.

**Digital supplements** (interactive figures, notebooks, and musical examples accompanying articles) are listed at [richardfreedman.github.io/supplements](https://richardfreedman.github.io/supplements/). Many were produced with [CRIM Intervals](https://github.com/HCDigitalScholarship/intervals).

## Where things live

See [EDITING.md](EDITING.md) for formats and how to add publications, projects and supplements.

| Content | Location |
|---|---|
| Site settings, sidebar profile | `_config.yml` |
| Header menu | `_data/navigation.yml` |
| Home, CV, Publications, Projects, Supplements pages | `_pages/` |
| Courses, public lectures | `_data/courses.yml`, `_data/public_lectures.yml` |
| One file per project | `_portfolio/` |
| Article supplements (guide + figures) | one folder each, e.g. `daser_lasso/`, `palestrina_josquin/` |

## Local preview

```zsh
conda activate jekyll
bundle exec jekyll serve -l   # then open http://localhost:4000
```
