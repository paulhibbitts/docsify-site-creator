# Docsify Site Creator

A single web page (`index.html`) that asks a few questions, previews the result as a live Docsify site and downloads
a course or guide as a zip – for Docsify-This, or as a complete Docsify Starter Kit. Everything runs in the browser:
there's no web server code, and nothing is uploaded.

- **Courses** use the [Docsify Open Course Starter Kit](https://github.com/hibbitts-design/docsify-open-course-starter-kit),
  read from its latest release on jsDelivr.
- **Guides** use the [Docsify Open Publishing Starter Kit](https://github.com/hibbitts-design/docsify-open-publishing-starter-kit),
  read from its latest release on jsDelivr.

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
`index.html` too – otherwise Site Creator carries on without an error, but courses or guides lose the change.

| In the kit | Course kit | Publishing kit | What Site Creator does with it |
|---|---|---|---|
| Site name line in `docs/index.html` | `name: 'Docsify Open Course Starter Kit',` | `name: 'Open Education Essentials',` | Puts the course or guide name there |
| `var footer = false;` in `docs/index.html` | ✓ | ✓ | Switches it to `true` when there's a license |
| `docsify@5/dist/docsify.min.js` script tag | ✓ | ✓ | The preview adds its settings just before it |
| `assets/css/custom.css` link | ✓ | ✓ | Colours and custom CSS go into that file; the preview adds them right after the link |
| `assets/favicon/favicon.png` link | ✓ | ✓ | A favicon chosen in More options replaces that file (the preview swaps the link) |
| Keep My Place script line and its `<!-- Keep My Place Plugin … -->` comment | ✓ (commented out from v2.3.4) | ✓ | Guides: both taken out when the Continue reading link is switched off. Courses: always off, the line left commented out so it's easy to turn on (an earlier kit's active line is commented out) |
| `var gitLinkRepoURL = '';` in `docs/index.html` (the Edit this Page link, GitHub or Codeberg from kit v2.3.x with the Codeberg fix) | ✓ | ✓ | For guides, filled in with the repository's address when the Edit this Page link is on and an address is entered (courses don't have the option; their README says where to add it) |
| `var standalone = false;` in `docs/index.html` | ✓ | ✓ | Switched to `true` in the preview's Embedded view (as `?embedded=true` does on a real site) |
| `announcement-card` rules in `assets/css/docsify-v5-core.css` (the course home's This Week box: `###` labels bold at text size) | ✓ | – | Course homes use `class="announcement announcement-card"`; with a kit release that lacks the rules, the box simply keeps the classic announcement look |
| `guide-cover-portrait` rules in `assets/css/docsify-v5-core.css` (a portrait cover shown whole) | – | ✓ | A guide's own cover photo that's portrait gets `class="guide-cover guide-cover-portrait"` in `home.md`; without the rules, the cover is simply cropped like a landscape one |
| About 40 files of the kit's own, once its sample pages and images are left out | ✓ (40) | ✓ (35) | Counted in `publishSteps` to tell when a download goes over GitHub's 100-files-per-upload limit; then the steps upload the `images` folder on its own |

The kits' sample images (outside `assets/`) are all left out of the zips, and so are their README screenshots (the
`screenshots/` folder, and any `screenshot…` file at the top; the kit's README in the zip shows its screenshots
from the kit's own copies on jsDelivr, for the same kit version). Instead, the images are drawn in the
browser in the site's colour: a guide's cover (`images/cover.jpg`), each course week's banner (`images/module-01.jpg`
and so on) and the Course Welcome page's banner (`images/course-welcome.jpg`). The preview shows them as data:
addresses and the zip saves them as files, so there are no photo files or credits in this folder.

The generated pages follow each kit's layout: one page per week or module for courses, and for guides a cover
(`home.md`), a folder per section with a `README.md` overview, and a `_footer.md` copy in each section folder
(Docsify's footer plugin only looks in the current page's folder).

Week topics (courses, optional, one a line; `readTopics()` also takes a leading number, as in "3. Review"):

- A week's page is headed by just its topic, as in the Open Course Starter Kit; without one, "Week 1 (Jan 4 – 10)".
- The sidebar keeps "Week 1 (Jan 4 – 10)" with no topic, as topics are often long for the narrow sidebar.
- The home page's This Week box and "Looking Ahead" use the full name, "Week 1: Introduction (Jan 4 – 10)".
- The schedule's columns are Week | Topic | Dates | Due, in that order: the kits give the column after a link-only
  cell at least 14em, which suits Topic, while Dates takes only the room it needs. Only "Week 1" is the link, as
  the kits keep table links on one line.

The site setup link (at the end of the download card) lists only the answers that differ from the page's own,
as readable parameters after a # (never sent to the web server, so they stay private), and leaves out the favicon
(too long) and the repo address (the sharer's own repo).
`loadAnswers()` reads the page's own answers before anything is filled in, so it has to run before the saved or
linked answers are applied.

Kit releases reach Site Creator through jsDelivr, which can take a few hours to notice a new tag. Until then the
preview and downloads keep using the previous release – that's expected, not a bug.

The preview card (courses, More options) writes the kit's own Embedly line into `home.md`. On a real site Embedly
finds the card by itself, but not in the preview's `blob:` page, so the preview asks Embedly to draw each card
after every page, light or dark to match the preview's switch. The kits (from v2.2.1, Open Courses v1.1.1) set the
card's theme from their own `isDarkMode()`.

## Working with Paul

- Paul makes all commits, pushes and deploys. Never open pull requests. Suggest a commit message as one plain
  sentence, with no colon.
- Keep code readable for junior and intermediate developers: plain steps, clear names, brief comments
  – plain if/else steps, no `??`, arrow functions or template literals.
- `assets/shared.css` (also used on hibbittsdesign.org) and `assets/tools.css` (the five Docsify and Grav Site Tools
  pages) are copies kept the same by hand: after changing one, copy it to the other repos. A page's own styles stay
  in its `<style>` block.
- Use en dashes (–), never em dashes, in anything people read. Say "web server", never a bare "server".
- Word things positively: say what people get, not what they're spared ("ready to publish for free", not "no web
  server needed").
- A new form field must save work that's tedious or easy to get wrong in Markdown – changes across many files, or
  tricky syntax (like the Embedly line). Something typed once on one page (an instructor's name, office hours) stays
  out, so the form stays short. Optional extras go in More options.
- "Use the example" links fill a field from its placeholder, and only show while the field is empty.
- Site Creator belongs to the Docsify and Grav Site Tools family (https://tools.hibbittsdesign.org/), with the
  converters and the Bridge: the same family bar at the top of the header, type and card styles. Docsify things are
  green, Grav things purple, the Bridge blue. Many people arrive from docsify-this.net, so unlike the other tools it
  also looks like Docsify-This's sibling: the Docsify logo, "Docsify" and the version in Docsify-This's green
  (#16a34a), its soft background, the device's own font (system-ui, where the other tools use Public Sans), panels
  with 16px corners and a soft shadow, and a Download button in its style (#15803d, for contrast).
- List Docsify before Grav, and free projects before Grav Premium Helios.
- Keep extra files in this folder, not in the Starter Kits.
