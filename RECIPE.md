# New terminal in…

A popup that drops from the top of the window. You type a few letters, pick a space from a fuzzy-matched list, and get a new terminal tab there. Cmd+Enter makes a new space in that space's folder instead. While you type, matching existing tabs show up too, so the same popup takes you to a tab. Open it from the command palette as **New Terminal or Space in…**, or bind a key to `mod.open:new-terminal`.

![New terminal in…](preview.png)

## What you see

- An overlay popup at the top of the window, 40px down, 640px wide, at most 80% of the window high, on the theme's `popover` background with 18px padding.
- **Header:** "New terminal in…" (15px, semibold, `foreground`) on the left, and a small "Esc" button (11px, `dim`, 6×2px padding, radius 5, `hover` background on hover) on the right.
- **Search field:** 36px tall, radius 9, 1px `accent` border on the `background` color, with the shared search icon (`mods/workspace-chrome/search.svg`, 15px, `dim`). Placeholder: "Space, machine, branch or folder…". Text is 12.8px.
- **List:** fixed 40px rows, at most 8 visible at a time, each with 4px side margin, 10px padding, radius 7 and the `hover` background when selected or hovered. Three kinds of row:
  - **Space:** a 22px avatar with radius 6 in the space's color, holding its first letter (or its leading emoji) in bold white 11.5px. Next to it, the space name in `foreground`, its git branch (11px, `dim`) beside the name, and its folder below (11px, `dim`, home shortened to `~`). On the right, the machine name (11px, `muted`; "this computer" when local), shown only when some space lives on another machine. Then the tab count, "1 tab" or "N tabs", right-aligned in a 64px column.
  - **Home (new space):** after the spaces, one row for this computer and one for each connected machine. A 22px outlined `+` box (1px `border`), the name "home", `~` below, the machine name, and "new space" in the right column.
  - **Tab (only while typing):** a `↪` glyph, the tab's label (as the tab bar shows it), and the agent's program name beside it when the tab runs an agent. Below that, "tab in <space>", and "go to tab" in the right column.
- Characters that match your query are drawn in the theme's `accent` color, semibold. That covers space names, branches, folders, machines, tab labels and space names on tab rows.
- **Footer (11px, `dim`):** "↑↓ choose · Enter new terminal there (or go to a tab) · ⌘Enter new space there · Esc closes". Off macOS it reads "Ctrl+Enter".
- With no match, the list shows "No space matches" (`dim`).

## How it behaves

- It opens with the shown space selected and the search field focused.
- **Typing filters with fuzzy matching.** Each whitespace-separated word must match, in order and case-insensitively, one of the row's fields: a space's name (weighted 1.5×), machine, branch or folder (0.8×). For a tab row the fields are its label (1.5×), its program, its space's name and its machine, and at least one word must match the tab itself. So "api logs" finds the `logs` tab in `api`, while "api" alone lists only the space. Scoring follows fzf: word starts (after `-_./~@:`, a space or a lower→upper case change) earn +8, and a character continuing a run keeps its run's bonus. Each matched character earns 1 on top. Skipping one character costs 2, and each further skipped character 1 more, up to 7. Starting at the first character adds +4, and each character of a later start costs 0.1. Best score first; ties keep space order.
- The selection resets to the first row on every keystroke. ↑/↓ and ctrl+p/ctrl+n move it and wrap at the ends. The mouse wheel scrolls the 8-row window one row per 40px, collecting small touchpad deltas. Rows also act on click.
- **Enter** on a space runs `tab.new {space}`, which opens a new tab there and shows it. On a home row it runs `space.new {machine}` ("" for this computer). On a tab row it runs `tab.select {id}`.
- **Cmd+Enter** (Ctrl+Enter off macOS) on a space runs `space.new {machine, folder}`: a new space in that space's folder on the same machine.
- **Esc**, the Esc button, or any of the actions above closes the popup.
- Agent status doesn't change how rows look. The popup lists places to work, not live agents (that's Go to's job).

## Built from

- One mod, `mods/new-terminal/`. `mod.json`: `{"place": "none", "title": "New terminal in…", "overlay": {"kind": "popup", "at": "top", "offset": 40, "width": 640, "height": 0.8}, "palette": [{"title": "New Terminal or Space in…", "command": "mod.open", "args": {"name": "new-terminal"}, "words": "tab space instance machine folder fuzzy"}]}`.
- `main.js` is a `View` built from `gpui-kit` (`div`, `svg`) and `gpui-base` (`v_flex`, `h_flex`, `InputState`, `Input`).
- `herdr` functions it uses: `spaces()` (name, folder, machine, branch, tabs, active), `panes()` (to find each tab's lead pane: the agent pane if any, else the first), `theme()`, `props().overlay` with `closeOverlay`, `shared` and `setShared` (for `space.colors`), `window()` (for the platform in the footer), `run`, and `hc`.
- Commands: `tab.new {space}`, `space.new {machine, folder?}`, `tab.select {id}`.
- **It runs a program:** `hc machine ls --json`, once when the popup opens, to list connected, non-temporary machines for the home rows. No network use of its own. It reads no files outside its folder, apart from the shared search icon.
- Space colors and avatars use the same rule as the shipped `spaces` and `picker` mods. Colors are kept per space id in shared `space.colors`, and a space without one gets the theme color (`ansi6`, `ansi3`, `ansi4`, `ansi5`, `ansi2`, `ansi1` → `#22a99a`, `#e3814f`, `#5b8def`, `#8b7cf6`, `#3fae6a`, `#d9649a`) that the fewest spaces use; `~` is `dim`. The tab label rule is the shipped `tabs` mod's `label()`. Both are adapted from herdr-app (Apache-2.0).

## Watch out

- **Tab doesn't reach a mod with a focused single-line input.** The input doesn't handle `IndentInline`, so the shell's focus-cycling binding takes it. Don't build a Tab mode switch. Use the submit event's `secondary` (Cmd/Ctrl+Enter) and `shift` flags instead.
- `mod.open` toggles: opening the popup while it's open closes it.
- `InputState` has no placeholder setter, so the placeholder can't follow a mode. The title and footer say what Enter does.
- Unnamed tabs are called "1", "2"… in `spaces()`. Match and show the tab bar's label (an agent's live title, else the program's name) instead, as the `tabs` mod does.
- Tab rows only appear while typing. Listing every tab with an empty query turns it into Go to.
- The avatar uses letters even when Settings › Look › Space marks is set to dots (0.1.19+).
- Every machine reached by `hc machine ls` must be connected for its home row to show.
- Made against Herdr 0.1.18–0.1.20.

## Done when

- `herdr-app check mods/new-terminal` passes.
- Running `mod.open {name: "new-terminal"}` shows the popup with the shown space selected, and Enter opens a new tab in that space.
- Typing a scattered query ("wb lgn") finds a space by name and branch, and highlights the matched characters.
- With a remote machine connected, the machine name shows on each row and "home" rows appear for each machine. Enter on one makes a space there.
- Cmd+Enter on a space makes a new space whose terminals start in that space's folder.
- Typing a word from a tab's name, or from an agent's conversation title, lists that tab, and Enter switches to it.
- Esc closes it without running anything.
