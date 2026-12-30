# xmltab-wlx Extended

![xml](xml.png)

A native Win32/Win64 Total Commander WLX plugin for viewing and editing XML
files in a combined tree, virtual table, and formatted text view.

Current version: **2.0.17.0**.

## Highlights

xmltab turns Total Commander's Lister into a fast XML workbench: browse the
document tree, inspect repeated structures as a table, jump into a formatted
source view, and edit values without losing the original file style.

- See XML as structure and data at the same time: synchronized tree, virtual
  grid, and formatted text view.
- Work comfortably with big files: owner-data grid, sampled column sizing,
  sparse DOM-backed cells with a bounded text cache, lazy unfolding for huge
  roots, and incremental syntax highlighting while scrolling.
- Make table data readable: natural Unicode sorting, three-click original
  order restore, powerful column filters, Flat View for repeated XML records,
  and pixel-accurate decimal alignment even with proportional fonts.
  Headers and filters stay aligned and repaint together during horizontal
  scrolling, including keyboard navigation in wide Flat Views.
  Batched filter layout avoids repeated font measurements; offscreen cells
  skip custom drawing. A focused filter keeps its input and focus when scrolled
  out of view, and filter separators remain visible after clicking a cell.
- Edit with confidence: inline editing for attributes, text, comments, CDATA,
  processing instructions, and simple element text; insert blank structural
  row copies; delete rows or columns in edit mode.
- Save carefully: edits patch only the affected source range, then `Ctrl+S`
  writes atomically after reparsing the temporary file, preserving UTF-8,
  UTF-16LE, UTF-16BE, ANSI, and BOM where possible.
- Navigate without friction: continued `F3` search, source-accurate Locate
  from formatted text back to the tree, XPath copying, persistent splitter,
  remembered startup tab, zoom, themes, alternating rows, and configurable
  selection colors.
- Feel native in Total Commander: Win32 and Win64 WLX builds, GPX detection
  by default, context menus, and host hotkey forwarding where it belongs.
- Choose your language: English, German, Czech, Russian, Ukrainian, Danish and
  Chinese (simplified and traditional), including the tree, table and text
  context menus.
- Export table rows with coordinates as GPX waypoints.

## Background

