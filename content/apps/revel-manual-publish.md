---
layout: "app--manual-revel"
app: "revel"
title: "Publishing your site"
slug: "revel-manual-publish"
topic: "publish"
app_name: "Revel"
app_link: "/revel/"
home: "/revel/manual/"
order: 29
chapter: "Publishing"
chapter_start: false
summary: ""
cover: ""
lead: "Put the site online for free or on your hosting, then publish changes in one click."
seo:
  title: "Publishing your site — Revel manual"
  description: "Put the site online for free or on your hosting, then publish changes in one click."
sections:
  - id: "preview-the-site"
    title: "Preview the site"
  - id: "put-the-site-online-for-free-github-pages"
    title: "Put the site online for free (GitHub Pages)"
  - id: "publish-on-your-hosting-sftp"
    title: "Publish on your hosting (SFTP)"
  - id: "publish-changes"
    title: "Publish changes"
  - id: "check-changes-before-the-public-site"
    title: "Check changes before the public site"
  - id: "go-back-to-the-previous-publication"
    title: "Go back to the previous publication"
  - id: "use-your-domain-name"
    title: "Use your domain name"
  - id: "export-the-sites-files"
    title: "Export the site's files"
  - id: "share-the-site-as-a-template"
    title: "Share the site as a template"
related:
  - "revel-manual-site-settings"
  - "revel-manual-versions"
  - "revel-manual-forms"
---
<h2 id="preview-the-site">Preview the site</h2>
<p><strong>Preview</strong> (top right) opens the site as it will be published, at the current page; <kbd>Shift</kbd>+click opens it in a new window. <strong>Tablet</strong>, <strong>Mobile</strong>, <strong>Reload</strong>, and <strong>Close</strong> (<kbd>Esc</kbd>).</p>
<h2 id="put-the-site-online-for-free-github-pages">Put the site online for free (GitHub Pages)</h2>
<ol><li>Click <strong>Publish</strong> at the top right.</li><li><strong>Sign in to GitHub</strong>: Revel shows a code; <strong>Copy code and open github.com</strong>, paste it and authorize Revel. Creating a GitHub account is free.</li><li><strong>Name the site</strong>, then <strong>Put it online</strong>: Revel creates the repository, sends the site and turns GitHub Pages on. The site is online within a few minutes.</li></ol>
<h2 id="publish-on-your-hosting-sftp">Publish on your hosting (SFTP)</h2>
<ol><li><strong>Settings</strong> › <strong>Publishing</strong> › <strong>Add hosting</strong>.</li><li>Choose your <strong>Hosting provider</strong> (OVHcloud, o2switch, Infomaniak, Hostinger, IONOS) or <strong>Other</strong>: the lines under it say where to find the access details in your <strong>Customer area</strong>.</li><li>Type the server, login and password (kept in your system's keychain), then <strong>Connect</strong>.</li><li>Choose the <strong>Site folder</strong> on the server (Revel proposes the usual one), then save.</li></ol>
<figure class="manual-shot"><img src="/media/manual/revel/en/set-publish.webp" alt="Settings › Publishing" width="1600" height="1726" loading="lazy" decoding="async" data-revel-on="click zoom:zoom:gallery:caption+count:0b0b0c@92 self"><figcaption>Publishing: the site's hostings.</figcaption></figure>
<h2 id="publish-changes">Publish changes</h2>
<ol><li>Click <strong>Publish</strong>: each hosting shows its last publication and the pages that changed.</li><li>Untick a page to leave it out this time (<strong>Include in this publish</strong>).</li><li><strong>Publish</strong>. Revel first checks broken links, heavy images, missing alternative texts and page titles (<strong>Before publishing</strong>): fix them, or <strong>Publish anyway</strong>.</li><li><strong>View site</strong> opens it.</li></ol>
<figure class="manual-shot"><img src="/media/manual/revel/en/publish.webp" alt="The Publish panel" width="1600" height="1000" loading="lazy" decoding="async" data-revel-on="click zoom:zoom:gallery:caption+count:0b0b0c@92 self"><figcaption>Publish: the hostings and what changed since the last publication.</figcaption></figure>
<h2 id="check-changes-before-the-public-site">Check changes before the public site</h2>
<p>Add a second hosting set to <strong>Test version</strong> (another address): publish there first, then to the <strong>Public site</strong>.</p>
<h2 id="go-back-to-the-previous-publication">Go back to the previous publication</h2>
<p>In <strong>Publish</strong>, the hosting's back button (<strong>Go back to the version published …</strong>) puts the previous version back online.</p>
<h2 id="use-your-domain-name">Use your domain name</h2>
<ol><li>In the hosting's settings, <strong>Domain name</strong>: type your domain.</li><li>Create the <strong>Records to create</strong> shown at your domain registrar.</li><li><strong>Check</strong>: Revel says whether the domain points to the hosting, shows your site and has HTTPS. A change can take up to 48 hours.</li></ol>
<h2 id="export-the-sites-files">Export the site's files</h2>
<p><strong>Settings</strong> › <strong>Publishing</strong> › <strong>Export the site</strong>: the finished files in a folder, to host the site elsewhere or archive it.</p>
<h2 id="share-the-site-as-a-template">Share the site as a template</h2>
<p><strong>Settings</strong> › <strong>Publishing</strong> › <strong>Template</strong>: name, category and thumbnail, then <strong>Save…</strong> (a light <code>.revel-template</code> file) or <strong>Send</strong> to your team's GitHub catalog.</p>
