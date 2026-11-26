# Vim Shortcuts

Vim-style keyboard navigation for Chrome. A trimmed, audited fork of
[Vimium](https://github.com/philc/vimium) (MIT licence), made to be safe to use on a work computer.

- No network requests of its own, no telemetry, no remote code.
- Smaller: no omnibar, search suggestions, bookmarks or history access.
- Settings stay on this computer (`chrome.storage.local`), not synced to your Google account.
- Audited line by line. See [AUDIT.md](AUDIT.md) and the reports in [audit/](audit/).

## Install

There is no Chrome Web Store listing. Load it from source:

1. Clone this repo.
2. Open `chrome://extensions` and turn on **Developer mode**.
3. Click **Load unpacked** and pick the repo folder.

To update: `git pull`, then click the reload icon on the extension's card.

On a managed (work) Chrome, developer mode or unpacked extensions may be blocked by policy. Check
`chrome://policy` and `chrome://management`, and ask IT if unsure.

## Keys

Type `?` on any page to see all keys.

| Keys             | Action                                             |
| ---------------- | -------------------------------------------------- |
| `j` / `k`        | Scroll down / up                                   |
| `H` / `L`        | Scroll left / right                                |
| `gg` / `G`       | Top / bottom of page                               |
| `d` / `u`        | Half page down / up                                |
| `h` / `l`        | Back / forward in history                          |
| `f` / `F`        | Link hints: open in this tab / new tab             |
| `yf`             | Link hints: copy link URL                          |
| `Down` / `Up`    | Google results: select next / previous result      |
| `Enter`          | Open the selected result (`Cmd+Enter`: new tab)    |
| `/`, `n`, `N`    | Find, next match, previous match                   |
| `yy`             | Copy page URL                                      |
| `p` / `P`        | Open the URL on the clipboard here / in a new tab  |
| `t` / `x` / `X`  | New tab / close tab / restore closed tab           |
| `J` / `K`        | Previous / next tab                                |
| `m` + letter     | Set a mark (capital letter: global mark)           |
| `` ` `` + letter | Jump to a mark                                     |
| `i`              | Insert mode (keys go to the page). `Esc` to leave. |
| `v` / `V`        | Visual mode / visual line mode                     |
| `r`              | Reload                                             |

On pages other than Google results, `Down` / `Up` scroll as usual. `p` / `P` only open web URLs
(http, https). Plain text is never sent to a search engine.

### Differences from Vimium

- `h` / `l` go back / forward; `H` / `L` scroll sideways (swapped).
- Arrow keys move through Google results.
- Removed: omnibar (`o`, `O`, `b`, `B`, `T`), custom search engines, the Vimium new tab page, update
  notifications.

## Settings

Open the options page from the help dialog (`?`) or the extension's details page. Remap keys there,
for example:

    map <c-d> scrollPageDown
    unmap x

Exclusion rules turn the extension off (or pass some keys through) on sites with their own
shortcuts. Gmail is excluded by default.

Only import settings backups you made yourself: a backup can change key mappings and add CSS to
every page. The options page shows those changes and asks before applying them.

## Development

Requires [Deno](https://deno.com).

    deno run -A make.js test-unit
    deno run -A make.js test-dom    # needs Chrome; set PUPPETEER_EXECUTABLE_PATH if Puppeteer has none
    deno lint && deno fmt --check

Upstream is the `upstream` remote (`philc/vimium`). This fork started from commit `5aa29614`. Review
any upstream change before merging it, and update [AUDIT.md](AUDIT.md).

Site-specific selectors for search result navigation live in `content_scripts/search_results.js`.

## Licence

MIT, same as Vimium. See [MIT-LICENSE.txt](MIT-LICENSE.txt). Original work by Phil Crosby, Ilya
Sukhar and the Vimium contributors (see [CREDITS](CREDITS)).
