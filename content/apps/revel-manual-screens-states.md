---
layout: "app--manual-revel"
app: "revel"
title: "Screens and states"
slug: "revel-manual-screens-states"
topic: "screens-states"
app_name: "Revel"
app_link: "/revel/"
home: "/revel/manual/"
order: 18
chapter: "Design"
chapter_start: false
summary: ""
cover: ""
lead: "Adjust the site for tablets and phones, and style hover, pressed or current-page states."
seo:
  title: "Screens and states — Revel manual"
  description: "Adjust the site for tablets and phones, and style hover, pressed or current-page states."
sections:
  - id: "adjust-a-page-for-phones"
    title: "Adjust a page for phones"
  - id: "hide-an-element-on-one-screen"
    title: "Hide an element on one screen"
  - id: "stack-columns-on-phones"
    title: "Stack columns on phones"
  - id: "add-your-own-screen-width"
    title: "Add your own screen width"
  - id: "style-the-hover-state"
    title: "Style the hover state"
  - id: "change-a-part-when-its-card-is-hovered"
    title: "Change a part when its card is hovered"
  - id: "other-states"
    title: "Other states"
related:
  - "revel-manual-styles-panel"
  - "revel-manual-components"
  - "revel-manual-animations"
---
<figure class="manual-shot"><img src="/media/manual/revel/en/screens.webp" alt="The editor on the phone screen" width="1600" height="1000" loading="lazy" decoding="async" data-revel-on="click zoom:zoom:gallery:caption+count:0b0b0c@92 self"><figcaption>The screens at the top of the editor: what you set applies to that screen and smaller ones.</figcaption></figure>
<h2 id="adjust-a-page-for-phones">Adjust a page for phones</h2>
<ol><li>At the top of the editor, click the phone (or tablet) screen.</li><li>Select an element and change its styles: they apply to this screen and smaller ones only. Values set on a wider screen show in orange.</li><li>Go back to the desktop screen: nothing changed there.</li></ol>
<h2 id="hide-an-element-on-one-screen">Hide an element on one screen</h2>
<p>On that screen, select the element, <strong>Layout</strong> › <strong>Display</strong> › <strong>Hidden</strong>. On the wider screens it stays visible.</p>
<h2 id="stack-columns-on-phones">Stack columns on phones</h2>
<p>On the phone screen, select the stack and set <strong>Direction</strong> to <strong>Vertical</strong>, or a grid's <strong>Columns</strong> to 1.</p>
<h2 id="add-your-own-screen-width">Add your own screen width</h2>
<ol><li>Click <strong>Manage breakpoints</strong> next to the screens.</li><li><strong>Add</strong>, then choose <strong>Up to</strong> (smaller screens) or <strong>From</strong> (wider screens) and the width in pixels.</li></ol>
<p><strong>All screens</strong> shows every screen side by side to check them at once.</p>
<h2 id="style-the-hover-state">Style the hover state</h2>
<ol><li>Select a button or a link.</li><li>In <strong>Styles</strong>, open the state menu next to the layer's name (it shows <strong>Default</strong>) and choose <strong>Hover</strong>.</li><li>Change the colors: the canvas shows the hovered look while you set it.</li><li>Back to <strong>Default</strong>. To make the change smooth, add a <strong>Transition</strong> in <strong>Effects</strong>.</li></ol>
<figure class="manual-shot manual-shot--panel"><img src="/media/manual/revel/en/states.webp" alt="The state menu of Styles" width="590" height="920" loading="lazy" decoding="async" data-revel-on="click zoom:zoom:gallery:caption+count:0b0b0c@92 self"><figcaption>States: hover, pressed, focus, current page, and the states of the layers around it.</figcaption></figure>
<h2 id="change-a-part-when-its-card-is-hovered">Change a part when its card is hovered</h2>
<p>Select the part (the arrow of a card), open the state menu and choose <strong>Hover on Card</strong>: the part changes when the whole card is hovered.</p>
<h2 id="other-states">Other states</h2>
<table><thead><tr><th>State</th><th>When</th></tr></thead><tbody><tr><td>Pressed</td><td>While clicked or touched.</td></tr><tr><td>Focused, Keyboard focus</td><td>A field or button selected; reached with Tab.</td></tr><tr><td>Current page</td><td>A menu link to the page being viewed.</td></tr><tr><td>Active</td><td>A tab, filter or switch that is on.</td></tr><tr><td>Open</td><td>An open accordion panel.</td></tr><tr><td>Before content, After content</td><td>A line, dot or quote mark added around the content.</td></tr></tbody></table>
<p><strong>Effects</strong> › <strong>Hover</strong> and <strong>Press</strong> presets fill these states for you (see <a href="/revel/manual/animations/">Animations</a>).</p>
