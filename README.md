# Yiyuan Zhang — academic homepage

Source for <https://yy-zhang1999.github.io>, built with the [al-folio](https://github.com/alshedivat/al-folio) Jekyll template and deployed by GitHub Actions (`.github/workflows/deploy.yml` builds the site and pushes it to the `gh-pages` branch).

## Where to edit

| What | File |
| --- | --- |
| Bio, subtitle, photo settings | `_pages/about.md` |
| Profile photo | `assets/img/prof_pic.jpg` (replace the placeholder) |
| Publications | `_bibliography/papers.bib` (`selected = {true}` shows a paper on the home page) |
| Venue badges | `_data/venues.yml` |
| Social links (Scholar, LinkedIn, ORCID) | `_data/socials.yml` |
| CV page | `_data/cv.yml`; PDF at `assets/pdf/CV_Yiyuan_Zhang.pdf` |
| News items | add files to `_news/`, then set `announcements.enabled: true` in `_pages/about.md` |
| Site title, URL, theme options | `_config.yml` |

## Preview locally

With Docker: `docker compose up`, then open <http://localhost:8080>.

Without Docker: `bundle install && bundle exec jekyll serve`.
