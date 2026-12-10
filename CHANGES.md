# v108: comment no longer blinks when zoomed out / in

* **Blinking fixed:** with the comment zoomed (e.g. 75 % or 50 %) and a picture in it, the comment flickered. Cause: a feedback loop, not the portable build. The zoomed
  comment was sized to exactly the panel; rounding made it a fraction of a pixel too big, a scrollbar appeared, the panel got narrower, the picture (fit to the
  width) changed height, the scrollbar disappeared again, and so on every frame. Now: the scrollbar space is reserved (`scrollbar-gutter: stable`), the zoomed-out
  size keeps a 1-2 px margin, unchanged sizes are not rewritten, and the panel is re-laid out only when its real size changed (once per frame).
* No option, setting or behaviour changed: comment zoom, "paste fits the box", and resize up to the original resolution work as before.

# v103: pasted web-page links no longer become pictures

* **Paste ignores web pages:** when you paste from ChatGPT, only real picture links are turned into pictures. A link to a web PAGE (the site name under a figure,
  e.g. clinicalpub.com) is no longer opened to fetch its preview picture. The *Links to pictures* button still does that, but only when you press it.
* **ChatGPT picture links:** `images.openai.com` links are now recognised as pictures directly.
* **No duplicate pictures:** if the same picture address is in the paste twice (the picture and a link to it, or two markdown copies), it is embedded once.
* Tested here: syntax of both scripts. NOT tested against a real ChatGPT clipboard (no internet here).
* **Comment box can be resized in a small window:** when the window is narrow (under 820 px) the comment panel sits under the page and had no resize handle at all.
  It now has a handle on its top edge: drag up for a taller comment box, down for a shorter one (the page keeps at least about 120 px). The picture
  editor box inside can shrink to 60 px, and the panel scrolls if its content does not fit. The height goes back to normal when the window is widened.

# v102: B: bolds only up to the colon again

* The comment button **B:** is back to bolding only the label up to and including the colon ("Step 1:", "Dose:"). Nothing after the colon is bolded
  (the v98 "to the end of the sentence" behaviour was removed on request). "Underline all bold text" next to it follows the bold, so it underlines only that part too.

# v101: picture sharpening only for picture pages

* The 2x-and-average sharpening (v95) was used for any page that held any picture. Because it also redraws the page's text at 2x, a text page with a small
  logo could lose the sharp LCD text look. It is now used only when the pictures cover at least 25 % of the page (scans, figures); other pages are drawn
  exactly as before. (pictures' area is worked out from the page's drawing commands; if that fails the normal drawing is used)

# v100: the left part of a zoomed page is no longer cut off

* At a zoom where the page is wider than the window (e.g. 154%), the left side of the page was cut off and could not be scrolled to: list numbers (1. 2. 3.),
  indents, the first letters of lines and the page border were missing, while Edge shows them. Cause: the pages were centred with `align-items: center`, and a
  centred item that is wider than its box overflows on both sides, but only the right side is scrollable. Pages are now centred with auto margins and the page
  area is as wide as the widest page, so the whole page can be scrolled into view (left edge at scroll position 0, like Edge).
* Includes v95-v99.

# v99: double-click with Ctrl, and Ctrl-multi-select bold in comments

* **Double-click picks the word, also with Ctrl held.** The whole-word double-click was switched off whenever Ctrl was down, so the browser's own double-click took
  over and could select a whole line / sentence of the page's text. Ctrl+double-click now selects just that word and adds it to the other selections.
* **Comment editor, several selected pieces (Ctrl+select) then Bold / Underline / Italic / size / font:** some pieces were skipped when the words sat in the same
  paragraph. Chrome's bold splits a text node by moving its first part into a NEW node, which wrecked the earlier selection Ranges inside the same node.
  The pieces are now remembered as character positions in the comment and each one gets a fresh selection just before it is changed. Delete / Backspace keep
  the old way (last piece first), which is safe for removing text.
* Includes v95-v98 (picture sharpness, native scrolling, GPU switches, Cancel discards comment edits, B: bolds to the end of the sentence).

