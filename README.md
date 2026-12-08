# Map & Task Guide Builder

Open `Phantas_Guide_Builder.html` in any browser -- it builds a complete
Cobotiq Phantas Map & Task Guide PDF, no install, no server. It pulls
Cover/Title Pages and QR/back pages from this repo, and builds the
Map & Task Guide content pages itself.

## Using it

1. Open `Phantas_Guide_Builder.html`.
2. **Connect Your Repository** -- paste this manifest URL and click Load Repository:
   ```
   https://raw.githubusercontent.com/Watkins32005/Map_Task_Guide_Builderv2/main/manifest.json
   ```
   (It's remembered in your browser after the first time.)
3. **Cover / Title Page** -- pick one, fill in Site Name, Site Address,
   Robot S/N, and upload the site photo.
4. **Map & Task Guide Pages** -- this layout is generic (one shared design
   for every machine type), so there's no style to pick. Choose the
   Machine Type from the dropdown (or type one in the override box if it
   isn't listed yet), confirm the Robot S/N, then add one entry per map
   with its Map Name, Task Name, Localization Point, a Point Photo, and
   a map image. For the map image you can either upload a Map Screenshot
   directly, or open "Or paste a GS Cloud report link" and paste in the
   report link copied from the eyeball icon under "Operating" in GS
   Cloud's Task Analysis tab -- the tool fetches that report image and
   automatically crops it down to just the map section. If you fill in
   the report link, it's used instead of the uploaded screenshot, and
   Map Name / Task Name are read straight off the report and filled in
   for you as soon as you paste the link (double-check them, since
   they're read from the image with OCR and can occasionally misread).
5. **QR / Back Pages** -- check whichever ones apply, reorder with the
   &uarr;/&darr; buttons.
6. Click **Generate PDF**.

## Managing this repository

This repo **is** the management interface. To add, replace, or remove a
cover or QR page:

1. Drop the new PDF into `title-pages/` or `qr-pages/`.
2. Add/edit/remove its entry in `manifest.json` -- `label` is what shows
   up in the tool, `url` is its raw GitHub URL (swap the filename for a
   new one, keep the `raw.githubusercontent.com/.../main/...` pattern).
3. Commit and push. The tool always reads the live repo, so there's
   nothing else to redeploy.

### What's in here now

**`title-pages/`**
- `v1_2_title.pdf` -- standard v1.2 Phantas title page
- `v1_3_title.pdf` -- standard v1.3 Phantas title page
- `equity_title.pdf` -- Equity Residential branded title page (uses a
  narrower name/address box in the manifest so the text doesn't run
  into the circular Equity badge)

**`qr-pages/`**
- `copilot_support.pdf` -- standard "Cobotiq Copilot Support" page (used
  by both v1.2 and v1.3 guides)
- `equity_support.pdf` -- Equity-specific "BradyPlus & Cobotiq Service
  Support" page

All five were extracted directly from the original Cobotiq template
PDFs, not placeholders.

**`machineTypes`** (in `manifest.json`, no files needed)
- A plain list of `{ "id": "...", "label": "..." }` entries that fill the
  Machine Type dropdown on the Map & Task Guide Pages step. `label` is
  what's shown in the dropdown and what's printed into the page header's
  "Robot Type" field. Add a new machine type by adding an entry here --
  no PDF, no code change. Anyone can also just type an unlisted machine
  type into the override box in the tool itself for a one-off guide,
  without touching this repo at all.

### Manifest format

```json
{
  "titlePages": [
    { "id": "...", "label": "...", "url": "https://raw.githubusercontent.com/.../file.pdf" }
  ],
  "qrPages": [
    { "id": "...", "label": "...", "url": "https://raw.githubusercontent.com/.../file.pdf" }
  ],
  "machineTypes": [
    { "id": "...", "label": "..." }
  ]
}
```

`titlePages` entries can optionally override where Site Name, Address,
and Photo land (in points, measured from the page's top-left, on a
standard 612&times;792 page) -- see the `equity` entry above for a real
example. Leave these out and the default layout (used by v1.2/v1.3) applies.

`machineTypes` entries are just `id`/`label` pairs -- no layout fields,
since the Robot Type text always lands in the same spot in the page
header.

## A couple of honest notes

- **Fonts:** new text you type in (site name, address, map/task/point
  names, robot S/N) renders in Outfit Bold/Regular -- a free Google Fonts
  lookalike for Cobotiq's licensed Neue Montreal brand font, embedded
  directly in this tool since the real Neue Montreal files aren't
  available to it -- at the exact position, size, and color of the
  placeholder it replaces. The original Cobotiq brand fonts are only
  used for the fixed design elements already baked into these PDFs.
- **Site Photo:** picking a file shows a thumbnail preview right under
  the upload field, so you can confirm it actually attached before
  clicking Generate PDF. If you generate without selecting one, the
  title page's photo box is left blank and the final status line says
  so.
- This repo must stay **public** for the tool to fetch from it with no
  login step. If these files need to be private, that needs a different
  setup (a small server-side proxy) -- ask if that becomes necessary.
- Nothing is sent to any server other than this repo's raw-content
  fetches -- the final PDF is assembled and downloaded locally in your
  browser tab.

## Troubleshooting

- **"Couldn't load that manifest"** -- open the manifest URL above in a
  browser tab by itself; it should show raw JSON text. If it shows a
  GitHub webpage instead, the URL isn't a raw link.
- **A specific title/QR page fails during Generate** -- same check,
  against that file's `url` in `manifest.json`.
- **New cover's text overlaps a logo/badge** -- add or adjust that
  entry's `nameBox`/`addressBox` in `manifest.json`; no code change
  needed.
