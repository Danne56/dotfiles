# Herdr Shortcuts Cheatsheet (tmux-aligned)

Prefix: `Ctrl+Space`

## Splits & Panes

| Action | Shortcut | Notes |
|---|---|---|
| Split Vertical (side-by-side) | `Prefix` + `\|` | Inherits CWD |
| Split Horizontal (stacked) | `Prefix` + `-` | Inherits CWD |
| Focus Pane (Left / Down / Up / Right) | `Alt` + `h` / `j` / `k` / `l` | Direct, no prefix |
| Resize Pane (Left / Down / Up / Right) | `Prefix` + `Shift` + `H` / `J` / `K` / `L` | Step resize |
| Close Pane | `Prefix` + `x` | No confirmation |
| Toggle Zoom (Fullscreen) | `Prefix` + `z` | |
| Swap Pane Left / Right | `Prefix` + `<` / `>` | |

## Tabs (tmux Windows)

| Action | Shortcut | Notes |
|---|---|---|
| New Tab | `Prefix` + `c` | Inherits CWD |
| Next Tab | `Alt` + `n` | Direct, no prefix |
| Previous Tab | `Alt` + `p` | Direct, no prefix |
| Switch Tab by Index | `Prefix` + `1..9` | |

## Session & Management

| Action | Shortcut | Notes |
|---|---|---|
| Reload Config | `Prefix` + `r` | Live reload |
| Copy Mode | `Prefix` + `Enter` | Scroll / selection mode |
| Toggle Sidebar | `Prefix` + `b` | Built-in |
| Detach Session | `Prefix` + `q` | Built-in |
| Quick Switch / Go To | `Prefix` + `g` | Built-in |
| Help | `Prefix` + `?` | Built-in |
