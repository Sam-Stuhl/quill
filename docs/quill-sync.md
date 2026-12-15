# Quill sync: the iPad and a folder on the mini

Sam is moving from Notability to Quill (this fork). Quill sync keeps a folder on
the Mac mini current with what he writes, within seconds, and delivers anything
put in that folder's inbox to Quill without an import step. It is separate from
notasync (Notability to Drive to the vault), which it does not touch.

Status: plan written and implemented 2026-11-06. Measurements are at the end.

## How Quill stores and syncs today

- **Notes on disk.** Each note is `<path>.sbn2` (BSON: pages, strokes, text,
  image references) plus numbered assets `<path>.sbn2.0`, `.1`, ... (images and
  imported PDFs, one file each) and a thumbnail `<path>.sbn2.p` (PNG). They live
  under the app's documents directory, `Quill/`, in the same folder tree Sam
  sees in the app. `.sba` is a zip of one note and its assets.
- **Previews.** The file browser shows each note's `.sbn2.p`, and "No preview
  available" when there is none. Only the editor wrote one, a few seconds after
  an edit, so every note that was never opened and edited had none: the 339 from
  Notability (`import_notability.py` and the restore from `.quill/store` copy
  `.sbn2` files only), anything dropped in `Inbox/`, and any note written before
  thumbnails existed (2026-11-20: 13 of 350 notes in `.quill/store` had one).
  Thumbnails do sync back (they are uploaded like any note file, so the mirror
  holds them), but the mini cannot draw one, since only the app renders strokes.
  Fixed in the app (2026-11-20): `QuillImport.writeThumbnail` draws the first
  page the editor's way, headless; an inbox import calls it right after the note
  is written, and every reconcile (start and resume) draws a preview for each
  note that lacks one, one at a time in the background. The drawn `.p` is
  uploaded to the mini like the rest, and the file browser card refreshes when it
  lands (`.sbn2.p` writes now count as a change to the note).
- **Saving.** The editor saves `autosaveDelay` after the last change (10 s by
  default), never while the pen is down, and on leaving the note. It does not
  save when the app goes to the background.
- **Nextcloud sync.** Every file write enqueues an upload. Paths and contents are
  AES-encrypted with a key derived from the encryption password (`.sbe` files
  under `Quill/` on the server), so the server never sees a readable file.
  Downloads happen only at app start, on pull to refresh and when a note is opened
  in "watching server" mode. There is no push and no PDF anywhere in the
  pipeline.

