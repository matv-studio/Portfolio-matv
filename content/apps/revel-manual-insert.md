---
layout: "app--manual-revel"
app: "revel"
title: "Inserting elements"
slug: "revel-manual-insert"
topic: "insert"
app_name: "Revel"
app_link: "/revel/"
home: "/revel/manual/"
order: 9
chapter: "Building pages"
chapter_start: true
summary: "Insert, layers, text, media, forms and components."
cover: "/media/manual/revel/en/insert.webp"
lead: "Add elements and ready-made sections, then move, copy and wrap them."
seo:
  title: "Inserting elements — Revel manual"
  description: "Add elements and ready-made sections, then move, copy and wrap them."
sections:
  - id: "add-an-element"
    title: "Add an element"
  - id: "add-a-ready-made-section"
    title: "Add a ready-made section"
  - id: "move-an-element"
    title: "Move an element"
  - id: "copy-duplicate-or-delete"
    title: "Copy, duplicate or delete"
  - id: "group-elements-in-a-block"
    title: "Group elements in a block"
  - id: "add-your-own-html"
    title: "Add your own HTML"
related:
  - "revel-manual-layers"
  - "revel-manual-components"
  - "revel-manual-interactive"
---
<figure class="manual-shot manual-shot--panel"><img src="/media/manual/revel/en/insert.webp" alt="The Insert panel" width="644" height="1176" loading="lazy" decoding="async" data-revel-on="click zoom:zoom:gallery:caption+count:0b0b0c@92 self"><figcaption>Insert: the elements by group; “N more” shows the less used ones.</figcaption></figure>
<h2 id="add-an-element">Add an element</h2>
<ol><li>Select the place where it should go: a section or a block of the page.</li><li>Open <strong>Insert</strong> (left).</li><li>Double-click an element: it goes inside the selection. Or drag it onto the page, to the exact place shown by the blue line.</li></ol>
<p>Can't find it? Type in <strong>Search elements</strong>, or click <strong>N more</strong> under a group. <kbd>Ctrl</kbd>+<kbd>K</kbd> also adds elements by name.</p>
<table><thead><tr><th>Group</th><th>Elements</th></tr></thead><tbody><tr><td>Layout</td><td>Section, Stack, Grid</td></tr><tr><td>Text</td><td>Heading, Text, Link, Button</td></tr><tr><td>Media</td><td>Image, Video, Icon, Lottie, 3D model</td></tr><tr><td>Navigation</td><td>Navigation, Header, Footer, Language switcher, Table of contents, Progress bar</td></tr><tr><td>Interactive</td><td>Slideshow, Ticker, Tabs, Accordion, Horizontal scroll, Drag zone, Cookie banner, Theme switch, Clock, Pixel canvas</td></tr><tr><td>CMS</td><td>Collection list, CMS field, Previous / Next, Filters</td></tr><tr><td>Forms</td><td>Form</td></tr><tr><td>Shop</td><td>Add to cart, Cart, Cart badge</td></tr><tr><td>Sections</td><td>Hero, Features, Text and image, Call to action, Testimonial, FAQ, Contact</td></tr><tr><td>Code</td><td>HTML code</td></tr></tbody></table>
<h2 id="add-a-ready-made-section">Add a ready-made section</h2>
<ol><li>Select the section after which it should come.</li><li><strong>Insert</strong> › <strong>Sections</strong>, then double-click Hero, Features, FAQ…</li><li>Replace its texts and images. Its texts already use the site's text styles (Heading 2, Body…), so it matches the rest of the site.</li></ol>
<figure class="manual-shot manual-shot--panel"><img src="/media/manual/revel/en/insert-sections.webp" alt="The ready-made sections" width="644" height="1176" loading="lazy" decoding="async" data-revel-on="click zoom:zoom:gallery:caption+count:0b0b0c@92 self"><figcaption>Insert › Sections.</figcaption></figure>
<h2 id="move-an-element">Move an element</h2>
<ul><li>Drag it on the page or in <strong>Layers</strong>.</li><li><kbd>Alt</kbd>+<kbd>↑</kbd> and <kbd>Alt</kbd>+<kbd>↓</kbd> move it up or down among its neighbours.</li><li><kbd>Ctrl</kbd>+<kbd>X</kbd> then <kbd>Ctrl</kbd>+<kbd>V</kbd> on another element moves it there, even on another page.</li></ul>
<h2 id="copy-duplicate-or-delete">Copy, duplicate or delete</h2>
<ul><li><kbd>Alt</kbd>+drag drops a copy. <kbd>Ctrl</kbd>+<kbd>D</kbd> duplicates in place.</li><li><kbd>Ctrl</kbd>+<kbd>C</kbd> / <kbd>Ctrl</kbd>+<kbd>V</kbd> copies to another place or page; the styles come with it.</li><li><kbd>Del</kbd> deletes; <kbd>Ctrl</kbd>+<kbd>Z</kbd> brings it back.</li></ul>
<h2 id="group-elements-in-a-block">Group elements in a block</h2>
<ol><li>Select the elements (<kbd>Shift</kbd>+click). They must sit in the same parent.</li><li><kbd>Ctrl</kbd>+<kbd>G</kbd> (<strong>Wrap in a container</strong>): they go into a new block, to align or style together.</li><li><kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>G</kbd> (<strong>Unwrap</strong>) removes the block and keeps its content.</li></ol>
<h2 id="add-your-own-html">Add your own HTML</h2>
<p><strong>Insert</strong> › <strong>Code</strong> › <strong>HTML code</strong>, then paste the code (a map, a booking widget) in Styles. Its scripts only run in the preview and on the published site.</p>
