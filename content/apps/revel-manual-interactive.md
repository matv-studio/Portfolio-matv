---
layout: "app--manual-revel"
app: "revel"
title: "Interactive elements"
slug: "revel-manual-interactive"
topic: "interactive"
app_name: "Revel"
app_link: "/revel/"
home: "/revel/manual/"
order: 13
chapter: "Building pages"
chapter_start: false
summary: ""
cover: ""
lead: "Slideshows, tabs, accordions, tickers, horizontal scroll, drag zones and other ready tools."
seo:
  title: "Interactive elements — Revel manual"
  description: "Slideshows, tabs, accordions, tickers, horizontal scroll, drag zones and other ready tools."
sections:
  - id: "add-a-slideshow"
    title: "Add a slideshow"
  - id: "add-tabs"
    title: "Add tabs"
  - id: "add-an-accordion-faq"
    title: "Add an accordion (FAQ)"
  - id: "add-a-ticker-logos-words-that-scroll"
    title: "Add a ticker (logos, words that scroll)"
  - id: "make-items-move-sideways-while-scrolling"
    title: "Make items move sideways while scrolling"
  - id: "let-visitors-drag-and-throw-items"
    title: "Let visitors drag and throw items"
  - id: "ask-for-cookie-consent"
    title: "Ask for cookie consent"
  - id: "let-visitors-switch-light-and-dark"
    title: "Let visitors switch light and dark"
  - id: "show-the-time-the-date-or-the-year"
    title: "Show the time, the date or the year"
  - id: "other-tools"
    title: "Other tools"
related:
  - "revel-manual-scroll-drag"
  - "revel-manual-interactions"
  - "revel-manual-insert"
---
<p>These tools are complete elements: set them in <strong>Styles</strong> when they are selected; Revel writes the small script that runs them on the published site.</p>
<h2 id="add-a-slideshow">Add a slideshow</h2>
<ol><li><strong>Insert</strong> › <strong>Interactive</strong> › <strong>Slideshow</strong>.</li><li>Choose its kind: <strong>Images</strong> (one image per slide), <strong>Content</strong> (free slides with text and buttons) or <strong>Mosaic</strong> (a grid whose last tile shows the rest).</li><li><strong>Add an image</strong>, drag the rows to reorder, right-click to replace or remove. <strong>Source</strong> can also read the images of a CMS field.</li><li>Set <strong>Visible</strong> (1.3: the next slide peeks in), <strong>Gap</strong>, <strong>Ratio</strong>, then the <strong>Controls</strong> (Arrows, Counter, Dots), <strong>Autoplay</strong> and <strong>Loop</strong>.</li></ol>
<h2 id="add-tabs">Add tabs</h2>
<ol><li><strong>Insert</strong> › <strong>Interactive</strong> › <strong>Tabs</strong>.</li><li><strong>Add a tab</strong>: a tab button and its panel are added; type in the panel's content.</li><li><strong>At start</strong> chooses the tab shown first; <strong>On hover</strong> changes tabs on hover instead of a press.</li><li>Style the chosen tab with the <strong>Active</strong> state (see <a href="/revel/manual/screens-states/">Screens and states</a>).</li></ol>
<h2 id="add-an-accordion-faq">Add an accordion (FAQ)</h2>
<ol><li><strong>Insert</strong> › <strong>Interactive</strong> › <strong>Accordion</strong>.</li><li><strong>Add a panel</strong> for each question; type the question and the answer.</li><li><strong>At start</strong> opens a panel when the page loads; <strong>One open at a time</strong> closes the others; <strong>Icon</strong> and <strong>Side</strong> set the opening icon.</li></ol>
<p>Selecting a closed panel opens it on the canvas while you edit it, without changing the site.</p>
<h2 id="add-a-ticker-logos-words-that-scroll">Add a ticker (logos, words that scroll)</h2>
<ol><li><strong>Insert</strong> › <strong>Interactive</strong> › <strong>Ticker</strong>.</li><li>Add items: <strong>Text</strong>, <strong>Image</strong> or <strong>Icon</strong>; type texts in place.</li><li><strong>Speed</strong>, <strong>Direction</strong>, <strong>Faded edges</strong> and <strong>Pause on hover</strong>; a <strong>Separator</strong> (text or icon) goes between the items.</li><li><strong>Edit items</strong> styles all the items at once.</li></ol>
<h2 id="make-items-move-sideways-while-scrolling">Make items move sideways while scrolling</h2>
<ol><li><strong>Insert</strong> › <strong>Interactive</strong> › <strong>Horizontal scroll</strong>, then put your cards in it.</li><li>Set <strong>Direction</strong>, <strong>Length</strong> (how much scrolling it takes), <strong>Pinned at</strong>, <strong>Smoothing</strong> and <strong>Snap to items</strong>.</li><li><strong>On phones</strong>: <strong>Same</strong>, <strong>Swipe</strong> or <strong>Stack</strong>.</li></ol>
<h2 id="let-visitors-drag-and-throw-items">Let visitors drag and throw items</h2>
<p><strong>Insert</strong> › <strong>Interactive</strong> › <strong>Drag zone</strong>: every item inside can be dragged. Set them all at once (direction, momentum, collisions, <strong>Bring to front</strong>, <strong>Random tilt</strong>); one item changes its own settings in <strong>Effects</strong> › <strong>Drag</strong>. See <a href="/revel/manual/scroll-drag/">Scroll and drag</a>.</p>
<h2 id="ask-for-cookie-consent">Ask for cookie consent</h2>
<ol><li><strong>Insert</strong> › <strong>Interactive</strong> › <strong>Cookie banner</strong>.</li><li>Paste your <strong>Google Analytics 4</strong> measurement ID (G-…): it loads only after <strong>Accept</strong>.</li></ol>
<h2 id="let-visitors-switch-light-and-dark">Let visitors switch light and dark</h2>
<p><strong>Insert</strong> › <strong>Interactive</strong> › <strong>Theme switch</strong>. <strong>Look</strong>: <strong>Button</strong>, <strong>Menu</strong> or <strong>Icons</strong>; <strong>Themes</strong> lists the themes offered; <strong>Remember</strong> keeps the visitor's choice. See <a href="/revel/manual/colors-fonts/">Colors, themes and fonts</a>.</p>
<h2 id="show-the-time-the-date-or-the-year">Show the time, the date or the year</h2>
<p><strong>Insert</strong> › <strong>Interactive</strong> › <strong>Clock</strong>. <strong>Shows</strong>: Time, Date, Both or <strong>Year</strong> (for “© 2026”, kept up to date). Then seconds, 12-hour clock, <strong>Time zone</strong> (the visitor's or a city's) and <strong>Language</strong>.</p>
<h2 id="other-tools">Other tools</h2>
<ul><li><strong>Pixel canvas</strong>: pixels drawn under the pointer, as a <strong>Trail</strong> that fades or a <strong>Drawing</strong> that stays.</li><li><strong>Progress bar</strong> (Navigation): fills as the page, or its column, scrolls.</li><li><strong>Filters</strong> (CMS): buttons that filter a list; see <a href="/revel/manual/lists/">Lists and item pages</a>.</li></ul>
<aside class="manual-note"><p class="manual-note-title">Tip</p><p>Eyecandy Demo uses each of these tools: open it to see them set up.</p></aside>
