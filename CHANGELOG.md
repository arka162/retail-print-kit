# Changelog

## 0.4.2 (2026-12-08)

* `retail-print-kit/label-design`: four new label fields: Price 2 (`price2`) and Price 3 (`price3`), filled from an item's `price_2` and `price_3`, and their card prices, Credit price 2 (`creditPrice2`) and Credit price 3 (`creditPrice3`), from `surcharge_price_2` and `surcharge_price_3`. A store can keep a second price on its items, such as a regular price shown beside the price that rings at the register. A field is blank when the item has no such price or it is zero, so an element shown only `when` that field is set hides with it. The designer adds them as price elements.

## 0.4.1 (2026-12-03)

* `retail-print-kit/label-design`: the character limits a design copied from a built-in layout carries (`limits.itemName`, `limits.brand`) now cut only the elements that still print with the printer's own font. Once an element is changed to a designer font, size or width, its box decides how much of the description fits, so a smaller font shows more of it. `templateData` returns the full values and the renderer and encoder apply the limits per element; built-in layouts and untouched copies print the same bytes.
* Text cut at the box edge now ends on the last character that fits whole instead of a half-drawn letter, and centred or right-aligned text keeps its start.

## 0.4.0 (2026-10-23)

* `retail-print-kit/label-design`: a **Store spot** field (`{{spot}}`, from the item's `spot`) for the item's main spot in the store, such as `A05-B2-S3`. Empty when the item has none, so `when: 'spot'` hides it. Built-in layouts do not use it and print the same bytes.

## 0.3.1 (2026-10-17)

* `<rpk-label-designer>`: a clearer left bar. The search field keeps its full height and matches the other inputs, item fields and basic elements show icons, sections show their counts, the drag tip sits in its own box and layers show the element icon with an accent bar on the selected one. The left bar is a little wider so field names are not cut.

## 0.3.0 (2026-10-17)

* `retail-print-kit/label-design`: label designs in millimetres (design JSON version 1) with validation, one canvas renderer for screen and print, an EZPL/ZPL encoder (printer-font elements as native commands, designer fonts, QR codes and logos as graphics), printer offsets, eleven built-in shelf-label layouts and the fonts with their licences in `dist/label-fonts/`.
* `retail-print-kit/label-designer`: the `<rpk-label-designer>` Web Component (palette, drag and resize, guides, undo/redo, properties, logo upload, printer view, check against real items) and `<rpk-label-preview>`. Defined only in a browser; requiring it in Node does nothing.
* `typesVersions` so TypeScript projects using `moduleResolution: node` find the types of every subpath.
* Guide on the website: shelf labels from a label design.

## 0.2.3 (2026-10-05)

* Website with a landing page and ten task guides (receipts, Electron, cash drawer, Star TSP100, labels, templates, QR and barcodes, logos, discovery and status, migration from escpos / node-thermal-printer).
* The designer moved to `/designer/` on the site; `sitemap.xml`, `robots.txt`, `llms.txt` and `llms-full.txt` are published.
* README: guides and FAQ sections. Package description leads with the printer families.

## 0.2.2 (2026-10-05)

* A plain install is now 4 packages and under 2 MB with no native modules (was 34 packages and 30 MB).
* `@napi-rs/canvas` is an optional peer, as intended; it was being installed for everyone.
* QR codes are generated with the dependency-free `qrcode-generator`; text is encoded as UTF-8.

## 0.2.1 (2026-10-03)

* The repository and the designer address were renamed to `retail-print-kit`; all links follow.

## 0.2.0 (2026-10-03)

* Images and logos: `loadImage` with optional Floyd-Steinberg dithering, `ditherRgba`, `serializeBitmap`, a template `image` block, logo upload in the designer.
* `discoverNetworkPrinters` finds raw-printing hosts on the local networks and can identify each.
* CLI: `verify`, `verify-label`, `discover`, `image`. A hardware checklist documents what to confirm on real units.

## 0.1.0 (2026-10-03)

First release.

* ESC/POS, Star Line Mode and Star raster encoders with printer profiles.
* Network, USB and serial transports; printer status and `identify`.
* Receipt templates, HTML and PNG previews.
* Label printing in ZPL, TSPL and EZPL with an SVG preview and label templates.
* Browser bundle and the template designer.
* CLI: `test`, `drawer`, `status`, `identify`, `preview`, `print`, `profiles`, `list`.