So Nextcloud as the transport would mean a mini worker holding Sam's encryption
password, decrypting, and rendering `.sbn2` to PDF without Flutter (the strokes
are only drawn by the app's own renderer), and inbound files would sit on the
server until Sam pulled to refresh. That fails the "within seconds" and "readable
files" requirements, so it is rejected.

## Design

The app does what only it can do (render a note to PDF, build a note from a PDF)
and talks to a small service on the mini over Tailscale.

```
iPad: Quill                                    mini (sam): quill-sync
  editor save ──► FileManager.writeFile ──►      PUT /v1/file   ─► .quill/store/<path>.sbn2(.N|.p)
                    QuillSync queue      ──►      PUT /v1/pdf    ─► Notes/<path>.pdf
                    (persisted, retried)  ──►      DELETE /v1/file ─► .quill/trash/
                  ◄── long poll GET /v1/inbox ◄── Inbox/<folder>/<file> (watched)
  headless import (PDF, image, sbn2, sba) ──►     POST /v1/inbox/<id>/ack ─► .quill/delivered/
```

- **Client** (`lib/data/quill_sync/`): hooks `FileManager.writeFile`,
  `moveFile` and `deleteFile`. Every change to a note's files is queued by path
  (the queue holds the latest operation per path, persisted as JSON, so it
  survives a crash or a kill) and uploaded in full; a PDF of the note is rendered
  with the app's own exporter (`EditorExporter.generatePdf`, headless) and
  uploaded once the note has had no save for 2 s, so a render never runs
  between strokes. Pen strokes are vectors in the PDF, so a page's screenshot
  (background, images, pencil and highlighter) is kept as a JPEG, compressed
  off the main thread, and reused until it changes: a render while writing
  costs about the strokes alone (a cached page: 3 ms against 928 ms fresh, on
  the MacBook). Rendering every page on every save made writing choppy
  (2026-11-07). The render goes one page at a time
  (`EditorExporter.generatePdfLowMemory`), each page's bitmaps freed once it is
  drawn: holding every page raw (about 20 MB each) got the app killed by iOS on
  long notes. A note imported from a PDF is not rendered at all: the PDF itself
  is uploaded as its PDF. A long poll on the inbox delivers new files the
  moment they appear, and delete requests from the mini (`server.py delete
  NOTE...`, kept in `.quill/delete-requests.json`): the app deletes the note,
  which sends it to the server's trash like any delete, and acks with
  `POST /v1/deletes/<id>/ack`. On every start and resume it reconciles against the
  server's manifest, which backfills notes written before sync existed and anything
  a lost queue missed.
- **Server** (`quill-sync/server.py`): Python standard library only, a
  LaunchAgent in the `sam` account on loopback `127.0.0.1:8796`, published to the
  tailnet over HTTPS by `tailscale serve --https=8796`
  (`https://sams-mac-mini.tail2add23.ts.net:8796`). HTTPS because iOS App
  Transport Security refuses plain HTTP, and tailnet only like every other `sam`
  service. A bearer token on top (`~/.config/quill-sync/token`, compiled into the
  app at install time from a mode 600 file, never an argument).
- **Faster saves.** The fork's autosave default drops from 10 s to 1 s after the
  last stroke, with a cap so continuous writing still saves every 4 s. A race in
  upstream's save (a stroke added while a save was being written was marked saved
  and never written) is fixed, and the editor now saves when the app goes to the
  background.

Why not sync the folder directly (Syncthing, Files app): iOS gives no app a
background folder sync it controls, the app's own files are not a folder another
app can watch, and the PDF still has to come from Quill.

### Folder layout on the mini

`~/quill` (local disk; the NAS is never a live sync target):

| Path | What | Written by |
| --- | --- | --- |
| `Notes/<folders>/<note>.pdf` | One PDF per note, same folders as in Quill, current within seconds. Read only (mode 444); edits here would be overwritten. | the service |
| `Inbox/<folders>/<file>` | Drop zone. A PDF, image (png, jpg, jpeg, gif, webp, heic), `.sbn2` or `.sba` put here appears in Quill in the same folder (`Inbox/School/hw.pdf` becomes the note `/School/hw`), then moves out. | Sam, agents, `quill-sync put` |
| `.quill/store/` | Native mirror of the app's notes (`.sbn2`, assets, thumbnails): a full copy of every note, for backup and restore. | the service |
| `.quill/trash/<time>/` | Notes and PDFs deleted in Quill, kept, never purged automatically. | the service |
| `.quill/delivered/<time>/` | Inbox files after Quill confirmed the import. | the service |

The native files land there too (decision: yes), because the PDF alone cannot be
turned back into an editable note, and the iPad would otherwise be the only copy.

### Into the vault

Like Notability's (2026-11-07, Sam: "it should basically mimic notability's
functionality"): every note's PDF lands in the Obsidian vault with a companion
note, in the course folder notasync would use, and the nightly sorter files it
into its week folder.

```
~sam/quill/Notes ──quill-stage──► ~console/Quill/staging ──notasync-quill──► vault ingest ──► LiveSync
 (quill-sync)     (console agent,   (mtime kept,          (notasync's image,     (container,
                   every 1 s)        never deletes)        second instance)       I6)
```

- `stage.py` is a LaunchAgent in the `console` account, because the router is a
  container on console's Colima, which only mounts console's home and tank.
