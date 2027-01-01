# Starter compatibility

| Contract | Starter |
| --- | --- |
| Manifest | v1 |
| Theme API | v1 |
| Liquid contract | v1 |
| Content API | v4 |
| Theme settings schema | v1 |
| Runtime | `template` |

## Standard blocks

Starter declares all 13 standard blocks in `theme.json` under `templates.blocks`.
Each uses a custom Liquid template in `blocks/`. No platform block fallbacks
are required.

| Block | Template | Behavior |
| --- | --- | --- |
| `hero` | `hero.liquid` | Heading and intro, then `content` and `media` slots |
| `columns` | `columns.liquid` | `left` then `right`, with a full-width track for a single populated slot |
| `richText` | `rich-text.liquid` | One `wf_richtext` insertion |
| `image` | `image.liquid` | Authorized source and escaped alt text |
| `features` | `features.liquid` | Responsive article grid when at least one row has a title or text |
| `cta` | `cta.liquid` | Optional title and copy with a `wf_link` action |
| `form` | `form.liquid` | One `wf_form` insertion |
| `stats` | `stats.liquid` | Metric list with directionally isolated values |
| `testimonials` | `testimonials.liquid` | Quote figures with attribution and optional portraits |
| `faq` | `faq.liquid` | Native disclosures with `wf_richtext` per answer |
| `steps` | `steps.liquid` | Ordered list with custom markers or step numbers |
| `logoCloud` | `logo-cloud.liquid` | Logos with alt text and optional links |
| `pageCards` | `page-cards.liquid` | One `wf_link` per card, with optional image and action label |

The first nonblank root hero heading becomes the page’s `h1`. Studio supplies
the page title when no hero has a heading. The shared heading partial follows
`position.headingTag` and `position.itemHeadingTag` for later heroes, group
headings and item titles.

Each container calls both slots exactly once. Hero content accepts `richText`
and `cta`, and hero media accepts `image`. Each column accepts `richText`,
`image`, `features`, `cta`, `form`, `stats`, `testimonials`, `faq` and `steps`.

Content API v4 projects `alt` for images and omits `caption`. The template
checks the supplied fields before displaying an optional caption. Studio owns
the interactive form and consent controls. Static previews show form titles.

## Conformance

Run `webflare-studio theme validate . --json` from the theme root. Expect
13 entries in `validation.templateBlocks` and `[]` in `validation.fallbackBlocks`.
CI checks the license, standard block keys, file paths and complete bundle
inventory. It runs Studio CLI `4116e5a` and checks the 128 KiB source CSS limit
and the 512 KiB compiled CSS limit, including generated tokens in each fixture.

To render the shared snapshots locally, use Node 24 and a verified Studio
conformance export. Set `CONFORMANCE` to the directory containing `renderer.js`
and `fixtures/`, such as `../studio-cli/embedded/conformance` at the CI pin.
The English fixture contains all 13 blocks. The German and
right-to-left Arabic fixtures exercise smaller selections, including nested
forms. The second pass uses the complete English block tree in each locale.
Additional cases distinguish FAQ answers and heading levels and check a
column containing only blank feature rows.

