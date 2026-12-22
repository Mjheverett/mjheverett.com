# mjheverett.com

Personal site built with [Hugo](https://gohugo.io/) (extended, v0.158.0 or newer; last built with v0.172.4) and the [PaperMod](https://github.com/adityatelange/hugo-PaperMod) theme as a git submodule.

## Setup

```sh
brew install hugo
git clone --recurse-submodules git@github.com:Mjheverett/mjheverett.com.git
# or, in an existing clone:
git submodule update --init --recursive
```

## Develop

```sh
hugo server        # http://localhost:1313, live reload
```

## Build

```sh
hugo --gc --minify # output in public/
```

## Update

```sh
brew upgrade hugo
git submodule update --remote --merge themes/PaperMod
```

## Deploy

Cloudflare Pages builds and deploys on every push to `main`.

- Build command: `hugo --gc --minify`
- Output directory: `public`
- Environment variable: `HUGO_VERSION` = `0.172.4`. Keep it in step with the local version. PaperMod needs 0.158.0 or newer, and the Pages default is much older.
