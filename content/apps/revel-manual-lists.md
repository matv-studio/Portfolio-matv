---
layout: "app--manual-revel"
app: "revel"
title: "Lists and item pages"
slug: "revel-manual-lists"
topic: "lists"
app_name: "Revel"
app_link: "/revel/"
home: "/revel/manual/"
order: 26
chapter: "Content"
chapter_start: false
summary: ""
cover: ""
lead: "Show collection items on a page, give each item its page, filter and link them."
seo:
  title: "Lists and item pages — Revel manual"
  description: "Show collection items on a page, give each item its page, filter and link them."
sections:
  - id: "show-the-items-of-a-collection"
    title: "Show the items of a collection"
  - id: "show-a-field-in-the-card"
    title: "Show a field in the card"
  - id: "filter-sort-and-limit-a-list"
    title: "Filter, sort and limit a list"
  - id: "give-each-item-its-own-page"
    title: "Give each item its own page"
  - id: "link-to-the-previous-and-next-item"
    title: "Link to the previous and next item"
  - id: "add-filter-buttons-above-a-list"
    title: "Add filter buttons above a list"
  - id: "show-one-field-anywhere"
    title: "Show one field anywhere"
related:
  - "revel-manual-cms"
  - "revel-manual-components"
  - "revel-manual-interactive"
---
<h2 id="show-the-items-of-a-collection">Show the items of a collection</h2>
<ol><li><strong>Insert</strong> › <strong>CMS</strong> › <strong>Collection list</strong>.</li><li>In <strong>Styles</strong>, choose the <strong>Collection</strong>. One card per item appears.</li><li>Style the first card: all the others follow.</li></ol>
<h2 id="show-a-field-in-the-card">Show a field in the card</h2>
<ol><li>Select a text (or image) in the card.</li><li>In <strong>Styles</strong>, <strong>Linked to the entry</strong> › choose the field (Title, Cover…).</li><li>For a date, choose its <strong>Date format</strong>; <strong>Otherwise</strong> sets a field shown when the first one is empty.</li><li>To make the card open the item's page: select the card's link and link it to <strong>Entry page</strong>.</li></ol>
<h2 id="filter-sort-and-limit-a-list">Filter, sort and limit a list</h2>
<ul><li><strong>Filter</strong>: a field, then <strong>Is</strong> (exact value) or <strong>Contains</strong>, then the value.</li><li><strong>Sort</strong> and <strong>Order</strong>; <strong>Number of entries</strong>; <strong>Start at item</strong> to continue a first list.</li><li><strong>Count before “Show more”</strong>: a few items first, the next ones appear at the end of the list.</li><li><strong>Featured entries</strong>: chosen items first. <strong>Without the item shown</strong>: on an item's page, “other projects” without this one.</li></ul>
<h2 id="give-each-item-its-own-page">Give each item its own page</h2>
<ol><li>In <strong>Pages</strong>, find the collection: <strong>Create item pages</strong>.</li><li>Open one item page and design it: it is the template of every item's page. Texts and images link to the fields of the page's own item.</li><li>One item needs a different page? Right-click it in <strong>Pages</strong> › <strong>Create own design</strong>; <strong>Back to template</strong> undoes it.</li></ol>
<h2 id="link-to-the-previous-and-next-item">Link to the previous and next item</h2>
<p>On the item page, <strong>Insert</strong> › <strong>CMS</strong> › <strong>Previous / Next</strong>: choose <strong>Previous</strong> or <strong>Next</strong>, and <strong>At the ends</strong>: <strong>Hide</strong> or <strong>Loop</strong>.</p>
<h2 id="add-filter-buttons-above-a-list">Add filter buttons above a list</h2>
<ol><li><strong>Insert</strong> › <strong>CMS</strong> › <strong>Filters</strong>, above the list.</li><li><strong>List</strong>: choose the list; <strong>Field</strong>: the list field whose values become the buttons (categories).</li><li><strong>“All” button</strong>, <strong>Several values at once</strong> and <strong>Name in the address</strong> (a link can open the list already filtered).</li></ol>
<h2 id="show-one-field-anywhere">Show one field anywhere</h2>
<p><strong>Insert</strong> › <strong>CMS</strong> › <strong>CMS field</strong>: a text, image or link read from one item's field, outside a list too.</p>
<aside class="manual-note"><p class="manual-note-title">Tip</p><p>This manual is itself a collection: one item per page, one shared template, previous and next links at the bottom.</p></aside>
