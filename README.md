# bhurst.me

This site uses Jekyll and plain CSS. The bio lives in `index.html`, and the project cards come from `_data/projects.yml`.

## Run locally

Install the Ruby version in `.ruby-version`, then run these commands from the repository root.

```sh
bundle install
bundle exec jekyll serve
```

Open `http://localhost:4000/`.

Run the dependency audit and production build locally.

```sh
bundle exec bundler-audit check --update
JEKYLL_ENV=production bundle exec jekyll build --strict_front_matter
```

The generated site is in `_site/`.
