---
layout: "app--manual-cleis"
app: "cleis"
title: "Sécurité"
slug: "cleis-manual-security"
topic: "security"
app_name: "Cleis"
app_link: "/cleis/"
home: "/cleis/manual/"
chapter: "Synchro et équipes"
chapter_start: false
summary: ""
cover: ""
lead: "Comment Cleis protège vos données, et les réglages qui le gardent sûr."
seo:
  title: "Sécurité — Manuel de Cleis"
  description: "Comment Cleis protège vos données, et les réglages qui le gardent sûr."
sections:
  - id: "what-protects-your-data"
    title: "Ce qui protège vos données"
  - id: "change-the-master-password"
    title: "Changer le mot de passe maître"
  - id: "make-a-new-recovery-key"
    title: "Faire une nouvelle clé de récupération"
  - id: "ask-for-a-code-when-cleis-opens"
    title: "Demander un code à l'ouverture"
  - id: "lock-cleis"
    title: "Verrouiller Cleis"
related:
  - "cleis-manual-first-vault"
  - "cleis-manual-organizations"
---
<figure class="manual-shot"><img src="/media/manual/cleis/fr/settings.webp" alt="Les réglages de Cleis" width="1440" height="900" loading="lazy" decoding="async" data-revel-on="click zoom:zoom:gallery:caption+count:0b0b0c@92 self"><figcaption>Réglages : Mon compte, puis chaque organisation.</figcaption></figure>
<h2 id="what-protects-your-data">Ce qui protège vos données</h2>
<ul><li>Chiffrement de bout en bout par défaut : le coffre est scellé avec des clés tirées de votre mot de passe maître (Argon2id, AES-256-GCM).</li><li>Aucune cryptographie maison : des crates Rust auditées, testées avec des vecteurs officiels.</li><li>Certificats épinglés pour vos serveurs et NAS : un certificat changé arrête la synchro.</li></ul>
<h2 id="change-the-master-password">Changer le mot de passe maître</h2>
<p><strong>Réglages</strong> › <strong>Sécurité</strong> › <strong>Changer le mot de passe</strong>.</p>
<h2 id="make-a-new-recovery-key">Faire une nouvelle clé de récupération</h2>
<p><strong>Réglages</strong> › <strong>Sécurité</strong> › <strong>Clé de récupération</strong> › <strong>Nouvelle clé</strong> (l'ancienne ne marche plus), puis enregistrez à nouveau le <strong>Kit d'urgence</strong>.</p>
<h2 id="ask-for-a-code-when-cleis-opens">Demander un code à l'ouverture</h2>
<p><strong>Réglages</strong> › <strong>Sécurité</strong> › <strong>Double authentification</strong> (<strong>2FA à l'ouverture de Cleis</strong>) : scannez avec une appli d'authentification, puis tapez son code.</p>
<h2 id="lock-cleis">Verrouiller Cleis</h2>
<p><kbd>Ctrl</kbd>+<kbd>L</kbd> ou le cadenas en haut à gauche. <strong>Après inactivité</strong> et <strong>Ce qui se verrouille</strong> (tout Cleis ou certains onglets) sont dans <strong>Réglages</strong> › <strong>Sécurité</strong>.</p>
