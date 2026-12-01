
# Electrodynamics

Notes for Classical Electrodynamics

## Usage

The book is built with [Jupyter Book 2](https://jupyterbook.org) (which runs on [MyST](https://mystmd.org)). Its configuration and table of contents live in `electrodynamics/myst.yml`; the old Jupyter Book 1 files (`_config.yml`, `_toc.yml`) are gone. Jupyter Book 2 needs [Node.js](https://nodejs.org) 20 or newer as well as Python.

### Building the book

1. Clone this repository
2. Install the dependencies: `uv sync` (or `pip install -r requirements.txt` inside a virtual environment)
3. (Optional) Edit the book's source files in the `electrodynamics/` directory
4. From inside `electrodynamics/`, run one of:
   - `jupyter book start` for a live preview at <http://localhost:3000> that rebuilds as you edit
   - `jupyter book build --html` for a static site in `electrodynamics/_build/html/`
   - `jupyter book clean` to remove existing builds

The notebooks contain no code cells, so nothing needs to be executed during a build.

### Notation

Griffiths' script r (the separation vector $\vec{r} - \vec{r}\,'$) is written `\scriptr` in the notebooks. On the site, `myst.yml` defines it and `images/script_r/griffiths-script-r.css` draws it with Griffiths' glyph; in Jupyter, a hidden cell (tagged `remove-cell`) near the top of each notebook defines it.

### Hosting the book

GitHub Pages serves the site from `https://physics-enjoyer.github.io/electrodynamics/`, so build with that base URL and push the result to the `gh-pages` branch:

```bash
cd electrodynamics
BASE_URL=/electrodynamics jupyter book build --html
ghp-import -n -p -f _build/html
```

Without `BASE_URL` the pages load but their links, styles and images point at the wrong paths. To deploy automatically on every push instead, run `jupyter book init --gh-pages` to generate a GitHub Actions workflow. See the [Jupyter Book publishing docs](https://jupyterbook.org) for other hosts.

## Contributors

We welcome and recognize all contributions. You can see a list of current contributors in the [contributors tab](https://github.com/Physics-Enjoyer/electrodynamics/graphs/contributors).

## Credits

This project is created using the excellent open source [Jupyter Book project](https://jupyterbook.org/) and was originally generated from the [executablebooks/cookiecutter-jupyter-book template](https://github.com/executablebooks/cookiecutter-jupyter-book).
