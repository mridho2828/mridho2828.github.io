# Portfolio

Source for https://mridho2828.github.io. Plain HTML and CSS, with no build step.

| File | What it holds |
|---|---|
| `index.html` | All text and links |
| `styles.css` | Colors, spacing and layout |

## Preview

Open `index.html` in a browser.

## Edit

- **Text:** change it directly in `index.html`. Each part of the page is a `<section>` with a matching name, such as `experience` or `skills`.
- **New job:** copy an `<article>` block inside the `experience` section and edit it.
- **New project:** copy an `<article class="card">` block inside the `projects` section.
- **Accent color:** change `--accent` at the top of `styles.css`. It appears twice: once for light mode and once for dark mode.
- **Contact links:** they appear twice in `index.html`, in the sidebar and in the `contact` section shown on phones.

## Publish

GitHub Pages serves the `master` branch. After an edit, run:

```bash
git add index.html styles.css README.md
git commit -m "Update portfolio"
git push
```

Changes usually appear within a few minutes.

Everything in this repository is public. Before adding a resume PDF, remove any details you want to keep private.
