---
layout: "app--manual-revel"
app: "revel"
title: "Pages"
slug: "revel-manual-pages"
topic: "pages"
app_name: "Revel"
app_link: "/revel/"
home: "/revel/manual/"
order: 7
chapter: "Pages and navigation"
chapter_start: true
summary: "Pages, menus, links, header and footer."
cover: "/media/manual/revel/en/pages.webp"
lead: "Add, rename, organize and set up the pages of your site."
seo:
  title: "Pages — Revel manual"
  description: "Add, rename, organize and set up the pages of your site."
sections:
  - id: "add-a-page"
    title: "Add a page"
  - id: "open-a-page"
    title: "Open a page"
  - id: "rename-a-page-or-change-its-address"
    title: "Rename a page or change its address"
  - id: "set-the-title-description-and-share-image"
    title: "Set the title, description and share image"
  - id: "hide-a-page-from-search-engines"
    title: "Hide a page from search engines"
  - id: "keep-a-page-unpublished"
    title: "Keep a page unpublished"
  - id: "duplicate-copy-or-delete-a-page"
    title: "Duplicate, copy or delete a page"
  - id: "organize-pages-in-folders"
    title: "Organize pages in folders"
  - id: "give-a-page-its-own-theme-class-or-code"
    title: "Give a page its own theme, class or code"
  - id: "bring-pages-from-another-site"
    title: "Bring pages from another site"
related:
  - "revel-manual-navigation"
  - "revel-manual-sitemap"
  - "revel-manual-site-settings"
---
<figure class="manual-shot manual-shot--panel"><img src="/media/manual/revel/en/pages.webp" alt="The Pages panel" width="644" height="560" loading="lazy" decoding="async" data-revel-on="click zoom:zoom:gallery:caption+count:0b0b0c@92 self"><figcaption>The Pages panel: the site's pages, folders and collection pages.</figcaption></figure>
<h2 id="add-a-page">Add a page</h2>
<ol><li>In <strong>Pages</strong>, click <strong>+</strong> (<strong>New page</strong>) at the bottom of the panel, or right-click an empty part of the panel › <strong>New page</strong>.</li><li>Type its name and press <kbd>Enter</kbd>. Its address is made from the name (“Our work” → <code>/our-work/</code>).</li><li>The new page opens with the site's header and footer; add content from <strong>Insert</strong>.</li></ol>
<aside class="manual-note"><p class="manual-note-title">Tip</p><p>A page for each item of a collection (projects, articles) is made by the CMS, not here: see <a href="/revel/manual/lists/">Lists and item pages</a>.</p></aside>
<h2 id="open-a-page">Open a page</h2>
<p>Click it in <strong>Pages</strong>. <kbd>Ctrl</kbd>+<kbd>K</kbd> also finds a page by its name.</p>
<h2 id="rename-a-page-or-change-its-address">Rename a page or change its address</h2>
<ol><li>Hover the page and click its gear (<strong>Page settings</strong>), or right-click › <strong>Page settings</strong>.</li><li>Change <strong>Page name</strong> (shown in Revel) or <strong>Address</strong> (lowercase letters, digits and hyphens).</li><li>Changing the address of a published page: keep <strong>Redirect the old address</strong> on, so links and search ranking follow.</li></ol>
<h2 id="set-the-title-description-and-share-image">Set the title, description and share image</h2>
<ol><li>Open <strong>Page settings</strong>.</li><li>Under <strong>Search engines</strong>, fill in <strong>Title in search results</strong> and <strong>Description</strong>; the counter turns orange beyond what Google shows.</li><li>Choose a <strong>Share image (social networks)</strong>, 1200 × 630 px; empty, the site's default image is used.</li><li><strong>Search result preview</strong> shows the result.</li></ol>
<h2 id="hide-a-page-from-search-engines">Hide a page from search engines</h2>
<p>In <strong>Page settings</strong>, turn off <strong>Visible to search engines</strong>: the page gets a “noindex” tag and leaves the sitemap. It stays reachable by its address.</p>
<h2 id="keep-a-page-unpublished">Keep a page unpublished</h2>
<p>Right-click the page › <strong>Move to draft</strong> (or <strong>Draft</strong> in its settings): it stays editable but is not published. <strong>Publish page</strong> puts it back. The home page is always published.</p>
<h2 id="duplicate-copy-or-delete-a-page">Duplicate, copy or delete a page</h2>
<ul><li>Right-click › <strong>Duplicate</strong>: a copy next to it, with “copy” added to its name and address.</li><li>Right-click › <strong>Copy</strong>, then right-click in the panel › <strong>Paste page</strong>.</li><li>Right-click › <strong>Delete</strong>. <kbd>Ctrl</kbd>+<kbd>Z</kbd> brings it back. The home page cannot be deleted.</li></ul>
<h2 id="organize-pages-in-folders">Organize pages in folders</h2>
<ol><li>Click the folder button (<strong>New folder</strong>) at the bottom of <strong>Pages</strong>, type a name, <kbd>Enter</kbd>.</li><li>Right-click the folder › <strong>New page here</strong> to create a page inside it; <strong>New subfolder</strong> nests another folder.</li><li>Drag pages to reorder them. Right-click › <strong>Move to root</strong> takes a page out of its folder.</li></ol>
<aside class="manual-note"><p class="manual-note-title">Note</p><p>Folders only organize the panel: they do not change addresses.</p></aside>
<h2 id="give-a-page-its-own-theme-class-or-code">Give a page its own theme, class or code</h2>
<p>In <strong>Page settings</strong>: <strong>Theme</strong> (Site default, Light, Dark), <strong>Body class</strong> for a special layout, and <strong>Custom code</strong> added to this page only.</p>
<h2 id="bring-pages-from-another-site">Bring pages from another site</h2>
<p>The import button at the bottom of <strong>Pages</strong> (<strong>Import pages…</strong>): see <a href="/revel/manual/import/">Importing a site</a>.</p>
