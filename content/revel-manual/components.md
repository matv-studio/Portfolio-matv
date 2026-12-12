---
title: "Components"
slug: "components"
order: 12
chapter: "Building pages"
chapter_start: false
summary: ""
cover: ""
lead: "Pieces of page reused everywhere, with their own properties, variants and slots."
seo:
  title: "Components — Revel manual"
  description: "Pieces of page reused everywhere, with their own properties, variants and slots."
sections:
  - id: "create-a-component"
    title: "Create a component"
  - id: "properties"
    title: "Properties"
  - id: "variants"
    title: "Variants"
  - id: "slots"
    title: "Slots"
  - id: "share-components"
    title: "Share components"
related:
  - "cms"
  - "layers"
---
<p>A component is a piece of page reused everywhere: header, footer, card, service, tool. Editing the component changes all its uses.</p>
<figure class="manual-shot manual-shot--panel"><img src="/media/manual/revel/en/components.webp" alt="The Components panel listing Piece card, Room heading, Showing, Stat and Tile with their number of uses" width="644" height="600" loading="lazy" decoding="async" data-revel-on="click zoom:zoom:gallery:caption+count:0b0b0c@92 self"><figcaption>Components, with how many times each is used.</figcaption></figure>
<h2 id="create-a-component">Create a component</h2>
<p>Right-click an element in Layers › <strong>Create component</strong>. Drag it from <strong>Components</strong> onto any page to use it again.</p>
<h2 id="properties">Properties</h2>
<p>Each use can have its own texts, images and links: its <strong>properties</strong>, set in <strong>Styles</strong> when the use is selected. The component keeps the layout and the look.</p>
<h2 id="variants">Variants</h2>
<p>A use can take a variant (hover, pressed…). In the component canvas, arrows link the primary variant to the variants taken by a gesture; <strong>+ › On click…</strong> creates a variant taken on click on the component.</p>
<h2 id="slots">Slots</h2>
<p>In the component, the <strong>Content slot</strong> switch of an element (a card's list of tools, a service's points) lets each use put its own content there. On the page, <strong>Edit here</strong> copies the component's content into the use to change it there only; <strong>Back to the component content</strong> undoes it.</p>
<h2 id="share-components">Share components</h2>
<p><strong>Export component…</strong> (right-click a component) writes a <code>.revel-component</code> file; <strong>Import component…</strong> brings components from a Revel site, a component file or HTML files, with what they use (styles, variables, images, fonts). Nothing in your site is overwritten.</p>
<aside class="manual-note"><p class="manual-note-title">Note</p><p>Components or CMS? The CMS is for content that has its own page (projects, articles); blocks of a page, even repeated (services, tools, rankings), are components placed on the page.</p></aside>
