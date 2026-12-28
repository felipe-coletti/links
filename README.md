# Links

My links on a single page. The page is built before it is published, by a generator written in [Koji](https://github.com/koji-language/koji), so that it runs no JavaScript: readers and link previews that don't run scripts see all of it.

## Changing it

The content is apart from the code:

- `data/profile.json` has the `name`.
- `data/links.json` has the links, in the order of the page. Each has a `name` and a `url`, which starts with `https://` or `mailto:`. `"profile": true` marks a profile of mine: it is published as such (`rel="me"`, and the JSON-LD for search engines).
- `static/photo.jpg` is the photo, shown only if the file exists. It is cropped to a circle, so a square one fits best.
- `static/social.png` (1200×630) is the image of shared links, with the logo. It does not change with the name.

The build stops with an error if something is missing or invalid, and the site already published stays as it is.

## Building it

With `kojic` on your `PATH`, in the version that `.github/workflows/pages.yml` pins:

```sh
git clone <repository-url> links
cd links
kojic test src
kojic run src/site.kj site http://localhost:8000
python3 -m http.server -d site
```

## Publishing

Each push to `main` publishes the site with GitHub Pages. In a new repository, first choose **GitHub Actions** as the source, in Settings, Pages.

Koji is pinned to a version and its hash because its previews still bring breaking changes: a new one is adopted by changing both in the workflow.

## License

The code is licensed under the [MIT License](LICENSE). This excludes the visual identity (styles, logo and icon) and the content. The fonts, Cormorant Garamond and Raleway, are under the SIL Open Font License 1.1, each with its license next to it in `static/`. They are served by the site itself, so that no visit is reported to a font service.
