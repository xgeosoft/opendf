# opendf — Premium PDF Reader & Editor for Linux (AppImage)

> A native Rust desktop application that reads and edits PDFs the way Adobe Acrobat does — with continuous scrolling, a navigation menu, quick navigation, preferences, text selection/copy, page arrangement, save/save-as, export, single-page image export, and in-app updates. Packaged as an AppImage for Linux.

---

## 1. Goal & scope

Build a **premium-looking** PDF reader/editor:

| # | Requirement (from the user) | What it means in practice |
|---|------------------------------|---------------------------|
| 1 | Read and edit PDFs like Adobe PDF | Render pages, view them continuously, annotate, arrange/reorder pages, fill forms, save changes. Full WYSIWYG rewriting of existing text content streams is **out of scope** (see §11). |
| 2 | Continuous scrolling | One long vertical canvas; pages stacked with a gap; only visible pages are rendered (virtualized). |
| 3 | Navigation menu | Left sidebar: document outline/bookmarks + page-thumbnail list, click to jump. |
| 4 | Quick navigation option | `Ctrl+G` / search bar → jump to page number or full-text match; results panel with highlight overlays on the canvas. |
| 5 | Preferences | Settings dialog: theme (dark/light), default zoom, DPI, continuous vs single-page mode, gap size, auto-update toggle, startup behavior. Persisted to disk. |
| 6 | Select, copy, paste | Drag-to-select text over rendered pages → highlight overlay + floating Copy button; `Ctrl+C` copies selected text (arboard). Paste = insert a free-text annotation / fill form field from clipboard (see §11 for honest limits). |
| 7 | Arrange the PDF | Thumbnail panel with drag-to-reorder, rotate, delete, duplicate, insert blank page; changes applied via `pdf_oxide` page operations and saved on Save/Save As. |
| 8 | Save / Save As | Dirty flag tracking; `Ctrl+S` saves in place (incremental or full rewrite); File → Save As opens a native dialog and writes a new file. |
| 9 | Export | Export the document as PDF (with all edits applied, optionally flattened to images) — plus export-to-images of the whole document. |
| 10 | Export one page as image | Render a single page at chosen DPI → PNG/JPEG via native save dialog. |
| 11 | Update the software | In-app update check against GitHub releases; download, verify (SHA-256 / signed bundle), replace the AppImage in place, restart — powered by `praeco`. |

---

## 2. Research summary & options

### 2.1 PDF engine (Rust crates)

| Library | Version | License | What it does well | Notes for us |
|---------|---------|---------|-------------------|--------------|
| **pdf_oxide** | 0.3.78 | MIT / Apache-2.0 | Text extraction (100% pass rate on 3,830 real PDFs), reading order, search, outline/bookmarks, annotations read/write, form fields, page operations (add/remove/reorder/merge/rotate/crop), metadata editing, redaction, **rendering to PNG/JPEG via tiny-skia** (pure Rust, no C++ binary needed) | ✅ **Recommended.** One crate covers rendering + extraction + editing — ideal for a self-contained AppImage with zero native dependencies. |
| lopdf | 0.48.0 | MIT | Low-level PDF object manipulation; merge/split; font embedding | Good low-level fallback, but no built-in text extraction and no renderer → would need pdfium on top. Not recommended as the primary engine. |
| pdfium-render + pdfium-bundled | 0.9.7 / 0.2.0 | MIT/Apache-2.0 | High-fidelity rendering via Google's PDFium (Chromium) — pixel-perfect output, used by Chrome | Best visual fidelity, but requires shipping a large C++ binary inside the AppImage and adds build complexity. Keep as an **optional upgrade path** if tiny-skia rendering proves insufficient for complex PDFs. |
| pdfboss / pdfrs / unpdf etc. | — | MIT/Apache | Various pure-Rust toolkits (rasterize, merge, search) | Promising but less mature; not needed given pdf_oxide's coverage. |

**Decision: `pdf_oxide` as the single PDF engine** (features: `rendering` for page→image, plus default editing/extraction modules). It is pure Rust → no C++ runtime to bundle in the AppImage, and it covers every requirement except pixel-perfect rendering of exotic PDFs.

### 2.2 UI framework options

