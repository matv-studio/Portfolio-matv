---
title: "Publishing your site"
slug: "publish"
order: 25
chapter: "Publishing"
chapter_start: false
summary: ""
cover: ""
lead: "Add a hosting once, then publish the pages that changed in one click."
seo:
  title: "Publishing your site — Revel manual"
  description: "Add a hosting once, then publish the pages that changed in one click."
sections:
  - id: "add-a-hosting"
    title: "Add a hosting"
  - id: "publish"
    title: "Publish"
  - id: "github-pages"
    title: "GitHub Pages"
related:
  - "site-settings"
  - "versions"
---
<h2 id="add-a-hosting">Add a hosting</h2>
<p><strong>Settings › Publishing</strong>: add a hosting. Revel has guides for OVHcloud, o2switch, Infomaniak, Hostinger and IONOS, works with any SFTP host, and publishes to GitHub Pages for free. Passwords and tokens go to your system's keychain.</p>
<figure class="manual-shot"><img src="/media/manual/revel/en/set-publish.webp" alt="Publishing settings: hostings, export the site, save as template" width="1600" height="1726" loading="lazy" decoding="async" data-revel-on="click zoom:zoom:gallery:caption+count:0b0b0c@92 self"><figcaption>Settings › Publishing: hostings, <strong>Export the site</strong> to a folder, and <strong>Template</strong> to reuse the site.</figcaption></figure>
<h2 id="publish">Publish</h2>
<ol><li><strong>Preview</strong> opens the site as it will be published, animations and links included.</li><li><strong>Publish</strong>, top right, lists each hosting with its last publication; it sends the changed pages only.</li><li>Before sending, Revel checks what the hosting can do (redirections, forms, file sizes) and warns you.</li></ol>
<p>A <strong>test version</strong> can come before the public site: give a hosting the <strong>Staging</strong> environment and publish there first.</p>
<h2 id="github-pages">GitHub Pages</h2>
<p>On the branch that holds your site's sources, the site goes into its <code>docs</code> folder and the sources stay; GitHub Pages is set to serve <code>/docs</code>. Your domain can then point to it; Revel checks that it serves your site.</p>
<aside class="manual-note"><p class="manual-note-title">Note</p><p>This site, and this manual, are made and published with Revel.</p></aside>
