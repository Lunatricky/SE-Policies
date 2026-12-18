# UI design

- **The mockup is the visual reference.** Reuse its CSS tokens (colors, spacing, fonts, shadows, icons) from one tokens file. Don't invent new colors or styles. Where the mockup and the spec disagree on behaviour, the spec wins.
- **Calm and minimal:** one main view, with little shown at once. Extra details appear **on hover** (tooltips), in **menus** (right-click or `…`), in drawers or in Settings. No status bars or legends that are always visible. Prefer icon buttons with tooltips over rows of text buttons.
- **The current item is shown by color only.** No "you are here" labels.
- **Consistent actions across panes:** if an action exists in one pane (e.g. a tree and a list), it works the same way in the others, with the same menu, shortcuts, drag and drop and selection rules. Shortcuts act on the **focused** pane only, and the focused pane has a calm, visible focus indicator.
- **Standard input:**
  - Mouse back/forward buttons and `Alt+←/→` go back and forward. `Alt+↑` goes to the parent.
  - Single click selects, double-click or `Enter` opens.
  - Ctrl/Shift multi-select, `Ctrl+A`, `Esc` closes the topmost layer, `F2` renames, `Del` deletes (with undo).
  - Shortcuts are ignored while a text field has focus.
- **Keyboard first:** everything can be reached by keyboard. Shortcuts are listed behind a `?` icon.
