---
layout: "app--manual-revel"
app: "revel"
title: "Scroll and drag"
slug: "revel-manual-scroll-drag"
topic: "scroll-drag"
app_name: "Revel"
app_link: "/revel/"
home: "/revel/manual/"
order: 23
chapter: "Motion"
chapter_start: false
summary: ""
cover: ""
lead: "Effects that follow the scroll, draggable elements, page transitions and smooth scrolling."
seo:
  title: "Scroll and drag — Revel manual"
  description: "Effects that follow the scroll, draggable elements, page transitions and smooth scrolling."
sections:
  - id: "add-a-scroll-effect"
    title: "Add a scroll effect"
  - id: "make-your-own-scroll-effect"
    title: "Make your own scroll effect"
  - id: "let-visitors-drag-an-element"
    title: "Let visitors drag an element"
  - id: "animate-going-from-one-page-to-another"
    title: "Animate going from one page to another"
  - id: "smooth-the-mouse-wheel"
    title: "Smooth the mouse wheel"
  - id: "show-reading-progress"
    title: "Show reading progress"
related:
  - "revel-manual-animations"
  - "revel-manual-interactive"
  - "revel-manual-interactions"
---
<h2 id="add-a-scroll-effect">Add a scroll effect</h2>
<ol><li>Select the element, <strong>Effects</strong> › <strong>Scroll</strong>.</li><li>Pick <strong>Parallax</strong>, <strong>Fade in</strong>, <strong>Zoom in</strong>, <strong>Rotate</strong>, <strong>Slide</strong> or <strong>Exit</strong>.</li></ol>
<figure class="manual-shot manual-shot--panel"><img src="/media/manual/revel/en/fx-scroll.webp" alt="Custom scroll settings" width="590" height="1520" loading="lazy" decoding="async" data-revel-on="click zoom:zoom:gallery:caption+count:0b0b0c@92 self"><figcaption>Effects › Scroll › Custom.</figcaption></figure>
<h2 id="make-your-own-scroll-effect">Make your own scroll effect</h2>
<ol><li><strong>Effects</strong> › <strong>Scroll</strong> › <strong>Custom</strong>.</li><li><strong>Add a property</strong> (Opacity, Scale, Move X, Move Y, Rotate, Blur), then its <strong>From</strong> and <strong>To</strong> values. X and Y take pixels or a percentage of the element (type <code>-75%</code>).</li><li><strong>Follows</strong>: the <strong>Layer</strong>, its <strong>Section</strong> or the whole <strong>Page</strong>; <strong>Starts</strong> and <strong>Ends</strong> say when.</li><li><strong>Smoothing</strong> softens fast scrolling; <strong>Speed</strong> below 100 % moves it slower than the page (depth).</li></ol>
<h2 id="let-visitors-drag-an-element">Let visitors drag an element</h2>
<ol><li>Select it, <strong>Effects</strong> › <strong>Drag</strong>.</li><li><strong>Direction</strong> (Free, Horizontal, Vertical) and <strong>Stays in</strong> (Anywhere, Its container, Its section, The page).</li><li><strong>Elastic edge</strong>, <strong>Momentum</strong>, <strong>Collisions</strong> and <strong>Back on release</strong> as you like.</li></ol>
<p>In a <a href="/revel/manual/interactive/">Drag zone</a>, the zone's values show in orange; what you change on an item applies to it only.</p>
<h2 id="animate-going-from-one-page-to-another">Animate going from one page to another</h2>
<p><strong>Settings</strong> › <strong>General</strong> › <strong>Page transition</strong>: Fade, Slide, Push, Zoom, Blur, Wipe, Curtain…</p>
<h2 id="smooth-the-mouse-wheel">Smooth the mouse wheel</h2>
<p><strong>Settings</strong> › <strong>General</strong> › <strong>Smooth scrolling</strong>: the page glides to its destination instead of jumping a notch.</p>
<h2 id="show-reading-progress">Show reading progress</h2>
<p><strong>Insert</strong> › <strong>Navigation</strong> › <strong>Progress bar</strong>: <strong>Follows</strong> the <strong>Page</strong> or the <strong>Column</strong> that contains it. Its fill takes the text color.</p>
