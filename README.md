# CS50W Project 0 — Search

A front-end replica of Google's search pages, built with plain HTML and CSS as
part of [CS50's Web Programming with Python and JavaScript](https://cs50.harvard.edu/web/).

[![Demo](https://img.youtube.com/vi/_1GBMMZeD74/0.jpg)](https://www.youtube.com/watch?v=_1GBMMZeD74)

## Features

- **Google Search** (`index.html`) — logo, search box, and both a *Google Search* and
  an *I'm Feeling Lucky* button.
- **Google Images** (`images.html`) — logo with the "images" caption, a search box
  and a *Google Search* button.
- **Advanced Search** (`advanced.html`) — all fields of the classic advanced
  search form, each with its explanatory hint.

Every form submits a real query to Google: the simple and image forms use `q`,
while the advanced form uses `as_q`, `as_epq`, `as_oq`, `as_eq`, `as_nlo` and
`as_nhi`.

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

## Requirements checklist

- [x] Search box is on every page and uses the `q` parameter.
- [x] Both buttons on the homepage sit on their own line, below the search box.
- [x] "Google Search" is on the left and "I'm Feeling Lucky" on the right.
- [x] The advanced form lists every field with its description.
- [x] Only HTML/CSS is used — no external libraries.
