# Thrash Technologies — Official Website

The static homepage for [Thrash Technologies](https://github.com/Thrash-Technologies), featuring the organization's open-source projects.

## Preview

<p align="center">
  <img src="docs/preview.png" width="70%" alt="Thrash Technologies homepage hero with project navigation">
</p>

## Run locally

Serve this directory with any static HTTP server, for example:

```bash
python3 -m http.server 8000
```

Then open <http://localhost:8000>.

## Deploy to GitHub Pages

The workflow in `.github/workflows/pages.yml` publishes the root of the `main` branch on each push and can also be run manually. In the repository's **Settings → Pages**, select **GitHub Actions** as the build and deployment source.

## Featured projects

- [README Generator](https://github.com/Thrash-Technologies/Readme-Generator) — generate a badge-styled README from JSON.
- [CV Generator](https://github.com/Thrash-Technologies/CV-Generator) — create a themed, selectable-text A4 resume.
- [Email Sender](https://github.com/Thrash-Technologies/Email-Sender) — send email from a static site using your own Resend credentials.
