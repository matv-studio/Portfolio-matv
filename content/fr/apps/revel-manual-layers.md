---
layout: "app--manual-revel"
app: "revel"
title: "Calques"
slug: "revel-manual-layers"
topic: "layers"
app_name: "Revel"
app_link: "/revel/"
home: "/revel/manual/"
chapter: "Construire les pages"
chapter_start: false
summary: ""
cover: ""
lead: "Sélectionner, renommer, réordonner, masquer et retrouver les éléments d'une page."
seo:
  title: "Calques — Manuel de Revel"
  description: "Sélectionner, renommer, réordonner, masquer et retrouver les éléments d'une page."
sections:
  - id: "read-the-tree"
    title: "Lire l'arbre"
  - id: "select-and-find"
    title: "Sélectionner et retrouver"
  - id: "rename-a-layer"
    title: "Renommer un calque"
  - id: "reorder-and-nest"
    title: "Réordonner et imbriquer"
  - id: "hide-a-layer"
    title: "Masquer un calque"
  - id: "change-a-tools-parts-one-by-one"
    title: "Changer les parties d'un outil une à une"
related:
  - "revel-manual-insert"
  - "revel-manual-editor"
  - "revel-manual-components"
---
<figure class="manual-shot manual-shot--panel"><img src="/media/manual/revel/fr/layers.webp" alt="Le panneau Calques" width="644" height="1176" loading="lazy" decoding="async" data-revel-on="click zoom:zoom:gallery:caption+count:0b0b0c@92 self"><figcaption>Calques : l'arbre de la page, avec la sorte, le nom et le contenu de chaque élément.</figcaption></figure>
<h2 id="read-the-tree">Lire l'arbre</h2>
<ul><li>Chaque ligne montre la sorte d'élément (Texte, Image, Lien…), son nom, puis son contenu en gris.</li><li>Un éclair : l'élément est animé (<strong>Effets</strong>). Une base de données : il montre un champ du CMS.</li><li><strong>Tout le site</strong> : l'élément appartient à l'en-tête ou au pied de page partagé par toutes les pages.</li><li>Un composant a sa propre couleur ; un outil (diaporama, onglets) tient en une ligne, réglée depuis <strong>Styles</strong>.</li></ul>
<h2 id="select-and-find">Sélectionner et retrouver</h2>
<ul><li>Cliquez sur une ligne pour sélectionner ; <kbd>Maj</kbd>+clic pour plusieurs.</li><li>Tapez dans <strong>Rechercher un calque</strong> pour trouver un élément par son nom ou son texte.</li><li><strong>Tout replier</strong>, <strong>Tout déplier</strong> ou <strong>Structure seulement</strong> pour lire une longue page.</li></ul>
<h2 id="rename-a-layer">Renommer un calque</h2>
<p>Double-cliquez sur son nom, ou clic droit › <strong>Renommer</strong>. Des noms clairs (Accroche, Équipe, Carte tarif) rendent les grandes pages faciles à manier.</p>
<h2 id="reorder-and-nest">Réordonner et imbriquer</h2>
<ul><li>Glissez une ligne au-dessus ou au-dessous d'une autre pour réordonner, dessus pour la mettre dedans.</li><li>Clic droit › <strong>Monter</strong>, <strong>Descendre</strong>, <strong>Envelopper dans un conteneur</strong>, <strong>Sélectionner le parent</strong>.</li></ul>
<h2 id="hide-a-layer">Masquer un calque</h2>
<p>Clic droit › <strong>Masquer</strong> (<kbd>Ctrl</kbd>+<kbd>Maj</kbd>+<kbd>H</kbd>) : l'élément reste dans la page mais n'est pas publié. Pour le masquer sur un seul écran, utilisez <strong>Disposition</strong> › <strong>Masqué</strong> sur cet écran (voir <a href="/revel/manual/screens-states/">Écrans et états</a>).</p>
<h2 id="change-a-tools-parts-one-by-one">Changer les parties d'un outil une à une</h2>
<p>Un diaporama, des onglets ou un défilement se règlent d'un bloc dans <strong>Styles</strong>. Clic droit › <strong>Décomposer</strong> montre ses parties comme des calques ordinaires, pour les changer une à une.</p>
