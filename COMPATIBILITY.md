# Starter compatibility

| Contract | Starter 1.0.0 |
| --- | --- |
| Manifest | v1 |
| Theme API | v1 |
| Liquid contract | v1 |
| Content API | v4 |
| Theme settings schema | v1 |
| Runtime | `template` |

## Standard blocks

S1 delegates all 13 standard blocks to Studio through `wf_sections`. The
manifest omits `templates.blocks` so Studio selects its fallback for each block.
Custom Liquid block templates are planned for S2.

| Block identifiers | S1 support |
| --- | --- |
| `hero`, `columns` | Platform fallbacks with nested slots |
| `richText`, `image`, `cta`, `form` | Platform fallbacks |
| `features`, `stats`, `testimonials`, `faq` | Platform fallbacks |
| `steps`, `logoCloud`, `pageCards` | Platform fallbacks |

Studio owns the interactive form and consent controls. The theme displays the
consent notice when supplied.

## Main landmark

Liquid v1 rejects theme-authored `id` and `tabindex` attributes on `<main>`.
Section anchors depend on page content. Starter will add a skip link once
Studio guarantees a target for the main landmark on every page.
