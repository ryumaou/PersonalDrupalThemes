# Generic Label

Generic Label is a Drupal 11 theme inspired by the no-frills grocery aisle of the 1980s. It uses black ink on white, a muted olive-grey stripe, square rules, and Allerta Stencil headings. Navigation and small labels use a system monospace font. The Allerta Stencil font and its Open Font License ship with the theme.

[Read TIME’s 1977 account of Jewel’s plain-label groceries](https://time.com/archive/6849489/business-no-brand-groceries/).

## Install

Copy this directory to your Drupal web root under `themes/custom/generic_label`. Enable **Generic Label** and set it as default under **Appearance**, or run:

```sh
drush theme:enable generic_label
drush config:set system.theme default generic_label -y
drush cache:rebuild
```

Under **Structure → Block layout**, put Site branding in Branding, Main navigation in Primary navigation, Status messages in Status messages, and Page title and Main page content in Content. Hero, Feature sections, the sidebars, and Footer are optional. For a text-only masthead, turn off the logo and enable the site name in the Site branding block settings. Set the main navigation block to show at least two levels for submenus.

## Customize

Edit `css/tokens.css` to change the palette and typography. Use `design-card` and `design-grid` to lay out label-style cards, or use the provided Twig components under `templates/design`. If a hero block already contains the page heading, hide the separate Page title block on that route.

[Open the static preview](../../../previews/generic_label.html) to see the design with sample pantry content.
