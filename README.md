# Warp Markup

**Drawing and photo markup for Filament. Pin findings on PDF drawings and photos, sketch clouds, arrows, text and dimensions, and track every finding as a record of your own model — with status colors, assignees, due dates, photos from the site, comments, drawing revisions that carry open findings over, a revision compare (overlay or slider) and a findings report.**

<a href="https://demo.warpui.com/markup"><img src="https://raw.githubusercontent.com/qalainau-labs/filament-warp-markup-docs/main/art/live-demo.png" alt="Try the live demo: demo.warpui.com/markup" width="592"></a>

Open a floor plan, drop a pin on a crack, attach a photo, mark it fixed, upload the next revision of the drawing and see the open findings move over — at **[demo.warpui.com/markup](https://demo.warpui.com/markup)**. No sign-up needed; the data is reset every hour.

![Warp Markup](https://raw.githubusercontent.com/qalainau-labs/filament-warp-markup-docs/main/art/banner.jpg)

- [What it does](#what-it-does)
- [Installation](#installation)
- [Quick start](#quick-start)
- [The workspace](#the-workspace)
- [Findings](#findings)
- [Statuses](#statuses)
- [Changing many findings at once](#changing-many-findings-at-once)
- [Rules for status changes](#rules-for-status-changes)
- [Drawings and revisions](#drawings-and-revisions)
- [Searching the text of a drawing](#searching-the-text-of-a-drawing)
- [Tools](#tools)
- [Tool presets](#tool-presets)
- [Layers](#layers)
- [Areas (rooms)](#areas-rooms)
- [Links between drawings](#links-between-drawings)
- [Measuring](#measuring)
- [Quantities](#quantities)
- [Markups list](#markups-list)
- [Stamps](#stamps)
- [Common issues (finding templates)](#common-issues-finding-templates)
- [Pin symbols (a pin list)](#pin-symbols-a-pin-list)
- [Checklists](#checklists)
- [Comments and photos](#comments-and-photos)
- [AI suggestions](#ai-suggestions)
- [Export and the findings report](#export-and-the-findings-report)
- [Summary](#summary)
- [Sign-off at handover](#sign-off-at-handover)
- [Share links for people without an account](#share-links-for-people-without-an-account)
- [Linking to a finding](#linking-to-a-finding)
- [Notifications and events](#notifications-and-events)
- [The daily digest](#the-daily-digest)
- [The form field](#the-form-field)
- [Who can do what](#who-can-do-what)
- [Multi-tenancy](#multi-tenancy)
- [Working together](#working-together)
- [On phones and tablets](#on-phones-and-tablets)
- [Using it from code](#using-it-from-code)
- [Testing](#testing)
- [Browser tests (JavaScript)](#browser-tests-javascript)
- [All options](#all-options)
- [Translations](#translations)
- [Requirements](#requirements)

## What it does

| | |
| --- | --- |
| **Findings are your records** | Each pin is a row of your own model (`Defect`, `Issue`, `PunchItem` …) with your own form. Your tables, filters, exports and policies keep working — the drawing is just another way to see them. |
| **PDF drawings, sharp at any zoom** | Upload multi-page PDFs or photos. PDF pages are drawn with pdf.js and re-drawn at the zoom you look at, so text on an A0 sheet stays crisp. |
| **Markup tools people know** | Pins, rectangles, ellipses, revision clouds, arrows, lines, polylines, pen, highlighter, text, stamps, length and area with a calibrated scale. Undo, copy and paste, keyboard shortcuts. |
| **Revisions** | Upload the next revision of a drawing: open findings (or everything) move to the new sheet, with their numbers. Compare two revisions as an overlay (removed in red, added in blue) or with a slider, line up shifted scans with two points, and let it draw revision clouds around everything that changed. |
| **Rooms, links and quantities** | Draw the rooms once: a finding placed in a room gets its name, and the plan can be colored by the number of open findings per room. Link a detail callout to its sheet (or let it find the sheet numbers in the PDF). Count items and total lengths and areas, then export them as CSV. |
| **Checklists and common issues** | Walk a checklist room by room (OK, failed, not applicable); a failed item becomes a pin with its name already filled in. Pick a common issue (“Wallpaper peeling”) before you drop a pin and the form fills itself — title, category, due date. |
| **Many at once** | Select findings in the list or on the drawing and change their status, assignee or due date together. Rules decide which status changes are allowed (a photo before “Fixed”, an approval before “Verified”). |
| **From the site** | Photos straight from the phone camera, arrows and circles drawn on them, before-and-after comparison, comments with history, status buttons, long-press to drop a pin, pinch to zoom. |
| **For subcontractors** | A share link shows chosen findings to people without an account: they see where each one is and reply with comments, photos and “Fixed”. A portal link shows a subcontractor everything assigned to them, now and later. A daily digest tells each assignee what is overdue. |
| **For the people in charge** | A summary by status, assignee, area and your own fields, with the open findings week by week. At handover, the owner signs by hand and the signature goes in the report. |
| **Whole drawing sets** | Upload a set of files at once: files whose sheet number is already there become new revisions. Search the text of every PDF page, and keep architectural, MEP and site notes on layers you can hide. |
| **AI, if you want it** | Optional: your AI gateway (or your own assistant) suggests the common issue and a title from a site photo, and reads the sheet number and title from a title block. |
| **Out of the browser** | Export the marked-up PDF (your original PDF, with the markups on top) or a PNG — in the browser, without Chrome on the server. A findings report with a cover, numbered drawings, a crop around every finding and its photos, printable or as a PDF via Browsershot. The findings as CSV for Excel or BCF for BIM tools. |
| **Browser tests** | A small JavaScript API for Playwright and other browser tests: where a point of the drawing is on the screen, which pins are shown and where, and a promise that waits until loading and saving have finished. |

![The workspace](https://raw.githubusercontent.com/qalainau-labs/filament-warp-markup-docs/main/art/workspace.png)

## Installation

> **Warp Markup is a commercial plugin.** A license is required. After purchase you receive credentials for the private Composer repository.

Add the repository and authenticate:

```bash
composer config repositories.qalainau composer https://qalainau.privato.pub/composer
composer config --auth http-basic.qalainau.privato.pub "your-email" "your-license-key"
```

Install the package, run the migrations and publish Filament's assets:

```bash
composer require qalainau/filament-warp-markup
php artisan migrate
php artisan filament:assets
```

The migration creates the `warp_markup_*` tables (drawings, revisions, sheets, shapes and the finding history). Your tables are not changed. To edit the migration, publish it with `php artisan vendor:publish --tag=filament-warp-markup-migrations`. Publish it before you run `php artisan migrate` for the first time: Warp Markup then runs your copy instead of its own. If the tables already exist, change them with a migration of your own instead.

> Run `php artisan filament:assets` again after every update of the package.

### AI coding assistants (Laravel Boost)

Warp Markup ships instructions for AI coding assistants such as Claude Code, Cursor and Codex. If your app uses
[Laravel Boost](https://laravel.com/docs/boost), the assistant learns how to use Warp Markup from them: which classes
to use, where rules for status changes go, what is easy to get wrong, and how to test a workspace.

- **Guidelines** (`resources/boost/guidelines/core.md`): a short summary that Boost adds to `CLAUDE.md`,
  `AGENTS.md` and the other agent files. It also points the assistant to this README in `vendor/`, so it reads the
  documentation of the version you have installed instead of guessing.
- **Skill** `warp-markup-development` (`resources/boost/skills/`): the steps for adding a workspace, refusing status
  changes, and writing feature and browser tests. The assistant loads it when it works on a markup workspace.

Boost does not add guidelines of other vendors' packages on its own. When `php artisan boost:install` asks
"Which third-party AI guidelines/skills would you like to install?", select `qalainau/filament-warp-markup`. To do
it without the question, add the package to `boost.json` and run the command again:

```json
{
    "packages": ["qalainau/filament-warp-markup"]
}
```

```bash
php artisan boost:install --guidelines --skills -n
```

## Quick start

**1. Add `HasMarkup` to the model that holds your findings.** It needs a status column (a string or an enum) and whatever else you want to record:

```php
use Qalainau\FilamentWarpMarkup\Concerns\HasMarkup;
use Qalainau\FilamentWarpMarkup\Enums\FindingStatus;

class Defect extends Model
{
    use HasMarkup;

    protected function casts(): array
    {
        return ['status' => FindingStatus::class, 'due_on' => 'date'];
    }

    public function assignee(): BelongsTo
    {
        return $this->belongsTo(User::class, 'assignee_id');
    }
}
```

```php
Schema::create('defects', function (Blueprint $table) {
    $table->id();
    $table->foreignId('project_id')->constrained();
    $table->string('title');
    $table->text('description')->nullable();
    $table->string('status')->default('open');
    $table->foreignId('assignee_id')->nullable()->constrained('users');
    $table->date('due_on')->nullable();
    $table->timestamps();
});
```

**2. Add a page.** Extend `MarkupPage` and configure the workspace in `markup()`:

```php
use Qalainau\FilamentWarpMarkup\Markup;
use Qalainau\FilamentWarpMarkup\Pages\MarkupPage;

class Drawings extends MarkupPage
{
    protected static string|BackedEnum|null $navigationIcon = Heroicon::OutlinedMap;

    public function markup(Markup $markup): Markup
    {
        return $markup
            ->findings(Defect::class)
            ->findingSchema([
                TextInput::make('title')->label('What is wrong?')->required(),
                Select::make('assignee_id')->label('Assignee')->relationship('assignee', 'name'),
                DatePicker::make('due_on')->label('Due'),
                Textarea::make('description'),
            ])
            ->assignee('assignee')
            ->due('due_on');
    }
}
```

That is all. Open the page, choose **Drawings → Upload a drawing**, pick a PDF and start marking it up.

### Drawings of one record (a project, a building, a product)

Most apps keep drawings per project. Put the workspace on a resource page and pass the record to `for()`: only that record's drawings are listed and can be opened, new drawings belong to it, and `findingDefaults()` fills the project of new findings:

```php
use Filament\Resources\Pages\Concerns\InteractsWithRecord;
use Filament\Resources\Pages\Page;
use Qalainau\FilamentWarpMarkup\Concerns\InteractsWithMarkup;
use Qalainau\FilamentWarpMarkup\Contracts\HasMarkupWorkspace;

class ProjectDrawings extends Page implements HasMarkupWorkspace
{
    use InteractsWithMarkup;
    use InteractsWithRecord;

    protected static string $resource = ProjectResource::class;

    protected string $view = 'filament-warp-markup::pages.markup-page';

    protected Width|string|null $maxContentWidth = Width::Full;

    public function mount(int|string $record): void
    {
        $this->record = $this->resolveRecord($record);
    }

    public function markup(Markup $markup): Markup
    {
        return $markup
            ->for($this->record)
            ->findings(Defect::class)
            ->findingDefaults(['project_id' => $this->record->getKey()])
            ->findingSchema([/* ... */]);
    }
}
```

`for()` is all it takes to keep projects apart. A finding is shown, opened and changed only on a drawing the page can open, so a finding of another project is treated as gone on this page — also when someone puts its key into the address (`?finding=12`) or calls the page's methods directly. You do not need a condition in `findings()` for that; use its second argument only to hide findings within the project (for example cancelled ones, see [Findings](#findings)).

Register the page in the resource and link to it from the table and the edit page:

```php
// ProjectResource
public static function getPages(): array
{
    return [
        // ...
        'drawings' => Pages\ProjectDrawings::route('/{record}/drawings'),
    ];
}
```

```php
use Filament\Actions\Action;
use Filament\Support\Icons\Heroicon;

// in the table: ->recordActions([...]); on the edit page: getHeaderActions()
Action::make('drawings')
    ->label('Drawings')
    ->icon(Heroicon::OutlinedMap)
    ->url(fn (Project $record): string => ProjectResource::getUrl('drawings', ['record' => $record])),
```

On the edit page, the record is `$this->record`: `->url(fn (): string => ProjectResource::getUrl('drawings', ['record' => $this->record]))`. To list a project's drawings yourself, add `morphMany(MarkupDrawing::class, 'owner')` to the project model.

`InteractsWithMarkup` works in any Livewire component that implements `HasMarkupWorkspace`, `HasActions` and `HasSchemas` (a page, a widget, a custom component). Render it with `{{ $this->getWarpMarkup() }}`.

## The workspace

- **The bar on top** chooses the drawing (grouped), the revision and the page, compares revisions, exports, and — for people who may — uploads drawings and revisions.
- **The tools on the left.** The red **Finding** tool is the one you use most: click where the problem is and the finding form opens. After drawing a shape the tool returns to *Select*, with the new shape selected so you can change its color, width or fill right away.
- **The panel on the right** lists the findings of the revision — this page first, then the other pages — with search and filters by status, assignee and overdue. Click a finding to zoom to it and see its details, status buttons, comments and history. *Show markups* hides everything that is not a finding.
- **Saving is automatic.** Every change is saved a moment after you make it (“All changes saved”). If someone else draws on the same page at the same time, both drawings are kept.

Keyboard: `V` select, `H` move the drawing, `P` finding, `R` rectangle, `O` ellipse, `C` cloud, `A` arrow, `L` line, `D` pen, `T` text, `M` measure; `Ctrl/⌘+Z` undo, `Ctrl/⌘+Shift+Z` redo, `Ctrl/⌘+C`/`V`/`D` copy, paste, duplicate, `Delete` delete, arrow keys nudge (with `Shift` ×10), `+`/`-`/`0` zoom and fit, `Space`+drag to move the drawing, `Esc` to stop. Two-finger scroll moves the drawing, pinch or `Ctrl`+scroll zooms.

## Findings

A finding is a record of the model you pass to `findings()`. Creating one from the drawing:

1. the person clicks the drawing with the **Finding** tool (or selects a drawn cloud or rectangle and chooses **Make a finding**),
2. your `findingSchema()` form opens in a modal,
3. on save Warp Markup creates the record (`findingDefaults()` are added and win over the form), places the pin and gives it the next **number** of the drawing (numbers run through all pages and revisions and are never reused).

Closing the modal removes the pin again. The panel shows the title, status, assignee, due date and whatever `findingDetails()` returns:

```php
$markup
    ->findingTitle('title')                       // attribute, or fn (Defect $finding) => "{$finding->room}: {$finding->title}"
    ->findingDetails(fn (Defect $defect): array => [
        'Category' => $defect->category?->getLabel(),
        'Room' => $defect->room,
        'Details' => $defect->description,
    ])
    ->assignee('assignee', titleAttribute: 'name') // a belongsTo relationship
    ->due('due_on');                                // a date attribute
```

**Edit** and **Delete** in the panel use the same form. Deleting a finding removes its pins and history. A pin of a finding can be moved but not deleted on its own — so a finding never loses its place by accident.

`findings()` takes a second argument to limit which records are shown (and can be opened):

```php
->findings(Defect::class, fn (Builder $query) => $query->where('status', '!=', 'cancelled'))
```

Pins of findings outside the query are hidden. To keep the findings of different projects apart, you do not need this: use `for()` ([Drawings of one record](#drawings-of-one-record-a-project-a-building-a-product)), which only opens that project's drawings and the findings on them.

On the model, `HasMarkup` adds `markupShape` (the current position), `markupShapes` (the positions on every revision), `markupActivities` (comments and history) and `getMarkupNumber()`:

```php
TextColumn::make('number')->state(fn (Defect $record) => $record->getMarkupNumber()),
```

## Statuses

The status colors the pins and the list. By default it is the bundled `FindingStatus` enum — **Open**, **In progress**, **Fixed**, **Verified** — on the `status` attribute. Use your own enum (with `HasLabel` and `HasColor`) or an array:

```php
->statuses(DefectStatus::class, attribute: 'state', resolved: [DefectStatus::Done, DefectStatus::Accepted])

->statuses([
    'open' => ['label' => 'Open', 'color' => 'danger'],
    'waiting' => ['label' => 'Waiting for parts', 'color' => 'warning'],
    'closed' => ['label' => 'Closed', 'color' => '#16a34a'],
], resolved: ['closed'])
```

- The first status is used for new findings when the form has no status field.
- **Resolved** statuses are not shown as overdue and are not carried to a new revision by default. Without `resolved:` it is *Fixed* and *Verified* for the bundled enum, otherwise the last status.
- Colors can be Filament color names (`danger`, `primary`, a registered color), a palette array (`Color::Red`) or any CSS color.

## Changing many findings at once

Press **Select** above the list of findings, tick the findings (or **Select all**, which takes the findings that match the filters) and press **Change together**. The form has the status, the assignee and the due date; whatever you leave empty stays as it is, and **Remove the due date** clears it. On the drawing, drag a box around several pins with the select tool and press **Change these findings** in the bar that appears.

Each finding is changed on its own: findings the person may not update (your policy) and changes stopped by `beforeStatusChange()` are left alone, and the notification says how many were not changed and why. Status and assignee changes go into each finding's history and send the usual notifications.

## Rules for status changes

Some status changes need something first: a photo of the repair before *Fixed*, a manager's approval before *Verified*. `beforeStatusChange()` is asked before every status change — the status buttons in the panel, the edit form and **Change together**:

```php
->beforeStatusChange(function (Defect $defect, ?string $from, string $to): ?string {
    if ($to === 'fixed' && ! $defect->markupActivities()->where('type', 'comment')->whereJsonLength('data->photos', '>', 0)->exists()) {
        return 'Add a photo of the repair before marking it fixed.';
    }

    return null;
})
```

Return `null` (or nothing) to allow the change, a sentence to stop it and show the sentence, or `false` to stop it with a general message. `$from` and `$to` are status values (`$from` is `null` when the finding has no status yet).

`statusLocked()` stops every status change while something is under way, and shows why above the status buttons, which are disabled:

```php
->statusLocked(fn (Defect $defect): ?string => $defect->isLockedByApproval() ? 'Waiting for approval' : null)
```

**With [Warp Flow](https://filamentphp.com/plugins/qalainau-warp-flow).** Give the finding model Warp Flow's approvals (`HasApprovals`), then send the finding for approval instead of verifying it, lock it while the request is in review, and set the status when the request is approved:

```php
use Qalainau\FilamentWarpFlow\Enums\ApprovalStatus;
use Qalainau\FilamentWarpFlow\Events\ApprovalApproved;

->beforeStatusChange(function (Defect $defect, ?string $from, string $to): ?string {
    if ($to !== 'verified' || $defect->approvalStatus() === ApprovalStatus::Approved) {
        return null;
    }

    $defect->submitForApproval(auth()->user());

    return 'Sent for approval. It becomes Verified when it is approved.';
})
->statusLocked(fn (Defect $defect): ?string => $defect->approvalStatus() === ApprovalStatus::Pending ? 'Waiting for approval' : null)
```

```php
Event::listen(ApprovalApproved::class, function (ApprovalApproved $event) {
    if ($event->instance->subject instanceof Defect) {
        $event->instance->subject->update(['status' => FindingStatus::Verified]);
    }
});
```

A status set from your own code (like the listener above) is not checked — the rules are for people using the workspace. Changes made through a [share link](#share-links-for-people-without-an-account) are not checked either: you choose when creating the link whether its users may set a status at all.

## Drawings and revisions

**Upload a drawing** (PDF, PNG, JPEG, WebP or GIF, up to 100 MB) with a name and an optional group (“Architectural”, “Electrical”). The files are stored on the disk you choose:

```php
->disk('s3', directory: 'site-drawings')   // default: Filament's default disk, folder "warp-markup"
```

Use a private disk that can make temporary URLs (`s3`, or `local` with `'serve' => true`): drawings, photos and signatures are then shown through links that expire after 12 hours. On a public disk (`public`) anyone with a file's address can open it, even after a share link is revoked.

The upload field only takes files uploaded in the form. A path to another file on the disk (sent by changing the request) is refused, so a drawing can never point at — or, when deleted, remove — a file that is not its own.

The first time a PDF is opened, the browser counts its pages and their sizes and tells the server; image drawings are one page.

**Upload a new revision** replaces the drawing for everyone and asks what to bring over from the previous one:

| Option | Moves to the new revision |
| --- | --- |
| Findings that are not fixed yet, and black boxes *(default)* | Pins of findings whose status is not resolved, with the same numbers, and every black box (`redact`) |
| All findings and markups | Every pin, cloud, arrow, note and black box |
| Nothing | — |

Shapes go to the page with the same number and are scaled when the page size changed. Areas and links describe the drawing rather than one revision, so they move with the open findings too. If the content of the page moved, check that the black boxes still cover what they should. Findings keep their history (“carried over to revision B”), and the old revision still shows them where they were. **Remove the latest revision** undoes a mistaken upload. Anyone can still open older revisions from the revision menu; people who have one open see a “revision C was uploaded — open it” banner.

Because a new revision usually takes over only the open findings, the fixed ones stay pinned on the older revision. So a list of all findings of a record can show more than the **Findings** tab of the current revision. The tab explains the difference: above the list it says how many findings of this drawing are only on another revision and which ("Not in this list: 2 findings that are only on Rev. A"). Only findings the user can see are counted. From PHP, `$this->getWarpMarkup()->findingsOnOtherRevisions($revision)` on the page (the `Markup` configured in `markup()`) returns the same, for example `['count' => 2, 'revisions' => ['Rev. A']]`.

**Compare** shows another revision on top of the current page: *Overlay* draws the older one in red and the current one in blue, so unchanged lines are black, removed lines red and added lines blue. *Slide to compare* shows the older revision left of a line and the current one right of it; drag the slider to move the line.

- **Align.** Scanned drawings are rarely in the same place on the page. Press **Align**, click a landmark on the older revision (red), then the same point on this revision (blue), and once more for a second point far away. The older revision is moved, turned and scaled to match (for this page and this pair of revisions, until you reload). **Reset** puts it back.
- **Cloud the changes.** Compares the two revisions pixel by pixel (ignoring tiny differences in line weight), groups what changed and draws a revision cloud around each place — up to 40, largest first. They are ordinary clouds: delete the ones you do not need, or undo them all with `Ctrl/⌘+Z`. When the revisions do not line up, it asks you to align them first instead of clouding the whole sheet.

**Page names.** When a PDF is opened for the first time, the browser reads the sheet number from each page's title block (text like `A-101` in the lower right) and uses it as the page name. A new revision keeps the names of the previous one when its pages have none. Rename a page in the **Pages** tab.

### Uploading a whole drawing set

**Drawings → Upload a drawing set** takes up to 100 files at once — the architect's latest issue, say. Each file becomes a drawing named after the file, unless a drawing with the same name or the same sheet number is already in the workspace: then the file is added to it as a new revision, bringing the open findings over (or what you choose, as for a single revision).

How file names are read:

| File | Drawing | Revision name |
| --- | --- | --- |
| `A-101 1F Floor Plan.pdf` | “A-101 1F Floor Plan” (sheet number A-101) | — |
| `A-101_1F_Floor_Plan_rev-C.pdf` | the same drawing (underscores count as spaces) | C |
| `A101 rev 3.pdf` | the drawing whose name starts with A-101 (`A101`, `A-101` and `A_101` are the same number) | 3 |
| `E-201 (B).pdf` | E-201 | B |
| `M-301_R2.pdf` | M-301 | 2 (`R` only when a number follows, so “Roof” stays a word) |

A sheet number on its own is only used when exactly one drawing has it, so two drawings are never mixed up. Before you press **Upload**, the dialog lists what will happen to each file (“new drawing …” or “new revision of …”). Files in the same set count too: `S-201.pdf` and `S-201 rev-B.pdf` make one drawing with revisions 1 and B. Files that cannot be read (not a PDF or an image) are listed afterwards; the others are still added.

From code (an import from a document management system, for example):

```php
use Qalainau\FilamentWarpMarkup\Domain\DrawingSets;

// $files: stored path => original file name; uses the drawings, disk, owner and tenant of the workspace
$result = app(DrawingSets::class)->import($markup, $files, carry: Revisions::CARRY_OPEN, group: 'Architectural');
// ['created' => 12, 'revised' => 30, 'failed' => [['file' => 'notes.docx', 'error' => '…']]]
```

### Importing markups from a PDF

Import comments, highlights and drawings made in Acrobat, Bluebeam or Preview as editable Warp Markup shapes. The original PDF file stays unchanged.

```php
Markup::make($this)->importPdfAnnotations()
```

Run `php artisan migrate` to add `annotations_imported_at` to revisions. The feature stays hidden until the column exists. The option accepts a boolean or closure and requires markup editing permission.

| PDF annotation | Warp Markup shape |
| --- | --- |
| Square / Circle | Rectangle / ellipse |
| Line (including arrow endings) | Line / arrow |
| PolyLine / Polygon | Polyline / closed polyline |
| Ink | Pen stroke (one shape per stroke) |
| Highlight / Underline / StrikeOut / Squiggly | Text highlight / underline / strikeout / underline |
| FreeText / Text (sticky note) | Text, or callout when line data is available |
| Stamp | Text stamp, or rectangle when no label exists |

After the PDF pages are registered on first opening, a dialog shows the number and kinds of importable markups. Choose **Import** or **Don't import**. You can also use **Import markups from the PDF** below the **Pages** tab later. Scanning covers at most 200 pages.

Imported revisions hide the original PDF annotations in the background and omit supported source annotations and their popups when exporting. Stable shape keys prevent duplicates when an interrupted import is retried. Authors and replies are not imported. Links, widgets, popups, attachments, redactions and other unsupported types are skipped. Invalid coordinates and empty comments are skipped; text is limited to 2,000 characters, each pen stroke to 5,000 points, and each text markup to 500 rectangles.

## Searching the text of a drawing

On a PDF revision, the **Pages** tab has a search box. It searches the text of every page (room names, product codes, grid lines, notes), lists each match with its page, and outlines the matches on the drawing in yellow; pressing a match opens its page and zooms to it. The search runs in the browser with pdf.js, so nothing is indexed on the server. Scanned drawings have no text to search — the box says so when nothing is found.

## Tools

| Tool | Shape |
| --- | --- |
| `pin` | A finding (with the findings model) or a numbered note |
| `rect`, `ellipse` | Rectangle and ellipse, optionally filled |
| `cloud` | Revision cloud around a change |
| `arrow`, `line`, `polyline` | Arrow, line, connected lines (Shift for 15° steps) |
| `ink`, `highlight` | Free pen and a translucent highlighter |
| `text_highlight` | Translucent highlight over selected PDF text (opt in) |
| `strikeout` | Line through selected PDF text (opt in) |
| `underline` | Line below selected PDF text (opt in) |
| `redact` | Solid black rectangle; opt in with `tools([...Shapes::TOOLS, 'redact'])` |
| `callout` | Arrow from an anchor point to a bordered text box; opt in with `tools([...])` |
| `text`, `stamp` | Text with a white halo; stamps, see [Stamps](#stamps) |
| `link` | A box that opens another drawing or page, see [Links between drawings](#links-between-drawings) |
| `zone` | A named area (a room, a zone of a floor), see [Areas](#areas-rooms) |
| `count` | A count mark, see [Quantities](#quantities) |
| `angle` | Opt in with `tools([...Shapes::TOOLS, 'angle'])`: click an end, the corner, then the other end to finish automatically. Works without scale; excluded from quantities. |
| `dimension`, `area` | Length and area in real units, see [Measuring](#measuring) |

Choose the tools a page offers (selection and moving are always there):

```php
->tools(['pin', 'cloud', 'arrow', 'text', 'dimension'])
```

`callout` is available only when named in `tools([...])`; it is not part of the default toolbar:

```php
->tools([...\Qalainau\FilamentWarpMarkup\Support\Shapes::TOOLS, 'callout'])
```

Drag from the point to mark to the text box, then type. Empty notes are discarded. Double-click to edit; drag the shape to move it, or use its two handles to move the anchor and box separately. The box uses `color`, `width`, `size` and `fill` (white when omitted).

### Mark PDF text

Enable the text tools explicitly; they are not in the default toolbar:

```php
->tools([...\Qalainau\FilamentWarpMarkup\Support\Shapes::TOOLS, 'text_highlight', 'strikeout', 'underline'])
```

Choose a text tool and drag from the first character to the last, across lines in either direction. The selection appears while dragging; release to create the mark. These tools are enabled only on PDF pages with selectable text, and are unavailable for images and scanned pages without text.

Text highlights default to yellow at 35% opacity, strikeouts to red and underlines to blue. Change the color with the existing color picker or save it as a tool preset. Select a mark to move it, change its color or delete it; undo works as for other shapes. Text marks have no resize handles. The selected text is stored in `text` (up to 2,000 characters) and appears in the text editor when opening the mark. A text mark stores `geometry.rects` as 1–500 `[x, y, width, height]` boxes in page coordinates. Carrying marks to a revision uses the same coordinate rules as other shapes.

## Tool presets

Save frequently used tool settings and recall them from the **Presets** menu. Applying a preset selects its tool and sets the appearance for the next shape.

```php
->toolPresets() // Personal presets only
->toolPresets([
    ['label' => 'Red cloud', 'tool' => 'cloud', 'style' => ['color' => '#dc2626', 'width' => 3]],
    ['label' => 'Fix', 'tool' => 'stamp', 'stamp' => 'FIX'], // Include FIX in stamps()
    ['label' => 'Socket', 'tool' => 'pin', 'code' => 'E1'],
], personal: true)
->toolPresets(fn () => [
    ['label' => 'Blue note', 'tool' => 'text', 'style' => ['color' => '#0284c7', 'size' => 18]],
], personal: false)
```

`toolPresets(bool|array|Closure $presets = true, bool|Closure $personal = true)` is disabled unless called; `false` disables it. Developer presets are shared, cannot be renamed or deleted by users, and must name an available tool, a label of 1–60 characters, a style array, and (when specified) a stamp from `stamps()`. Styles are normalized like shape styles. Invalid developer configuration throws `InvalidArgumentException`.

Run `php artisan migrate` after upgrading to create **warp_markup_tool_presets** (the new `add_warp_markup_tool_presets_table` migration). Personal presets belong to the logged-in user and current tenant, with at most 50 per user and tenant. They can be saved, renamed and deleted from the menu. With `personal: false`, only developer presets appear. If the table has not been migrated, developer presets still work and personal saving is hidden. Personal presets for tools removed from `tools()` are hidden; remove unavailable tools from developer presets as well. Presets are hidden for viewers and anonymous shared links. No existing shapes are changed when applying a preset.

## Layers

Keep different kinds of markup apart, and hide what you do not need:

```php
->layers([
    'architectural' => 'Architectural',
    'mep' => ['label' => 'MEP', 'color' => '#0284c7'],
    'notes' => ['label' => 'Site notes', 'color' => '#7c3aed'],
])
```

- **Drawing on a layer.** When a drawing tool is selected, a layer menu appears above the drawing; new shapes (and new findings' pins) go on that layer. To move shapes, select them and choose another layer from the same menu (undo works).
- **Showing and hiding.** The **Layers** tab lists the layers with the number of shapes on the page; press a layer to hide or show it. Hidden layers are remembered for each person in their browser, per page of your app — they do not change what others see. Hidden shapes are also left out of the PNG and PDF export.
- Shapes without a layer (and shapes on a layer you later remove from `layers()`) are always shown. Layers move along with shapes to new revisions.
- Keys may use letters, numbers, dots, dashes and underscores (up to 32 characters); anything else throws an exception, so a typo does not silently put shapes on no layer.

The layer is stored in the `layer` column of `warp_markup_shapes`.

## Areas (rooms)

With the **Area** tool, click the corners of a room and finish with a double click or `Enter`; then type its name (“Kitchen”, “Room 101”). Areas are drawn with a dashed outline and their name in the corner; only the outline can be clicked, so pins inside stay easy to reach. Double-click the outline to rename it.

- Every finding knows the area its pin is in (the smallest one, when areas are nested). The list shows it, the search finds it, a filter lists the findings of one area, and the report and the CSV export print it.
- **Color by count** fills each area by the number of findings in it that are not resolved and match the current filters — where the work piles up, at a glance.
- `zones()` writes the area's name into an attribute of new findings. If the form has a field with that name, it is filled in when the form opens (so it can still be changed); otherwise the value is saved as it is:

```php
->zones('room')
->findingSchema([
    TextInput::make('title')->required(),
    TextInput::make('room'),   // filled in from the area the pin is in
])
```

## Links between drawings

Drawings point at each other: “see detail 5 on A-501”, “stair continues on 2F”. With the **Link** tool, drag a box around the callout and choose the drawing and page it points to; the label defaults to the page name. In view-only workspaces a click on the link opens its target; where people can draw, a click selects it and **Open** follows it (and **Change target** edits it). **Back** in the top bar returns to where you came from, through several links.

**Find links** in the **Pages** tab does it for a whole PDF page: it reads the text of the page and turns every sheet number that names another page (`A-102`, or `SEE A-102`) into a link. Page names that contain a sheet number (“A-102 · 2F floor plan”) match by the number.

## Measuring

### Snapping to the drawing

Opt in to place measurements and lines precisely on vector PDF geometry:

```php
Markup::make()->snapToDrawing()
```

Dimension, area, line, polyline, arrow, calibrate, angle, zone and count tools snap within 10 screen pixels. A small rose square marks an end or corner, a triangle a midpoint, and a cross a crossing. Hold **Alt (Option)** to place freely. Snapping takes priority over Shift's 15-degree constraint. The magnet button in the tool bar turns snapping on or off and remembers the choice in this browser, like hidden layers. Touch placement also snaps.

Only vector PDFs provide snap points; scans and photos do not. Pages with more than 50,000 straight lines omit crossings. The first visit to a page can take a little time to collect its points; you can keep drawing while it loads.


Lengths and areas are shown in real units once a page has a scale. Choose **Set the scale** (the ruler tool, or *Pages → Set the scale*), drag along something whose real length you know — a dimension line, a door — and enter that length and its unit (mm, cm, m, in, ft). Every page has its own scale; it is carried to a new revision when the page size did not change.

### Angles

Measure the angle between two walls or roof edges with the opt-in `angle` tool:

```php
use Qalainau\FilamentWarpMarkup\Support\Shapes;

$markup->tools([...Shapes::TOOLS, 'angle']);
```

Click one end, the corner (vertex), then the other end. The third click finishes automatically. Hold Shift to snap the next arm to 15° steps; Esc cancels. Angles show 0–180° without a page scale and do not appear in quantities.

### Perimeter

For estimates of wall lengths, skirting boards and fences, enable perimeter measurements:

```php
->measure(perimeter: true)
```

The `perimeter` argument accepts a boolean or a closure and defaults to `false`. With a page scale, area measurements show their area and perimeter (“12.5 m² · perimeter 14.2 m”), and named zones show their perimeter next to the name (“Kitchen · perimeter 15.7 m”). The Quantities tab and the CSV gain a perimeter total per color for area measurements and a perimeter row for each zone (“Kitchen · perimeter”). Lengths use the page's unit (including mm or cm), never square units or the area table's conversion to m². Without a scale no perimeter is shown. Omitting `measure()` keeps the existing labels and quantity rows.

## Quantities

With the **Count** tool, type what you are counting (“Socket”, “Fire extinguisher”) and click each one; the tool stays on so you can keep clicking. The **Quantities** tab totals the current page:

- counts per name,
- the total length of the length measurements and polylines, per color,
- the total area of the area measurements, per color,
- the area of every named area.

Lengths and areas need the page's scale; areas of pages in mm or cm are shown in m². **Quantities of all pages as CSV** (also in **Export**) writes every page into one file for Excel.

## Markups list

Opt in to a list of everything drawn across all pages of the current revision, except finding pins and shapes attached to findings:

```php
->markupList()
// Or enable it for selected people:
->markupList(fn () => auth()->user()->isManager())
```

The **Markups** tab filters by type, color, page and author, and sorts by page, type, author or creation date. Press a row to open its page, reveal its layer and select and center the shape.

People who can edit may select several markups and delete them together after confirmation. Deletion cannot be undone. Finding pins and shapes attached to findings are protected. View-only users can browse the list and export CSV, but cannot delete markups.

**Export as CSV** writes the filtered rows in the displayed order, with these columns: Page, Type, Color, Layer, Text, Author, Created, Changed.

The list shows up to 5,000 markups. Authors come from the recorded creator; old shapes without a creator record have an empty author. Text is limited to 120 characters.

## Stamps

The stamp tool puts down one of a list of stamps. The default list is APPROVED, REJECTED, CHECKED, FIX and HOLD (in the app's language). Set your own — text, text with the date and the person's name, or an image such as an inspector's seal:

```php
->stamps([
    'APPROVED',
    'CHECKED {date} {user}',                                     // “CHECKED Oct 31, 2026 Yuki Mori”
    ['label' => 'QC seal', 'image' => asset('images/seal.png')], // an image, resizable after placing
])
```

`{date}` and `{user}` are filled in when the stamp is placed, in the browser's language. Image stamps must be `https://…` or a path on your site (`/…`); they are drawn into exported PDFs and PNGs too. Only the images in your list can be placed (and ones already on the page moved): a web address typed into the browser's request is refused, so nobody can make the report's Chrome or other people's browsers load an address of their choice.

## Common issues (finding templates)

Most findings on a site are the same few dozen problems. Give them as templates and nobody types “Wallpaper peeling in the corner” forty times:

```php
->findingTemplates([
    ['label' => 'Wallpaper peeling', 'group' => 'Finishes', 'attributes' => ['title' => 'Wallpaper peeling', 'category' => 'finish', 'trade_id' => 4], 'due_in_days' => 7],
    ['label' => 'Missing outlet cover', 'group' => 'Electrical', 'attributes' => ['title' => 'Missing outlet cover', 'category' => 'electrical'], 'due_in_days' => 3],
])
```

| Key | |
| --- | --- |
| `label` | The name in the menu (required) |
| `key` | Optional; made from the label when left out (“Wallpaper peeling” → `wallpaper-peeling`) |
| `group` | Groups the menu (“Finishes”, “Electrical”) |
| `attributes` | Values for the finding form. Attributes your form does not have are saved too (a `trade_id` that is not on the form, for example) |
| `due_in_days` | Sets the `due()` attribute to today plus this many days (in the panel's timezone) |

There are two ways to use them:

- **Before the pin.** With the **Finding** tool selected, a *Common issue* menu appears above the drawing. Pick one, click the drawing, and the form opens already filled in. The choice stays until you change it, so you can drop ten of the same issue in a row.
- **In the form.** The finding form gets a *Common issue* field at the top; choosing one fills the fields below (you can still change them).

The templates can come from your database, so the people who use the app can maintain them in a Filament resource:

```php
->findingTemplates(fn (): array => DefectTemplate::query()->orderBy('name')->get()
    ->map(fn (DefectTemplate $template): array => ['key' => (string) $template->id, 'label' => $template->name, 'group' => $template->trade?->name, 'attributes' => $template->values, 'due_in_days' => $template->days])
    ->all())
```

## Pin symbols (a pin list)

By default a pin shows the finding's number: 1, 2, 3… Many teams mark drawings with their own symbols instead — `E` for electrical, `P` for plumbing, `★` for “ask the owner”. Turn on a pin list and the people who use the app keep that list themselves:

```php
->pinTypes()
```

With the **Finding** tool selected, a *Pin symbol* menu appears above the drawing:

- **Number (automatic)** — the default: the pin shows the finding's number.
- **A row of the list** (“E — Electrical”) — the pin shows `E`, and the name goes into the finding's title (you can still change it). If you also picked a common issue, the common issue's title is used.
- **Type a symbol…** — a box for a one-off symbol, up to 4 characters.

The choice stays until you change it, so you can drop ten `E` pins in a row. To change the symbol of a pin that is already on the drawing, select it with the Select tool and pick another symbol in the same menu.

The finding keeps its number: the list and the details show `#12` with the symbol next to the title, and the CSV gets a *Symbol* column (only when a finding has one). Search finds findings by their symbol too.

**Editing the list.** *Edit pin list* (next to the menu) opens a form where you add, rename, reorder and remove rows. Each row has a symbol (1–4 characters, shown inside the pin) and a name. Saving updates the menu at once, without a reload. Pins already on the drawing keep the symbol they were given, so removing or renaming a row never changes old drawings. What a colleague added while the form was open stays; if you both changed the same row, nothing is saved and a message says so.

| | |
| --- | --- |
| Where it is stored | The `warp_markup_pin_types` table, per tenant (see [Multi-tenancy](#multi-tenancy)) and per list name |
| Who can edit the list | Anyone who can draw (`canEdit()`). Narrow it with `->canManagePinTypes(fn () => auth()->user()->isAdmin())` |
| Several lists | Give each use its own list name: `->pinTypes('electrical')` on one page, `->pinTypes('handover')` on another |
| Turning it off | `->pinTypes(false)` (the default) |

**Starting rows.** The list starts empty. To give a new team a few rows to start from, call `createDefaults()` when you create the team (or in a seeder). It does nothing when the list already has rows, so it never overwrites what people changed:

```php
use Qalainau\FilamentWarpMarkup\Models\MarkupPinType;

MarkupPinType::createDefaults([
    ['code' => 'A', 'name' => 'Finishes'],
    ['code' => 'E', 'name' => 'Electrical'],
    ['code' => 'P', 'name' => 'Plumbing'],
], list: 'default', tenant: $team);   // tenant: null when the panel has no tenancy
```

The [form field](#the-form-field) has the same option: `MarkupField::make('damage')->pinTypes('vehicle')` lets the inspector pick `S` (scratch) or `D` (dent), and the name becomes the note under the picture.

## Checklists

Inspections are often a list to walk through, room by room: are the walls painted, do the doors close, are the outlets covered? Define the checklists:

```php
->checklists([
    [
        'key' => 'handover',
        'label' => 'Handover inspection',
        'items' => [
            ['key' => 'walls', 'label' => 'Walls and ceiling: no cracks or marks', 'group' => 'Finishes'],
            ['key' => 'doors', 'label' => 'Doors close, latch and lock', 'group' => 'Doors and windows'],
            'Every light works',   // a string is enough; the key becomes i1, i2, …
        ],
    ],
])
```

In the **Checklists** tab, press **Start a checklist**, pick a checklist and where: the whole drawing or one of the areas on the page (the rooms drawn with the `zone` tool). Then mark each item **OK**, **Failed** or **N/A** — press the same button again to clear it. A failed item gets a note field and **Pin on drawing**: the Finding tool is selected, and where you click, the finding form opens with the item's name as the title (“Doors close, latch and lock (Bedroom 1)”). The new finding is linked to the item and its number and status show next to it.

**Finish the checklist** is possible once every item is marked; a finished checklist cannot be changed until you open it again. Starting a checklist on an area opens that area's page and centers the area.

- Each checklist keeps the items it was started with, so changing `checklists()` later does not change past inspections.
- Checklists belong to the drawing (and stay when a new revision is uploaded). An inspection of an area remembers the area by name.
- **Export → Checklist results (CSV)** downloads every item of every checklist on the drawing. The findings report lists the checklists with their failed items.
- Like `findingTemplates()`, the checklists can be a closure that reads your own models.

Inspections are stored in `warp_markup_inspections`. Only people who can edit (`canEdit()`) can start and mark checklists.

## Comments and photos

Below the details of a finding is its timeline: when it was created, status and assignee changes, carry-overs and comments. A comment can carry photos — on a phone the camera button opens the camera. Photos are stored on the workspace's disk (up to 20 MB each) and open large when clicked.

**Mark up a photo.** Click a photo and press **Mark up** to draw arrows, circles, boxes or freehand on it — “this crack”, “not this one”. The drawing is saved with the photo, shown on its thumbnail and burned into the photo in the findings report. People who may comment may mark up.

**Before and after.** When a finding has more than one photo, open a later photo and press **Compare with the first photo**: the two are laid on top of each other with a slider.

```php
->comments(false)   // no comment box
->photos(false)     // comments without photos
```

### Mentions

Notify someone directly from a finding's comment. Enable a user search on the workspace:

```php
use App\Models\User;
use Illuminate\Database\Eloquent\Model;

->mentions(fn (string $search, Model $finding) => User::query()
    ->where('name', 'like', "%{$search}%")
    ->limit(8)
    ->get(), titleAttribute: 'name')
```

`mentions(?Closure $users, string $titleAttribute = 'name')` accepts a closure returning an iterable of user models. `$search` is the text after the active `@`; `$finding` is the finding being commented on. Type `@`, then choose a person with the arrow keys and Enter, or tap a result. Escape closes the list. The textarea shows `@Aiko Tanaka`; the stored activity body contains `@[Aiko Tanaka](12)`. This is the same format as Warp Input, so its `MentionEntry` and `Mentions::toPlainText()` can also read these comments. Warp Input is optional and is not required or imported by Markup.

Candidates are limited to eight. The search endpoint requires permission to comment. Users implementing Filament's `HasTenants` must be allowed to access the current tenant; if the finding has a policy, candidates must also pass its `view` ability. Scope your query to the people who belong to the project or team; these checks supplement that query. Users without `HasTenants` are not filtered by tenant membership automatically.

On save, Markup repeats the search using each stored label, checks the selected key against the eligible results, and refreshes the person's name. An unrecognized or inaccessible key becomes ordinary `@Name` text. Keep the search deterministic and include previously selected people when searching their full name. Names must contain 1–100 characters without `]` or a newline; user keys must contain 1–64 letters, digits, `_`, `-`, `:`, or `.`.

Verified user keys are stored in the activity's `data.mentions` array alongside any photos. Each mentioned person receives one Filament database notification with the finding title, an 80-character comment excerpt, and the usual `findingUrl()` link. Self mentions do not notify; an assignee who receives a mention notification does not receive a second comment notification. Mention notifications work independently of `notifications()`. The user model needs Laravel's `Notifiable` trait, and the panel needs `databaseNotifications()` and the `notifications` table.

Timeline mentions are highlighted and escaped. Reports, exports and shared pages show ordinary `@Name` text. Public shared-link comment forms do not offer candidates or send mention notifications. Omitting `mentions()` or passing `null` keeps the existing save behavior, without candidates or mention notifications.

## AI suggestions

Optional, and off unless you turn it on:

```php
->assistant()
->aiFeature('project_inspection') // optional usage meter
```

**Which AI service is used.** An explicit `MarkupAssistant` instance or closure passed to `assistant()` takes priority. With no argument (or `true`), Markup uses `GatewayAssistant` when your app binds `warp.ai`; without a gateway it shows neither AI button. `false` and `null` turn it off. [Warp SaaS](https://warpui.com) supplies the gateway, chooses models, and counts and limits requests per company, person and feature. An app without Warp SaaS can bind its own gateway (below). `AnthropicAssistant` and the automatic `services.anthropic.key` fallback have been removed; move to `warp.ai` or pass your own assistant.

- **Suggest from a photo (`finding`).** Open a photo in a finding's comments and press **Suggest with AI**. The photo bytes and MIME type, the keys, names and groups of your common issues, and the language for the answer are sent to the gateway. It returns a matching template (or none), a short title and a note. **Use in the form** opens the edit form; nothing is saved until Save. This feature requests the `smart` tier with `vision`.
- **Read the title block (`title_block`).** In **Pages**, **Read the title block with AI** sends a crop of the lower right of the page, with its MIME type, to the gateway and names the page from the number and title (“A-101 · 1F floor plan”). It reads the revision too. This feature requests the `fast` tier with `vision`.

Both requests use version `1`, plugin `markup`, a strict JSON schema, `max_output_tokens: 1024`, the current Filament tenant and signed-in user, and the app locale. Image text stays in `files`; `input` is always empty. The gateway receives no other drawing or finding data. Invalid values are discarded and long answers are shortened. Images are sent only when a user presses the button; the existing dialogs explain this before sending.

`aiFeature(string|Closure|null)` sets the request's `meter`. Without it, the gateway counts `markup.finding` and `markup.title_block` separately. Before showing the controls, Markup calls the gateway's optional `unavailable(array $request): ?string` once per workspace object in a PHP request. A returned sentence disables both buttons and appears beside them and in their titles. Both server actions refuse the request with the same sentence. An exception's nonempty `userMessage()` is shown (limited to 300 characters); otherwise the translated failure message is shown. Only editors can ask, and each person can ask 20 times a minute (`Markup::AI_PER_MINUTE`).

**Writing your own gateway without Warp SaaS.** Following the Input gateway example, the app owns the provider, model and credentials. This minimal gateway calls Anthropic directly; other providers can implement the same array contract. It does no metering or limiting:

```php
// app/Ai/AiGateway.php
namespace App\Ai;

use Illuminate\Support\Facades\Http;
use RuntimeException;

class AiGateway
{
    public function ask(array $request): array
    {
        $content = array_map(fn (array $file): array => [
            'type' => 'image',
            'source' => ['type' => 'base64', 'media_type' => $file['mime'], 'data' => base64_encode($file['contents'])],
        ], $request['files'] ?? []);
        if ($request['input'] !== '') {
            $content[] = ['type' => 'text', 'text' => $request['input']];
        }
        $response = Http::timeout(90)
            ->withHeaders(['x-api-key' => config('services.anthropic.key'), 'anthropic-version' => '2023-06-01'])
            ->post('https://api.anthropic.com/v1/messages', [
                'model' => config('services.anthropic.models.'.$request['tier']),
                'max_tokens' => $request['max_output_tokens'],
                'system' => $request['instructions'],
                'output_config' => ['format' => ['type' => 'json_schema', 'schema' => $request['schema']]],
                'messages' => [['role' => 'user', 'content' => $content]],
            ])->throw();
        $text = collect($response->json('content'))->firstWhere('type', 'text')['text'] ?? '';
        $data = json_decode($text, true);

        return is_array($data) ? ['data' => $data] : throw new RuntimeException('No answer.');
    }
}

// AppServiceProvider::register():
$this->app->singleton('warp.ai', \App\Ai\AiGateway::class);
```

Configure your key and `services.anthropic.models.fast` / `.smart` in the app. Markup itself never reads that configuration. A gateway exception may expose `userMessage(): string` for a safe message to the user.

**Your own model.** Implement `MarkupAssistant` (photos) and, if it can read title blocks, `ReadsTitleBlocks`:

```php
use Qalainau\FilamentWarpMarkup\Ai\MarkupAssistant;
use Qalainau\FilamentWarpMarkup\Ai\ReadsTitleBlocks;

class OurVisionModel implements MarkupAssistant, ReadsTitleBlocks
{
    public function suggestFinding(string $image, string $mime, array $templates, string $locale): array
    {
        // $templates: [['key' => 'peeling', 'label' => 'Wallpaper peeling', 'group' => 'Finishes'], …]
        return ['template' => 'peeling', 'title' => 'Wallpaper peeling by the window', 'note' => null];
    }

    public function readTitleBlock(string $image, string $mime): array
    {
        return ['number' => 'A-101', 'title' => '1F floor plan', 'revision' => 'C'];
    }
}

->assistant(new OurVisionModel)
```

Return `null` for anything the model is not sure about, and throw a `RuntimeException` with a message for the user when the model cannot be reached. Without `ReadsTitleBlocks`, the title block button is not shown.

## Export and the findings report

**Export** offers:

- **Findings report** — a cover with counts per status, each page that has findings with the numbered pins drawn on it, and a table of the findings: a crop of the drawing around each one, title, details, the latest comments, status, assignee, due date and photos. It respects the status filter of the panel.
- **Marked-up PDF** — your original PDF with the markups drawn on top of every page. The drawing itself stays vector (its text can still be searched); the markups are added as a picture over each page, so their text (notes, stamps) cannot be searched or copied in the PDF. Image drawings become a PDF page.
- **This page as an image** — a PNG of the page with its markups.
- **Findings (CSV)** — one row per finding: number, title, status, assignee, due date, page, area, the rows of `findingDetails()`, the number of comments, dates and a link to the finding. UTF-8 with a BOM, so Excel opens it with the right characters; values that look like formulas are escaped.
- **Findings (BCF)** — a BCF 2.1 file (`.bcfzip`) with one topic per finding (title, status, assignee, due date, details and comments) for BIM tools such as Revit, Archicad, Solibri or BIMcollab. Topics keep the same GUID when you export again. Needs the PHP `zip` extension.
- **Quantities (CSV)** — see [Quantities](#quantities).

The CSV and BCF exports follow the status filter of the panel.

The two exports are made in the browser. The report is a page of your app: without anything else it opens in a new tab ready to print or save as PDF. With [`spatie/browsershot`](https://github.com/spatie/browsershot) installed (Node and Chrome on the server), the server makes the PDF and it downloads directly:

```bash
composer require spatie/browsershot
```

```php
->report(title: 'Punch list')
->modifyBrowsershotUsing(fn (Browsershot $browsershot) => $browsershot
    ->setNodeBinary('/usr/bin/node')
    ->setChromePath('/usr/bin/chromium'))

->report(browsershot: false)   // always use the printable page
->report(false)                // no report
```

If Chrome fails, the person gets a link to the printable page instead of an error. For Japanese, Chinese or Korean text in server PDFs, install a CJK font on the server (for example `apt install fonts-noto-cjk`). `MarkupImage` (pictures with the marks drawn in) finds and uses the same font, so one install covers both.

The report page is opened through a signed link that expires after an hour; its contents are prepared with the permissions of the person who asked for it.

### Editable PDF annotations

Opt in to export markups as PDF comments that recipients can move, delete, edit and reply to in Acrobat, Bluebeam or macOS Preview. The existing flattened **Marked-up PDF** export remains available. The additional export is available for PDF revisions only.

```php
Markup::make('drawing')->pdfAnnotations()
```

| Markup | PDF annotation |
| --- | --- |
| Rectangle, cloud | Square (cloud border effect for clouds) |
| Ellipse, count | Circle |
| Line, arrow, dimension | Line (arrow or dimension endings) |
| Polyline, angle | PolyLine |
| Area, zone | Polygon |
| Freehand ink | Ink |
| Highlight, selected text highlight | Highlight |
| Underline, strikeout | Underline, StrikeOut |
| Text, callout | FreeText |
| Text stamp | Stamp |
| Finding pin | Text sticky note, including finding number, title and status |
| Drawing link | Dashed Square with the destination name |
| Image stamp, unsupported shapes | Flattened image overlay |

Text, callout, stamp and pin appearances use images; their text is also stored in the annotation contents so it can be read in the comments list. Links to other drawings become rectangles. Image stamps remain flattened overlays. A page containing redaction is rasterized in full and has no editable annotations, preserving the removal of underlying text. Edits made in the exported PDF do not return to Warp Markup. Hidden shapes and layers are excluded, except redactions, which always apply.

### Redaction

Black out personal details, amounts or names before sending a drawing or contract outside your organization:

```php
use Qalainau\FilamentWarpMarkup\Support\Shapes;

$markup->tools([...Shapes::TOOLS, 'redact']);
```

Drag a rectangle over what you want to hide. Redactions are always solid black. In the exported marked-up PDF, each page containing a redaction becomes a picture with all its markups baked in. Text on that entire page can no longer be searched, selected or copied. Pages without redactions keep the usual PDF content and markup overlay.

**The original PDF file is unchanged. The workspace, shared links and report pages only draw black boxes over the original PDF, so send the exported PDF when sharing redacted content outside your organization.** Picture pages can make the file larger. When any page has a redaction, bookmarks, document information (Title, Author, Subject, Keywords, Creator and Producer) and forms from the original document are omitted from the export.

## Summary

**Export → Summary** shows, for the drawing or for all drawings of the workspace:

- the number of findings, open, overdue and resolved;
- the open findings week by week for the last 12 weeks, with the new and the resolved ones (from the findings' history);
- tables by status, assignee, area and drawing, with the open, overdue and total count of each, and a bar.

Count by your own fields too:

```php
->summaryGroups(['category' => 'Category', 'trade' => 'Trade'])
```

Enums show their label. Next to each assignee, **Show in list** opens the list of findings filtered to that person (also for Unassigned), and **Make a link to their findings…** makes a [portal link](#portal-links-for-subcontractors) for them. The Unassigned row has no link, as there is no one to send it to. The dates of the weekly chart follow the app's locale. The summary counts the findings on the current revision of each drawing that the user can see — the same findings as the list. Turn it off with `->summary(false)`.

## Sign-off at handover

At handover the owner, the client or the site manager confirms the findings in writing. Turn it on:

```php
->signOff()
->signOff(statement: 'I have inspected the unit and accept it with the findings listed.')
```

**Export → Sign off** shows the statement, asks for the name and company or role, an optional note, and a signature drawn with a finger, a pen or the mouse. The signature is saved as a PNG on your disk (`<directory>/signatures`), together with the statement as it was, the revision, and the number of findings in each status at that moment. The findings report of that revision ends with the sign-offs. People who can manage drawings can delete a sign-off; deleting the drawing deletes its signatures.

Sign-offs are stored in `warp_markup_signoffs`. Anyone who can comment can sign.

## Share links for people without an account

Subcontractors and suppliers rarely have an account in your app. Turn on share links:

```php
->shareLinks()
```

Select findings in the list (**Select**), press **Share link** and enter who you share with (“Smith Plumbing”), how long the link works (7, 30 or 90 days), which status **Fixed** sets (or none) and whether they may send photos. The link is shown once — copy it and send it by email or chat; only a hash of it is stored.

Whoever opens the link sees just those findings, on a page that works on a phone: a crop of the drawing around each pin, the title, status, due date, the rows of `findingDetails()` and the latest comments. They can reply with a comment and photos, and tick **Fixed**. In your workspace the reply appears in the finding's history under the name you entered, and `FindingCommented` and `FindingStatusChanged` are dispatched as usual.

**Export → Share links** lists the links of the workspace with when each was last opened, and revokes them. Revoked and expired links answer 404. The title and details of the findings are copied when the link is made; the status and comments are always current. Only people who may edit in the workspace can create share links.

### Portal links for subcontractors

A share link shows the findings you selected. A **portal** shows everything assigned to one person or company — and keeps up: findings assigned to them later appear on the same link, findings given to someone else disappear from it. Send one link to each subcontractor at the start of the job.

It needs `assignee()` (the assignee can be a user, a company or any model). Make one with **Share link → Everything assigned to one person or company**, or from the [summary](#summary) with **Make a link to their findings…** next to their name. The page first shows the findings still to do; **All** shows the resolved ones too.

The list is updated when findings are created, edited or changed together in the workspace. When you assign findings elsewhere (a Filament resource, an import), call:

```php
app(\Qalainau\FilamentWarpMarkup\Domain\Shares::class)->syncPortals($markup, $finding);
```

A finding that is reassigned elsewhere is hidden from the old portal right away, even without the call.

## Linking to a finding

Opening a finding adds `?finding=<key>` to the URL, so the address can be shared. Opening such a link selects that drawing, revision and page and opens the finding. Link to a finding from a table:

```php
Action::make('locate')
    ->label('Show on drawing')
    ->url(fn (Defect $record) => ProjectResource::getUrl('drawings', ['record' => $record->project_id]).'?finding='.$record->getKey()),
```

## Notifications and events

```php
->notifications()
```

sends [Filament database notifications](https://filamentphp.com/docs/5.x/notifications/database-notifications) to the assignee when someone else assigns a finding to them, comments on it or changes its status. The notification links to the finding (`findingUrl()` changes the link). The panel needs `->databaseNotifications()` and the `notifications` table.

For anything else, listen to the events: `FindingCreated` (finding and its pin), `FindingStatusChanged` (finding, `from`, `to`) `FindingCommented` (finding and the comment), and `FindingMentioned` (finding, comment activity, and a collection of unique verified user models, including self mentions). All event classes are in `Qalainau\FilamentWarpMarkup\Events`.

## The daily digest

Each morning, send every assignee one message with their findings that are overdue or due today. Register the finding model in a service provider and schedule the command:

```php
use Qalainau\FilamentWarpMarkup\FindingsDigest;

FindingsDigest::model(Defect::class)
    ->assignee('assignee')
    ->due('due_on')
    ->statuses('status', resolved: [FindingStatus::Fixed, FindingStatus::Verified]) // the default
    ->url(fn (Defect $defect) => ProjectResource::getUrl('drawings', ['record' => $defect->project_id]).'?finding='.$defect->getKey())
    ->daysAhead(2)              // also findings due in the next 2 days (default 0)
    ->via(['mail', 'database']); // the default; 'database' shows it in Filament's bell
```

```php
// routes/console.php
Schedule::command('warp-markup:digest')->weekdays()->at('07:30');
```

`php artisan warp-markup:digest --dry-run` lists who would get a digest and how many findings, without sending. The command runs outside any panel, so it does not use the workspace's settings — set the assignee, due date and statuses here. `modifyQueryUsing(fn (Builder $query) => ...)` narrows the findings (one tenant, active projects). The assignee model must be notifiable.

If one person's notification cannot be sent, the error is reported to your error log and the others still get theirs.

## The form field

For a single picture that belongs to one record — a vehicle diagram at check-in, a product photo, a floor plan of one room — use `MarkupField`. The shapes are stored as JSON in a column of the record, and numbered pins get a note each:

```php
use Qalainau\FilamentWarpMarkup\Forms\MarkupField;
use Qalainau\FilamentWarpMarkup\Infolists\MarkupEntry;

MarkupField::make('damage')
    ->image(asset('images/vehicle.svg'))           // or fn (VehicleCheck $record) => $record->photo_url
    ->tools(['pin', 'ellipse', 'arrow', 'ink'])    // default: pin, rect, ellipse, cloud, arrow, pen, text
    ->height('26rem')                              // default: follows the image's aspect ratio
    ->notes()                                      // the numbered notes under the picture (default on)
    ->pinTypes('vehicle');                         // optional: pick S (scratch), D (dent)… from a pin list

MarkupEntry::make('damage')->image(asset('images/vehicle.svg'));   // read-only, in infolists
```

```php
protected function casts(): array
{
    return ['damage' => 'array'];
}
```

Shapes are checked on the server before they are saved; unknown types and broken coordinates are dropped. The image can be PNG, JPEG, WebP or SVG.

### Drawing on a page of a PDF

An inspection checklist, a floor plan or a delivery note often arrives as a PDF. `pdf()` lets people mark places on its pages right in the form, without making a drawing record first. Use it on `MarkupField` to draw, and on `MarkupEntry` to show the marks read-only:

```php
use Qalainau\FilamentWarpMarkup\Forms\MarkupField;
use Qalainau\FilamentWarpMarkup\Infolists\MarkupEntry;

MarkupField::make('pdf_marks')
    ->pdf(asset('samples/inspection.pdf'))
    ->tools(['rect', 'pin']);

MarkupEntry::make('pdf_marks')
    ->pdf(fn (Inspection $record): string => $record->checklistUrl());
```

| Argument | What it does |
| --- | --- |
| `url` | The PDF to draw on: a string, a closure (it receives the usual Filament arguments such as `$record` and `$get`), or `null` to fall back to `image()`. |

When the PDF has more than one page, **Previous page** and **Next page** buttons appear above it with "2 / 5". Each page keeps its own shapes; switching pages does not lose what was drawn. A one-page PDF shows no page buttons.

The value is one JSON array with the marks of all pages. Each shape has two extra keys:

- `page`: the page number, starting at 1.
- `sheet`: the page size `[width, height]` in PDF points (rounded to two decimals).

Coordinates are in PDF points from the top-left corner of the page. To get fractions of the page, divide by the size: `x / sheet[0]`, `y / sheet[1]`. The server drops shapes with a missing or broken `page` or `sheet` before saving. Fields that draw on an image are unchanged and get no `page` or `sheet`.

Notes:

- If both are set, `imageFrom()` wins over `pdf()`, and `pdf()` wins over `image()`.
- The PDF is drawn in the browser with pdf.js, so the URL must be on the same site or served with CORS. If it cannot be loaded, the field says *The PDF could not be opened.* and the saved value is kept.
- `MarkupImage::render()` (the server-side picture for exports) works with images only, not PDFs.
- Other Warp plugins use this field when it is there: Warp Documents uses it to pin a review comment to a rectangle in a PDF.

### Drawing on a photo of the same form

A site photo with an arrow at the crack: let people draw on the picture they have just uploaded, without saving first. `imageFrom()` names a `FileUpload` of the same form, and the field draws on its first image:

```php
use Filament\Forms\Components\FileUpload;

FileUpload::make('photos')->image()->multiple()->directory('inspections'),

MarkupField::make('photo_marks')->imageFrom('photos')->tools(['arrow', 'ellipse', 'pin']),
```

- While the upload field is empty, the drawing field says *Add a photo first. Then you can draw on it here.* and shows no tools.
- When a photo is uploaded, replaced or removed, the field follows. Marks that were already drawn stay where they were on the picture (the coordinates are pixels of the image).
- The upload field can be anywhere in the same form — in another section or tab too.
- The photo is read from the upload field's disk; with `visibility('private')` a temporary URL is used. A file that the browser cannot show as an image (a PDF) gives no picture.
- On a form with a record, the field draws only on a photo the record has in that upload field, or on one directly in the upload field's `directory()` that has a generated name, because the value of a field can be changed in the browser. **Inside a repeater or builder, only the second one counts**: a row saved to a JSON column can hold values that no field has checked. Allow other photos with `allowImagePathsUsing()`, for example rows with photos your import stored: `->allowImagePathsUsing(fn (string $path, ?Model $record): bool => ImportedPhoto::query()->whereBelongsTo($record)->where('path', $path)->exists())`. Return `true` only for a photo this person may see. If the upload field has `preventFilePathTampering()`, that field alone decides.
- Outside of rows, do not give the upload field the same name as a text field that takes its place under a condition, and do not let a `KeyValue` or a text field write into its column: what someone types there then counts as the record's photo.
- `imageFrom()` wins over `image()`. To show the marks later, give `MarkupEntry` the same picture: `MarkupEntry::make('photo_marks')->image(fn ($record) => Storage::url($record->photos[0]))`.

### Offline, with Warp Offline

With [Warp Offline](https://warpui.com/offline) installed, the same field works in its offline form — on a photo taken without a signal too. A field with `imageFrom()` or a fixed `image('…')` URL can be drawn on offline; one whose picture is decided for each record by a closure is read-only there. Nothing has to be configured.

### In a screen that is not a Livewire form

`embed()` returns the field's HTML for an Alpine screen that keeps the form's values itself (this is how Warp Offline shows the field). Every argument is a JavaScript expression:

```php
{!! $field->embed(state: 'form.state.damage', image: 'photoUrl(form)', readOnly: 'form.locked') !!}
```

`state` is read and written (an array of shapes); `image` and `readOnly` are read once when the field starts, so re-create the element when they change. The button that edits a pin list is left out. **Run what comes back through `MarkupField::cleanShapes()` before saving it** — in a Livewire form the field does that itself.

With `pinTypes()`, a pin can show a symbol from a [pin list](#pin-symbols-a-pin-list) instead of its number; the name of the row fills the note, and you can write over it. `canManagePinTypes()` works here too (default: whenever the field is not disabled). The symbol is saved in the shape (`data.code`), so `MarkupEntry` shows it without the list.

### Getting a picture with the marks (for prints, emails, thumbnails)

The field draws its marks in the browser, on top of the photo; the photo file itself is not changed. When you need one picture with the marks in it — a service report printed with [Warp Print](https://warpui.com/print), an email to the customer, a thumbnail in a table — `MarkupImage` draws the saved shapes into the photo on the server, with PHP's GD:

```php
use Qalainau\FilamentWarpMarkup\MarkupImage;

// The photo's bytes and the field's value → the picture's bytes (JPEG by default)
$jpeg = MarkupImage::render(Storage::disk('public')->get($check->photo), $check->damage);

// The same, read from a disk
$jpeg = MarkupImage::fromDisk('public', $check->photo, $check->damage);

// As a data URI, for an <img src="…"> in an email or Warp Print's Field::image()
$src = MarkupImage::dataUri(Storage::disk('public')->get($check->photo), $check->damage, ['maxWidth' => 1600]);
```

In a [Warp Print](https://warpui.com/print) source, give `Field::image()` the data URI as its state:

```php
use Qalainau\FilamentWarpPrint\Sources\Field;

Field::image('damage_photo')
    ->label('Photo with the damage marked')
    ->state(fn (VehicleCheck $record): ?string => $record->photo
        ? MarkupImage::dataUri(Storage::disk('public')->get($record->photo), $record->damage, ['maxWidth' => 1600])
        : null),
```

| Method | Returns |
| --- | --- |
| `MarkupImage::render(string $contents, mixed $shapes, array $options = [])` | The picture's bytes. `$contents` is the photo (PNG, JPEG, WebP or GIF); `$shapes` is what `MarkupField` saved (an array, or `null`). |
| `MarkupImage::dataUri(string $contents, mixed $shapes, array $options = [])` | The same picture as `data:image/jpeg;base64,…` (or `png`, `webp`). |
| `MarkupImage::fromDisk(string $disk, string $path, mixed $shapes, array $options = [])` | `render()` for a file on a Laravel disk. |
| `MarkupImage::defaultFont(?string $path)` | Sets the main font for the whole app (see "Text in other languages" below). `null` goes back to the bundled font. |
| `MarkupImage::fallbackFonts(?array $paths)` | Sets the fonts for the letters the main font does not have, for the whole app. `null` (the default) finds CJK fonts installed on the server; `[]` uses none. |

| Option | Default | What it does |
| --- | --- | --- |
| `format` | `'jpeg'` | `'jpeg'`, `'png'` or `'webp'` (WebP needs GD built with WebP). A transparent PNG is put on white for JPEG. |
| `quality` | `85` | JPEG and WebP quality, 0–100. |
| `maxWidth` | `null` | Makes a wider photo this many pixels wide before drawing. The marks stay on the same spot, and lines and text get thinner and smaller with the photo. A narrower photo is left as it is. Use it for prints (1600 is plenty for A4) and thumbnails. |
| `notes` | `false` | Also lists the pin notes under the picture, as the field does under the image: the pin's number (or symbol) in a circle and its note. Pins without a note are left out. |
| `font` | bundled Liberation Sans Bold | The main `.ttf`, `.otf` or `.ttc` file for the text, stamps, pin numbers and notes. |
| `fallbackFonts` | CJK fonts found on the server | Font files for the letters the main font does not have, tried in this order. `[]` uses none. |
| `maxPixels` | `40000000` | A larger photo (width × height) is refused before it is read. |

What it draws:

- Every shape the field can draw: pins (with their number, or the pin list symbol in `data.code`), rectangles, ellipses, clouds, arrows, lines, connected lines, pen strokes, highlights, text (with its background), stamps, dimensions, areas, rooms (zones, with their name), links and counts — with their colour, line width, fill and opacity, the same size as in the field. Pins are drawn on top, as on screen.
- Line widths and text sizes follow the photo's size, as in the field (× the longest side ÷ 1000). A pin is as big as on screen when the photo is shown 1000 pixels wide.
- The shapes go through `MarkupField::cleanShapes()` first, so a value with broken coordinates or unknown types does not stop the picture; those shapes are skipped. Image stamps are never drawn (the field drops them, see 1.3.1).
- Dimensions and areas are drawn without a number: the form field has no scale.

Things to know:

- **GD is required** (`ext-gd`; most PHP builds have it). Without it, and for files GD cannot read (SVG, PDF), `Qalainau\FilamentWarpMarkup\Exceptions\MarkupImageException` is thrown with a sentence that says what is wrong. An SVG drawing in the field cannot be turned into a picture this way.
- **Phone photos.** Phones often save a photo sideways with an EXIF "orientation" tag, and the browser turns it when showing it — so the marks' coordinates are for the turned photo. GD does not read the tag, so `MarkupImage` turns JPEG photos itself before drawing. This needs PHP's `exif` extension; without it the photo is not turned, and the marks of a sideways photo land in the wrong place. Check `function_exists('exif_read_data')` on your server if you take photos with phones.
- **Memory.** Drawing needs about 10 bytes per pixel of the photo (a 4000 × 3000 phone photo: about 130 MB). A photo over `maxPixels`, or one that would go over PHP's `memory_limit`, is refused with an exception instead of stopping PHP. It takes about 0.2 seconds for a 12-megapixel photo; cache the result (for example, keyed by a hash of the photo's path and the shapes) when the same picture is shown often.
- **Text in other languages.** Each letter is drawn with the first font that has it: the main font (`font`, or `MarkupImage::defaultFont()`), then the bundled font, then the fallback fonts. The bundled font (Liberation Sans Bold, SIL Open Font License 1.1, in `resources/fonts` with its license) has Latin, Greek and Cyrillic letters only. For Japanese, Chinese and Korean, install Noto Sans CJK on the server — it has all three — and nothing else is needed: `MarkupImage` finds it.

  ```bash
  sudo apt install fonts-noto-cjk        # Debian, Ubuntu (also: apk add font-noto-cjk, dnf install google-noto-sans-cjk-fonts)
  ```

  It looks in the usual places of Debian, Ubuntu, Alpine, Fedora, macOS and Windows. A font somewhere else, or one you ship with your app, is passed in a service provider:

  ```php
  MarkupImage::fallbackFonts([resource_path('fonts/NotoSansCJKjp-Bold.otf')]);
  MarkupImage::defaultFont(resource_path('fonts/NotoSansJP-Bold.ttf')); // or make it the main font: its Latin letters are used too
  ```

  When a letter is in none of the fonts, it is drawn as a box and a warning is written to the Laravel log with the letters and how to fix it — check the log once after the first pictures with notes in a new language.

  What PHP's GD can read: `.ttf` and `.otf` files, and `.ttc` collections, of which only the first font is used (Noto Sans CJK's first font is the Japanese one; it draws Chinese characters in their Japanese shapes — for Chinese, pass `NotoSansCJKsc-Bold.otf` or `NotoSansCJKtc-Bold.otf`). Fonts without a Windows Unicode character map, such as Hiragino Sans on macOS, cannot be read; they are skipped with a warning in the log. A variable font (for example `NotoSansJP[wght].ttf` from Google Fonts) is drawn at its default weight, which is often Thin; a warning says so. Use a static font such as the Bold one.

## Who can do what

```php
->canEdit(fn () => auth()->user()->can('markup'))         // draw and create findings; false = view only
->canManageDrawings(fn () => auth()->user()->isAdmin())   // upload, rename and delete drawings and revisions (default: canEdit)
```

If the findings model has a policy, `create`, `update`, `delete` and `view` are respected: the Finding tool, the status buttons, Edit, Delete and the comment box follow them.

### Restricting pages per role

When your app has roles — some people may not open the drawings at all, others may only look — decide it on the page you made from `MarkupPage`. Markup has no plugin class, so you override two static methods on your page:

```php
use App\Models\User;
use Qalainau\FilamentWarpMarkup\Pages\MarkupPage;

class Drawings extends MarkupPage
{
    // Who may open the page (menu item, URL and every Livewire call)
    public static function canAccess(): bool
    {
        $user = auth()->user();

        return parent::canAccess() && $user instanceof User && $user->canOpen(static::class);
    }

    // false = view only: the drawings, findings, comments and reports can be read, nothing can be changed
    public static function canWrite(): bool
    {
        $user = auth()->user();

        return $user instanceof User && ! $user->isReadOnlyOn(static::class);
    }
}
```

- **`canAccess()` false:** the page is left out of the navigation, its URL answers 403, and Filament checks it again on every Livewire request, so a page that was already open stops working too.
- **`canWrite()` false (view only):** the page opens, but these are hidden and refused (403 when called directly): drawing and saving shapes, bulk-deleting markups, renaming a sheet and setting its scale, creating, editing, deleting and bulk-editing findings, changing a status, comments and photo markup, sign-off (the past sign-offs stay visible), uploading, renaming and deleting drawings and revisions, the pin list, share links (creating, listing and revoking), starting, recording, completing and deleting checklist inspections, and the AI suggestions.
- **Still allowed when view only:** opening drawings, revisions and pages, the findings list and details, the markups list and its CSV export, the summary, the findings report (PDF or print page), CSV and BCF export, the inspection CSV, the list of sign-offs, and the share-link page itself for the people it was sent to.
- **It only narrows.** `canWrite()` is combined with `canEdit()`, `canManageDrawings()`, `comments()`, `canManagePinTypes()` and your policy with "and": returning `true` never lets someone do what those rules refuse.
- Return `false` for people who are not signed in, as the example does.
- A page that uses the `InteractsWithMarkup` trait directly (for example a resource page) keeps its own rules; add `use Qalainau\FilamentWarpMarkup\Access\ChecksPageAccess;` to it and override `canWrite()` the same way to make it view only.

## Multi-tenancy

Building a SaaS where each customer (a team, a company, a site office) must only see its own drawings? Warp Markup follows Filament's [tenancy](https://filamentphp.com/docs/5.x/users/tenancy). On a panel with `->tenant(...)`, every team gets its own drawings and findings, and nothing else is needed in the workspace.

**1. The panel.** Set up tenancy as usual:

```php
use App\Models\Team;

public function panel(Panel $panel): Panel
{
    return $panel
        ->id('app')
        ->path('app')
        ->tenant(Team::class, slugAttribute: 'slug')   // URLs like /app/acme/drawings
        ->pages([Drawings::class])
        // ...
}
```

The user model implements `HasTenants` (`getTenants()` and `canAccessTenant()`), as described in Filament's docs. Filament then checks that the user belongs to the team in the URL before the page opens.

**2. The findings model.** Give it a relationship to the team. By default the name is the one of the panel's ownership relationship: `team` for a `Team` tenant.

```php
class Defect extends Model
{
    use HasMarkup;

    public function team(): BelongsTo
    {
        return $this->belongsTo(Team::class);
    }
}
```

```php
Schema::table('defects', function (Blueprint $table) {
    $table->foreignId('team_id')->constrained()->cascadeOnDelete();
});
```

**3. The page.** Nothing changes — the same `markup()` works on panels with and without tenancy.

**What is kept apart per team**

| | |
| --- | --- |
| Drawings, revisions, pages and markups | Only the current team's drawings are listed and can be opened. New drawings belong to the current team (the `tenant_type` / `tenant_id` columns of `warp_markup_drawings`, already in the migration; they are text columns, so tenants with integer, UUID or ULID keys all work). Revisions, pages and markups belong to their drawing. |
| Findings | New findings are given to the current team (`team_id` is filled in). The workspace, the findings panel, the report and `?finding=` links only show findings of the current team. |
| Comments, history and photos | They belong to a finding, so they are only shown with it. |
| Assignees | **Change together**, share links and portals offer only people who can open the current team (your user model's `canAccessTenant()`), and refuse an ID of anyone else — so nobody sees the names of another company's people or sends them a notification. On a large user table, narrow the query yourself: `->assignee('assignee', modifyQueryUsing: fn (Builder $query, ?Model $tenant) => $query->whereHas('teams', fn ($query) => $query->whereKey($tenant)))`. |
| Files | Drawings and photos are stored in a folder per team: `warp-markup/{team id}/drawings` and `warp-markup/{team id}/photos`. |
| Requests from the browser | Every drawing, revision, page and finding ID sent by the browser is checked against the current team. An ID of another team is treated like a deleted one: nothing is read or changed. |

**Your own columns are enough.** The workspace does not add a column to your findings table: it uses the relationship you already have.

- A `BelongsTo` (`team_id`) or a `MorphTo` relationship is filled in when a finding is created.
- A `BelongsToMany` relationship (a pivot table such as `defect_team`) is attached after the finding is created.
- If your findings model has no relationship with that name, findings are not filtered by team. They are still safe: a finding is only shown when its drawing belongs to the current team.

**A different relationship name.** If the relationship on the findings model has another name than the panel's (for example `company`, or `teams` for a pivot table), pass it:

```php
->scopeToTenant(relationship: 'teams')
```

If you name a relationship that does not exist, the workspace throws an error instead of silently showing every team's findings.

**Sharing across teams.** To use the same drawings and findings in every team (a library of standard details, for example), turn the scoping off:

```php
->scopeToTenant(false)
```

`scopeToTenant()` also takes a closure, for example `->scopeToTenant(fn (): bool => ! auth()->user()->is_admin)`.

**Good to know**

- **Select fields in your finding form are yours to scope.** If the form has an assignee `Select`, limit its options to the team's members, for example `->relationship('assignee', 'name', fn (Builder $query) => $query->whereHas('teams', fn ($query) => $query->whereKey(Filament::getTenant())))`.
- **Panels without tenancy see everything.** An admin panel without `->tenant()` lists the drawings of all teams. That is useful for support staff; do not register the page on such a panel if it should not.
- **Drawings created from code** belong to the current team when a team panel is open. Where there is no current team (a console command, a queued job, a seeder), pass it: `app(Revisions::class)->createDrawing(['name' => '1F floor plan', 'tenant' => $team], 's3', 'drawings/1f.pdf')`. Drawings without a team (`'tenant' => null`, or created on a panel without tenancy) do not show up on a team panel.
- **Existing files stay where they are.** Only files uploaded on a team panel go to the team's folder.
- **Filament resources for the findings model** apply the same scope on their own. Using both is fine.

**Adding tenancy to an app that already has drawings**

Drawings saved before you added `->tenant()` have no team, so a team panel does not show them. Give them to one team with:

```bash
php artisan warp:assign-tenant "App\Models\Team" 1 --dry-run   # count the rows per table, change nothing
php artisan warp:assign-tenant "App\Models\Team" 1
```

The first argument is the tenant model (or its morph alias), the second its key. The command moves **every** row without a tenant in `warp_markup_drawings`, `warp_markup_pin_types` and `warp_markup_shares` (and in the tables of the other Warp plugins you have installed) to that team, in one transaction; rows that already have a team are not touched. Revisions, pages, markups, inspections and sign-offs have no team of their own and stay with their drawing.

- **Your findings are yours to move.** The command only changes Warp's tables. Fill `team_id` of your findings model yourself, or the moved drawings show their pins without the findings behind them.
- **Pin types.** If the team already has pin types in the same list, the moved ones are added to that list; remove the rows you do not need with *Edit pin list*.
- **Files stay where they are**, in the folders they were uploaded to. Only new uploads go to the team's folder.
- **Afterwards, a panel without tenancy still lists them**, as it lists every team's drawings.

**Testing with tenancy**

In a test, sign in as a member and open the team's page by URL. Filament resolves the team from the URL, as it does for a real request:

```php
use Illuminate\Http\UploadedFile;
use Illuminate\Support\Facades\Storage;
use Qalainau\FilamentWarpMarkup\Domain\Revisions;

it('shows each team only its own drawings', function () {
    $alpha = Team::factory()->create(['slug' => 'alpha']);
    $bravo = Team::factory()->create(['slug' => 'bravo']);
    $user = User::factory()->hasAttached($alpha)->create();

    Storage::fake('local');
    $file = fn () => UploadedFile::fake()->image('plan.png', 800, 600)->store('drawings', 'local');

    app(Revisions::class)->createDrawing(['name' => 'Alpha plan', 'tenant' => $alpha], 'local', $file());
    app(Revisions::class)->createDrawing(['name' => 'Bravo plan', 'tenant' => $bravo], 'local', $file());

    $this->actingAs($user)
        ->get('/app/alpha/drawings')
        ->assertOk()
        ->assertSee('Alpha plan')
        ->assertDontSee('Bravo plan');

    // Not a member of Bravo: Filament answers 404 before the page opens
    $this->actingAs($user)->get('/app/bravo/drawings')->assertNotFound();
});
```

For Livewire tests of the page, set the panel and the team first: `Filament::setCurrentPanel('app')` and `Filament::setTenant($alpha, isQuiet: true)`. Check your findings through your own Filament resource (`assertCanSeeTableRecords()`) or your model.

Another team's IDs are **not an error**. Every drawing, revision, page and finding ID the browser sends is treated like a deleted one: the workspace answers that it is gone, nothing is read or changed, and no exception is thrown. So in a test, check that nothing changed, not for an exception or a 403/404:

| What | Result |
| --- | --- |
| Opening, saving markups on, renaming or deleting another team's drawing, revision or page | Nothing is read or changed. |
| Status, comments, edit or delete of another team's finding | Nothing changes; the edit and delete actions are hidden (`assertActionHidden('warpMarkupEditFinding', ['finding' => $id])`). |
| A `?finding=` link to another team's finding | Ignored: the page opens as without the link. |
| An assignee from another team | Not offered and not saved; no notification is sent. |
| A team the user does not belong to, in the URL | 404 from Filament. |

## Working together

- Drawing is saved per shape: two people can mark up the same page at once without overwriting each other.
- A save writes only what you changed. Recoloring a shape from a tab that was behind keeps the place a colleague moved it to, and the windows for a finding or a drawing and the page’s name and scale keep the fields you left alone. If you both changed the same thing, yours is not saved and a message says so. For shapes, the earlier states are kept in your app’s cache for 7 days.
- The workspace checks for other people's changes every 20 seconds (`->poll(10)`, or `->poll(0)` to turn it off): new findings, status changes, comments, markups and new revisions appear without reloading. Unsaved changes are never thrown away.
- If a drawing, page or finding was deleted by someone else, the workspace says so and shows what is left.

## On phones and tablets

The workspace works with fingers: one finger moves the drawing, two fingers zoom, a **long press drops a finding pin** where you hold. On narrow screens the tools move under the drawing and the findings panel slides in from the side. Photos can be taken with the camera directly from a comment.

## Using it from code

The domain services can be used outside the workspace, for example to import drawings:

```php
use Qalainau\FilamentWarpMarkup\Domain\Revisions;
use Qalainau\FilamentWarpMarkup\Domain\ShapeRepository;

$drawing = app(Revisions::class)->createDrawing(['name' => '1F floor plan', 'group' => 'Architectural', 'owner' => $project], 's3', 'drawings/1f.pdf');

app(Revisions::class)->addRevision($drawing, 's3', 'drawings/1f-rev-b.pdf', label: 'B', carry: Revisions::CARRY_OPEN);

// The keys are name, group, owner and tenant (owner and tenant are models). Other keys, such as owner_id, are refused.
// Without 'tenant', the drawing belongs to the current Filament tenant; pass 'tenant' => $team in commands, jobs and seeders.

// Place an existing record on a page (coordinates in PDF points or image pixels)
$sheet = $drawing->currentRevision->sheets()->where('page', 1)->first();
app(ShapeRepository::class)->placeFinding($sheet, ['key' => Str::random(20), 'type' => 'pin', 'geometry' => ['x' => 420, 'y' => 310]], $defect);
```

## Testing

Test the workspace with Livewire on your own page (`Drawings` in the [quick start](#quick-start)). Everything a person does in a modal is a Filament action on the page, so `mountAction()`, `fillForm()`, `callMountedAction()`, `callAction()` and `assertActionHidden()` work as usual. The other buttons (status, comments, the findings list) call Livewire methods; see the end of this section.

### The actions

| Action name | What it does | Arguments | Form fields |
| --- | --- | --- | --- |
| `warpMarkupCreateFinding` | Creates a finding and places its shape on a page | `sheet` (a `MarkupSheet` ID) and `shape` (`['key' => …, 'type' => 'pin', 'geometry' => ['x' => …, 'y' => …]]`), both required; optional `title`, `template` (a key of `findingTemplates()`), `inspection` and `item` (a checklist line the finding belongs to) | Your `findingSchema()`, and the template picker when there are templates |
| `warpMarkupEditFinding` | The edit form of a finding | `finding` (its key) | Your `findingSchema()` |
| `warpMarkupDeleteFinding` | Deletes a finding, after a confirmation | `finding` | — |
| `warpMarkupBulkEditFindings` | "Change together": status, assignee and due date of several findings | `findings` (a list of keys, at most 500) | `status`, `assignee` (with `assignee()`; `Markup::NO_ASSIGNEE` removes it), `due` and `clear_due` (with `due()`). Empty fields are not changed |
| `warpMarkupShareFindings` | Creates a [share link](#share-links-for-people-without-an-account) | `findings` (a list of keys); `assignee` (a user key) to start on a portal link | `name` (required), `days` (7, 30 or 90), `fixed` (a status value), `photos`; with `assignee()` also `scope` (`'selected'` or `'assignee'`) and `assignee` |
| `warpMarkupCreateDrawing` | Uploads a new drawing | — | `file` (required), `name` (required), `group`, `label` (the revision name) |
| `warpMarkupEditDrawing` | Renames a drawing, changes its group or order | `drawing` (its ID) | `name` (required), `group`, `sort` |
| `warpMarkupDeleteDrawing` | Deletes a drawing with its revisions, after a confirmation | `drawing` | — |
| `warpMarkupCreateRevision` | Uploads a new revision of a drawing | `drawing` | `file` (required), `label`, `note`, `carry` (`Revisions::CARRY_OPEN`, `CARRY_ALL` or `CARRY_NONE`; default open) |
| `warpMarkupDeleteRevision` | Removes the latest revision, after a confirmation | `drawing` | — |
| `warpMarkupUploadDrawings` | [Uploads a drawing set](#uploading-a-whole-drawing-set) | — | `files` (required, up to 100), `group`, `carry` |
| `warpMarkupPinTypes` | Edits the [pin list](#pin-symbols-a-pin-list) (only with `pinTypes()`) | — | `types`: rows of `['id' => null, 'code' => 'E1', 'name' => 'Outlet']` |

Good to know:

- Test on your `MarkupPage`. `assertHasNoFormErrors()` after an action that has closed reads the page's own schema, so in a plain Livewire component (with `InteractsWithMarkup` and no form of its own) leave it out and check the database instead.
- In a test, a `file` or `files` field takes `UploadedFile::fake()->image('plan.png', 800, 600)`. Use an image: a PDF has no pages until a browser opens it and counts them.
- `shape.key` is 6 to 64 letters, digits, `-` or `_`. Use a new key, or the key of a shape already drawn on that page without a finding (it becomes the finding's shape). The coordinates are image pixels (or PDF points).
- An action that the person may not use is hidden: `assertActionHidden('warpMarkupCreateFinding')` when `canEdit()` is false or the policy refuses `create`; the drawing and revision actions follow `canManageDrawings()`; `warpMarkupShareFindings` needs `shareLinks()`.
- A finding or drawing that is gone (deleted, or of another team) is not an error: the edit and delete actions are hidden, and the other actions change nothing.
- A refused status change in the edit form or in "Change together" saves nothing. The edit form shows your message as a notification (`assertNotified('…')`); "Change together" skips that finding and counts it.
- What a person may do with a finding is in `warpMarkupFinding()` (see [the Livewire methods](#the-other-buttons-livewire-methods)): `canEdit`, `canDelete` and `canComment` follow your policy, `statusLock` is the reason from `statusLocked()`. Check them instead of pressing the buttons; the example below does.

### A full example

```php
use App\Filament\Pages\Drawings;
use App\Models\Defect;
use App\Models\User;
use Illuminate\Http\UploadedFile;
use Illuminate\Support\Facades\Storage;
use Livewire\Livewire;
use Qalainau\FilamentWarpMarkup\Domain\Revisions;
use Qalainau\FilamentWarpMarkup\Domain\ShapeRepository;
use Qalainau\FilamentWarpMarkup\Enums\FindingStatus;
use Qalainau\FilamentWarpMarkup\Models\MarkupDrawing;

beforeEach(function () {
    $this->actingAs(User::factory()->create());
    Storage::fake('local');
});

it('uploads a drawing and adds a revision', function () {
    Livewire::test(Drawings::class)
        ->callAction('warpMarkupCreateDrawing', [
            'file' => UploadedFile::fake()->image('1f.png', 800, 600),
            'name' => '1F floor plan',
        ])
        ->assertHasNoFormErrors();

    $drawing = MarkupDrawing::sole();

    Livewire::test(Drawings::class)
        ->callAction('warpMarkupCreateRevision', [
            'file' => UploadedFile::fake()->image('1f-b.png', 800, 600),
            'label' => 'B',
            'carry' => Revisions::CARRY_OPEN,
        ], arguments: ['drawing' => $drawing->id])
        ->assertHasNoFormErrors();

    expect($drawing->refresh()->currentRevision->label)->toBe('B');
});

it('creates, edits and deletes a finding', function () {
    $path = UploadedFile::fake()->image('plan.png', 800, 600)->store('drawings', 'local');
    $drawing = app(Revisions::class)->createDrawing(['name' => '1F plan'], 'local', $path, 'plan.png');
    $sheet = $drawing->currentRevision->sheets()->first();

    Livewire::test(Drawings::class)
        ->mountAction('warpMarkupCreateFinding', [
            'sheet' => $sheet->id,
            'shape' => ['key' => 'pin0000001', 'type' => 'pin', 'geometry' => ['x' => 120, 'y' => 80]],
        ])
        ->fillForm(['title' => 'Crack above the window'])
        ->callMountedAction()
        ->assertHasNoFormErrors();

    $defect = Defect::sole();
    expect($defect->status)->toBe(FindingStatus::Open)->and($defect->getMarkupNumber())->toBe(1);

    Livewire::test(Drawings::class)
        ->mountAction('warpMarkupEditFinding', ['finding' => $defect->id])
        ->fillForm(['title' => 'Crack above the left window'])
        ->callMountedAction();

    Livewire::test(Drawings::class)
        ->mountAction('warpMarkupBulkEditFindings', ['findings' => [(string) $defect->id]])
        ->fillForm(['status' => 'in_progress'])
        ->callMountedAction();

    expect($defect->refresh())->title->toBe('Crack above the left window')->status->toBe(FindingStatus::InProgress);

    Livewire::test(Drawings::class)->callAction('warpMarkupDeleteFinding', arguments: ['finding' => $defect->id]);

    expect(Defect::count())->toBe(0);
});
```

To start with findings that are already on a drawing, create the record and place it: `app(ShapeRepository::class)->placeFinding($sheet, ['key' => 'pin0000002', 'type' => 'pin', 'geometry' => ['x' => 10, 'y' => 10]], $defect)` (see [Using it from code](#using-it-from-code)).

### Testing drawings of one record, locks and permissions

A resource page ([Drawings of one record](#drawings-of-one-record-a-project-a-building-a-product)) is tested with its record: `Livewire::test(ProjectDrawings::class, ['record' => $project->getKey()])`. Make the drawings of a project with `'owner' => $project`:

```php
use App\Filament\Resources\Projects\Pages\ProjectDrawings;
use App\Models\Defect;
use App\Models\Project;
use App\Models\User;
use Illuminate\Http\UploadedFile;
use Illuminate\Support\Facades\Storage;
use Illuminate\Support\Str;
use Livewire\Livewire;
use Qalainau\FilamentWarpMarkup\Domain\Revisions;
use Qalainau\FilamentWarpMarkup\Domain\ShapeRepository;

beforeEach(function () {
    $this->actingAs(User::factory()->create(['is_manager' => false]));
    Storage::fake('local');
    [$this->harbor, $this->school] = Project::factory()->count(2)->create();
});

function placedDefect(Project $project, array $attributes = []): Defect
{
    $path = UploadedFile::fake()->image('plan.png', 800, 600)->store('drawings', 'local');
    $drawing = app(Revisions::class)->createDrawing(['name' => "{$project->name} 1F", 'owner' => $project], 'local', $path, 'plan.png');
    $defect = Defect::factory()->for($project)->create($attributes);
    app(ShapeRepository::class)->placeFinding($drawing->currentRevision->sheets()->first(), ['key' => Str::random(20), 'type' => 'pin', 'geometry' => ['x' => 10, 'y' => 10]], $defect);

    return $defect;
}

it('keeps the drawings and findings of each project apart', function () {
    $defect = placedDefect($this->school);
    $page = Livewire::test(ProjectDrawings::class, ['record' => $this->harbor->getKey()])->instance();

    expect($page->warpMarkupDrawings())->toBe([])   // the school's drawing is not listed
        ->and($page->warpMarkupFinding($defect->id))->toBe(['gone' => true])
        ->and($page->warpMarkupSetStatus($defect->id, 'fixed'))->toBe(['gone' => true]);
});

it('locks the status while waiting for the client, and only managers delete', function () {
    // The page has ->statusLocked(fn (Defect $defect): ?string => $defect->awaiting_inspection ? 'Waiting for the client inspection' : null),
    // and DefectPolicy::delete() returns $user->is_manager.
    $defect = placedDefect($this->harbor, ['awaiting_inspection' => true]);
    $page = Livewire::test(ProjectDrawings::class, ['record' => $this->harbor->getKey()]);

    expect($page->instance()->warpMarkupFinding($defect->id)['finding'])
        ->statusLock->toBe('Waiting for the client inspection')
        ->canEdit->toBeTrue()
        ->canDelete->toBeFalse()
        ->and($page->instance()->warpMarkupSetStatus($defect->id, 'fixed')['blocked'])->toBe('Waiting for the client inspection');

    $page->assertActionHidden('warpMarkupDeleteFinding', ['finding' => $defect->id]);
});
```

### The other buttons (Livewire methods)

Call them on the component: `Livewire::test(Drawings::class)->instance()->warpMarkupSetStatus($defect->id, 'fixed')`.

- **`warpMarkupSetStatus($finding, string $status)`**: the status buttons. Returns `['finding' => […]]`, `['blocked' => 'your message', …]` when a [rule](#rules-for-status-changes) refuses it (nothing is saved), or `['gone' => true]`.
- **`warpMarkupComment($finding, ?string $body)`**: a comment. Returns `['finding' => […]]`, `['error' => …]` for an empty comment, or `['gone' => true]`.
- **`warpMarkupFindings($revisionId)`**: the findings list of a revision, `['findings' => [...]]`. Only findings with a shape on that revision are listed.
- **`warpMarkupFinding($finding)`**: the details of one finding, `['finding' => […]]` or `['gone' => true]` (deleted, outside `findings()`, on a drawing this page cannot open, or of another team). The finding has:

  | Key | |
  | --- | --- |
  | `key`, `number`, `code`, `title` | Its key (a string), the number and [pin symbol](#pin-symbols-a-pin-list) on the pin, the title |
  | `status`, `resolved` | The status value (`'open'` …) and whether it is a resolved status |
  | `assignee`, `due`, `dueLabel`, `overdue` | `['id' => …, 'name' => …]` or `null`; the due date as `Y-m-d`, as shown, and whether it is past |
  | `sheet`, `shape`, `zone` | The page (`MarkupSheet` ID) and shape key of its current position, the [area](#areas-rooms) it is in |
  | `fields` | The rows of `findingDetails()`: `[['label' => …, 'value' => …]]` |
  | `canEdit`, `canDelete`, `canComment` | What the person may do: `canEdit()` and your policy's `update`, `delete` and `view` |
  | `statusLock` | The reason from `statusLocked()`, or `null`. While it is set the status buttons are disabled and every status change is refused with it |
  | `activities` | The timeline: comments (with `photos`), status and assignee changes, carry-overs |

- **`warpMarkupDrawings()`**: the drawings this page can open, `[['id' => …, 'name' => …, 'group' => …, 'revision' => …]]` — after `for()`, `drawings()` and the panel's tenant. Use it to check that the drawings of another record (or team) are not listed.

## Browser tests (JavaScript)

The drawing and its pins are drawn on a canvas and an SVG layer that is rebuilt as you zoom, so a browser test cannot find "the pin of finding 12" or "the middle of the plan" in the page. The workspace and the form field give your tests three methods instead. They are on the component's Alpine data:

```js
const markup = () => Alpine.$data(document.querySelector('.fi-warp-mk'))
```

A full example with Playwright: place a finding in the lower right of the drawing, then open another one by clicking its pin.

```js
import { test, expect } from '@playwright/test'

const markup = (page, method, args) =>
    page.evaluate(([method, args]) => Alpine.$data(document.querySelector('.fi-warp-mk'))[method](args), [method, args])

test('a finding is placed on the drawing', async ({ page }) => {
    await page.goto('/admin/projects/1/drawings')
    await page.waitForFunction(() => window.Alpine && Alpine.$data(document.querySelector('.fi-warp-mk'))?.ready)
    await markup(page, 'whenIdle') // the drawing, its pins and the findings are loaded

    // where is 80 % across and 75 % down the page on the screen?
    const point = await markup(page, 'pointOnDrawing', { x: 0.8, y: 0.75, relative: true })
    // { x: 1012, y: 640, drawing: { x: 952.4, y: 631.4 }, visible: true }

    await page.keyboard.press('p') // the pin tool
    await page.mouse.click(point.x, point.y)
    await page.getByLabel('Title').fill('Loose tile')
    await page.getByRole('button', { name: 'Create' }).click()
    await markup(page, 'whenIdle') // saved, and the list and the pins are loaded again

    const pins = await markup(page, 'pinsOnScreen')
    expect(pins.find((pin) => pin.title === 'Loose tile')).toMatchObject({ status: 'open', visible: true })

    // open another finding by clicking its pin
    const crack = pins.find((pin) => pin.title === 'Crack above the window')
    await page.mouse.click(crack.x, crack.y)
    await markup(page, 'whenIdle')
    await expect(page.locator('.fi-warp-mk-detail-title')).toContainText('Crack above the window')
})
```

- **`pointOnDrawing({ x, y, relative = false, pan = true })`** — returns a promise with the position on the screen of a point of the open page, to click there with a tool (a pin, a stamp, the start of a rectangle). `x` and `y` are in the page's own units: points for a PDF page (1/72 inch, an A3 page is about 1191 × 842), pixels for an image. With `relative: true` they are a share of the page's width and height instead (`0.5, 0.5` is the middle), so the test does not depend on the size of the drawing. The result has `x` and `y` in the same viewport pixels as `getBoundingClientRect()`, `drawing` with the point in page units (the same numbers that are saved in the shape's `geometry`), and `visible`, which is true when a click at `x`, `y` lands on the drawing (not outside the workspace and not under the side panel or a modal). When the point is outside the view, the drawing is moved so the point is in the middle first; pass `pan: false` to measure without moving. It returns `null` when no page is open (still loading, or a drawing without revisions) and for a point outside the page.
- **`pinsOnScreen({ all = false })`** — the pins on the open page, as an array of `{ key, finding, number, code, title, status, x, y, left, top, width, height, drawing, visible }`. `x` and `y` are the middle of the pin's round head, where a click selects it (and on a finding, opens it); `left`, `top`, `width` and `height` the box around the whole pin, in viewport pixels; `drawing` the tip of the pin in page units. `finding` is the key of the finding as a string, `status` its status value (`'open'`, `'fixed'` …) and `title` its title; a pin that is not a finding (a numbered note, as in the form field) has `finding` and `status` `null` and its note as `title`. `number` is the number shown on the pin and `code` the [pin symbol](#pin-symbols-a-pin-list), or `null`. Only pins whose head is inside the workspace and that no filter hides are returned; with `{ all: true }` the others are there too with `visible: false`. Findings drawn as another shape (a cloud) are not pins and are not listed: open them from the findings list. It reads the drawing as it is now and never moves it, so call it again after zooming, panning or opening another page. Before a page is open it returns `[]`.
- **`whenIdle({ timeout = 10000 })`** — returns a promise that resolves when nothing is loading (a drawing, a page, the findings, a finding's details, a revision to compare, checklists), no drawn shape is waiting to be saved or being saved, no comment is being sent, no export is running and the drawing has been drawn again. Shapes are saved 0.7 seconds after the last change, and `whenIdle()` waits for that too. It rejects after the timeout. After a Filament action (the finding form, the edit form), wait for the modal to close first and then call `whenIdle()`: the form is yours to fill, so an open modal does not count as busy.
- The workspace does not replace its element when Livewire updates, but look it up each time anyway, as above. With several workspaces or form fields on one page, pick one with `document.querySelectorAll('.fi-warp-mk')[n]` (the form field also has the class `fi-warp-mk-field`).
- The rest of the workspace is ordinary HTML: use Playwright locators for the toolbar (`.fi-warp-mk-tool-pin`, or the keyboard shortcuts), the findings list (`.fi-warp-mk-item`) and the details panel (`.fi-warp-mk-detail-title`).

## DXF and DWG drawings

Annotate CAD drawings directly in the workspace. Enable DXF explicitly; the default upload field still accepts only PDF and images. CAD uploads become PDF revisions with the original file name (for example `plan.dxf`) in the revision list. Source files are deleted after conversion; the revision tables stay the same.

```php
->dxf()
->dxf(fonts: ['/usr/share/fonts/opentype/noto/NotoSansCJK-Regular.ttc'])

// LibreDWG: install dwg2dxf on the server first.
->dwgConverter(['dwg2dxf', '-o', '{output}', '{input}'])

// ODA File Converter: install it separately on the server.
->dwgConverter(['/usr/bin/ODAFileConverter', '{inputDir}', '{outputDir}', 'ACAD2018', 'DXF', '0', '1', '*.DWG'], timeout: 120)
```

`dxf(bool|Closure $condition = true, ?array $fonts = null)` accepts ASCII DXF. Binary DXF must be saved as ASCII first. `dwgConverter(?array $command, int $timeout = 120)` also enables DXF. Pass `null` to disable the DWG converter. No converter or mandatory dependency is bundled; follow the license of the converter you install.

The command is an argument array passed to Symfony Process without a shell. Only arguments exactly equal to `{input}`, `{output}`, `{inputDir}`, or `{outputDir}` are replaced. File names are generated by the server, and temporary directories are removed on success, failure, and timeout. The converter must write `{output}` or a single `.dxf` file in `{outputDir}`. Conversion failures show a safe message; details go to the Laravel warning log.

Lines, circles, arcs, polylines, text, blocks, and dimension blocks are drawn. CAD layer visibility is preserved. Only model space is imported: hatches, embedded images, and paper-space layouts are omitted. Unsupported entity types are reported after saving. DXF input is limited to 60 MB, 200,000 entities, and 20,000 points per polyline; the existing upload size limit also applies. Converting needs about 1 MB of PHP memory per 1,000 entities (100,000 lines: about 110 MB), so allow a `memory_limit` above that for large drawings; a file over the entity limit is refused with a message before it uses much memory.

English and other Windows-1252 text is stored as searchable PDF text. Japanese and other characters need GD and a font containing those characters. Omit `fonts` to search the same system font locations as `MarkupImage`, or supply font paths explicitly. Without a suitable font or GD, those text items are omitted and their count is shown after saving. These characters are rendered as images and cannot be searched in the PDF.

The result is a PDF. Use **Set the scale** in the workspace to calibrate measurements as with any other PDF drawing. Page size is registered when the browser opens the PDF.

## All options

| Method | Default | |
| --- | --- | --- |
| `snapToDrawing(bool\|Closure $condition = true)` | Off | Snap to vector PDF ends, corners, midpoints and crossings |
| `importPdfAnnotations(bool\|Closure $condition = true)` | Off | Import existing PDF annotations as editable shapes (requires migration) |
| `pdfAnnotations(bool\|Closure $condition = true)` | Off | Add an editable PDF annotations export for PDF revisions |
| `markupList(bool\|Closure $condition = true)` | Off | Opt in to the revision-wide markups list, filters, bulk deletion and CSV export |
| `findings(string $model, ?Closure $query)` | — | The findings model (uses `HasMarkup`) and an optional query |
| `findingSchema(array\|Closure)` | `[]` | Form for creating and editing findings |
| `findingTitle(string\|Closure)` | `'title'` | Title of a finding |
| `findingDefaults(array\|Closure)` | `[]` | Attributes added to new findings |
| `findingDetails(?Closure)` | — | Extra rows in the finding panel and the report |
| `statuses(enum\|array, attribute, resolved)` | `FindingStatus`, `'status'` | Statuses and their colors |
| `assignee(?string $relationship, $titleAttribute, ?Closure $modifyQueryUsing)` | — | The assignee relationship |
| `due(?string $attribute)` | — | The due date attribute |
| `for(Model\|Closure)` | — | Drawings of one record |
| `drawings(Builder\|Closure)` | all | Which drawings can be opened |
| `initialDrawing(int\|Closure)` / `focusFinding(...)` | first | What opens first |
| `measure(perimeter: bool\|Closure)` | `false` | Show and total perimeters for areas and zones; requires a page scale |
| `tools(array)` | `Shapes::TOOLS` | Available tools (`redact`, `angle`, `callout`, `text_highlight`, `strikeout` and `underline` require explicit opt in) |
| `toolPresets(bool\|array\|Closure, personal: bool\|Closure)` | false | Shared and personal tool settings; migrate for personal saving |
| `stamps(array)` | APPROVED, REJECTED, … | Stamps: text (with `{date}`, `{user}`) or images |
| `zones(?string $attribute)` | — | Attribute that gets the name of the area a new finding is placed in |
| `beforeStatusChange(?Closure)` | — | Check (and stop) status changes |
| `statusLocked(?Closure)` | — | Lock the status of a finding, with a reason |
| `shareLinks(bool\|Closure)` | off | Share links (and portals) for people without an account |
| `findingTemplates(array\|Closure)` | — | Common issues that fill the finding form |
| `pinTypes(string\|bool\|Closure $list)` / `canManagePinTypes(bool\|Closure)` | off / `canEdit` | A pin list (symbol + name) people edit themselves |
| `checklists(array\|Closure)` | — | Checklists to walk room by room |
| `layers(array\|Closure)` | — | Layers for markups, shown and hidden per person |
| `summary(bool\|Closure)` / `summaryGroups(array\|Closure)` | on / — | The summary, and your own fields to count by |
| `signOff(bool\|Closure, ?string $statement)` | off | Hand-written sign-off at handover |
| `aiFeature(string\|Closure\|null)` | none | Optional gateway usage meter |
| `assistant(MarkupAssistant\|Closure\|bool\|null)` | off | AI suggestions (`true` = `warp.ai` when bound) |
| `canEdit(bool\|Closure)` | `true` | Drawing and findings allowed |
| `canManageDrawings(bool\|Closure)` | `canEdit` | Uploading and deleting drawings |
| `comments(bool)` / `photos(bool)` | `true` | Comment box and photos |
| `dxf(bool\|Closure $condition = true, ?array $fonts = null)` | `false` | Accept ASCII DXF drawings and convert them to PDF |
| `dwgConverter(?array $command, int $timeout = 120)` | `null`, 120 seconds | Convert DWG through a separately installed converter; also enables DXF |
| `disk(?string, string $directory)` | Filament's default disk | Where drawings and photos are stored |
| `scopeToTenant(bool\|Closure, ?string $relationship)` | on | Keep drawings and findings apart per tenant (see [Multi-tenancy](#multi-tenancy)) |
| `report(bool, ?string $title, ?bool $browsershot)` | on | The findings report |
| `modifyBrowsershotUsing(Closure)` | — | Configure Browsershot |
| `mentions(?Closure, titleAttribute: 'name')` | off | Comment user search and mention notifications; closure receives `$search` and `$finding` |
| `notifications(bool)` / `findingUrl(Closure)` | off | Database notifications to the assignee |
| `height(string)` | fills the window below it (at least 640px on a wide screen, 85% of a phone screen) | Height of the workspace |
| `poll(int $seconds)` | `20` | How often to look for other people's changes |

## Content Security Policy (CSP nonce)

If your app sends a Content Security Policy without `'unsafe-inline'` in `script-src` and gives each response a nonce with Laravel's `Vite::useCspNonce()` (in a middleware, before the page is rendered), the plugin's inline scripts carry that nonce, so nothing is blocked. This covers the scripts of the share-link page and the report page. The report page's print button is wired with `addEventListener` instead of an inline `onclick`, which a nonce cannot allow. Livewire and Filament add the same nonce to their own scripts. Without a nonce, everything works as before.

```php
use Illuminate\Support\Facades\Vite;

// In a middleware, before $next($request):
Vite::useCspNonce();

$response = $next($request);
$response->headers->set(
    'Content-Security-Policy',
    "script-src 'self' 'nonce-".Vite::cspNonce()."' 'unsafe-eval'",
);
```

Keep `'unsafe-eval'`: the Alpine.js bundled with Livewire evaluates `x-data` and `x-on` expressions with `new Function`.

## Translations

The interface comes in English, Japanese, German, French, Spanish, Italian, Brazilian Portuguese, Korean and Chinese (simplified and traditional), and follows the app's locale. To change a text, publish the translations with `php artisan vendor:publish --tag=filament-warp-markup-translations` and edit `lang/vendor/filament-warp-markup/<locale>/markup.php`.

## Requirements

- PHP 8.3+
- Laravel 12 or 13
- Filament 5.8.3 or later
- SQLite, MySQL 8.0+, MariaDB 10.11+ or PostgreSQL 14+
- Optional: PHP's GD extension (and `exif` for phone photos) for [`MarkupImage`](#getting-a-picture-with-the-marks-for-prints-emails-thumbnails)

The interface is in ten languages (see [Translations](#translations)). PDF rendering uses [pdf.js](https://github.com/mozilla/pdf.js) (Apache-2.0) and the PDF export [pdf-lib](https://github.com/Hopding/pdf-lib) (MIT), both bundled and loaded only when needed.

### Tested on

Before each release, the test suite runs on the combinations of PHP (8.3, 8.4, 8.5), Laravel (12, 13) and database (SQLite, MySQL, MariaDB, PostgreSQL) that the changes since the previous release can affect: every combination when database code or `composer.json` changed (except shared code that already passed every combination in another Warp plugin), and fewer otherwise. Each release record lists what ran; a version is released only when everything that ran passed.
[See the results for each release](https://github.com/qalainau-labs/filament-warp-markup-docs/tree/main/test-runs).

## Troubleshooting

### `php artisan warp:doctor`

If something does not work after installing or updating, run:

```bash
php artisan warp:doctor
```

It checks every Warp plugin in your app at once and changes nothing: the installed versions and whether Filament and Livewire meet each plugin's minimum, whether `php artisan filament:assets` was run after the last update, whether all Warp migrations have run, saved rows that a tenant panel cannot see, and the queue (the `sync` driver, failed Warp jobs). It exits with code 1 when it finds an error, so you can also run it after a deploy. Add `--json` for a machine-readable report. If the Warp tables live on a database connection other than the default one, add `--database=<connection>` to check the migrations and tenant rows there. `php artisan about` also shows a short "Warp" section (versions and assets).

When you contact support, please paste the output.

## Support

Questions before or after buying: [warpui.com/support](https://warpui.com/support?plugin=markup).

## License

Warp Markup is a commercial plugin. See [LICENSE.md](LICENSE.md).
