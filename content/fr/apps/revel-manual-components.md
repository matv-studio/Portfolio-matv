---
layout: "app--manual-revel"
app: "revel"
title: "Composants"
slug: "revel-manual-components"
topic: "components"
app_name: "Revel"
app_link: "/revel/"
home: "/revel/manual/"
chapter: "Construire les pages"
chapter_start: false
summary: ""
cover: ""
lead: "Réutiliser un morceau de page partout, avec ses propres textes et images à chaque utilisation."
seo:
  title: "Composants — Manuel de Revel"
  description: "Réutiliser un morceau de page partout, avec ses propres textes et images à chaque utilisation."
sections:
  - id: "create-a-component"
    title: "Créer un composant"
  - id: "use-it-elsewhere"
    title: "L'utiliser ailleurs"
  - id: "edit-a-component"
    title: "Modifier un composant"
  - id: "give-each-use-its-own-text-image-or-link"
    title: "Donner à chaque utilisation son texte, image ou lien"
  - id: "let-a-use-hold-its-own-content"
    title: "Laisser une utilisation tenir son propre contenu"
  - id: "add-a-hover-or-click-variant"
    title: "Ajouter une variante au survol ou au clic"
  - id: "detach-share-or-delete"
    title: "Détacher, partager ou supprimer"
related:
  - "revel-manual-layers"
  - "revel-manual-lists"
  - "revel-manual-screens-states"
---
<p>Un composant est un bloc réutilisé sur plusieurs pages ou plusieurs fois (carte, service, membre d'équipe). Changer le composant change chaque utilisation.</p>
<figure class="manual-shot manual-shot--panel"><img src="/media/manual/revel/fr/components.webp" alt="Le panneau Composants" width="644" height="600" loading="lazy" decoding="async" data-revel-on="click zoom:zoom:gallery:caption+count:0b0b0c@92 self"><figcaption>Ressources › Composants.</figcaption></figure>
<h2 id="create-a-component">Créer un composant</h2>
<ol><li>Construisez le bloc une fois sur la page.</li><li>Clic droit dessus dans <strong>Calques</strong> › <strong>Créer un composant</strong>, tapez un nom, <strong>Créer</strong>.</li></ol>
<h2 id="use-it-elsewhere">L'utiliser ailleurs</h2>
<p>Glissez-le depuis <strong>Composants</strong> sur n'importe quelle page, ou sélectionnez-le et <kbd>Ctrl</kbd>+<kbd>C</kbd> / <kbd>Ctrl</kbd>+<kbd>V</kbd>.</p>
<h2 id="edit-a-component">Modifier un composant</h2>
<ol><li>Clic droit sur une utilisation › <strong>Modifier le composant</strong> (ou clic droit dans <strong>Composants</strong> › <strong>Modifier le composant</strong>).</li><li>Modifiez-le dans son propre canevas ; chaque utilisation suit.</li><li>La flèche de retour de la barre du composant ramène à la page.</li></ol>
<h2 id="give-each-use-its-own-text-image-or-link">Donner à chaque utilisation son texte, image ou lien</h2>
<ol><li>Dans le composant, sélectionnez le texte (ou l'image, ou le lien).</li><li>Cliquez sur <strong>Relier à une variable</strong> à côté de son champ, puis <strong>Nouvelle variable « … »</strong>.</li><li>De retour sur la page, sélectionnez une utilisation : ses <strong>Variables</strong> sont dans <strong>Styles</strong> ; tapez la valeur de cette utilisation. <strong>Revenir à la valeur par défaut</strong> reprend celle du composant.</li></ol>
<p>Une variable peut aussi être une <strong>Couleur</strong>, une <strong>Visibilité</strong> (montrer ou cacher une partie), un <strong>Nombre</strong>, un <strong>Choix</strong>, une <strong>Icône</strong> ou un <strong>Contenu</strong> du CMS.</p>
<h2 id="let-a-use-hold-its-own-content">Laisser une utilisation tenir son propre contenu</h2>
<ol><li>Dans le composant, sélectionnez la partie qui change d'une utilisation à l'autre (la liste de points d'une carte) et activez <strong>Emplacement du contenu</strong>.</li><li>Sur la page, sélectionnez une utilisation et cliquez sur <strong>Modifier ici</strong> : changez son contenu là seulement. <strong>Revenir au contenu du composant</strong> annule.</li></ol>
<h2 id="add-a-hover-or-click-variant">Ajouter une variante au survol ou au clic</h2>
<ol><li>Modifiez le composant, puis <strong>Ajouter une variante</strong> : <strong>Survol</strong>, <strong>Appui</strong>, <strong>Variante personnalisée…</strong> ou <strong>Au clic…</strong>.</li><li>Changez l'apparence de la variante. Des flèches montrent quel geste y mène.</li><li><strong>Transition</strong> : <strong>Rapide · 0,15 s</strong>, <strong>Douce · 0,3 s</strong> ou <strong>Lente · 0,6 s</strong> anime le changement.</li></ol>
<h2 id="detach-share-or-delete">Détacher, partager ou supprimer</h2>
<ul><li>Clic droit sur une utilisation › <strong>Détacher</strong> : elle devient une copie ordinaire, plus reliée.</li><li>Clic droit dans <strong>Composants</strong> › <strong>Exporter le composant…</strong> écrit un fichier <code>.revel-component</code> ; <strong>Importer un composant…</strong> amène des composants d'un fichier, d'un site Revel ou de fichiers HTML.</li><li>Clic droit › <strong>Supprimer le composant</strong> (quand plus aucune page ne l'utilise).</li></ul>
<aside class="manual-note"><p class="manual-note-title">Note</p><p>Composants ou CMS ? Un contenu qui a sa propre page (projets, articles) va dans le <a href="/revel/manual/cms/">CMS</a> ; les blocs d'une page, même répétés, sont des composants.</p></aside>