# v98: "B:" bolds the rest of the sentence after the colon too

* The comment button **B:** (Bold every text that ends with a colon) now bolds from the start of the label, through the colon, to the END of that sentence
  (a full stop / ! / ? / ; followed by a space, or the end of the line). Before it stopped at the colon. "Dose: 5 mg Route: oral" is bold as one piece.
  A colon at the very end of a line (a heading like "Causes:") still bolds only up to the colon. Full stops after e.g. / i.e. / vs. / Fig. / No. / Dr. do not end the sentence.
* **Underline all bold text** (next to it) needs no change: it underlines every bold piece, so the new bold part is underlined too.
* Pressing B: again still takes the bold off, and Undo still works. The e2e test was updated for the new result.

# v97: Cancel really cancels a comment

* **Cancel** in the comment editor now discards every change made since the comment was opened (or last saved) and closes it. The saved comment stays exactly as it
  was (text, pictures, colour, name). Before, Cancel was refused while there were unsaved changes, so the only way out was Save, which kept the mistake.
  A new comment that was never saved is dropped together with its pin.
* The X button and Esc still ask you to Save first (they are easy to hit by accident); the message now says "press Save to keep them, or Cancel to throw them away".
* Includes the v95 (picture sharpness, native scrolling) and v96 (GPU switches) changes.

# v96: graphics card for the page canvas

* `main.js` now turns on GPU rasterisation, ignores Chromium's GPU blocklist, enables zero-copy and canvas out-of-process rasterisation (the same
  things Chrome/Edge rely on), so pdf.js' canvas drawing is done by the GPU process instead of the page's main thread.
  Opt out with the environment variable `PDFEDITOR_NO_GPU_FLAGS=1`. The real GPU status is written to `main.log` (line "GPU status:") at every start.
* Rendering code is unchanged from v95, so page quality is exactly the same.

# v95: Edge-like picture sharpness and native scrolling

* **Sharper pictures / scanned pages:** a page that holds pictures is drawn at 2x and averaged down (2x2 box filter) to the exact screen size, instead of pdf.js's
  soft bilinear shrink. Text-only pages are drawn as before. Print/export drawing is unchanged.
* **Scrolling:** the mouse-wheel / touchpad scroll is now the browser's own (smooth, off the main thread). Before, the app cancelled every wheel event and moved the
  page itself in JavaScript, so any page drawing froze the scroll. To get the old slowed wheel back set `NATIVE_WHEEL = false` in `final.html`.
* **No page drawing in the middle of a scroll:** while you scroll, at most one page is drawn per 350 ms; the rest wait until you stop (120 ms).
* `PRELOAD_ALL` is now false (4 pages ahead/behind are drawn in idle time instead of the whole file). Set it to true to preload everything.
* Finding the current page on scroll uses a binary search (a few layout reads instead of one per page). Page shadow made lighter (cheaper to composite).

# v85: sharper pages and smoother scrolling (Edge-like)

* **Clarity:** each page is now drawn at exactly the size the screen needs. The page width/height is snapped to whole device pixels so the bitmap maps 1:1
  (no resampling). Before, a bitmap up to 5% too small was kept and stretched by the browser (soft text), and a bigger one was shrunk (shimmer).
  Pages are drawn on an opaque canvas, which lets Chromium use sharper (LCD) text anti-aliasing, and the render cap went from 3600 to 4096 px.
* **Smoothness:** after a PDF opens, ALL its pages are drawn one after another in idle time (nearest to you first) and kept, so scrolling finds every page
  already drawn. Visible pages always go first. To turn this off set `PRELOAD_ALL = false` in `final.html` (then only 6 pages around you are preloaded).
* Rendered pages stay in memory until about 6 GB is used (farthest-from-you first). Before, anything that left the 1200 px zone was thrown away and had to be drawn again.
* **Zoom:** the sharp redraw now starts 60 ms after you zoom (was 220 ms). Pages really on the screen are drawn before pages that are only near it, and a background
  render that is running is stopped at once when an on-screen page needs drawing (it is redone later in idle time).
