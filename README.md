# Sen Zhang’s academic website

This GitHub Pages site is adapted from the MIT-licensed [al-folio](https://github.com/alshedivat/al-folio) template. It uses Jekyll and preserves the existing site URL at [jsenz7.github.io](https://jsenz7.github.io).

## Preview

With Ruby 3.3 and Bundler installed:

```sh
bundle install
bundle exec jekyll serve --host 127.0.0.1
```

Open [http://127.0.0.1:4000](http://127.0.0.1:4000).

## Update

- Edit the homepage, research, teaching, and CV pages in `_pages/`.
- Edit publications in `_data/faculty_publications.yml`. Add `featured: 1`, `2`, or `3` to the papers that should appear on the homepage, in that order.
- Update navigation and profile links in `_data/faculty.yml`.
- Replace `assets/faculty/Sen-Zhang-CV.pdf` when updating the public CV.

Pull requests targeting `main` build the site. The Deploy site workflow publishes builds from `main` to the existing `gh-pages` branch. The MagTex project uses its own repository and is linked at its existing public address.
