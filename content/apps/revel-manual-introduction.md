---
layout: "app--manual-revel"
app: "revel"
title: "Introduction"
slug: "revel-manual-introduction"
topic: "introduction"
app_name: "Revel"
app_link: "/revel/"
home: "/revel/manual/"
order: 1
chapter: "Getting started"
chapter_start: true
summary: "What Revel is, installing it, your first site, finding your way."
cover: "/media/manual/revel/en/editor.webp"
lead: "What Revel is, what a site is made of, and the way of working."
seo:
  title: "Introduction — Revel manual"
  description: "What Revel is, what a site is made of, and the way of working."
sections:
  - id: "how-a-site-is-stored"
    title: "How a site is stored"
  - id: "the-way-of-working"
    title: "The way of working"
  - id: "finding-help-in-revel"
    title: "Finding help in Revel"
related:
  - "revel-manual-install"
  - "revel-manual-first-site"
  - "revel-manual-editor"
---
<p>Revel builds real websites on the page itself, the way Webflow or Framer do: you place elements, set their look in panels, then publish. It runs on your computer, with no account and no subscription, and the published site is plain HTML, CSS and a few small scripts.</p>
<figure class="manual-shot"><img src="/media/manual/revel/en/editor.webp" alt="Revel&#x27;s editor: pages and layers on the left, the page in the middle, the Styles panel on the right" width="1600" height="1000" loading="lazy" decoding="async" data-revel-on="click zoom:zoom:gallery:caption+count:0b0b0c@92 self"><figcaption>The editor on Eyecandy Demo, the demo site created when Revel is first installed.</figcaption></figure>
<h2 id="how-a-site-is-stored">How a site is stored</h2>
<p>A site is a folder. It holds <code>site.revel.json</code> (pages, styles, components, settings), a <code>content</code> folder with one Markdown file per CMS item and a <code>media</code> folder with your images, videos and fonts. Revel saves every change on its own.</p>
<ul><li><strong>Back up a site</strong>: copy its folder. <strong>Move it</strong>: move the folder, then open it with <strong>Open a site</strong>.</li><li><strong>Keep its history</strong>: save versions in Settings › <strong>Versions</strong> (see <a href="/revel/manual/versions/">Undo and versions</a>).</li></ul>
<h2 id="the-way-of-working">The way of working</h2>
<ol><li><strong>Create or bring a site</strong>: a template, a blank page or an import. See <a href="/revel/manual/home-screen/">Home screen</a> and <a href="/revel/manual/import/">Importing a site</a>.</li><li><strong>Build the pages</strong>: add pages, insert elements, write the texts. See <a href="/revel/manual/pages/">Pages</a> and <a href="/revel/manual/insert/">Inserting elements</a>.</li><li><strong>Set the look</strong>, screen by screen. See <a href="/revel/manual/styles-panel/">The Styles panel</a> and <a href="/revel/manual/screens-states/">Screens and states</a>.</li><li><strong>Add motion and content</strong>: animations, a CMS, other languages.</li><li><strong>Publish</strong>: preview, then send the site to your hosting. See <a href="/revel/manual/publish/">Publishing your site</a>.</li></ol>
<h2 id="finding-help-in-revel">Finding help in Revel</h2>
<ul><li>Hover any setting: its tooltip says what it does.</li><li>Press <kbd>Ctrl</kbd>+<kbd>K</kbd> (⌘K on a Mac) and type what you want to do: every command, page and layer is listed.</li><li>The <strong>?</strong> button of the editor bar opens <strong>Help and shortcuts</strong>.</li></ul>
