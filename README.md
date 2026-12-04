# New terminal in… (a Herdr mod)

A fuzzy-search popup for [Herdr](https://herdr.dev): pick a space and get a new terminal tab there. Cmd+Enter makes a new space in that space's folder instead. While you type, matching existing tabs show up too, and Enter jumps to one.

![New terminal in…](preview.png)

- **Enter** on a space opens a new tab in that space.
- **Cmd+Enter** (Ctrl+Enter on Linux and Windows) opens a new space in that space's folder, on its machine.
- **home** rows (this computer, and each connected machine) open a new space at that machine's home.
- **Tab rows** appear while you type. Enter switches to that tab, which is matched by its name or by the agent's live title.
- Each word you type matches on its own, against the name, machine, branch or folder. For example, `api prod` finds the space `api` on machine `prod-box`.

## Install

Ask your agent in Herdr: "add the mod herdr.dev/mods/faroit/herdr-new-terminal". Or do it by hand:

```sh
git clone https://github.com/faroit/herdr-new-terminal
cp -R herdr-new-terminal/mods/new-terminal ~/.config/herdr-app/mods/
herdr-app check ~/.config/herdr-app/mods/new-terminal
```

Open it from the command palette (⌘⇧P): **New Terminal or Space in…**. To give it a key, add this to `global` in `~/.config/herdr-app/keys.json`:

```json
"cmd-shift-t": "mod.open:new-terminal"
```

It runs `hc machine ls --json` once each time it opens, to list your connected machines. It reads no other files and makes no network requests of its own.

See [RECIPE.md](RECIPE.md) for the full brief. License: Apache-2.0 (see [NOTICE](NOTICE)).
