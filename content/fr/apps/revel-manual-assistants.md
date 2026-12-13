---
layout: "app--manual-revel"
app: "revel"
title: "Assistants IA"
slug: "revel-manual-assistants"
topic: "assistants"
app_name: "Revel"
app_link: "/revel/"
home: "/revel/manual/"
chapter: "Plus"
chapter_start: false
summary: ""
cover: ""
lead: "Laisser Claude, ChatGPT ou un modèle local travailler sur le site ouvert, avec les mêmes actions que vous."
seo:
  title: "Assistants IA — Manuel de Revel"
  description: "Laisser Claude, ChatGPT ou un modèle local travailler sur le site ouvert, avec les mêmes actions que vous."
sections:
  - id: "connect-an-assistant"
    title: "Connecter un assistant"
  - id: "change-the-access-key"
    title: "Changer la clé d'accès"
related:
  - "revel-manual-app-settings"
  - "revel-manual-versions"
---
<figure class="manual-shot manual-shot--panel"><img src="/media/manual/revel/fr/app-assistants.webp" alt="Les assistants IA dans les réglages" width="1600" height="1151" loading="lazy" decoding="async" data-revel-on="click zoom:zoom:gallery:caption+count:0b0b0c@92 self"><figcaption>Réglages de Revel › Assistants IA.</figcaption></figure>
<h2 id="connect-an-assistant">Connecter un assistant</h2>
<ol><li>Réglages de Revel › <strong>Assistants IA</strong> : activez le <strong>Serveur local</strong> (il ne répond qu'à cet ordinateur, avec une clé d'accès).</li><li>Dans <strong>Brancher un assistant</strong>, choisissez le vôtre (Claude Desktop, Claude Code, ChatGPT · Codex, LM Studio, Open WebUI) et suivez la ligne dessous : elle dit où coller la configuration affichée.</li><li>Redémarrez l'assistant et demandez-lui de travailler sur le site ouvert (« ajoute une section FAQ à l'accueil »).</li></ol>
<p>L'éditeur suit en direct ; chaque action s'affiche dans <strong>Dernières actions</strong> et s'annule avec <kbd>Ctrl</kbd>+<kbd>Z</kbd>.</p>
<h2 id="change-the-access-key">Changer la clé d'accès</h2>
<p><strong>Renouveler</strong> donne une nouvelle clé ; l'ancienne ne marche plus (collez la nouvelle dans Open WebUI).</p>
<aside class="manual-note"><p class="manual-note-title">Note</p><p>La connexion reste sur votre ordinateur. Ce que l'assistant envoie à son propre fournisseur relève de ce fournisseur.</p></aside>
