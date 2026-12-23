# Changelog

<!-- <START NEW CHANGELOG ENTRY> -->

## [1.0.18] - 2026-12-23

### Changed

- Upgrade to extension template v4.7.0 and Makefile 1.50

### Fixed

- Terminals in JupyterLab 4.7 no longer show a second scrollbar beside the browser's own. The hidden bar was the one that could be dragged: scroll the terminal history with the mouse wheel or Shift+PageUp

## [1.0.16] - 2026-12-03

### Fixed

- Menu group dividers use the reference divider's colour with normal blending, in place of the near-black multiplied line. JupyterLab core sets `mix-blend-mode: multiply` on the separator, which multiplied the theme's gold dashed seam against the dark menu; Mechanicum keeps its gold dashed seam and gains normal blending
- The label of an unselected tab coloured by `jupyterlab_colourful_tab_extension` reads at a contrast of at least 4.5 on the extension's six fills, up from 2.94 on lemon (`DEF-TABS-5`)

## [1.0.15] - 2026-11-03

### Changed

- No change to the theme: released with the other themes after the bookmarks panel gained a divider above its first section band, which this theme already shows

## [1.0.14] - 2026-10-31

### Changed

- Require Python 3.12

## [1.0.13] - 2026-10-31

### Changed

- Apply the template files and packages the upgrade left out

<!-- <END NEW CHANGELOG ENTRY> -->

## [1.0.11] - 2026-10-30

### Changed

- The npm package is now `@stellarshenson/jupyterlab-mechanicum-dark-theme`. The old package `jupyterlab_mechanicum_dark_theme` stays on npm at 1.0.9. The PyPI distribution and `pip install jupyterlab-mechanicum-dark-theme` do not change
- The theme now requires JupyterLab 4.6.0 or newer (was 4.0.0) and Python 3.10 or newer (was 3.8)
- The project moves to extension template v4.6.5 and Makefile 1.46

## [1.0.9] - 2026-10-14

### Fixed

- The file browser row under a dragged file is readable: parchment text on crimson with a gold line on every side, in place of parchment text on pale parchment (1.3:1 → 8.3:1)
- The drag image of a file uses the sidebar colour with the main text colour and an accent border, in place of a half-transparent fill under grey text

## [1.0.7] - 2026-10-07

### Fixed

- The gold line of the selected tab has one colour along its top, its sides and its top corners. In 1.0.5 one pixel at each top corner was brighter than the line beside it; it showed on the selected tab of a tab bar that is not the active one, in a split layout (`DEF-TABS-4`)

## [1.0.5] - 2026-10-07

### Fixed

- The selected tab joins the strip under the tab bar. The strip has the end colour of the tab's crimson gradient, and the tab's gold line no longer runs along its bottom (`DEF-TABS-1`)
- A tab coloured by `jupyterlab_colourful_tab_extension` no longer keeps a crimson block at its left edge and at its right edge (`DEF-TABS-2`)

### Changed

- Terminal default text is grey-green `#9eb59c`, the colour of an old terminal, where it was parchment. All other text keeps its colour (`DEF-TERM-3`)

## [1.0.3] - 2026-10-07

### Changed

- Scrollbars are thin. Every scrolling area in JupyterLab now draws the narrow scrollbar that the MOTD tab of `jupyterlab_galaxahub_motd_extension` uses: 10px wide in Chrome, where it was 15px. The thumb and track colours are unchanged

## [1.0.1] - 2026-10-03

### Added

- First public release of the theme, on the project structure of the steel dark theme: Mechanicum colours in `style/variables.css`, the ornament in `style/mechanicum.css` and its images in `style/images/`
