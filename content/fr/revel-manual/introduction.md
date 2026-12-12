---
title: "Introduction"
slug: "introduction"
chapter: "Prise en main"
chapter_start: true
summary: "Ce qu'est Revel, l'installer, et un premier site en dix minutes."
cover: "/media/manual/revel/fr/editor.webp"
lead: "Ce qu'est Revel, de quoi est fait un site Revel, et les quatre étapes du travail."
seo:
  title: "Introduction — Manuel de Revel"
  description: "Ce qu'est Revel, de quoi est fait un site Revel, et les quatre étapes du travail."
sections:
  - id: "what-revel-is"
    title: "Ce qu'est Revel"
  - id: "a-site-is-a-folder"
    title: "Un site est un dossier"
  - id: "the-four-steps"
    title: "Les quatre étapes"
related:
  - "install"
  - "first-site"
  - "editor"
---
<h2 id="what-revel-is">Ce qu'est Revel</h2>
<p>Revel modifie un site sur la page elle-même : calques, styles, tailles d'écran, composants et CMS, comme Webflow, Framer ou Figma. Vous n'écrivez jamais de code, et rien ne vous le cache non plus : ce que montre l'éditeur est la page telle qu'elle sera publiée.</p>
<figure class="manual-shot"><img src="/media/manual/revel/fr/editor.webp" alt="L&#x27;éditeur de Revel sur Eyecandy Demo : pages et calques à gauche, la page au centre, les styles du titre choisi à droite" width="1600" height="1000" loading="lazy" decoding="async" data-revel-on="click zoom:zoom:gallery:caption+count:0b0b0c@92 self"><figcaption>L'éditeur sur Eyecandy Demo, le site que Revel installe au premier lancement.</figcaption></figure>
<h2 id="a-site-is-a-folder">Un site est un dossier</h2>
<p>Un site Revel vit dans un dossier que vous choisissez. Il contient <code>site.revel.json</code> (pages, styles, composants et réglages), un dossier <code>content</code> (un fichier Markdown par contenu du CMS, lisible par Pages CMS) et un dossier <code>media</code>. La publication en fait du HTML, du CSS et quelques petits scripts, qui fonctionnent sans Revel.</p>
<ul><li>Ni compte ni abonnement : vos sites restent sur votre ordinateur.</li><li>Copiez le dossier pour le sauvegarder ou le déplacer ; rouvrez-le avec <strong>Ouvrir un site</strong>.</li><li>Versions et travail à plusieurs reposent sur Git, sans vous demander de l'apprendre.</li></ul>
<h2 id="the-four-steps">Les quatre étapes</h2>
<ol><li><strong>Créer ou reprendre un site</strong> : depuis un modèle, une page vide ou un import (dossier, lien, Git, Figma, WordPress). Voir <a href="/revel/manual/home-screen/">Accueil</a> et <a href="/revel/manual/import/">Importer un site</a>.</li><li><strong>Construire et styler</strong> : insérez des éléments, rangez les calques, réglez leur apparence par écran. Voir <a href="/revel/manual/insert/">Insérer des éléments</a> et <a href="/revel/manual/styles-panel/">Le panneau Styles</a>.</li><li><strong>Lui donner vie</strong> : animations, effets au défilement, interactions, contenus du CMS, langues.</li><li><strong>Publier</strong> : aperçu, puis envoi chez votre hébergeur en un clic. Voir <a href="/revel/manual/publish/">Publier</a>.</li></ol>
<aside class="manual-note"><p class="manual-note-title">Astuce</p><p>Chaque réglage s'explique dans une info-bulle : survolez un libellé pour lire ce qu'il fait.</p></aside>
