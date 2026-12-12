---
title: "Introduction"
slug: "introduction"
order: 1
chapter: "Getting started"
chapter_start: true
summary: "What Revel is, installing it, and a first site in ten minutes."
cover: "/media/manual/revel/en/editor.webp"
lead: "What Revel is, what a Revel site is made of, and the four steps of the work."
seo:
  title: "Introduction — Revel manual"
  description: "What Revel is, what a Revel site is made of, and the four steps of the work."
sections:
  - id: "what-revel-is"
    title: "What Revel is"
  - id: "a-site-is-a-folder"
    title: "A site is a folder"
  - id: "the-four-steps"
    title: "The four steps"
related:
  - "install"
  - "first-site"
  - "editor"
---
<h2 id="what-revel-is">What Revel is</h2>
<p>Revel edits a website on the page itself: layers, styles, screen sizes, components and a CMS, the way Webflow, Framer or Figma work. You never write code, and nothing hides it from you either: what you see in the editor is the page as it will be published.</p>
<figure class="manual-shot"><img src="/media/manual/revel/en/editor.webp" alt="Revel&#x27;s editor on Eyecandy Demo: pages and layers on the left, the page in the middle, the selected headline&#x27;s styles on the right" width="1600" height="1000" loading="lazy" decoding="async" data-revel-on="click zoom:zoom:gallery:caption+count:0b0b0c@92 self"><figcaption>The editor on Eyecandy Demo, the site Revel installs on first launch.</figcaption></figure>
<h2 id="a-site-is-a-folder">A site is a folder</h2>
<p>A Revel site lives in a folder you choose. It holds <code>site.revel.json</code> (pages, styles, components and settings), a <code>content</code> folder (one Markdown file per CMS item, readable by Pages CMS) and a <code>media</code> folder. Publishing turns it into plain HTML, CSS and a few small scripts that keep working without Revel.</p>
<ul><li>No account and no subscription: your sites stay on your computer.</li><li>Copy the folder to back it up or move it; open it again with <strong>Open a site</strong>.</li><li>Versions and teamwork use Git underneath, without asking you to learn it.</li></ul>
<h2 id="the-four-steps">The four steps</h2>
<ol><li><strong>Create or bring a site</strong>: from a template, a blank page, or an import (folder, link, Git, Figma, WordPress). See <a href="/revel/manual/home-screen/">Home screen</a> and <a href="/revel/manual/import/">Importing a site</a>.</li><li><strong>Build and style</strong>: insert elements, arrange the layers, set their look per screen. See <a href="/revel/manual/insert/">Inserting elements</a> and <a href="/revel/manual/styles-panel/">The Styles panel</a>.</li><li><strong>Bring it to life</strong>: animations, scroll effects, interactions, content from the CMS, languages.</li><li><strong>Publish</strong>: preview, then send it to your hosting in one click. See <a href="/revel/manual/publish/">Publishing</a>.</li></ol>
<aside class="manual-note"><p class="manual-note-title">Tip</p><p>Every setting explains itself in a tooltip: hover a label to read what it does.</p></aside>
