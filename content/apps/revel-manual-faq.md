---
layout: "app--manual-revel"
app: "revel"
title: "Questions and answers"
slug: "revel-manual-faq"
topic: "faq"
app_name: "Revel"
app_link: "/revel/"
home: "/revel/manual/"
order: 36
chapter: "More"
chapter_start: false
summary: ""
cover: ""
lead: "Quick answers to common questions and problems."
seo:
  title: "Questions and answers — Revel manual"
  description: "Quick answers to common questions and problems."
sections: []
related:
  - "revel-manual-introduction"
  - "revel-manual-screens-states"
  - "revel-manual-forms"
---
<h3>Where are my sites?</h3>
<p>In the folders you chose when creating or importing them (by default the projects folder, see <strong>Revel settings</strong> › <strong>General</strong>).</p>
<h3>Do I need an account or a subscription?</h3>
<p>No. Revel is free and open source (MIT). Only your hosting may cost something; GitHub Pages is free.</p>
<h3>Does the site work without Revel?</h3>
<p>Yes: the published site is HTML, CSS, images and a few small scripts, with no database.</p>
<h3>A change doesn't show on the phone.</h3>
<p>A value set on a smaller screen wins over the wider one: on the phone screen, look for a blue label and <kbd>Alt</kbd>+click it to remove it. See <a href="/revel/manual/screens-states/">Screens and states</a>.</p>
<h3>A style I set doesn't apply.</h3>
<p>Look at the label's color: orange means the value comes from elsewhere (a wider screen, the normal state, a text style). Click it to see where.</p>
<h3>My form doesn't send anything.</h3>
<p>Forms need a hosting that runs PHP and a <strong>Receiving address</strong> in <strong>Settings</strong> › <strong>Forms</strong>. GitHub Pages cannot receive forms. See <a href="/revel/manual/forms/">Forms</a>.</p>
<h3>I deleted something by mistake.</h3>
<p><kbd>Ctrl</kbd>+<kbd>Z</kbd> right away. A deleted media file is in the site's <code>.revel/corbeille</code> folder; an older state comes back from <a href="/revel/manual/versions/">versions</a>.</p>
<h3>What does Revel send over the network?</h3>
<p>Nothing to us. The connections it makes, and when, are listed in its <a href="/revel/privacy/" target="_blank" rel="noopener">privacy policy</a>.</p>
<h3>Something is wrong or missing.</h3>
<p>Open an issue on <a href="https://github.com/matv-studio/Revel/issues" target="_blank" rel="noopener">GitHub</a> with what you did and, if you can, a screenshot.</p>
