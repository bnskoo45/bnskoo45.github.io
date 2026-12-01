# bnskoo45.github.io

One-page personal site, served by GitHub Pages at <https://bnskoo45.github.io>. It is plain HTML with no build step: what is in this folder is what visitors get.

| File | What it is |
|---|---|
| `index.html` | All the text and links |
| `style.css` | Fonts, colors and spacing |
| `files/` | PDFs the page links to (CV, slides, essays) |

Everything in this repository is public, including files the page doesn't link to.

## Preview

Double-click `index.html` to open it in your browser. After you save an edit, refresh the browser.

## Edit the text

Open `index.html` in VS Code. The text between the tags is what shows on the page.

- A paragraph: `<p>Your text.</p>`
- A list entry (research, talk, essay):
  ```html
  <li><strong><a href="LINK">Title</a></strong> (Where, year). One line about it.</li>
  ```
  To add an entry, copy an existing `<li>...</li>` and change it. To remove one, delete it.
- A whole section runs from `<section>` to `</section>`. Delete both tags and everything between them to remove it.
- Write `&amp;` for an ampersand (`Bain &amp; Company`).

**Yellow highlights are placeholders.** Each one is wrapped in `<mark>...</mark>`. Fill in the real text or link, then delete the `<mark>` and `</mark>` tags. Search the file for `<mark>` to find the ones that are left.

## Attach a file

1. Save it as a PDF. For slides: File → Export To → PDF in Keynote, or File → Save As → PDF in PowerPoint.
2. Put it in `files/` with a short lowercase name and no spaces, such as `cv.pdf` or `kaist-seminar.pdf`.
3. Link it: `<a href="files/cv.pdf">CV</a>`.

The name in the link must match the file name exactly, including capitals. `CV.pdf` and `cv.pdf` both work on a Mac, but only the exact match works on the live site.

Keep each file under 25 MB.

## Before you publish

- No `<mark>` left in `index.html`.
- Every link opens when you click it in the preview.
- The CV has no home address or phone number.
- Slides and essays contain nothing you or your collaborators want kept private.

## Publish for the first time

1. On github.com, create a **public** repository named exactly `bnskoo45.github.io`. Leave it empty: no README, no license.
2. In VS Code's terminal, from this folder:
   ```bash
   git init -b main
   git add .
   git commit -m "Initial site"
   git remote add origin https://github.com/bnskoo45/bnskoo45.github.io.git
   git push -u origin main
   ```
   VS Code opens a browser window for the GitHub sign-in on the first push.
3. In the repository, open **Settings → Pages**. Under "Build and deployment", set **Source** to "Deploy from a branch", **Branch** to `main` and `/ (root)`, then click **Save**.
4. Wait a minute or two, then open <https://bnskoo45.github.io>.

## Publish a change

```bash
git add .
git commit -m "Add CV and seminar slides"
git push
```

Or use VS Code's **Source Control** panel: stage the files with **+**, type a message, click **Commit**, then **Sync Changes**.

The live site updates within a couple of minutes. If it still shows the old version, hard-refresh with Cmd+Shift+R.

For a small text fix you can also edit `index.html` on github.com: open the file, click the pencil icon, change the text, and click **Commit changes**. Run `git pull` on your computer afterwards so the two copies match.

## Change the look

Colors are the variables at the top of `style.css`: the first block is light mode, the second is dark mode. The page follows the visitor's system setting. Fonts and spacing are further down the same file.
