---
layout: "app--manual-revel"
app: "revel"
title: "Animations"
slug: "revel-manual-animations"
topic: "animations"
app_name: "Revel"
app_link: "/revel/"
home: "/revel/manual/"
order: 22
chapter: "Motion"
chapter_start: true
summary: "Animations, scroll effects, dragging and actions."
cover: "/media/manual/revel/en/effects.webp"
lead: "Make elements appear, react to the pointer, loop or animate their letters."
seo:
  title: "Animations — Revel manual"
  description: "Make elements appear, react to the pointer, loop or animate their letters."
sections:
  - id: "make-an-element-appear"
    title: "Make an element appear"
  - id: "animate-the-letters-of-a-heading"
    title: "Animate the letters of a heading"
  - id: "react-to-hover-or-press"
    title: "React to hover or press"
  - id: "loop-an-animation"
    title: "Loop an animation"
  - id: "animate-when-a-tab-or-filter-becomes-active"
    title: "Animate when a tab or filter becomes active"
  - id: "change-the-curve"
    title: "Change the curve"
  - id: "remove-an-animation"
    title: "Remove an animation"
related:
  - "revel-manual-scroll-drag"
  - "revel-manual-interactions"
  - "revel-manual-screens-states"
---
<figure class="manual-shot manual-shot--panel"><img src="/media/manual/revel/en/effects.webp" alt="The Effects panel" width="590" height="880" loading="lazy" decoding="async" data-revel-on="click zoom:zoom:gallery:caption+count:0b0b0c@92 self"><figcaption>Effects: one row per moment (Appear, Text, Hover, Press, Loop, Scroll, Becomes active), then Drag and Actions.</figcaption></figure>
<h2 id="make-an-element-appear">Make an element appear</h2>
<ol><li>Select the element and open <strong>Effects</strong> (right).</li><li>Under <strong>Appear</strong>, click an animation: <strong>Fade</strong>, <strong>Rise</strong>, <strong>From left</strong>, <strong>Zoom in</strong>, <strong>Blur</strong>, <strong>Reveal</strong>…</li><li><strong>Trigger</strong>: <strong>In view</strong> (when it comes on screen) or <strong>Page load</strong>.</li><li>Set <strong>Duration</strong>, <strong>Delay</strong> and <strong>Distance</strong>; ▶ (<strong>Preview in the canvas</strong>) replays it.</li></ol>
<p>On a block, <strong>Stagger</strong> animates its children one after another (cards of a grid). <strong>Replay</strong> plays it again each time it comes into view.</p>
<figure class="manual-shot manual-shot--panel"><img src="/media/manual/revel/en/fx-headline.webp" alt="An appear animation on a heading" width="590" height="880" loading="lazy" decoding="async" data-revel-on="click zoom:zoom:gallery:caption+count:0b0b0c@92 self"><figcaption>Effects › Appear with its timing.</figcaption></figure>
<h2 id="animate-the-letters-of-a-heading">Animate the letters of a heading</h2>
<ol><li>Select the heading, <strong>Effects</strong> › <strong>Text</strong>, then <strong>Fade</strong>, <strong>Rise</strong>, <strong>Typewriter</strong>, <strong>Split-flap</strong>…</li><li><strong>Split</strong>: <strong>Letters</strong>, <strong>Words</strong> or <strong>Lines</strong>; <strong>Stagger</strong> sets the time between two pieces.</li></ol>
<h2 id="react-to-hover-or-press">React to hover or press</h2>
<p><strong>Hover</strong>: <strong>Grow</strong>, <strong>Lift</strong>, <strong>Shadow</strong>, <strong>Tilt</strong>, <strong>Underline</strong>, <strong>Follow</strong> (follows the pointer)…; <strong>Press</strong>: <strong>Press</strong>, <strong>Squish</strong>, <strong>Push</strong>. They write into the Hover and Pressed states, where you can fine-tune them (<a href="/revel/manual/screens-states/">Screens and states</a>).</p>
<h2 id="loop-an-animation">Loop an animation</h2>
<p><strong>Loop</strong>: <strong>Spin</strong>, <strong>Pulse</strong>, <strong>Float</strong>, <strong>Swing</strong>, <strong>Bounce</strong>, <strong>Heartbeat</strong>… It pauses when the element is off screen. <strong>Back and forth</strong> makes each cycle go back instead of starting over.</p>
<h2 id="animate-when-a-tab-or-filter-becomes-active">Animate when a tab or filter becomes active</h2>
<p><strong>Becomes active</strong>: the animation plays each time the element, or the tab, filter or switch that contains it, becomes active.</p>
<h2 id="change-the-curve">Change the curve</h2>
<p><strong>Curve</strong>: a ready-made curve (Smooth, Ease out…), <strong>Custom</strong> (drag the two handles) or <strong>Spring</strong> (<strong>Time</strong> and <strong>Bounce</strong>; the duration then comes from the spring).</p>
<h2 id="remove-an-animation">Remove an animation</h2>
<p>Click the × of the row (<strong>Remove the animation</strong>).</p>
<aside class="manual-note"><p class="manual-note-title">Note</p><p>Visitors who ask their system for less motion see the pages without animations.</p></aside>
