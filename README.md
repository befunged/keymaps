

# Programmer Keymap v1.0

## Meta

| Shortcut | Action |
|-----------|----------|
| `Ctrl+Alt+K` | Open Keymap |

## Navigation

| Shortcut | Action |
|-----------|----------|
| `F3` | Go To Definition |
| `F12` | Go To Definition |
| `Shift+F3` | Find References / Usages |
| `Alt+Left` | Navigate Back |
| `Alt+Right` | Navigate Forward |
| `Ctrl+L` | Go To Line |

## Files, Types & Symbols

| Shortcut | Action |
|-----------|----------|
| `Ctrl+Shift+R` | Open File / Resource |
| `Ctrl+P` | Open File (Alternative) |
| `Ctrl+Shift+T` | Open Type / Class |
| `Ctrl+T` | Open Symbol |

## Search

| Shortcut | Action |
|-----------|----------|
| `Ctrl+F` | Search |
| `Ctrl+K` | Find Next |
| `Ctrl+Shift+K` | Find Previous |

## Refactoring & Quick Actions

| Shortcut | Action |
|-----------|----------|
| `F2` | Rename |
| `Ctrl+1` | Quick Fix / Intention Action |

## Debugging

| Shortcut | Action |
|-----------|----------|
| `F5` | Debug |
| `Ctrl+F5` | Run Without Debugging |
| `F9` | Toggle Breakpoint |
| `F10` | Step Over |
| `F11` | Step Into |
| `Shift+F11` | Step Out |

---

## Mental Model

| If I know... | Use |
|-------------|-----|
| File name | `Ctrl+Shift+R` |
| Type/Class name | `Ctrl+Shift+T` |
| Symbol name | `Ctrl+T` |
| Line number | `Ctrl+L` |
| Symbol under cursor | `F3` |
| Who uses a symbol | `Shift+F3` |
| Previous location | `Alt+Left` |
| Next location | `Alt+Right` |
| How to fix a warning/error | `Ctrl+1` |
| Need to rename safely | `F2` |
| Need to run | `Ctrl+F5` |
| Need to debug | `F5` |

---

## Design Principles

- CUA editing remains unchanged (`Ctrl+C`, `Ctrl+V`, `Shift+Cursor`, `Ctrl+Cursor`, etc.).
- `F3` is the primary semantic navigation key.
- Files, Types, Symbols, and Lines are distinct navigation concepts.
- Debugging follows the Visual Studio convention (`F5`, `F9`, `F10`, `F11`).
- Key bindings should be consistent across:
  - VS Code
  - IntelliJ IDEA
  - PyCharm
  - Windows
  - macOS
  - Linux