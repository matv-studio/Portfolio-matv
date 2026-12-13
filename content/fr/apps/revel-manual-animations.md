---
layout: "app--manual-revel"
app: "revel"
title: "Animations"
slug: "revel-manual-animations"
topic: "animations"
app_name: "Revel"
app_link: "/revel/"
home: "/revel/manual/"
chapter: "Mouvement"
chapter_start: true
summary: "Animations, effets au défilement, glisser et actions."
cover: "/media/manual/revel/fr/effects.webp"
lead: "Faire apparaître des éléments, réagir au pointeur, tourner en boucle ou animer leurs lettres."
seo:
  title: "Animations — Manuel de Revel"
  description: "Faire apparaître des éléments, réagir au pointeur, tourner en boucle ou animer leurs lettres."
sections:
  - id: "make-an-element-appear"
    title: "Faire apparaître un élément"
  - id: "animate-the-letters-of-a-heading"
    title: "Animer les lettres d'un titre"
  - id: "react-to-hover-or-press"
    title: "Réagir au survol ou à l'appui"
  - id: "loop-an-animation"
    title: "Faire tourner une animation en boucle"
  - id: "animate-when-a-tab-or-filter-becomes-active"
    title: "Animer quand un onglet ou un filtre devient actif"
  - id: "change-the-curve"
    title: "Changer la courbe"
  - id: "remove-an-animation"
    title: "Retirer une animation"
related:
  - "revel-manual-scroll-drag"
  - "revel-manual-interactions"
  - "revel-manual-screens-states"
---
<figure class="manual-shot manual-shot--panel"><img src="/media/manual/revel/fr/effects.webp" alt="Le panneau Effets" width="590" height="880" loading="lazy" decoding="async" data-revel-on="click zoom:zoom:gallery:caption+count:0b0b0c@92 self"><figcaption>Effets : une ligne par moment (Apparition, Texte, Survol, Appui, Boucle, Défilement, Devient actif), puis Glisser et Actions.</figcaption></figure>
<h2 id="make-an-element-appear">Faire apparaître un élément</h2>
<ol><li>Sélectionnez l'élément et ouvrez <strong>Effets</strong> (à droite).</li><li>Sous <strong>Apparition</strong>, cliquez sur une animation : <strong>Fondu</strong>, <strong>Monter</strong>, <strong>De gauche</strong>, <strong>Zoom avant</strong>, <strong>Flou</strong>, <strong>Dévoiler</strong>…</li><li><strong>Déclencheur</strong> : <strong>À l'écran</strong> (quand il arrive à l'écran) ou <strong>Chargement</strong>.</li><li>Réglez <strong>Durée</strong>, <strong>Délai</strong> et <strong>Distance</strong> ; ▶ (<strong>Aperçu dans le canevas</strong>) la rejoue.</li></ol>
<p>Sur un bloc, <strong>Décalage</strong> anime ses enfants l'un après l'autre (cartes d'une grille). <strong>Rejouer</strong> la rejoue chaque fois qu'il revient à l'écran.</p>
<figure class="manual-shot manual-shot--panel"><img src="/media/manual/revel/fr/fx-headline.webp" alt="Une animation d&#x27;apparition sur un titre" width="590" height="880" loading="lazy" decoding="async" data-revel-on="click zoom:zoom:gallery:caption+count:0b0b0c@92 self"><figcaption>Effets › Apparition avec son minutage.</figcaption></figure>
<h2 id="animate-the-letters-of-a-heading">Animer les lettres d'un titre</h2>
<ol><li>Sélectionnez le titre, <strong>Effets</strong> › <strong>Texte</strong>, puis <strong>Fondu</strong>, <strong>Monter</strong>, <strong>Frappe</strong>, <strong>Palettes</strong>…</li><li><strong>Découpe</strong> : <strong>Lettres</strong>, <strong>Mots</strong> ou <strong>Lignes</strong> ; <strong>Décalage</strong> règle le temps entre deux morceaux.</li></ol>
<h2 id="react-to-hover-or-press">Réagir au survol ou à l'appui</h2>
<p><strong>Survol</strong> : <strong>Grossir</strong>, <strong>Soulever</strong>, <strong>Ombre</strong>, <strong>Incliner</strong>, <strong>Souligner</strong>, <strong>Suivre</strong> (suit le pointeur)… ; <strong>Appui</strong> : <strong>Enfoncer</strong>, <strong>Écraser</strong>, <strong>Pousser</strong>. Ils écrivent dans les états Survol et Appui, où vous pouvez les affiner (<a href="/revel/manual/screens-states/">Écrans et états</a>).</p>
<h2 id="loop-an-animation">Faire tourner une animation en boucle</h2>
<p><strong>Boucle</strong> : <strong>Tourner</strong>, <strong>Pulsation</strong>, <strong>Flotter</strong>, <strong>Balancier</strong>, <strong>Rebond</strong>, <strong>Battement</strong>… Elle s'arrête quand l'élément sort de l'écran. <strong>Aller-retour</strong> fait revenir chaque cycle au lieu de recommencer.</p>
<h2 id="animate-when-a-tab-or-filter-becomes-active">Animer quand un onglet ou un filtre devient actif</h2>
<p><strong>Devient actif</strong> : l'animation se joue chaque fois que l'élément, ou l'onglet, le filtre ou l'interrupteur qui le contient, devient actif.</p>
<h2 id="change-the-curve">Changer la courbe</h2>
<p><strong>Courbe</strong> : une courbe prête (Douce, Ralentie…), <strong>Personnalisée</strong> (tirez les deux poignées) ou <strong>Ressort</strong> (<strong>Temps</strong> et <strong>Rebond</strong> ; la durée vient alors du ressort).</p>
<h2 id="remove-an-animation">Retirer une animation</h2>
<p>Cliquez sur le × de la ligne (<strong>Retirer l'animation</strong>).</p>
<aside class="manual-note"><p class="manual-note-title">Note</p><p>Les visiteurs qui demandent moins de mouvement à leur système voient les pages sans animations.</p></aside>
