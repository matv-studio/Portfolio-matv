---
title: "Importing a site"
slug: "import"
order: 27
chapter: "Importing"
chapter_start: true
summary: "Bring a site from a folder, a link, Git, Figma or WordPress."
cover: "/media/manual/revel/en/import.webp"
lead: "Bring an existing site: a folder, a link, a Git repository, Figma or WordPress."
seo:
  title: "Importing a site — Revel manual"
  description: "Bring an existing site: a folder, a link, a Git repository, Figma or WordPress."
sections:
  - id: "into-an-open-site"
    title: "Into an open site"
related:
  - "home-screen"
  - "classes"
---
<figure class="manual-shot"><img src="/media/manual/revel/en/import.webp" alt="The Import dialog with Folder, Link, Git repository, Figma and WordPress" width="1200" height="880" loading="lazy" decoding="async" data-revel-on="click zoom:zoom:gallery:caption+count:0b0b0c@92 self"><figcaption>Home screen › Import.</figcaption></figure>
<table><thead><tr><th>From</th><th>What happens</th></tr></thead><tbody><tr><td><strong>Folder</strong></td><td>HTML pages (hand-made, or an unzipped Webflow code export) or an Eleventy project. Each page keeps its address; the shared header and footer go into a layout, the styles into the Styles panel. Webflow: add the collections' CSV files or an API token to bring the CMS content.</td></tr><tr><td><strong>Link</strong></td><td>The address of a live site (Framer, Webflow or anything else). Revel reads its pages and copies its images, fonts and styles; appear animations become Revel animations.</td></tr><tr><td><strong>Git repository</strong></td><td>A repository address, history included. A site that needs building (SvelteKit, Next, Astro, Hugo, Jekyll…) can be built by Revel; the tools are downloaded once.</td></tr><tr><td><strong>Figma</strong></td><td>The file link and a personal access token; each chosen frame becomes a page, the first is the home page.</td></tr><tr><td><strong>WordPress</strong></td><td>The export file (Tools › Export › All content): posts become a collection, pages keep their address, images are copied from the site.</td></tr></tbody></table>
<p>At the end, the dialog shows what came in and the points to check, then opens the site.</p>
<h2 id="into-an-open-site">Into an open site</h2>
<p><strong>Pages › Import pages…</strong> brings pages from another Revel site or from HTML files; <strong>Components › Import component…</strong> brings components. What they use comes along (components, styles, variables, images, fonts) and nothing is overwritten: a taken address gets <code>-2</code>, an identical component or file is reused. From a Revel site, tick a <strong>collection</strong> to bring it with its items, fields and page template. One undo cancels the whole import.</p>
