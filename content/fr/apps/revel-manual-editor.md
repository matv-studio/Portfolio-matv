---
layout: "app--manual-revel"
app: "revel"
title: "L'éditeur"
slug: "revel-manual-editor"
topic: "editor"
app_name: "Revel"
app_link: "/revel/"
home: "/revel/manual/"
chapter: "Prise en main"
chapter_start: false
summary: ""
cover: ""
lead: "Se repérer, sélectionner, se déplacer dans la page et ranger les panneaux."
seo:
  title: "L'éditeur — Manuel de Revel"
  description: "Se repérer, sélectionner, se déplacer dans la page et ranger les panneaux."
sections:
  - id: "find-your-way"
    title: "Se repérer"
  - id: "select-elements"
    title: "Sélectionner des éléments"
  - id: "zoom-and-move-around"
    title: "Zoomer et se déplacer"
  - id: "arrange-the-panels"
    title: "Ranger les panneaux"
  - id: "show-rulers-and-column-guides"
    title: "Afficher règles et guides de colonnes"
  - id: "undo-a-change"
    title: "Annuler un changement"
related:
  - "revel-manual-shortcuts"
  - "revel-manual-layers"
  - "revel-manual-insert"
---
<figure class="manual-shot"><img src="/media/manual/revel/fr/editor2.webp" alt="L&#x27;éditeur avec un titre sélectionné" width="1600" height="1000" loading="lazy" decoding="async" data-revel-on="click zoom:zoom:gallery:caption+count:0b0b0c@92 self"><figcaption>À gauche : Pages, ressources, Calques et Insérer. Au centre : le canevas. À droite : Styles et Effets.</figcaption></figure>
<h2 id="find-your-way">Se repérer</h2>
<ul><li><strong>Barre du haut</strong> : les vues <strong>Éditeur</strong>, <strong>CMS</strong>, <strong>Localisation</strong>, <strong>Plan du site</strong> et <strong>Paramètres</strong> ; puis <strong>Aperçu</strong>, <strong>Publier</strong>, et l'engrenage des <strong>Réglages de Revel</strong>.</li><li><strong>Barre de l'éditeur</strong> (au-dessus de la page) : les écrans, <strong>Tous les écrans</strong>, <strong>Aperçu en mode sombre</strong>, zoom, annuler et rétablir, et <strong>?</strong> (aide).</li><li><strong>À gauche</strong> : <strong>Pages</strong>, puis <strong>Ressources</strong> (composants, médias, styles de texte et couleurs), <strong>Calques</strong> et <strong>Insérer</strong>.</li><li><strong>À droite</strong> : <strong>Styles</strong> (l'apparence de la sélection) et <strong>Effets</strong> (animations et actions).</li></ul>
<h2 id="select-elements">Sélectionner des éléments</h2>
<ul><li>Cliquez sur un élément de la page. <kbd>Maj</kbd>+clic en ajoute un autre à la sélection.</li><li><kbd>Maj</kbd>+<kbd>Entrée</kbd> sélectionne le parent, <kbd>Entrée</kbd> le premier enfant, <kbd>Tab</kbd> et <kbd>Maj</kbd>+<kbd>Tab</kbd> l'élément suivant et précédent.</li><li>Le chemin en bas (Contenu principal › Section › Cadre…) montre où se trouve la sélection : cliquez sur une étape pour la sélectionner.</li><li><kbd>Échap</kbd> désélectionne.</li></ul>
<h2 id="zoom-and-move-around">Zoomer et se déplacer</h2>
<ul><li><kbd>Alt</kbd>+molette zoome ; <kbd>Maj</kbd>+<kbd>1</kbd> ajuste la page, <kbd>Maj</kbd>+<kbd>0</kbd> l'affiche à 100 %, <kbd>Maj</kbd>+<kbd>2</kbd> zoome sur la sélection.</li><li>Maintenez <kbd>Espace</kbd> et glissez pour déplacer la vue.</li><li><strong>Canevas libre</strong> permet de déplacer, zoomer et régler largeur et hauteur du cadre en tirant ses bords.</li><li><strong>Tous les écrans</strong> montre chaque écran côte à côte ; cliquez dans l'un pour y travailler.</li></ul>
<h2 id="arrange-the-panels">Ranger les panneaux</h2>
<ul><li>Glissez un onglet de panneau vers l'autre colonne, ou sur le canevas pour en faire une fenêtre. <strong>Ancrer</strong> le remet en place.</li><li>Tirez le bord d'une colonne pour l'élargir ; double-cliquez sur le bord pour la largeur par défaut.</li><li><kbd>Ctrl</kbd>+<kbd>\</kbd> masque tous les panneaux pour voir la page seule ; encore une fois pour les montrer.</li><li>Options du panneau › <strong>Disposition par défaut</strong> rétablit la disposition d'origine.</li></ul>
<h2 id="show-rulers-and-column-guides">Afficher règles et guides de colonnes</h2>
<p><kbd>Ctrl</kbd>+<kbd>R</kbd> affiche les <strong>Règles</strong>. <strong>Guides de colonnes</strong> dessine votre grille sur la page : nombre de <strong>Colonnes</strong>, <strong>Gouttière</strong>, <strong>Marges</strong> et <strong>Largeur max</strong>.</p>
<h2 id="undo-a-change">Annuler un changement</h2>
<p><kbd>Ctrl</kbd>+<kbd>Z</kbd> annule, <kbd>Ctrl</kbd>+<kbd>Maj</kbd>+<kbd>Z</kbd> rétablit. Revel enregistre chaque changement de lui-même ; pour revenir plus loin dans le temps, utilisez les <a href="/revel/manual/versions/">versions</a>.</p>
