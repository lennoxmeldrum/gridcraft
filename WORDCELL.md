# WordCell patches

This fork's `wordcell` branch is [storytold/gridcraft](https://github.com/storytold/gridcraft)
`main` plus the small "host mode" changes [WordCell](https://github.com/lennoxmeldrum/wordcell)
needs to show GridCraft as one of its tabs. `main` mirrors upstream unchanged. Each change is its
own commit and is meant to be offered upstream; when upstream has it, drop it here.

| # | Change | Commit subject | Upstream PR |
|---|---|---|---|
| G1 | `Session::document_mut(uid)`: a host marks any open workbook saved | WordCell host: Session::document_mut by uid | not yet opened |
| G5 | `SheetApp::reinstall_context`: install GridCraft's fonts and theme again | WordCell host: SheetApp::reinstall_context | not yet opened |
| G4 | `SheetApp::mac_title_inset`: a host can drop the room left for the macOS window buttons | WordCell host: optional macOS title-bar inset | not yet opened |

GridCraft needs nothing else to be hosted: `Chrome` and `Services` already exist for hosts, and
`SheetApp` without `DocWindows` draws one window. The plan these come from is
`docs/implementation-plan.md` §6 in the WordCell repository.

## Compat commits

WordCell builds all three apps against one craft-libs and one egui commit, the newest any of them
pins (its `scripts/sync_upstream.py`), because they share one egui context and one craft-ui runtime.
When this app's upstream pins an older one, a few lines need the newer API. Each such fix is a
commit whose subject starts `WordCell compat:`; it is not for upstream, and goes (by itself, see
below) once upstream moves to that commit.

| # | Change | For |
|---|---|---|
| C1 | Charts turn egui's new `Shape::PaintChunk` like any nested shapes | egui 07c20531 (DeckCraft's, 30 Nov 2026) |

Upstream's own workflows are disabled in this fork (Actions › each workflow › Disable): they need
storytold's secrets and shared actions. Run `sync-upstream.yml` manually as the first step of WordCell’s monthly update. It mirrors upstream
`main` and merges it into `wordcell`; there is no scheduled run. When the merge conflicts only with a compat commit (below),
upstream has made that change itself: the sync reverts the compat commit and merges again. Any
other conflict fails the run and opens one issue on lennoxmeldrum/wordcell (forks have no issues).
It needs a `WORDCELL_BOT_TOKEN` secret; see that file's header.
