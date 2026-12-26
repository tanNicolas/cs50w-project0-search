# CS50W Project 0 — Search

A front-end replica of Google's search pages, built with plain HTML and CSS as
part of [CS50's Web Programming with Python and JavaScript](https://cs50.harvard.edu/web/).  
You can visit a hosted version on AWS S3 [here](https://cs50w-project0-search.s3.us-east-1.amazonaws.com/index.html).

> **Specification:** <https://cs50.harvard.edu/web/projects/0/search/>

## Demo

A video is **required** by the course

[![Project0](https://img.youtube.com/vi/_1GBMMZeD74/0.jpg)](https://www.youtube.com/watch?v=_1GBMMZeD74)

## Features

- **Google Search** (`index.html`) — logo, rounded search box, and both a
  _Google Search_ and an _I'm Feeling Lucky_ button, stacked beneath the box.
- **Google Images** (`images.html`) — logo with the "images" caption, a search
  box and a _Google Search_ button.
- **Advanced Search** (`advanced.html`) — the four advanced search fields, each
  with its explanatory hint.

Every form submits a real query to Google:

| Page            | GET parameters                                |
| --------------- | --------------------------------------------- |
| `index.html`    | `q`, plus `btnK` / `btnI` for the two buttons |
| `images.html`   | `q`                                           |
| `advanced.html` | `as_q`, `as_epq`, `as_oq`, `as_eq`            |

`btnI` is the parameter Google uses for _I'm Feeling Lucky_: the browser is
redirected straight to the first result, bypassing the results page (Google may
show a redirect notice, which the spec says to expect).

## Files

| File            | Purpose                                              |
| --------------- | ---------------------------------------------------- |
| `index.html`    | Google Search homepage                               |
| `images.html`   | Google Images homepage                               |
| `advanced.html` | Advanced Search form                                 |
| `style.css`     | Shared styles for the search pages                   |
| `favicon.png`   | Favicon used by all pages                            |
| `image.html`    | Scratch page kept while working on the images layout |

## Usage

The project is static — no build step and no dependencies. Open `index.html`
directly in a browser, or serve the folder locally:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Specification checklist

Per the [official spec](https://cs50.harvard.edu/web/projects/0/search/):

- [x] **Pages** — `index.html` (Search), `images.html` (Image Search),
      `advanced.html` (Advanced Search); upper-right links between them.
- [x] **Text Search** — `q` parameter, centered bar with rounded corners,
      button beneath the bar.
- [x] **Image Search** — submits to Google's image results.
- [x] **Advanced Search** — the four fields (`as_q`, `as_epq`, `as_oq`, `as_eq`),
      stacked vertically and left aligned, with a blue "Advanced Search" button.
- [x] **Visual Consistency** — fields left aligned, blue button with white text.
- [x] **Lucky** — `btnI` sends the user straight to the first result.
- [x] **Aesthetics** — CSS resembles Google's own.