| Framework | Style | Premium look? | Continuous scrolling canvas | Native deps for AppImage | Verdict |
|-----------|-------|---------------|------------------------------|--------------------------|---------|
| **egui / eframe** (0.38) | Immediate mode, full painting control | ✅ Very good with custom dark theme + rounded panels; looks like a modern pro tool | ✅ Excellent — `ScrollArea` + pages as textures painted by us; virtualized rendering is easy | None beyond X11/Wayland (winit) → tiny AppImage | ✅ **Recommended** |
| Slint (1.19) | Declarative `.slint` files, designer tooling | ✅ Very good — native-looking, polished widgets; system tray support built in | ⚠️ Good — `ScrollView` + image elements; custom canvas painting is less flexible than egui's painter API | None beyond X11/Wayland → tiny AppImage | Strong alternative if you want a more "designed" native UI with the Slint designer. License: GPL-3.0 / royalty-free (check before commercial use). |
| iced (0.14) | Elm-style, wgpu/tiny-skia renderers | ✅ Good — modern widgets; `iced-kit` design system exists | ⚠️ Workable but less mature for canvas-heavy custom views | None beyond X11/Wayland → tiny AppImage | Viable third option. |
| Tauri (v2) + PDF.js webview | HTML/CSS/JS in a WebView | ✅ Excellent — full CSS design freedom, animations, modern look | ⚠️ Good via JS canvas; but the app is split Rust+JS and needs `libwebkit2gtk-4.1` at runtime (bundled into AppImage → heavy) | Heavy: bundles webkit2gtk + WebKitGTK deps in the AppImage | Best "web-grade" look, but heavier packaging and a JS/Rust split. Not recommended for this scope. |

**Decision: egui/eframe (0.38) with `wgpu` or default renderer.** It gives full control over the canvas painting needed for continuous scrolling + selection overlays, keeps everything in one Rust binary, and produces a small self-contained AppImage. Slint is the documented alternative if you prefer declarative UI design files.

### 2.3 Packaging as an AppImage

| Tool | How it works | Notes |
|------|--------------|-------|
| **cargo-appimage** (2.4) | `cargo appimage` builds the crate and wraps it with linuxdeploy + AppImageKit | ✅ Simplest path; GPL-3.0 tool but not linked into our binary. Requires network access to fetch linuxdeploy/AppImageKit on first run. |
| **linuxdeploy** (manual) | `cargo build --release` → copy binary + assets into an AppDir → `linuxdeploy --appimage` | More control, no extra tooling; more manual work. Good for CI reproducibility. |
| Tauri bundler | `tauri build` produces .AppImage natively | Only relevant if you choose the Tauri option (§2.2). |

**Decision: cargo-appimage for local dev + a documented linuxdeploy/CI path for releases.** The AppImage will bundle only our binary, assets (icons, fonts) and nothing else — no C++ runtime needed thanks to pdf_oxide's pure-Rust rendering.

### 2.4 In-app update mechanism

| Option | How it works | Notes |
|--------|--------------|-------|
| **praeco** (0.4) | Library + CLI: checks GitHub/Forgejo releases, detects install kind (AppImage / tarball / deb…), downloads the right asset, verifies SHA-256 or a signed packslip bundle, replaces the AppImage in place, and restarts the app | ✅ **Recommended.** Purpose-built for exactly this use case; supports signed releases; no admin rights needed for AppImages. |
| fp-appimage-updater / appimageupdate (zsync) | Downloads + swaps the AppImage | Also viable; zsync gives bandwidth efficiency but adds complexity. praeco is simpler and more complete. |
| Manual check → open release page | Show "new version available" dialog with a link to GitHub releases | Zero-dependency fallback if you don't want in-place self-update yet. |

**Decision: `praeco` as the update engine**, wired into File → Check for Updates + an automatic check on startup (toggleable in Preferences). Release assets are published to GitHub with SHA-256 checksums and/or a packslip signature bundle.

### 2.5 Supporting crates

