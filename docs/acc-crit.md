# Acceptance Criteria

What the Mechanicum Dark theme must show.

## Authors

- `@kj` Konrad Jelen

## Menu `MENU`

Menu popups and the dividers between their groups

- log: 2026-12-03T16:18:26Z @kj category created

- [ ] `ACC-MENU-1-DIVIDER` **Menu group dividers render as a subtle theme rule** - MEDIUM; the divider between menu groups is the theme gold thread, not a black line
  - test: open a menu with two groups in Chrome and screenshot it; the divider renders as the theme gold thread, not a black line
  - test-tags: MANUAL
  - mechanism: 2026-12-03T16:18:26Z @kj the separator rule draws border-top 1px dashed var(--mech-gold-dark) with mix-blend-mode normal on the #181211 menu
  - log: 2026-12-03T16:18:26Z @kj added
