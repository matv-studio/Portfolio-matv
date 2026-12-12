---
title: "AI assistants"
slug: "assistants"
order: 30
chapter: "Going further"
chapter_start: true
summary: "AI assistants, Revel's settings, questions and answers."
cover: "/media/manual/revel/en/app-assistants.webp"
lead: "Let Claude, ChatGPT, LM Studio or Open WebUI edit your site, at your request."
seo:
  title: "AI assistants — Revel manual"
  description: "Let Claude, ChatGPT, LM Studio or Open WebUI edit your site, at your request."
sections:
  - id: "connect-an-assistant"
    title: "Connect an assistant"
related:
  - "app-settings"
  - "faq"
---
<p>Revel includes a local connector (MCP) for AI assistants: an assistant can read the site, change texts, styles and attributes, insert elements, fill the CMS or check links, and the editor follows live. Every action shows in <strong>Recent actions</strong>.</p>
<figure class="manual-shot"><img src="/media/manual/revel/en/app-assistants.webp" alt="AI assistants settings: local server, port, access key, OpenAPI, and the configuration for Claude Desktop" width="1600" height="1151" loading="lazy" decoding="async" data-revel-on="click zoom:zoom:gallery:caption+count:0b0b0c@92 self"><figcaption>Settings › AI assistants.</figcaption></figure>
<h2 id="connect-an-assistant">Connect an assistant</h2>
<ol><li>Turn on the <strong>Local server</strong> (127.0.0.1 only, access key required).</li><li>In <strong>Connect an assistant</strong>, pick yours (Claude Desktop, Claude Code, ChatGPT · Codex, LM Studio, Open WebUI) and follow the line under it: it says where to paste the configuration shown.</li><li>Ask the assistant to work on the open site.</li></ol>
<p>Tools without MCP can use the OpenAPI description of the same actions (<code>POST /api/&lt;tool&gt;</code>, Bearer authentication with the access key). <strong>Renew</strong> replaces the key; the old one stops working.</p>
<aside class="manual-note"><p class="manual-note-title">Note</p><p>The connection stays on your computer. What the assistant sends to its own provider is governed by that provider.</p></aside>
