# DisasterWorld project page

This repository contains the [project website](https://disasterworld.github.io/) and [documentation](https://disasterworld.github.io/docs/). For the simulator and scene builder, see [DisasterWorld](https://github.com/DisasterWorld/DisasterWorld).

## Preview locally

Run the following command from the repository root, then open [the homepage](http://127.0.0.1:8000/) or [the docs](http://127.0.0.1:8000/docs/).

```bash
python3 -m http.server 8000 --bind 127.0.0.1
```

The homepage uses plain HTML, CSS and JavaScript. The repository includes the rendered documentation, so you can preview the whole site without installing the build tools.

## Edit the documentation

| To change | Edit |
| --- | --- |
| Guide text and examples | Markdown files under `docs-src/` |
| Homepage and sidebar order | `docs-src/index.md` |
| Sphinx and [Furo](https://pradyunsg.me/furo/) settings | `docs-src/conf.py` |
| Custom styles | `docs-src/stylesheets/extra.css` |
| Redirects for renamed pages | `docs-src/redirects/` |

Use Python 3.12 or later to install the build tools and render the guides.

```bash
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements-docs.txt
.venv/bin/python -m sphinx -b dirhtml -d .cache/sphinx -W --keep-going docs-src docs
```

After editing a guide, rerun the last command and refresh the preview. Sphinx writes the HTML, styles, scripts and search index to `docs/`.

## Publish changes

GitHub Pages serves the root of `main`. Include both `docs-src/` and the rebuilt `docs/` in a documentation update. If a URL changes, update `sitemap.xml` and add a redirect at the old path. The `.nojekyll` file lets Pages serve directories such as `docs/_static/`.

The [documentation workflow](.github/workflows/docs.yml) checks the build and makes a copy available as a downloadable artifact.

## Update the project page

Edit `index.html` for the main page. The Code and Dataset links each appear in the header and the resource cards. The Task Formulation figure follows the observation, reporting and matching definitions in the [paper](https://arxiv.org/abs/2612.06219), in `sections/task.tex` and `sections/evaluation.tex`.

The image viewer, Environments playlist and scene generation controls live in `static/js/index.js`. To add a clip, put the video and its JPEG poster in `static/videos/` under the appropriate subdirectory. Use the same filename stem for both, such as `<disaster>_<locality>_<shot>`. Add environment clips to the `SCENES` table in `static/js/index.js`.

### Image and video formats

- Figures in `static/images/` are JPEGs up to 2400 px wide for full-width figures and 960 px for grid tiles.
- The [project video](https://disasterworld.github.io/video/) uses H.264 at 1080p, CRF 27, a 1.6 Mb/s cap, AAC audio and `+faststart`. Its poster is `disasterworld.jpg`.
- Scene and survivor clips use H.264 at CRF 28 with `+faststart`, no audio and posters taken at one second. Scene clips are 1280 px wide and play once per playlist cycle. Flyovers run at 1.5× speed. Survivor clips are 960 px wide and loop by playing forward and backward.

The original video and clip list are `showcase/final_drafts/clean_no_music.mp4` and `showcase/scene_videos/usable_clips.md` in the project workspace. The observation image in `static/images/task/` comes from `disaster_scene_review_corrected_2026-10-02/Tornado/Suburban/level_2/photos/close_damage_01.png`.

## License

This site uses the [Nerfies template](https://github.com/nerfies/nerfies.github.io) and is licensed under [Creative Commons Attribution-ShareAlike 4.0 International](http://creativecommons.org/licenses/by-sa/4.0/). The footer includes the template attribution.
