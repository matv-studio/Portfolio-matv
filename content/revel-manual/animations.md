---
title: "Animations"
slug: "animations"
order: 18
chapter: "Motion"
chapter_start: true
summary: "Animations, scroll effects, dragging, interactions and overlays."
cover: "/media/manual/revel/en/fx-scroll.webp"
lead: "Appear, text, hover, press, loop and scroll animations, with curves and springs."
seo:
  title: "Animations — Revel manual"
  description: "Appear, text, hover, press, loop and scroll animations, with curves and springs."
sections:
  - id: "moments"
    title: "Moments"
  - id: "timing-and-curves"
    title: "Timing and curves"
related:
  - "scroll-drag"
  - "interactions"
  - "screens-states"
---
<p>Animations are set in <strong>Effects</strong>, on any layer. A lightning bolt marks animated layers in Layers.</p>
<figure class="manual-shot manual-shot--panel"><img src="/media/manual/revel/en/effects.webp" alt="The Effects panel listing Appear, Text, Hover, Press, Loop, Scroll, Becomes active, Drag and Actions" width="590" height="880" loading="lazy" decoding="async" data-revel-on="click zoom:zoom:gallery:caption+count:0b0b0c@92 self"><figcaption>The moments of the Effects panel; <strong>+</strong> adds an animation to a moment.</figcaption></figure>
<h2 id="moments">Moments</h2>
<table><thead><tr><th>Moment</th><th>Plays</th></tr></thead><tbody><tr><td><strong>Appear</strong></td><td>when the element comes into view, or when the page loads.</td></tr><tr><td><strong>Text</strong></td><td>letter by letter, word by word or line by line.</td></tr><tr><td><strong>Hover</strong>, <strong>Press</strong></td><td>while the pointer is over it, or while it is pressed.</td></tr><tr><td><strong>Loop</strong></td><td>continuously, paused when off screen (float, pulse, spin, swing, bounce…).</td></tr><tr><td><strong>Scroll</strong></td><td>as the page scrolls; see <a href="/revel/manual/scroll-drag/">Scroll and drag</a>.</td></tr><tr><td><strong>Becomes active</strong></td><td>each time the element, or the tab, filter or switch containing it, becomes active.</td></tr></tbody></table>
<h2 id="timing-and-curves">Timing and curves</h2>
<p>Set duration and delay; ▶ replays the animation on the canvas. <strong>Curve</strong>: a ready-made curve, a custom curve (handles or four numbers) or a <strong>spring</strong> (time and bounce; the duration then comes from the spring).</p>
<figure class="manual-shot manual-shot--panel"><img src="/media/manual/revel/en/fx-headline.webp" alt="Effects of the headline with its scroll animation" width="590" height="880" loading="lazy" decoding="async" data-revel-on="click zoom:zoom:gallery:caption+count:0b0b0c@92 self"><figcaption>Effects of a layer that already has animations.</figcaption></figure>
<aside class="manual-note"><p class="manual-note-title">Note</p><p>Visitors who ask their system for less motion get the pages without animations.</p></aside>
