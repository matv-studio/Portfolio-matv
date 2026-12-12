---
title: "Interactions et surimpressions"
slug: "interactions"
chapter: "Mouvement"
chapter_start: false
summary: ""
cover: ""
lead: "Un appui, un survol ou le défilement agit sur un élément : menus, fenêtres, info-bulles, bandeaux."
seo:
  title: "Interactions et surimpressions — Manuel de Revel"
  description: "Un appui, un survol ou le défilement agit sur un élément : menus, fenêtres, info-bulles, bandeaux."
sections:
  - id: "overlays"
    title: "Surimpressions"
  - id: "targets"
    title: "Cibles"
  - id: "following-the-page"
    title: "Suivre la page"
related:
  - "animations"
  - "components"
---
<p><strong>Effets › Actions</strong> relie un déclencheur (appui, survol, défilement au-delà d'un point) à une action sur un élément : ouvrir un menu, rendre l'en-tête opaque, fermer un bandeau, lire une vidéo, copier l'adresse de la page.</p>
<figure class="manual-shot manual-shot--panel"><img src="/media/manual/revel/fr/fx-actions.webp" alt="Actions du bouton Menu : À l&#x27;appui, Ouvrir en surimpression, position, fond, animation, fermeture, cible Menu overlay" width="590" height="1520" loading="lazy" decoding="async" data-revel-on="click zoom:zoom:gallery:caption+count:0b0b0c@92 self"><figcaption>Le bouton Menu d'Eyecandy Demo ouvre son menu en surimpression.</figcaption></figure>
<h2 id="overlays">Surimpressions</h2>
<p><strong>Ouvrir en surimpression</strong> ouvre l'élément choisi au-dessus de la page, au centre (fenêtre, formulaire) ou à côté de ce qu'on appuie (menu, info-bulle), avec un fond et une animation. Il se ferme par <kbd>Échap</kbd>, un clic à côté ou un bouton réglé sur <strong>Fermer la surimpression</strong>. <strong>Texte une fois ouvert</strong> et <strong>Icône une fois ouvert</strong> changent le bouton tant que la surimpression est ouverte (Menu → Fermer, ☰ → ✕).</p>
<h2 id="targets">Cibles</h2>
<p>Une action peut viser l'élément lui-même, un autre élément, ou <strong>l'élément d'une classe qui contient</strong> celui qu'on appuie : chaque carte d'une liste s'ouvre alors seule.</p>
<h2 id="following-the-page">Suivre la page</h2>
<ul><li><strong>Copier l'adresse de la page</strong> : <strong>Texte copié</strong> (« Lien copié ») remplace un instant le texte du bouton.</li><li><strong>Suit la section affichée</strong> (un élément qui contient des liens vers des sections de la page) : le lien de la section en cours de lecture prend l'état « Actif ». La liste « Sur cette page » de ce manuel marche ainsi.</li></ul>
