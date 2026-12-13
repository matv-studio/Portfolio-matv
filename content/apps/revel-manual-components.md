---
layout: "app--manual-revel"
app: "revel"
title: "Components"
slug: "revel-manual-components"
topic: "components"
app_name: "Revel"
app_link: "/revel/"
home: "/revel/manual/"
order: 16
chapter: "Building pages"
chapter_start: false
summary: ""
cover: ""
lead: "Reuse a piece of page everywhere, with its own texts and images on each use."
seo:
  title: "Components — Revel manual"
  description: "Reuse a piece of page everywhere, with its own texts and images on each use."
sections:
  - id: "create-a-component"
    title: "Create a component"
  - id: "use-it-elsewhere"
    title: "Use it elsewhere"
  - id: "edit-a-component"
    title: "Edit a component"
  - id: "give-each-use-its-own-text-image-or-link"
    title: "Give each use its own text, image or link"
  - id: "let-a-use-hold-its-own-content"
    title: "Let a use hold its own content"
  - id: "add-a-hover-or-click-variant"
    title: "Add a hover or click variant"
  - id: "detach-share-or-delete"
    title: "Detach, share or delete"
related:
  - "revel-manual-layers"
  - "revel-manual-lists"
  - "revel-manual-screens-states"
---
<p>A component is a block reused on many pages or many times (card, service, team member). Changing the component changes every use.</p>
<figure class="manual-shot manual-shot--panel"><img src="/media/manual/revel/en/components.webp" alt="The Components panel" width="644" height="600" loading="lazy" decoding="async" data-revel-on="click zoom:zoom:gallery:caption+count:0b0b0c@92 self"><figcaption>Assets › Components.</figcaption></figure>
<h2 id="create-a-component">Create a component</h2>
<ol><li>Build the block once on the page.</li><li>Right-click it in <strong>Layers</strong> › <strong>Create component</strong>, type a name, <strong>Create</strong>.</li></ol>
<h2 id="use-it-elsewhere">Use it elsewhere</h2>
<p>Drag it from <strong>Components</strong> onto any page, or select it and <kbd>Ctrl</kbd>+<kbd>C</kbd> / <kbd>Ctrl</kbd>+<kbd>V</kbd>.</p>
<h2 id="edit-a-component">Edit a component</h2>
<ol><li>Right-click a use › <strong>Edit component</strong> (or right-click it in <strong>Components</strong> › <strong>Edit component</strong>).</li><li>Change it in its own canvas; every use follows.</li><li>The back arrow of the component bar returns to the page.</li></ol>
<h2 id="give-each-use-its-own-text-image-or-link">Give each use its own text, image or link</h2>
<ol><li>In the component, select the text (or image, or link).</li><li>Click <strong>Link to a variable</strong> next to its field, then <strong>New variable “…”</strong>.</li><li>Back on the page, select a use: its <strong>Variables</strong> are in <strong>Styles</strong>; type the value for this use. <strong>Reset to default value</strong> brings the component's value back.</li></ol>
<p>Variables can also be a <strong>Color</strong>, a <strong>Visibility</strong> (show or hide a part), a <strong>Number</strong>, a <strong>Choice</strong>, an <strong>Icon</strong> or a CMS <strong>Content</strong>.</p>
<h2 id="let-a-use-hold-its-own-content">Let a use hold its own content</h2>
<ol><li>In the component, select the part that changes from use to use (a card's list of points) and turn on <strong>Content slot</strong>.</li><li>On the page, select a use and click <strong>Edit here</strong>: change its content there only. <strong>Back to the component content</strong> undoes it.</li></ol>
<h2 id="add-a-hover-or-click-variant">Add a hover or click variant</h2>
<ol><li>Edit the component, then <strong>Add a variant</strong>: <strong>Hover</strong>, <strong>Pressed</strong>, <strong>Custom variant…</strong> or <strong>On click…</strong>.</li><li>Change the variant's look. Arrows show which gesture leads to it.</li><li><strong>Transition</strong>: <strong>Fast · 0.15 s</strong>, <strong>Smooth · 0.3 s</strong> or <strong>Slow · 0.6 s</strong> animates the change.</li></ol>
<h2 id="detach-share-or-delete">Detach, share or delete</h2>
<ul><li>Right-click a use › <strong>Detach</strong>: it becomes an ordinary copy, no longer linked.</li><li>Right-click in <strong>Components</strong> › <strong>Export component…</strong> writes a <code>.revel-component</code> file; <strong>Import component…</strong> brings components from a file, a Revel site or HTML files.</li><li>Right-click › <strong>Delete component</strong> (once no page uses it).</li></ul>
<aside class="manual-note"><p class="manual-note-title">Note</p><p>Components or CMS? Content that has its own page (projects, articles) goes in the <a href="/revel/manual/cms/">CMS</a>; blocks of a page, even repeated, are components.</p></aside>
