---
layout: "app--manual-revel"
app: "revel"
title: "Le panneau Styles"
slug: "revel-manual-styles-panel"
topic: "styles-panel"
app_name: "Revel"
app_link: "/revel/"
home: "/revel/manual/"
chapter: "Apparence"
chapter_start: true
summary: "Styles, écrans et états, styles de texte, couleurs et polices."
cover: "/media/manual/revel/fr/styles.webp"
lead: "Régler disposition, espacements, taille, couleurs et effets de chaque élément."
seo:
  title: "Le panneau Styles — Manuel de Revel"
  description: "Régler disposition, espacements, taille, couleurs et effets de chaque élément."
sections:
  - id: "change-a-value"
    title: "Changer une valeur"
  - id: "read-where-a-value-comes-from"
    title: "Savoir d'où vient une valeur"
  - id: "place-elements-side-by-side-or-in-a-column"
    title: "Placer des éléments côte à côte ou en colonne"
  - id: "make-a-grid"
    title: "Faire une grille"
  - id: "set-spacing"
    title: "Régler les espacements"
  - id: "set-the-size"
    title: "Régler la taille"
  - id: "keep-a-header-at-the-top-while-scrolling"
    title: "Garder un en-tête en haut pendant le défilement"
  - id: "add-a-background-image-or-gradient"
    title: "Ajouter une image ou un dégradé de fond"
  - id: "round-corners-add-a-border-or-a-shadow"
    title: "Arrondir les coins, ajouter bordure ou ombre"
  - id: "other-effects"
    title: "Autres effets"
  - id: "advanced-settings"
    title: "Paramètres avancés"
related:
  - "revel-manual-screens-states"
  - "revel-manual-text-styles"
  - "revel-manual-colors-fonts"
