---
title: "Interactions and overlays"
slug: "interactions"
order: 20
chapter: "Motion"
chapter_start: false
summary: ""
cover: ""
lead: "A press, a hover or the scroll acts on an element: menus, windows, tooltips, banners."
seo:
  title: "Interactions and overlays — Revel manual"
  description: "A press, a hover or the scroll acts on an element: menus, windows, tooltips, banners."
sections:
  - id: "overlays"
    title: "Overlays"
  - id: "targets"
    title: "Targets"
  - id: "following-the-page"
    title: "Following the page"
related:
  - "animations"
  - "components"
---
<p><strong>Effects › Actions</strong> connects a trigger (press, hover, scrolling past a point) to an action on an element: open a menu, make the header opaque, close a banner, play a video, copy the page address.</p>
<figure class="manual-shot manual-shot--panel"><img src="/media/manual/revel/en/fx-actions.webp" alt="Actions of the Menu button: On press, Open as overlay, position, backdrop, animation, close options, target Menu overlay" width="590" height="1520" loading="lazy" decoding="async" data-revel-on="click zoom:zoom:gallery:caption+count:0b0b0c@92 self"><figcaption>The Menu button of Eyecandy Demo opens its menu as an overlay.</figcaption></figure>
<h2 id="overlays">Overlays</h2>
<p><strong>Open as overlay</strong> opens the chosen element over the page, centered (window, form) or next to what is pressed (menu, tooltip), with a backdrop and an animation. It closes with <kbd>Esc</kbd>, an outside click or a button set to <strong>Close the overlay</strong>. <strong>Text when open</strong> and <strong>Icon when open</strong> change the button while the overlay is open (Menu → Close, ☰ → ✕).</p>
<h2 id="targets">Targets</h2>
<p>An action can target the element itself, another element, or <strong>the enclosing element of a class</strong>: each card of a list then opens on its own.</p>
<h2 id="following-the-page">Following the page</h2>
<ul><li><strong>Copy the page address</strong>: <strong>Copied text</strong> (“Link copied”) replaces the button's text for a moment.</li><li><strong>Follows the visible section</strong> (an element containing links to sections of the page): the link of the section being read gets the “Active” state. The “On this page” list of this manual works that way.</li></ul>
