# Overlay input handling has no single owner

## Summary

Two user-visible bugs — Esc not dismissing the emoji picker, and Tab not
cycling emoji categories — turn out to have **two different root causes** that
are both symptoms of one missing abstraction: **nothing owns the questions
"an overlay is open, who gets this key?" and "what does closing an overlay
mean?"** Both are currently answered ad hoc, per overlay, and rediscovered
every time someone notices a bug.

This document catalogs the bug surface (with repros) and proposes a small,
low-risk refactor that fixes the whole class instead of one key at a time.

## Root cause

The main loop dispatches keys in this order (`src/main.rs`, ~L1913):

```
keybinding-capture  →  handle_global_key  →  handle_overlay_key  →  mode handler
```

and `KeyBindings::resolve()` checks the **global bindings map first, regardless
of mode** (`src/keybindings.rs`, ~L132). Therefore **any globally-bound key
beats every overlay.** That gap produces two independent failure families:

- **Mode A — dispatch order.** A global binding steals a key the open overlay
  wanted. *(the Tab bug)*
- **Mode B — state/visibility desync.** A per-overlay `close()`/`clear()` resets
  the overlay's internal state without updating `current_overlay`, or vice
  versa. *(the Esc bug)*

They look identical to a user ("the overlay is broken") but need different
fixes, which is exactly why they keep getting patched one at a time.

## Evidence: global bindings vs. their guards

Every profile (Default / Emacs / Minimal) binds these **globally**. Only two
are correctly gated when an overlay is open:

| Global key            | Action                | Guarded when overlay open?                         |
| --------------------- | --------------------- | -------------------------------------------------- |
| `Ctrl+C`              | Quit                  | ✅ unconditional (correct — escape hatch)          |
| `Ctrl+L`              | Lock                  | ✅ unconditional (defensible — security)           |
| `Tab` / `Shift+Tab`   | Next/PrevConversation | ✅ **now** (this branch); Prev was *never* guarded |
| `PageUp` / `PageDown` | Chat scroll           | ❌ leaks                                            |
| `Ctrl+P`              | CommandPalette        | ❌ leaks (Default/Minimal)                          |
| `Ctrl+←/→`            | ResizeSidebar         | ❌ leaks                                            |
| `Alt+S` / `Ctrl+S`    | SidebarSearch         | ❌ leaks (Emacs/Minimal)                            |

The dangerous ones are **plain, unmodified keys** (`Tab`, `PageUp`, `PageDown`)
— precisely what text- and list-overlays want.

## Bug matrix

### Mode A — dispatch order

Confirmed with repros (executable regression tests in `src/app_tests.rs`,
`#[ignore]`d until this refactor lands — run `cargo test --bin siggy -- --ignored`):

| #  | Bug                                                                                             | Status                 |
| -- | --------------------------------------------------------------------------------------------- | ---------------------- |
| A1 | `Tab`/`Shift+Tab` switch conversations behind *any* overlay (broke emoji category cycling)     | ✅ fixed (this branch) |
| A2 | `PageUp`/`PageDown` scroll the hidden chat behind any overlay; on close chat is misplaced       | 🔴 confirmed, unfixed  |
| A3 | `Ctrl+P` replaces the current overlay with the command palette, orphaning its state            | 🔴 confirmed, unfixed  |
| A4 | `Ctrl+←/→` resizes the sidebar/layout underneath an open modal                                 | 🔴 confirmed, unfixed  |
| A5 | `Alt+S`/`Ctrl+S` (Emacs/Minimal) opens the sidebar filter *over* the current overlay (clobber) | 🔴 confirmed, unfixed  |

The multiplier (this is the real argument):

| #  | Bug                                                                                                                                                                                                                                                                                                                                                            |
| -- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| A6 | Configurable keybindings (#138) makes this a **data-entry** hazard. Rebind *any* global action to a plain char (e.g. `NextConversation → n`) and that character becomes dead in the composer **and** in every type-to-filter overlay — emoji picker, contacts, forward, search, palette, sidebar filter (all route printable chars to filter text). A modal annoyance becomes silent input corruption. |

### Mode B — state/visibility desync

| #  | Bug                                                                                     | Status                    |
| -- | -------------------------------------------------------------------------------------- | ------------------------- |
| B1 | Esc leaves emoji picker (Input source) visually open — `close()` reset state, not overlay | ✅ fixed (this branch)    |
| B2 | Same bug in Autocomplete, historically (PR #346)                                        | ✅ fixed once already      |
| B3 | ~23 overlays each hand-wire close/clear; any one can desync visibility from state       | ⚠️ audit target           |

## "We keep patching this"

The codebase has special-cased these two invariants **six** times, ad hoc:

1. Keybinding-capture intercepts before globals (`src/main.rs`)
2. Lock screen intercepts before globals (top of `handle_global_key`)
3. Autocomplete `Next` guard (#345)
4. Autocomplete Esc visibility fix (#346)
5. `Next`/`Prev` overlay guard (this branch)
6. Emoji-picker Esc close fix (this branch)

Items 1 and 2 already prove the interception pattern works. The refactor just
generalizes what has been done piecemeal.

## Proposed refactor

Establish one invariant with one owner.

1. **Overlay-first dispatch.** When an overlay is active, `handle_overlay_key`
   runs *before* globals. Only an `ALWAYS_GLOBAL` allowlist (`Quit`, `Lock`)
   bypasses it. `handle_overlay_key` already returns `(consumed, _)`, so keys an
   overlay doesn't want (e.g. `PageUp` in the emoji picker) are *swallowed*
   rather than falling through to chat scroll — unless a handler explicitly
   opts to forward them.

2. **Single close authority.** One `App::close_overlay()` that also resets the
   associated domain state, so no handler can flip one without the other. This
   removes Mode B by construction.

### Why it is low-risk

- The interception pattern already ships (lock screen, keybinding capture).
- The consumed/not-consumed signal already exists on `handle_overlay_key`.
- 792 passing tests plus the A2–A5 regression targets give a red→green safety
  net to refactor against.

## Acceptance criteria

- Remove the `#[ignore]` from `pageup_does_not_scroll_chat_behind_overlay`,
  `ctrl_p_does_not_clobber_open_overlay`,
  `resize_sidebar_suppressed_while_overlay_open`, and
  `sidebar_search_does_not_clobber_open_overlay`; all pass.
- The full suite stays green.
- No new per-overlay guards are introduced — the fix lives in the dispatch/close
  seam, not in individual handlers.
