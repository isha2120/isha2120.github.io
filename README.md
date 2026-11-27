# Ineesha Sankar

Personal website: <https://isha2120.github.io/>

B.Tech student in IC Design and Technology at IIT Gandhinagar, working on analog, mixed-signal and digital CMOS design.

## Adding a project

1. Add a tile to `_data/projects.yml` with its `section`, `title`, `dates`, `sort` (YYYY-MM), `summary` and either a `page` on this site or an external `url`.
2. For a write-up page, add a Markdown file to `projects/` using `layout: project`, with `title`, `context`, `dates`, `repo` and `permalink`.

Tiles appear under their section on the homepage, newest first.

## Structure

```text
isha2120.github.io/
│
├── _data/projects.yml  # Homepage tiles
├── _includes/          # Site header and homepage footer
├── _layouts/           # Homepage and project page layouts
├── projects/           # Project write-up pages
├── assets/main.scss    # Site stylesheet
├── about.markdown      # More About Me page
├── index.markdown      # Homepage
├── 404.html            # Page-not-found page
└── _config.yml         # Site settings and section order
```

Built with Jekyll (Minima theme) and GitHub Pages.
