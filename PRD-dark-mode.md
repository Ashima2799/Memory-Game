# PRD: Dark Mode for Memory Game

## Purpose
Add a user-selectable dark theme to the Memory Game that improves readability in low-light environments and provides a modern look-and-feel.

## Goals
- Provide a toggle to switch between Light and Dark themes.
- Persist the user's theme choice across sessions using `localStorage`.
- Use CSS custom properties to keep theming simple and maintainable.
- Make the toggle keyboard-accessible and screen-reader friendly.

## Non-Goals
- Implement a full theme editor or multiple color schemes.
- Change game mechanics or layout.

## User Stories
- As a player, I want a dark theme so the app is easier on my eyes at night.
- As a returning player, I want the theme I selected to be remembered.

## Acceptance Criteria
- A visible toggle labeled for theme switching appears in the controls area.
- Switching theme updates colors across the UI (background, cards, text, controls).
- The theme selection is stored in `localStorage` and reapplied on page load.
- The toggle is operable by keyboard and exposes its state via `aria-pressed`.
- No regressions to existing game functionality.

## Design
- Add a `data-theme="dark"` attribute on the `<html>` element for dark theme variables.
- Provide a compact toggle button in the `.controls` bar (icon + label).
- Use existing CSS variables for colors; override them in the `[data-theme="dark"]` block.

## Implementation Plan (Step-by-step)
1. Add dark-theme CSS variables in the `<style>` block.
2. Add a `.theme-toggle` button into the `.controls` area.
3. Expose the toggle in JS (query selector) and add `applyTheme`, `toggleTheme`, `loadTheme` helpers.
4. Persist theme choice using `localStorage` key `memoryGameTheme`.
5. Ensure the toggle updates its `aria-pressed` state and visible label.
6. Test by loading the page and toggling themes; verify persistence after reload.

## Testing
- Functional: Toggle to dark, reload page → theme remains dark.
- Visual: Inspect cards, background, and text contrast in dark mode.
- Accessibility: Toggle via keyboard (Enter/Space) and verify `aria-pressed` and focus styles.

## Rollout
- Commit changes to a feature branch and open a PR describing the PRD and implementation.
- Manual QA on desktop and mobile browser widths.

---

Created by agent to implement dark theme feature for memory-game-GHCP.
