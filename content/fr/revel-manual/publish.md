---
title: "Publier votre site"
slug: "publish"
chapter: "Publication"
chapter_start: false
summary: ""
cover: ""
lead: "Ajouter un hébergement une fois, puis publier les pages modifiées en un clic."
seo:
  title: "Publier votre site — Manuel de Revel"
  description: "Ajouter un hébergement une fois, puis publier les pages modifiées en un clic."
sections:
  - id: "add-a-hosting"
    title: "Ajouter un hébergement"
  - id: "publish"
    title: "Publier"
  - id: "github-pages"
    title: "GitHub Pages"
related:
  - "site-settings"
  - "versions"
---
<h2 id="add-a-hosting">Ajouter un hébergement</h2>
<p><strong>Paramètres › Publication</strong> : ajoutez un hébergement. Revel a des guides pour OVHcloud, o2switch, Infomaniak, Hostinger et IONOS, fonctionne avec tout hébergeur SFTP, et publie gratuitement sur GitHub Pages. Mots de passe et jetons vont dans le trousseau de votre système.</p>
<figure class="manual-shot"><img src="/media/manual/revel/fr/set-publish.webp" alt="Réglages de publication : hébergements, exporter le site, enregistrer comme modèle" width="1600" height="1726" loading="lazy" decoding="async" data-revel-on="click zoom:zoom:gallery:caption+count:0b0b0c@92 self"><figcaption>Paramètres › Publication : hébergements, <strong>Exporter le site</strong> dans un dossier, et <strong>Modèle</strong> pour réutiliser le site.</figcaption></figure>
<h2 id="publish">Publier</h2>
<ol><li><strong>Aperçu</strong> ouvre le site tel qu'il sera publié, animations et liens compris.</li><li><strong>Publier</strong>, en haut à droite, liste chaque hébergement avec sa dernière publication ; il n'envoie que les pages modifiées.</li><li>Avant l'envoi, Revel vérifie ce que l'hébergement sait faire (redirections, formulaires, taille des fichiers) et vous prévient.</li></ol>
<p>Une <strong>version de test</strong> peut précéder le site public : donnez à un hébergement l'environnement <strong>Test</strong> et publiez-y d'abord.</p>
<h2 id="github-pages">GitHub Pages</h2>
<p>Sur la branche qui contient les sources du site, le site va dans son dossier <code>docs</code> et les sources restent ; GitHub Pages est réglé pour servir <code>/docs</code>. Votre domaine peut ensuite y mener ; Revel vérifie qu'il sert bien votre site.</p>
<aside class="manual-note"><p class="manual-note-title">Note</p><p>Ce site, et ce manuel, sont faits et publiés avec Revel.</p></aside>
