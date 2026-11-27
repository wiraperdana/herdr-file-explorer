# file-explorer

A Herdr mod that replaces the shipped Files panel with one you can manage files from, like VS Code's Explorer. Drag a row into a terminal to type its path, right-click for new, cut, copy, paste, duplicate, rename and delete, hold ⌥ and drag to move, and drop files from Finder to copy them in. Clicking a file opens it in the `file-viewer` mod when that is installed.

## What you see

- The shipped Files panel, in the same place and theme: a 42px header (`Files` and the folder name), then the tree.
- Each row, left to right: the git mark in a fixed 10px slot (A green, M yellow, D and U red, empty when clean), the chevron for folders, the file or folder icon, then the full name. Names never get an ellipsis; the tree scrolls sideways instead.
- Right-click opens a popup menu at the pointer. New File…, New Folder… and Rename… open a small dialog with a name field. Delete opens a confirm dialog.
- While moving with ⌥ or dropping from Finder, the target folder gets an accent outline, the moving row fades, and the header says `Moving <name> → <folder>` or `Copy into <folder>`. Holding ⌥ over the panel shows `⌥ drag to move`.

## How it behaves

- It lists the folder of the focused terminal, on that terminal's machine, like the shipped `files` mod, and refreshes on file changes and every 10 seconds.
- Open folders are remembered per space, machine and root folder in `shared("file-explorer.open")`, so each space keeps its own, after switching spaces and after restarting Herdr. A remembered folder that no longer exists is forgotten quietly.
- Click a folder to fold it. Click a file to open it: in a `file-viewer` tab if `mods/file-viewer` exists, otherwise in the built-in read-only preview inside the panel.
- Drag a row onto a terminal and its absolute path is typed at the cursor. Herdr's terminal drop does the pasting, so spaces are escaped as for a drop from Finder.
- Right-click a row, or the empty space below the tree for the root folder:
  Open, Open in Default App, Reveal in Finder, Open in Terminal, New File…, New Folder…, Cut, Copy, Paste, Duplicate, Copy Path, Copy Relative Path, Rename…, Delete. Items that don't apply are left out (Open for folders, Default App and Finder on remote machines, Paste with nothing cut or copied).
