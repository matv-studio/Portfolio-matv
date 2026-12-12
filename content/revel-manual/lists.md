---
title: "Lists and item pages"
slug: "lists"
order: 22
chapter: "Content (CMS)"
chapter_start: false
summary: ""
cover: ""
lead: "Show items on any page, and give each one its own page."
seo:
  title: "Lists and item pages — Revel manual"
  description: "Show items on any page, and give each one its own page."
sections:
  - id: "collection-list"
    title: "Collection list"
  - id: "item-pages"
    title: "Item pages"
  - id: "previous-and-next"
    title: "Previous and next"
related:
  - "cms"
  - "components"
---
<h2 id="collection-list">Collection list</h2>
<p><strong>Insert › CMS › Collection list</strong> adds one element per item. Select a text or an image of the list and link it to a field in <strong>Styles › Linked to the entry</strong>. A linked date is written the way you want (October 16, 2026, 16.10.2026…); an element can be shown only when a field is set.</p>
<ul><li><strong>Filter</strong>: a field, then <strong>Is</strong> (exact value) or <strong>Contains</strong>, then the value.</li><li><strong>Sort</strong> and <strong>count</strong>: the order of the list and how many items it shows.</li><li><strong>Show first</strong>: a long list shows a few items, and the rest appears when the visitor reaches the bottom.</li><li>A <strong>Link</strong> field linked on the page becomes a link; a <strong>CMS field</strong> element reads one field anywhere, outside a list too.</li></ul>
<h2 id="item-pages">Item pages</h2>
<p>Each item has its page, made from a template created with the collection: set it once for all from <strong>Pages</strong>, where the collection shows with its number of items. On that template, texts and images link to the fields of the page's own item.</p>
<h2 id="previous-and-next">Previous and next</h2>
<p>On the template, <strong>Insert › CMS › Previous / Next</strong> adds a link to the item before or after the page, with its title: choose <strong>Previous</strong> or <strong>Next</strong>, and whether the last item leads back to the first (<strong>Loop</strong>). The order is the collection's.</p>
<aside class="manual-note"><p class="manual-note-title">Tip</p><p>This manual is itself a collection: one item per page, a shared template, previous and next links at the bottom.</p></aside>
