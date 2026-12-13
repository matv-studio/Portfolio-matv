---
layout: "app--manual-revel"
app: "revel"
title: "Défilement et glisser"
slug: "revel-manual-scroll-drag"
topic: "scroll-drag"
app_name: "Revel"
app_link: "/revel/"
home: "/revel/manual/"
chapter: "Mouvement"
chapter_start: false
summary: ""
cover: ""
lead: "Effets qui suivent le défilement, éléments à glisser, transitions entre pages et défilement doux."
seo:
  title: "Défilement et glisser — Manuel de Revel"
  description: "Effets qui suivent le défilement, éléments à glisser, transitions entre pages et défilement doux."
sections:
  - id: "add-a-scroll-effect"
    title: "Ajouter un effet au défilement"
  - id: "make-your-own-scroll-effect"
    title: "Faire votre propre effet au défilement"
  - id: "let-visitors-drag-an-element"
    title: "Laisser les visiteurs glisser un élément"
  - id: "animate-going-from-one-page-to-another"
    title: "Animer le passage d'une page à l'autre"
  - id: "smooth-the-mouse-wheel"
    title: "Adoucir la molette"
  - id: "show-reading-progress"
    title: "Montrer la progression de lecture"
related:
  - "revel-manual-animations"
  - "revel-manual-interactive"
  - "revel-manual-interactions"
---
<h2 id="add-a-scroll-effect">Ajouter un effet au défilement</h2>
<ol><li>Sélectionnez l'élément, <strong>Effets</strong> › <strong>Défilement</strong>.</li><li>Choisissez <strong>Parallaxe</strong>, <strong>Fondu</strong>, <strong>Zoom avant</strong>, <strong>Rotation</strong>, <strong>Glissement</strong> ou <strong>Sortie</strong>.</li></ol>
<figure class="manual-shot manual-shot--panel"><img src="/media/manual/revel/fr/fx-scroll.webp" alt="Réglages du défilement personnalisé" width="590" height="1520" loading="lazy" decoding="async" data-revel-on="click zoom:zoom:gallery:caption+count:0b0b0c@92 self"><figcaption>Effets › Défilement › Personnalisé.</figcaption></figure>
<h2 id="make-your-own-scroll-effect">Faire votre propre effet au défilement</h2>
<ol><li><strong>Effets</strong> › <strong>Défilement</strong> › <strong>Personnalisé</strong>.</li><li><strong>Ajouter une propriété</strong> (Opacité, Échelle, Déplacer X, Déplacer Y, Rotation, Flou), puis ses valeurs <strong>Départ</strong> et <strong>Arrivée</strong>. X et Y prennent des pixels ou un pourcentage de l'élément (tapez <code>-75%</code>).</li><li><strong>Suit</strong> : le <strong>Calque</strong>, sa <strong>Section</strong> ou toute la <strong>Page</strong> ; <strong>Début</strong> et <strong>Fin</strong> disent quand.</li><li><strong>Lissage</strong> adoucit un défilement rapide ; <strong>Vitesse</strong> sous 100 % le déplace moins vite que la page (profondeur).</li></ol>
<h2 id="let-visitors-drag-an-element">Laisser les visiteurs glisser un élément</h2>
<ol><li>Sélectionnez-le, <strong>Effets</strong> › <strong>Glisser</strong>.</li><li><strong>Direction</strong> (Libre, Horizontale, Verticale) et <strong>Reste dans</strong> (N'importe où, Son conteneur, Sa section, La page).</li><li><strong>Bord élastique</strong>, <strong>Élan</strong>, <strong>Collisions</strong> et <strong>Revient au lâcher</strong> à votre goût.</li></ol>
<p>Dans une <a href="/revel/manual/interactive/">Zone de glisser</a>, les valeurs de la zone sont en orange ; ce que vous changez sur un élément ne vaut que pour lui.</p>
<h2 id="animate-going-from-one-page-to-another">Animer le passage d'une page à l'autre</h2>
<p><strong>Paramètres</strong> › <strong>Général</strong> › <strong>Transition entre pages</strong> : Fondu, Glissement, Poussée, Zoom, Flou, Volet, Rideau…</p>
<h2 id="smooth-the-mouse-wheel">Adoucir la molette</h2>
<p><strong>Paramètres</strong> › <strong>Général</strong> › <strong>Défilement doux</strong> : la page glisse jusqu'à sa destination au lieu de sauter d'un cran.</p>
<h2 id="show-reading-progress">Montrer la progression de lecture</h2>
<p><strong>Insérer</strong> › <strong>Navigation</strong> › <strong>Barre de progression</strong> : <strong>Suit</strong> la <strong>Page</strong> ou la <strong>Colonne</strong> qui la contient. Son remplissage prend la couleur du texte.</p>
