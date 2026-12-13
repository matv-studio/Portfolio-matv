---
layout: "app--manual-revel"
app: "revel"
title: "Undo and versions"
slug: "revel-manual-versions"
topic: "versions"
app_name: "Revel"
app_link: "/revel/"
home: "/revel/manual/"
order: 31
chapter: "Publishing"
chapter_start: false
summary: ""
cover: ""
lead: "Undo a change, save versions of the site, compare them and go back."
seo:
  title: "Undo and versions — Revel manual"
  description: "Undo a change, save versions of the site, compare them and go back."
sections:
  - id: "undo-and-redo"
    title: "Undo and redo"
  - id: "save-a-version"
    title: "Save a version"
  - id: "see-what-changed"
    title: "See what changed"
  - id: "go-back-to-a-version"
    title: "Go back to a version"
related:
  - "revel-manual-teamwork"
  - "revel-manual-publish"
---
<h2 id="undo-and-redo">Undo and redo</h2>
<p><kbd>Ctrl</kbd>+<kbd>Z</kbd> undoes, <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>Z</kbd> redoes. Revel saves on its own after each change.</p>
<h2 id="save-a-version">Save a version</h2>
<ol><li><strong>Settings</strong> › <strong>Versions</strong>. The first time, <strong>Turn on versions</strong>.</li><li>Type a <strong>Description</strong> (“New contact page”), then <strong>Save version</strong>.</li></ol>
<figure class="manual-shot"><img src="/media/manual/revel/en/set-versions.webp" alt="Settings › Versions" width="1600" height="1336" loading="lazy" decoding="async" data-revel-on="click zoom:zoom:gallery:caption+count:0b0b0c@92 self"><figcaption>Versions: what changed, in plain words.</figcaption></figure>
<h2 id="see-what-changed">See what changed</h2>
<p>Click a version: its detail says in plain words what changed (texts of a page, a color, content, media). Files and lines are under <strong>Technical details</strong>.</p>
<h2 id="go-back-to-a-version">Go back to a version</h2>
<p>Select it, <strong>Restore</strong>. The current state is saved first, so you can come back to it.</p>