| Need | Crate | Notes |
|------|-------|-------|
| Native file dialogs (open/save) | `rfd` | Cross-platform; works in AppImage via XDG portals / native backends. |
| Clipboard read/write | `arboard` | Copy selected text, paste into form fields. |
| Settings persistence | `serde` + `toml` + `directories` | Config at `~/.config/opendf/settings.toml` (XDG). |
| Image export | `image` crate (or pdf_oxide's built-in PNG/JPEG save) | For single-page image export. |
| Async tasks / background rendering | `tokio` or plain threads + channels | Rendering pages off the UI thread; keep egui responsive. |
| Icons & fonts | Embedded via `include_bytes!` / eframe's asset system | Inter/JetBrains Mono for a premium look; custom SVG-ish icons drawn with epaint or embedded PNGs. |

---

## 3. Architecture overview

```
┌─────────────────────────────────────────────────────────────┐
│                        eframe / egui app                     │
│  ┌──────────┐  ┌──────────────────────────────┐  ┌────────┐ │
│  │ Sidebar  │  │   Continuous-scroll canvas     │  │ Right  │ │
│  │ (outline,│  │   - pages as textures          │  │ panel: │ │
│  │ thumbs)  │  │   - selection overlay          │  │ arrange│ │
│  │          │  │   - search highlight overlay   │  │ /pages │ │
│  └──────────┘  └──────────────────────────────┘  └────────┘ │
│  ┌─────────────────────────────────────────────────────────┐│
│  │ Toolbar: Open | Save | Save As | Export | Page Image    ││
│  │          Zoom | Search (Ctrl+G) | Arrange | Prefs       ││
│  └─────────────────────────────────────────────────────────┘│
│  Status bar: page x/y · zoom % · dirty ● · file path        │
└─────────────────────────────────────────────────────────────┘
                        │
                        ▼
┌─────────────────────────────────────────────────────────────┐
│                     pdf_oxide (engine)                       │
│  render pages → textures · extract spans/search · outline    │
│  page ops: reorder/rotate/delete/insert · annotations        │
│  metadata edit · save (incremental / full rewrite)           │
└─────────────────────────────────────────────────────────────┘
```

**Threading model:** the UI thread never blocks on PDF work. Page rendering runs on a background worker pool; results are sent back over channels and cached in an LRU texture cache keyed by `(page, zoom/DPI)`. Text extraction for search also runs off-thread with cancellation.

---

## 4. Feature-by-feature implementation plan

### 4.1 Continuous scrolling canvas (core view)
- Pages rendered to `egui::TextureHandle` via pdf_oxide's `PageRenderer` at a configurable DPI/zoom; cached in an LRU map keyed by page+scale.
- Layout: vertical stack inside egui's `ScrollArea` (vertical, smooth) with rounded page shadows and a gap from Preferences.
- Virtualization: only pages intersecting the viewport are rendered; others show placeholder rectangles that fill in as they scroll into view.
- Zoom: Ctrl+wheel / buttons → re-render at new scale (cached per zoom level). Fit-width mode by default.
- Single-page mode (from Preferences) renders one page centered with prev/next arrows — same engine, different layout.

### 4.2 Navigation menu (left sidebar)
- **Outline tab**: pdf_oxide outline module → tree of bookmarks; click to jump + highlight current section.
- **Pages tab**: thumbnail list (small renders at low DPI, cached); drag handle for reorder (see §4.6); shows page numbers and rotation state.
- Collapsible via a toggle button in the toolbar; remembers its width/state in Preferences.

### 4.3 Quick navigation & search
- **Jump to page**: `Ctrl+G` opens a small overlay (or focuses the status bar) → type number or range (e.g. `12`, `1-5`) → scrolls and flashes the target page.
- **Full-text search**: toolbar magnifier / `Ctrl+F` → input field; pdf_oxide search module returns matches with page + bounding boxes; results list in a panel (page number + snippet); clicking a result jumps to that page and paints highlight rectangles over the rendered texture at the match's coordinates.
- Match navigation: Enter = next, Shift+Enter = previous; current match highlighted differently.

### 4.4 Preferences dialog (File → Preferences / Ctrl+,)
Sections: **Appearance** (dark/light theme, accent color, page gap, rounded corners toggle) · **Viewing** (default zoom, fit-width vs fixed DPI, continuous vs single-page mode, smooth scrolling on/off) · **Behavior** (auto-update check on startup, confirm before discarding changes, remember last file) · **About** (version, license, credits).
Persisted to `~/.config/opendf/settings.toml` via serde; loaded at startup; applied live where possible.

### 4.5 Select / copy / paste
- **Selection**: mouse drag over a rendered page → compute the selected text by intersecting the drag rectangle with pdf_oxide's extracted spans (each span has bounding box + font metadata). Show highlight overlay; floating "Copy" chip appears near the selection. `Ctrl+C` copies the plain-text selection via arboard.
- **Paste**: two honest paths —
  - Into a form field / free-text annotation (see §4.7), clipboard text is inserted at the cursor/field position.
  - A "paste into search box" convenience for quick navigation.
- Full WYSIWYG rewriting of existing content streams is **not** in v1 scope (§11) — selection works on rendered pages and copies real extracted text, which covers reading + copying accurately.

### 4.6 Arrange the PDF (page management)
- Thumbnail panel (right side or bottom strip) with drag-to-reorder (egui `DragAndDrop` / manual hit-testing on thumbnails).
- Per-page actions: rotate 90°, delete, duplicate, insert blank page before/after, extract pages to a new PDF.
- All operations are **staged** in an edit buffer — nothing touches the file until Save/Save As; dirty indicator shows pending changes (●) and a confirmation dialog appears if you close with unsaved work.
- Applied via pdf_oxide's `DocumentEditor`: `remove_page`, `move_page`, rotate/crop options, merge for multi-file arrangement.

### 4.7 Annotations & forms (editing)
- **Highlight / underline / strikeout**: drag over text → creates a highlight annotation stored in the edit buffer; rendered as translucent overlay on the canvas and written into the PDF via pdf_oxide's annotations module on save.
- **Free-text note**: click to place a sticky note (free-text annotation) with an editable text box.
- **Form filling**: if the document has form fields, render them as interactive widgets over the page; typing fills values via pdf_oxide's `form_fields` module; saved on Save/Save As.
- Metadata editing (title/author/subject) in File → Properties — applied via DocumentEditor metadata API.

### 4.8 Save / Save As
- Dirty flag set by any edit (annotations, arrangement, form fills, metadata). `Ctrl+S` saves in place; **Save As** opens a native dialog and writes the new file (full rewrite or incremental — user choice in Preferences).
- Unsaved changes → confirmation dialog on close/open of another file.

### 4.9 Export & single-page image export
- **Export PDF**: File → Export → save a copy with all edits applied (full rewrite; optionally flattened to images for maximum compatibility).
- **Export one page as image**: right-click a page / toolbar button → choose PNG or JPEG + DPI (150/300/600) → native save dialog → pdf_oxide `render_page` at that DPI → saved via the `image` crate. Also supports exporting all pages to images in a folder.

### 4.10 Update mechanism
- On startup (if enabled in Preferences) and via File → Check for Updates: query GitHub releases through praeco; if a newer version exists, show a dialog with release notes + "Update now" / "Later".
- "Update now" downloads the AppImage asset, verifies SHA-256 (or packslip signature), replaces the running AppImage in place, and restarts the app — all without admin rights.
- Release pipeline: CI builds the release AppImage + checksums/signature on tag push; assets published to GitHub releases.

---

## 5. UI design (premium look)

**Theme:** dark by default, refined neutral palette with a single accent color (e.g. electric blue `#4F8CFF` or warm amber — user choice in Preferences). Rounded corners everywhere (10–14 px), subtle shadows under pages and panels, soft translucent sidebars, thin custom scrollbars, Inter/JetBrains Mono typography embedded at build time.

**Layout:**
```
┌──────────────────────────────────────────────────────────────┐
│ ☰ opendf   [Open] [Save] [Save As] [Export] [Page Image]     │ ← slim title bar + primary actions
├─────────┬──────────────────────────────────────┬─────────────┤
│ Sidebar │                                      │ Arrange     │
│ Outline │   Continuous-scroll canvas            │ panel       │
│ /Pages  │   (pages with shadows, gap)           │ (thumbs +   │
│         │                                      │ drag/rotate)│
├─────────┴──────────────────────────────────────┴─────────────┤
│ Status bar: page 12/48 · zoom 125% · ● unsaved · file path    │
└──────────────────────────────────────────────────────────────┘
```
- **Toolbar** (top): Open, Save, Save As, Export PDF, Page Image, divider, Zoom − / % / +, Fit width, Search (Ctrl+F), Arrange toggle, Preferences.
- **Sidebar** (left): tabs Outline | Pages; searchable outline tree; page thumbnails with rotation/delete state.
- **Canvas** (center): continuous scrolling pages; selection overlay + highlight rectangles for search matches; floating "Copy" chip on selection.
- **Arrange panel** (right, toggleable): drag-to-reorder thumbnails + per-page rotate/delete/duplicate/insert buttons.
- **Status bar** (bottom): current page, zoom %, dirty indicator, file path; click to jump to page.
- **Overlays**: Quick navigation (Ctrl+G), Search results panel, Preferences dialog, Update dialog, Unsaved-changes confirmation — all as centered modals with backdrop blur feel (translucent dark overlay + rounded card).

**Motion & polish:** smooth scrolling (egui `ScrollArea` with inertia), subtle page hover lift, animated sidebar collapse, loading spinner while pages render, empty-state screen ("Open a PDF to begin") with drag-and-drop support.

---

## 6. Project structure

```
opendf/
├── Cargo.toml                 # workspace root / single crate manifest
├── assets/
│   ├── icon.png               # app icon (also used for AppImage)
│   └── fonts/                 # Inter, JetBrains Mono (embedded)
├── src/
│   ├── main.rs                # eframe entry point, window setup, asset loading
│   ├── app.rs                 # top-level App state machine + layout composition
│   ├── ui/
│   │   ├── titlebar.rs        # slim title bar + primary action buttons
│   │   ├── toolbar.rs         # zoom, search, arrange toggle, preferences
│   │   ├── sidebar.rs         # outline tree + page-thumbnail list
│   │   ├── canvas.rs          # continuous scrolling view + selection overlay
│   │   ├── search_bar.rs      # quick navigation / full-text search UI
│   │   ├── arrange.rs         # page arrangement panel (drag/rotate/delete)
│   │   ├── preferences.rs     # settings dialog + live apply
│   │   ├── update_dialog.rs   # update check result modal
│   │   └── statusbar.rs       # bottom bar: page, zoom, dirty, path
│   ├── pdf/
│   │   ├── document.rs        # Document wrapper around pdf_oxide (open/save)
│   │   ├── render.rs          # background rendering + LRU texture cache
│   │   ├── edit.rs            # staged page operations via DocumentEditor
│   │   ├── annotations.rs     # highlight/note model + apply on save
│   │   └── search.rs          # text extraction + match computation (off-thread)
│   ├── state.rs               # AppState: document, edits buffer, dirty flag
│   ├── settings.rs            # preferences load/save (toml)
│   ├── update.rs              # praeco integration + dialog trigger
│   └── clipboard.rs           # arboard wrapper
├── .github/workflows/release.yml   # CI: build AppImage + checksums on tag push
└── PLAN.md                    # this document
```

Single crate (no workspace) to keep the AppImage simple; modules are plain files, not separate crates.

---

## 7. Dependencies (Cargo.toml sketch)

```toml
[dependencies]
eframe = { version = "0.38", features = ["default_fonts"] }   # egui + winit
pdf_oxide = { version = "0.3", features = ["rendering"] }      # PDF engine (pure Rust)
rfd = "0.15"                    # native file dialogs
arboard = "3"                   # clipboard
serde = { version = "1", features = ["derive"] }
toml = "0.8"
directories = "6"                # XDG config dir
praeco = "0.4"                   # in-app updates (signed)
image = "0.25"                   # PNG/JPEG export
log = "0.4" + env_logger        # logging
```
(Exact versions pinned at implementation time; `pdf_oxide` features verified against docs — `rendering` for page rasterization, default modules for extraction/editing.)

---

## 8. AppImage packaging pipeline

1. **Local dev:** `cargo run --release` (or debug build) — no packaging needed.
2. **AppImage build:** `cargo install cargo-appimage` once, then `cargo appimage` → produces `target/release/opendf.AppImage`. The AppDir bundles only the binary + assets; pdf_oxide is pure Rust so there are no C++ runtime deps to ship.
3. **CI release (GitHub Actions):** on tag push, build in a clean Ubuntu runner → produce `opendf-<version>-x86_64.AppImage` + SHA-256 checksum file (+ packslip signature if you want signed releases) → publish to GitHub Releases with notes.
4. **Desktop integration:** the AppImage carries an embedded `.desktop` file and icon; users can double-click it or install via a menu entry / `unpakt`/`anvil-appimage` (optional, not required for v1).
5. **Update flow:** praeco detects the running AppImage path → downloads the new asset from GitHub releases → verifies checksum/signature → replaces in place → restarts. No admin rights needed.

---

## 9. Implementation phases (milestones)

| Phase | Deliverable | Exit criteria |
|-------|-------------|----------------|
| **0 — Scaffold** | Cargo project, eframe window with dark theme shell, empty canvas + status bar | App launches; layout renders; assets load. |
| **1 — Reader core** | Open PDF (native dialog), continuous scrolling view, zoom/fit-width, page rendering cache, sidebar outline+pages tabs, quick navigation (Ctrl+G) | Can open a real PDF and scroll it smoothly with only visible pages rendered. |
| **2 — Search & selection** | Full-text search + highlight overlay; drag-to-select text + copy to clipboard | Ctrl+F finds matches across the document; selecting text copies it correctly. |
| **3 — Editing: arrangement** | Thumbnail panel, drag-to-reorder, rotate/delete/duplicate/insert blank page, staged edits + dirty flag | Reordering pages in the UI and saving produces a reordered PDF. |
| **4 — Editing: annotations & forms** | Highlight/note annotations (staged), form-field filling, metadata editing | Annotations appear on canvas and persist after save; form fields fill and save. |
| **5 — Save / Export** | Ctrl+S in place, Save As dialog, export PDF (full rewrite / flattened), single-page image export at chosen DPI/format | All file operations work end-to-end with confirmation on unsaved changes. |
| **6 — Preferences & polish** | Settings dialog + live apply, theme toggle, smooth scrolling, empty state, drag-and-drop open | App feels premium; preferences persist across restarts. |
| **7 — Updates & release** | praeco integration (startup check + manual), GitHub Actions release pipeline with checksums/signature | Fresh install can update itself from a new tag without admin rights. |

---

## 10. Risks & honest limitations

1. **WYSIWYG text editing of existing content streams is out of scope for v1.** pdf_oxide supports element-level modification (find/replace text, modify images) but a true Adobe-style "edit the words in place" experience requires rewriting fonts and layout — that's a multi-month project on its own. v1 covers: reading, selection+copy, annotations, form filling, page arrangement, metadata editing, export. This is honestly what most open-source PDF editors do today.
2. **tiny-skia rendering fidelity** may lag Adobe/Chrome for complex PDFs (transparency blend modes, spot colors). If that proves unacceptable in practice, the documented upgrade path is pdfium-render + pdfium-bundled (ships a C++ binary inside the AppImage — heavier but pixel-perfect).
3. **Selection geometry** depends on accurate span bounding boxes from pdf_oxide; multi-column and rotated pages need careful coordinate math. Mitigation: test against real documents early (Phase 2), fall back to page-level copy if a match can't be localized.
4. **AppImage + native file dialogs** depend on XDG portals / the desktop environment; `rfd` handles this but some minimal environments may need fallbacks — test in GNOME/KDE and a bare Wayland session.
5. **Update mechanism requires GitHub releases to be published with checksums/signatures** — that's a release-process discipline, not code. praeco enforces verification; it does not create the assets for you.
6. **Slint alternative:** if you choose Slint instead of egui (§2.2), the canvas painting and selection overlay become more work in `.slint` files — budget extra time there.
7. **License note:** pdf_oxide is MIT/Apache-2.0 ✅; cargo-appimage is a build tool (GPL-3.0) but not linked into our binary; Slint has royalty-free and GPL options depending on how you use it — check before commercial distribution if you pick Slint.

---

## 11. What "premium look" means concretely (checklist)

- [ ] Dark default theme with one accent color, light theme available in Preferences
- [ ] Rounded corners + subtle shadows on pages and panels; thin custom scrollbars
- [ ] Embedded Inter/JetBrains Mono fonts; consistent type scale (title / body / caption)
- [ ] Slim title bar with primary actions, not a heavy menu bar
- [ ] Status bar with live page/zoom/dirty state
- [ ] Empty state screen + drag-and-drop open
- [ ] Loading spinner while pages render; placeholder rectangles for unrendered pages
- [ ] Smooth scrolling, hover lift on pages, animated sidebar collapse
- [ ] Floating "Copy" chip on text selection; highlight overlays for search matches
- [ ] Centered modal dialogs (Preferences / Update / Unsaved changes) with translucent backdrop

---

## 12. Summary of decisions

| Decision | Choice | Why |
|----------|--------|-----|
| PDF engine | **pdf_oxide** (pure Rust, `rendering` feature) | One crate: render + extract + search + outline + annotations + page ops + metadata; no C++ runtime to bundle. |
| UI framework | **egui/eframe** | Full painting control for continuous scrolling canvas + selection overlays; single binary; tiny AppImage. (Slint = alternative if you prefer declarative design files.) |
| Packaging | **cargo-appimage** locally, linuxdeploy in CI | Simplest path to a working .AppImage; reproducible release pipeline. |
| Updates | **praeco** | Purpose-built signed self-update for AppImages from GitHub releases; no admin rights needed. |
| File dialogs / clipboard / settings | rfd / arboard / serde+toml+directories | Standard, well-maintained crates. |
| Editing scope (v1) | Reading + selection/copy + annotations + forms + page arrangement + metadata + export | Honest v1; WYSIWYG text rewriting deferred to a later phase. |
