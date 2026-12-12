---
title: "Collections and fields"
slug: "cms"
order: 21
chapter: "Content (CMS)"
chapter_start: true
summary: "Collections, fields, lists and item pages."
cover: "/media/manual/revel/en/view-cms.webp"
lead: "Content with its own page: projects, articles, products, events."
seo:
  title: "Collections and fields — Revel manual"
  description: "Content with its own page: projects, articles, products, events."
sections:
  - id: "create-a-collection"
    title: "Create a collection"
  - id: "fields"
    title: "Fields"
  - id: "feeds"
    title: "Feeds"
  - id: "pages-cms"
    title: "Pages CMS"
related:
  - "lists"
  - "components"
---
<h2 id="create-a-collection">Create a collection</h2>
<ol><li>Open <strong>CMS</strong> at the top. Create a <strong>collection</strong> (Projects, News…) and its <strong>fields</strong> (title, date, image, rich text…).</li><li>Add <strong>items</strong>: each one is a Markdown file of the site, also editable online with Pages CMS.</li></ol>
<figure class="manual-shot"><img src="/media/manual/revel/en/view-cms.webp" alt="The CMS view: the Pieces collection with ten items in a table" width="1600" height="560" loading="lazy" decoding="async" data-revel-on="click zoom:zoom:gallery:caption+count:0b0b0c@92 self"><figcaption>The CMS view. <strong>Fields</strong>, <strong>Feed</strong>, <strong>Page template</strong> and <strong>New content</strong> sit above the table.</figcaption></figure>
<h2 id="fields">Fields</h2>
<p>Text, rich text, number, date, image, file, yes/no, list, reference to another collection, and <strong>Color</strong> (swatch or hex code), <strong>Link</strong> (address, text, new tab) and <strong>Gallery</strong> (several images), all written in a form Pages CMS reads too. <strong>Code</strong>, <strong>Field group</strong> and <strong>Blocks</strong> are under <strong>Advanced</strong> in the add field menu.</p>
<figure class="manual-shot"><img src="/media/manual/revel/en/cms-fields.webp" alt="The fields of the Pieces collection" width="1600" height="560" loading="lazy" decoding="async" data-revel-on="click zoom:zoom:gallery:caption+count:0b0b0c@92 self"><figcaption>The fields of a collection: drag to reorder, click to rename or change.</figcaption></figure>
<h2 id="feeds">Feeds</h2>
<p><strong>Feed</strong> links a collection to an RSS or Atom feed: its articles come in as items, and are taken again when you ask.</p>
<h2 id="pages-cms">Pages CMS</h2>
<p>Revel keeps a <code>.pages.yml</code> file in step with your collections. With the site on GitHub, <a href="https://pagescms.org" target="_blank" rel="noopener">Pages CMS</a> lets someone edit the content from a browser, without Revel; the next synchronisation brings their changes in.</p>
