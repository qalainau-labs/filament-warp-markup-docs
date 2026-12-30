# Changelog

All notable changes to `qalainau/filament-warp-markup` are documented here.

## [1.14.4] - 2026-12-30

### Fixed

- When a new PDF revision was added before anyone had opened the one before it, nothing was brought over: redactions, areas and open findings were missing on the new revision. They are now brought over from the last revision that was opened, following the choice made for each revision in between. A revision that was already opened before this update is not changed: if you added revisions this way, compare the current one with the earlier one and add what is missing.

## [1.14.3] - 2026-12-29

Run `php artisan filament:assets` after this update.

### Fixed

- Recording a checklist result no longer overwrites a colleague's note, and the other way round. If somebody else changed the same field first, you are told, and the note you typed stays in the box.
- **Undo** and **Redo** on a drawing no longer put a shape back over a colleague's change. Their change stays, with a message, and your other shapes are still undone.
- Deleting a shape, or undoing one you just drew, no longer removes it when a colleague changed it in the meantime. The shape stays with their change, with a message.
- A shape you moved while the change before it was being saved could overwrite a colleague's change to that shape. You now see theirs, with a message.
- Saving marks on a photo no longer removes marks a colleague added after you opened it. Theirs are shown with yours, and saving again keeps both.
- On a page with a black box (`redact`), no shape could be selected, moved or deleted, not even after reloading. The black box and the other shapes can now be selected again.
- Black boxes (`redact`) are now also drawn on the pictures of the drawing next to each finding on the shared page.
- Black boxes are now also drawn on the picture of the title block that is sent when AI reads the sheet name.
- A black box can no longer be made into a finding. One that already is a finding now stays on the drawing, in exports and in reports when the finding is deleted or not visible to the user.
- Black boxes now move to a new revision with the default choice too, which is now called **Findings that are not fixed yet, and black boxes**. They stay behind only with **Nothing (start clean)**. Check drawings with black boxes that got a new revision earlier.
- Pressing **Start** twice no longer creates two checklists.
- Messages are no longer hidden behind the side panel on phones.
- Messages are no longer hidden behind the photo editor.

## [1.14.2] - 2026-12-28

### Fixed

