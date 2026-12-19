# Salomao Alves — Portfolio

Source of [salomaoalves.github.io](https://salomaoalves.github.io/), my personal portfolio: projects, experience and study notes. I'm a Data Engineer | Data Analyst | Data Scientist based in Brazil (remote, UTC-3).

## Run locally

You need [Ruby](https://www.ruby-lang.org/en/) and [Bundler](https://bundler.io/).

```sh
bundle install
bundle exec jekyll serve   # http://localhost:4000
```

## Structure

- `_posts/`: project write-ups shown on the home page (`hidden: true` keeps a post out of the listing)
- `_includes/page_text/`: text of the About, Knowledge and Languages pages
- `_includes/home-hero.html`: summary and contact buttons at the top of the home page
- `assets/Salomao_Alves_Resume.pdf`: the CV linked from the site
- `_config.yml`: site title, description and contact links

## Credits

Built on the [Hux Blog](https://github.com/Huxpro/huxpro.github.io) Jekyll theme by Huxpro (Apache License 2.0, see `LICENSE`), which is derived from the [Clean Blog Jekyll Theme](https://github.com/BlackrockDigital/startbootstrap-clean-blog-jekyll/) by Blackrock Digital LLC (MIT License).
