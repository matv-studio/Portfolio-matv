---
layout: "app--manual-revel"
app: "revel"
title: "Listes et pages des contenus"
slug: "revel-manual-lists"
topic: "lists"
app_name: "Revel"
app_link: "/revel/"
home: "/revel/manual/"
chapter: "Contenus"
chapter_start: false
summary: ""
cover: ""
lead: "Afficher les contenus d'une collection, donner une page à chacun, les filtrer et les relier."
seo:
  title: "Listes et pages des contenus — Manuel de Revel"
  description: "Afficher les contenus d'une collection, donner une page à chacun, les filtrer et les relier."
sections:
  - id: "show-the-items-of-a-collection"
    title: "Afficher les contenus d'une collection"
  - id: "show-a-field-in-the-card"
    title: "Afficher un champ dans la carte"
  - id: "filter-sort-and-limit-a-list"
    title: "Filtrer, trier et limiter une liste"
  - id: "give-each-item-its-own-page"
    title: "Donner sa page à chaque contenu"
  - id: "link-to-the-previous-and-next-item"
    title: "Relier au contenu précédent et suivant"
  - id: "add-filter-buttons-above-a-list"
    title: "Ajouter des boutons de filtre au-dessus d'une liste"
  - id: "show-one-field-anywhere"
    title: "Afficher un champ n'importe où"
related:
  - "revel-manual-cms"
  - "revel-manual-components"
  - "revel-manual-interactive"
---
<h2 id="show-the-items-of-a-collection">Afficher les contenus d'une collection</h2>
<ol><li><strong>Insérer</strong> › <strong>CMS</strong> › <strong>Liste de collection</strong>.</li><li>Dans <strong>Styles</strong>, choisissez la <strong>Collection</strong>. Une carte par contenu apparaît.</li><li>Stylez la première carte : toutes les autres suivent.</li></ol>
<h2 id="show-a-field-in-the-card">Afficher un champ dans la carte</h2>
<ol><li>Sélectionnez un texte (ou une image) dans la carte.</li><li>Dans <strong>Styles</strong>, <strong>Relié au contenu</strong> › choisissez le champ (Titre, Couverture…).</li><li>Pour une date, choisissez son <strong>Écriture de la date</strong> ; <strong>Sinon</strong> règle un champ montré quand le premier est vide.</li><li>Pour que la carte ouvre la page du contenu : sélectionnez le lien de la carte et reliez-le à <strong>Page du contenu</strong>.</li></ol>
<h2 id="filter-sort-and-limit-a-list">Filtrer, trier et limiter une liste</h2>
<ul><li><strong>Filtre</strong> : un champ, puis <strong>Est</strong> (valeur exacte) ou <strong>Contient</strong>, puis la valeur.</li><li><strong>Tri</strong> et <strong>Ordre</strong> ; <strong>Nombre de contenus</strong> ; <strong>À partir du n°</strong> pour poursuivre une première liste.</li><li><strong>Nombre avant « Voir plus »</strong> : quelques contenus d'abord, les suivants apparaissent à la fin de la liste.</li><li><strong>Contenus mis en avant</strong> : des contenus choisis d'abord. <strong>Sans le contenu affiché</strong> : sur la page d'un contenu, « autres projets » sans celui-ci.</li></ul>
<h2 id="give-each-item-its-own-page">Donner sa page à chaque contenu</h2>
<ol><li>Dans <strong>Pages</strong>, trouvez la collection : <strong>Créer les pages des contenus</strong>.</li><li>Ouvrez une page de contenu et composez-la : c'est le modèle de la page de chaque contenu. Textes et images se relient aux champs du contenu de la page.</li><li>Un contenu a besoin d'une page différente ? Clic droit dessus dans <strong>Pages</strong> › <strong>Créer un design propre</strong> ; <strong>Revenir au modèle</strong> l'annule.</li></ol>
<h2 id="link-to-the-previous-and-next-item">Relier au contenu précédent et suivant</h2>
<p>Sur la page de contenu, <strong>Insérer</strong> › <strong>CMS</strong> › <strong>Précédent / Suivant</strong> : choisissez <strong>Précédent</strong> ou <strong>Suivant</strong>, et <strong>Aux extrémités</strong> : <strong>Masquer</strong> ou <strong>Boucler</strong>.</p>
<h2 id="add-filter-buttons-above-a-list">Ajouter des boutons de filtre au-dessus d'une liste</h2>
<ol><li><strong>Insérer</strong> › <strong>CMS</strong> › <strong>Filtres</strong>, au-dessus de la liste.</li><li><strong>Liste</strong> : choisissez la liste ; <strong>Champ</strong> : le champ liste dont les valeurs deviennent les boutons (catégories).</li><li><strong>Bouton « Tout »</strong>, <strong>Plusieurs valeurs à la fois</strong> et <strong>Nom dans l'adresse</strong> (un lien peut ouvrir la liste déjà filtrée).</li></ol>
<h2 id="show-one-field-anywhere">Afficher un champ n'importe où</h2>
<p><strong>Insérer</strong> › <strong>CMS</strong> › <strong>Champ CMS</strong> : un texte, une image ou un lien lu dans le champ d'un contenu, en dehors d'une liste aussi.</p>
<aside class="manual-note"><p class="manual-note-title">Astuce</p><p>Ce manuel est lui-même une collection : un contenu par page, un modèle partagé, des liens précédent et suivant en bas.</p></aside>
