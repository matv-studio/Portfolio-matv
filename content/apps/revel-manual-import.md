---
layout: "app--manual-revel"
app: "revel"
title: "Importing a site"
slug: "revel-manual-import"
topic: "import"
app_name: "Revel"
app_link: "/revel/"
home: "/revel/manual/"
order: 33
chapter: "More"
chapter_start: true
summary: "Import, AI assistants, Revel settings and answers."
cover: "/media/manual/revel/en/import.webp"
lead: "Bring a site made elsewhere into Revel, or pages and components from another site."
seo:
  title: "Importing a site — Revel manual"
  description: "Bring a site made elsewhere into Revel, or pages and components from another site."
sections:
  - id: "import-a-live-site-framer-webflow"
    title: "Import a live site (Framer, Webflow…)"
  - id: "import-a-folder-html-pages-webflow-export"
    title: "Import a folder (HTML pages, Webflow export)"
  - id: "import-a-git-repository"
    title: "Import a Git repository"
  - id: "import-from-figma"
    title: "Import from Figma"
  - id: "import-from-wordpress"
    title: "Import from WordPress"
  - id: "bring-pages-or-components-into-an-open-site"
    title: "Bring pages or components into an open site"
related:
  - "revel-manual-home-screen"
  - "revel-manual-components"
  - "revel-manual-pages"
---
<figure class="manual-shot"><img src="/media/manual/revel/en/import.webp" alt="The Import window" width="1200" height="880" loading="lazy" decoding="async" data-revel-on="click zoom:zoom:gallery:caption+count:0b0b0c@92 self"><figcaption>Import: Folder, Link, Git repository, Figma or WordPress.</figcaption></figure>
<h2 id="import-a-live-site-framer-webflow">Import a live site (Framer, Webflow…)</h2>
<ol><li>On the home screen, <strong>Import</strong> › <strong>Link</strong>.</li><li>Paste the <strong>Site address</strong> (its home page), then <strong>Import</strong>.</li><li>Revel reads the pages, copies images, fonts and styles, and turns appear animations into Revel animations. At the end it lists the <strong>Points to check</strong>; <strong>Open in editor</strong>.</li></ol>
<h2 id="import-a-folder-html-pages-webflow-export">Import a folder (HTML pages, Webflow export)</h2>
<ol><li><strong>Import</strong> › <strong>Folder</strong> › <strong>Choose…</strong> the folder.</li><li>For a Webflow export, add the collections' <strong>CSV files</strong> (Webflow › CMS › collection › Export), or use <strong>Webflow API</strong> with a token.</li><li><strong>Import</strong>.</li></ol>
<h2 id="import-a-git-repository">Import a Git repository</h2>
<ol><li><strong>Import</strong> › <strong>Git repository</strong>, paste the <strong>Repository address</strong>.</li><li>A site that needs building (SvelteKit, Astro, Next, Hugo, Jekyll): <strong>Build with Revel</strong> (its tools are downloaded once), or <strong>Import the published site · …</strong>.</li></ol>
<h2 id="import-from-figma">Import from Figma</h2>
<ol><li><strong>Import</strong> › <strong>Figma</strong>: paste the <strong>File address</strong> (Figma › Share › Copy link).</li><li>Paste a <strong>Figma token</strong> (Figma › Settings › Security › Personal access tokens), <strong>Read file</strong>.</li><li>Tick the <strong>Frames</strong>: each becomes a page, the first one the home page. <strong>Import</strong>.</li></ol>
<h2 id="import-from-wordpress">Import from WordPress</h2>
<p>In WordPress, Tools › Export › All content. In Revel, <strong>Import</strong> › <strong>WordPress</strong>, choose the <strong>Export file</strong>, keep <strong>Download images</strong>, <strong>Import</strong>: posts become a collection, pages keep their address.</p>
<h2 id="bring-pages-or-components-into-an-open-site">Bring pages or components into an open site</h2>
<ol><li><strong>Pages</strong> › <strong>Import pages…</strong> (or <strong>Components</strong> › <strong>Import component…</strong>).</li><li>Choose the source (<strong>Revel site</strong>, <strong>HTML file</strong>, <strong>Component file</strong>) and tick what to bring; a Revel site also lists its <strong>Collections</strong>.</li><li>Keep <strong>Bring what these pages use</strong>: components, styles, media and fonts come along. Nothing in your site is overwritten, and one undo cancels the whole import.</li></ol>