- `notasync-quill.yaml` is notasync's config format with Notability's routes
  keyed by Quill folders: a Quill folder `Fall 26/CS 114` or just `CS 114`
  lands in `School/Fall 2026/CS 114 - ...`, anything else in `Inbox/Quill/`.
  Companion notes carry `source: quill` (and notasync's `notability_path` key,
  holding the note's path in Quill). notasync's code is not changed.
- Name clashes: notasync replaces a vault file of the same name, so a new
  Quill note whose name a file it does not own already uses (a Notability PDF)
  is staged as `<name> (Quill).pdf`, and keeps that name.
- Deletes in Quill do not delete anything in the vault (notasync's rule).
- Notes imported from Notability (2026-11-07, `quill-sync/import_notability.py`:
  all 339, same folders) are listed in `~/quill/.quill/imported`. Their PDFs are
  already in the vault, so `stage.py` holds each one back until the note itself
  (its `.sbn2` in `.quill/store`, by sha256) changes, that is, until Sam writes
  in it in Quill. A redrawn PDF alone does not count: deciding by the PDF once
  took over 6 untouched notes after the app redrew them post-crash
  (2026-11-07, undone). Then it
  replaces the Notability original in place, no duplicate: the vault file
  notasync's manifest points at (or the one file of that name, once the sorter
  has moved it), written through the vault-ingest container, companion note
  kept. notasync's staged copy of that note moves to
  `~console/Notability/retired` and onto drive-pull's exclude list
  (`~console/.local/state/notasync/quill-retired.txt`), so notasync never puts
  the old version back.
  Only a note with no original found goes through the Quill router. Quill
  trims spaces around a note's name, so the list carries the trimmed path too.
  A name starting with con, aux, nul or prn was refused by upstream's
  reserved-name check (unanchored, fixed in this fork 2026-11-07) and imported
  as `Imported <date>`.
- While Sam writes, Quill sends a new PDF every couple of seconds, but the
  router files a file only once it is unchanged across two passes. So
  `stage.py` replaces a note's staged copy at most every 2.5 s: the first change
  after a pause goes at once, and the vault keeps updating during writing
  instead of waiting for a pause.
- Install or update: `cat quill-sync/deploy-vault.sh | ssh mac-mini-console bash -s`
  (`-- --status` to check). Tests: `/usr/bin/python3 -m unittest test_stage`.

### Live view

`https://sams-mac-mini.tail2add23.ts.net:8796/live` (2026-11-07): a page on
the server that shows each note's PDF (rendered with pdf.js from jsDelivr) and
redraws it the moment a new one arrives, through a long poll on
`GET /v1/changes`. "Follow the note I'm writing in" switches to whichever note
changed last. It updates about 4 s after the pen stops (PDFs wait for a 2 s
pause, so writing stays smooth), and it does not wait for the vault.

The page needs no token. `tailscale serve` adds the requester's login
(`Tailscale-User-Login`) to what it proxies to loopback, and the server lets in
logins listed in `~/.config/quill-sync/viewers` (one per line; Sam's
`sam.stuhl.personal@gmail.com`). That access is read only: the note list, PDFs
and changes (`/live`, `/v1/notes`, `GET /v1/pdf`, `/v1/changes`), never uploads,
deletes, the inbox or the native store. A process on the mini could forge the
header on loopback, but anything there can already read `~/quill`.

## Connected: courses, ATLAS, Canvas, handwriting text (2026-11-08)

Quill is also Sam's, not only a Quill build: the pieces below tie it to Cedar,
ATLAS, Canvas and the vault. The server side is `quill-sync/connect.py`; the app
side is under `lib/data/quill_sync/` and `lib/data/quill_defaults.dart`.

- **Course folders.** `GET /v1/courses` joins Cedar's Courses (the current ones,
  not archived) with `~/school/courses.json` (Canvas ids) and returns, per course,
  its Quill folder (`/Fall 26/CS 114`, the router's keys; FYS SEM is `FYS`), the
  **next due date** (Cedar's next unfinished `due`, through the course's Coursework
  relation, so Wiley and Mastering homework count) and its Canvas file-upload
  assignments. The app makes each folder and shows the due date on the folder's
  card. A background pass (every 30 min) puts each upcoming assignment's PDFs
  (from the Canvas description's file links) in that folder's `Inbox/`, once: a
  file Sam moved or deleted is never put back (`.quill/courses-delivered.json`).
- **Send to ATLAS.** The editor's export bar has ATLAS (the finished PDF, or the
  current page as a PNG) and Canvas. `POST /v1/send` saves the file under
  `Sent/<time>/` and puts it on ATLAS's shelf (`atlas-tool shelf add`, project
  Quill), where Sam opens it in the ATLAS app. `POST /v1/canvas` takes the PDF and
  a course and assignment from the list above, and runs `atlas-tool
  canvas-propose`: ATLAS shows the file and the assignment on a card and Sam taps
  Submit. Nothing here submits; an assignment Quill did not list is refused.
