---
layout: "app--manual-revel"
app: "revel"
title: "Collections and items"
slug: "revel-manual-cms"
topic: "cms"
app_name: "Revel"
app_link: "/revel/"
home: "/revel/manual/"
order: 25
chapter: "Content"
chapter_start: true
summary: "CMS collections, lists, item pages and languages."
cover: "/media/manual/revel/en/view-cms.webp"
lead: "Create collections (projects, articles, products), their fields and their items."
seo:
  title: "Collections and items — Revel manual"
  description: "Create collections (projects, articles, products), their fields and their items."
sections:
  - id: "create-a-collection"
    title: "Create a collection"
  - id: "add-fields"
    title: "Add fields"
  - id: "add-an-item"
    title: "Add an item"
  - id: "hide-an-item-without-deleting-it"
    title: "Hide an item without deleting it"
  - id: "choose-the-tables-columns"
    title: "Choose the table's columns"
  - id: "fill-a-collection-from-an-rss-feed"
    title: "Fill a collection from an RSS feed"
  - id: "edit-the-content-online-with-pages-cms"
    title: "Edit the content online with Pages CMS"
related:
  - "revel-manual-lists"
  - "revel-manual-localization"
---
<p>The CMS is for content that comes in several items of the same shape, each with its own page: projects, articles, events, products. Each item is a Markdown file of the site.</p>
<figure class="manual-shot"><img src="/media/manual/revel/en/view-cms.webp" alt="The CMS view" width="1600" height="560" loading="lazy" decoding="async" data-revel-on="click zoom:zoom:gallery:caption+count:0b0b0c@92 self"><figcaption>CMS: collections on the left, items in a table, the open item on the right.</figcaption></figure>
<h2 id="create-a-collection">Create a collection</h2>
<ol><li>Click <strong>CMS</strong> at the top, then <strong>New collection</strong>.</li><li>Type the <strong>Collection name</strong> (Projects) and keep <strong>New folder</strong> for its <strong>Content folder</strong>.</li></ol>
<h2 id="add-fields">Add fields</h2>
<ol><li>Select the collection, click <strong>Fields</strong>, then <strong>New field</strong>.</li><li>Choose the type: Text, Long text, Rich text, Image, File, Date, Yes / no, Number, Choice, Reference (to another collection), Gallery, Color, Link; <strong>Advanced</strong> holds Code, Field group and Blocks.</li><li>Give it a <strong>Label</strong>; tick <strong>Required</strong>, <strong>Several values</strong> or <strong>Table column</strong> as needed.</li></ol>
<figure class="manual-shot"><img src="/media/manual/revel/en/cms-fields.webp" alt="The fields of a collection" width="1600" height="560" loading="lazy" decoding="async" data-revel-on="click zoom:zoom:gallery:caption+count:0b0b0c@92 self"><figcaption>Fields: the shape of every item, shared with Pages CMS.</figcaption></figure>
<p>Drag fields to reorder them. <strong>Content title</strong> chooses the field that names each item. Removing a field keeps the values already entered.</p>
<h2 id="add-an-item">Add an item</h2>
<ol><li>Click <strong>New content</strong>, type its <strong>Title</strong> and <strong>Page address</strong> (lowercase and dashes; do not change it after publishing), <strong>Create</strong>.</li><li>Fill in the fields on the right. The <strong>Text</strong> at the bottom is its body, edited with the formatting bar (headings, bold, lists, links).</li></ol>
<h2 id="hide-an-item-without-deleting-it">Hide an item without deleting it</h2>
<ul><li><strong>Draft</strong>: the item is not published but stays in the CMS and the editor.</li><li><strong>Archive</strong>: removed from the site at the next publish, kept here; <strong>Unarchive</strong> puts it back.</li></ul>
<h2 id="choose-the-tables-columns">Choose the table's columns</h2>
<p><strong>Table columns</strong>: show, hide and move the columns; drag a column's edge to set its width.</p>
<h2 id="fill-a-collection-from-an-rss-feed">Fill a collection from an RSS feed</h2>
<p><strong>Feed</strong> › <strong>Add a feed</strong>, paste the <strong>Feed address</strong>, <strong>Fetch</strong>: the articles come in as items, fetched again when you ask.</p>
<h2 id="edit-the-content-online-with-pages-cms">Edit the content online with Pages CMS</h2>
<ol><li>Send the site to GitHub (<a href="/revel/manual/teamwork/">Working as a team</a>, <strong>Online repository</strong>).</li><li>Open <a href="https://pagescms.org" target="_blank" rel="noopener">Pages CMS</a> and sign in with GitHub: the collections are there, as Revel describes them in <code>.pages.yml</code>.</li><li>Back in Revel, <strong>Sync</strong> brings the changes in.</li></ol>