---
<figure class="manual-shot manual-shot--panel"><img src="/media/manual/revel/fr/styles.webp" alt="Le panneau Styles avec un titre sélectionné" width="590" height="1280" loading="lazy" decoding="async" data-revel-on="click zoom:zoom:gallery:caption+count:0b0b0c@92 self"><figcaption>Styles : les réglages propres de l'élément en haut, puis Disposition, Espacement, Taille, Position, Texte, Fond, Bordure et Effets.</figcaption></figure>
<h2 id="change-a-value">Changer une valeur</h2>
<ul><li>Sélectionnez l'élément, puis cliquez sur un champ de <strong>Styles</strong> et tapez la valeur.</li><li>Glissez un libellé à gauche ou à droite pour changer son nombre (<kbd>Maj</kbd> : ×10, <kbd>Alt</kbd> : ×0,1).</li><li><kbd>Alt</kbd>+clic sur un libellé remet la valeur à zéro.</li><li>Tapez une unité après le nombre (<code>%</code>, <code>vw</code>, <code>em</code>…) ou choisissez-la dans le menu des unités ; <strong>Fluide</strong> fait grandir une valeur avec l'écran entre un minimum et un maximum.</li></ul>
<h2 id="read-where-a-value-comes-from">Savoir d'où vient une valeur</h2>
<table><thead><tr><th>Libellé</th><th>Signifie</th></tr></thead><tbody><tr><td>Bleu</td><td>Réglé sur ce calque, sur cet écran.</td></tr><tr><td>Orange</td><td>Hérité d'un écran plus large ou de l'état normal.</td></tr><tr><td>Violet</td><td>Vient du style de texte du calque.</td></tr></tbody></table>
<p>Cliquez sur un libellé coloré pour voir où la valeur est réglée, ou pour la retirer.</p>
<h2 id="place-elements-side-by-side-or-in-a-column">Placer des éléments côte à côte ou en colonne</h2>
<ol><li>Sélectionnez le bloc qui les contient.</li><li><strong>Disposition</strong> › <strong>Affichage</strong> › <strong>Pile</strong>, puis <strong>Direction</strong> : <strong>Horizontale</strong> ou <strong>Verticale</strong>.</li><li>Cliquez sur une case du carré d'alignement pour les aligner ; double-cliquez pour <strong>Espacés (entre)</strong>.</li><li>Réglez l'<strong>Écart</strong> entre eux ; activez <strong>À la ligne</strong> pour qu'ils passent à la ligne quand la place manque.</li></ol>
<h2 id="make-a-grid">Faire une grille</h2>
<ol><li>Sélectionnez le bloc, <strong>Disposition</strong> › <strong>Affichage</strong> › <strong>Grille</strong>.</li><li>Réglez le nombre de <strong>Colonnes</strong> et de <strong>Lignes</strong>. Le bouton clé (<strong>Largeur de chaque colonne</strong>) propose <strong>Égales</strong>, <strong>Sur mesure</strong> (une largeur par colonne) ou <strong>Auto</strong> (autant qu'il en tient, avec une largeur minimale).</li><li>Réglez les écarts entre lignes et colonnes.</li><li>Pour qu'un élément occupe plusieurs cases, sélectionnez-le et réglez <strong>Cases</strong> (<strong>Colonnes occupées</strong>, <strong>Lignes occupées</strong>).</li></ol>
<p><strong>Maçonnerie</strong> empile des éléments de hauteurs différentes en colonnes, sans trous, comme un mur de photos.</p>
<h2 id="set-spacing">Régler les espacements</h2>
<p>Dans <strong>Espacement</strong>, l'anneau extérieur est la <strong>Marge</strong>, l'intérieur le <strong>Retrait</strong>. Glissez un côté pour le changer (<kbd>Alt</kbd> : le côté opposé aussi, <kbd>Maj</kbd> : les quatre côtés) ou cliquez pour taper.</p>
<h2 id="set-the-size">Régler la taille</h2>
<ul><li><strong>Largeur</strong> et <strong>Hauteur</strong> : <strong>Auto</strong>, un nombre, un pourcentage du parent, ou <strong>Contenu</strong> (selon le contenu).</li><li><strong>Largeur max</strong> garde une colonne de texte lisible sur grand écran (par exemple <code>720px</code>).</li><li><strong>Proportions</strong> garde une forme (Carré, Large 16:9…) ; <strong>Ajustement</strong> règle comment une image la remplit.</li></ul>
<h2 id="keep-a-header-at-the-top-while-scrolling">Garder un en-tête en haut pendant le défilement</h2>
<ol><li>Sélectionnez l'en-tête, <strong>Position</strong> › <strong>Type</strong> › <strong>Collante</strong>.</li><li>Réglez le <strong>Décalage</strong> du haut à <code>0</code>.</li></ol>
<p><strong>Absolue</strong> place un élément par-dessus son parent : choisissez un <strong>Préréglage</strong> (Tout le parent, Coin haut droit…). <strong>Fixe</strong> le garde à l'écran (un bouton « haut de page »).</p>
<h2 id="add-a-background-image-or-gradient">Ajouter une image ou un dégradé de fond</h2>
<ol><li><strong>Fond</strong> › <strong>Ajouter une image ou un dégradé</strong>.</li><li>Choisissez <strong>Image</strong>, <strong>Dégradé linéaire</strong> ou <strong>Dégradé radial</strong>.</li><li>Pour un dégradé, cliquez sur la barre pour ajouter une couleur, glissez les couleurs pour les déplacer, tournez l'angle.</li></ol>
<h2 id="round-corners-add-a-border-or-a-shadow">Arrondir les coins, ajouter bordure ou ombre</h2>
<ul><li><strong>Bordure</strong> › <strong>Arrondi</strong> ; <strong>Angles indépendants</strong> pour chaque coin.</li><li><strong>Bordure</strong> : <strong>Épaisseur</strong>, <strong>Style du trait</strong> et <strong>Couleur</strong> ; <strong>Côtés</strong> pour un seul côté.</li><li><strong>Effets</strong> › <strong>Ombres</strong> › <strong>Ajouter une ombre</strong> : décalages, <strong>Flou</strong>, <strong>Étendue</strong> et couleur.</li></ul>
<h2 id="other-effects">Autres effets</h2>
<ul><li><strong>Opacité</strong>, <strong>Mélange</strong> (Produit, Superposition…), <strong>Filtres</strong> (flou, niveaux de gris…) et <strong>Filtres de l'arrière-plan</strong> (verre dépoli derrière l'élément).</li><li><strong>Transformations</strong> : déplacer, tourner, agrandir ou incliner. <strong>Transitions</strong> animent un changement entre états (survol).</li><li><strong>Découpe</strong> : un cercle, un triangle, un bas en biais, ou votre propre polygone.</li></ul>
<h2 id="advanced-settings">Paramètres avancés</h2>
<p>En bas de Styles : la <strong>Balise</strong> (h1, section, nav…), l'<strong>Identifiant (id)</strong> utilisé par les liens vers une section, les <strong>Autres attributs</strong> et le <strong>Code CSS (avancé)</strong> pour une propriété que le panneau ne montre pas.</p>
