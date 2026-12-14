# Jake Peterson Resume (Hugo)

A Hugo port of the Start Bootstrap Resume page. The layout, Bootstrap styling, responsive sidebar, scrollspy, profile image, resume content, and external analytics integration are retained.

## Run in a development container

The container installs Hugo Extended, Go, and GitHub Copilot CLI; port `1313` is forwarded automatically.

With VS Code, open this folder with the Dev Containers extension and choose **Reopen in Container**.

With the Dev Containers CLI and Docker, run:

```sh
npm install -g @devcontainers/cli
devcontainer up --workspace-folder .
devcontainer exec --workspace-folder . hugo version
devcontainer exec --workspace-folder . copilot
```

The first Copilot CLI launch may prompt you to sign in. To preview the site in the container, run:

```sh
hugo server --bind 0.0.0.0
```

No local Hugo installation is needed when using the development container.

## Run locally

Install [Hugo](https://gohugo.io/installation/), then run:

```sh
hugo server
```

Build the static site into `public/` with:

```sh
hugo
```

## Deploy to GitHub Pages

The included `.github/workflows/pages.yaml` builds and deploys the site when changes are pushed to `master`. In the repository settings, enable GitHub Pages with **GitHub Actions** as the source.

## Edit resume content

Update `data/resume.yaml` to change the profile, social links, section navigation, experience, skills, education, and interests. The template is in `layouts/index.html`; shared document metadata and external assets are in `layouts/_default/baseof.html`.

The original profile photo, favicon, compiled theme stylesheet, and navigation script are kept under `static/`. Font Awesome, Google Fonts, Bootstrap JavaScript, and analytics are loaded externally, matching the source project.

The original Start Bootstrap theme is MIT licensed; see `LICENSE`.