```sh
node - "$CONFORMANCE" <<'NODE'
const assert = require('node:assert/strict')
const { readFileSync } = require('node:fs')
const { join } = require('node:path')
const { runInThisContext } = require('node:vm')
const read = path => readFileSync(path, 'utf8')
const artifact = path => read(join(process.argv[2], path))
const studio = runInThisContext(artifact('renderer.js') + '\nWebflare')
const pages = JSON.parse(artifact('fixtures/content-v4/pages.json'))
const manifest = read('theme.json')
const { templates, stylesheets } = JSON.parse(manifest)
const { blocks, partials, shell, header, footer } = templates
const sources = paths => Object.fromEntries(paths.map(path => [path, read(path)]))
const liquid = sources([shell, header, footer, ...Object.values(blocks), ...Object.values(partials)])
const report = studio.validateThemeBundle({ 'theme.json': manifest, ...liquid, ...sources(stylesheets) })
assert.equal(report.templateBlocks.length, 13)
assert.deepEqual(report.fallbackBlocks, [])
const render = studio.prepareRenderer(report, liquid)
const english = pages.en.snapshot.page.sections
const elements = node => node.children.filter(child => child.kind === 'element')
const slotOrder = container => elements(container).map(slot =>
  elements(slot).map(child => child.attrs.class?.split(' ')[0] ?? child.tag))
const faqPairs = html => Array.from(html.matchAll(/<details>(.*?)<\/details>/gs), ([, body]) =>
  [body.match(/<summary>(.*?)<\/summary>/)[1], body.match(/<p>(.*?)<\/p>/)[1]])

for (const locale of ['en', 'de', 'ar']) {
  const { snapshot, media } = pages[locale]
  for (const sections of [snapshot.page.sections, english]) {
    const full = sections === english
    const page = { ...snapshot.page, sections }
    const { html, nodes } = render({ ...snapshot, page }, media)
    assert.equal(html.match(/<h1>/g)?.length, 1)
    assert.ok(html.includes(locale === 'ar' ? 'dir="rtl"' : 'dir="ltr"'))
    assert.doesNotMatch(html, /data-fallback=/)
    assert.match(html, /<em> &lt; &amp; &gt; <\/em>🌱/)

    const main = nodes.find(node => node.tag === 'main')
    const [intro, visit] = elements(main).filter(node => node.tag === 'section')
    const first = sections[0].blocks[0]
    assert.ok(html.includes(`<h1>${first.heading ?? page.title}</h1>`))
    if (first.blockType === 'hero') {
      assert.deepEqual(slotOrder(elements(intro)[0]), [
        ['h1', 'starter-intro', 'starter-prose', 'starter-cta'], ['starter-image']
      ])
      const { href, label } = first.slots.content[1].link
      assert.ok(html.includes(`<a href="${href}">${label}</a>`))
      assert.ok(html.includes(`alt="${first.slots.media[0].alt}"`))
    }

    const columns = elements(visit).at(-1)
    assert.deepEqual(slotOrder(columns), full ? [
      ['starter-prose', 'starter-image', 'starter-features', 'starter-cta'],
      ['starter-form', 'starter-stats', 'starter-testimonials', 'starter-faq', 'starter-steps']
    ] : [['starter-image', 'starter-prose'], ['starter-form']])
    assert.equal(html.match(/data-wf-form=/g)?.length, full ? 2 : 1)
    const right = elements(columns)[1]
    const forms = elements(right).flatMap(block => block.children).filter(node => node.kind === 'form')
    assert.deepEqual(forms.map(form => form.block.title), [sections[1].blocks.at(-1).slots.right[0].title])
    if (full) {
      assert.ok(html.includes('<bdi>12</bdi>'))
      assert.ok(html.includes('<blockquote><p>From the first sketch to the first bloom.</p></blockquote>'))
      const pair = ['Our gardens?', 'From the first sketch to the first bloom.']
      assert.deepEqual(faqPairs(html), [pair, pair])
    }
  }
  console.log(locale, 'passed')
}

const { snapshot, media } = pages.en
function renderBlock(block) {
  const page = { ...snapshot.page, sections: [{ ...english[1], blocks: [block] }] }
  return render({ ...snapshot, page }, media).html
}
const pairs = [['When?', 'In spring.'], ['Where?', 'In the garden.']]
const items = pairs.map(([question, answer]) => ({ question, paragraphs: [answer] }))
assert.deepEqual(faqPairs(renderBlock({ blockType: 'faq', items })), pairs)

for (const blockType of ['steps', 'pageCards']) {
  const block = english[1].blocks.find(block => block.blockType === blockType)
  const grouped = renderBlock({ ...block, heading: 'Visit' })
  assert.ok(grouped.includes('<h2>Visit</h2>'))
  assert.ok(grouped.includes('<h3>Our gardens</h3>'))
  assert.ok(renderBlock(block).includes('<h2>Our gardens</h2>'))
}

const blank = { title: ' ', text: '' }
const right = [{ blockType: 'richText', paragraphs: ['Still visible'] }]
function featureColumn(items) {
  const left = [{ blockType: 'features', items }]
  return renderBlock({ blockType: 'columns', slots: { left, right } })
}
const single = featureColumn([blank])
assert.doesNotMatch(single, /starter-features|starter-card/)
assert.match(single, /<p>Still visible<\/p>/)
const mixed = featureColumn([blank, { title: 'Bloom', text: '' }, { title: '', text: 'In May' }])
assert.equal(mixed.match(/starter-features/g)?.length, 1)
assert.equal(mixed.match(/<article /g)?.length, 2)
assert.match(mixed, /<h2>Bloom<\/h2>/)
assert.match(mixed, /<p>In May<\/p>/)
console.log('Additional cases passed')
NODE
```

## Main landmark

Liquid v1 rejects theme-authored `id` and `tabindex` attributes on `<main>`.
Section anchors depend on page content. Starter will add a skip link once
Studio guarantees a target for the main landmark on every page.
