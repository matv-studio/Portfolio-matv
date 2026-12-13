---
layout: "app--manual-revel"
app: "revel"
title: "AI assistants"
slug: "revel-manual-assistants"
topic: "assistants"
app_name: "Revel"
app_link: "/revel/"
home: "/revel/manual/"
order: 34
chapter: "More"
chapter_start: false
summary: ""
cover: ""
lead: "Let Claude, ChatGPT or a local model work on the open site, with the same actions as you."
seo:
  title: "AI assistants — Revel manual"
  description: "Let Claude, ChatGPT or a local model work on the open site, with the same actions as you."
sections:
  - id: "connect-an-assistant"
    title: "Connect an assistant"
  - id: "change-the-access-key"
    title: "Change the access key"
related:
  - "revel-manual-app-settings"
  - "revel-manual-versions"
---
<figure class="manual-shot manual-shot--panel"><img src="/media/manual/revel/en/app-assistants.webp" alt="AI assistants in Revel settings" width="1600" height="1151" loading="lazy" decoding="async" data-revel-on="click zoom:zoom:gallery:caption+count:0b0b0c@92 self"><figcaption>Revel settings › AI assistants.</figcaption></figure>
<h2 id="connect-an-assistant">Connect an assistant</h2>
<ol><li>Revel settings › <strong>AI assistants</strong>: turn on the <strong>Local server</strong> (it only answers this computer, with an access key).</li><li>In <strong>Connect an assistant</strong>, choose yours (Claude Desktop, Claude Code, ChatGPT · Codex, LM Studio, Open WebUI) and follow the line under it: it says where to paste the configuration shown.</li><li>Restart the assistant and ask it to work on the open site (“add a FAQ section to the home page”).</li></ol>
<p>The editor follows live; each action shows in <strong>Recent actions</strong> and undoes with <kbd>Ctrl</kbd>+<kbd>Z</kbd>.</p>
<h2 id="change-the-access-key">Change the access key</h2>
<p><strong>Renew</strong> gives a new key; the old one stops working (paste the new one in Open WebUI).</p>
<aside class="manual-note"><p class="manual-note-title">Note</p><p>The connection stays on your computer. What the assistant sends to its own provider is governed by that provider.</p></aside>
