---
layout: "app--manual-revel"
app: "revel"
title: "Actions and overlays"
slug: "revel-manual-interactions"
topic: "interactions"
app_name: "Revel"
app_link: "/revel/"
home: "/revel/manual/"
order: 24
chapter: "Motion"
chapter_start: false
summary: ""
cover: ""
lead: "Open menus and windows, show or hide elements, play sounds: a trigger acting on a target."
seo:
  title: "Actions and overlays — Revel manual"
  description: "Open menus and windows, show or hide elements, play sounds: a trigger acting on a target."
sections:
  - id: "add-an-action"
    title: "Add an action"
  - id: "open-a-window-or-a-menu-over-the-page"
    title: "Open a window or a menu over the page"
  - id: "other-actions"
    title: "Other actions"
  - id: "highlight-the-link-of-the-section-being-read"
    title: "Highlight the link of the section being read"
related:
  - "revel-manual-animations"
  - "revel-manual-interactive"
  - "revel-manual-navigation"
---
<figure class="manual-shot manual-shot--panel"><img src="/media/manual/revel/en/fx-actions.webp" alt="Actions in the Effects panel" width="590" height="1520" loading="lazy" decoding="async" data-revel-on="click zoom:zoom:gallery:caption+count:0b0b0c@92 self"><figcaption>Effects › Actions: trigger, action and target.</figcaption></figure>
<h2 id="add-an-action">Add an action</h2>
<ol><li>Select the element that triggers it (a button).</li><li><strong>Effects</strong> › <strong>Actions</strong> › <strong>Add an action</strong>.</li><li><strong>Trigger</strong>: <strong>On press</strong>, <strong>On hover</strong>, <strong>On scroll</strong> (after a number of pixels), <strong>On screen</strong> or <strong>On load</strong>.</li><li><strong>Action</strong>, then <strong>Target</strong>: <strong>This element</strong>, <strong>Parent element</strong>, <strong>Next element</strong>, <strong>Whole page</strong>, an element by its ID, a class, or <strong>Enclosing “…”</strong>: the element of a class around it (each card of a list acts on its own).</li></ol>
<h2 id="open-a-window-or-a-menu-over-the-page">Open a window or a menu over the page</h2>
<ol><li>Build the window (or menu) anywhere on the page, then hide it (<strong>Layout</strong> › <strong>Hidden</strong>).</li><li>On the button: <strong>Add an action</strong>, <strong>On press</strong>, <strong>Open as overlay</strong>, target the window.</li><li><strong>Position</strong>: <strong>Center</strong> (window, form) or <strong>Next to it</strong> (menu, tooltip); then <strong>Backdrop</strong>, <strong>Animation</strong>, <strong>Close on outside click</strong> and <strong>Lock page scroll</strong>.</li><li>In the window, give a × button the action <strong>Close the overlay</strong>. <kbd>Esc</kbd> always closes it.</li></ol>
<p><strong>Text when open</strong> and <strong>Icon when open</strong> change the button while the overlay is open (Menu → Close, ☰ → ✕).</p>
<h2 id="other-actions">Other actions</h2>
<table><thead><tr><th>Action</th><th>What it does</th></tr></thead><tbody><tr><td>Show or hide, Show, Hide</td><td>The target appears or disappears.</td></tr><tr><td>Add a class</td><td>Changes the target's look (header made opaque after scrolling).</td></tr><tr><td>Close for good</td><td>Hides it and never shows it again to that visitor (a banner).</td></tr><tr><td>Play or pause</td><td>A video.</td></tr><tr><td>Copy the page address</td><td><strong>Copied text</strong> (“Link copied”) replaces the button text for a moment.</td></tr><tr><td>Share the page</td><td>LinkedIn, X, Facebook, WhatsApp, Email or the device's share sheet.</td></tr><tr><td>Show more of a list</td><td>The next items of a CMS list.</td></tr><tr><td>A random child</td><td>Shows one child at random (a quote).</td></tr><tr><td>Play a sound, Start music</td><td>Sounds and music, muted by a “Sounds” or “Music” switch.</td></tr><tr><td>Enlarge the media, Open the media file</td><td>As in <strong>On click</strong> (<a href="/revel/manual/images/">Images</a>).</td></tr></tbody></table>
<h2 id="highlight-the-link-of-the-section-being-read">Highlight the link of the section being read</h2>
<p>Select the block of links to sections of the page, turn on <strong>Follows the visible section</strong>: the link of the section on screen gets the <strong>Active</strong> state. The “On this page” list of this manual works that way.</p>
