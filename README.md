# App Name

App Name is a Sternbild app for App Purpose. Replace this paragraph with the description of the app.

## Links

- [Docs site](https://ahmedkhan-gh.github.io/app-template/)
- [Sternbild Assets](https://sternbild-org.github.io/organization/assets/)

## Docs

The docs use MkDocs Material and the shared `sternbild` plugin. The pinned install command is in `.github/workflows/pages.yml`. Run `mkdocs build --strict` to build the site in `build/docs-site`. Pages deploy from `main` with the Deploy Pages workflow, and the CI workflow checks the docs on each pull request.

## Template Use

This repository is a GitHub template for Sternbild apps. Follow these steps to create a new app from it.

1. Create the repository. Replace `name` with the lower case app name.

   ```sh
   gh repo create AhmedKhan-GH/name --public --template AhmedKhan-GH/app-template
   gh repo clone AhmedKhan-GH/name the folder for the app language, for example ~/RustroverProjects/name
   ```

2. Enable GitHub Pages with the workflow source.

   ```sh
   gh api -X POST repos/AhmedKhan-GH/name/pages -f build_type=workflow
   ```

3. Set the description and the Pages address.

   ```sh
   gh repo edit AhmedKhan-GH/name --description "App description" --homepage https://ahmedkhan-gh.github.io/name/
   ```

4. In `mkdocs.yml`, set `site_name` and `repo_url`. Set `accent` to the app colour. Keep `icon` on the placeholder hexagon until the app has its own mark, then point it to the mark on the Sternbild Assets page. Remove the comment from `product_font` and set it when the app has a display face.
5. In `README.md`, replace App Name, App Purpose and the description. Change the docs site link to the new Pages address.
6. In `docs/index.md`, write the introduction and the principles. In `docs/architecture/index.md`, describe the build. In `roadmap/core.yml`, replace the first feature.
7. Run the checks, then commit and push to `main`.

   ```sh
   sternbild-docs check-headings && sternbild-docs check-roadmap
   mkdocs build --strict
   ```

Copyright © 2026 Sternbild Organization, Inc.
