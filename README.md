# bhurst.me

This site uses Jekyll and plain CSS. The bio lives in `index.html`, and the project cards come from `_data/projects.yml`.

## Run locally

Install the Ruby version in `.ruby-version`, then run these commands from the repository root.

```sh
bundle install
bundle exec jekyll serve
```

Open `http://localhost:4000/`. For a Cloud preview, use `bundle exec jekyll serve --host 0.0.0.0 --port 4000`.

Run the dependency audit and production build locally.

```sh
bundle exec bundler-audit check --update
JEKYLL_ENV=production bundle exec jekyll build --strict_front_matter
```

The generated site is in `_site/`.

## Publish

GitHub Actions builds pull requests and deploys from `src` to the `github-pages` environment. To switch from branch publishing, select **GitHub Actions** under **Settings → Pages → Build and deployment → Source** after merging the workflow. Keep the custom domain set to `bhurst.me`, then run **Build and deploy site** from `src` in the Actions tab.

Verify the homepage, stylesheet, and favicon at `https://bhurst.me/`. If the cutover fails, restore **Deploy from a branch** with `master` and `/ (root)` to serve the previous build while you investigate.
