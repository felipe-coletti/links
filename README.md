# Links

My links on a single page. The page is built before it is published, by a generator written in [Koji](https://github.com/koji-language/koji), so that it needs no JavaScript: readers and link previews that don't run scripts see all of it.

## Changing it

The content is in `data/`, apart from the code:

- `profile.json` has the `name` and, if there is one, the `photo`: the name of a file in `static/`.
- `links.json` has the links, in the order of the page. Each has a `name` and a `url`, which starts with `https://` or `mailto:`.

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

The code is licensed under the [MIT License](LICENSE). This excludes the visual identity (styles and icon) and the content.
