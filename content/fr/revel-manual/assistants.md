---
title: "Assistants IA"
slug: "assistants"
chapter: "Pour aller plus loin"
chapter_start: true
summary: "Assistants IA, réglages de Revel, questions et réponses."
cover: "/media/manual/revel/fr/app-assistants.webp"
lead: "Laisser Claude, ChatGPT, LM Studio ou Open WebUI modifier votre site, à votre demande."
seo:
  title: "Assistants IA — Manuel de Revel"
  description: "Laisser Claude, ChatGPT, LM Studio ou Open WebUI modifier votre site, à votre demande."
sections:
  - id: "connect-an-assistant"
    title: "Brancher un assistant"
related:
  - "app-settings"
  - "faq"
---
<p>Revel contient un connecteur local (MCP) pour les assistants IA : un assistant peut lire le site, changer textes, styles et attributs, insérer des éléments, remplir le CMS ou vérifier les liens, et l'éditeur suit en direct. Chaque action apparaît dans <strong>Dernières actions</strong>.</p>
<figure class="manual-shot"><img src="/media/manual/revel/fr/app-assistants.webp" alt="Réglages des assistants IA : serveur local, port, clé d&#x27;accès, OpenAPI, et la configuration pour Claude Desktop" width="1600" height="1151" loading="lazy" decoding="async" data-revel-on="click zoom:zoom:gallery:caption+count:0b0b0c@92 self"><figcaption>Réglages › Assistants IA.</figcaption></figure>
<h2 id="connect-an-assistant">Brancher un assistant</h2>
<ol><li>Allumez le <strong>Serveur local</strong> (127.0.0.1 seulement, clé d'accès exigée).</li><li>Dans <strong>Brancher un assistant</strong>, choisissez le vôtre (Claude Desktop, Claude Code, ChatGPT · Codex, LM Studio, Open WebUI) et suivez la ligne en dessous : elle dit où coller la configuration affichée.</li><li>Demandez à l'assistant de travailler sur le site ouvert.</li></ol>
<p>Les outils sans MCP peuvent utiliser la description OpenAPI des mêmes actions (<code>POST /api/&lt;outil&gt;</code>, authentification Bearer avec la clé d'accès). <strong>Renouveler</strong> remplace la clé ; l'ancienne cesse de fonctionner.</p>
<aside class="manual-note"><p class="manual-note-title">Note</p><p>La connexion reste sur votre ordinateur. Ce que l'assistant envoie à son propre fournisseur relève de ce fournisseur.</p></aside>
