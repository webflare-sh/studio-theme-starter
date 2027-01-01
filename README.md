# Webflare Studio Starter

Starter is a neutral Liquid theme for Webflare Studio. The theme key is `starter`.
It ships editable templates for all [13 standard blocks](COMPATIBILITY.md).
It needs no platform block fallbacks, build step, theme JavaScript or external
runtime dependencies.

## Getting started

Use the repository root as the theme directory. To start from a snapshot,
copy `theme.json`, `theme.css`, the three root Liquid files and the entire
`blocks/` and `partials/` directories into your project. Keep the MIT license
with the project. Edit the sources directly, then run the Webflare Studio CLI
from the directory containing `theme.json`.

```sh
webflare-studio theme validate . --json
```

Check that `validation.templateBlocks` lists 13 entries and
`validation.fallbackBlocks` is empty. See [Conformance](COMPATIBILITY.md#conformance)
for the locale checks.

## Navigation and accessibility

Studio shows a menu button on narrow screens. Press Enter or Space to toggle
the stacked links. On wide screens, the links appear in a row when they fit.
The language switcher stays outside the menu and appears only when the page
has more than one published language.

Liquid v1 does not allow themes to set `id` or `tabindex` on `<main>`.
Starter will add a skip link once Studio guarantees a target for the main
landmark on every page.

## Theme files

| File | Purpose |
| --- | --- |
| `theme.json` | Versions, template paths, settings and presets |
| `shell.liquid` | Header, main sections and footer |
| `header.liquid` | Home link, branding and responsive primary navigation |
| `blocks/*.liquid` | One template per standard block, including hero and column slots |
| `partials/heading.liquid` | Shared headings at the level Studio supplies |
| `partials/language-switcher.liquid` | Published translations when a page has more than one language |
| `footer.liquid` | Footer text, links and optional consent notice |
| `theme.css` | Scoped styles for both text directions and color modes |

Hero and column layouts stack on narrow screens. Cards, metrics and logos
adapt to the space available inside their container. FAQs use native
disclosures. Studio supplies the rich text, authorized media and form controls.

## Settings and presets

The `light` and `dark` presets set the mode, primary color and accent color.
They preserve the site’s branding, corner radius and font choice.

| Group | Setting | Default and behavior |
| --- | --- | --- |
| Appearance | `colorMode` | `light` or `dark`, initially `light` |
| Appearance | `primaryColor` | `#1f4e5f` for the primary color token |
| Appearance | `accentColor` | `#8a5a19` for the accent color token |
| Appearance | `contentRadius` | 8 px, adjustable from 0 to 24 px |
| Appearance | `bodyFont` | `Inter` or `system-ui`, initially `Inter` |
| Branding | `logo` | Optional site image, sized with CSS |
| Branding | `showSiteName` | Enabled by default. The name always appears when there is no logo. |
| Branding | `tagline` | Optional localized text below the home link |

## Third-Party Assets and Fonts

Studio supplies **Inter** by the Inter Project Authors through the
`--wf-font-body` token. Inter is licensed under the
[SIL Open Font License 1.1](https://github.com/rsms/inter/blob/master/LICENSE.txt).
This repository bundles no third-party font or asset files.

## License

[MIT License](LICENSE) © 2027 Webflare OÜ. See the [changelog](CHANGELOG.md)
for release notes.
