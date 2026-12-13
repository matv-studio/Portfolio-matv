---
layout: "app--manual-revel"
app: "revel"
title: "The editor"
slug: "revel-manual-editor"
topic: "editor"
app_name: "Revel"
app_link: "/revel/"
home: "/revel/manual/"
order: 5
chapter: "Getting started"
chapter_start: false
summary: ""
cover: ""
lead: "Find your way, select elements, move around the page and arrange the panels."
seo:
  title: "The editor — Revel manual"
  description: "Find your way, select elements, move around the page and arrange the panels."
sections:
  - id: "find-your-way"
    title: "Find your way"
  - id: "select-elements"
    title: "Select elements"
  - id: "zoom-and-move-around"
    title: "Zoom and move around"
  - id: "arrange-the-panels"
    title: "Arrange the panels"
  - id: "show-rulers-and-column-guides"
    title: "Show rulers and column guides"
  - id: "undo-a-change"
    title: "Undo a change"
related:
  - "revel-manual-shortcuts"
  - "revel-manual-layers"
  - "revel-manual-insert"
---
<figure class="manual-shot"><img src="/media/manual/revel/en/editor2.webp" alt="The editor with a heading selected" width="1600" height="1000" loading="lazy" decoding="async" data-revel-on="click zoom:zoom:gallery:caption+count:0b0b0c@92 self"><figcaption>Left: Pages, assets, Layers and Insert. Middle: the canvas. Right: Styles and Effects.</figcaption></figure>
<h2 id="find-your-way">Find your way</h2>
<ul><li><strong>Top bar</strong>: the views <strong>Editor</strong>, <strong>CMS</strong>, <strong>Localization</strong>, <strong>Sitemap</strong> and <strong>Settings</strong>; then <strong>Preview</strong>, <strong>Publish</strong>, and the gear for <strong>Revel settings</strong>.</li><li><strong>Editor bar</strong> (above the page): the screens, <strong>All screens</strong>, <strong>Dark mode preview</strong>, zoom, undo and redo, and <strong>?</strong> (help).</li><li><strong>Left</strong>: <strong>Pages</strong>, then <strong>Assets</strong> (components, media, text styles and colors), <strong>Layers</strong> and <strong>Insert</strong>.</li><li><strong>Right</strong>: <strong>Styles</strong> (the look of the selection) and <strong>Effects</strong> (animations and actions).</li></ul>
<h2 id="select-elements">Select elements</h2>
<ul><li>Click an element on the page. <kbd>Shift</kbd>+click adds another one to the selection.</li><li><kbd>Shift</kbd>+<kbd>Enter</kbd> selects the parent, <kbd>Enter</kbd> the first child, <kbd>Tab</kbd> and <kbd>Shift</kbd>+<kbd>Tab</kbd> the next and previous element.</li><li>The path at the bottom (Main content › Section › Frame…) shows where the selection sits: click a step to select it.</li><li><kbd>Esc</kbd> deselects.</li></ul>
<h2 id="zoom-and-move-around">Zoom and move around</h2>
<ul><li><kbd>Alt</kbd>+wheel zooms; <kbd>Shift</kbd>+<kbd>1</kbd> fits the page, <kbd>Shift</kbd>+<kbd>0</kbd> shows it at 100 %, <kbd>Shift</kbd>+<kbd>2</kbd> zooms on the selection.</li><li>Hold <kbd>Space</kbd> and drag to move the view.</li><li><strong>Free canvas</strong> lets you pan, zoom and set the frame's width and height by dragging its edges.</li><li><strong>All screens</strong> shows every screen side by side; click inside one to work on it.</li></ul>
<h2 id="arrange-the-panels">Arrange the panels</h2>
<ul><li>Drag a panel tab to the other column, or onto the canvas to make it a window. <strong>Dock</strong> puts it back.</li><li>Drag the edge of a column to widen it; double-click the edge for the default width.</li><li><kbd>Ctrl</kbd>+<kbd>\</kbd> hides every panel to look at the page alone; again to show them.</li><li>Panel options › <strong>Default layout</strong> brings the original arrangement back.</li></ul>
<h2 id="show-rulers-and-column-guides">Show rulers and column guides</h2>
<p><kbd>Ctrl</kbd>+<kbd>R</kbd> shows the <strong>Rulers</strong>. <strong>Column guides</strong> draws your grid over the page: number of <strong>Columns</strong>, <strong>Gutter</strong>, <strong>Margins</strong> and <strong>Max width</strong>.</p>
<h2 id="undo-a-change">Undo a change</h2>
<p><kbd>Ctrl</kbd>+<kbd>Z</kbd> undoes, <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>Z</kbd> redoes. Revel saves every change by itself; to go back further in time, use <a href="/revel/manual/versions/">versions</a>.</p>