- Pasting into the same folder names the copy `name copy.ext`, then `name copy 2.ext`, like Finder. Pasting into another folder keeps the name if it is free. A cut never replaces an existing name, and a folder can't go inside itself.
- Rename preselects the name without its extension. A case-only rename (`a.md` to `A.md`) works on case-insensitive disks.
- A new file opens in the viewer. After any change, the panel opens the folders down to the changed item.
- The 🔍 button in the header opens Quick Open, like VS Code's ⌘P: a centred dialog with a name field and up to 60 results. Every typed word must appear in the path, in any order and any case; a word at the start of a name ranks first, then inside a name, then elsewhere in the path, and shorter paths win ties. ↑/↓ move, Enter opens. A file opens in the viewer and is highlighted in the tree; a folder is opened in the tree and highlighted for 2.5 s. Herdr's ⌘P stays its tab picker, so there is no shortcut.
- Quick Open lists everything under the root once per opening, with `find`, skipping `.git`, `node_modules`, `.venv`, `venv`, `__pycache__`, `.next`, `dist`, `build`, `target`, `.cache` and `.Trash`. Git-ignored files are included, because a workspace can keep most of its real files ignored. The list stops at about 4 MB of names (`exec` allows 8 MiB). It works on remote machines too.
- Delete asks first. Local items go to the macOS Trash. A remote machine has no Trash, so the dialog says the delete is permanent.
- Hold ⌥ and drag a row onto a folder to move it there (onto a file: into that file's folder; onto empty space: into the root). Releasing outside the panel cancels. Works on remote machines too.
- Drop files from Finder onto a folder to copy them in. In a space on another machine, files from Finder are uploaded there: `tar` (without macOS metadata) streams through `hc exec -i --on <machine>` into a temp folder beside the target, then moves into place under a free name, so nothing is overwritten. A notification says when the copy starts.

## Built from

- A clone of the shipped `files` mod (Herdr 0.1.18): `herdr-app do mod.clone '{"name":"files","as":"file-explorer"}'`, then use it in a layout in place of `files` (in `main`, the `files` block inside the `panel-body` stack).
- Rows get `.drag_paths([abs], { on })`, placed on the row element with the `.id()`, before its `.on_click`.
- The name is `flex_none().whitespace_nowrap()` instead of `truncate()`. The tree is two scrollers: an outer `h_flex` with `overflow_x_scroll()` around the shipped `v_flex` with `overflow_y_scrollbar()`. The inner one gets an explicit `.w()` from the widest visible row (indent + icons + 0.48 em per character of the UI font + slack), with `min_w_full()`.
- `paths.js`: pure helpers (`copyName`, `validName`, `parentOf`, `joinPath`, `isInside`, `pasteTarget`), tested by `node --test tests/ops.test.mjs`.
- `ops.js`: file work as small `sh` scripts through `exec(..., { on })`, so remote machines work too. Values go in as `$1`, `$2`. Exit code 4 means the target exists and nothing was touched. New file uses `set -C`; copy is `cp -R`; move and rename are `mv` after an existence check; local delete is `/usr/bin/trash`, remote delete `rm -rf`.
- The menu and both dialogs are popup copies of this mod (`openOverlay` with `props: { menu | ask | confirm, entry, on, root }`). They do the file work themselves, then post `setShared("file-explorer.changed", { seq, open, show })`. The panel reads it on its 500 ms tick: it reloads, opens the folders down to `open`, and shows `show` in the preview when there is no viewer.
- Cut and copy live in `shared("file-explorer.clipboard")`, separate from the text clipboard. Copy Path uses `cx.write_to_clipboard`.
- ⌥-drag: Herdr delivers `on_drop` only for drags from outside the app, so the move is built from plain mouse events. The tree's `on_mouse_move` tracks whether ⌥ is held; while it is, rows render without `drag_paths`, so a press starts no native drag. `on_mouse_down` with ⌥ starts the move, rows' `on_mouse_move` set the target, `on_mouse_up` finishes it, and a move with no button held cancels it.
- Finder drop: `on_drop` on each row and on the tree. There is no drag-over event, so the outline comes from mouse moves with the left button held that no press inside the panel started. It fades 1.5 s after the last move.
- Viewer check: at start, `exec("test", ["-f", appHome() + "/mods/file-viewer/main.js"])`, kept in one object on `globalThis` that the popup copies share.

## Watch out

- Closing a popup ends its copy and any task still running in it. The popup finishes slow work (paste, duplicate, the Trash check) before it closes itself.
- Herdr calls a view's `close()` when it goes away. Don't name your own method `close()`; here it is `dismiss()`.
- `drag_paths` must sit on the row element itself. On a child, only that child starts a drag.
- The width is an estimate for a proportional font. Names full of W or M can lose a few pixels at the end.
- One scroller on both axes stopped updating its height when a folder opened, and a vertical scroller does not grow to its content's width, hence two scrollers and the explicit width.
- `/usr/bin/trash` exists on macOS 15 and newer. Without it, Delete on this Mac is permanent and the dialog says so.
- The mod is a clone, so fixes Herdr ships for `files` don't reach it. On a newer Herdr, clone `files` again and re-apply the changes above.
- It runs programs: `sh`, `git`, `ls`, `cp`, `mv`, `mkdir`, `rm`, `test`, `open`, `/usr/bin/trash`, `find`, `tar`, `hc`, `mktemp`, and `powershell` on Windows for listing. It changes files only when you choose an action or drop. No network.

## Done when

- `herdr-app check mods/file-explorer` passes, and `node --test tests/ops.test.mjs` passes.
- Dragging a file or folder into a shell types its absolute path.
- Long names show in full and the tree scrolls sideways; the git mark stays visible at the left.
- Right-click → New File… creates the file, opens its folder and opens it in the viewer. Rename, Duplicate, Cut/Copy and Paste, Copy Path and Delete (to the Trash) work, and a taken name is refused with a message.
- ⌥-drag moves a row into a folder with the outline shown; a plain drag still types the path into a terminal.
- A file dropped from Finder onto a folder is copied there, with the outline shown while hovering. In a remote space it lands on that machine, and a name clash gets a ` copy` name.
- Without `mods/file-viewer`, a click opens the built-in preview.