- **Handwriting text.** After a note's PDF has been unchanged for 45 s, `ocr.swift`
  (Apple's Vision, accurate mode, compiled once to `~/.cache/quill-sync/ocr`, run at
  `nice 19`: about 3 s a page on the mini's CPU) reads it into `Text/<note>.md`,
  once per PDF (sha256, `.quill/ocr.json`). On start every note without text is
  queued. `stage.py` then writes each into the vault as `<note> (handwriting).md`
  beside the note's PDF, wherever that PDF is now. Vision reads neat handwriting
  and print well; math, diagrams and fast scrawl come out rough.
- The server's LaunchAgent now runs through `uv run --no-project --`: reading
  `~/school/courses.json` (a symlink into the NAS on the mini) needs the Full Disk
  Access that `uv` holds, and without it the read blocks forever (found 2026-11-08:
  `/v1/courses` hung). The read is also time limited, with a local copy in
  `.quill/courses-cache.json` as the fallback. `kill -USR1` on the server prints
  every thread's stack to `~/Library/Logs/quill-sync.log`.
- OCR rests 15 s between notes and starts none while the mini's 1-minute load is
  over 36 (3 per core; it sits at 10 to 25 with Ollama running, and a first,
  ungated backfill took it to 25).
- **In the app.** `lib/data/quill_sync/quill_connect.dart` fetches `/v1/courses` on
  start, on resume, every 15 minutes and when the folder page opens (at most once a
  minute), keeps a copy for when the mini is away, and makes each course's folder.
  A course's own folder card shows its next due item and date ("Due tomorrow",
  "Overdue" in red); folders inside it and the semester folder show nothing. The
  export bar (the toolbar's export button) gains ATLAS (a dialog: this page as a
  PNG, or the whole note as a PDF) and Canvas (a list of the course's upload
  assignments, unsubmitted first; the course is the note's folder, any course when
  the note is elsewhere). Both buttons are hidden in a build without a sync server.
  Canvas only files the proposal: ATLAS's card has the Submit button.
