---
title: "Collections et champs"
slug: "cms"
chapter: "Contenus (CMS)"
chapter_start: true
summary: "Collections, champs, listes et pages des contenus."
cover: "/media/manual/revel/fr/view-cms.webp"
lead: "Des contenus qui ont leur propre page : projets, articles, produits, événements."
seo:
  title: "Collections et champs — Manuel de Revel"
  description: "Des contenus qui ont leur propre page : projets, articles, produits, événements."
sections:
  - id: "create-a-collection"
    title: "Créer une collection"
  - id: "fields"
    title: "Champs"
  - id: "feeds"
    title: "Flux"
  - id: "pages-cms"
    title: "Pages CMS"
related:
  - "lists"
  - "components"
---
<h2 id="create-a-collection">Créer une collection</h2>
<ol><li>Ouvrez <strong>CMS</strong> en haut. Créez une <strong>collection</strong> (Projets, Actualités…) et ses <strong>champs</strong> (titre, date, image, texte riche…).</li><li>Ajoutez des <strong>contenus</strong> : chacun est un fichier Markdown du site, modifiable aussi en ligne avec Pages CMS.</li></ol>
<figure class="manual-shot"><img src="/media/manual/revel/fr/view-cms.webp" alt="La vue CMS : la collection Pieces et ses dix contenus en tableau" width="1600" height="560" loading="lazy" decoding="async" data-revel-on="click zoom:zoom:gallery:caption+count:0b0b0c@92 self"><figcaption>La vue CMS. <strong>Champs</strong>, <strong>Flux</strong>, <strong>Modèle des pages</strong> et <strong>Nouveau contenu</strong> sont au-dessus du tableau.</figcaption></figure>
<h2 id="fields">Champs</h2>
<p>Texte, texte riche, nombre, date, image, fichier, oui/non, liste, référence à une autre collection, et <strong>Couleur</strong> (pastille ou code hexadécimal), <strong>Lien</strong> (adresse, texte, nouvel onglet) et <strong>Galerie</strong> (plusieurs images), tous écrits sous une forme que Pages CMS lit aussi. <strong>Code</strong>, <strong>Groupe de champs</strong> et <strong>Blocs</strong> sont sous <strong>Avancé</strong> dans le menu d'ajout d'un champ.</p>
<figure class="manual-shot"><img src="/media/manual/revel/fr/cms-fields.webp" alt="Les champs de la collection Pieces" width="1600" height="560" loading="lazy" decoding="async" data-revel-on="click zoom:zoom:gallery:caption+count:0b0b0c@92 self"><figcaption>Les champs d'une collection : glissez pour les ranger, cliquez pour les renommer ou les changer.</figcaption></figure>
<h2 id="feeds">Flux</h2>
<p><strong>Flux</strong> relie une collection à un flux RSS ou Atom : ses articles arrivent comme contenus, et sont repris quand vous le demandez.</p>
<h2 id="pages-cms">Pages CMS</h2>
<p>Revel tient à jour un fichier <code>.pages.yml</code> d'après vos collections. Avec le site sur GitHub, <a href="https://pagescms.org" target="_blank" rel="noopener">Pages CMS</a> permet de modifier les contenus depuis un navigateur, sans Revel ; la synchronisation suivante ramène leurs modifications.</p>
