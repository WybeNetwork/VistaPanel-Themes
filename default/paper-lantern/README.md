# Paper Lantern
An override for VistaPanel's Jupiter theme that restores the original Paper Lantern look and feel.

This folder is the shared base used by every theme based on Paper Lantern. Themes import it at the top of their stylesheet, then define their own `--vpt-*` variables and any theme-specific extras below:

```css
@import url('../../default/paper-lantern/styles.css');

:root, :root[data-theme="light"], :root[data-theme="dark"], html[data-theme] {
  --vpt-accent: #ff6c2c;
  --vpt-primary: #ff6c2c;
  --vpt-card-bg: #ffffff;
  /* ... */
}
```

Minified theme stylesheets import `../../default/paper-lantern/styles.min.css` instead.

## Icons
`styles.css` and `styles.min.css` automatically import `icon_spritemap.css`, restoring the original Paper Lantern icons on Jupiter's home tiles and module page headings. 

Theme icon stylesheets are optional at the asset level: if you copy only the theme stylesheet without its `icon_spritemap.css` (and image assets), Jupiter's default Bootstrap icons remain visible because the shared base does not hide or replace them.

## Installation
Use it like any other theme:

Regular:
```html
<link rel="stylesheet" type="text/css" href="https://mydomain.com/default/paper-lantern/styles.css">
```

Minified:
```html
<link rel="stylesheet" type="text/css" href="https://mydomain.com/default/paper-lantern/styles.min.css">
```

The shared override is imported by the other themes with a relative path, so keep the directory structure intact when self hosting, or use the CDN.

## Configuration
The override is driven by CSS custom properties. The most useful groups are:

- **Layout and chrome**:
  - `--vpt-topbar-h`
  - `--vpt-brand-w`
  - `--vpt-brand-bg`
  - `--vpt-brand-text`
  - `--vpt-brand-mobile-bg`
  - `--vpt-topbar-bg`
  - `--vpt-topbar-text`
  - `--vpt-side-bg`
  - `--vpt-side-border`
  - `--vpt-side-text`
  - `--vpt-side-hover-text`
  - `--vpt-side-hover-bg`
  - `--vpt-side-active-text`
  - `--vpt-side-active-bg`
  - `--vpt-side-active-border-left`
- **Palette**:
  - `--vpt-body-bg`
  - `--vpt-surface`
  - `--vpt-surface2`
  - `--vpt-surface3`
  - `--vpt-border`
  - `--vpt-card-bg`
  - `--vpt-card-border`
  - `--vpt-card-border-decl`
  - `--vpt-card-radius`
  - `--vpt-card-shadow`
  - `--vpt-body-text`
  - `--vpt-heading`
  - `--vpt-muted`
  - `--vpt-link`
  - `--vpt-link-hover`
  - `--vpt-accent`
  - `--vpt-primary`
  - `--vpt-primary-hover`
  - `--vpt-on-primary`
- **Typography**:
  - `--vpt-body-font`
  - `--vpt-heading-font`
  - `--vpt-body-font-size`
  - `--vpt-card-title-size`
  - `--vpt-card-title-weight`
  - `--vpt-card-title-transform`
- **Cards and tiles**:
  - `--vpt-card-header-bg`
  - `--vpt-card-header-text`
  - `--vpt-card-header-border`
  - `--vpt-card-header-padding`
  - `--vpt-card-body-padding`
  - `--vpt-tile-bg`
  - `--vpt-tile-border`
  - `--vpt-tile-text`
  - `--vpt-tile-hover-bg`
  - `--vpt-tile-hover-border`
  - `--vpt-tile-hover-text`
  - `--vpt-tile-gap`
  - `--vpt-tool-grid-cols`
  - `--vpt-tool-icon-display`
- **Forms and buttons**:
  - `--vpt-input-bg`
  - `--vpt-input-border`
  - `--vpt-input-text`
  - `--vpt-input-radius`
  - `--vpt-input-height`
  - `--vpt-btn-radius`
  - `--vpt-btn-height`
  - `--vpt-btn-default-bg`
  - `--vpt-btn-default-border`
  - `--vpt-btn-default-text`
  - `--vpt-btn-default-hover-bg`
- **Modules**:
  - `--vpt-module-bg`
  - `--vpt-module-border`
  - `--vpt-module-shadow`
  - `--vpt-module-radius`
  - `--vpt-module-padding`
  - `--vpt-page-header-size`
  - `--vpt-page-header-weight`
  - `--vpt-page-header-border-left`
  - `--vpt-table-head-bg`
  - `--vpt-table-head-color`
  - `--vpt-table-cell-padding`
  - `--vpt-h2-size`
  - `--vpt-progress-h`
  - `--vpt-progress-bg`
  - `--vpt-progress-bar`
- **Menus and feedback**:
  - `--vpt-menu-bg`
  - `--vpt-menu-hover-bg`
  - `--vpt-menu-hover-text`
  - `--vpt-success`
  - `--vpt-warning`
  - `--vpt-danger`
  - `--vpt-info`
  - `--vpt-selection-bg`
  - `--vpt-selection-text`

All defaults can be seen in `styles.css` and any variable can be overridden in a theme's token block or with custom rules at the bottom of its stylesheet.