* **Pictures in comments are much smaller (PDF size):** every picture that goes into a comment (paste, file, drag, downloaded link, crop) is now encoded as
  lossy WebP (keeps transparency) at the same pixel size (longest side still up to 900 px), or as PNG only when the PNG is already small / not bigger
  (flat diagrams, text). Before it was a 300-600 KB PNG per picture. A big picture gets a slightly lower quality step until it is about 110 KB or less.
  The hidden formatted copy of the comments inside the PDF is now stored as plain text (`RichCommentsJ*`) instead of base64 of base64, which was another +33 %.
  Files saved by v84 and earlier are still read. A file saved by v85 keeps the formatted comments only in v85 or newer.
* **Old big pictures shrink on the next Save PDF:** any picture over about 90 KB that is already in your comments is re-encoded (same size on screen) when you
  press Save PDF; a toast tells how many and how much smaller. Tested: a 2.5 MB PNG comment picture -> 101 KB saved PDF, text with ( ) \ and non-English letters came back unchanged.
* **No source link under the picture:** after a paste, a web link that sits alone on its line right under (or beside) an embedded picture is removed.
  Links inside a sentence are left alone. If a link has no picture it stays a link. Same for the *Links to pictures* button.
* **No second picture (site preview / logo) after a pasted figure:** an AI chat copies a figure as the picture + a *title* link + a *site name* link. The
  site-name link used to get its own picture (the site's preview image or logo, e.g. the Rx Vaistine logo) and kept its link. Now links that directly follow a picture
  (only spaces / line breaks between) are treated as that picture's caption: they get no preview picture and, when each is alone on its line, they are removed
  after the picture is embedded. A picture made from a link still removes only its own link. A link in a sentence, or one with other text around it, is untouched.
* **New comment button: Remove all pictures** (comment toolbar only, right after *Links to pictures*; picture icon with a slash). Press it: every picture of the
  open comment is taken out of view and the button shows as ON. Press it again (or *Undo* in the message) and they all come back in the same places; text you
  typed in between is kept. Until you press the comment's **Save**, nothing is deleted; Save while it is ON deletes the pictures for good. Opening or closing a
  comment resets it. Nothing outside the comment editor changed.
* **New comment button: Bold every text that ends with a colon** (comment toolbar only, next to *Underline all bold text*; shows **B:**). Checked first: there was
  no such option before (only *Underline all bold text*). A "label" is the text of a line (paragraph, list item, table cell, or a line ended by a line break)
  from its start, or from the last sentence end (. ! ? ;) before it, up to and including a colon that is followed by a space or the end of the line, e.g.
  *Step 1:*, *Causes:*, *The main steps are:*. Not labels: *10:30*, *https://...*. Only the first colon of a stretch counts (*Dose: 5 mg Route: oral* -> just *Dose:*).
  Text that is already bold or a heading is left alone. Press again and the bold is taken off those labels (this also removes bold you had added to a label
  yourself, like *Underline all bold text* does); the message has an **Undo** button both ways. Only a bold tag is added or removed, nothing else in the comment changes.
* Browser test for pasted links updated (it was out of date since v84 and failed before this change): 27 of 27 pass.

* Unchanged: every tool, option, highlight, comment, OCR, saving, wheel-scroll speed. Only the page picture code (`runPaint`, `paintPage`, `currentWidth`, `layoutOnePage`) changed.
* Tested here: syntax, 34 unit tests, 26 of 27 browser tests (the 1 failure, pasted AI-chat links, fails the same way on v84 here: it needs real websites).
  NOT tested: real scrolling feel and sharpness on your PC / your PDFs. If a very large scan PDF feels heavy, set `PRELOAD_ALL = false` or lower `BITMAP_BUDGET` in `final.html`.

# v84: Double click moved to AI translate settings, smaller highlight cursor

* The **Double click** option (select / highlight the whole word) is now in **AI translate settings** (gear button). It is no longer in the Highlight options
  or the right-click menu. Same setting (`pdfEditor.dblClickWord`, on by default, kept as saved); it applies immediately when ticked.
* The Highlight tool's I-beam cursor is about 15% smaller (20x28 -> 17x24 px, hotspot moved to the new centre).
* **Page counter:** scrolled to the bottom of a 20-page PDF it showed 19 (the last page can't scroll up to the top of the viewer). At the very bottom it now shows the last page.
* **Links to pictures (comments)** - everything that kept a pasted link a link is fixed:
  * Links **inside a sentence** now get their picture too (on its own line at the end of that paragraph, so the sentence is not split). Bare `https://...`
    text and markdown `[title](url)` are turned into links first, so they are covered as well.
  * **No limit** on the number of links (it was 8 per paste). Downloads run 4 at a time; the same address twice is downloaded once.
  * **New button** in the comment toolbar (next to Insert image): *Links to pictures*. Works on a comment that is already there or saved, and skips links that
    already have a picture, so pressing it twice never doubles them. It says how many pictures it added.
  * **Pages without og:image** now fall back to the page's touch icon, then its first real pictures, then the small site icon.
  * **Sites that block the request** get a second try as a link-preview bot (many sites serve their preview tags to that). An address that turns out to be a
    picture itself (no .png/.jpg ending) is downloaded directly.
  * Still not possible: pages that need a login, and pages with no picture at all (the link just stays a link). Shown in the result message.
  * Tested here: 12 unit tests incl. new bot/fallback/direct-picture cases (34 pass); link logic in headless Chromium with a stubbed downloader
    (in-sentence, loose text, markdown, 12 links, failed link, same link twice, button twice on a saved-style comment). NOT tested with real websites or the built exe.
* Not run here: the browser (e2e) tests - they still find `#hlDblClickChk`, which kept its id. Script syntax checked only.

# v83: drag selects word by word (with the Double click option on)

* With **Double click** on, a normal press-and-drag over text now grows word by word: the first word you press on is selected whole, and the selection
  ends at the end (or start, when dragging backwards) of the word under the pointer. In the Highlight tool the dragged words become the highlight.
  Double-click, hold and drag already did this (v81/v82). With the option **off** a drag is letter-exact again (browser behaviour).
* Tested here (headless Chromium): plain drag from the middle of one word to the middle of the third selects the three whole words and highlights them;
  option off selects exact letters; double-click-hold-drag selects word by word. NOT tested with the real pdf.js 3.11 / your PDFs.

# v82: Double click fix (it started a brush stroke instead of taking the word)

* The Highlight tool starts its own freehand brush the moment the mouse goes down, unless the pointer is exactly on a text box; v81 only reacted
  to mouse events on an exact hit, so a double-click a little off the letters (or on scanned/OCR text with *Free-draw on OCR text* on) drew a stroke from the cursor.
* Now the double-click is recognised on pointer-down (two presses within 0.5 s and 8 px), before the brush and before the browser's own selection:
  the whole word is selected (and highlighted with the Highlight tool) when the click is on the text **or within about 3/4 of a line height of it**.
  With *Free-draw on OCR text* on, a double-click now takes the word; dragging still draws freehand.
* Not handled (left as before): rotated pages, clicks on pins / buttons / text boxes, touch.
* Tested here (headless Chromium): select tool, Highlight tool, click just off the letters, scanned-text + free-draw on, option off/on remembered.
  NOT tested with the real pdf.js 3.11 / your PDFs.

# v81: "Swap double / triple click" removed, new "Double click" option

* **Removed:** the *Swap double / triple click* checkbox (Highlight options), its right-click menu item and all its code (`swapSel`, `clickUnit`, `swapSelApply`).
  The old saved setting (`pdfEditor.swapDblTripleClick`) is simply ignored.
* **New: Double click** (checkbox in the Highlight options and the same item in the right-click menu on an empty spot of the page; remembered in
  `pdfEditor.dblClickWord`; **on by default**).
  On: double-click on text selects the **whole word** under the pointer, also when the PDF stores that word in several text pieces; with the Highlight tool
  the word is highlighted when you release the click; with no tool the word stays selected (to copy). Holding the second click and dragging extends by whole words.
  Clicking white space, a double-click while holding Shift/Ctrl/Alt, and triple-click keep the browser's normal behaviour. Off = browser behaviour for everything.
* Tested here (headless Chromium): word selected with the select tool, word highlighted with the Highlight tool (highlight width matches the word), option off/on remembered.
  NOT tested: dragging after the double-click, words split over several text pieces, scanned (OCR) pages.

# v80: pasted ChatGPT sources show their picture, not just a link

Pasting text from ChatGPT into a comment brought the picture block along only as links (the source's title, e.g. "Embryonic Stem Cell - About Stem Cells").
Those are links to web *pages*, not picture files, so the old "link -> picture" step (which needs an address ending in .png/.jpg or an OpenAI file address) skipped them.

- New: right after a paste, a page link that sits alone on its line (nothing else but a number) is opened by the desktop app, its preview picture
  (og:image / twitter:image / image_src) is downloaded and embedded above the link. The link stays below the picture as the source.
- If the page has no picture or cannot be reached, nothing changes (the link stays a link, no empty box).
- Links inside a sentence ("see <link> for more") are never touched; at most 8 per paste; only on paste, never at Save.
- Same safety rules as the existing downloader (http/https, public addresses only, checked on every redirect and at connect time, 6 redirects, 15 s;
  the page is read up to 1.5 MB, the picture up to 15 MB). New IPC `fetch-page-image` (main.js, preload.js, lib/imageProxy.js `fetchPageImage`).
- Tests: 34 unit (new: page -> og:image, redirects, refusals), 26 browser flows (new: pasted source links). NOT tested against a real ChatGPT clipboard
  (no internet here); if a paste still shows only links, F12 -> Console: `navigator.clipboard.read()` output of the text/html part would show what ChatGPT copied.

## Recent PDFs on the home screen
- When no PDF is open, the start screen now lists the PDFs you opened before (newest first, with folder and time). Click one to open it; Ctrl+S saves back into that same file.
- The list is stored in `recent-files.json` in the app's data folder (survives restarts), keeps 12 entries, and is filled by Open, Open with / double-click, drag and drop, second launches and Save As.
- Files that moved or were deleted show as "Not found"; each row has a remove button and there is "Clear list".
- Safety: the page can only open paths that are in this list (`recent-open`); other files still need the Open dialog, drop or Open with.
- New: `lib/recent.js`; IPC `recent-list/-open/-remove/-clear`; tests in `test/unit.test.js` and `test/e2e/e2e.test.js`.

# Update 1.5.0

* **New comment: cursor is in the text box at once.** After pinning a new comment the text cursor is placed inside the comment box (and kept there while the panel settles),
  so Ctrl+V / typing works immediately. Opening an already-saved comment no longer moves the cursor into the box.
* **Slightly slower page scrolling.** Mouse wheel / touchpad scrolling of the pages is about 30% slower, with a short glide for wheel notches. Change `WHEEL_SCROLL_FACTOR` (1 = normal) in `app/final.html`.

# Update 1.4.1

* **Highlight cursor.** The round colour circle that followed the pointer is gone. The cursor itself (a text I-beam) is now drawn in the selected highlight colour,
  with a dark outline and a white halo so it shows on light and dark pages. It changes as soon as another colour is picked (toolbar swatches or right-click menu).

# Update 1.4.0

* **Double-click and triple-click swapped in the Highlight tool.** Double-click now highlights the whole piece of text under the pointer (what triple-click used to do),
  triple-click highlights just the word (what double-click used to do); holding the last click and dragging keeps extending by that same unit.
  Switch: the **Swap double / triple click** checkbox in the Highlight options, or the same item in the right-click menu. Remembered; on by default, untick for the old behaviour.
  (`app/final.html`: `swapSel`, `clickUnit`, `swapSelApply`.) Checked with real pdf.js 3.11.174 in headless Chromium.

# Update 1.3.0

* **Rotate page button** (toolbar, next to the zoom buttons; shortcut **R**). Click = turn the current page 90\u00b0 clockwise; Shift+click (or Shift+R) = counter-clockwise;
  Alt+click = turn all pages. The whole page, with its notes, turns on screen, and on **Save** the turn is added to the page's own rotation, so every PDF viewer shows it.
  It is part of undo/redo and of the unsaved-changes state. A rotated page is view-only for adding/editing notes (rotate it back to 0\u00b0 first); existing notes still open.
  (`app/final.html`: `applyPageRotation`, `rotatePages`, export step in `buildExportedPdf`.)

# Update 1.2.2

* **Pasted image links become real pictures.** When a chat's copy button gives only the picture's *link* (an `<a>` link, a bare URL, or markdown `![alt](url)`),
  the comment box now turns it back into an image in the same spot in the text, downloads it through the desktop downloader and embeds it in the comment.
  If a link turns out not to be a picture, it is put back as a normal link. (`app/final.html`, `cmtLinksToImages` / `cmtRestoreFailedLinks`.)

# Update 1.2.1

* **Translate popup: hide arrow.** A new arrow (^) at the left of the popup's buttons hides all the options (Model row and the font / size / background row, plus the Aa button),
  leaving just the translated text and the chat box. Click it again (it points down while hidden) to bring them back. The choice is remembered.

# Update 1.2.0

* **Tabs in the title bar (like a browser).** The separate "PDF Editor" title strip is gone: the tab strip now sits in that space, and the Windows
  minimise / maximise / close buttons float at the right end, coloured to match the tab strip (they follow the light/dark theme). Empty space in the
  tab strip drags the window; double-click it to maximise / restore. Saves one row of screen height.
  (`main.js` titleBarStyle + titleBarOverlay, `set-titlebar-colors` IPC, `html.desktop-titlebar` CSS.)
  Checked with the real Electron 33 on a virtual screen: unit tests 32/32, tab strip and window buttons render in the title bar.

# Update 1.1.0

* `app/final.html` is now the v71 editor (v70 plus **comment names**: a Name box inside the comment toolbar, hidden by the toolbar arrow;
  hovering a pin shows its name above it; names are also stored inside the saved PDF). The desktop-app changes below were re-applied on top of it.
* **Fixed Scan text (OCR) in the desktop app:** the OCR worker was given relative file paths, which are invalid inside a worker started from a blob URL
  ("importScripts ... is invalid"). They are now absolute `app://` URLs (also in `scripts/selftest-page.js`). Found by running the real Electron `--selftest`.
* Added `package-lock.json` (real, resolved versions: electron 33.4.11, electron-builder 25.1.8) so GitHub builds are repeatable (`npm ci`).
* GitHub workflow: caches npm, runs the unit tests, builds installer + portable exe, installs the installer on the runner and checks the "Open with" registry entries,
  and on a `v*` tag publishes a GitHub Release.
* Verified here with the real Electron 33 under a virtual display: `npm test` (32 passed) and `npm run selftest` (9 of 9 checks, including offline OCR).
  The final Windows installer step (NSIS, needs Windows or Wine) could not run here; the workflow's Windows runner does it.

# What changed, and what is untested

## Replaced
| Old | New |
|---|---|
| serve.ps1 (local HTTP server, port 8743) | `main.js`: files served over the private `app://pdfeditor/` scheme (constant origin, so localStorage, fetch, workers and WebAssembly OCR work) |
| launch.vbs + PDFEditor.exe launcher + wscript | one Electron exe; single-instance lock; second launch -> new tab in the running window, window restored if minimized and raised |
| `/__openfile` + `/__savefile` + one-time keys | real file paths: native Open / Save As dialogs, Ctrl+S writes via temp file + rename into the original; only PDFs the user chose can be read/written |
| `/__poll`, `/__handoff`, `/__front` | Electron `second-instance` + IPC |
| `/__img` image proxy | `lib/imageProxy.js`: same rules (http/https, public addresses only, checked on every redirect and at connect time, 6 redirects, 15 s, image/* only, 15 MB) |
| `/__open` (open attachment) | IPC -> temp file -> `shell.openPath` |
| download-vendor-files.ps1 (CDN download at install) | npm packages copied into `app/vendor/` at build time; the installer contains everything |
| install.bat/ps1, uninstall.*, IExpress | electron-builder NSIS installer + portable exe; `build/installer.nsh` registers Open with / Default-apps capability exactly as install.ps1 did |
| Edge `--app` flags | window opens maximized; background throttling / occlusion switches kept so Scan text keeps running behind other windows |

## Changes inside final.html (only these, 5 places)
1. `<script src="electron-bridge.js">` added (gives the app the same `showOpenFilePicker` / `showSaveFilePicker` / drop-handle API it used in Edge, backed by native dialogs and real paths).
2. `isLocalServer()` now means "running in the desktop app" (shows Open instead of Download for attachments).
3. `openLocally()` (attachments) calls the desktop app instead of `/__open`.
4. Pasted-figure downloader calls the desktop app instead of `/__img`.
5. The "Open with" token/polling block is replaced by "desktop app hands over a file path".
Everything else is byte-for-byte unchanged. localStorage keys, the `name|size` tab key, and the PDF save format are untouched.

## Behaviour differences you may notice
* **Settings do not carry over automatically** (different browser profile). See the migration steps in README.
* Closing the window with unsaved changes shows a native "You have unsaved changes - Leave / Stay" box (Edge showed its own generic prompt).
* Attachments of program types (.exe .bat .cmd .ps1 .vbs .js .msi .scr .lnk .jar etc.) are no longer launched from "Open" (the old server would launch anything). Change `BLOCKED_EXT` in `lib/fileio.js` if you disagree.
* Direct fetches from the page are limited by a Content-Security-Policy to the app itself, Google's Gemini API and Google Fonts; remote pictures pasted into comments therefore always go through the desktop downloader.
* Right-click in text boxes shows an Edit menu with spelling suggestions (Electron has no default one). Ctrl+/- / Ctrl+0 browser zoom, F5/Ctrl+R reload and F12 dev tools are re-added.
* The UI fonts (Instrument Sans, Newsreader) are still requested from Google Fonts as before, with system-font fallback offline. Not a function dependency; to make it 100% offline, bundle those two fonts and edit the `<link>` on line 14 of `final.html`.

## Tested (here, Linux, headless Chromium + Node 22; `npm test`, `npm run test:e2e`)
* 32 unit tests: atomic write, refusal of non-PDF data, locked/failed write cleanup, argv parsing, path-traversal guard, MIME (wasm), image downloader (redirects, loops, size, non-image, private/loopback/link-local refusal), and the real `main.js` on a mocked Electron: single-instance lock, queueing until the page is ready, second launch -> new tab / same tab / restore+raise, IPC permission gating (other senders, un-chosen paths), Save As path, drop grant, attachment rules, unsaved-close dialog, permission handler, app:// responses + CSP, settings import.
* 19 browser flows with the shipped `final.html`, `electron-bridge.js`, CSP and `main.js`: open from command line, second launch (new tab, already-open tab), Open button, comment add -> dirty state -> Ctrl+S in place -> file re-checked with pikepdf and pypdf (valid, comment present) -> reopen shows the pin, unsaved-comment blocking (tab switch, tab close, Esc, window close), Ctrl+Shift+S then Ctrl+S goes to the new file and not the original, cancelled dialogs, tab drag reorder, drag-and-drop with in-place save, non-PDF drop, attachment open, pasted web figure embedded through the downloader, closing all tabs, no requests leaving the app, no CSP violations.

## NOT tested (could not be, in this sandbox: no Windows, no Electron binary, no internet)
* **Electron itself and electron-builder / NSIS**: nothing was built or launched. `package.json` build config, `build/installer.nsh`, the app:// scheme registration, preload/contextBridge (incl. `webUtils.getPathForFile` for drops and Uint8Array over IPC), `will-prevent-unload`, window maximize/raise (`setAlwaysOnTop` trick), taskbar identity/pinning, "Open with" registration, installer/uninstaller, portable exe. Package versions (`electron ^33.2.1`, `electron-builder ^25.1.8`, pinned libs) are from memory; no lock file was generated.
* **The shipped pdf.js 3.11.174, tesseract.js, OCR/Scan text, pdf rendering fidelity**: not available offline here. Browser tests used pdfjs-dist 5.x wrapped as a v3 stand-in. `npm run selftest` on your PC checks real pdf.js, pdf-lib and offline OCR in 10 s. Run it first.
* Real Windows file locking (Acrobat holding a file) - simulated only as a failed write; Windows rename-over-open-file semantics are untested.
* Translate/AI (needs your key + internet), highlight/draw/text-tool visuals, Lock - their code is unchanged and not re-verified.
* Drag/drop of an actual Explorer file (synthetic drop used), clipboard permissions in Electron, spell-check menu.

## Fix: drag area + real installer
- **No PDF open = no way to move the window.** The global `[hidden]{display:none!important}` hid the tab strip (which is the title bar)
  when no tabs were open. In the desktop app the strip is now always shown, so the empty area is a drag handle.
- **Installer only "opened the editor".** The NSIS installer was `oneClick` (silent, no wizard, launches the app when done), and the
  GitHub artifact also contained the Portable exe, which never installs. Now `oneClick: false` (setup wizard with install folder,
  shortcuts, "Run PDF Editor" checkbox), and the workflow publishes `PDFEditor-INSTALLER` and `PDFEditor-Portable-no-install` separately.

## Perf: zoom and page loading
- Zoom no longer re-lays-out every page with a forced reflow per page; the width is computed once and pen strokes / free highlights /
  text boxes are rebuilt only for pages near the screen (others on demand).
- Ctrl+wheel / pinch zoom is applied once per frame instead of once per wheel event (and small pinch steps no longer round to nothing).
- Pages that scroll far away cancel their pending render (so the page you stopped on is painted first) and, in PDFs of 9+ pages,
  free their bitmap to save memory.

## Comment pictures: per-picture "Original res" + zoom inside the comment
- New **Original res** button on the picture toolbar (click a picture in a comment). It puts only that picture back to its full original pixels
  (on-screen size does not change) and marks it `data-orig="1"`; Save PDF no longer shrinks it and the size limits are lifted for it.
  Press again to return to the normal reduced (900 px) picture. Pictures added/pasted in this session use the original file kept in memory;
  for a picture from an older file the button asks you to choose the original image file. Crop keeps full resolution for such pictures.
  Every other picture keeps the old behaviour (reduced to 900 px, shrunk on save).
- **Zoom the comment** with a touchpad pinch or Ctrl + scroll while the pointer is over the comment panel (50%-400%). A % badge appears; click it to reset.
  The zoom is remembered (`pdfEditor.cmtZoom`) and only affects the comment panel, not the PDF page zoom.
- Note: original-resolution pictures make the PDF bigger, and the browser's autosave storage (about 5 MB) may be too small for them; Save PDF still works.

## Resolution slider + typeable page size
- Picture toolbar (click a picture in a comment): new **resolution slider** (10-100%). 100% = original pixels; release the slider to apply. Per picture only, on-screen size unchanged,
  always resampled from the true original (kept in memory this session; for older pictures the current pixels are the 100% mark). Saved as-is (not shrunk on Save PDF).
- The page size box in the toolbar (`100%`) is now a real input: type a number (e.g. 150 or 150%) and press Enter / Tab. 50-300%; invalid text is ignored; Esc cancels. +/- buttons and Ctrl+wheel still work.

## Comment zoom is now a true zoom
- Pinch / Ctrl+scroll in the comment panel scales text and pictures without re-wrapping them to the panel: what no longer fits is scrolled
  (both directions) inside the comment. Zooms around the pointer. At 100% nothing changes. Zoom range 50%-400%.

## Pictures fit the comment panel; two-finger pan when zoomed
- New pictures are inserted at their full (reduced, max 900 px) width instead of being capped at 360 px, and always fit the comment panel:
  narrower panel -> picture shrinks, wider panel -> it grows back, never beyond its saved width. Pictures already saved keep their saved width.
- While the comment is zoomed, a two-finger swipe on the touchpad (or Shift + wheel) moves the view around inside the comment.
