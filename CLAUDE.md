# Docsify Guide and Course Jumpstart

A single web page (`index.html`) that asks a few questions, previews the result as a live Docsify site and downloads
a course or guide as a zip – for Docsify-This, or as a complete Docsify Starter Kit. Everything runs in the browser:
there's no web server code, and nothing is uploaded.

- **Courses** use the [Docsify Open Course Starter Kit](https://github.com/hibbitts-design/docsify-open-course-starter-kit),
  read from its latest release on jsDelivr.
- **Guides** use the [Docsify Open Publishing Starter Kit](https://github.com/hibbitts-design/docsify-open-publishing-starter-kit),
  read from its `main` branch until its next release has the Open Education Essentials guide (then remove
  `fixedVersion: 'main'` in the `kits` list).

## Trying it

The preview runs the kit's page in a frame made in the browser, which doesn't work from a `file://` page. Serve the
folder instead:

```bash
python3 -m http.server 8790
```

Then open http://localhost:8790/.

## Checking it

Before each commit, with the folder served as above, open http://localhost:8790/tests/check.html. It builds the
example course and guide from fixed answers (`tests/check.html` lists them) and compares their pages with
`tests/expected/course.json` and `guide.json`, then checks that each kit still has the lines below. Every line
should say "passed". When the pages change on purpose, save the new ones with the link under the failed check and
replace the file in `tests/expected/`.

## What it relies on in each kit

The kits stay unchanged, so these are kept here. If a kit changes one of them, change the `kits` list in
`index.html` too – otherwise Jumpstart carries on without an error, but courses or guides lose the change.

| In the kit | Course kit | Publishing kit | What Jumpstart does with it |
|---|---|---|---|
| Site name line in `docs/index.html` | `name: 'Docsify Open Course Starter Kit',` | `name: 'Open Education Essentials',` | Puts the course or guide name there |
| `var footer = false;` in `docs/index.html` | ✓ | ✓ | Switches it to `true` when there's a licence |
| `docsify@5/dist/docsify.min.js` script tag | ✓ | ✓ | The preview adds its settings just before it |
| `assets/css/custom.css` link | ✓ | ✓ | Colours and custom CSS go into that file; the preview adds them right after the link |
| `assets/favicon/favicon.png` link | ✓ | ✓ | A favicon chosen in More options replaces that file (the preview swaps the link) |

The kits' sample images (outside `assets/`) are all left out of the zips. The sample photos come from this
folder's `images/` instead – `pencils-banner.jpg` for courses (Lucas George Wendt on Unsplash) and
`planner-cover.jpg` for guides (Ionela Mat on Unsplash) – with an `images/credits.txt` in each zip. The preview
points the pages at them by full address, since a relative one would be looked for in the kit.

A course can also be downloaded as a folder for a site of several courses (the Docsify Open Courses Starter Kit or the
Docsify-This Courses Site template), laid out like the courses in them: links start with the folder's name, the sidebar
and navbar start with the course's name, and a README gives the card for the Courses page. It needs no kit files.

The generated pages follow each kit's layout: one page per week or module for courses, and for guides a cover
(`home.md`), a folder per section with a `README.md` overview, and a `_footer.md` copy in each section folder
(Docsify's footer plugin only looks in the current page's folder).

## Working with Paul

- Paul makes all commits and pushes. Suggest a commit message as one plain sentence, with no colon.
- Keep code readable for junior and intermediate developers: plain steps, clear names, brief comments.
- Use en dashes (–), never em dashes, in anything people read.
- Keep extra files in this folder, not in the Starter Kits.
