---
layout: "app--manual-revel"
app: "revel"
title: "Menus and links"
slug: "revel-manual-navigation"
topic: "navigation"
app_name: "Revel"
app_link: "/revel/"
home: "/revel/manual/"
order: 8
chapter: "Pages and navigation"
chapter_start: false
summary: ""
cover: ""
lead: "Build the navigation bar, link any element, and share a header and footer across pages."
seo:
  title: "Menus and links — Revel manual"
  description: "Build the navigation bar, link any element, and share a header and footer across pages."
sections:
  - id: "make-an-element-a-link"
    title: "Make an element a link"
  - id: "add-a-navigation-bar"
    title: "Add a navigation bar"
  - id: "share-one-menu-between-header-and-footer"
    title: "Share one menu between header and footer"
  - id: "share-a-header-and-footer-across-pages"
    title: "Share a header and footer across pages"
  - id: "add-a-language-switcher"
    title: "Add a language switcher"
  - id: "add-a-table-of-contents"
    title: "Add a table of contents"
  - id: "redirect-an-old-address"
    title: "Redirect an old address"
related:
  - "revel-manual-pages"
  - "revel-manual-sitemap"
  - "revel-manual-text"
---
<h2 id="make-an-element-a-link">Make an element a link</h2>
<ol><li>Select a text, a button, an image or a block.</li><li>In <strong>Styles</strong>, under <strong>Link</strong>, choose the <strong>Link type</strong>: <strong>Page</strong>, <strong>Section</strong> (an element of the page that has an ID), <strong>URL</strong>, <strong>Email</strong>, <strong>Phone</strong> or <strong>File</strong>.</li><li>Pick the page, type the address, or choose the file. <strong>Open in a new tab</strong> if needed.</li></ol>
<aside class="manual-note"><p class="manual-note-title">Tip</p><p>To link to a section of a page, first give that section an ID in its <strong>Advanced settings</strong> (<strong>Identifier (id)</strong>), for example <code>contact</code>.</p></aside>
<p>A link inside a sentence is made with the text bar: see <a href="/revel/manual/text/">Text</a>.</p>
<h2 id="add-a-navigation-bar">Add a navigation bar</h2>
<ol><li>Select the top of the page, then <strong>Insert</strong> › <strong>Navigation</strong> › <strong>Navigation</strong>.</li><li>In <strong>Styles</strong>, type the <strong>Brand</strong> or choose a <strong>Logo</strong> image.</li><li>Under <strong>Links</strong>: <strong>Add a link</strong> › a page, <strong>Web address…</strong> or <strong>New page…</strong> (creates the page and links it). Drag the rows to reorder; right-click a row to remove it.</li><li><strong>Collapsed menu</strong> sets from which screen the links move behind the menu button (Tablet, Phone, Small phone, Always, Never).</li><li><strong>Show the menu</strong> opens it on the canvas while you style it.</li></ol>
<p>A link of the current page gets the <strong>Current page</strong> state: style it in Styles with that state (see <a href="/revel/manual/screens-states/">Screens and states</a>).</p>
<h2 id="share-one-menu-between-header-and-footer">Share one menu between header and footer</h2>
<ol><li>Select the list of links, then in <strong>Styles</strong> click <strong>Create a menu with these links</strong>.</li><li>On another list (footer, phone menu), choose <strong>Link to a menu</strong>.</li><li>Edit the links once in <strong>Settings</strong> › <strong>Navigation</strong> › <strong>Site menus</strong>: every list follows.</li></ol>
<h2 id="share-a-header-and-footer-across-pages">Share a header and footer across pages</h2>
<ol><li><strong>Insert</strong> › <strong>Navigation</strong> › <strong>Header</strong> (or <strong>Footer</strong>). If the site already has one, it is selected.</li><li>Its layers show <strong>Whole site</strong>: what you change there changes on every page.</li><li>To hide it on one page, select it there and turn off <strong>Shown on this page</strong> (<strong>Hide the header</strong>).</li></ol>
<h2 id="add-a-language-switcher">Add a language switcher</h2>
<p><strong>Insert</strong> › <strong>Navigation</strong> › <strong>Language switcher</strong>: one link per language to the same page. <strong>Show</strong> chooses the <strong>Language name</strong> or the <strong>Language code</strong>. See <a href="/revel/manual/localization/">Localization</a>.</p>
<h2 id="add-a-table-of-contents">Add a table of contents</h2>
<p><strong>Insert</strong> › <strong>Navigation</strong> › <strong>Table of contents</strong>: one link per heading of the page, the section being read highlighted. Choose the <strong>Headings</strong> levels and the <strong>Area</strong> it lists.</p>
<h2 id="redirect-an-old-address">Redirect an old address</h2>
<ol><li><strong>Settings</strong> › <strong>Navigation</strong> › <strong>Redirects</strong> › <strong>Add a redirect</strong>.</li><li>Type the <strong>Old address</strong> (<code>/old-page/</code>) and the <strong>New address</strong>.</li></ol>
<p>Changing a page's address adds a redirect by itself. Find broken links in the <a href="/revel/manual/sitemap/">Sitemap</a>.</p>
