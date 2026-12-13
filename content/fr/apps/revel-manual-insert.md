---
layout: "app--manual-revel"
app: "revel"
title: "Insérer des éléments"
slug: "revel-manual-insert"
topic: "insert"
app_name: "Revel"
app_link: "/revel/"
home: "/revel/manual/"
chapter: "Construire les pages"
chapter_start: true
summary: "Insérer, calques, texte, médias, formulaires et composants."
cover: "/media/manual/revel/fr/insert.webp"
lead: "Ajouter des éléments et des sections prêtes, puis les déplacer, copier et envelopper."
seo:
  title: "Insérer des éléments — Manuel de Revel"
  description: "Ajouter des éléments et des sections prêtes, puis les déplacer, copier et envelopper."
sections:
  - id: "add-an-element"
    title: "Ajouter un élément"
  - id: "add-a-ready-made-section"
    title: "Ajouter une section prête"
  - id: "move-an-element"
    title: "Déplacer un élément"
  - id: "copy-duplicate-or-delete"
    title: "Copier, dupliquer ou supprimer"
  - id: "group-elements-in-a-block"
    title: "Grouper des éléments dans un bloc"
  - id: "add-your-own-html"
    title: "Ajouter votre propre HTML"
related:
  - "revel-manual-layers"
  - "revel-manual-components"
  - "revel-manual-interactive"
---
<figure class="manual-shot manual-shot--panel"><img src="/media/manual/revel/fr/insert.webp" alt="Le panneau Insérer" width="644" height="1176" loading="lazy" decoding="async" data-revel-on="click zoom:zoom:gallery:caption+count:0b0b0c@92 self"><figcaption>Insérer : les éléments par groupe ; « N de plus » montre les moins courants.</figcaption></figure>
<h2 id="add-an-element">Ajouter un élément</h2>
<ol><li>Sélectionnez l'endroit où il doit aller : une section ou un bloc de la page.</li><li>Ouvrez <strong>Insérer</strong> (à gauche).</li><li>Double-cliquez sur un élément : il va dans la sélection. Ou glissez-le sur la page, à l'endroit exact montré par le trait bleu.</li></ol>
<p>Introuvable ? Tapez dans <strong>Rechercher un élément</strong>, ou cliquez sur <strong>N de plus</strong> sous un groupe. <kbd>Ctrl</kbd>+<kbd>K</kbd> ajoute aussi des éléments par leur nom.</p>
<table><thead><tr><th>Groupe</th><th>Éléments</th></tr></thead><tbody><tr><td>Mise en page</td><td>Section, Pile, Grille</td></tr><tr><td>Texte</td><td>Titre, Texte, Lien, Bouton</td></tr><tr><td>Médias</td><td>Image, Vidéo, Icône, Lottie, Modèle 3D</td></tr><tr><td>Navigation</td><td>Navigation, En-tête, Pied de page, Sélecteur de langue, Sommaire, Barre de progression</td></tr><tr><td>Interactifs</td><td>Diaporama, Défilement, Onglets, Accordéon, Défilement de côté, Zone de glisser, Bandeau cookies, Bouton de thème, Horloge, Toile de pixels</td></tr><tr><td>CMS</td><td>Liste de collection, Champ CMS, Précédent / Suivant, Filtres</td></tr><tr><td>Formulaires</td><td>Formulaire</td></tr><tr><td>Boutique</td><td>Ajouter au panier, Panier, Pastille de panier</td></tr><tr><td>Sections prêtes</td><td>Accroche, Avantages, Texte et image, Appel à l'action, Témoignage, Questions, Coordonnées</td></tr><tr><td>Code</td><td>Code HTML</td></tr></tbody></table>
<h2 id="add-a-ready-made-section">Ajouter une section prête</h2>
<ol><li>Sélectionnez la section après laquelle elle doit venir.</li><li><strong>Insérer</strong> › <strong>Sections prêtes</strong>, puis double-cliquez sur Accroche, Avantages, Questions…</li><li>Remplacez ses textes et images. Ses textes suivent déjà les styles de texte du site (Titre 2, Corps…), elle s'accorde donc au reste du site.</li></ol>
<figure class="manual-shot manual-shot--panel"><img src="/media/manual/revel/fr/insert-sections.webp" alt="Les sections prêtes" width="644" height="1176" loading="lazy" decoding="async" data-revel-on="click zoom:zoom:gallery:caption+count:0b0b0c@92 self"><figcaption>Insérer › Sections prêtes.</figcaption></figure>
<h2 id="move-an-element">Déplacer un élément</h2>
<ul><li>Glissez-le sur la page ou dans <strong>Calques</strong>.</li><li><kbd>Alt</kbd>+<kbd>↑</kbd> et <kbd>Alt</kbd>+<kbd>↓</kbd> le montent ou le descendent parmi ses voisins.</li><li><kbd>Ctrl</kbd>+<kbd>X</kbd> puis <kbd>Ctrl</kbd>+<kbd>V</kbd> sur un autre élément l'y déplace, même sur une autre page.</li></ul>
<h2 id="copy-duplicate-or-delete">Copier, dupliquer ou supprimer</h2>
<ul><li><kbd>Alt</kbd>+glisser dépose une copie. <kbd>Ctrl</kbd>+<kbd>D</kbd> duplique sur place.</li><li><kbd>Ctrl</kbd>+<kbd>C</kbd> / <kbd>Ctrl</kbd>+<kbd>V</kbd> copie à un autre endroit ou sur une autre page ; les styles suivent.</li><li><kbd>Suppr</kbd> supprime ; <kbd>Ctrl</kbd>+<kbd>Z</kbd> le rétablit.</li></ul>
<h2 id="group-elements-in-a-block">Grouper des éléments dans un bloc</h2>
<ol><li>Sélectionnez les éléments (<kbd>Maj</kbd>+clic). Ils doivent être dans le même parent.</li><li><kbd>Ctrl</kbd>+<kbd>G</kbd> (<strong>Envelopper dans un conteneur</strong>) : ils passent dans un nouveau bloc, pour les aligner ou les styler ensemble.</li><li><kbd>Ctrl</kbd>+<kbd>Maj</kbd>+<kbd>G</kbd> (<strong>Retirer l’enveloppe</strong>) retire le bloc et garde son contenu.</li></ol>
<h2 id="add-your-own-html">Ajouter votre propre HTML</h2>
<p><strong>Insérer</strong> › <strong>Code</strong> › <strong>Code HTML</strong>, puis collez le code (une carte, un module de réservation) dans Styles. Ses scripts ne s'exécutent que dans l'aperçu et sur le site publié.</p>
