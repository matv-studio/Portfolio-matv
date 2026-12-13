---
layout: "app--manual-revel"
app: "revel"
title: "The Styles panel"
slug: "revel-manual-styles-panel"
topic: "styles-panel"
app_name: "Revel"
app_link: "/revel/"
home: "/revel/manual/"
order: 17
chapter: "Design"
chapter_start: true
summary: "Styles, screens and states, text styles, colors and fonts."
cover: "/media/manual/revel/en/styles.webp"
lead: "Set the layout, spacing, size, colors and effects of each element."
seo:
  title: "The Styles panel — Revel manual"
  description: "Set the layout, spacing, size, colors and effects of each element."
sections:
  - id: "change-a-value"
    title: "Change a value"
  - id: "read-where-a-value-comes-from"
    title: "Read where a value comes from"
  - id: "place-elements-side-by-side-or-in-a-column"
    title: "Place elements side by side or in a column"
  - id: "make-a-grid"
    title: "Make a grid"
  - id: "set-spacing"
    title: "Set spacing"
  - id: "set-the-size"
    title: "Set the size"
  - id: "keep-a-header-at-the-top-while-scrolling"
    title: "Keep a header at the top while scrolling"
  - id: "add-a-background-image-or-gradient"
    title: "Add a background image or gradient"
  - id: "round-corners-add-a-border-or-a-shadow"
    title: "Round corners, add a border or a shadow"
  - id: "other-effects"
    title: "Other effects"
  - id: "advanced-settings"
    title: "Advanced settings"
related:
  - "revel-manual-screens-states"
  - "revel-manual-text-styles"
  - "revel-manual-colors-fonts"
---
<figure class="manual-shot manual-shot--panel"><img src="/media/manual/revel/en/styles.webp" alt="The Styles panel with a heading selected" width="590" height="1280" loading="lazy" decoding="async" data-revel-on="click zoom:zoom:gallery:caption+count:0b0b0c@92 self"><figcaption>Styles: the element's own settings at the top, then Layout, Spacing, Size, Position, Text, Background, Border and Effects.</figcaption></figure>
<h2 id="change-a-value">Change a value</h2>
<ul><li>Select the element, then click a field of <strong>Styles</strong> and type the value.</li><li>Drag a label left or right to change its number (<kbd>Shift</kbd>: ×10, <kbd>Alt</kbd>: ×0.1).</li><li><kbd>Alt</kbd>+click a label to reset the value.</li><li>Type a unit after the number (<code>%</code>, <code>vw</code>, <code>em</code>…) or pick it in the unit menu; <strong>Fluid</strong> makes a value grow with the screen between a minimum and a maximum.</li></ul>
<h2 id="read-where-a-value-comes-from">Read where a value comes from</h2>
<table><thead><tr><th>Label</th><th>Means</th></tr></thead><tbody><tr><td>Blue</td><td>Set on this layer, on this screen.</td></tr><tr><td>Orange</td><td>Inherited from a wider screen or from the normal state.</td></tr><tr><td>Violet</td><td>Comes from the layer's text style.</td></tr></tbody></table>
<p>Click a colored label to see where the value is set, or to remove it.</p>
<h2 id="place-elements-side-by-side-or-in-a-column">Place elements side by side or in a column</h2>
<ol><li>Select the block that contains them.</li><li><strong>Layout</strong> › <strong>Display</strong> › <strong>Stack</strong>, then <strong>Direction</strong>: <strong>Horizontal</strong> or <strong>Vertical</strong>.</li><li>Click a cell of the alignment square to align them; double-click it for <strong>Space between</strong>.</li><li>Set the <strong>Gap</strong> between them; turn on <strong>Wrap</strong> so they go to the next line when space runs out.</li></ol>
<h2 id="make-a-grid">Make a grid</h2>
<ol><li>Select the block, <strong>Layout</strong> › <strong>Display</strong> › <strong>Grid</strong>.</li><li>Set the number of <strong>Columns</strong> and <strong>Rows</strong>. The wrench button (<strong>Width of each column</strong>) offers <strong>Equal</strong>, <strong>Custom</strong> (a width per column) or <strong>Auto</strong> (as many as fit, with a minimum width).</li><li>Set the gaps between rows and columns.</li><li>To make an item span several cells, select it and set <strong>Cells</strong> (<strong>Columns used</strong>, <strong>Rows used</strong>).</li></ol>
<p><strong>Masonry</strong> stacks items of different heights in columns without gaps, like a photo wall.</p>
<h2 id="set-spacing">Set spacing</h2>
<p>In <strong>Spacing</strong>, the outer ring is the <strong>Margin</strong>, the inner one the <strong>Padding</strong>. Drag a side to change it (<kbd>Alt</kbd>: the opposite side too, <kbd>Shift</kbd>: all four sides) or click it to type.</p>
<h2 id="set-the-size">Set the size</h2>
<ul><li><strong>Width</strong> and <strong>Height</strong>: <strong>Auto</strong>, a number, a percentage of the parent, or <strong>Fit</strong> (the content).</li><li><strong>Max width</strong> keeps a text column readable on large screens (for example <code>720px</code>).</li><li><strong>Aspect ratio</strong> keeps a shape (Square, Wide 16:9…); <strong>Fit</strong> sets how an image fills it.</li></ul>
<h2 id="keep-a-header-at-the-top-while-scrolling">Keep a header at the top while scrolling</h2>
<ol><li>Select the header, <strong>Position</strong> › <strong>Type</strong> › <strong>Sticky</strong>.</li><li>Set the top <strong>Offset</strong> to <code>0</code>.</li></ol>
<p><strong>Absolute</strong> places an element over its parent: choose a <strong>Preset</strong> (Whole parent, Top right corner…). <strong>Fixed</strong> keeps it on screen (a “back to top” button).</p>
<h2 id="add-a-background-image-or-gradient">Add a background image or gradient</h2>
<ol><li><strong>Background</strong> › <strong>Add an image or a gradient</strong>.</li><li>Choose <strong>Image</strong>, <strong>Linear gradient</strong> or <strong>Radial gradient</strong>.</li><li>For a gradient, click the bar to add a color, drag the colors to move them, turn the angle.</li></ol>
<h2 id="round-corners-add-a-border-or-a-shadow">Round corners, add a border or a shadow</h2>
<ul><li><strong>Border</strong> › <strong>Corner radius</strong>; <strong>Independent corners</strong> for each corner.</li><li><strong>Border</strong>: <strong>Width</strong>, <strong>Line style</strong> and <strong>Color</strong>; <strong>Sides</strong> for one side only.</li><li><strong>Effects</strong> › <strong>Shadows</strong> › <strong>Add a shadow</strong>: offsets, <strong>Blur</strong>, <strong>Spread</strong> and color.</li></ul>
<h2 id="other-effects">Other effects</h2>
<ul><li><strong>Opacity</strong>, <strong>Blending</strong> (Multiply, Screen…), <strong>Filters</strong> (blur, grayscale…) and <strong>Backdrop filters</strong> (frosted glass behind the element).</li><li><strong>Transforms</strong>: move, turn, scale or skew. <strong>Transitions</strong> animate a change between states (hover).</li><li><strong>Clip</strong>: a circle, a triangle, a slanted bottom, or your own polygon.</li></ul>
<h2 id="advanced-settings">Advanced settings</h2>
<p>At the bottom of Styles: the <strong>Tag</strong> (h1, section, nav…), the <strong>Identifier (id)</strong> used by links to a section, <strong>Other attributes</strong> and <strong>CSS code (advanced)</strong> for a property the panel does not show.</p>
