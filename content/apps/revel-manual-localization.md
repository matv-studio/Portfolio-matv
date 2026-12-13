---
layout: "app--manual-revel"
app: "revel"
title: "Languages"
slug: "revel-manual-localization"
topic: "localization"
app_name: "Revel"
app_link: "/revel/"
home: "/revel/manual/"
order: 27
chapter: "Content"
chapter_start: false
summary: ""
cover: ""
lead: "Add a language, translate the pages, the menus and the CMS, by hand or automatically."
seo:
  title: "Languages — Revel manual"
  description: "Add a language, translate the pages, the menus and the CMS, by hand or automatically."
sections:
  - id: "add-a-language"
    title: "Add a language"
  - id: "translate-the-texts"
    title: "Translate the texts"
  - id: "translate-automatically"
    title: "Translate automatically"
  - id: "let-visitors-change-language"
    title: "Let visitors change language"
  - id: "rename-or-remove-a-language"
    title: "Rename or remove a language"
related:
  - "revel-manual-cms"
  - "revel-manual-navigation"
  - "revel-manual-app-settings"
---
<figure class="manual-shot"><img src="/media/manual/revel/en/view-locales.webp" alt="The Localization view" width="1600" height="1670" loading="lazy" decoding="async" data-revel-on="click zoom:zoom:gallery:caption+count:0b0b0c@92 self"><figcaption>Localization: each language with its progress, then the texts to translate.</figcaption></figure>
<h2 id="add-a-language">Add a language</h2>
<ol><li>Click <strong>Localization</strong> at the top, then <strong>Add a language</strong>.</li><li>Choose it (or <strong>Other language…</strong> and its code). Its pages get their own addresses (<code>/fr/…</code>).</li><li>Keep <strong>Published</strong> off while you translate: the language is then only visible in Revel.</li></ol>
<h2 id="translate-the-texts">Translate the texts</h2>
<ol><li>Choose the language, then the <strong>Pages</strong> tab: every text of the pages, layouts and components.</li><li>Type each <strong>Translation</strong>; <strong>To translate</strong> shows only what is left.</li><li><strong>Data</strong>: the site information and menus. <strong>Content</strong>: the CMS items, translated in the CMS.</li></ol>
<p>You can also translate on the page: choose the <strong>Displayed language</strong> in the editor bar and edit the texts; the original text shows in grey.</p>
<h2 id="translate-automatically">Translate automatically</h2>
<ol><li>Once: Revel settings › <strong>Automatic translation</strong> › <strong>Download</strong> the language (from Hugging Face; translation then runs on your computer, your texts are never sent).</li><li>In <strong>Localization</strong>, <strong>Translate automatically</strong>, add brand names to <strong>Words to keep as is</strong>, then <strong>Translate</strong>.</li><li>Machine translations show in purple: check them, then <strong>Mark as reviewed</strong> (or <strong>Mark all as reviewed</strong>).</li></ol>
<figure class="manual-shot manual-shot--panel"><img src="/media/manual/revel/en/app-translate.webp" alt="Automatic translation in Revel settings" width="1600" height="1726" loading="lazy" decoding="async" data-revel-on="click zoom:zoom:gallery:caption+count:0b0b0c@92 self"><figcaption>Revel settings › Automatic translation.</figcaption></figure>
<h2 id="let-visitors-change-language">Let visitors change language</h2>
<p><strong>Insert</strong> › <strong>Navigation</strong> › <strong>Language switcher</strong> (see <a href="/revel/manual/navigation/">Menus and links</a>). Set the site's public address in <strong>Settings</strong> › <strong>General</strong> so search engines link the languages together.</p>
<h2 id="rename-or-remove-a-language">Rename or remove a language</h2>
<p><strong>Rename</strong> sets the name shown in the switcher; <strong>Remove language</strong> deletes its page translations (<kbd>Ctrl</kbd>+<kbd>Z</kbd> undoes it).</p>