- **His defaults.** `lib/data/quill_defaults.dart`, applied once at first launch and
  again only when its `version` is raised, so upstream's defaults stay as they are
  and a later change in the app sticks: system light or dark in ink blue (accent
  `#3454A0`), reMarkable graph (grid) paper for new notes (changed in Settings, Paper, where custom patterns are saved too; `lib/data/custom_patterns.dart`), a fine black fountain pen (size 3), a blue
  ballpoint (`#1B3B8C`, 2.5), a slim yellow highlighter (30), a gray pencil, and the
  toolbar along the top, laid out like Notability's (a back pill, a floating tools
  pill (hideable) with the colour row and pen options in a pill under it (shown and hidden by tapping the active tool), an undo, redo, more, share and pages pill at the
  right; `Toolbar._topLayout`) instead of Quill's bottom bar. Edit
  the file and raise `version` to change a taste. The app's name is Quill on the
  home screen and in `Info.plist`; its text inside (settings, welcome) still says
  Saber, as upstream's translations do. The icon is a flat quill glyph (a solid feather
  writing a small s and a line): black on off-white in light, cream on
  near-black in dark, and a tinted form, drawn by `scripts/quill_icon.swift` (`swift
  scripts/quill_icon.swift`) into the iOS asset catalog only, so upstream's icons
  under `assets/icon` merge untouched. Upstream's Icon Composer icon
  (`ios/Runner/AppIcon.icon`, Saber's yellow S) is kept on disk but taken out of the
  Runner target: with the same name, Xcode builds it in place of the asset catalog's.
  An upstream merge that adds it back to `project.pbxproj` brings the S back.
- Tests: `/usr/bin/python3 -m unittest test_connect test_stage test_server`, and
  `flutter test test/quill_connect_test.dart` for the app side.

## Building and installing

**Build and install from the MacBook by default** (Sam, 2026-12-14). Run
`scripts/install-on-ipad.sh` from the MacBook (its shell in the GUI session can read the
login keychain). It has a valid Apple Development certificate (`956EA75D`), Flutter and
CocoaPods, and reached the iPad over home Wi-Fi: build about 3 minutes, install in
seconds. The iPad has to be unlocked and on the same Wi-Fi or USB; the final launch step
fails with `Locked` if it is not, which is harmless. `QUILL_BUILD_ONLY=1` stops before
the install, which replaces the running app. If the first run says `Failed to parse
package_graph.json`, run it again (`pub get` repairs it).

The mini is the fallback, not the first try. It needs the `mini-host` tmux (unlocked
login keychain) and Xcode signed in as the team, and that sign-in lapses
(2026-12-14: "login details were rejected", so it fell back to a revoked certificate and
the build failed). The MacBook's Xcode has no account, so `-allowProvisioningUpdates`
there says `No Accounts`, but an installed valid certificate and cached profile are enough
to sign. Test that before assuming a machine cannot do it.

What has gone wrong, and how it looks:

| Symptom | Cause | Fix |
| --- | --- | --- |
| The app will not open; `devicectl device process launch` says `Launchd job spawn failed` (POSIX error 85); nothing reaches `~/quill` and no crash report is written | The certificate that signed the installed build was revoked (`codesign --verify` on the build says `CSSMERR_TP_CERT_REVOKED`). Every app signed with it stops together. | Build and install again; notes stay in the app's container |
| The script sits silently at `flutter pub get` or `--config-only`, `dartvm` at 0% CPU in `_dyld_start` | A Gatekeeper prompt for Flutter's `dartvm` is open on the mini's screen (log: `ASP: Security policy would not allow process`). Homebrew's cask leaves the SDK quarantined. | Check the file is the SDK's (`codesign -dv`: FLUTTER.IO LLC, S8QB4VV633), then `xattr -dr com.apple.quarantine` on the Caskroom's `flutter/bin/cache`, and `pkill -9 -u sam -x CoreServicesUIAgent` to close the prompt. The next Flutter cask upgrade can bring it back. |
| `CocoaPods not installed` on the mini | `brew install cocoapods` compiles Rust and LLVM on this Intel Mac | `GEM_HOME=~/.local/share/cocoapods-gems` and Homebrew's portable Ruby: `gem install cocoapods --no-document`. The script finds it there. |
| `No Accounts` | That Mac's Xcode is signed out | Build on the other Mac, or sign in under Xcode, Settings, Accounts |
| The home screen shows Saber's yellow S whatever the asset catalog holds | Upstream's Icon Composer icon `ios/Runner/AppIcon.icon` is in the Runner target; with the same name it is built instead of `AppIcon.appiconset` | Keep it out of the target (2026-11-12). Check a build with `xcrun assetutil --info Runner.app/Assets.car`: the icon renditions are `Icon-App-*.png`, not `AppIcon.iconstack` |
| Quill opens with no notes, only the course folders | The app was deleted from the iPad (deleting it deletes its container), then installed again | Restore from the mini, below |

When the iPad is on USB to the MacBook but not reachable from the mini: build on the
mini with `QUILL_DESTINATION=generic/platform=iOS QUILL_BUILD_ONLY=1
scripts/install-on-ipad.sh` (no device needed), copy `Runner.app` to the MacBook, and `xcrun devicectl device install app`
there. The MacBook cannot sign, but installing a signed build needs no account.

### Restoring notes onto the iPad

`.quill/store` on the mini is a full mirror of the app's notes. Back it up
(`tar czf ~/quill-store-backup-DATE.tgz -C ~/quill/.quill store`), copy it to the Mac
the iPad is plugged into as a folder named `Saber`, close Quill
(`devicectl device process terminate`), then:

    xcrun devicectl device copy to --device <udid> --domain-type appDataContainer \
      --domain-identifier com.samstuhl.saber --source Saber --destination Documents/Saber

The destination must name `Documents/Saber`: with `--destination Documents` the
folder's contents land in `Documents` itself, where the app does not look. Done
this way on 2026-11-12 (344 notes).

The installed build's certificate came from the mini on 2026-11-08 (SHA-1 `7CFF270A`).
A signing run from a Mac with no valid identity makes a new certificate, so
one Mac's build does not depend on the other's.

## Latency budget

Pen lifts to PDF current on the mini, at home on Wi-Fi:

| Step | Budget |
| --- | --- |
| autosave delay after the last stroke | 1.0 s |
| serialize and write the note | 0.1 s |
| queue pickup and native upload | 0.2 s |
| wait for a 2 s pause, then render (pages one at a time, unchanged ones cached) | 2.5 s |
| PDF upload and atomic write | 0.2 s |
| **Total, target** | **under 5 s (p50), under 7 s (p95)** |

Inbound: file stable in `Inbox/` (0.5 s poll, size unchanged for one poll) plus
long poll wake plus download plus import: target under 2 s.

Measured with `quill-sync/measure.py`: each upload records the client's write
time and the server's receive time (`X-Quill-Written-At`), and the server logs
the gap per file. The inbound side logs file seen to ack.

## Conflicts and offline

- **One writer per file, so no conflicts.** The iPad is the only writer of notes;
  the mini never changes an existing note. Inbound files always become a new note
  (a name already taken gets Quill's own " (2)" suffix), never an overwrite.
- **Idempotent uploads.** Every upload is the whole current file, so retrying or
  reordering cannot corrupt anything; the newest write wins, and it is the
  iPad's.
- **Offline.** The queue persists; uploads retry with backoff (1 s doubling to
  30 s) and immediately on resume. The long poll reconnects on its own. Reconcile
  on start and resume catches anything else.
- **Duplicates.** An inbound item is marked delivered on the iPad before it is
  acked; a redelivered id is acked without importing again. An item's id is
  its path, size, mtime and ctime: moving a file into `Inbox/` sets the ctime, so
  the same file dropped again after delivery is a new item, not a redelivery.
- **Deletes are never inferred.** A note missing on the iPad is not deleted on
  the mini (a reinstall would otherwise trash everything); only an actual delete in
  Quill trashes it, and the trash is kept.

## Failure modes

| Failure | What happens |
| --- | --- |
| Tailscale off on the iPad, or the mini down | Writes queue on the iPad; nothing visible; all of it lands on reconnect. |
| App killed mid-upload | Queue is persisted before the upload; it resumes on next launch. |
| App killed before a save | At most 1 s of strokes since the last pause (the editor now also saves on backgrounding). |
| App killed mid-import | The import is recorded (expected note path, whether it existed) before it starts; on redelivery a note that now exists is acked, not imported again as "(2)". |
| Partial file dropped in `Inbox/` | Offered only once its size is stable; a failed import is not acked and retries. |
| Unsupported file in `Inbox/` | Left in place and logged; never offered. |
| Bad token or server error | Retried with backoff; logged in Quill's logs (Settings, logs). |
| Disk full on the mini | Upload fails, the queue keeps it, retried. |

## Tests ("flawless" made concrete)

Server (`quill-sync/test_server.py`, unittest, real HTTP on a random port):

1. Uploads land atomically at the mirrored path; PDFs are mode 444.
2. Repeated and out of order uploads of the same file leave the newest.
3. Delete moves the note, its assets and its PDF to trash; nothing is removed.
4. Path traversal and absolute paths are refused.
5. Missing or wrong token is refused.
6. Inbox: a file is offered once stable, long poll wakes within a second of a
   drop, unsupported files are never offered, ack moves it to delivered, and a
   second ack is harmless.
7. Manifest lists the store with mtimes.

Client (`test/quill_sync_test.dart`, against a fake server in the test):

8. Writes, moves and deletes enqueue the right operations, coalesced per path.
9. The queue survives a restart (reload from disk) and drains when the server
   comes back after failures.
10. Inbound PDF and image become real notes (pages sized from the source) in the
    right folder; a taken name gets a suffix; a redelivered id is not imported twice.
11. The autosave race: a change made during a save is saved afterwards.

End to end (manual and measured, on the mini and the iPad): write, watch
`Notes/` update, record pen lift to PDF times; drop a PDF in `Inbox/`, time it
to appear; airplane mode, write, reconnect, check nothing is lost or duplicated.

## Steps

1. Plan (this doc).
2. Server with tests; deploy on the mini as a LaunchAgent; `tailscale serve`.
3. Client module, FileManager hooks, headless import, inbox loop, lifecycle.
4. Editor: autosave default and cap, save race fix, save on background.
5. Client tests; full test run of the touched areas.
6. System map (service, store, secret) and docs.
7. Install on the iPad (USB, Terminal on the MacBook); measure end to end.

## Measured (2026-11-06)

Real app (this fork, iOS 26 simulator on the MacBook, off campus Wi-Fi over
Tailscale) against the live server on the mini, `quill-sync/run-e2e-sim.sh`:

| What | Result |
| --- | --- |
| Pen up to the note's PDF current on the mini (6 strokes, two runs) | p50 1.9 s, max 2.5 s (1 s of it is the autosave delay) |
| Native file upload, server side | well under 0.4 s |
| PDF upload, server side (`measure.py`) | p50 0.52 s, p95 0.89 s |
| File dropped in `Inbox/` to imported in the app and acked | p50 0.32 s, max 0.55 s |
| Imported PDF and image notes rendered back to `Notes/` | yes, original page content included |

Over the tailnet alone (`quill-sync/e2e.py`, MacBook as client): native 60 kB
upload p50 0.13 s, 200 kB PDF p50 0.19 s.

Into the vault (2026-11-07, a PDF uploaded through the server's API on the
mini, four runs): in the vault ingest folder with its companion note 1.9 to
2.3 s later (3.9 s before quill-stage went to 0.25 s and the router to 1 s
polls and settle; quill-stage went back to 1 s on 2026-11-27, adding about
0.4 s on average, because walking the notes four times a second cost 21% of a
core around the clock on a mini that was swapping; the notasync-quill router then went to 5 s
polls on 2026-11-30, because its full scan every second held about 30% of a core
and adds up to about 4 s), in the vault bridge's export 5.8 to 7.4 s later. The rest is
the bridge noticing the new file about 4 s after it lands, its own watcher,
shared with Notability and not changed here. Pen up to the vault is about 4 s,
to Obsidian about 8 s plus the device's own sync.

On the iPad itself (installed 2026-11-07 from the MacBook, which reached the
iPad over the network): a PDF put in `Inbox/` on the mini was a note in Quill
0.19 s later, the iPad's own render of it was back in `Notes/` 0.7 s after
that, and in the vault with its companion note about 2 s later.

Not yet measured on the iPad: pen up with a real Pencil, PDF render
cost for long notes, or behavior after hours offline. The simulator run's only
failure is the test harness under `--no-dds` (integration_test's golden
comparator stream), which `--no-dds` is needed to avoid a Flutter DDS start
failure; every app check in it passed.