This project is a Lazarus/FPC migration and extended implementation of the
original C plugin
[little-brother/xmltab-wlx](https://github.com/little-brother/xmltab-wlx).
The original source is retained in [`xmltab-wlx-orig`](xmltab-wlx-orig) for
reference.

## Installation

1. Copy `xmltab.wlx` and `xmltab.wlx64` to the desired plugin directory.
2. In Total Commander, open **Configuration > Options > Plugins > Lister
   plugins**.
3. Add `xmltab.wlx`.
4. Restart Total Commander after replacing an already loaded plugin binary.

Copy the `language` folder beside the plugin DLLs as well to use translations.
The built-in English interface remains available without external language files.

## Languages

`language = Auto` in `[xmltab]` follows the Windows UI language. Set `language`
to `en`, `de`, `cs`, `ru`, `uk`, `da`, `zh-CN` or `zh-TW` to select a language
explicitly, then reopen the viewer. Regional codes such as `da-DK` fall back to `da.lng`.
Menus (including their theme submenus), tabs, status messages, generic column
headers, loading text and confirmation questions are translated; XML data,
XPath, numeric Flat View levels and keyboard actions are unchanged.

Catalogs are UTF-8 `language/<code>.lng` files with a `[strings]` section.
Missing files, missing keys and empty translations fall back to English.
Additional languages need only another catalog file, not a code change.
Preserve `%s` and `%d` placeholders when translating confirmation questions.

## Main Controls

| Control | Action |
|---|---|
| `Ctrl+E`, `Ctrl+R` | Toggle edit mode |
| `F2` | Edit the current grid cell |
| `Enter` | Accept an inline edit |
| `Escape` | Cancel an edit, leave a filter field, or close Lister through Total Commander |
| `Ctrl+S` | Atomically save changes |
| `F3` | Find the next occurrence |
| `Ctrl+L` | Locate the text-view position in the XML tree |
| `Ctrl+C` | Copy the current cell, selected rows' current column when `copy-column=1`, or XPath when the tree has focus |
| `Ctrl+Shift+C` | Copy selected rows using the configured `column-delimiter` |
| `Ctrl+Click` | Mark or unmark a row |
| `Shift+Click` | Mark all rows from the last clicked row to this one; with `Ctrl` add them |
| `Shift+Up`, `Shift+Down`, `Shift+PgUp`, `Shift+PgDn`, `Shift+Home`, `Shift+End` | Extend or reduce the marked rows |
| `Ctrl+Shift+Up`, `Ctrl+Shift+Down` | Mark up to the first or last row |
| `Ctrl+Mouse wheel` | Zoom |
| Column-header click | Natural sort: ascending, descending, original order |
| Drag splitter | Resize the XML tree and grid areas |

The context menus expose editing, saving, filtering, formatting, Locate,
XPath copying, column visibility, GPX export, and theme actions. A right click
on a selected row keeps all selected rows. Copying a cell or XPath, inserting
and deleting still use the clicked row. Marked rows stay marked when the table is
sorted; a filter only removes the mark from rows it hides.

## Export As GPX

**Export as GPX...** in the grid context menu writes rows with coordinates as
GPX 1.1 waypoints, for example for a map viewer or a GPS device.

- All visible rows are exported in the displayed order. If two or more rows are
  marked, only these are preselected. The dialog can switch between both.
- The columns for name, comment, description, latitude and longitude are proposed
  from the header, e.g. `lat`, `@lat` or `pos.@lat`, and can be changed. Name,
  comment and description are optional.
- Coordinates are decimal degrees with `.` or `,`. Rows with missing or invalid
  coordinates are skipped and counted.
- `gpx-comment-target` in `xmltab.ini` selects whether the comment is written to
  `cmt`, to `desc` or to both.
- The open file itself cannot be overwritten; choose another name for a GPX file.

With the default `both`, the row

```xml
<station lat="51,2983" lon="6,8221"><name>DB0XYZ</name><comment>Ratingen, DE</comment></station>
```

becomes

```xml
<wpt lat="51.2983" lon="6.8221">
  <name>DB0XYZ</name>
  <cmt>Ratingen, DE</cmt>
  <desc>Ratingen, DE</desc>
</wpt>
```

## Startup And Large Files

The correctly sized viewer returns to Total Commander before loading starts.
A themed loading surface is shown; a window timer then reads and parses the XML
on the UI thread. This is not a background thread or a streaming XML parser:
the complete DOM is still required before data can appear. Parse failures close
the pending viewer and are reported to the debug output.

Original source text is reused from the single file read. Grid cells hold sparse
DOM references and resolve text on demand in a bounded cache. Filtering reads
the requested columns; sorting prepares only the selected column's keys. A
Grid startup does not format Text, and a Text startup determines the table's
status summary without creating its cells, filters or column widths. The grid
is built when first requested. Startup selection and `max-unfold-size` rules
are unchanged.

Closing remains synchronous and releases all document data before DLL unload.
Once window destruction starts, late UI notifications no longer perform
redundant header queries or restart layout/loading work.

`max-column-samples` controls evenly distributed rows for column widths,
numeric classification and decimal anchors. Unsampled text is still drawn as
text, but does not reclassify the entire column. Unsampled numeric outliers
do not move the anchors; raise the sample count when needed. `0` means no
sampled values, not unlimited. No full-table decoding runs later in a timer.

## Text View

Formatted mode automatically indents XML without changing the source file.
Mixed text content remains inline. The displayed text keeps a position map to
the original source, so Locate and loss-minimizing saving continue to operate
on the unformatted source.

Syntax colors are configurable for tags, attribute strings, values, CDATA,
and comments. Large documents are highlighted by visible viewport while
scrolling, avoiding the former fixed-size highlighting cutoff. Generated
indentation and RichEdit line-break positions are included in the display
map, preventing cumulative color and Locate offsets.

## Editing And Saving

Only typed, structurally safe cells are editable. Complex structure cells
remain read-only. Edits update only the affected grid cell without rebuilding
the table. `Enter` edits the selected grid cell like a double-click. In edit
mode, the grid context menu can insert a blank structural copy below the
selected element row, delete the selected row, or delete the current column
after confirmation. Flat columns delete the matching per-row XML nodes,
including keyed `k`/`v` tag elements. The temporary editor's former area is
explicitly repainted after closing.

Edits update the DOM and minimally patch the original XML source. Saving:

- writes a temporary file in the target directory;
- flushes and reparses the temporary file;
- atomically replaces the destination;
- preserves UTF-8, UTF-16LE, UTF-16BE, or ANSI source encoding and BOM;
- rejects ANSI saves when a changed value cannot be represented losslessly in
  the active Windows code page.

## Configuration

Settings are stored in the `[xmltab]` section of `xmltab.ini`. They include
the splitter position, font size, filter visibility, text formatting, light
and dark theme colors, syntax colors, grid colors, and column sampling limits.
When `xmltab.ini` exists beside the plugin, it takes precedence over the
default INI path supplied by Total Commander. Without a plugin-local INI,
xmltab reads and writes the Total Commander supplied INI.

Numeric settings accept surrounding whitespace and trailing semicolon
comments, for example:

```ini
xml-tag-color-dark = 16711680 ; RGB(0, 0, 255)
```

Color values use Windows `COLORREF` decimal integers. Every color has separate
light and dark variants:

| Area | Light setting | Dark setting |
|---|---|---|
| Grid text | `text-color` | `text-color-dark` |
| Alternating grid rows | `back-color`, `back-color2` | `back-color-dark`, `back-color2-dark` |
| Splitter | `splitter-color` | `splitter-color-dark` |
| Grid header text/background | `header-text-color`, `header-back-color` | `header-text-color-dark`, `header-back-color-dark` |
| Filter text/background | `filter-text-color`, `filter-back-color` | `filter-text-color-dark`, `filter-back-color-dark` |
| Current cell | `current-cell-back-color` | `current-cell-back-color-dark` |
| Selection text/background | `selection-text-color`, `selection-back-color` | `selection-text-color-dark`, `selection-back-color-dark` |
| XML default text | `xml-text-color` | `xml-text-color-dark` |
| XML tags | `xml-tag-color` | `xml-tag-color-dark` |
| XML attribute strings | `xml-string-color` | `xml-string-color-dark` |
| XML text values | `xml-value-color` | `xml-value-color-dark` |
| XML CDATA | `xml-cdata-color` | `xml-cdata-color-dark` |
| XML comments | `xml-comment-color` | `xml-comment-color-dark` |

All shipped color keys are read at startup and reapplied when switching
themes. `dark-theme=0` forces the light color set, `dark-theme=1` forces the
dark color set, and `dark-theme=2` follows Total Commander's live dark-mode
notifications through `ListSendCommand(lc_newparams, ...)` and the
`lcp_darkmode` flag.

Behavior settings:

| Setting | Default | Behavior |
|---|---:|---|
| `copy-column` | `0` | `0`: `Ctrl+C` copies the current cell. `1`: copies the current column from selected rows. |
| `column-delimiter` | Tab | First configured character used between cells when copying rows. An empty value uses Tab. |
| `dark-theme` | `2` | `0`: always light. `1`: always dark. `2`: follow Total Commander dark mode via `ListSendCommand(lc_newparams, ...)`. Existing `0`/`1` INIs keep their explicit behavior. |
| `disable-grid-lines` | `0` | `0`: show grid lines. `1`: hide grid lines. Applied when opening a viewer. |
| `decimal-align` | `1` | Align columns classified as numeric by the sample. Integers share the decimal anchor in sampled mixed integer/float columns; sampled integer-only columns remain right-aligned. Unsampled text stays normal text. |
| `disable-np-keys` | `0` | Disable forwarding `N` and `P` to Total Commander when set to `1`. |
| `disable-num-keys` | `0` | Disable forwarding keys `1` through `8` and `Ctrl+0` through `Ctrl+9` column sorting when set to `1`. |
| `exit-by-q` | `0` | Forward `Q` to Total Commander when set to `1`. |
| `FlatViewLevel` | `0` | Flatten XML element levels in the grid. The status bar shows `Flat: n`; click it to switch between 0, 1, and 2. `*` marks an active flat view for the selected node. At the document root, up to two leading element children may differ from the repeated row element, e.g. GPX `metadata` before `wpt` or OSM `note`/`meta` before `node`. Empty child elements with attributes are shown as `child.@attribute`. |
| `filter-align` | `0` | Filter text alignment: `-1` left, `0` center, `1` right. |
| `filter-case-sensitive` | `0` | Use case-sensitive filtering when set to `1`. |
| `filter-row` | `1` | Show the filter row when set to `1`. |
| `gpx-comment-target` | `both` | GPX export: write the comment column to `cmt`, `desc` or `both`. With `both`, a chosen description column replaces the comment in `desc`; with `desc`, comment and description are joined. |
| `gpx-name-column`, `gpx-comment-column`, `gpx-description-column`, `gpx-lat-column`, `gpx-lon-column` | | Columns of the last GPX export, written by the plugin; `(none)` means deliberately not used. A description column that was only proposed automatically is stored only if the comment column is not `cmt`. |
| `max-column-samples` | `1000` | Maximum evenly distributed rows for widths, numeric classification and decimal anchors; `0`: no sampled values. |
| `max-unfold-size` | `5000000` | Automatically unfold the first element only when the XML file is smaller; `0` means unlimited. |
| `tab-no` | `0` | Startup tab and persisted active tab: `0` = Grid, `1` = Text. |

## Building

Open `xmltab.lpi` in Lazarus or build its release modes:

```powershell
lazbuild --build-mode="Release 64" xmltab.lpi
lazbuild --build-mode="Release 32" xmltab.lpi
```

Outputs:

- `xmltab.wlx64` for 64-bit Total Commander
- `xmltab.wlx` for 32-bit Total Commander

## Tests

The repository contains focused tests for:

- parse/serialize/parse behavior and XML edge cases;
- source mapping and Locate;
- typed cell editing plus row insertion, row deletion, and column deletion in edit mode;
- loss-minimizing atomic saving and encoding preservation;
- display indentation and source-position mapping;
- RichEdit-compatible multi-line syntax-color positioning;
- INI precedence, numeric inline comments, and theme color application;
- Unicode natural sorting and sampled column sizing;
- decimal recognition and real-WLX custom-draw regression coverage;
- GPX export of the real plugin, including dialog, filter, sort order and marked rows;
- debounced filtering plus WLX loading, tree/grid behavior, continued search, Locate, and
  artifact-free editing.

See [`tests/README.md`](tests/README.md) and
[`MIGRATIONSSTATUS.md`](MIGRATIONSSTATUS.md) for details.

