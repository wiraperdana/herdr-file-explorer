# herdr-file-explorer

A [Herdr](https://herdr.dev) mod that turns the Files panel into a file manager, like VS Code's Explorer:

- drag a file or folder into a terminal to type its path,
- right-click for New File, New Folder, Cut, Copy, Paste, Duplicate, Copy Path, Rename and Delete (to the Trash),
- hold ⌥ and drag a row onto a folder to move it, or drop files from Finder to copy them in,
- 🔍 Quick Open: type part of a name to find any file or folder under the root,
- long names show in full, and the tree scrolls sideways.

Clicking a file opens it in [herdr-file-viewer](https://github.com/wiraperdana/herdr-file-viewer) when that mod is installed, or in the built-in preview otherwise. Both mods come together, already arranged with Files on the left, in the [herdr-personalos](https://github.com/wiraperdana/herdr-personalos) layout.

## Install

Ask the agent inside Herdr to add `herdr.dev/mods/wiraperdana/herdr-file-explorer`. Or by hand:

```sh
cp -R mods/file-explorer ~/.config/herdr-app/mods/
herdr-app check ~/.config/herdr-app/mods/file-explorer
```

Then use it in place of the shipped `files` mod in your layout: in a clone of `main`, set the `files` block inside the `panel-body` stack to `"mod": "file-explorer"`.

Tests for the pure logic: `node --test tests/ops.test.mjs` (Node 18 or newer).

See [RECIPE.md](RECIPE.md) for how it is built and what to adapt.

## License

Apache-2.0. Derived from Herdr's `files` mod. See [NOTICE](NOTICE).
