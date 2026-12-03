# bro.github.io

Showcase site for **Bro**, a small studio building focused Zimlets for
Zimbra 10 Classic.

Currently featuring [SignBro](https://github.com/Jery47/SignBro), a signature
template manager.

## Stack

Plain static site: HTML, CSS and a small amount of vanilla JavaScript.
No build step, no dependencies.

## Structure

```text
.
├── index.html
├── assets/
│   ├── app.js
│   ├── favicon.svg
│   ├── signbro-signatures.png
│   └── style.css
└── .nojekyll
```

## Local preview

Open `index.html` directly in a browser, or serve the folder:

```bash
python -m http.server 8000
```

## Deploy

Push to the repository and enable GitHub Pages on the `main` branch
(root folder). All asset paths are relative, so the site works from the
repository root or a project subpath.

## Editing

- Content: `index.html`
- Colours, spacing and layout: `assets/style.css`
- Copy button and footer year: `assets/app.js`
