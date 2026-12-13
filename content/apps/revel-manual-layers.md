---
layout: "app--manual-revel"
app: "revel"
title: "Layers"
slug: "revel-manual-layers"
topic: "layers"
app_name: "Revel"
app_link: "/revel/"
home: "/revel/manual/"
order: 10
chapter: "Building pages"
chapter_start: false
summary: ""
cover: ""
lead: "Select, rename, reorder, hide and find the elements of a page."
seo:
  title: "Layers — Revel manual"
  description: "Select, rename, reorder, hide and find the elements of a page."
sections:
  - id: "read-the-tree"
    title: "Read the tree"
  - id: "select-and-find"
    title: "Select and find"
  - id: "rename-a-layer"
    title: "Rename a layer"
  - id: "reorder-and-nest"
    title: "Reorder and nest"
  - id: "hide-a-layer"
    title: "Hide a layer"
  - id: "change-a-tools-parts-one-by-one"
    title: "Change a tool's parts one by one"
related:
  - "revel-manual-insert"
  - "revel-manual-editor"
  - "revel-manual-components"
---
<figure class="manual-shot manual-shot--panel"><img src="/media/manual/revel/en/layers.webp" alt="The Layers panel" width="644" height="1176" loading="lazy" decoding="async" data-revel-on="click zoom:zoom:gallery:caption+count:0b0b0c@92 self"><figcaption>Layers: the tree of the page, with each element's kind, name and content.</figcaption></figure>
<h2 id="read-the-tree">Read the tree</h2>
<ul><li>Each row shows the kind of element (Text, Image, Link…), its name, then its content in grey.</li><li>A lightning bolt: the element is animated (<strong>Effects</strong>). A database icon: it shows a CMS field.</li><li><strong>Whole site</strong>: the element belongs to the header or footer shared by every page.</li><li>A component shows in its own color; a tool (slideshow, tabs) is one row, set from <strong>Styles</strong>.</li></ul>
<h2 id="select-and-find">Select and find</h2>
<ul><li>Click a row to select; <kbd>Shift</kbd>+click for several.</li><li>Type in <strong>Search layers</strong> to find an element by its name or its text.</li><li><strong>Collapse all</strong>, <strong>Expand all</strong> or <strong>Structure only</strong> to read a long page.</li></ul>
<h2 id="rename-a-layer">Rename a layer</h2>
<p>Double-click its name, or right-click › <strong>Rename</strong>. Clear names (Hero, Team, Pricing card) make big pages easy to work with.</p>
<h2 id="reorder-and-nest">Reorder and nest</h2>
<ul><li>Drag a row above or below another to reorder, onto it to put it inside.</li><li>Right-click › <strong>Move up</strong>, <strong>Move down</strong>, <strong>Wrap in a container</strong>, <strong>Select parent</strong>.</li></ul>
<h2 id="hide-a-layer">Hide a layer</h2>
<p>Right-click › <strong>Hide</strong> (<kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>H</kbd>): the element stays in the page but is not published. To hide it on one screen only, use <strong>Layout</strong> › <strong>Hidden</strong> on that screen (see <a href="/revel/manual/screens-states/">Screens and states</a>).</p>
<h2 id="change-a-tools-parts-one-by-one">Change a tool's parts one by one</h2>
<p>A slideshow, tabs or ticker is set as a whole in <strong>Styles</strong>. Right-click › <strong>Break apart</strong> shows its parts as ordinary layers, to change them one by one.</p>
