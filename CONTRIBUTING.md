# Contributing to Thrash Technologies — Official Website

Thanks for helping! Bug reports, ideas and pull requests are all welcome. Please follow the [Code of Conduct](CODE_OF_CONDUCT.md). Report security problems privately as described in [SECURITY.md](SECURITY.md), not in public issues.

## Reporting bugs and ideas

Open an [issue](https://github.com/Thrash-Technologies/Official-Website/issues) and include:

- the Thrash Technologies — Official Website version (the release tag, e.g. `v0.1.0+1`),
- the browser and its version, and the operating system,
- what you did, what you expected, and what happened,
- a screenshot or the error text, if there is one.

## Project layout

| Path | Content |
|---|---|
| `index.html` | The whole page |
| `styles.css`, `favicon.svg` | Styles and icon |
| `docs/` | Preview image |
| `.github/workflows/pages.yml` | Deployment |

## Development setup

```bash
python3 -m http.server 8000
```

Then open <http://localhost:8000>.

## Guidelines

- Plain HTML and CSS, without scripts or trackers.
- Update the project cards, the project count and the README together.
- Check the page at phone, tablet and desktop width, and with the keyboard.

## Pull requests

Every change starts with an issue (bugs included), and every issue and pull request gets labels: a type, a platform/scope and an area.

1. Fork the repository and create a branch from `main` (for example `feat/zip-extract`).
2. Make focused commits with clear messages in the imperative mood ("Add ZIP extract").
3. Bump the version with `scripts/version.py` (`set X.Y.0` for the first PR of a milestone, otherwise `bump build`; `bump patch` for a fix to a released version), run `python3 scripts/version.py check`, test the parts you touched in a browser, and describe how you tested it in the pull request.
4. Open the pull request against `main` with labels, the milestone and `Closes #n`.

## License

By contributing, you agree that your contributions are licensed under the [GNU General Public License v3.0 or later](LICENSE).
