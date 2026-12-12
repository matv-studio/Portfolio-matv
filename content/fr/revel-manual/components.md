---
title: "Composants"
slug: "components"
chapter: "Construire les pages"
chapter_start: false
summary: ""
cover: ""
lead: "Des morceaux de page réutilisés partout, avec leurs propriétés, variantes et emplacements."
seo:
  title: "Composants — Manuel de Revel"
  description: "Des morceaux de page réutilisés partout, avec leurs propriétés, variantes et emplacements."
sections:
  - id: "create-a-component"
    title: "Créer un composant"
  - id: "properties"
    title: "Propriétés"
  - id: "variants"
    title: "Variantes"
  - id: "slots"
    title: "Emplacements"
  - id: "share-components"
    title: "Partager des composants"
related:
  - "cms"
  - "layers"
---
<p>Un composant est un morceau de page réutilisé partout : en-tête, pied de page, carte, service, outil. Modifier le composant change toutes ses utilisations.</p>
<figure class="manual-shot manual-shot--panel"><img src="/media/manual/revel/fr/components.webp" alt="Le panneau Composants listant Piece card, Room heading, Showing, Stat et Tile avec leur nombre d&#x27;utilisations" width="644" height="600" loading="lazy" decoding="async" data-revel-on="click zoom:zoom:gallery:caption+count:0b0b0c@92 self"><figcaption>Composants, avec le nombre d'utilisations de chacun.</figcaption></figure>
<h2 id="create-a-component">Créer un composant</h2>
<p>Clic droit sur un élément dans les Calques › <strong>Créer un composant</strong>. Glissez-le depuis <strong>Composants</strong> sur n'importe quelle page pour le réutiliser.</p>
<h2 id="properties">Propriétés</h2>
<p>Chaque utilisation peut avoir ses propres textes, images et liens : ses <strong>propriétés</strong>, réglées dans <strong>Styles</strong> quand l'utilisation est choisie. Le composant garde la disposition et l'apparence.</p>
<h2 id="variants">Variantes</h2>
<p>Une utilisation peut prendre une variante (survol, appui…). Dans le canevas du composant, des flèches relient la variante principale aux variantes prises par un geste ; <strong>+ › Au clic…</strong> crée une variante prise au clic sur le composant.</p>
<h2 id="slots">Emplacements</h2>
<p>Dans le composant, l'interrupteur <strong>Emplacement du contenu</strong> d'un élément (la liste des outils d'une carte, les points d'un service) permet à chaque utilisation d'y mettre son propre contenu. Sur la page, <strong>Modifier ici</strong> copie le contenu du composant dans l'utilisation pour le changer à cet endroit seulement ; <strong>Revenir au contenu du composant</strong> l'annule.</p>
<h2 id="share-components">Partager des composants</h2>
<p><strong>Exporter le composant…</strong> (clic droit sur un composant) écrit un fichier <code>.revel-component</code> ; <strong>Importer un composant…</strong> reprend des composants d'un site Revel, d'un fichier de composant ou de fichiers HTML, avec ce qu'ils utilisent (styles, variables, images, polices). Rien n'est écrasé dans votre site.</p>
<aside class="manual-note"><p class="manual-note-title">Note</p><p>Composants ou CMS ? Le CMS sert aux contenus qui ont leur propre page (projets, articles) ; les blocs d'une page, même répétés (services, outils, classements), sont des composants placés sur la page.</p></aside>