- On a storage disk with `'throw' => false` (Laravel's default), a signature or a comment photo that could not be saved was still recorded, so it appeared as saved with no image. It now ends in an error and nothing is recorded.

## [1.14.1] - 2026-12-27

Run `php artisan filament:assets` after this update.

### Fixed

- Text written and photos attached while a comment was being sent were removed when the answer arrived, also on another finding opened in the meantime. They now stay for the next comment.
- On the shared page, text typed and photos chosen while a comment was being sent were lost when the page reloaded. The page now takes no input until the answer is there.

## [1.14.0] - 2026-12-26

Run `php artisan filament:assets` after this update.

### Security

- A signed-in user could get the address of another file on the same storage disk through a markup field with `imageFrom()`. On a form with a record, the field now draws only on the photo the record has, or a photo directly in the upload field's own `directory()` that has a generated name. If the upload field has `preventFilePathTampering()`, that field alone decides, also for photos in its folder. On a form without a record, it follows the upload field: add `preventFilePathTampering()` to that `FileUpload` to refuse other paths there as well.
- Text that starts with a full-width `＝`, `＋`, `－` or `＠`, or with one of these signs after spaces, is now also written as text in the CSV exports of findings and quantities, so a spreadsheet does not run it as a formula.
- Photos sent with a comment, also from a shared link, can no longer be SVG files.
- Cloud shapes and dashed frames far larger than the page no longer slow down the drawing or its export.
- On a form with a record, a markup field with `imageFrom()` draws on a photo in a row of a repeater or builder only when it lies directly in the upload field's `directory()` and has a generated name, or when your app allows it.
- The pin list window reads what it kept in the browser only in its own format.
- The **Edit** window of a finding no longer sends the stored form of encrypted attributes to the browser.

### Changed

- An **Edit pin list** window, or an **Edit** window of a finding, that was open during the update does not save. It says so and keeps the input; close the window and open it again.
- **If rows of a repeater or builder hold photos from another folder, or with names of your own, `imageFrom()` no longer draws on them until you allow them** with `allowImagePathsUsing()`. The marks are kept. The README shows an example in “Drawing on a photo of the same form”.
- If your own code gives the rows of a repeater or builder keys of its own, use letters, digits, spaces, `-`, `_` and `/` in them. With other keys, saving stops with a validation message; nothing is lost. Keys that Filament makes are not affected.

### Added

- `allowImagePathsUsing(fn (string $path, ?Model $record): bool => …)` on `MarkupField` accepts a photo of `imageFrom()` that your own code put there.

## [1.13.0] - 2026-12-25

Run `php artisan filament:assets` after this update.

### Changed

- Saving **Edit** on a finding or a drawing writes only the fields you changed, and **Edit pin list** writes only the rows you added, changed or removed, so a row a colleague added stays. Before, every field was written back, which undid what a colleague had changed after you opened the window. If you both changed the same field, nothing is saved, a message names the field and your input stays in the window; close it and open it again.
- A shape saved from a tab that was behind keeps what you did not change: recoloring a shape no longer moves it back after a colleague moved it. If you both changed the same thing about one shape (both moved it), yours is not saved, the page shows theirs and says so. Before, the later save won. The earlier states are kept in your app’s cache for 7 days; if the cache was cleared, the later save wins as before.
- Renaming a page or setting its scale writes only what you changed, so renaming from an old tab no longer removes the scale a colleague set. If you both changed the same one, nothing is saved and a message says so. If your own JavaScript calls `warpMarkupUpdateSheet` without the new fifth argument, a call that changes the name with a `null` scale now keeps the scale; call it with the current name to remove the scale.

### Fixed

- `warp-markup:digest` no longer stops at the first person whose notification cannot be sent. The others still get theirs, and the error is reported to your error log.

## [1.12.4] - 2026-12-21

### Fixed

- Moving or resizing a mark no longer stops the drawing with “"undefined" is not valid JSON” when someone else deleted that mark while you were dragging it. The other marks you were moving keep their new place, and the deleted mark does not come back.
- PDF drawings open again in browsers that do not have the newest JavaScript features yet (for example Firefox 136 or an older Safari). The drawing stayed blank and the console showed an error from `getOptionalContentConfig`. The bundled pdf.js is now the build for older browsers.

## [1.12.3] - 2026-12-13

### Fixed

- In the markups list (`markupList()`), each row's checkbox now sits inside the row, on the same line as the markup's name, and the whole row is highlighted when it is selected. The “Delete N selected” button only appears once you select a markup, instead of showing “Delete 0 selected” that could not be pressed.

## [1.12.2] - 2026-12-13

### Fixed

- `php artisan migrate` no longer stops with “no such table: warp_markup_shapes” when one of your own data migrations deletes a model that uses `HasMarkup`. The Warp Markup tables are created after your app's migrations, so while they don't exist yet there are no shapes or history rows to remove, and deleting skips them. Outside migrations nothing changes.
- PHP 8.5: the drawing's list of marks and the inspection export no longer raise the deprecation “Using null as an array offset” for a mark without an author or a check item without a result.

## [1.12.1] - 2026-12-11

### Fixed

- In the summary, switching between one drawing and all drawings no longer pushes the names of rows without a color (assignees, areas, categories) a line lower than their numbers. An invisible color dot came back on those rows after the switch.

## [1.12.0] - 2026-12-07

### Added

- Added `pdf()` support on `MarkupField` and `MarkupEntry` with page switching and per-page shapes. The field opens on the lowest page that has a mark.
- `php artisan warp:doctor --database=<connection>` checks the migrations and the rows without a tenant on that database connection instead of the default one, for apps that keep the Warp tables on another connection.

### Fixed

- A Markup field or entry in a panel that does not load the Markup stylesheet no longer grows taller without end (the drawing layers stayed in the page flow and pushed the field taller on every resize).
- German, French, Spanish, Italian and Brazilian Portuguese: messages with a number no longer read wrongly when the number is 1 (for example “1 Personen” instead of one person). The number now comes after the word, as in “Personen: 1”.
- `php artisan warp:doctor` no longer repeats a table's "rows without a tenant" line once for every database on the same MySQL or PostgreSQL server that has a table with the same name (Laravel 12 and later). It now counts only the database the app uses, so the numbers are right too.

## [1.11.0] - 2026-12-05

### Added

- Opt-in `snapToDrawing()` snaps drawing and measurement tools to vector PDF ends, corners, midpoints and crossings, with a magnet toggle and Alt override.
- Opt-in `importPdfAnnotations()` imports existing PDF markups as editable shapes; requires `php artisan migrate`.
- Opt-in `pdfAnnotations()` exports editable PDF comments with appearances, preserving the existing flattened export and redaction protection.
- Opt-in `redact` tool blacks out rectangles and exports affected PDF pages as pictures in a new document, removing their underlying text and original document metadata and forms.
- Opt-in `markupList()` lists non-finding markups across revision pages, with filters, sorting, navigation, bulk deletion and CSV export.
- Opt-in `angle` tool: measure an angle with three clicks, with no page scale required.
- Opt-in `measure(perimeter: true)` adds area and zone perimeters to labels, quantities and CSV exports.
- Grouped writes expose a hidden `warp_change` Laravel Context with a source and shared operation UUID for other audit packages (owen-it, spatie), without adding a dependency or changing default output.
- `php artisan warp:doctor` checks the installed Warp plugins in one go without changing anything: versions, the Filament and Livewire minimums, assets that were not published with `php artisan filament:assets`, migrations that have not run, saved rows without a tenant, and the queue. `php artisan about` shows a short "Warp" section. With several Warp plugins installed there is still one command and one section.
- Smooth scrolling stops when the device asks for reduced motion, and focus rings and selected states stay visible with Windows high contrast (forced colors) and the increase contrast setting: they are drawn with lines instead of colors and shadows only. Nothing changes for other users.

## [1.10.0] - 2026-12-03

### Added

- When Warp Audit is installed, saving shapes is recorded as one named operation (`warp-markup.save`) instead of many separate changes.

## [1.9.0] - 2026-12-01

### Added

- CSP nonce support: when the app gives responses a nonce with `Vite::useCspNonce()` (a Content Security Policy without `'unsafe-inline'`), the plugin adds it to the small inline script it adds to panel pages and the share-link and report pages' scripts; the report page's print button uses `addEventListener` instead of an inline `onclick`. Without a nonce everything works as before.

## [1.8.9] - 2026-12-01

### Fixed

- **Share links returned a server error when findings belong to a Warp SaaS tenant.** The public share page (`warp-markup/share/{token}`) and its comment form read the findings outside any Filament panel, so a finding model using Warp SaaS's `BelongsToTenant` threw `TenantNotSet`. When Warp SaaS is installed, the page now reads and saves inside the tenant the link was created in (`WarpSaas::actingAs()`), and leaves the tenant unset again afterwards. Links without a tenant and apps without Warp SaaS work as before. The printable report link was not affected.

## [1.8.8] - 2026-11-30

### Fixed

- **White text on the main buttons was hard to read with a light panel colour.** "Copy" (share link), "Open it" (newer revision), "Open the printable report" and "Change these N findings" had a `primary-600` background (`primary-500` on hover), 2.9:1 or less against the white text with Amber, Yellow, Lime or Green. The background is now `primary-700` (`primary-800` on hover), at least 4.5:1; in dark mode it is `primary-400` with dark text.

## [1.8.7] - 2026-11-30

### Fixed

- With Filament 5.12.1, when someone else deleted a finding, a drawing or a page while you had its window open (edit, delete, new revision, new finding, change or share the chosen findings), pressing the button closed the window without telling you anything. It now says "This item no longer exists. Someone else may have deleted it." again, closes the window and reloads the drawing.
- With Filament 5.12.1, when the workspace sits on a resource page whose model is the finding model and the resource has create or edit pages, adding or editing a finding did nothing (Filament gave the action the page's URL and no longer opens a window for it). These windows always open now.

## [1.8.6] - 2026-11-28

### Fixed

- **Text is easier to read when the panel color is a light one (Amber, Yellow, Lime, Green…)**: links, pressed buttons and segments, the chosen tool's name and the “Placing: …” label of an inspection used the panel's primary-600, which reads at only 2.5–3.2:1 with those colors. Links now use primary-700 and text on the light primary background of a pressed control uses primary-800, so every Filament color reads at 4.5:1 or more. Dark mode, icons, outlines and the pressed background are unchanged.

## [1.8.5] - 2026-11-28

### Fixed

- **Changing a finding's status on a busy server could stop without telling you anything**: when Livewire ended the call without its answer, the finding kept showing its old status with no message, although the server had changed it. A yellow message now says the change could not be confirmed, and the finding is reloaded so it shows the status that was saved. The same happens for renaming a page or setting its scale, revoking a share, starting, recording, completing or deleting an inspection, and deleting a sign-off. Saving a tool preset, a comment, a sign-off or a photo drawing with no answer no longer says it failed (it may have been saved, and trying again made a copy): it shows the same message and reloads. Nothing is sent twice.

## [1.8.4] - 2026-11-28

### Fixed

- **Opening a finding right after “Back to the list” could stop the workspace with “Cannot read properties of undefined (reading 'gone')”**: when the server's answer to a call from the drawing page did not come back (Livewire dropped or cancelled it, which happens under load), the page read a reply that was not there. Every call now goes through one place: a read with no answer is asked once more, and if there is still no answer the page stays as it was (the finding panel goes back to the list instead of staying empty). A save, comment or status change with no answer is not sent twice.

## [1.8.3] - 2026-11-27

### Fixed

- **Saving a window for a finding or drawing someone else had just deleted did nothing**: with the edit or delete window of a finding, or “Rename this drawing”, “Delete this drawing”, “Upload a new revision” or “Remove the latest revision” open, if another person deleted that finding or drawing (or it moved to another team), pressing the button left the window open and nothing happened. The window now closes with “This item no longer exists. Someone else may have deleted it.”, and the drawing is reloaded.
- **Pressing “Create” in the new finding window after the drawing or revision was deleted, or “Create link” after every chosen finding was deleted, kept the window open**: each press showed “This page no longer exists.” or “Choose at least one finding to share.” again. The window now closes with “This item no longer exists. Someone else may have deleted it.”, and the drawing or list is reloaded. A link for everything assigned to one person is still made.
- **“Change findings” said “0 findings changed” when every chosen finding had been deleted meanwhile**: it now says “This item no longer exists. Someone else may have deleted it.”, like the other windows. If only some were deleted, the rest are still changed.

## [1.8.2] - 2026-11-27

### Fixed

- In the sign-off dialog, a signature drawn right after the dialog opened could be lost on a slow connection, and sending then asked for a signature. The signature pad is now ready as soon as the dialog opens, without waiting for the list of earlier sign-offs.

## [1.8.1] - 2026-11-26

### Fixed

- **On a resource page (the “Drawings of one record” setup), uploading a drawing failed with a server error** in apps that use `Model::preventAccessingMissingAttributes()` (or `Model::shouldBeStrict()`): “Upload a drawing”, “Upload a new revision” and “Upload a drawing set” read a `file` attribute from the page's record. The drawing actions no longer use the page's record.
- **On a resource page, deleting a finding that was already gone could delete the page's record.** When the finding of the Delete button no longer existed (another person had deleted it, or the key belonged to another record), the delete fell back to the record of the page — for example the project — and deleted it if the user was allowed to. Editing such a finding could likewise change the page's record. Edit and delete now only act on a finding that this page can open, and do nothing otherwise.
- On a resource page, deleting a finding took you to the list of the resource. You now stay on the drawing.
- **Large DXF drawings could stop PHP with an out-of-memory error** (with `dxf()`, since 1.7.0). Reading a DXF of 100,000 lines needed about 560 MB, and even refusing a file over the 200,000-entity limit needed about 380 MB, so with PHP's default `memory_limit` of 128 MB the upload failed with a server error instead of a message. The reader now goes through the file without keeping every line: about 100 MB for 100,000 lines, and a file over the limit is refused almost at once. Drawings come out exactly as before.

## [1.8.0] - 2026-11-25

### Removed

- `AnthropicAssistant` and the automatic `services.anthropic.key` path. Bind an AI gateway to `warp.ai`, or pass your own `MarkupAssistant`.

### Changed

- `assistant()` uses the app's AI gateway and hides the AI controls when no gateway is bound.

### Added

- `GatewayAssistant` for photo suggestions and title block reading, with strict response schemas and safe gateway error messages.
- `aiFeature()` to name the gateway's usage meter.
- Availability checks: a gateway's `unavailable()` sentence disables both AI buttons and appears beside them and in their titles.
- Real-model evaluation cases for both AI features.

## [1.7.1] - 2026-11-25

### Fixed

- **With `toolPresets()`, the Presets button covered the right end of the bar above the drawing.** On a phone, the delete button of a selected markup sat under it and could not be tapped, and the presets menu opened off the left edge of the screen; on wide screens it hid the end of the common issue menu. The Presets button now sits in the bottom left corner of the drawing, and its menu opens upwards. Long entries in the menu (French “Enregistrer les réglages actuels comme préréglage”) wrap instead of making the menu scroll sideways.
- **The common issue menu reached past the bar above the drawing** in languages with long issue names (German, French, Spanish, Italian, Brazilian Portuguese), hiding its arrow. On wide screens it now shrinks to the width of the bar.
- The browser console could show `Cannot read properties of undefined (reading 'gone')` when loading the checklists of a drawing got no answer (for example when the request was cancelled). Nothing else changed on the screen.
- **The hint of the chosen tool covered the zoom buttons.** It was squeezed to half the width of the drawing, so it grew tall and reached the zoom buttons in the bottom right corner (in every language). It now sits above them and is as wide as its text needs.
- **The name of the Finding tool was cut off** in languages with a long name for it (Italian “Segnalazione”, Brazilian Portuguese “Apontamento”): on wide screens the tool now takes the width of both tool columns, so the whole name shows.

### Changed

- French: the revision menu says “Indice B” instead of the abbreviation “Ind. B”.
- Spanish: the pin of a finding is called “marcador” everywhere (some help texts said “chincheta”).
- **PDF drawings appear sooner.** When the first drawing of the page is a PDF, the workspace now starts downloading pdf.js and its worker together with the page, instead of one after the other once the workspace script has loaded. On a connection with 250 ms round trips, the first PDF page was drawn after 2.9 s and now after 2.2 s. Pages that open on an image drawing load nothing extra.

## [1.7.0] - 2026-11-23

### Added

- **Mark selected PDF text.** Three new tools, `text_highlight`, `strikeout` and `underline`, work like selecting text in a document: drag from one word to another on a PDF page and the words in between get a highlight, a line through them or a line under them. The selected words are saved with the mark. They work on PDF pages that have text (not on images or scanned PDFs). Add them with `tools([...])`; they are not in the default tool list.
- **Callouts.** The `callout` tool draws a leader line from a point on the drawing to a box with text, like the callouts of CAD and PDF markup programs. Add it with `tools([...])`; it is not in the default tool list.
- **Tool presets** with `toolPresets()`. People save the current tool with its color, line width, fill and text size (and the chosen stamp or pin symbol) under a name, and pick it again with one click from the **Presets** menu. You can also give everyone fixed presets: `toolPresets([['label' => 'Red cloud', 'tool' => 'cloud', 'style' => ['color' => '#dc2626', 'width' => 3]]])`. Personal presets are stored per person and per tenant in the new table `warp_markup_tool_presets` — run `php artisan migrate`. Until you do, only your fixed presets are shown.
- **@mentions in comments** with `mentions(fn (string $search, Model $finding) => ...)`. Typing `@` in a comment suggests people; the mentioned people get a database notification and the `FindingMentioned` event is fired. People who cannot open the tenant, or whose policy does not allow viewing the finding, are never suggested or notified, and every mention is checked again on the server when the comment is saved. Mentions are saved as `@[Name](key)`, the same format as Warp Input's `MentionTextarea`, so `MentionEntry` and `Mentions::toPlainText()` read them — Warp Input is not required.

- **DXF and DWG drawings.** `dxf()` accepts ASCII DXF uploads and converts them to PDF revisions (lines, circles, arcs, polylines, text, blocks, dimensions, with CAD layer visibility). `dwgConverter([...])` converts DWG through a converter you install on the server (LibreDWG `dwg2dxf` or ODA File Converter); no converter is bundled. The default upload field still accepts only PDF and images.

### Fixed

- Uploading a new revision for a drawing that cannot be opened (for example a drawing ID of another tenant sent from the browser) was refused, but the uploaded file stayed on the disk. It is now deleted.

### Changed

- New table `warp_markup_tool_presets` (migration `add_warp_markup_tool_presets_table`). Nothing else in the database changes, and nothing changes in your app until you use the new options.

## [1.6.1] - 2026-11-20

### Fixed

- **Console error `warpMarkup is not defined`**: on pages where Livewire re-renders a Markup drawing page inside another Alpine component, the browser console could show `warpMarkup is not defined` before the component's script had arrived. Empty components are now registered up front, and the real ones replace them as soon as they load. No visible change.

## [1.6.0] - 2026-11-19

### Added

- `MarkupImage` draws each letter with the first font that has it: the main font, then the bundled font, then fallback fonts. Without any setting it finds CJK fonts installed on the server (for example Noto Sans CJK from `apt install fonts-noto-cjk`, the same package the server PDFs of the findings report use), so Japanese, Chinese and Korean notes, text and stamps are drawn — also mixed in one note. Set the fallback fonts yourself with `MarkupImage::fallbackFonts([...])` or the `fallbackFonts` option (`[]` for none).

### Fixed

- `MarkupImage` drew Japanese, Chinese and Korean letters as boxes without saying anything. A letter that no font has, a font PHP's GD cannot read (such as Hiragino Sans on macOS) and a variable font (drawn Thin) now each write a warning to the Laravel log that says how to fix it.
- README: `.ttc` font collections can be used (their first font); the markups in the marked-up PDF are a picture over each page, so their text cannot be searched.

## [1.5.0] - 2026-11-15

### Added

- A page made from `MarkupPage` can be made view only per role by overriding `canWrite()`: every way to draw, edit findings, comment, sign off or manage drawings is hidden and refused, combined with `canEdit()` and the other rules with "and". See "Restricting pages per role" in the README.

## [1.4.0] - 2026-11-13

### Added

- `MarkupField::imageFrom('photos')`: draw on the first image of a `FileUpload` in the same form — also on a photo that was just uploaded and is not saved yet. While there is no photo, the field says *Add a photo first. Then you can draw on it here.* instead of showing an error.
- `MarkupField::embed()`: the field's HTML for a screen that is not a Livewire form. Warp Offline uses it to show the field in its offline form, so arrows and pins can be drawn on a photo without a signal.
- `MarkupImage`: draws what was drawn with `MarkupField` into the photo on the server (PHP's GD), for prints, emails and thumbnails. `MarkupImage::render($photo, $shapes)` returns the picture (JPEG, PNG or WebP), `dataUri()` a `data:image/...` URI for Warp Print's `Field::image()` or an email, and `fromDisk()` reads the photo from a disk. Options: `maxWidth` (make a large photo smaller first; the marks stay on the same spot), `notes` (list the pin notes under the picture), `font`, `format`, `quality` and `maxPixels`. Phone photos are turned by their EXIF orientation first, as the browser shows them. GD is suggested, not required. A Latin font (Liberation Sans Bold, SIL Open Font License 1.1) is bundled for the text.

### Fixed

- `MarkupField`: the pin tool of the field was named "Finding — click where the problem is", the name of the drawing workspace's tool. A form field has no findings, so it is now "Pin — click the image to add a numbered note" (new translation key `field.pin_tool`, in all 10 languages).

## [1.3.2] - 2026-11-12

### Changed

- Now requires Filament 5.8.3 or later (was 5.0). Older 5.x versions have known security advisories (Composer 2.9 and later refuses to install them), and the plugin cannot be tested on them. The tests now also run on the lowest supported versions before each release.

## [1.3.1] - 2026-11-10

### Security

- `MarkupField` / `MarkupEntry`: image stamps are dropped from the field's shapes when saving and showing, so a record can no longer make people who open it load an image from an outside URL. The field has no image stamp tool, so nothing drawn with it is lost.

## [1.3.0] - 2026-11-10

### Fixed

- Summary: the weekly chart had "up to 7" between the first and the last date. The largest week and 0 are now a scale
  on the left, on a dotted top line and the bottom line. The translation key `summary.max` is gone.
- Summary: the lines are named for what they count ("Not yet resolved at week end", "Found that week", "Resolved that
  week") instead of "Open", which is also a status, and the new findings are a blue dashed line instead of red next to
  the orange one.
- On a phone (40rem wide or less) the workspace without `height()` is at least 85% of the screen high, so the drawing
  keeps about 430px under the wrapped top bar instead of about 200px. The bar of a drawing tool or a selected markup is
  one row at the top of the drawing that scrolls sideways, instead of wrapping over the whole drawing. This row and the
  tool row show a shadow at the end where more is hidden. The page menu uses a row of its own, so the page name is not
  cut.
- Summary: the assignee names are plain text instead of orange links. Each row has "Show in list" (also Unassigned),
  and a person has "Make a link to their findings…" (it opens the window that makes the link) with a link icon instead of "Portal" with a share icon. The
  Unassigned row says "No one to send a link to". On a phone the buttons are on a row under the numbers, so the table is
  not cut on the right, and the close button stays next to the title.
- Summary: the dates of the weekly chart are written the way the language does ("Nov 9, 2026", "2026年11月9日",
  "9. Nov 2026") instead of "11/9/2026".
- On a phone, every tool has a short name under its icon (tooltips do not show on touch screens), and Compare, Export
  and Drawings in the top bar show their names. Text hidden on a phone stays the name of its button for screen readers.
  New translation keys: `tools.short.*`, `summary.show`, `share.no_portal`.
- Japanese: a revision is "B 版" instead of "第 B 版", and the chart is "直近 12 週".
- Summary: the cards say which statuses they count ("Open + In progress", "Fixed + Verified"), the number columns of
  the tables line up, the title and the close button stay at the top while the window scrolls, and the legend sample of
  "Found that week" is dashed like its line.
- Tools: two columns, left to right and top to bottom, with Undo and Redo side by side in the last row, and a little
  shorter buttons. The tools used to fill as many columns as the height allowed, so they moved between columns with
  the screen height and the language, and Redo stood alone at the top of a third column. The column scrolls when it
  does not fit. The shadow at the end of the phone tool row is lighter.
- Findings panel: the filters and the list scroll as one, so the first findings show right under the filters, and
  "Add a finding" stays at the bottom instead of being cut in half. The note about findings on other revisions is under
  the list, two lines until you click it.
- Without `height()`, the workspace on a wide screen is at least 640px high instead of 480px (it still fills the screen
  below it when there is more room), so the findings panel shows findings under the filters.
- The page menu is up to 20rem wide instead of 14rem, so "1 / 2 · A-101 · 1F floor plan" is not cut on a wide screen.

### Added

- Findings: above the list, the number of findings of this drawing that are only on another revision ("Not in this
  list: 2 findings that are only on Rev. A …"), and a tooltip on the tab ("Findings pinned on this revision of the
  drawing"). This explains why a list of all findings of a record shows more than the tab: a new revision usually
  takes over only the open findings. `warpMarkupFindings()` also returns `elsewhere` (`count`, `revisions`), from the
  new `Markup::findingsOnOtherRevisions()`. New translation keys `findings.count_help` and `findings.other_revisions`.

## [1.2.1] - 2026-11-07

### Changed

- README "Drawings of one record": `for()` alone keeps projects apart — a finding of another project is gone on the
  page, also through `?finding=` or a direct call — so the example no longer adds a condition to `findings()`, and the
  section explains what that condition is for (hiding findings within the project). It also shows how to register the
  page and link to it from the resource's table and edit page.
- README "Testing": a new part "Testing drawings of one record, locks and permissions" (a resource page tested with its
  record, drawings made with `'owner' => $project`, `statusLock` and `canDelete`, `assertActionHidden()` for Delete),
  `warpMarkupDrawings()` in the list of Livewire methods, and every key `warpMarkupFinding()` returns (`canEdit`,
  `canDelete`, `canComment`, `statusLock` and the rest).
- Laravel Boost guidelines and skill: the same points (`for()` needs no `findings()` condition; `statusLock`,
  `canDelete` and `warpMarkupDrawings()` in tests).

## [1.2.0] - 2026-11-06

### Added

- A JavaScript API for browser tests (Playwright and others) on the workspace and the form field:
  `pointOnDrawing({ x, y, relative })` (where a point of the page is on the screen), `pinsOnScreen()` (the pins with
  their finding, title, status and the point to click) and `whenIdle()` (waits until loading and saving have
  finished). See [Browser tests (JavaScript)](README.md#browser-tests-javascript).

## [1.1.1] - 2026-11-06

### Changed

- README: a new section "Testing" lists every Filament action of the workspace (`warpMarkupCreateFinding`,
  `warpMarkupEditFinding`, `warpMarkupDeleteFinding`, `warpMarkupBulkEditFindings`, `warpMarkupShareFindings`,
  `warpMarkupCreateDrawing`, `warpMarkupEditDrawing`, `warpMarkupDeleteDrawing`, `warpMarkupCreateRevision`,
  `warpMarkupDeleteRevision`, `warpMarkupUploadDrawings`, `warpMarkupPinTypes`) with what it does, its arguments and
  its form fields, a full Pest example with `callAction()` / `mountAction()`, and the Livewire methods behind the
  status buttons, comments and the findings list.

## [1.1.0] - 2026-11-06

### Added

- Instructions for AI coding assistants (Claude Code, Cursor, Codex) through [Laravel Boost](https://laravel.com/docs/boost):
  a guideline that Boost adds to `CLAUDE.md` and `AGENTS.md`, and the `warp-markup-development` skill for building
  workspaces and testing them. Select `qalainau/filament-warp-markup` in `php artisan boost:install`, or add it to
  `"packages"` in `boost.json`. See [AI coding assistants (Laravel Boost)](README.md#ai-coding-assistants-laravel-boost).

- `php artisan warp:assign-tenant "App\Models\Team" 1` (with `--dry-run`): for apps that add tenancy later, gives the drawings, pin types and share links saved without a tenant to one team, so the team panel shows them. Revisions, pages and markups move with their drawing. Every row without a tenant moves, in one transaction.
- README: **Adding tenancy to an app that already has drawings** and **Testing with tenancy** (opening a team's page in a test, and what another team's IDs do: they are treated like deleted ones, not as an error).

## [1.0.0] - 2026-11-05

### Added

- First release: drawing workspace (PDF and images), markup tools, findings as your own records, revisions with carry-over and comparison, export and findings report, form field.
- Areas (rooms): a `zone` tool draws named areas; findings know the area they are in (list, search, filter, report, CSV), `zones('room')` fills an attribute of new findings, and **Color by count** colors areas by their open findings.
- Links between drawings: a `link` tool opens another drawing or page, **Back** returns, and **Find links** turns sheet numbers in a PDF page's text into links. Page names come from the sheet number in each PDF page's title block, and new revisions keep them.
- Quantities: a `count` tool, a **Quantities** tab (counts, total lengths and areas, area of each named area) and a CSV of all pages.
- Change many findings at once (status, assignee, due date), from the list or by selecting pins on the drawing.
- `beforeStatusChange()` and `statusLocked()`: rules for status changes, for example a photo before *Fixed* or an approval with Warp Flow before *Verified*.
- `stamps()`: your own stamps, with `{date}` and `{user}`, or images.
- Photos: mark up a comment photo (the drawing shows on the thumbnail and in the report), and compare a photo with the first one.
- Compare: align two revisions with two points, and **Cloud the changes** draws revision clouds around what changed.
- Export the findings as CSV (Excel) or BCF 2.1 (BIM tools).
- `shareLinks()`: share chosen findings with people without an account; they reply with comments, photos and “Fixed”. Links expire and can be revoked.
- `FindingsDigest` and `php artisan warp-markup:digest`: each assignee gets one message a day with their overdue findings.
- Multi-tenancy: new findings belong to the current tenant (`BelongsTo`, `MorphTo` or `BelongsToMany`), findings are filtered by tenant, files are stored in a folder per tenant, and `scopeToTenant(false | relationship:)` turns scoping off or names the relationship. The owner and tenant of a drawing are stored as text, so integer, UUID and ULID keys all work.
- Upload a whole drawing set at once: files whose name or sheet number matches a drawing (`A-101_rev-C.pdf`) become its new revision, with a preview before uploading.
- `findingTemplates()`: common issues that fill the finding form — picked before dropping a pin or at the top of the form, with values the form does not have and a due date in days.
- `checklists()`: walk a checklist on the drawing or room by room (OK, Failed, N/A), make a pinned finding from a failed item, finish and reopen; results as CSV and in the findings report.
- `layers()`: put markups on layers, move them between layers, and hide layers per person.
- `pinTypes()`: a pin list (symbol + name) that people edit on screen. Pins show the chosen symbol instead of the number, a one-off symbol can be typed, and the symbol of a placed pin can be changed. The finding list, details, report, share page and CSV show the symbol. Also on `MarkupField`. `MarkupPinType::createDefaults()` adds starting rows.
- A summary by status, assignee, area, drawing and `summaryGroups()`, with the open findings week by week.
- Portal links: a share link that always shows everything assigned to one person or company (`Shares::syncPortals()` for changes made outside the workspace).
- `signOff()`: a hand-written sign-off at handover, stored with the statement and the counts, and printed in the findings report.
- Search the text of every page of a PDF drawing; matches are outlined on the drawing.
- `assistant()`: optional AI (Claude, or your own `MarkupAssistant` / `ReadsTitleBlocks`) that suggests the common issue and title from a photo and reads title blocks.
- `Revisions::createDrawing()` from code: the drawing belongs to the current tenant unless you pass `'tenant'` (or `'tenant' => null` for none), and unknown keys such as `owner_type` are refused instead of being ignored.
- German, French, Spanish, Italian, Brazilian Portuguese, Korean and Chinese (simplified and traditional) translations, next to English and Japanese. The messages for an unsupported file, an unreadable image and a share link without findings are translated too.
