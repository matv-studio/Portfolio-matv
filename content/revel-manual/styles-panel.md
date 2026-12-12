---
title: "The Styles panel"
slug: "styles-panel"
order: 13
chapter: "Styling"
chapter_start: true
summary: "Styles per layer, screens and states, text styles, colors, themes and fonts."
cover: "/media/manual/revel/en/styles.webp"
lead: "Set the look of each layer, and read where every value comes from."
seo:
  title: "The Styles panel — Revel manual"
  description: "Set the look of each layer, and read where every value comes from."
sections:
  - id: "sections-of-the-panel"
    title: "Sections of the panel"
  - id: "label-colors"
    title: "Label colors"
  - id: "sizes-and-units"
    title: "Sizes and units"
related:
  - "screens-states"
  - "text-styles"
  - "colors-fonts"
---
<p>The look is set in <strong>Styles</strong>, per <strong>layer</strong>: setting an element only changes it.</p>
<figure class="manual-shot manual-shot--panel"><img src="/media/manual/revel/en/styles.webp" alt="The Styles panel for a heading: Text, Level, Layout with Display and Grid settings" width="590" height="1280" loading="lazy" decoding="async" data-revel-on="click zoom:zoom:gallery:caption+count:0b0b0c@92 self"><figcaption>Styles of the Headline: text, level, then the Layout section.</figcaption></figure>
<h2 id="sections-of-the-panel">Sections of the panel</h2>
<p>From top to bottom: the element's own settings (text, link, image, tool), <strong>Layout</strong> (block, stack, grid, hidden; direction, alignment, gap), <strong>Spacing</strong> (margin and padding), <strong>Size</strong>, <strong>Position</strong>, <strong>Text</strong>, <strong>Background</strong>, <strong>Border</strong>, <strong>Effects</strong> (opacity, shadow, blending…) and <strong>Advanced settings</strong>.</p>
<h2 id="label-colors">Label colors</h2>
<table><thead><tr><th>Label</th><th>Means</th></tr></thead><tbody><tr><td><strong>Blue</strong></td><td>Set on this layer.</td></tr><tr><td><strong>Orange</strong></td><td>Inherited from a wider screen or from the normal state.</td></tr><tr><td><strong>Violet</strong></td><td>Comes from the layer's <strong>text style</strong>.</td></tr></tbody></table>
<p>Click a label to see where its value comes from, or to remove it.</p>
<h2 id="sizes-and-units">Sizes and units</h2>
<p>Number fields take pixels by default and accept other units typed in (<code>%</code>, <code>em</code>, <code>vw</code>…). The site's own sizes (fluid sizes that grow with the screen) are offered next to the field, like colors.</p>
