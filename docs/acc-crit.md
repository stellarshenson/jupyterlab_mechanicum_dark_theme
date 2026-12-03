# Acceptance Criteria

What the Mechanicum Dark theme must show.

## Authors

- `@kj` Konrad Jelen

## Menu `MENU`

Menu popups and the dividers between their groups

- log: 2026-12-03T16:18:26Z @kj category created

- [x] `ACC-MENU-1-DIVIDER` **Menu group dividers render as a subtle theme rule** - MEDIUM; the divider between menu groups is the theme gold thread, not a black line
  - evidence: screenshot /home/lab/workspace/private/jupyterlab/tmp/workflows/theme-dividers/screens/mechanicum-dark.png samples separator rgb(138, 106, 44) = expected rgb(138, 106, 44), 9/9 separator rows match, menu background rgb(24, 18, 17)
  - test: open a menu with two groups in Chrome and screenshot it; the divider renders as the theme gold thread, not a black line
  - test-tags: MANUAL
  - mechanism: 2026-12-03T16:18:26Z @kj the separator rule draws border-top 1px dashed var(--mech-gold-dark) with mix-blend-mode normal on the #181211 menu
  - log: 2026-12-03T16:18:26Z @kj added
  - log: 2026-12-03T16:40:28Z @kj closed: closed
