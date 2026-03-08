# Chrome Mac Hidden Keyboard Shortcuts

A complete reference of undocumented keyboard shortcuts in Chrome for macOS, sourced from the Chromium source files `global_keyboard_shortcuts_mac.mm` and `main_menu_builder.mm`.

These shortcuts are either explicitly hidden from help pages or buried in menus where almost no one looks.

---

## Tab Navigation

| Shortcut | Action |
|----------|--------|
| `⌘ + Shift + ]` | Next tab |
| `⌘ + Shift + [` | Previous tab |
| `Ctrl + PageDown` | Next tab |
| `Ctrl + PageUp` | Previous tab |
| `⌘ + Option + →` | Next tab |
| `⌘ + Option + ←` | Previous tab |

## Tab Reordering

| Shortcut | Action |
|----------|--------|
| `Ctrl + Shift + PageDown` | Move tab right |
| `Ctrl + Shift + PageUp` | Move tab left |

## Tab Selection

| Shortcut | Action |
|----------|--------|
| `⌘ + 1` through `⌘ + 8` | Jump to tab 1–8 |
| `⌘ + 9` | Jump to last tab |

> Numpad equivalents of all tab selection shortcuts also work.

## Tab Groups

These are entirely undocumented and have no other keyboard-accessible path.

| Shortcut | Action |
|----------|--------|
| `⌘ + Ctrl + C` | Add current tab to a group |
| `⌘ + Ctrl + P` | Create new tab group |
| `⌘ + Ctrl + W` | Close current tab group |
| `⌘ + Ctrl + X` | Focus next tab group |
| `⌘ + Ctrl + Z` | Focus previous tab group |

## DevTools

| Shortcut | Action |
|----------|--------|
| `⌘ + Shift + C` | Inspect element |
| `⌘ + Option + C` | Inspect element (alternate binding) |

## Other

| Shortcut | Action |
|----------|--------|
| `⌘ + Shift + M` | Open profile / avatar menu |
| `⌘ + Option + L` | Open downloads |
| `⌘ + Option + ↓` | Focus next pane |
| `⌘ + Option + ↑` | Focus previous pane |
| `⌘ + Shift + Option + A` | Focus inactive popup (accessibility) |
| `⌘ + Option + N` | New split tab |

---

## Find Bar Power Features (`main_menu_builder.mm`)

These live in the Edit > Find submenu but are almost never seen.

| Shortcut | Action |
|----------|--------|
| `⌘ + E` | Load selection into find buffer **without opening the find bar** |
| `⌘ + J` | Jump to selection (scroll page to where selection is) |

### Why `⌘ + E` matters

`⌘ + E` is arguably the most powerful shortcut on this entire list:

1. Select any text on the page
2. Press `⌘ + E` — the find buffer is silently loaded
3. Close the find bar (or never open it)
4. Use `⌘ + G` / `⌘ + Shift + G` to cycle through every match on the page

You get full find-next / find-previous navigation without the find bar ever appearing on screen.

## Alternate Key Equivalents

These fire correctly but are not visible in any menu.

| Shortcut | Action | Notes |
|----------|--------|-------|
| `⌘ + Option + V` | Paste and match style | Alternate to `⌘ + Shift + V` |
| `⌘ + Ctrl + F` | Fullscreen | Alternate binding, macOS 12+ only |

---

## Debug-Only Shortcuts

These require the `kUIDebugTools` feature flag and do nothing in standard Chrome builds.

| Shortcut | Action |
|----------|--------|
| `Ctrl + Shift + Option + T` | Toggle tablet mode |
| `Ctrl + Shift + Option + V` | Print view tree |
| `Ctrl + Shift + Option + M` | Print view tree details |

---

## Sources

- `chrome/browser/ui/views/frame/global_keyboard_shortcuts_mac.mm`
- `chrome/browser/ui/cocoa/main_menu_builder.mm`

Shortcuts sourced from the [Chromium](https://chromium.googlesource.com/chromium/src) open-source project.
