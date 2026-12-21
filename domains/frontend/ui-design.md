# UI design and web frontend

## Visual & interaction design
- **The mockup is the visual reference.** Reuse its CSS tokens (colors, spacing, fonts, shadows, icons) from one tokens file. Don't invent new colors or styles. Where the mockup and the spec disagree on behavior, the spec wins.
- **Calm and minimal:** one main view, with little shown at once. Extra details appear **on hover** (tooltips), in **menus** (right-click or `…`), in drawers, or in Settings. No status bars or legends that are always visible. Prefer icon buttons with tooltips over rows of text buttons.
- **The current item is shown by color only.** No "you are here" labels.
- **Consistent actions across panes:** if an action exists in one pane (e.g. a tree and a list), it works the same way in the others, with the same menu, shortcuts, drag-and-drop, and selection rules. Shortcuts act on the **focused** pane only, and the focused pane has a calm, visible focus indicator.
- **Standard input:**
  - Mouse back/forward buttons and `Alt+←/→` go back and forward. `Alt+↑` goes to the parent.
  - Single click selects, double-click or `Enter` opens.
  - Ctrl/Shift multi-select, `Ctrl+A`, `Esc` closes the topmost layer, `F2` renames, `Del` deletes (with undo).
  - Shortcuts are ignored while a text field has focus.
- **Keyboard first:** everything can be reached by keyboard. Shortcuts are listed behind a `?` icon.

## Feedback & progress (required for all interactive apps)
- **Immediate feedback on every click:** every interactive button or control shows a visible reaction at once (pressed/disabled state, spinner, or inline status), so the user never wonders whether the click registered. Disable a button while its action runs to prevent double submits.
- **Show what background work is doing:** any task that isn't instant shows a progress bar or a live status line saying what is happening (step name, count, or percent), and ends with a clear success or error message. Errors are never silent.
- **Safe exceptions:** skip these only where they clearly make no sense (e.g. a truly instant toggle, or a headless/CLI-only tool, which prints progress to the terminal instead).

## Web & local dashboard engineering
- **XSS & output escaping:** treat all external and OS-sourced strings (process names, command lines, hostnames, file paths, user input) as untrusted. Prefer `textContent` / DOM creation over `innerHTML`; when rendering HTML templates, escape all dynamic values for their exact context (HTML, attribute, URL).
- **Explicit MIME & cache headers:** serve embedded or static UI assets with explicit `Content-Type` (`text/html; charset=utf-8`, `text/javascript; charset=utf-8`, `text/css; charset=utf-8`) and `X-Content-Type-Options: nosniff`. For local embedded dashboards, set `Cache-Control: no-store` so rebuilds never serve stale JS/CSS.
- **Filterable views & empty states:** for noisy lists, provide toggleable filter chips with live counts, sensible defaults that hide low-signal noise, and `localStorage` persistence. Always render a clear empty state explaining why nothing matches (e.g. "12 items hidden by filters") with a one-click reset.
- **Accessible focus & live status:** every interactive control has an accessible label and visible focus ring; announce async results/toasts with `aria-live="polite"` and mark busy containers with `aria-busy="true"`.

## Automated frontend tests
Extends [`policies/testing-and-quality.md`](../../policies/testing-and-quality.md) for apps with a UI.
- **Contract-matched mocks & global UI guardrails:** unit and E2E mocks of backend/IPC layers resolve and reject with the **exact structured error shape** the real backend emits — never simplified plain strings. Every E2E suite has a global guardrail that fails any test if a visible toast, banner, or UI text renders `[object Object]` or a raw internal error code, or if an uncaught page/console error occurs.
- **Cross-view interaction matrix:** every primary view is covered by one shared E2E matrix that tests empty-state interactions (e.g. right-click/context menu on an empty pane), native wheel scrolling inside scrollable sub-panes, single/Ctrl/Shift multi-select where applicable, core keyboard shortcuts, and immediate visual feedback on interactive clicks.
- **Real built-app smoke test before release (desktop / native-bridge apps):** keep a runnable pre-release smoke test that launches the **real built binary** against an isolated temporary fixture folder and data directory, to catch IPC serialization, OS/filesystem, and WebView quirks that mocked browser tests cannot see.
