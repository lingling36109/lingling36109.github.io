# That's Not What You Wrote

Notes on what C++ compilers actually emit. Built with [Hugo](https://gohugo.io) and the [PaperMod](https://github.com/adityatelange/hugo-PaperMod) theme, deployed to GitHub Pages by `.github/workflows/hugo.yml`.

## Local preview

```sh
git clone https://github.com/lingling36109/lingling36109.github.io.git
cd lingling36109.github.io
git clone https://github.com/adityatelange/hugo-PaperMod.git themes/PaperMod   # theme (CI pins a commit)
hugo server -D        # -D includes drafts; needs Hugo extended >= 0.158
```

## New post

```sh
hugo new posts/my-post-slug.md
```

The template adds a toolchain block (compiler, flags, target) and a Compiler Explorer link. Set `draft: false` when it's ready; pushing to `main` deploys.

## Shortcodes

- `{{</* toolchain */>}}`: renders the `toolchain:` front matter
- `{{</* godbolt "https://godbolt.org/z/..." */>}}`: "View on Compiler Explorer" link
